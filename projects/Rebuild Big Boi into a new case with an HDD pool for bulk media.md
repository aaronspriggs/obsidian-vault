---
type: project
status: active
priority: medium
system:
- '[[TrueNAS SCALE (Big Boi)]]'
- '[[Big Boi storage (pool, datasets, shares, backups)]]'
next_step: '2026-12-25: swap postponed until after Aaron''s trip, no new date (Aaron). Big Boi was never shut down and still runs on the old hardware. When Aaron picks a date, Claude: re-read the Swap baseline and turn maintenance mode on; then Aaron follows Swap steps A to F, with a fresh config download in A1. New box on the bench: POSTs with the i5-9400 and all three cards, CSM off, picture on the motherboard HDMI. Not confirmed: SATA3 1-5 tested, X520 detected. When the ClaudeCode VM is back, Claude: post-checks (Big Boi Reboot Checklist step 6), HA USB dongle path, Plex iGPU, X520 link width, CPU temperatures, maintenance mode off, change note, system note update. Later: HBA with drives, four-stick memtest. Aaron also returns the faulty recertified PSU to Amazon with its own cables.'
notion_id: 3fa7ae76-22ba-811b-9baa-c2e05b8e9c2e
---

## Goal

Rebuild Big Boi (TrueNAS SCALE) into a new case with new hardware, so it runs two pools. The existing **SSD pool** holds VMs, containers, apps and configs. A new **HDD pool** holds the Plex media library and any future bulk data.

## Status (2026-12-25)

**Swap postponed (Aaron, 2026-12-25): he ran out of time before a trip; no new date yet.** Checked live that day: Big Boi up 32 days on the old hardware, pool ONLINE and healthy, all three VMs running, maintenance mode off.

Ordered or bought: the case (2026-10-26; cleared destination customs 2026-12-14, arriving 2026-12-18, Aaron), HBA and board (2026-10-28), second RAM kit (2026-11-07), PSU (2026-11-08) and GPU (2026-11-09) and NIC (2026-11-22). All parts are in hand (Aaron, 2026-12-18), including the NH-U9S cooler; the i5-9400 is available to bench-test the board. Still to buy: one Molex cable and the HDDs. The new PSU arrived and the board POSTs on it (2026-12-23); the swap was first planned for 2026-12-19/20, then 2026-12-24. Slimmed 2026-11-15: research is in the change notes linked below, the rack move is its own project, the earlier text is in git history.

![Proposed layout](<../attachments/Big Boi rebuild - proposed layout.svg>)

## Plan

### Parts

| Part | Choice | State |
|---|---|---|
| Case | JMCD 12S4, 12-bay, base bundle (no cables, no fans). Limits: ATX board, card ≤ 250 mm with 25 mm fans fitted, PSU ≤ 170 mm, cooler ≤ 135 mm | **Ordered 2026-10-26**; in hand (Aaron, 2026-12-18) |
| HBA | Broadcom SAS 9305-16i, used, full-height bracket | **Ordered 2026-10-28**; verify on arrival |
| Backplane cables | 3× SFF-8643 ↔ SFF-8643, 0.5 m | **In hand** (Aaron, 2026-11-17; Amazon) |
| Board | Gigabyte Z390 DESIGNARE, used | **Ordered by 2026-10-28** |
| CPU | Intel i9-9900 | Keep |
| CPU cooler | Noctua NH-U9S (125 mm, under the 135 mm limit) | **In hand** (Aaron, 2026-12-18; purchase date not recorded) |
| RAM | 4× 32 GB = 128 GB: the existing CMK64GX4M2D3600C18 kit plus a second identical one | Bought 2026-11-07 |
| NIC | Intel X520-DA2 (E10G42BTDA, 82599ES, 2× SFP+), used, full-height bracket, in PCIEX4; one port used | **Bought 2026-11-22** (eBay seller ZETA INC AI, listed at $39; delivery Nov 25–28). On arrival check the full-height bracket is fitted |
| Boot | Patriot P300 128 GB NVMe (today's boot drive, moves over with the boot pool) in M2P | Have (Aaron 2026-11-08) |
| PSU | Corsair RM1000x ATX 3.1 (2024, non-Shift); add 1× Corsair Type 4 Molex cable (CP-8920199 or CP-8920196) to its stock 2 | **Bought** (Aaron, 2026-11-08); **faulty on arrival** (Amazon recertified; no 12 V or 5 V output, found 2026-12-19), returned; **new unit in hand and working 2026-12-23** (Amazon.com, about $160); Molex cable to buy |
| Case fans | Aaron's own, 120 × 25 and 92 × 25, 4-pin PWM | Have (Aaron 2026-10-26) |
| HDDs | RAIDZ2, start with 4, one size for every drive | Size open |
| GPU | ASRock Challenger A380 ITX 6GB OC (Arc A380, 190 mm long, 2-slot, one 8-pin from the RM1000x), for AV1 encode on the host for containers ([[Automated AV1 re-encode pipeline for UHD Blu-ray rips on Big Boi]]) | **Arrived** (Aaron, 2026-11-15: "early this week"; ordered 2026-11-09, Newegg, about $200). Return window date not recorded |

Slots: GPU in PCIEX16 and HBA in PCIEX8 (x8/x8), NIC in PCIEX4, NVMe boot in M2P (disables SATA3 0), the 5 SSDs on SATA3 1–5, none spare. Manual rev 1001 re-read 2026-12-23: PCIEX16 drops to x8 when PCIEX8 is filled (p. 11); PCIEX4 is listed at x4 with no sharing note, unlike other Gigabyte Z390 boards whose PCIEX4 drops to x2 with an NVMe in M2P, so confirm with `lspci` after the swap; keep the BIOS setting PCIE x4 Switch on its default, PCH Side (p. 55), because CPU Side cuts the HBA's slot to x4. Power: one Molex cable per backplane and 2 SATA cables for the SSDs, filling the RM1000x's 5 peripheral sockets (counted by Aaron, 2026-11-08).

### On arrival and first boot

1. Case: measure its height without feet (for the rack plan) and the bracket-to-fan card clearance. Backplanes as delivered (Aaron's photos, 2026-12-23): model LX-8643-4HDD-3.5, each with four white 4-pin fan headers spread across the board (the far right looks marked FAN1, the center one FAN2, next to a black SGPIO header) and, beside the Molex socket, a jumper block with a printed table instead of the DIP switch in the listing. Plan for the 92 mm rear fans: split across two backplanes that have Molex power, jumpers left at default. TrueNAS won't see these fans' speed.
2. HBA: check the label part number; once installed, `storcli` reports SAS9305-16i.
3. Board: **already on F11a, no flash needed** (BIOS screen, 2026-12-23). The i9-9900 needs F6 or newer, Resizable BAR for the A380 needs F9, and some Z390 boards need an update for 32 GB DIMMs. A board older than F6 can only be flashed with an older CPU fitted. The board has **no Q-Flash Plus** (manual rev 1001, 2019-02-19: Q-Flash, @BIOS and DualBIOS only), so a BIOS too old for the installed CPU can't be flashed without a CPU it does support or an SPI programmer. Its CPU/DRAM/VGA/BOOT status LEDs stay lit on the part that fails; the rear DisplayPort is an *input* for Thunderbolt, so video out is HDMI only; CLR_CMOS is a 2-pin jumper. Bench test started 2026-12-18 (i5-9400, new RAM kit, NH-U9S, RM1000x): the PSU clicks on at the PW short, but the CPU fan (on CPU_FAN) never moves and no status LED lights, with the RAM in A1/B1, A2/B2 or removed, after a CMOS clear, and with the 4-pin added. Points at 12 V not reaching the board or the PSU tripping (CPU side, board or PSU), not at BIOS age or RAM. Diagnosed 2026-12-19 (multimeter, Claude talking Aaron through it): **the RM1000x is faulty.** With the board disconnected and PS_ON jumped to ground at the 24-pin, it clicks on but puts out 0 V on the Molex and on the 24-pin's 12 V pins, while 5 V standby is present. That alone explains the bench (RGB from standby, nothing else). It was an Amazon recertified unit, inside the return window (Aaron, 2026-12-19). **2026-12-23: on the new RM1000x the board POSTs to the BIOS** (Aaron's photo): i5-9400, 64 GB as 2× Corsair 32 GB in A2/B2 at 2133 with XMP off, CPU_FAN 933 RPM, CPU 32 °C, Intel RST off, no drives connected. Its clock read 2026-12-18, five days slow: set it, and replace the coin cell if it slips again. Memtest86+ 9.20 (USB stick, UEFI x86_64 image) started 2026-12-23 about 16:08 local with XMP on: 63.8 GB, DDR4-3605 at 18-22-22-42, both sticks CMK64GX4M2D3600C18, **first pass passed** (Aaron, 2026-12-23). The other pair and all four together are still to test. Still untested: the PCIe slots, M2P and the SATA ports.
4. Big Boi boots **UEFI** (Aaron ran the check over SSH, 2026-12-24), so CSM can go off for the A380.
5. RAM: XMP 3600 first, then voltage, then 3466 or 3200; a long memtest pass either way.
6. Network: the X520-DA2 port with the DAC gets a new interface name (not `enp1s0`). Rebuild `br0` on it from the console before starting the VMs, then check VM connectivity (`br0` rolled back once when first created). Leave the second port unconfigured.

### Swap baseline (read live 2026-12-18, Claude)

To check against after the swap; serials matter because `sdX` names will change. TrueNAS 25.04.2.6, up 25 days. Boot: `nvme0n1` Patriot P300, serial P300HHBB240902001049. Pool `Big Boi` ONLINE and healthy, last scrub finished, **one RAIDZ1 vdev of 5 Samsung 870 EVO 4 TB**: S757NL0Y200545L, S757NL0Y103455X, S757NL0Y103432V, S757NL0Y103448D, S757NL0Y103433B. RAIDZ1 means one SSD missing imports DEGRADED and two missing won't import, so all five must land on SATA3 1–5 (SATA3 0 is off with the NVMe in M2P). Network: `br0` (192.168.1.248/24, static) with the single member `enp1s0`; `eno1` and `enp2s0` down. VMs (all UEFI, autostart): HomeAssistant id 3 (NIC MAC 00:a0:98:61:a7:c1, USB `usb_1_5`), Plex id 4 (00:a0:98:31:ab:d0, PCI `pci_0000_00_02_0`), ClaudeCode id 5 (00:a0:98:1e:c7:5c, NIC only). No GPU is isolated (`isolated_gpu_pci_ids` empty). Both B2 Cloud Sync tasks ended SUCCESS 2026-12-18 ~08:00 UTC, and `truenas-config.tar` in `vmstore/offsite-staging` was written 08:15 UTC the same day. Open alerts: only the ZFS feature-flag notice and a Dockhand update. Big Boi boots UEFI (checked by Aaron 2026-12-24).

### Swap steps (written 2026-12-24, not started)

Written to work without Claude. Goal: get the ClaudeCode VM back first, then Claude helps with the rest. It needs only the pool, `br0` and its own disk, no passed-through hardware.

**A. Shut down**
1. Mac: TrueNAS → System → General Settings → Manage Configuration → Download File, tick Export Password Secret Seed. The file ends in `.tar`.
2. Virtualization: stop ClaudeCode, Plex, HomeAssistant. Then power icon → Shut Down. Wait until it's off, unplug it. Unplug the new box too.

**B. Move the parts**
1. i9-9900 into the Designare, fresh Noctua paste, CPU fan on CPU_FAN.
2. Patriot NVMe into **M2P** (the M.2 socket between PCIEX8 and PCIEX4).
3. Five Samsung SSDs on **SATA3 1-5**, any order, **port 0 empty** (lower row, end next to the PEG plug). Power from the RM1000x's own SATA cables only. Note which serial is on which port.
4. Zigbee dongle in a rear USB port. DAC from the Enterprise 48's SFP+ 2 into one X520 port. HDMI and keyboard on the motherboard.
5. Case fans connected; nothing touching the blades.

**C. BIOS (Delete), before TrueNAS boots.** The CPU change may reset it: load Setup Profile 1 if it was saved, then check:
- Tweaker: X.M.P. Disabled, Enhanced Multi-Core Performance Enabled. Advanced CPU Settings: VT-d Enabled.
- Settings: Initial Display Output IGFX, Internal Graphics Enabled, PCIE x4 Switch PCH Side, Above 4G Decoding Enabled, SATA mode AHCI, AC BACK Always On.
- Boot: CSM Disabled, Secure Boot Disabled.
- System Info: the i9-9900 and 65536 MB; time in UTC (7 h ahead of local).
- **SATA And RST Configuration shows five Samsung 870 EVO 4 TB, and NVMe Configuration shows the Patriot. If one is missing, power off and fix the cable; don't boot TrueNAS.**

**D. Boot:** save, tap F12, pick the Patriot. Wait for the TrueNAS console menu; the first boot can take several minutes.

**E. Network, at the console menu**
1. Configure network interfaces. The X520 is two new ports; the onboard ports are the I211 and the I219-V.
2. Open `br0`, set its bridge members to the X520 port with the DAC, in place of `enp1s0`. Keep 192.168.1.248/24. If unsure which of the two ports, try one, then the other.
3. Save, **a** to apply, then **p** to persist. Applied but not persisted changes roll back.
4. No X520 listed: power off and reseat it. Still missing: run an Ethernet cable from an onboard port to the switch and use that port in `br0` instead.
5. Test from the Mac: `ping 192.168.1.248`, then https://192.168.1.248:9443. If the 2FA code is rejected, the clock is wrong.

**F. Get Claude back**
1. Storage: `Big Boi` ONLINE, 5 disks. If it's DEGRADED or missing, stop, don't reboot repeatedly, and check cables with the power off. Don't upgrade the pool.
2. Virtualization: ClaudeCode running (it autostarts); start it if not. Give it a couple of minutes, then message Claude in the same session or a new one.
3. HomeAssistant or Plex refusing to start is expected (USB path, iGPU) and doesn't block ClaudeCode. Leave them for Claude.

**Rollback:** the old board, its RAM, SF750 and 82599EN stay together. Put back the NVMe, the five SSDs and a CPU (i9-9900 or i5-9400), move the DAC, and if E3 was saved set `br0`'s member back to `enp1s0` at the console.

### Migration

Build new, move the SSD pool, create the HDD pool, replicate the media across. During the media move (Aaron, 2026-11-08): put the self-ripped discs in their own `rips` dataset on the HDD pool, add it as a Plex library path and give it a B2 Cloud Sync task (backup project phase 2; 11 folders, 616 GB on 2026-11-08, listed in [Plan backup strategy](<Plan backup strategy for TrueNAS and VMs.md>), Aaron to confirm). Also move `Movies/DJI_0001.MP4` (personal drone clip, on no backup) to Media Library. Afterwards re-map the HA VM's USB passthrough: the Zigbee dongle and the Z-Wave stick for [the security system](<Plan a home security system (Alarmo, door-window sensors, siren).md>) are bound to the USB bus and port path.

### Sub-projects

- [Move the homelab into the 30U floor rack](<Move the homelab into the 30U floor rack.md>): layout v17, power, weight; the patch panel and gear-sale projects hang off it.
- [[Automated AV1 re-encode pipeline for UHD Blu-ray rips on Big Boi]] (backlog).

## Decisions

- **2026-10-15 (Aaron): two pools inside a rebuilt Big Boi,** replacing the [UNAS Pro plan](<Rack Storage Expansion — UniFi UNAS Pro + Bulk HDD Tier.md>) ([change](<../changes/2026-10-15 Recorded storage direction - Big Boi rebuild with HDD pool replaces UNAS Pro.md>)).
- **2026-10-26 (Aaron): JMCD 12S4 case, base bundle, fans from his own stock.** Ordered through Alibaba.com with Trade Assurance. Specs, seller guidance and another owner's build log: [change](<../changes/2026-10-26 Recorded the JMCD 12S4 case specs and an owner's build log.md>).
- **2026-10-25 (Aaron): all 12 front bays on one HBA, so a 16-port card; SSDs stay on board SATA.** Broadcom SAS 9305-16i over the 9300-16i: one chip, 16.2 W and no auxiliary power, against two chips, 26.9 W and a 6-pin plug. Ordered used on 2026-10-28 (eBay seller Electronic Sister, 6,536 feedback at 99.9%, $64.99). [Research](<../changes/2026-10-25 Researched the HBA and boards for the Big Boi rebuild.md>).
- **2026-10-26 (Aaron): board is the Gigabyte Z390 Designare, over the Supermicro X11SCA-F.** His requirements (2026-10-25): 128 GB, the HBA, the NIC and a future GPU, keeping the i9-9900. Its manual documents the i9-9900 and 128 GB, and it keeps the 82599EN, XMP for the 3600 kit and today's iGPU passthrough path. Accepted: no IPMI and exactly 5 usable SATA ports. Also ruled out: ASRock Z390 Pro4 and the ASRock Rack C246 boards (64 GB), ASUS PRIME Z390-A (third slot x2), Gigabyte C246-WU4 (i9-9900 support unconfirmed). Used board ordered 2026-10-28. Same research note as the HBA.
- **2026-10-29 (Aaron): HDD pool is one RAIDZ2 vdev, started 4-wide and grown 1–2 drives at a time by RAIDZ expansion up to 12-wide,** every drive the same size. At full width, rewrite the data once (`zfs rewrite` on 25.10) so old blocks move to the 10+2 ratio; expire the media dataset's snapshots first. Mirrors rejected (50% forever), RAIDZ1 rejected (expansion can't change parity later). [Math and sources](<../changes/2026-10-29 Worked out the HDD pool layout for the Big Boi rebuild (RAIDZ2 grown by expansion).md>).
- **2026-11-07 (Aaron): 128 GB.** A second identical kit was bought, replacing his 2026-10-28 decision to buy no RAM and move the existing 64 GB (that week ARC averaged about 17 GiB and available memory never fell below 5 GiB; more RAM mainly helps ARC hold metadata for the HDD pool). 4× 32 GB at 3600 isn't guaranteed on the i9-9900 (rated DDR4-2666), hence the fallback speeds above.
- **2026-11-08 (Aaron): stay with the Designare, the i9-9900 and 128 GB; the LGA1700 or AM4 platform swap is dropped.** He explored it on 2026-11-07 on these terms: keep the DDR4 kits, Plex stays a VM (the earlier TrueNAS app had problems), TrueNAS apps can still use a GPU, CPU headroom but nothing near 200 W. Considered: an i7-14700 non-K with power limits on a DDR4 Z790 or B760 board, and an AM4 Ryzen 9. Why not: over 30 days CPU averaged 5% and peaked at 20%, so RAM is the constraint; a swap doesn't improve the odds of 3600 on four sticks, needs an Arc card for the Plex VM (iGPU passthrough is proven on the UHD 630, unreliable on LGA1700), and is itself end-of-line. Revisit on a DDR5 platform if ECC, Arc B-series or more PCIe becomes a real need. The 5900X idea is dropped too: it's in the Workstation, not the gaming PC, and Aaron is sticking with Intel and the i9-9900 (2026-12-03). [Working-out](<../changes/2026-11-08 Compared a platform swap (LGA1700, AM4) with keeping the Designare and i9-9900.md>).
- **2026-11-08 (Aaron, decided earlier in conversation): PSU is the Corsair RM1000x (2024, non-Shift), not the SF750,** because the SF750 has 3 peripheral sockets for 3 backplanes plus 5 SSDs. This replaces the 2026-10-25 plan to keep the SF750 and feed the backplanes from 2 Molex cables. One cable for all three was never an option: the seller marks it incorrect, and 12 drives starting together would pull about 23 A through one 12 V wire. Rejected on the way: the RM1000x Shift (Aaron, 2026-11-01: a standard ATX PSU only just fits the 12S4 top to bottom, so there's no room for side connectors), and five smaller units with 3 or 4 peripheral sockets (named in the research note). The SF750 stays with the old box. [Research](<../changes/2026-11-01 Researched backplane power and PSUs for the Big Boi rebuild.md>).
- **2026-11-09 (Aaron): GPU is an Intel Arc A380, for AV1 encode.** On 2026-10-25 a future GPU was to be Nvidia, because Intel supports Arc only on 10th gen and newer. On 2026-10-28 he set the rule for the AV1 card: Nvidia only if one with AV1 encode costs about $200, otherwise an A380; the cheapest Nvidia encoders cost more. For an LLM card he said on 2026-10-28 that about $700 was more than he wanted to spend (an RTX 3060 12 GB at about $290, or deferring, were the options), and on 2026-11-07 it went out of scope. On 2026-11-09 the last objection went: the 10th-gen floor is Intel's Resizable BAR validation, and the Designare has ReBAR from BIOS F9 (Gigabyte's support page). It was ordered that day, ahead of the planned check that the 4th-gen Apple TV (2026-11-13) direct-plays AV1 in Plex. [Research, including the LLM cards](<../changes/2026-10-28 Researched GPUs for the Big Boi rebuild (AV1 encode and local LLMs).md>).
- **2026-11-08 (Aaron): the old box (ASRock Z390M-ITX/ac, i5-9400, 8 GB, 256 GB SATA SSD, SF750) won't host Home Assistant or the ClaudeCode VM.** HA downtime isn't a big concern, the box is overkill for it, and Big Boi's 128 GB is meant to carry the VMs. It stays intact as known-good spare parts until the rebuild is stable, then gets sold unless another use turns up. Its 2U case stays in the rack as a second server (2026-11-12, rack project).
- **2026-11-22 (Aaron): NIC is a used Intel X520-DA2, replacing the 10Gtek 82599EN,** because the 82599EN's full-height bracket is lost (it's low-profile, from the 2U case) and single-port X520-DA1 full-height brackets weren't for sale. Same 82599 family and `ixgbe` driver, so the DAC behaves as today. One port only: the Enterprise 48's 4 SFP+ cages are all allocated (patch map v12), and PCIEX4 (PCIe 2.0 x4 for this card, about 16 Gb/s) couldn't run both at full speed anyway. Rejected: a DA2 bracket on the DA1 board (different layout), an X710-DA2 (stricter module checks, its PCIe 3.0 not needed for one port), Amazon clones (a Vimin dual-port with both brackets was acceptable; the Intel pull was cheaper with a better seller record). The 82599EN keeps its low-profile bracket and stays a spare; it fits the old 2U case if the second server needs 10G.
- **2026-11-08 (Aaron): no offsite box for now.** The old box's MyElectronics 2U Mini-ITX case has no 3.5" bays. Only `plex_content` (2,111 GB; `vmstore` is 309 GB, everything else under 2 GB, TrueNAS API 2026-11-08) would justify one, what's irreplaceable is already in B2 ([B2 runbook](<../runbooks/Offsite backup to B2 - what's covered and how to restore.md>)), and re-ripping is an acceptable worst case.

## Open questions

- Case order details: price paid, order number, ETA.
- HDD size (one size for the life of the vdev); spin-up current from the chosen drive's datasheet.
- Where SSD #5 mounts (4 internal 2.5" positions for 5 SSDs).
- UPS runtime with spinning drives ([UPS project](<Rack Infrastructure — UPS + Power Management.md>); 110 W and about 1 h today).

## Constraints carried over

- **SSD pool today:** see [Big Boi storage](<../systems/Big Boi storage (pool, datasets, shares, backups).md>); about 2.1 TB of it is Plex media, which moves to the HDD pool.
- **Backup** ([Plan backup strategy](<Plan backup strategy for TrueNAS and VMs.md>)): B2 keeps only the small irreplaceable set; bulk media never goes to paid cloud. Groundwork: split datasets by protection class via [Reorganize BIGBOI dataset structure under plex- and personal-](<Reorganize BIGBOI dataset structure under plex- and personal-.md>).

## Changes

![[Changes.base#For this project]]
