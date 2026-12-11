---
status: active
category: network
ip: 192.168.1.39
last_verified: 2026-12-11
notion_id: 3087ae76-22ba-81d5-bf99-fcd0188eb136
---

WiFi access point in Aaron's office, on a single-gang low-voltage box since 2026-12-11. Uplinked to [USW Enterprise 48 PoE](<USW Enterprise 48 PoE.md>) port 30 via 2.5 GbE (since the 30U cutover, 2026-11-23).

## Overview

WiFi 7 access point for the front of the main floor, wall-mounted in Aaron's office.

## Hardware

- **Model:** UniFi U7 Pro Wall (UniFi model code U7PIW)
- **Mounting (2026-12-11):** a vertical new-work low-voltage bracket, open through. The AP hangs on the U7 Pro Wall Table Stand's plastic insert, which Aaron drilled for the box's 6-32 screws and a cable hole, because the stock aluminium bracket had been thrown out. The stock bracket would screw straight onto the box with its two included 6-32 screws (method C in the [installation guide](https://dl.ui.com/qig/u7-pro-wall/#C)). If the insert fails, the printed replacement is in the repo ([project](<../projects/Design and print a single-gang bracket for the U7 Pro Wall.md>)).
- **Cabling:** the only run in that box, Enterprise 48 port 30 (patch B15). Re-terminated at the wall end on 2026-12-11; the box's other three runs were pulled out for reuse elsewhere (Aaron).
- **IP Address:** 192.168.1.39
- **Uplink:** 2.5 GbE to USW Enterprise 48 PoE, port 30 (verified via UniFi API 2026-12-11)
- **Firmware:** 8.8.16.20189 (2026-12-11). IP by DHCP (controller-managed). PoE 8.6 W from the switch (2026-12-11, after remounting).

## Radio Configuration (verified via UniFi API 2026-09-28)

- Widths: 2.4 GHz 20 MHz, 5 GHz 40 MHz, 6 GHz 160 MHz. Channels on **auto**; on 2026-09-28: 6 / 40 / 117.
- SSID: **Ayo Rivah** (the only SSID, on all three APs): 2.4 + 5 + 6 GHz, WPA2/WPA3 transition, PMF optional, not hidden. Passphrase in 1Password, never here.

## Physical Location

First floor, front of house, Aaron's office: on the wall box (the office's other run, on the opposite wall, feeds the desk USW Flex 2.5G 5).

## Open work

![[Projects.base#Open for this system]]

## Runbooks

![[Runbooks.base#For this system]]

## Recent changes

![[Changes.base#For this system]]
