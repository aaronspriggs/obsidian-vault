---
date: 2026-12-07
type: config
system:
- '[[UniFi (UDM Pro)]]'
project: '[[Bring Ting Fiber 2000 online as a second WAN on the UDM Pro]]'
---

## What changed

Ting installed Fiber 2000 on the evening of 2026-12-07. Aaron made every UDM change in the UniFi Network UI (Network 11.1) with Claude guiding each step, and Claude read each one back through `unifi-api`. Maintenance mode was on from about 22:58 until the cutover was verified.

- **ONT:** Nokia XS-010X-D (XGS-PON, one 10G RJ45 port), fiber run to the rack with couplers. The tech extended the fiber with couplers to reach the rack.
- **Internet 2 = Ting Fiber** on port 10 (SFP+ 1) through a UACC-CM-RJ45-MG, link 10 GbE. DHCP, untagged (no VLAN), IPv6 disabled, public IPv4 on a /23 (not CGNAT). No ONT power-cycle or MAC reset was needed.
- **WAN mode Failover Only:** WAN2 (Ting) Primary, WAN1 (CenturyLink, port 9, PPPoE VLAN 201) Backup. API: Internet 2 priority 1 `weighted`, Internet 1 priority 2 `failover-only`.
- **DDNS:** the Cloudflare entry for `vpn.thespriggs.com` now sits on Internet 2 (`rest/dynamicdns` interface `wan2`); the Internet 1 entry was deleted. Aaron rolled the Cloudflare API token "UDM Pro DDNS - thespriggs.com" (same name and scope) because the original value was never saved, and stored the new value in his 1Password.
- **WireGuard server** bound to `wan2` (`wireguard_interface`), port 51820 unchanged.
- **Plex Remote Access port forward** bound to `wan2` (`pfwd_interface`), 32400 → 192.168.1.116:32400 TCP unchanged.

## Why

Plan steps 4-11 of [Bring Ting Fiber 2000 online as a second WAN on the UDM Pro](<../projects/Bring Ting Fiber 2000 online as a second WAN on the UDM Pro.md>). Aaron chose to cut over without the step 8 policy-route speed test, since with Ting primary any client tests it directly.

## How to verify

- `unifi-api stat/device`: on the UDM, `uplink.comment` is `WAN2`, `wan2.up` true at 10000 Mb.
- `unifi-api rest/networkconf rest/dynamicdns rest/portforward`: priorities and bindings as above.
- `dig +short vpn.thespriggs.com @chance.ns.cloudflare.com` returns the Ting address (checked against 1.1.1.1 and 8.8.8.8 too).
- Plex → Settings → Remote Access showed "Fully accessible" on the Ting IP (Aaron). Plex emailed a new-login warning placing the Ting IP in Mississippi; the IP was Aaron's own (GeoIP of the new block, not a real login elsewhere).
- Speed: Ookla from Aaron's desk PC, 2,055 Mbps down / 2,077 Mbps up (Aaron, 2026-12-07), with IPS (notify) on and Smart Queues off.
- Not yet tested: WireGuard from a phone off Wi-Fi (Aaron, later).

## Rollback

In Settings → Internet, drag WAN1 back to Primary; move the DDNS entry, the WireGuard interface and the Plex forward back to Internet 1. The rolled token works on either WAN.
