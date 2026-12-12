---
date: 2026-12-12
type: fix
system:
- '[[ClaudeCode (VM)]]'
- '[[Dockhand]]'
project: '[[Harden home network security]]'
commit: https://github.com/aaronspriggs/spriggs-homelab/commit/138661d
---

## What changed

Step 2 of the [code audit](<2026-12-12 Security audit of the homelab repo (Cloudflare unit review and Trail of Bits sharp-edges).md>) fixes: the guard, Claude's auto-allowed Dockhand writes, and what a tap-started fix run may do.

- **`dockhand-api --write`** accepts only the method and path shapes in `WRITE_ALLOWED`. Those are the stack actions (deploy, restart, start, stop, down, up, pull, compose and env), container restart, start and stop, update checks, image prune, and deletes of images, networks, containers, volumes and stacks. Anything else, such as users, auth or settings, is refused before it reaches Dockhand. The `Bash(dockhand-api --write:*)` allow rule stays, and the wrapper is what limits it.
- **`kb-commit-change`** is new in `~/.local/bin`. It commits and pushes one existing note in `changes/` with the message `kb: <summary>`, and the vault's pre-commit hook still runs. Fix runs get it in place of `Bash(git commit *)`. That rule's free-form options let a prompt-injected run read any file into a commit message (`-F <file>`) and push it.
- **`claude-fix`** validates the runbooks file before every run, and the listener refuses the tap (with a push) if the file fails. The checks:
  - tools are `Read`, `Write`, `Edit` or `Bash` with a pattern, or an exact MCP tool name, never `X(*)`;
  - alert IDs have the expected format;
  - the runbook path is under the vault's `runbooks/`;
  - `max_turns` is between 1 and 50;
  - the model is sonnet, haiku or opus.

  The HTTP handler also has a 10 s socket timeout.
- **tier3-guard:**
  - Rules also match the command with its quotes and escapes removed, so `--write "DELETE"`, `z'fs' destroy` and `bash -c "zfs destroy …"` are held.
  - `rsync`, `dd`, `curl`, `wget`, `patch`, `sponge` and `awk -i` count as writes.
  - Write and Edit paths are normalized (`/./`, `//`, `..`).
  - Writes to Claude's permission rules (`settings.local.json`), `claude-fix-runbooks.json` and `~/.local/bin/claude-fix` are held.
  - `ha_call_service` is held for hassio restore, add-on uninstall and backup delete, for recorder purge and for backup restore or delete. The matching websocket commands are held too.
  - `ha_manage_*` checks nested arguments.
  - Hard denies now cover bundled `git commit -an` and `core.hooksPath` pointed anywhere except the repo's own `.kb/hooks` or `.githooks`. They ignore the text of a `-m`/`--message` commit message.
  - A question or a partial yes ("leave", "only", "skip", a `?`) no longer opens consent, and neither does a negated or questioning `approve <code>`.

## Why

Audit findings on the guard (quoting and bundled flags got past it, and its own permission rules weren't guarded) and on the two auto-allowed write paths. The Dockhand token is full admin, and the fix runs' `git commit *` could exfiltrate files. Plan step 6.2, approved by Aaron on 2026-12-12. Decisions are in the project note: the Dockhand limit lives in the wrapper, and the consent change has a cost.

## How

- **dockhand-api and kb-commit-change:** Claude committed and installed them ([32c7e7a](https://github.com/aaronspriggs/spriggs-homelab/commit/32c7e7a)). Every `--write` call in the vault and repo was checked against the allowlist, and `POST /api/users` was refused live.
- **The guard, `claude-fix` and the runbooks:** these change Claude's own guard and permissions, so Aaron committed and deployed them with one SSH line ([138661d](https://github.com/aaronspriggs/spriggs-homelab/commit/138661d)). It installed `register.ts`, `claude-fix` and the runbooks file and restarted `claude-fix-listener.service`.
- **Guard tests:** 183 tests pass (`claude plugin test .`).
- **Replays:** 2,637 distinct past tool calls and 420 past messages from this VM's transcripts were replayed through the old and new guard.
  - Tool calls: the only real change is the intended hold on installing `settings.local.json`.
  - Messages: 13 questions and 2 statements no longer open a yes, and 3 real yeses now need `approve <code>`.
- **Bug fixed on the way:** `writesTo` pasted a path hint into its regexes without a group, so a hint with `|` matched a plain `diff`.

Known false holds, both approvable:
- a `cp` or `install` that only *reads* from a guarded path (older than this change; use `cat`);
- `sed -i` on another file whose sed script names `claude-fix-runbooks.json`.

The guard loads at session start, so sessions started before 05:04 UTC on 2026-12-12 still ran the old one.

## How to verify / roll back

Verify:
- `make check` in `~/homelab` is clean;
- `systemctl is-active claude-fix-listener.service` shows active, and Kuma's `/health` check answers 200;
- `~/.local/bin/claude-fix run --dry-run sonarr_health` lists `kb-commit-change` and no `git commit`;
- `~/.local/bin/dockhand-api --write POST /api/users '{}'` is refused;
- in a new session, `dockhand-api --write "DELETE" /api/stacks/x` is held.

The first real Fix with Claude run is the live test of `kb-commit-change`, tracked in [Verify one-tap actions on first real use](<../projects/Verify one-tap actions on first real use.md>).

Roll back: `git revert 138661d 32c7e7a`, then reinstall the files to the paths in `deployed.tsv` and restart the listener. Aaron does this for the guard and `claude-fix` files.
