---
date: 2026-11-30
type: research
system:
- '[[TrueNAS SCALE (Big Boi)]]'
project: '[[Convert a 21.5-inch Retina 4K iMac into a display for the top of the 30U rack]]'
---

## What changed

Nothing bought or built. Aaron is weighing a $100 2019 21.5" Retina 4K iMac (iMac19,2, A2116: i5-8500, 8 GB, 1 TB Fusion with a failing HDD, Radeon Pro 560X) from Facebook Marketplace. He asked for two plans with parts lists (2026-11-30): (1) the best-possible upgraded iMac, with macOS, OpenCore Legacy Patcher (OCLP) and Linux compared; (2) the parts to drive its panel as an external display at factory brightness. His constraints (2026-11-30): upgrade budget "best possible with options"; display parts **plug-and-play only**, no soldering; Linux would be a **homelab node**. The two plans are alternatives for one unit, since the conversion removes the logic board, except where they merge (branch A below).

## Why

The project's donor was a $190 2017. This unit is cheaper and its logic board is worth more, so the choice between keeping it as a Mac and converting it needed both options costed. Prices marked "not checked" were not sourced in this session.

## How (research and sources)

### Facts this rests on

[EveryMac](https://everymac.com/systems/apple/imac/specs/imac-core-i5-3.0-21-inch-aluminum-retina-4k-early-2019-specs.html): stock i5-8500, with an i7-8700 as Apple's only CPU option (+$200); the CPU sits in an LGA1151 socket; 2 SO-DIMM slots, Apple max 32 GB; a SATA 2.5" bay plus a PCIe blade SSD connector (the 1 TB Fusion is a 32 GB blade plus a 1 TB HDD); Radeon Pro Vega 20 was a +$350 option; 802.11ac and Bluetooth 4.2; gigabit Ethernet; 500 nits. No T2 chip. Blade slot: PCIe 3.0 x4, NVMe, takes M.2 drives through an adapter on macOS 10.13 or later ([listing](https://www.avenue-mac.com/en/product-page/adaptateur-ssd-pcie-m-2-pour-apple-macbook-pro-r%C3%A9tina-macbook-air-imac)). [OWC](https://eshop.macsales.com/shop/memory/imac-2019-21.5-inch) sells 64 GB (2×32 GB) for this model. RAM is behind the logic board ([iFixit](https://www.ifixit.com/Guide/iMac+Intel+21.5-Inch+Retina+4K+Display+2019+RAM+Replacement/136306)); every upgrade starts with removing the display.

Panel: the 2019 assembly (Apple 661-12564) is listed as LM215UH1(SD)(B1) or YH215UHD(SD)(A1) ([Bliss](https://www.blisscomputers.net/apple-imac-21-5-early-2019-a2116-lm215uh1-sd-b1-4k-retina-display-661-12564-364140/)), but an [eBay.de listing](https://www.ebay.de/itm/364090657515) sells an A2116 panel as LM215UH1 SD **B2**. The printed label decides the board.

### Plan 1: the upgraded iMac

| Part | Best possible | Options | Price |
| --- | --- | --- | --- |
| CPU | i9-9900 (non-K, 65 W, 8C/16T; the same chip as Big Boi) | i7-8700 (Apple's own option, safest firmware-wise); i7-9700 (8C/8T, cooler than the i9); i9-9900T (35 W, coolest, slower). No K/KF parts: 65 W chassis limit ([Notebookcheck](https://www.notebookcheck.net/The-21-5-inch-iMac-unofficially-supports-up-to-Intel-Core-i9-processors-surpasses-the-24-inch-iMac-with-an-Apple-M1-SoC.544036.0.html)). 9th-gen chips rest on forum reports ([MacRumors list](https://forums.macrumors.com/threads/2019-imac-21-5-cpu-upgrade-list-of-compatible-cpus.2350529), [iFixit](https://www.ifixit.com/Answers/View/577693/Change+cpu+iMac+2019+from+i5+8500+to+i9)); one thread warns the i9 runs hot in this chassis | not checked |
| RAM | 64 GB, 2×32 GB DDR4-2666 SO-DIMM | 32 GB (Apple's official max) | not checked |
| Boot SSD | 2 TB M.2 NVMe on a blade-slot adapter (PCIe 3.0 x4, so a Gen3 drive with DRAM is enough) | 1 TB | not checked |
| SATA bay | 2.5" SATA SSD as a second volume, or empty | | not checked |
| Teardown | display adhesive strips for the 2019 21.5", opening wheel, thermal paste | | not checked |
| GPU | Vega 20 logic board (Apple's option) moves the CPU and RAM across | keep the 560X | not checked |

Checks at teardown: the adapter and a 2280 drive fit beside the board; fans behave normally after the HDD comes out.

**OS paths:**

- **macOS Sequoia 15 (native):** fully supported, Fusion Drive included. Apple usually patches the release two behind for about a year after a new one, so fixes likely end around fall 2027 (Apple's pattern, not a commitment).
- **macOS Tahoe 26 via OCLP:** Apple dropped iMac19,2 from Tahoe. OCLP's tracking issue [#1167](https://github.com/dortania/OpenCore-Legacy-Patcher/issues/1167) lists it, says "Graphics drivers have not been dropped", marks iMac19,x audio as solved, and says Tahoe no longer supports Fusion Drives ("appear as split volumes"), so replace the Fusion first. Tahoe support is only in the 3.0.0 pre-release (latest 3.0.0-rc.5, 2026-10-28, which warns of "instability, system crashes, and potential data loss"); the latest stable, 2.5.1 (2026-09-19), stops at Sequoia ([releases](https://github.com/dortania/OpenCore-Legacy-Patcher/releases)). Tahoe is the last Intel macOS; macOS 27 is Apple silicon only ([TechRadar](https://www.techradar.com/computing/mac-os/its-official-your-intel-mac-wont-get-macos-27-with-macos-tahoe-26-marking-the-end-of-an-era)), so nothing patches past 26. Tahoe's patches on this model last only as long as OCLP keeps up; Linux is the only path with open-ended security support.
- **Linux homelab node (Debian or Proxmox VE):** no T2, so a stock kernel and installer work; wired Ethernet makes the Broadcom Wi-Fi irrelevant; fans run through `applesmc` (`mbpfan` for curves). Unverified and decisive: power-on after a power cut. Older Intel Macs do it with `setpci -s 0:1f.0 0xa4.b=0` at every boot ([macfreek](http://www.macfreek.nl/memory/Reboot_Mac_running_Linux_after_power_failure)); nobody documents the 300-series chipset in this iMac. Test it before relying on it: read the register, set it, pull the plug. Big Boi's 2026-11-08 decision (stay on TrueNAS VMs) says to revisit Proxmox "if a second compute box is added"; this would be that box. Before choosing it as a node, compare idle watts (not measured) against a used M1 Mac mini or a 1-litre business mini PC (prices not checked).

### Plan 2: the panel as a display at factory brightness

No aftermarket LM215UH1 board is shown to reach the stock 500 nits, and the only measured route to near-stock brightness needs soldering (below). So plug-and-play and factory brightness are only both met by keeping Apple's logic board.

- **A. Keep the logic board (plug-and-play, factory brightness).** Apple's own backlight driver keeps 500 nits. The upgraded iMac shows dashboards itself (a browser kiosk on Linux or macOS), and can also receive AirPlay ([Apple](https://support.apple.com/108046/): Macs "introduced in 2018 or later" on macOS Monterey or later receive from iPhone, iPad and Mac) or [Luna Display](https://shop.astropad.com/products/luna-display) Mac-to-Mac ($89.99 list, $71.99 on sale; one report says the secondary iMac runs non-Retina). Target Display Mode is not an option ([Apple](https://support.apple.com/en-us/105126): 2009 to mid-2014 iMacs only). Cost: Plan 1's parts, nothing more. Limit: no real HDMI or DP input, so a KVM or server console can't feed it. AirPlay and Luna need the iMac on macOS, so they end with Sequoia's security updates (about fall 2027) or depend on OCLP; on Linux, the screen shows only what the iMac itself renders, such as a kiosk browser.
- **B. Driver board, plug-and-play, brightness unproven.** B1 panel: the R9513 kit ($87.50, AliExpress) or an Amazon SDB1 kit, which can be returned if dim (prices not checked). [Macfixit's A1418/A2116 kit](https://www.macfixit.com.au/products/21-5-display-driver-board-convert-imac-21-2015-2019-into-an-external-4k-monitor) ($299 AUD, 12 V 5–8 A adapter included, USB-C/DP only at 3840×2160, no audio) lists a "backlight power socket"; ask them what it is and what brightness the kit measures. Before buying any board, ask: measured nits at maximum OSD brightness on LM215UH1-SDB1, and SD B2 support. Gate: meter the running iMac at full white and full brightness before teardown (phone lux app, fixed distance), test the board on the bare panel with OSD and the BetterDisplay DDC range at maximum, and return it if it falls clearly short.
- **C. Driver board plus an external constant-current backlight driver.** This is the only aftermarket route with measured gains (27" R1811: 332 nits on board, 461 with a DZ-LP0818, [MacRumors](https://forums.macrumors.com/threads/display-brightness-of-my-old-imac.2366331/page-2)). It needs soldering (an unpopulated JP2 header, unconfirmed on the R9513), and no LED string spec for this panel is published. Ruled out by Aaron's plug-and-play answer; listed so the trade-off is visible.

## How to verify / roll back

Research only; nothing to roll back. Prices marked "not checked" need checking before ordering, and the B1/B2 panel label, blade-adapter fit, CPU temperatures and the Linux power-on register are checked at teardown or first boot.
