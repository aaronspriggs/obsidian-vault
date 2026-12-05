---
date: 2026-12-04
type: config
system:
- '[[UniFi (UDM Pro)]]'
project: '[[Harden home network security]]'
---

## What changed

Aaron made these changes in the UniFi Network UI (Network 11.1.61) on the evening of 2026-12-04, with Claude guiding each step. Claude checked every setting afterwards through `unifi-api`.

- **Teleport removed** (Settings → VPN → VPN Server). `teleport.enabled` is now `false`. WireGuard (peers aaron-iphone, aaron-mac, aaron-ipad) is the only remote-access VPN.
- **Region blocking on** (CyberSecure → Threat Management): Allow, Incoming, United States only. `usg_geo.ip_filtering` = `{action: allow, countries: US, traffic_direction: ingress}`.
- **Intrusion Prevention on in Notify mode**: `ips_mode: ids`, network LAN, all categories except Online Games (Ubiquiti's default), 26,656 free signatures. The detection engine was updated first.
- **Honeypot on** for LAN at 192.168.1.2, which sits outside the DHCP pool (.6–.254). `honeypot_enabled: true`.
- **Site Magic left on.** `magic_site_to_site_vpn.enabled` is still `true`. Nothing is configured, there's only one site, and the Network UI has no local toggle for it.

## Why

Plan step 2 of [Harden home network security](<../projects/Harden home network security.md>). The decisions and the reasons for them are in that note.

## How to verify

- **Settings:** `unifi-api rest/setting`. Read `teleport`, `usg_geo` and `ips` (`ips_mode`, `enabled_networks`, `honeypot_enabled`).
- **Region blocking doesn't drop replies.** HTTPS to www.iij.ad.jp (202.232.2.180) and www.sakura.ad.jp (163.43.179.80), and NTP over UDP to ntp.nict.jp and ntp1.jst.mfeed.ad.jp, all answered after the change with the same timing as the baseline taken before it. Outbound connections to non-US hosts, including peer-to-peer call media, still work.
- **Honeypot:** connecting from the ClaudeCode VM to 192.168.1.2 (ports 22, 80 and 445 answer) logged "Honeypot Triggered by claudecode" (`HONEYPOT_HIT_DETECTED_KNOWN_CLIENT`, severity MEDIUM). Read it back with a POST to `/proxy/network/v2/api/site/default/system-log/all` with `categories: ["SECURITY"]`. That call works for the read-only account, though `unifi-api` itself only sends GET requests.

## Rollback

In the same UI screens: untick Region Blocking, set Intrusion Prevention to Off, delete the honeypot, and add Teleport back with VPN Server → Create New → Teleport. Old Teleport invitations are gone, so they would have to be sent again.
