---
status: active
category: hardware
ip: 192.168.1.12
last_verified: 2026-09-29
notion_id: 3e97ae76-22ba-81d7-a7ef-fb001fab72f6
---

Rack UPS, adopted in UniFi. NUT server on; TrueNAS shuts down 300 s after on-battery (configured 2026-09-29, untested; BIOS auto-power-on not set yet). 110 W load, ~1 h runtime.

## Overview

UniFi UPS 2U in the rack (216 Wh, 1,500 VA / 1,000 W; about 2.3 min at full load, 8 min at half load, per the purchase research). The goal is a clean shutdown of Big Boi on power loss, not long runtime. Installed by Aaron; adopted into UniFi Network and visible in HA through the UniFi integration (verified 2026-09-28).

## Access

- Managed in UniFi Network on the UDM Pro ([https://192.168.1.1](https://192.168.1.1/)). IP 192.168.1.12 (**static on the device since 2026-09-29**, gateway .1, DNS 1.1.1.1; it sits inside the LAN DHCP pool .6–.254, low conflict risk since the UDM checks for in-use addresses), MAC 1c:0b:8b:3a:f7:13, uplinked to **UDM Pro port 8** at 100 Mb. Model code USWDA25. **NUT server enabled 2026-09-29** on TCP 3493; UPS name `unifiups`. Credentials in 1Password "UPS 2U - NUT". Unlike stock NUT, reading variables (`LIST VAR`) needs a login (anonymous gets ERR ACCESS-DENIED); `LIST UPS` works anonymously. The UniFi API shows 8 outlets, all on and unnamed, with no battery/load data.
- HA (UniFi integration, verified live 2026-11-11): `device_tracker.ups_2u`, `sensor.ups_2u_state`, `update.ups_2u`, plus UPS sensors `sensor.ups_2u_battery_level` (100), `sensor.ups_2u_battery_runtime` (4041 s), `sensor.ups_2u_output_power` (110 W), `_output_current`, `_output_voltage`, `_output_power_factor` and `_bypass_voltage` (124.3 V). The integration now documents these for UniFi UPS devices ([HA docs](https://www.home-assistant.io/integrations/unifi)); this replaces the 2026-09-28 finding that HA saw device health only. There is still no explicit on-battery entity; whether `_bypass_voltage` drops on mains loss is untested. `sensor.ups_2u_uptime` reads 2026-11-05T10:09Z, so the UPS restarted on 2026-11-05 (cause not recorded).

## Config

- Firmware 1.6.1.413 (current, auto-update off). Up since 2026-08-04.
- **Graceful shutdown configured 2026-09-29, partly tested** (a 30 s mains pull was ridden out correctly; full shutdown/restart not yet tested): TrueNAS UPS service runs as NUT secondary (Slave) to `unifiups@192.168.1.12:3493` over TLS and shuts Big Boi down 300 s after the UPS goes on battery (Power Off UPS off). Big Boi's BIOS is not yet set to power on after AC loss, so after a shutdown it stays off until someone presses the power button. TrueNAS UPS graphs stay empty because UniFi denies anonymous reads. Details: Changes "UPS 2U NUT server enabled; TrueNAS UPS service configured as NUT secondary".
- **Topology (web search, 2026-12-07):** line-interactive; simulated sine wave on battery; transfer 6 ms typical, 10 ms max; 1,440 VA / 1,000 W ([UI tech specs](https://techspecs.ui.com/unifi/integrations/ups-2u-us), as quoted by search results; not read directly). Whether it does AVR boost/buck isn't stated in what was found.
- **Outlet split:** 4 battery-backup + surge outlets and 4 surge-only outlets, all NEMA 5-15R, on one non-removable 5-15P input cord ([Adorama listing](https://www.adorama.com/ubups2uus.html), matching other resellers; not yet confirmed on the [UI tech specs page](https://techspecs.ui.com/unifi/integrations/ups-2u-us)). Surge-only outlets get no battery power in an outage but share the UPS's single 15 A input cord. **Rack circuit (Aaron, 2026-11-12):** the rack has a dedicated 20 A circuit with no other outlets on that breaker; the UPS's 5-15P cord still caps everything fed through the UPS at 15 A. Planned 30U rack: the Denon AVR-S970H (460 W rated) goes on a surge-only outlet (the Isobar idea was dropped 2026-11-12).
- **Battery outlets (Aaron, 2026-11-23, 30U rack):** one battery outlet feeds the [USP PDU Pro](<USP PDU Pro.md>), and every other device in the rack plugs into the PDU, so the whole rack is on battery; three battery outlets are free. 160 W output, 93% battery and 47.5 min runtime right after the cutover. The CenturyLink ONT is outdoors and **not** on the UPS, so internet drops immediately on a power cut.
- **Measured load (UniFi UI, 2026-09-29):** 110 W / 1000 W (11%), 0.89 A, battery 100%, mode Line. UniFi estimates **1 h 7 min runtime at this load**, far more than the purchase-research figures suggested.
- **UniFi-side shutdown settings (2026-09-29):** Safe Shutdown trigger point = 5 min runtime remaining; Safe Shutdown Pairing: UDM Pro not paired; Power Cycle on Restore: off. Whether the trigger point also raises LB/FSD to NUT clients is unconfirmed.

## Dependencies

Protects everything in the 30U rack through the PDU Pro (2026-11-23). The Upstairs Flex is on its own adapter on a house outlet, so it isn't, except that it falls back to PoE+ from the Enterprise 48 when that outlet loses power. The whole TrueNAS → switch → UDM Pro → UPS path is on battery, so network NUT keeps working during an outage.

## Decisions

- **2026-03-03:** chose the UniFi UPS 2U for the rack; the aim is graceful shutdown rather than runtime.

## Related

Project: "Rack Infrastructure — UPS + Power Management".

## Open work

![[Projects.base#Open for this system]]

## Runbooks

![[Runbooks.base#For this system]]

## Recent changes

![[Changes.base#For this system]]
