---
date: 2026-11-30
type: research
system:
- '[[Home Assistant (integrations and automations)]]'
---

# Checked the StuckAtPrototype AirCube for Home Assistant use

Aaron asked about the AirCube from stuckatprototype.com, a candidate sensor for Poppy's room alongside the ones in [[2026-11-22 Checked the UniFi UP AirQuality sensor for Home Assistant use]].

**What it is** ([repo README](https://github.com/StuckAtPrototype/AirCube), Apache-2.0, read 2026-11-30): a USB-C desk monitor from a one-person maker in Texas, sold from USD 79 assembled or USD 39 as a populated PCB that needs a 3D-printed case. The shop page returned HTTP 429, so the Pro's price wasn't confirmed. It runs on an ESP32-H2 and has no screen, only one green-to-red LED. Base: ScioSense ENS161 (VOC level, eTVOC and an *estimated* eCO₂ derived from VOCs) and an ENS210 for temperature and humidity (about ±2 % RH typical per the [datasheet](https://www.mouser.com/datasheet/2/1081/ENS210-1984006.pdf)). Pro: the ENS161, plus a Sensirion SCD41 for true CO₂ (400–5,000 ppm), temperature and humidity (about ±6 % RH typical per [Sensirion](https://sensirion.com/products/catalog/SCD41)), and a VCNL4040 light sensor for LED dimming. Neither model has PM or NOx.

**Home Assistant:** Zigbee 3.0 or BTHome BLE. On ZHA, temperature, humidity and the Pro's CO₂ and illuminance use standard clusters. eCO₂, tVOC and VOC level sit on custom cluster 0xFC01 and need the repo's `zha/aircube.py` quirk in `custom_zha_quirks`, which HA here doesn't use yet. Z2M lists it ([page](https://www.zigbee2mqtt.io/devices/AirCube.html)), but the repo still ships an external converter. The firmware registers as a Zigbee **end device** (`ESP_ZB_DEVICE_TYPE_ED` in `firmware/main/zigbee.c`), so although it is mains-powered it won't route for the router-less ZHA network.

**Takeaway:** a poor fit for Poppy's room. It has no screen to read in the room, the Base's CO₂ is an estimate, and the Pro gets humidity from the SCD41 at ±6 % RH, too coarse for a 40–45 % target. It would also need a custom quirk and wouldn't help the mesh. Good value as a cheap open-source VOC/CO₂ desk indicator, nothing more.
