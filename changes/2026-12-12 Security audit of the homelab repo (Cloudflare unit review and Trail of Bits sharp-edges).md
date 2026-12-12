---
date: 2026-12-12
type: research
system:
- '[[ClaudeCode (VM)]]'
- '[[TrueNAS SCALE (Big Boi)]]'
- '[[Dockhand]]'
- '[[UniFi (UDM Pro)]]'
- '[[Plex Media Server]]'
- '[[Uptime Kuma]]'
- '[[Servarr Stack (Docker Compose)]]'
- '[[Gaming PC (Bazzite)]]'
project: '[[Harden home network security]]'
---

## What changed

Nothing on any live system or in the repo. This was a read-only code audit of `aaronspriggs/spriggs-homelab` at commit [23c460d](https://github.com/aaronspriggs/spriggs-homelab/commit/23c460d5e24024b0ab1a04dac22e2a94a8163464), plan step 5 of [Harden home network security](<../projects/Harden home network security.md>). It found 33 findings that survived a second check (0 critical, 3 high, 10 medium, 20 low; the Scrypted TLS finding is counted twice), and Trail of Bits' sharp-edges added 14 overlapping ones. No fix has been made; the fix plan waits for Aaron.

## Findings, grouped by root cause

Severities are the second checker's. "SE" marks a sharp-edges finding, which had no second check.

**1. TLS verification off before sending admin credentials (3 high, 1 medium).** `truenas/truenas-alert-relay` (every 5 min, read-only key) and `truenas/truenas-api` (the `claude-maint` write key) connect with `CERT_NONE`. `scrypted/scrypted-api.mjs` sets `NODE_TLS_REJECT_UNAUTHORIZED=0` for the whole process. `unifi/unifi-api` uses `verify=False`. Any LAN device that intercepts the connection gets the credential. Because the transport is TLS, TrueNAS's automatic revocation of keys sent over plain HTTP never fires. The fix is to pin each self-signed certificate's fingerprint. That doesn't depend on Pillar 3, and pinning the leaf also defeats the leaked `truenas-ca`. The same kind of finding on plain HTTP (Dockhand token, *arr keys, HA webhook IDs, Kuma admin login) is accepted risk N1, tracked in Pillar 3.

**2. tier3-guard and the permission rules (medium and low).**
- Bash rules match raw command text, so quoting (`--write "DELETE"`), escapes and `bash -c` get past them.
- Any message opening with ok/sure/yeah counts as consent and opens the Tier 3 window for the turn.
- `approve <code>` skips the negation and question checks.
- The write-verb list misses common file writers.
- Write/Edit paths aren't normalised (`./`, `//`).
- Bundled flags or `-c core.hooksPath` get past the `git commit -n` deny.
- Unguarded files: `settings.local.json`, which holds the permission rules, and the fix-run runbooks file (SE).
- `dockhand-api --write:*` is auto-allowed for every method and path, and `dockhand-api` has no allowlist of its own.
- `truenas-api --write zfs.snapshot.delete` isn't held, though `zfs destroy` is. Scheduled snapshots are protected only by the `auto-` prefix. `update.update` and `vm.stop` with `force` pass, because only method names are checked (SE).
- Only top-level `ha_manage_*` arguments are checked, and a generic HA service call such as `hassio.restore_full` isn't classified at all (SE; ha-mcp does expose `ha_call_service`, and `ha_config_set_automation` can disable the leak and smoke automations, both seen in this session's tool list).

**3. Fix runs (claude-fix).** The rule `git -C <vault> commit *` accepts `-F <file>`, so a prompt-injected run could put any readable file into a commit message and push it. The second check rated this low, sharp-edges high. The listener has no socket timeout and unbounded threads. Runbook entries aren't type-checked: a string `alert_ids` becomes substring matching (SE).

**4. Root scripts following symlinks on shared NFS (medium).** `plex-vm/claude-maint plex-db-export` writes as root into `/mnt/dvr/.plex-db-export` on a share others can modify. The B2 Cloud Sync pre-script copies from it (primitive: it needs a second defect to exploit).

**5. Docker socket (SE, medium).** The `gluetun-watchdog` in `stacks/servarr` mounts the full Docker socket, runs `alpine:latest` and runs `apk add docker-cli` on every start.

**6. Redaction and argument handling (low).** Every API wrapper redacts by a key-name denylist, and each misses fields (`pass`, `bindpw`, `community`, webhook URLs). `truenas-api` writes job results to its log unredacted. `kuma-api` passes trailing arguments to the `kuma` CLI unchecked, so `--url` could send the admin login elsewhere (SE, medium; unverified against kuma-cli). `arr-api --write` sends its key to an `@host` path. `scrypted-api` writes without `--write` (SE). `tv-sync` and `homelab-update` put webhook IDs on the curl command line.

**Refuted by the second check (7):** among them the 16-bit approval-code collision (SE kept it as low).

## Why

The repo holds the code that carries every homelab admin credential, and nobody had audited it since it was built.

## How

- **Cloudflare [security-audit skill](https://github.com/cloudflare/security-audit-skill)**, commit b76cf16, unit-review mode.
  - The scripts were read for network and exec calls before running; only `scan-deps.cjs` goes out, gated by `--yes`.
  - 8 units; a threat model drafted from this project, kept outside the repo.
  - Passes, all on Opus at high effort (Aaron): second check of every finding, cross-unit pass round 1, dependency check, history lens, and the variant search for 6 of the 10 targets.
  - The dependency check sent the 20 public package names of `scrypted/package-lock.json` to OSV (Aaron allowed it): 7 advisories, none reached. 3 are no-defect; 4 (glob, minimatch) stay unresolved because they're only reached through `@scrypted/client`, whose source wasn't read.
- **How the agents ran.** About 24 agents as `claude -p` through the skill's `run-agents.cjs --harness claude`, limited to Read, Grep and Glob with no MCP. The self-test passed, and hooks didn't load, since the agents run outside `~/homelab-agent`. Native subagents were rejected because they can't be limited to reading.
- **[Trail of Bits](https://github.com/trailofbits/skills) sharp-edges** as one more agent with the same limits.
- **Gaps:**
  - insecure-defaults didn't run: it needs a Workflow tool this Claude Code lacks.
  - supply-chain-risk-auditor was dropped: it overlaps the dependency check.
  - 4 of the 10 variant prompts were skipped as duplicate root causes: three more TLS-off findings, whose instances were already found, and the `dockhand-api --write:*` auto-allow, which the `dockhand-api` allowlist prompt covers.
  - Cross-unit round 2 was skipped: its 10 unresolved items are live facts (what TrueNAS, the UDM and Kuma return in clear; ha-mcp tool schemas) and the `@scrypted/client` source.
  - Lifecycle, entry-point and dependency-parser passes weren't listed by the planner.
  - The checkers couldn't open the threat model file, so they didn't filter plain-HTTP findings under N1.
  - `ha/alert2.yaml` was skipped by the planner as a large data file.
- **Reports** are on the ClaudeCode VM's unbacked disk: `~/security-audit-skill/homelab/run-1/FINAL-REPORT.md` (full paths, fixes and checker reasoning) and `~/security-audit-skill/homelab/sharp-edges/report.md`. This note is the durable copy.

## How to verify / roll back

Nothing to roll back. To re-check after fixes, run the skill's incremental audit against `run-1/report/baseline.json`: only units whose files changed are reviewed again.
