---
date: 2026-12-11
type: config
system:
- '[[UniFi (UDM Pro)]]'
project: '[[Harden home network security]]'
---

## What changed

Aaron made these in the UniFi Network UI (Network 11.1.61, Settings → CyberSecure → Threat Management) on the evening of 2026-12-11, under maintenance mode. Claude checked each one with `unifi-api rest/setting`.

- **Detection exclusion, Outgoing, Subnet `146.112.61.0/24`.** These are Cisco Umbrella block-page addresses. Aaron's work MacBook `mbp-017446` resolves DNS through Umbrella, and Chrome's requests to the block page tripped ET USER_AGENTS Observed Suspicious UA (Chrome) (2027916) eight times on 2026-12-10.
- **Detection exclusion, Outgoing, Subnet `140.82.112.0/20`.** This is github.com's git range (from `api.github.com/meta`). Git over SSH from the ClaudeCode VM and the work MacBook tripped ET SCAN Potential SSH Scan OUTBOUND (2003068) four times.
- **Detection Mode: Notify → Notify and Block.** `ips_mode` went from `ids` to `ips`. Categories (34), network (LAN), honeypot and region blocking are unchanged.

Both exclusions are stored in `ips_suppression.whitelist` as `{mode: subnet, direction: dest}`. `ips_suppression.alerts` (per-signature suppression) is still empty.

## Why

Plan step 2 of [Harden home network security](<../projects/Harden home network security.md>): run Notify for about a week, then block. The seven-day review found 28 detections. 16 were true positives: inbound scanners on reputation lists hitting the Plex forward, which blocking now drops. 12 were the two false positives above.

Rejected: per-signature suppression, which was Claude's first choice because it keeps every other signature working on those addresses. Network 11.1's UI no longer offers it: neither the Detection Exclusions dialog nor a detection's detail panel has a signature field, even though the API still has `ips_suppression.alerts`. The cost of excluding a whole subnet is that GitHub and Umbrella block-page traffic gets no IPS checks at all. That traffic is encrypted SSH and HTTPS, so the IPS could only match it by reputation or domain anyway. Also rejected: moving git to SSH over port 443 (`ssh.github.com`), which would mean changing the SSH config on both machines.

## How to verify

- `unifi-api rest/setting`: `ips.ips_mode` is `ips`, and `ips_suppression.whitelist` holds the two subnets.
- Git over SSH still works in block mode. On 2026-12-11 at 23:03 and 23:05 UTC, two bursts of seven `ssh -T git@github.com` runs from the ClaudeCode VM went out 3 s apart, and `git fetch` worked in `~/obsidian-vault` and `~/homelab`. `automation.unifi_security_alarm_relay` had no new trace.
- If an excluded range moves (Umbrella block pages, github.com), the first sign is a detection on the new address. In block mode that one connection fails. The fix is another exclusion.

## Rollback

On the same page, set Detection Mode back to Notify, and use Detection Exclusions → Manage to remove either subnet.
