---
type: project
status: active
priority: high
system:
- '[[UniFi (UDM Pro)]]'
next_step: '2026-12-14: Ting restored 16:00 UTC after a 37.5 h outage (Ting re-spliced the outside fiber, case 20068328); the UDM failed back to Ting on its own. Still open: Plex Remote Access green check and a WireGuard test from Aaron''s phone off Wi-Fi. Aaron cancels CenturyLink at the end of December 2026 (it renews on the 1st); then step 12 cleanup.'
parent: '[[Design and build the home network architecture]]'
---

## Goal

Ting Fiber 2000 (2 Gbps symmetrical) installs **2026-12-07 at 3 pm**. Plug the Ting ONT straight into the UDM Pro, the same way CenturyLink bypasses its router today, with no Ting router in the path. Run both ISPs side by side, move primary to Ting once it's proven, and keep CenturyLink as failover until Aaron cancels it.

## Status / next step

2026-12-14 ~16:15 UTC, live check: **Ting is back and primary.** Ting re-spliced the outside fiber line today (Aaron). The UDM logged WAN2 restored and returned from backup at 16:00:51 UTC, so the outage ran 02:28:28 UTC 12-13 to 16:00:48 UTC 12-14, **37 h 32 min**, all of it carried by CenturyLink. Fail-back was automatic. Read live: uplink eth9 at 10G, both WANs online, the VM egresses as AS32133 Ting, `vpn.thespriggs.com` resolves to the Ting IP, and the Plex forward answers on the Ting IP from the LAN. Details in [the change note](<../changes/2026-12-14 Ting Fiber restored after a 37-hour outage; UDM failed back automatically.md>). Plex's Remote Access page (external reachability) not yet checked.

2026-12-13 02:32 UTC, live check: **first real failover.** At 02:29:29 UTC (19:29 MST 12-12) the UDM raised NETWORK_FAILED_OVER_TO_BACKUP_WAN_2 ("WAN2 (Ting Fiber) on port 10 is down and WAN1 (CenturyLink) is now active"), after packet loss on WAN2 from 02:25 and a downtime counted from 02:28:28. At 02:32 the UDM's uplink was ppp0 (CenturyLink), `last_wan_status` WAN2 offline, but eth9 still showed link up at 10G with its DHCP lease, so the ping monitor (ping.ui.com) is failing upstream, not the port. The ClaudeCode VM egressed as CenturyLink. Read with `unifi-api` from `/proxy/network/v2/api/site/default/wan/WAN2/isp-status`. Also found: the Network app is now 11.1.61 (previous 10.6.109). Cause and recovery time not yet known. 02:51 UTC: still on CenturyLink, WAN2 downtime 1,362 s (22.7 min) and counting, eth9 still link up at 10G with its lease; no fail-back yet, so automatic fail-back is still unobserved. 02:55 UTC, ONT lights (Aaron, photo): POWER green, PON off, ALARM red, DATA blue, the same pattern as install day before commissioning, i.e. loss of optical signal (LOS) from the OLT. The fault is on the fiber or Ting's side, not the UDM, module or Cat6a. ONT S/N ALCLFE43EB34. Next: Aaron checks the green SC/APC connector is seated and the fiber isn't kinked, then calls Ting. ~02:57 UTC Aaron reseated the fiber and power-cycled the ONT; the UDM saw eth9 drop and relink at 10G and the WAN2 lease cleared (no DHCP without PON). 03:09 UTC: still no lease, still on CenturyLink, downtime 2,425 s (40 min). Reseat and power-cycle did not fix it, so it goes to Ting. ~03:26 UTC Aaron reached Ting support: the agent saw an alarm code for the ONT on their side and escalated to Ting's partner that manages the physical infrastructure. **Ting case number 20068328** (quote it on any follow-up). At 03:26 UTC still down (58 min), still on CenturyLink, no WAN2 lease.

2026-12-08 ~04:00 UTC, live check: healthy. Uplink WAN2 at 10 GbE, both WANs up with 0 errors and drops, WAN2 monitors 100 % since cutover. UniFi app pushes for "Internet Failover Active" and "Temporary Internet Failover" are already on, so a fail-back isn't silent if Aaron gets UniFi app notifications. Aaron (2026-12-08): notifications are on, so a failover would push. A few UniFi OS fields still label the console's public IP as CenturyLink; they look stale, not the egress. Details in the [discovery change note](<../changes/2026-12-08 UniFi settings discovery pass and segmentation cost (read-only, Pillar 0).md>).

2026-12-07 (install day): the tech is on site. The ONT is a **Nokia XS-010X-D** (XGS-PON, P/N 3TN01555AAAA, made 2025 wk 52) with one 10G RJ45 port (Aaron, photos). At 22:40 the ONT showed Power green, PON off, ALARM red, DATA blue, i.e. no optical sync yet. Per Nokia's XS-010X-D Quick Reference Guide (Issue 1, Nov 2025, read via [ManualsLib](https://www.manualslib.com/manual/4119449/Nokia-Xs-010x-D.html)): PON off = "no link ... between the OLT and the ONT" (LOS/LOF); ALARM red = downstream optical input power "not within the operating range"; DATA blue solid = "10 Gbps linkup mode" (yellow = 2.5G, white = 5G, green = 1G/100M); the UDM read SFP+ 1 up at 10G full duplex with 0 bytes received, and Internet 2 not yet on the port. The UACC-CM-RJ45-MG is already in SFP+ 1 (read live: `sfp_part` UACC-CM-RJ45-MG, link down, no cable yet); Internet 2 unchanged (DHCP, no VLAN, failover-only, priority 2).

2026-12-07, late: **steps 10-11 done.** DDNS (token rolled, entry moved to Internet 2, Internet 1 entry deleted), WireGuard server and Plex forward all on `wan2`, each read back live; `vpn.thespriggs.com` resolves to the Ting IP; Plex reports fully accessible (Aaron). Maintenance mode off. UniFi's per-WAN edit form threw "Add at least one weighted WAN network to continue" when it had been opened before the priority swap; reloading the page fixed it. **Speed test (Aaron's desk, Ookla): 2,055 Mbps down, 2,077 Mbps up**, the full 2 Gbps plan through the UDM with IPS on. Still open: WireGuard test from a phone off Wi-Fi (Aaron, later), WAN-failover alerting. Internet 2's speed fields set to 2000/2000 (read live, `wan_provider_capabilities` 2000000/2000000 kbps). See [the change note](<../changes/2026-12-07 Ting Fiber installed and made the primary WAN on the UDM Pro.md>).

2026-12-07 ~23:20: **Ting is primary (step 9 done).** Aaron chose to cut over without the step 8 speed test (test after cutover instead, no policy route needed). Read live: the UDM's `uplink` is eth9 (WAN2); Internet 2 priority 1 with `wan_load_balance_type: weighted`, Internet 1 priority 2 `failover-only`, the same shape the config had with CenturyLink primary, so failover mode is unchanged; the ClaudeCode VM's egress IP is now Ting's. Steps 10-11 (DDNS, WireGuard, Plex forward to Internet 2) next.

2026-12-07 ~23:00: **Internet 2 is up on Ting.** Aaron set port 10 (SFP+ 1) to WAN for Internet 2 after the tech commissioned the line. Read live: `wan2` up, eth9, 10G full duplex, DHCP lease on a public /23 (outside 100.64.0.0/10, so not CGNAT; the address itself isn't recorded here since it's dynamic). Untagged DHCP worked first time, so **no VLAN** and no MAC lock to clear. Internet 2 is still failover-only, priority 2; CenturyLink still carries all traffic. The 2000/2000 speed fields aren't set yet (`wan_provider_capabilities` empty). Maintenance mode on since about 22:58. Next: step 8 (policy route plus a multi-gig speed test).

2026-11-09: research done, plan below. Before install day, Aaron gets a Cat6a patch cable (the module is in hand since 2026-11-17) and decides where the ONT goes. Nothing on the UDM changes until 2026-12-07.

## Starting point (read live with unifi-api, 2026-11-09)

- **Internet 1** (CenturyLink): Port 9, the UDM Pro's only RJ45 WAN port (GbE). PPPoE on VLAN 201, IPv6 disabled, failover priority 1. The provider capabilities field says 723/539 Mbps.
- **Internet 2**: already exists. DHCP, no VLAN, IPv6 disabled, `failover-only`, priority 2, **no port assigned**.
- **SFP+ 1 (port 10)**: empty, link down. **SFP+ 2 (port 11)**: 10G DAC to the USW Pro Max 16.
- Plex port forward (32400), the WireGuard server (51820) and Cloudflare DDNS (`vpn.thespriggs.com`) are all tied to WAN1.
- IDS/IPS and Smart Queues are off. The UDM Pro is rated 3.5 Gbps IDS/IPS throughput, so 2 Gbps fits with headroom ([UDM Pro tech specs](https://techspecs.ui.com/unifi/cloud-gateways/udm-pro)). Smart Queues must stay off on this line: SQM on the UDM Pro caps throughput well below 2 Gbps.

## Hardware

Port 9 is taken by CenturyLink and is GbE anyway, so Ting goes into **SFP+ 1 (port 10)**. The UDM Pro's SFP+ ports only run at 1G or 10G, so it needs a copper module that negotiates multi-gig:

- **Ubiquiti UACC-CM-RJ45-MG** (SFP+ to RJ45, 1/2.5/5/10 Gbps, $65, [store](https://store.ui.com/us/en/category/accessories-transceivers/products/uacc-cm-rj45-mg), [tech specs](https://techspecs.ui.com/unifi/accessories/uacc-cm-rj45-mg)). It works whether the ONT's port turns out to be 2.5G or 10G. Don't buy the older UF-RJ45-10G: it only does 1G/10G and won't link to a 2.5G ONT port ([Wichita Computer Guy write-up](https://www.thewichitacomputerguy.com/blog/how-connect-10gbe-sfp-wan2-ubiquiti-unifi-udm-pro-se-1gbe-25gbe-5gbe-modem)).
- **Cat6a patch cable** from the ONT to the rack, long enough for wherever the ONT ends up.

The UniFi UI can show the port as 10G even when the copper side negotiated 2.5G ([same write-up](https://www.thewichitacomputerguy.com/blog/how-connect-10gbe-sfp-wan2-ubiquiti-unifi-udm-pro-se-1gbe-25gbe-5gbe-modem)). Judge the link by measured throughput, not the port badge. One reader comment there reports the module overheating and dropping; watch for WAN2 flaps in the first weeks.

## What Ting documents (and doesn't)

Ting supports bringing your own router and says the ONT hands off "standard Ethernet" ([BYOR article](https://help.ting.com/internet-articles/byor-to-your-ting-internet-service)). Its static-IP page says customer equipment just needs to "acquire an IP address through DHCP", and that IPv6 is available in some markets via "standard DHCPv6" alongside IPv4 ([static IP article](https://help.ting.com/internet-articles/ting-internet-static-ip-addresses)). So the WAN is plain DHCP with no PPPoE. That's simpler than CenturyLink, and the UDM's PPPoE single-thread limit doesn't apply. The ONT goes inside the house and is installed by the tech ([Getting Ting Fiber to your home](https://help.ting.com/internet-articles/getting-ting-fiber-to-your-home)).

2026-12-07 search for other Ting customers' setups (VLAN, MAC lock, IPv6 PD size, CGNAT) found nothing first-hand: web search returned no Ting-specific threads and Reddit refuses automated fetches. Ting's pages add nothing beyond the BYOR and static-IP articles above (help-site search for "ipv6": no results).

**Ownership change pending (found 2026-12-07):** in November 2026 Tucows agreed to sell Ting's *owned* fiber markets to Clearwave (backed by GTCR and Berkshire Partners), expected to close in Q1 2027; Ting's *partner* markets stay with Tucows ([Broadband Breakfast](https://broadbandbreakfast.com/tucows-sells-tings-owned-fiber-markets-to-clearwave/), [Fierce Network](https://www.fierce-network.com/broadband/clearwave-scoops-ting-assets-tucows-gets-out-owned-fiber)). Which kind of market this house is in isn't known yet. If it moves to Clearwave, expect a possible change to the public IP, DHCP or IPv6 behaviour, and re-check the WAN after the handover. T-Mobile isn't involved; Dish bought Ting Mobile in 2020.

Not documented anywhere I could read (two of Ting's 2 Gig help pages return 404): the ONT model and port speed, any VLAN tag, whether the ONT locks to the first MAC it sees, IPv6 prefix-delegation size, and whether residential IPv4 is public or CGNAT. 2026-11-10: a Ting installer working in the neighborhood told Aaron each house gets its own public IPv4 by DHCP and Ting doesn't use CGNAT.

## Plan

**Before 2026-12-07 (Aaron):**

1. UACC-CM-RJ45-MG: in hand, two of them (Aaron, 2026-11-17; the second is a spare for any other copper 10G link). Still needed: a Cat6a patch cable.
2. Decide where the ONT goes and tell the tech on the day: as close to the rack as practical. If the UPS 2U has a free battery-backed outlet, plug the ONT into it. The CenturyLink ONT isn't on battery today, so internet drops on a power cut. All four battery outlets are believed to be in use (UPS note, 2026-09-29), so check first.
3. If the order includes Ting's eero rental (Whole Home Wi-Fi), decide whether to keep it. The UDM and U7 APs replace it.

**Install day, with the tech (2026-12-07):**

4. Let the tech bring the line up and test on their own equipment. Then ask: ONT model and port speed, any VLAN tag, whether the ONT needs a power-cycle (or a call to Ting) to hand a lease to a new router MAC, and whether IPv6/DHCPv6-PD is live in this market and at what prefix size.
5. Turn on `input_boolean.homelab_maintenance_mode`.
6. Module into SFP+ 1, Cat6a from the ONT. In UniFi Network → Settings → Internet → Internet 2: assign port **SFP+ 1**, DHCP, VLAN off, IPv6 off for now, set the advertised speed to 2000/2000. Keep it `failover-only`, priority 2, so CenturyLink still carries everything. If no lease arrives, power-cycle the ONT. Claude confirms with `unifi-api` that WAN2 is up with an address. The 10.6 menu labels may differ slightly from these, and the API read is the check.
7. **Public-IP check.** The installer said no CGNAT (2026-11-10), so this is a quick confirmation, not an expected blocker. Claude checks the WAN2 address: it must not be in 100.64.0.0/10 and must match what an external lookup sees when routed out WAN2. If it fails anyway, stop before step 10 and call Ting, because Plex remote access and WireGuard need a public IP.
8. Add a policy-based route (Settings → Routing → Policy-Based Routes, or Policy Table) sending one wired client out Internet 2. Test from a client faster than 1G: a 1G client tops out around 940 Mbps and would look like a fault. Use Big Boi (10G), e.g. a speedtest container, or the desk machine if its NIC is 2.5G (unknown, see the Workstation note). The UDM's built-in speed test isn't reliable at multi-gig.

**Cutover (same day if step 8 is clean, otherwise when Aaron chooses):**

9. Make Ting primary: Internet 2 priority 1, Internet 1 (CenturyLink) priority 2, both failover-only. No load balancing: it splits sessions across two public IPs and breaks sites that pin a session to an IP.
10. Move everything tied to WAN1 to Internet 2, in this order:
    - The Cloudflare DDNS entry for `vpn.thespriggs.com` (per the [DDNS runbook](<../runbooks/Cloudflare DDNS Setup on UDM Pro.md>)).
    - The WireGuard server's interface.
    - The Plex port forward's WAN interface: set it to Internet 2, or to both WANs if the UI offers that.
11. Verify: the DDNS record shows the Ting IP, a phone off Wi-Fi connects over WireGuard, and Plex reports remote access as reachable. Remove the test policy route and turn maintenance mode off.

**After CenturyLink is cancelled:**

12. Delete the Internet 1 PPPoE config and rename Internet 2 to "Ting". Ting stays on SFP+ 1; Port 9 becomes spare.
13. Optional: turn on IPv6 (DHCPv6, PD at the size Ting gives) once the flat LAN plan is decided.

## Decisions

- 2026-11-09: Ting goes on SFP+ 1 with a UACC-CM-RJ45-MG, not Port 9: Port 9 is GbE and taken by CenturyLink.
- 2026-11-10: no CGNAT expected (Ting installer to Aaron); the step 7 check stays as a quick confirmation.
- 2026-11-09: failover, not load balancing, while both lines run. Ting becomes primary only after the CGNAT gate and a multi-gig speed test.
- 2026-11-12 (Aaron, corrects 2026-11-11): in the planned 30U floor rack the Ting ONT sits on the U24 hub shelf, powered from a PDU Pro on the UPS, so the Ting line stays up on battery. The CenturyLink ONT is outdoors in a box and stays there, so CenturyLink drops on a power cut. See the layout in [Rebuild Big Boi into a new case with an HDD pool for bulk media](<Rebuild Big Boi into a new case with an HDD pool for bulk media.md>). Until that rack exists, step 2 still applies.
- 2026-12-07 (Aaron): no alert for a WAN fail-back to CenturyLink for now. A silent failover would go unnoticed until someone looks at UniFi; revisit if it happens or when CenturyLink is cancelled.
- 2026-12-07 (Aaron): cut over to Ting without the step 8 policy-route test; tested speed from the desk PC after cutover instead.
- 2026-12-08 (Aaron): run both lines through December and cancel CenturyLink at the end of the month, before the 1st renewal.
- 2026-11-09: Claude's UniFi account is read-only, so Aaron makes every UDM change in the UI and Claude verifies each one with `unifi-api`.

## Open questions

- Ting ONT (answered 2026-12-07: Nokia XS-010X-D, 10G port), VLAN (answered 2026-12-07: none, untagged DHCP works), MAC behaviour, IPv6/PD size (ask the tech, step 4). Public IPv4 answered 2026-11-10 (yes, no CGNAT, per a Ting installer); confirmed live in step 7.
- Is a battery-backed UPS outlet free for the ONT?
- Alerting on WAN failover: decided 2026-12-07, not for now (see Decisions).
