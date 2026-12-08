---
type: project
status: active
priority: high
system:
- '[[UniFi (UDM Pro)]]'
- '[[Home Assistant (integrations and automations)]]'
next_step: '2026-12-08: addressing plan drafted (below) for Aaron to review. Waiting on Aaron: the Questions list, then the final SSID names. Build waits for Pillars 2 and 3 per the architecture order.'
parent: '[[Design and build the home network architecture]]'
---

# Segment the home network into home, IoT, camera and guest networks

## Goal

Pillar 4 of [Design and build the home network architecture](<Design and build the home network architecture.md>): move IoT devices, cameras and guests off the flat 192.168.1.0/24 so a compromised cloud gadget can't reach the servers (hardening finding 1), without breaking what the household uses every day.

## Status

2026-12-08: addressing plan drafted from the decisions made that day (layout C, rename every SSID, media devices stay trusted, guest network yes) and the live client list (`unifi-api stat/sta rest/user`, 88 clients seen in the last 30 days). Not reviewed by Aaron yet. Nothing built. Per the architecture order this is built after DNS (Pillar 2) and TLS (Pillar 3).

## Plan (draft for review)

### Networks

VLAN ID matches the third octet, so the number says the network. Home keeps the untagged default network, so servers and UniFi gear don't change.

| Network | VLAN | Subnet | Gateway | DHCP pool | Internet | SSID (working name) |
| --- | --- | --- | --- | --- | --- | --- |
| Home (rename of "LAN") | 1, untagged | 192.168.1.0/24 | .1 | .6–.254 (unchanged) | Yes | "Ayo Rivah - Home": WPA3, PMF required, 2.4/5/6 GHz |
| IoT | 20 | 192.168.20.0/24 | .1 | .10–.254 | Yes | "Ayo Rivah - IoT": WPA2 (old devices), 2.4/5 GHz |
| Cameras | 30 | 192.168.30.0/24 | .1 | .10–.254 | No | None of its own: a second password on the IoT SSID (PPSK) if UniFi allows it there, else a hidden SSID |
| Guest | 40 | 192.168.40.0/24 | .1 | .10–.254 | Yes, only | "Ayo Rivah - Guest": WPA2/WPA3, client isolation, QR code |
| WireGuard (exists) | — | 192.168.7.0/24 | .1 | .2–.254 | — | — |

The old "Ayo Rivah" keeps running on Home while devices move, then is switched off (decided 2026-12-08). Four SSIDs at once is the practical ceiling for beacon overhead; three after the old one goes.

### Who can reach what (zone policies)

- **Home** → everything (servers, IoT, cameras' UDM side). HA and Apple home hubs reach IoT devices because Home starts the connection and replies are allowed back.
- **IoT** → internet, DNS and NTP. To Home, nothing by default, with named exceptions only: Plex 192.168.1.116:32400 for smart TVs; HA 192.168.1.218 on the specific ports a device pushes to (found while moving each device, not opened in advance).
- **Cameras** → the UDM only (Protect). No internet. Scrypted and HA keep reading streams from Protect on the UDM, not from the cameras.
- **Guest** → internet only; guests can't see each other.
- **WireGuard** → Home, as today.
- **mDNS reflector** on Home and IoT only, so AirPlay, Cast, HomeKit and the Hue and printer discovery work across them.
- **IPS** gets IoT, Cameras and Guest added to its networks (they aren't inspected otherwise). A honeypot on IoT is cheap.

### Where each device goes

**Home (192.168.1.0/24), unchanged address or DHCP:** Big Boi .248, HA .218, ClaudeCode .156, Plex .116, UniFi gear; phones, watches, iPads, Macs, `mbp-017446`; Apple TV ("Living-Room", wired and Wi-Fi), HomePod ("Kitchen"); Sonos (4 wired, 4 Wi-Fi); Denon "Living-Room-Speaker" and WiiM Mini (AirPlay targets, so with the media devices); PS5, Steam Deck, the ASRock desk PC (seen as `localhost-live`, a Fedora live USB); wall panel `hadashboard` .84; HDHomeRun .106 (Plex records from it and it discovers by broadcast).

**IoT (VLAN 20), about 30 Wi-Fi devices to rejoin:** Dyson ×2, Nest thermostat and Nest Hello, Google Nest/Home Minis ×2, Google devices .61, .67 (named "iPhone" in UniFi but a Google MAC; uploads about 11 GB a day, so likely a Nest camera) and .213, Amazon .56, Enphase Envoy, Meross garage door (fixed IP .40 today), Govee .51 (Shenzhen Intellirocks is Govee's maker), Dreame vacuum, Flo shutoff, Twinkly ×5, Litter Robot 4, ChargePoint, ESP device .134, Prusa MK4, Levoit humidifier, Withings BPM, ecobee ×2, Rachio, Aura frame, Canon printer, plus the wired Hue Bridge and Lutron hub. Nest cameras go here, not Cameras: they need Google's cloud until [the Protect migration](<Migrate cameras from Nest to UniFi Protect.md>).

**Cameras (VLAN 30):** the G6 Instants, and every new Protect camera from the migration.

**HA follow-up when IoT moves:** integrations set up by IP (Hue, Lutron, Envoy, and any others found in HA's config entries) get the new address; reservations follow.

## Questions for Aaron

1. **Three G6 Instants?** UniFi shows three Wi-Fi clients named `g6-instant` (.93, .99, .236). The vault knows one (.99, MAC 90:41:b2:38:9a:10). Did two more get added, or is something else using that name?
2. **Unknown clients** (live 2026-12-08, all on Wi-Fi): .41 Wistron NeWeb module, upstairs AP, streams about 0.6 GB a day, UniFi files it with the TVs (a smart TV or Roku-type box?); .60 u-blox module (embedded gear such as an EV charger or appliance); .98 Chongqing Fugui and .124 (no maker listed), both on the front AP and in the same UniFi category; .178, back wall AP, Wi-Fi 6, UniFi files it with the game consoles (a Switch?); .213 Google. Anything unidentified goes to IoT.
3. **Sonos and WPA3.** The Home SSID is planned WPA3 with PMF required (finding 9). Older Sonos models may not join WPA3-only. The four Wi-Fi Sonos need checking (models in the Sonos app); if any can't, Home stays WPA2/WPA3 transition or they get wired.
4. **Printer on IoT?** Printing from Macs and phones would cross networks through the mDNS reflector. Usually works; it's on the before-and-after test list.
5. **SSID base name.** Keep "Ayo Rivah - …", or a new base name while everything is being renamed anyway.

## Decisions

- **2026-12-08, the decisions this draft rests on** are recorded in the parent project: layout C, flat names, rename every SSID with the old one running in parallel, media devices stay on Home. Guest network: yes (Aaron, 2026-12-08: "Ok lets make the guest network then"); the deciding reason was that under layout C a shared Home password puts strangers on the server network.
- **2026-12-08, VLAN ID = third octet** (Claude). Readable at a glance. Rejected: 10.x addressing, which would change every server's address for no gain.
- **2026-12-08, cameras get no internet** (Claude, for review). Protect cameras only need the UDM; cloud cameras stay on IoT until replaced.

## Open questions

- Does UniFi allow PPSK on the IoT SSID with one password per VLAN? Check on Network 11.1 before choosing between PPSK and a hidden camera SSID.
- Which HA integrations are configured by IP? List them through ha-mcp before the move.
