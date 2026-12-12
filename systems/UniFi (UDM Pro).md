---
status: active
category: network
ip: 192.168.1.1
url: https://192.168.1.1/login
last_verified: 2026-12-08
repo: https://github.com/aaronspriggs/spriggs-homelab/tree/main/unifi
notion_id: 2ff7ae76-22ba-8168-bc6d-da03f129328b
---

Router/firewall/UniFi controller + Protect (3 cameras). Flat 192.168.1.0/24, no VLANs, one SSID. 10 adopted devices (core: USW Enterprise 48 PoE). Read-only API via unifi-api on the ClaudeCode VM; HA uses the UniFi Network integration (non-admin).

## Overview

Primary router, firewall, and UniFi network controller. ISPs: Ting Fiber (primary since 2026-12-07) and CenturyLink (failover). Flat network, no VLANs currently configured.

## Hardware

- **Model:** UniFi Dream Machine Pro (UDM Pro)
- **Role:** Router / Firewall / UniFi Controller
- **IP Address:** 192.168.1.1
- **Management URL:** [https://192.168.1.1/login](https://192.168.1.1/login)
- **Claude (read-only, since 2026-09-28):** local-only UniFi OS admin `claude-readonly`, Network = View Only, all other apps None. Credentials are in 1Password item **"Unifi read-only"** (vault `Homelab - Claude`, fields `username`/`password`); `unifi-api` reads them at run time via `homelab-secret`, with nothing on disk (corrected 2026-10-17: there is no `~/.config/homelab/unifi-readonly` file). Not shared with other consumers: Scrypted gets its own user (decided 2026-10-17). Verified 2026-09-28: permissions `network.management: readonly`; a no-op device rename returns 403 NoPermission; Protect API 403. Secrets it can't read: Wi-Fi passphrase, PPPoE, WireGuard keys, Cloudflare DDNS token (not returned by the API). It can read three settings fields: `magic_site_to_site_vpn.public_key` (public by design), `ips.utm_token` and `peer_to_peer.psk`; tooling must redact these and never store raw API dumps. **Certificate pin (since 2026-12-12):** `unifi-api` checks the UDM's self-signed certificate against a SHA-256 pin (`CERT_SHA256` in repo `unifi/unifi-api`) and refuses before logging in if it differs ([change](<../changes/2026-12-12 Pinned the TLS certificates of TrueNAS, the UDM and Scrypted in the API wrappers.md>)). That certificate expires **2027-01-04** and UniFi OS replaces it itself, so expect `unifi-api` to refuse after that: verify the new fingerprint on the UDM itself (not over the same connection), update the pin and redeploy. Nothing unattended uses `unifi-api`, so the first sign is a refusal in a session.
- **Uplinks:** Ting Fiber on SFP+ 1 (port 10, 10 GbE via UACC-CM-RJ45-MG), primary; CenturyLink on port 9 (GbE), backup.
- **Home Assistant (UniFi Network integration, since 2026-01-30):** config entry "Default", site `default`, port 443, `verify_ssl: false`. Logs in as a **non-admin** UniFi user (`role_is_admin: false`), so HA can monitor but has no PoE/port or client-block controls. Which UniFi account and 1Password item it uses isn't recorded yet. Default options: every client is a `device_tracker` (47 on 2026-10-17, about 13 of them random-MAC `unifi_default_*`), plus state/CPU/memory/uptime sensors and `update.*` per device. Offline alerts come from Alert2 generator `homelab_unifi_offline` (repo `ha/alert2.yaml`) over `*_state` sensors labelled `homelab_watch`. Every adopted device's `*_state` sensor carries `homelab_watch` (checked 2026-12-05), including `sensor.usw_flex_state`, the former spare USW Flex now in the living-room setup (Enterprise 48 port 42), whose offline alert is `alert2.homelab_usw_flex_offline` since 2026-12-05.

## UniFi Protect

Runs on this UDM Pro. Three G6 Instants, all on Wi-Fi "Ayo Rivah" with DHCP and no reservation (verified live 2026-12-08 via `unifi-api` `/api/system` → `devices.protect`): **Poppy's Room** (the first, adopted 2026-05; MAC 90:41:b2:38:9a:10, .99), **Downstairs** (adopted 2026-11-28; a8:9c:6c:22:64:ee, .236) and **Loft** (adopted 2026-12-06; a8:9c:6c:22:65:e8, .93). All three run firmware 5.6.25 (verified 2026-12-09); Loft shipped on 4.99.78 and needed a Protect restart and two update hops to get there (see [the 2026-12-08 change](<../changes/2026-12-08 Loft G6 Instant stuck on its shipped firmware (4.99.78).md>)). HA's Protect devices and Alert2 offline alerts still carry the default-name entity IDs for the two new cameras (`alert2.homelab_uvc_g6_instant_a89c6c2264ee_offline`, `..._a89c6c2265e8_offline`). That's fine because consumers reach it through Protect, not directly. Consumers: Scrypted, running as an HA app on the HA VM (HomeKit/HKSV; logs in with its own local Protect user), and HA's UniFi Protect integration (API key only, no user); both are being set up in the [Scrypted project](<../projects/Scrypted — UniFi Camera HomeKit Bridge.md>). `claude-readonly` has no Protect access (403).

## Network

- **Domain:** [thespriggs.com](http://thespriggs.com/) (Cloudflare, free plan)
- **Topology:** Flat network, no VLANs
Verified via the read-only UniFi API 2026-09-28.
- **LAN** (network "LAN"): 192.168.1.0/24, gateway 192.168.1.1. **DHCP** on, pool 192.168.1.6–192.168.1.254, lease 24 h, DNS handed out = **1.1.1.1** and **1.0.0.1** (not the gateway; second added 2026-12-11), domain `localdomain`.
- **WireGuard VPN** clients: 192.168.7.0/24 (pool .2–.254).
- **Wi-Fi:** one SSID, **Ayo Rivah**, on all three U7 APs, 2.4/5/6 GHz, WPA2/WPA3 transition, PMF optional. Passphrase in 1Password (the read-only API doesn't return it).
- **DHCP reservations (fixed IPs):**

| IP | Name in UniFi | What |
| --- | --- | --- |
| 192.168.1.84 | hadashboard | Raspberry Pi wall panel |
| 192.168.1.106 | HDHomeRun Flex 4K | OTA tuner |
| 192.168.1.116 | Plex Virtual Machine | Plex VM |
| 192.168.1.156 | claudecode | ClaudeCode VM |
| 192.168.1.218 | Home Assistant | HA OS VM |
| 192.168.1.248 | truenas | Big Boi |

UniFi devices (switches, APs, UPS) take DHCP addresses managed by the controller and have no reservations; Hue, Lutron and Sonos also float.

## Network Topology (UniFi devices, from `unifi-api stat/device` 2026-12-04)

```javascript
Ting Fiber (DHCP, Nokia XS-010X-D ONT) ─ WAN2 on SFP+ port 10 (10 GbE), primary
CenturyLink (PPPoE) ─ WAN1 on port 9 (GbE), backup
└── Dream Machine Pro (192.168.1.1)
    └── SFP+ port 11: USW Enterprise 48 PoE (192.168.1.79), 10 GbE
        ├── port 26: UPS 2U (100 Mb)
        ├── port 28: USP PDU Pro (100 Mb)
        ├── port 30: U7-Pro-Wall-Front AP (2.5 GbE)
        ├── port 32: U7-Pro-Wall-Back AP (2.5 GbE)
        ├── port 38: USW Flex 2.5G 8 PoE - Upstairs (2.5 GbE)
        │   └── port 3: U7 Pro - Upstairs AP (2.5 GbE)
        ├── port 40: USW Flex 2.5G 5 - Aaron's Desk (2.5 GbE)
        └── port 42: USW Flex (1 GbE)
```
Client ports (Big Boi, Hue, Lutron, HDHomeRun, Sonos, wall panel) are on the [USW Enterprise 48 PoE](<USW Enterprise 48 PoE.md>) page. The USW Pro Max 16 PoE and the Basement USW Flex 2.5G 8 PoE left the rack in the 30U move and were removed from UniFi on 2026-12-04 (Aaron).

## Connected UniFi Devices

Adopted devices from `unifi-api stat/device`, 2026-12-04: 10 including the UDM, all online, none upgradable.

| Device | IP | Role | Firmware |
| --- | --- | --- | --- |
| USW Enterprise 48 PoE | 192.168.1.79 | Core switch (since 2026-11-23) | 7.6.11 |
| USW Flex 2.5G 8 PoE - Upstairs | 192.168.1.24 | Upstairs switch, on its own power adapter since 2026-12-04 | 2.1.8 |
| USW Flex 2.5G 5 - Aaron's Desk | 192.168.1.6 | Desk switch | 2.1.8 |
| USW Flex | 192.168.1.135 | Switch on Enterprise 48 port 42, online again by 2026-12-04 (was the offline spare kept for home theatre wiring) | 7.6.11 |
| USP PDU Pro | 192.168.1.128 | Rack PDU | 7.2.123 |
| UPS 2U | 192.168.1.12 | Rack UPS (NUT server for Big Boi) | 1.6.9 |
| U7 Pro - Upstairs | 192.168.1.219 | Access point | 8.8.16 |
| U7-Pro-Wall-Front | 192.168.1.39 | Access point | 8.8.16 |
| U7-Pro-Wall-Back | 192.168.1.230 | Access point | 8.8.16 |

## Port Forwarding

| Name | WAN | External Port | Forward IP | Internal Port | Protocol |
| --- | --- | --- | --- | --- | --- |
| Plex Remote Access | WAN2 (Ting), since 2026-12-07 | 32400 | 192.168.1.116 | 32400 | TCP |

- Configured via Policy Engine → Policy Table → Port Forwarding (new UniFi UI location)
- Auto-generated firewall rule: "Allow Port Forward Plex Remote Access"

## WAN / ISP

- **WAN mode:** Failover Only. **WAN2 "Internet 2" = Ting Fiber 2000** (primary since 2026-12-07): port 10 (SFP+ 1), DHCP, untagged, IPv6 disabled, public IPv4 (not CGNAT), ONT Nokia XS-010X-D on the rack. **WAN1 "Internet 1" = CenturyLink** (backup): port 9, GbE, PPPoE on VLAN 201, no CenturyLink router. See [Bring Ting Fiber 2000 online as a second WAN on the UDM Pro](<../projects/Bring Ting Fiber 2000 online as a second WAN on the UDM Pro.md>).
- **UniFi OS:** 6.0.19 | **Network:** 11.1.61 (re-checked 2026-12-03)
- **Security features (verified 2026-12-11):** IPS on in Notify and Block (`ips_mode: ips`, since 2026-12-11) on LAN, all categories except Online Games, with outgoing detection exclusions for `140.82.112.0/20` (GitHub) and `146.112.61.0/24` (Umbrella block pages) ([change](<../changes/2026-12-11 UDM Pro IPS switched to Notify and Block, with detection exclusions for GitHub and Umbrella block pages.md>)). Detections from LAN devices push; inbound ones don't ([change](<../changes/2026-12-11 UniFi IPS alerts push only for LAN devices; inbound blocks are silent.md>)). Channel AI Optimization nightly at 03:00 on 2.4 and 5 GHz (since 2026-12-11). Honeypot at 192.168.1.2 (LAN). Region blocking allows incoming connections from the US only. UPnP off. Ad Blocking off, and clients don't use the gateway for DNS. Teleport removed 2026-12-04. Site Magic is enabled but unused, with no local toggle. UniFi cloud sign-in is on. Console backups weekly (local and cloud, keep 10), console SSH off, console firmware and device auto-update daily at 03:00 (console auto-update kept on by Aaron 2026-12-11; verified 2026-12-08; every setting is in the [discovery change note](<../changes/2026-12-08 UniFi settings discovery pass and segmentation cost (read-only, Pillar 0).md>)). See [Harden home network security](<../projects/Harden home network security.md>).
- **Public IP:** dynamic (changed at least once, found 2026-02-16).
- **CGNAT:** No on either line (Ting checked 2026-12-07). GeoIP places the Ting block in Mississippi, so services may flag logins as a new location.
- **DDNS:** Cloudflare, native on the UDM Pro, on Internet 2 (Ting) since 2026-12-07: [vpn.thespriggs.com](http://vpn.thespriggs.com/). API token "UDM Pro DDNS - thespriggs.com", scoped to [thespriggs.com](http://thespriggs.com/) Zone.DNS:Edit only, rolled 2026-12-07; the value is in Aaron's 1Password.
- **PPPoE credentials (CenturyLink):** in 1Password, never on this page.

## VPN

- **WireGuard server** (since 2026-02-17): UniFi One-Click VPN on WAN2 (Ting) since 2026-12-07 (was WAN1), port 51820, endpoint [vpn.thespriggs.com](http://vpn.thespriggs.com/). Split tunnel: clients' AllowedIPs = 192.168.1.0/24 only; clients get 192.168.7.x. See the Done project "Set up WireGuard VPN".

## Decisions

- **Local DNS host records:** explored and deferred; bookmarks are used instead.

## Open work

![[Projects.base#Open for this system]]

## Runbooks

![[Runbooks.base#For this system]]

## Recent changes

![[Changes.base#For this system]]
