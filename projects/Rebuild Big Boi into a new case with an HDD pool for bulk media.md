---
type: project
status: active
priority: medium
system:
- '[[TrueNAS SCALE (Big Boi)]]'
- '[[Big Boi storage (pool, datasets, shares, backups)]]'
next_step: '2026-12-24: Aaron is starting the swap (Swap steps, from step 3). Pre-shutdown check at 10:09 MST clean: pool ONLINE and healthy, no jobs running, both B2 tasks SUCCESS. Homelab maintenance mode is on with a 10 h timer. Bench 2026-12-24 with all three cards fitted: boots, HBA seen as LSI SAS3224, A380 gives a picture, X520 gets hot but the BIOS does not list it (check at the TrueNAS console; fallback is an onboard LAN port as the br0 member). SATA3 1-5 not reported tested yet. First thing when the ClaudeCode VM is back: Claude runs the post-checks (Big Boi Reboot Checklist step 6), checks the X520 link width, turns maintenance mode off and writes the change note. Later, separately: A380, HBA, four-stick memtest. Aaron also returns the faulty recertified PSU to Amazon with its own cables.'
notion_id: 3fa7ae76-22ba-811b-9baa-c2e05b8e9c2e
---

## Goal

Rebuild Big Boi (TrueNAS SCALE) into a new case with new hardware, so it runs two pools. The existing **SSD pool** holds VMs, containers, apps and configs. A new **HDD pool** holds the Plex media library and any future bulk data.

## Status (2026-12-23)

Ordered or bought: the case (2026-10-26; cleared destination customs 2026-12-14, arriving 2026-12-18, Aaron), HBA and board (2026-10-28), second RAM kit (2026-11-07), PSU (2026-11-08) and GPU (2026-11-09) and NIC (2026-11-22). All parts are in hand (Aaron, 2026-12-18), including the NH-U9S cooler; the i5-9400 is available to bench-test the board. Still to buy: one Molex cable and the HDDs. The new PSU arrived and the board POSTs on it (2026-12-23); the swap, first planned for 2026-12-19/20, needs a new date once the bench checks pass. Slimmed 2026-11-15: research is in the change notes linked below, the rack move is its own project, the earlier text is in git history.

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
4. Before turning CSM off for the A380, check Big Boi boots UEFI (`[ -d /sys/firmware/efi ]`).
5. RAM: XMP 3600 first, then voltage, then 3466 or 3200; a long memtest pass either way.
6. Network: the X520-DA2 port with the DAC gets a new interface name (not `enp1s0`). Rebuild `br0` on it from the console before starting the VMs, then check VM connectivity (`br0` rolled back once when first created). Leave the second port unconfigured.

### Swap baseline (read live 2026-12-18, Claude)

To check against after the swap; serials matter because `sdX` names will change. TrueNAS 25.04.2.6, up 25 days. Boot: `nvme0n1` Patriot P300, serial P300HHBB240902001049. Pool `Big Boi` ONLINE and healthy, last scrub finished, **one RAIDZ1 vdev of 5 Samsung 870 EVO 4 TB**: S757NL0Y200545L, S757NL0Y103455X, S757NL0Y103432V, S757NL0Y103448D, S757NL0Y103433B. RAIDZ1 means one SSD missing imports DEGRADED and two missing won't import, so all five must land on SATA3 1–5 (SATA3 0 is off with the NVMe in M2P). Network: `br0` (192.168.1.248/24, static) with the single member `enp1s0`; `eno1` and `enp2s0` down. VMs (all UEFI, autostart): HomeAssistant id 3 (NIC MAC 00:a0:98:61:a7:c1, USB `usb_1_5`), Plex id 4 (00:a0:98:31:ab:d0, PCI `pci_0000_00_02_0`), ClaudeCode id 5 (00:a0:98:1e:c7:5c, NIC only). No GPU is isolated (`isolated_gpu_pci_ids` empty). Both B2 Cloud Sync tasks ended SUCCESS 2026-12-18 ~08:00 UTC, and `truenas-config.tar` in `vmstore/offsite-staging` was written 08:15 UTC the same day. Open alerts: only the ZFS feature-flag notice and a Dockhand update. Not readable by Claude: whether Big Boi boots UEFI (`disk.list_partitions` is denied to the read-only key).

### Swap steps (drafted 2026-12-23, not yet run)

Written to work without Claude, whose VM is down from step 3 to step 9. Checked live 2026-12-23: pool ONLINE and healthy, both B2 tasks SUCCESS and the config export written that morning; the only alerts are the ZFS feature-flag notice and a Dockhand update. First boot uses only what Big Boi needs: the i9-9900, the new RAM pair with XMP **off**, the X520, the boot NVMe and the five SSDs. The A380, the HBA and the old RAM pair go in later, each checked separately; four sticks get an overnight memtest before TrueNAS boots on them.

1. **Bench, before shutting anything down:** memtest has one clean pass (done 2026-12-23). X520 in PCIEX4 is detected. A spare SATA SSD shows up on each of SATA3 1, 2, 3, 4 and 5; the pool needs all five.
2. **Parts check:** five SATA data cables, two RM1000x SATA power cables, a place for SSD 5 (the case has 4 internal 2.5" positions), the case fans, the X520's full-height bracket, and a DAC that reaches the new case.
3. **Shut down:** download the config with the secret seed to the Mac (System → General Settings → Manage Configuration → Download File). Stop the VMs in the order ClaudeCode, Plex, HomeAssistant, then Shut Down. Unplug.
4. **Move:** the i9-9900 (fresh paste), the Patriot NVMe into M2P, the five SSDs onto SATA3 1-5 (not SATA3 0). Use only the RM1000x's own cables. Zigbee dongle into a rear USB port, DAC into one X520 port.
5. **BIOS, before TrueNAS boots:** load optimized defaults, then VT-x and VT-d on, Internal Graphics Enabled (default is Auto), PCIE x4 Switch on PCH Side, AC BACK on Always On (default is Always Off, so Big Boi would stay off after a power cut), SATA mode AHCI (RST off), XMP off, CSM left as it is, clock set. **All five 870 EVOs and the Patriot must be listed.** If any is missing, power off and fix it; don't boot TrueNAS.
6. **Boot** the Patriot (F12, the UEFI entry if there are two). BIOS set on the bench 2026-12-24 (F11a, i5-9400): optimized defaults, XMP off, Initial Display Output IGFX, Internal Graphics Enabled, AC BACK Always On, VT-d Enabled, AHCI; picture confirmed on the motherboard HDMI with the A380 fitted. Aaron wants Enhanced Multi-Core Performance Enabled (Tweaker; not set yet), so set it and recheck the rest once the i9-9900 is in. CSM is still Enabled; turn it off, with Above 4G Decoding on, only once Big Boi is confirmed to boot UEFI. The board clock should be UTC.
7. **Network, at the console:** `br0` still names `enp1s0`, which is gone. Configure network interfaces → `br0` → set its bridge member to the X520 port with the DAC → save, then apply, then persist. Keep 192.168.1.248/24. The web UI should answer at https://192.168.1.248:9443.
8. **Pool:** Storage shows `Big Boi` ONLINE with 5 disks. Don't upgrade its feature flags.
9. **VMs:** start ClaudeCode first, then ask Claude to check the rest. HomeAssistant may refuse to start until its USB device (was `usb_1_5`) is set to the dongle's new path. Plex needs VT-d and Internal Graphics on; its iGPU was `pci_0000_00_02_0`.

**Rollback:** the old board, SF750 and 82599EN stay intact. Put the NVMe, the five SSDs and a CPU (i9-9900 or i5-9400) back with the old RAM and move the DAC. If step 7 was saved, set `br0`'s member back to `enp1s0` at the console.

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
