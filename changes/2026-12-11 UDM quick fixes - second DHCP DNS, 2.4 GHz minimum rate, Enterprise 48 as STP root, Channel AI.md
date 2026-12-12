---
date: 2026-12-11
type: config
system:
- '[[UniFi (UDM Pro)]]'
- '[[USW Enterprise 48 PoE]]'
project: '[[Get full use out of the UDM Pro (segmentation, security, built-in features)]]'
---

## What changed

Aaron made the quick fixes from the 2026-12-08 discovery pass in the UniFi Network UI (Network 11.1.61) on the evening of 2026-12-11, under maintenance mode. Claude checked each one with `unifi-api`.

1. **Second DHCP DNS server.** Settings → Networks → LAN → DHCP. Untick Auto DNS Server, type `1.0.0.1` in the IPv4 Address field under it, then Add. `rest/networkconf` LAN: `dhcpd_dns_1` 1.1.1.1, `dhcpd_dns_2` 1.0.0.1. Clients pick it up as their 24 h leases renew.
2. **2.4 GHz minimum data rate 6 Mbps.** Settings → WiFi → Ayo Rivah → Advanced → Hi-Capacity Tuning. `rest/wlanconf`: `minrate_ng_data_rate_kbps` 6000, and 5 GHz `minrate_na_data_rate_kbps` 6000 (unchanged, the lowest setting). The UI slider showed "Max compatibility, 11 Mbps beacons" in Aaron's screenshot while the API read 6000.
3. **USW Enterprise 48 PoE STP priority 4096.** `stat/device` `stp_priority`: Enterprise 48 4096, Upstairs Flex 8192, Aaron's Desk Flex 32768, all RSTP. The core switch is root again. All up ports forward except Upstairs Flex port 1 (Cheryl's Office Sonos), which was already `discarding` before this change because of the SonosNet loop ([2026-11-19](<2026-11-19 Traced the Upstairs Flex STP port-block alert to Cheryl's Office Sonos.md>)).
4. **Console auto-update: not changed.** Aaron kept it on (decision in the project note). Device auto-update also stays on, daily at 03:00.
5. **Channel AI Optimization on.** The search box at the top of the Settings sidebar finds it under High Availability → SafeOps → Scheduled Operations. 2.4 and 5 GHz only; 6 GHz is left off because almost no neighbouring signal reaches it. `rest/setting` `radio_ai`: `enabled: true`, `radios: [ng, na]`, `cron_expr: 0 3 * * *`, `optimize: [channel]`. First run 2026-12-12 03:00. There's no run-now button on that page.

Maintenance mode was turned on at 20:00 MST and off at 20:13 MST. The "Maintenance is over" push said all clear, no homelab alert open, and all three APs were connected.

## Why

These are the quick fixes from the [discovery pass](<2026-12-08 UniFi settings discovery pass and segmentation cost (read-only, Pillar 0).md>), approved by Aaron on 2026-12-08:
- the second DNS server keeps name lookups working if 1.1.1.1 alone is unreachable;
- the 6 Mbps floor stops 1–2 Mbps legacy rates eating 2.4 GHz airtime;
- the core switch should be the STP root, as the retired Pro Max was, not the upstairs edge Flex;
- Channel AI is the "built-in UDM Pro wifi tool" Aaron asked for.

## Rollback

Same screens: clear `1.0.0.1`; move the 2.4 GHz slider back or untick Minimum Data Rate; set the Enterprise 48 STP priority to 32768; toggle Channel AI Optimization off.
