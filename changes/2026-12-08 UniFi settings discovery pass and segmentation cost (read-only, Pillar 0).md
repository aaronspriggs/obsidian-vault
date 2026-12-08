---
date: 2026-12-08
type: research
system:
- '[[UniFi (UDM Pro)]]'
- '[[TrueNAS SCALE (Big Boi)]]'
project: '[[Design and build the home network architecture]]'
---

## What changed

Nothing on any system: read-only. This is Pillar 0's UniFi settings discovery pass (defined in [Get full use out of the UDM Pro](<../projects/Get full use out of the UDM Pro (segmentation, security, built-in features).md>)), plus the measurement of what segmentation would cost. Read with `unifi-api` (Network 11.1.61, UniFi OS 6.0.19) and `truenas-api` around 04:00 UTC on 2026-12-08.

### Network section

| Setting | Now | Recommendation |
| --- | --- | --- |
| Networks | One LAN, 192.168.1.0/24, untagged; WireGuard 192.168.7.0/24 | Pillar 4 (addressing plan) |
| DHCP DNS | 1.1.1.1 only, no second server | Add a second resolver (1.0.0.1) now; Pillar 2 replaces both |
| DHCP lease, pool, domain | 24 h; .6–.254; `localdomain`; conflict checking on | Keep. The domain changes with the naming scheme |
| Network-level DPI, IGMP snooping, DHCP guard | Off on LAN | Keep off on a flat LAN; revisit per VLAN in Pillar 4 |
| mDNS | On, mode `all`, all networks | Keep. It's the reflector Pillar 4 depends on |
| IPv6 | Off on LAN and both WANs | Keep off until Pillar 4 (Ting plan step 13) |
| Switch defaults (global) | RSTP, DHCP snooping on, flow control off, jumbo off, 802.1X off, auto STP edge off | Keep |
| STP priorities | Upstairs Flex 8192, Enterprise 48 32768 (default), so the edge switch is root | Already open in [the patch panel project](<../projects/Re-terminate and label the patch panels for the 30U rack.md>) (since 2026-11-23): set the Enterprise 48 to 4096 |
| Port profiles, DHCP options, static routes, traffic rules, traffic routes, QoS rules, NAT rules, local DNS records, content filtering | None | Nothing to keep; Pillars 2 and 4 add them |
| Global NAT | Auto | Keep |
| NetFlow | Off | Keep off |
| Ether Lighting, LCM screen, device LEDs | Defaults; LEDs dark 22:00–08:00 | Cosmetic, no change |

### WiFi section

One SSID, "Ayo Rivah", on all three U7 APs (one AP group, "All APs").

| Setting | Now | Recommendation |
| --- | --- | --- |
| Security | WPA2/WPA3 transition, PMF optional, PPSK off | Pillar 4 (finding 9): trusted SSID to WPA3 + PMF required; PPSK decides the IoT split |
| Fast roaming (802.11r) | Off | Keep off on the shared IoT SSID (old clients break); on for the trusted SSID after Pillar 4 |
| BSS transition (802.11v) / roaming assistant | 11v on; assistant off on 5 GHz, on at −88 dBm on 6 GHz | Keep |
| 2.4 GHz minimum rate | 1 Mbps | Raise to 6 Mbps (drops 802.11b rates). 2.4 GHz is busy: channel utilisation 47–58 % on all three APs (ch 11, 1, 6) |
| Channel widths | 2.4 GHz 20, 5 GHz 40, 6 GHz 160 MHz; channels auto, DFS off | Keep. 5 GHz at 80 MHz possible but the 40 is the safe default with 3 APs |
| Nightly channel optimisation (Radio AI) | Off | Optional; low value with three APs on auto |
| Multicast enhancement, proxy ARP, L2 isolation, U-APSD | Off | Keep off (Sonos and mDNS) |
| Group rekey | 0 (never) | Keep; some IoT drops on rekey |
| Guest portal | Portal settings present at defaults, no guest network or SSID | Pillar 4 (guest VLAN) |

### Gateway / Internet section

| Setting | Now | Recommendation |
| --- | --- | --- |
| WAN mode | Failover only: Internet 2 (Ting) priority 1, Internet 1 (CenturyLink) priority 2 | Keep (Ting project) |
| Smart Queues | Off on both | Keep off (caps the UDM well below 2 Gbps) |
| WAN monitors | Both 100 % available, no errors or drops on eth8/eth9 | — |
| `report_wan_event` | Off on both WANs | No change; the UniFi push below covers failover |
| UPnP / NAT-PMP | Off | Keep |
| Port forward | Plex 32400 on `wan2`, any source | Decided 2026-12-05, keep |
| DDNS | Cloudflare, `vpn.thespriggs.com` on `wan2` | Keep |
| Conntrack timeouts, SYN cookies, offloads | Auto / on | Keep |
| Protocol helpers (ALGs) | FTP, GRE, H.323, PPTP, TFTP on; SIP off | Optional: turn off H.323, PPTP and TFTP (nothing here uses them). Low value |
| MSS clamp | Auto (1452 stored, from PPPoE) | Keep |
| Encrypted DNS (DoH) on the gateway | Off | Pillar 2 decides |
| Gateway DNS logging (`traffic_flow.gateway_dns_enabled`) | Off; allowed-traffic flow logging on | Pillar 2 |

### CyberSecure section

| Setting | Now | Recommendation |
| --- | --- | --- |
| IPS | Notify only (`ids`), LAN only, 33 categories (all but Online Games), `memory_optimized` on | Move to Notify and Block ~2026-12-11 (Harden project). Every new VLAN must be added to IPS networks, or it isn't inspected |
| IPS suppressions | None (`ips_suppression` empty) | Suppress 2003068 for GitHub destinations before blocking (Harden project) |
| Signatures | 33,588 ET rules | Spec says "55,000+ with CyberSecure": the larger set needs the paid CyberSecure subscription. Aaron decides whether it's worth it; the free set already catches the Plex scans |
| Honeypot | On, 192.168.1.2 | Keep; add one per VLAN in Pillar 4 |
| Region blocking | Inbound, US only | Keep |
| Ad blocking, DNS filters, content filtering | Off (one empty filter on LAN) | Pillar 2 |
| Encrypted DNS / SSL inspection / endpoint scanning | Off | Keep off |
| Site Magic (site-to-site) | Still `enabled: true` | Decided off on 2026-12-03, but there is no local toggle; leave until a UI or cloud setting is found (Harden finding 8) |
| Teleport | Off | Done 2026-12-04 |
| Firewall zones | Internal, External, Gateway, VPN, Hotspot, DMZ; 65 policies, all predefined; posture `ALLOW_ALL` | Pillar 4 |

### System section (UniFi OS)

| Setting | Now | Recommendation |
| --- | --- | --- |
| Console backups | On, weekly (Tuesday 18:00), local and cloud, keep 10 | Keep |
| Console firmware | Up to date (6.0.19); auto-update daily at 03:00 | Consider a manual or announced window: 03:00 updates run outside maintenance mode, so an update reboot could fire offline alerts. Device auto-upgrade (APs, switches) is also 03:00 |
| SSH to the console | Off | Keep off |
| Direct remote connection | Off | Keep |
| UniFi cloud sign-in (`unifi_idp_enabled`) | On | Keep only with MFA on the Ubiquiti account (Harden finding 8, Aaron confirms) |
| Remote syslog / cloud system log | No remote target; cloud system log disabled | Pillar 6: syslog to the second server or HA once one exists |
| Diagnostics | Anonymous | Keep |
| WiFiman, Element adoption | On | Harmless |
| UniFi app push alerts | 47 of 129 event types push, none email. On: Internet Down, Internet Failover Active, Temporary Internet Failover, Internet Restored, Device Offline, STP Port Blocked, Network Loop Detected, New WiFi/Wired Client Connected, UPS events | Most duplicate Alert2. Keep the WAN failover pushes (see Ting below); turn off the new-client pushes if they're noise |
| Console health | CPU 45 %, memory 80 % used (about 800 MB available), CPU 46 °C; Protect HDD healthy, 51 °C, 1.5 of 11.9 TB used | Watch memory as IPS grows (Block mode, more networks, more cameras) |

**Not readable with `claude-readonly`, Aaron checks in the UI:** Alarm Manager rules, notification routing, the admin list and their MFA, and the Ubiquiti account settings (the v2 paths for alarm-manager, notifications, ACL and IPS suppressions returned 404).

### Ting WAN, live check

Healthy. `uplink` is WAN2 at 10 GbE; both WANs up with 0 errors and 0 drops; WAN2 monitors 100 % available, 1–2 ms to ping.ui.com and 1.1.1.1 over the roughly 4.7 h window since cutover. UniFi's geo lookup labels WAN2 Ting Fiber, Thornton. Two fields still say CenturyLink (`stat/health` `isp_name`, `/api/system` `publicIp`/`ispInfo`); they look stale (the same responses report the Ting address as the console's IP) and are not the egress. UniFi app pushes for "Internet Failover Active" and "Temporary Internet Failover" are already on.

### Segmentation cost

**Traffic to and from Big Boi is small, and its big flows already cross the UDM.**
- Enterprise 48 port 50 (Big Boi and its three VMs, 10 GbE), counters over the switch's 358 h uptime (about 15 days): Big Boi sent 43.6 GB in total, to every destination including Plex streams, and received 834 GB.
- Netdata on Big Boi's `enp1s0`, past week at about 200 s samples: mean 4.8 Mbps received and 0.2 Mbps sent; highest sample 29 Mbps in and 18 Mbps out. These are averages and hide short bursts, but no large SMB copy happened that week.
- The received side is mostly internet downloads (WAN1 received 710 GB over the UDM's 10.7-day uptime), which route through the UDM whatever the VLAN layout.
- No SMB sessions were open; the only NFS clients are the Plex VM (192.168.1.116), on the same host. VM-to-host NFS stays on `br0` inside Big Boi as long as the VMs and the host share a VLAN.

**The largest client flows don't go to Big Boi.** By UniFi's per-client counters (since each client connected), the top movers are the G6 Instant (171 GB in 66 h, recording to Protect on the UDM), the wired Living-Room client (104 GB in 162 h; more than Big Boi's entire outbound, so mostly internet streaming), and Google/Nest devices uploading to the cloud (one named "iPhone" in UniFi is a Google MAC, likely a Nest camera; corrected 2026-12-08). Wired clients' counters only count traffic through the UDM.

**UDM Pro throughput.** Rated "IDS/IPS Throughput 3.5 Gbps" ([tech specs](https://techspecs.ui.com/unifi/cloud-gateways/udm-pro)); no inter-VLAN routing figure is published. Measured here: 2,055/2,077 Mbps WAN with IPS in Notify (2026-12-07). No published UDM Pro inter-VLAN-with-IPS measurement was found (forum reports only, mostly other models). The UDM has one 10 GbE link to the Enterprise 48, so routed traffic goes in and out on the same link (full duplex). Block mode, due around 2026-12-11, may cost more than Notify. To get a real number: a throwaway test network on one Enterprise 48 port, iperf3 between the ClaudeCode VM and a 2.5 GbE client, IPS off and then on.

**Hard-coded IPs** (files mentioning each address): Big Boi .248 21 in the repo, HA .218 13, ClaudeCode .156 8, Plex .116 3. The vault has more, mostly in history notes that stay as they are.

## Why

Pillar 0 of [Design and build the home network architecture](<../projects/Design and build the home network architecture.md>): Aaron asked (2026-12-05) for every UniFi settings section with a recommendation each, and for the segmentation cost before deciding on a server VLAN and the naming scheme.

## How

`unifi-api` batch reads of `stat/sysinfo`, `stat/health`, `stat/device`, `stat/sta`, `rest/setting`, `rest/networkconf`, `rest/wlanconf`, `rest/portforward`, `rest/dynamicdns` and the other `rest/*` lists, the v2 `firewall-policies`, `firewall/zone`, `trafficrules`, `trafficroutes`, `static-dns`, `content-filtering`, `nat`, `qos-rules`, `apgroups`, `wan/load-balancing/configuration` and `system-log/setting`, and `/api/system`. `truenas-api` reads of `smb.status`, `nfs.get_nfs3_clients`, `nfs.get_nfs4_clients`, the NFS and SMB share lists and `reporting.netdata_get_data` for `enp1s0` (unit WEEK). Raw output stayed in the session scratchpad and was deleted.

## How to verify

Re-run the same reads; nothing was changed, so there's nothing to roll back.
