---
status: active
category: network
ip: 192.168.1.39
last_verified: 2026-12-11
notion_id: 3087ae76-22ba-81d5-bf99-fcd0188eb136
---

WiFi access point (wall-mounted, front). Uplinked to [USW Enterprise 48 PoE](<USW Enterprise 48 PoE.md>) port 30 via 2.5 GbE (since the 30U cutover, 2026-11-23).

## Overview

Wall-mounted WiFi 7 access point, front of home.

## Hardware

- **Model:** UniFi U7 Pro Wall (UniFi model code U7PIW)
- **Mounting:** the stock aluminium bracket screws straight onto a US single-gang box with the two included 6-32 screws (method C in the [installation guide](https://dl.ui.com/qig/u7-pro-wall/#C)); no adapter needed. Methods A and B are wall anchors and screws.
- **IP Address:** 192.168.1.39
- **Uplink:** 2.5 GbE to USW Enterprise 48 PoE, port 30 (verified via UniFi API 2026-12-11)
- **Firmware:** 8.8.16.20189 (2026-12-11). IP by DHCP (controller-managed). PoE 8.8 W from the switch (2026-12-11).

## Radio Configuration (verified via UniFi API 2026-09-28)

- Widths: 2.4 GHz 20 MHz, 5 GHz 40 MHz, 6 GHz 160 MHz. Channels on **auto**; on 2026-09-28: 6 / 40 / 117.
- SSID: **Ayo Rivah** (the only SSID, on all three APs): 2.4 + 5 + 6 GHz, WPA2/WPA3 transition, PMF optional, not hidden. Passphrase in 1Password, never here.

## Physical Location

First floor, front of house — home office.

## Open work

![[Projects.base#Open for this system]]

## Runbooks

![[Runbooks.base#For this system]]

## Recent changes

![[Changes.base#For this system]]
