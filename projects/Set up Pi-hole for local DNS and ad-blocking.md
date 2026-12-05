---
type: project
status: backlog
priority: medium
system:
- '[[UniFi (UDM Pro)]]'
parent: '[[Design and build the home network architecture]]'
notion_id: 3087ae76-22ba-81d2-a43d-d737bba52f97
---

Previously installed on TrueNAS and removed on 2026-02-06; plan to re-implement. Pillar 2 (DNS and ad blocking) of [Design and build the home network architecture](<Design and build the home network architecture.md>) since 2026-12-05; before that part of [Get full use out of the UDM Pro](<Get full use out of the UDM Pro (segmentation, security, built-in features).md>).

**2026-12-05 (Aaron): DNS runs on the planned second rack server**, not a dedicated Pi. It waits for the Big Boi rebuild (the new case frees the old 2U case for the second server); the second server's OS and what else moves to it are decided in the umbrella project's Pillar 0.

## Options (researched 2026-11-08)

- **UDM Pro native Ad Blocking first.** A free per-network toggle (Settings → CyberSecure → Ad Blocking). The gateway intercepts plain DNS on port 53, so DHCP can keep handing out 1.1.1.1. It uses Ubiquiti's own list: no custom blocklists or query logs, only per-network allow/block site lists ([Ubiquiti help](https://help.ui.com/hc/en-us/articles/12568927589143)). Off as of 2026-11-08. Aaron hasn't decided whether to trial it.
- **Pi-hole on a dedicated Raspberry Pi** if the native toggle isn't enough (custom lists, logs, local DNS records). Not on Big Boi: DNS there would make every TrueNAS reboot a whole-house outage, and a 1.1.1.1 secondary leaks queries past the filter. Optionally add a second instance on Big Boi later as a synced (nebula-sync) secondary. Don't use the wall panel Pi.
