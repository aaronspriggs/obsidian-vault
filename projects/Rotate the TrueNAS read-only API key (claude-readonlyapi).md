---
type: task
status: active
priority: low
system:
- '[[TrueNAS SCALE (Big Boi)]]'
next_step: '2026-11-17 (Aaron): do it at the end of December, not now. Rotate in the week of 2026-12-21, in the same sitting as the Dockhand API token (Tier 3; Aaron in the TrueNAS UI and 1Password), following the API runbook''s Key rotation steps. Same sitting since 2026-12-12: the claude-maint write key, the Scrypted admin login and the UniFi read-only account (Harden plan step 7).'
notion_id: 3fa7ae76-22ba-8121-93c3-f18ce9f72b2b
---

The read-only key appeared in a Claude Code session log on 2026-10-14 (a TrueNAS error traceback echoed it; tools fixed in cd0a113). It's LAN-only, but "read-only" understates it: on TrueNAS 25.04.2.6 the role reads the internal CA's private key and the SSH host private keys in clear (found 2026-12-11, [change](<../changes/2026-12-11 TrueNAS read-only role also reads SSH host private keys (finding 11 steps 6-7).md>)), so treat the key file on the ClaudeCode VM as sensitive. The week of 2026-12-21 still holds. Steps in the runbook 'TrueNAS API access (read-only + maintenance writes) and alert relay', Operate → Key rotation.

**Added 2026-12-12 (Aaron):** rotate in the same sitting everything the API wrappers sent with TLS certificate checks off until that day ([pins change](<../changes/2026-12-12 Pinned the TLS certificates of TrueNAS, the UDM and Scrypted in the API wrappers.md>)): this key, the TrueNAS `claude-maint` write key (same runbook), the Scrypted admin user `Claude` used by `scrypted-api` (1Password item `Scrypted - Claude Login`), and the UniFi read-only account used by `unifi-api` (1Password item "Unifi read-only"). Aaron changes each in its UI and updates 1Password; Claude then checks `truenas-api system.version`, `scrypted-api devices` and `unifi-api stat/sysinfo` still answer, and that the relay's Kuma push stays up. Part of [Harden home network security](<Harden home network security.md>) plan step 7.
