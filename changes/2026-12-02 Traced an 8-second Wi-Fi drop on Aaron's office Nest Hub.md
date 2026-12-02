---
date: 2026-12-02
type: research
system:
- '[[U7-Pro-Wall-Front]]'
- '[[UniFi (UDM Pro)]]'
---

# Traced an 8-second Wi-Fi drop on Aaron's office Nest Hub

Aaron saw the Google display in his office drop Wi-Fi for a few seconds at about 12:56 MST. It was a single client-side disconnect, not an AP or network fault. Nothing was changed.

## What was found

- The display is HA's Cast entity `media_player.aaron_office_photo_frame` (no area set). In UniFi it's an unnamed client, MAC 3c:8d:20:e2:14:fd (Google), DHCP 192.168.1.213 with no reservation, first seen 2025-03-09, always on U7-Pro-Wall-Front.
- UniFi (`unifi-api stat/user`, `stat/sta`): disconnected 19:56:02 UTC, re-associated 19:56:10 UTC, back on 5 GHz channel 149 at −50 dBm, satisfaction 100. HA marked the Cast entity unavailable 12:56:14 to 12:56:15 MST.
- The AP is healthy: uptime about 9.6 days (no reboot), 5 GHz channel utilisation 15%, and no other client on it re-associated at that moment.
- `stat/session` shows its previous session ran 8.4 days (from 2026-11-24 09:41 UTC). Over the 9 sessions since 2026-09-10 it reconnects every 1 to 26 days, most often around 02:40 to 04:20 MST, which looks like the Hub's overnight update or reboot window. Today's midday drop is the unusual one.
- HA's Cast entity also blips to unavailable for about 5 s most nights (02:34 to 04:37 MST) while UniFi kept one unbroken session, so those are Cast connection drops, not Wi-Fi.
- The read-only account can't read the disconnect reason: `stat/event` returns nothing on Network 10.6, and the v2 system-log path is POST-only.

## Outcome

No fix needed for one 8-second drop at strong signal. If it starts happening during the day more than once in a while, the next step is the UDM's system log (Client Connection events) for the disconnect reason, and a look at whether the AP band-steers it or the Hub roams.
