---
type: project
status: active
next_step: '2026-12-11: quick fixes done (Channel AI first runs 2026-12-12 03:00). Remaining scope (QoS, syslog, DNS) is folded into the architecture project''s Pillars 2 and 6; nothing open here beyond that.'
priority: medium
system:
- '[[UniFi (UDM Pro)]]'
parent: '[[Design and build the home network architecture]]'
---

# Get full use out of the UDM Pro (segmentation, security, built-in features)

## Goal

Use the UDM Pro's built-in features (WAN failover, traffic rules, DNS, logging) before adding hardware or containers. Segmentation and the security features moved to [Harden home network security](<Harden home network security.md>) on 2026-12-03; the title still names them because notes are never renamed.

## Status

Backlog since 2026-11-08 (Aaron: "at some point"). Not started. The first step is a read-only `unifi-api` check of which of the built-ins below are on or off.

2026-12-05 (Aaron): after the UDM security batch he wants to go further through the UniFi settings, having seen a lot that wasn't touched. Start with a read-only `unifi-api` pass over every settings section (Network, WiFi, Gateway, CyberSecure, System), list what's on, off or default with a recommendation each, then walk it with Aaron. Security-relevant findings go to [Harden home network security](<Harden home network security.md>).

2026-12-05 (Aaron): this project is now under [Design and build the home network architecture](<Design and build the home network architecture.md>). The UniFi settings discovery pass above is that project's Pillar 0 discovery step and runs early, because what it finds may change how the later pillars are done. The rest of this note (QoS, syslog) is folded into Pillar 6.

2026-12-08: **the discovery pass is done**, every section with a recommendation each: [change note](<../changes/2026-12-08 UniFi settings discovery pass and segmentation cost (read-only, Pillar 0).md>). Quick candidates, none applied yet: a second DHCP DNS server, 2.4 GHz minimum rate 6 Mbps, the Enterprise 48 as STP root (patch panel project), and a manual window for console updates. The rest wait on Pillars 2, 4 and 6.

**Quick-fix sitting (approved 2026-12-08, done 2026-12-11 except item 4, which Aaron dropped; [change](<../changes/2026-12-11 UDM quick fixes - second DHCP DNS, 2.4 GHz minimum rate, Enterprise 48 as STP root, Channel AI.md>)).** Claude turns on `input_boolean.homelab_maintenance_mode`, Aaron makes each change in the UI (Network 11.1; labels may differ slightly), Claude reads each back with `unifi-api`:
1. Settings → Networks → Default (LAN) → DHCP → DNS Server: Manual, `1.1.1.1` and `1.0.0.1` (verify `rest/networkconf` `dhcpd_dns_2`).
2. Settings → WiFi → Ayo Rivah → Advanced → Minimum Data Rate, 2.4 GHz: 6 Mbps (verify `rest/wlanconf` `minrate_ng_data_rate_kbps` 6000).
3. UniFi Devices → USW Enterprise 48 PoE → Settings → Spanning Tree → Priority 4096 (verify `stat/device` `stp_priority`; brief reconvergence). Then close that item in the patch panel project.
4. ~~Console auto-update off~~: dropped 2026-12-11, console auto-update stays on (see Decisions).
5. Settings → WiFi, global AP/radio settings: Nightly Channel Optimization on, and run it once if there's a button (verify `rest/setting` `radio_ai`).
Then maintenance mode off and read the "Maintenance over" push.

## Plan

These are candidate areas to evaluate, not decided scope.

- **DNS:** the native Ad Blocking toggle vs Pi-hole is tracked in [Set up Pi-hole for local DNS and ad-blocking](<Set up Pi-hole for local DNS and ad-blocking.md>). Local DNS host records were deferred earlier and are worth revisiting alongside it.
- **WAN failover:** "Internet 2" is configured but has no port; [Bring Ting Fiber 2000 online as a second WAN on the UDM Pro](<Bring Ting Fiber 2000 online as a second WAN on the UDM Pro.md>) fills it.
- **Traffic and QoS rules.**
- **Syslog and alerts into HA** through the existing alerting pipeline. IDS/IPS alerts specifically are in the security project.

## Decisions

- **2026-12-03 (Aaron):** segmentation, IDS/IPS, region blocking and the UPnP/geo/rate review moved to [Harden home network security](<Harden home network security.md>), which reaches past UniFi (Dockhand, exposed services, account MFA).
- **2026-12-11, console auto-update stays on (Aaron: "I'd rather not manually do this and have it stay up to date on it's own, especially in this age of security").** This reverses quick fix 4 from 2026-12-08. Claude had argued for manual updates so the UDM's reboot and any day-one regression happen at a chosen time, with a Sunday-report reminder from `update.dream_machine_pro`. Aaron preferred getting security patches without having to act. The 03:00 reboot falls in quiet hours, so any offline alerts only show in the 09:00 report.
- **2026-12-08, quick fixes from the discovery pass (Aaron: "I'm ok with all of these, but we should also use the built in UDM pro wifi tool to improve connection and signal").** Second DHCP DNS server 1.0.0.1; 2.4 GHz minimum rate 6 Mbps; Enterprise 48 STP priority 4096 (so the core is root, not the Upstairs Flex); console firmware to manual updates (devices keep auto-update); turn on UniFi's channel optimisation (`radio_ai`, off today). The STP change causes a brief reconvergence, so all of it goes under maintenance mode.
