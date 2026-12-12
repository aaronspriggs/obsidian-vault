---
type: project
status: active
priority: high
system:
- '[[UniFi (UDM Pro)]]'
- '[[Home Assistant (integrations and automations)]]'
next_step: '2026-12-08: Aaron answered the review questions; plan updated. Open: identify .98 and .124 (unplug test, his wife''s Govee next) Build waits for Pillars 2 and 3.'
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
| Home (rename of "LAN") | 1, untagged | 192.168.1.0/24 | .1 | .6–.254 (unchanged) | Yes | "Ayo Rivah" (the existing SSID, kept): WPA2/WPA3 transition, 2.4/5/6 GHz |
| IoT | 20 | 192.168.20.0/24 | .1 | .10–.254 | Yes | "Ayo Rivah - IoT": WPA2 (old devices), 2.4/5 GHz |
| Cameras | 30 | 192.168.30.0/24 | .1 | .10–.254 | No | None of its own: a second password on the IoT SSID (PPSK) if UniFi allows it there, else a hidden SSID |
| Guest | 40 | 192.168.40.0/24 | .1 | .10–.254 | Yes, only | "Ayo Rivah - Guest": WPA2/WPA3, client isolation, QR code |
| WireGuard (exists) | — | 192.168.7.0/24 | .1 | .2–.254 | — | — |

Home keeps the existing "Ayo Rivah" (Aaron, 2026-12-08: "The main device network btw should just be 'Ayo Rivah'. Anything else get's the '- ***' Suffix"). So trusted devices don't rejoin; IoT devices move to "Ayo Rivah - IoT" one by one, and stragglers are found by listing Home's clients with `unifi-api`. Recommended last step: change the "Ayo Rivah" password once IoT is moved, so the ~30 IoT devices (and their vendors' clouds) no longer hold the Home password; the cost is every Home Wi-Fi device rejoining once. Home stays WPA2/WPA3 transition rather than WPA3-only for now: Sonos lists WPA3 for the Era 100 SL but not the One SL ([Sonos](https://support.sonos.com/en-us/article/supported-wifi-modes-and-security-standards-for-sonos-products)), and the Switch 2's WPA3 support isn't known. Three SSIDs in total.

### Who can reach what (zone policies)

- **Home** → everything (servers, IoT, cameras' UDM side). HA and Apple home hubs reach IoT devices because Home starts the connection and replies are allowed back.
- **IoT** → internet, DNS and NTP. To Home, nothing by default, with named exceptions only: Plex 192.168.1.116:32400 for smart TVs; HA 192.168.1.218 on the specific ports a device pushes to (found while moving each device, not opened in advance).
- **Cameras** → the UDM only (Protect). No internet. Scrypted and HA keep reading streams from Protect on the UDM, not from the cameras.
- **Guest** → internet only; guests can't see each other.
- **WireGuard** → Home, as today.
- **mDNS reflector** on Home and IoT only, so AirPlay, Cast, HomeKit and the Hue and printer discovery work across them.
- **IPS** gets IoT, Cameras and Guest added to its networks (they aren't inspected otherwise). A honeypot on IoT is cheap.

### Where each device goes

**Home (192.168.1.0/24), unchanged address or DHCP:** Nintendo Switch 2 (likely .178); Big Boi .248, HA .218, ClaudeCode .156, Plex .116, UniFi gear; phones, watches, iPads, Macs, `mbp-017446`; Apple TV ("Living-Room", wired and Wi-Fi), HomePod ("Kitchen"); Sonos (One SL and Era 100 SL: Kitchen and Cheryl's office wired, the living-room soundbar wired with its speakers wireless, the daughter's room Era 100 SL on Wi-Fi, .108); Denon "Living-Room-Speaker" and WiiM Mini (AirPlay targets, so with the media devices); PS5, Steam Deck, the ASRock desk PC (seen as `localhost-live`, a Fedora live USB); wall panel `hadashboard` .84; HDHomeRun .106 (Plex records from it and it discovers by broadcast).

**IoT (VLAN 20), about 30 Wi-Fi devices to rejoin:** Dyson ×2, Nest thermostat and Nest Hello, Google Nest/Home Minis ×2, Google devices .61, .67 (named "iPhone" in UniFi but a Google MAC; uploads about 11 GB a day, so likely a Nest camera) and .213, Amazon .56, Enphase Envoy, Meross garage door (fixed IP .40 today), Govee floor light in Aaron's office .51 (Shenzhen Intellirocks; confirmed 2026-12-08 by an unplug test), Dreame vacuum, Flo shutoff, Twinkly ×5, Litter Robot 4, ChargePoint, ESP device .134, Prusa MK4, Levoit humidifier, Withings BPM, ecobee ×2, Rachio, Aura frame, Canon printer (Aaron agreed on the condition that AirPrint keeps working from every phone and Mac; if it doesn't, it moves to Home), Hisense TV in the loft (likely .41), the Rivian (likely .60), his wife's Govee floor light (not yet matched), plus the wired Hue Bridge and Lutron hub. Nest cameras go here, not Cameras: they need Google's cloud until [the Protect migration](<Migrate cameras from Nest to UniFi Protect.md>).

**Cameras (VLAN 30):** the three G6 Instants (Loft .93, Poppy's Room .99, Downstairs .236; renamed by 2026-12-08), and every new Protect camera from the migration.

**HA follow-up when IoT moves:** integrations set up by IP (Hue, Lutron, Envoy, and any others found in HA's config entries) get the new address; reservations follow.

## Questions answered (Aaron, 2026-12-08)

1. Three G6 Instants: yes, two added; he renames them from the default.
2. Unknown clients, his best guesses: .41 the Hisense TV in the loft (upstairs AP fits); .60 possibly the ChargePoint, but the ChargePoint is already .129, and Aaron then said it's probably the Rivian (joins Wi-Fi in the garage, on and off; IoT, internet only for its updates); .98 and .124 maybe the Govee floor lights; an unplug test the same day showed Aaron's office lamp is .51, so .98 and .124 are still unknown (his wife's lamp is the next to test; only one Govee-made client is online); .178 the Switch 2; .213 one of the Google devices (bedroom speaker, office Nest Hub). Unconfirmed ones go to IoT regardless. To confirm one: unplug it and Claude checks which client drops.
3. Sonos: One SL and Era 100 SL; see Home above.
4. Printer on IoT: yes, if AirPrint keeps working from every device.
5. Names: "Ayo Rivah" for Home, "Ayo Rivah - <role>" for the rest.

## Decisions

- **2026-12-08, the decisions this draft rests on** are recorded in the parent project: layout C, flat names, rename every SSID with the old one running in parallel, media devices stay on Home. Guest network: yes (Aaron, 2026-12-08: "Ok lets make the guest network then"); the deciding reason was that under layout C a shared Home password puts strangers on the server network.
- **2026-12-08, VLAN ID = third octet** (Claude). Readable at a glance. Rejected: 10.x addressing, which would change every server's address for no gain.
- **2026-12-08, cameras get no internet** (Claude, for review). Protect cameras only need the UDM; cloud cameras stay on IoT until replaced.

## Open questions

- Turn on UniFi's **Test & Confirm** (Settings → High Availability → SafeOps → Connectivity Safeguards, off today) before the VLAN changes? It reverts a change if a device becomes unreachable after it. Its sibling Management VLAN Rollback does the same for VLAN changes. Noticed 2026-12-11.
- Does UniFi allow PPSK on the IoT SSID with one password per VLAN? Check on Network 11.1 before choosing between PPSK and a hidden camera SSID.
- Which HA integrations are configured by IP? List them through ha-mcp before the move.
