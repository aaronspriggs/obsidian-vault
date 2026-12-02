---
type: project
status: active
priority: medium
system:
- '[[Home Assistant (integrations and automations)]]'
next_step: '2026-12-02: waiting on Aaron for these answers: which PC this is (Loft PC note or a different machine), whether HDMI 4 is the PC plugged in directly right now, the Apple TV and Switch takeover policy, why the Bravia integration was ignored in 2025-03, a slot for the HomeKit wake test, and how files reach the PC (SSH key from this VM, which is Tier 3, or one-liners he runs). Then Claude runs the wake test and builds Phase 2.'
---

## Goal

When the gaming PC (Bazzite) or the PS5 wakes, Home Assistant turns the living-room Sony X95K on and switches it to HDMI 4. When the device sleeps, HA turns the TV off, but only if nothing else is using it. Both devices should behave the same way, without HDMI-CEC from the PC: its GPU's native HDMI has no CEC. Aaron's plan came from a claude.ai handoff on 2026-12-02. This note holds the plan from here on.

## Status (2026-12-02)

Planning. Nothing has been built or changed. Checked live today:

- **HA is HA OS**, so add-ons are available, and Mosquitto is already installed and running. That answers the handoff's install-type question, and Phase 4 doesn't need a new broker.
- **The TV is already in HA through HomeKit Controller** as `media_player.living_room_tv_television`. It supports turn on, turn off and select source. Its `source_list` includes the exact string `HDMI 4`. It pushes state, and its `source` attribute reported `HDMI 4` during sessions on 2026-12-01 at 22:08 and 2026-12-02 at 08:31. `media_player.living_room_tv` is the Google Cast entity, not a duplicate to target.
- **The Bravia integration entry (`braviatv`, XR-75X95K) has been ignored since about 2025-03-26.** Android TV Remote was ignored on 2026-10-15 in the HA tidy-up. The vault doesn't say why Bravia was ignored.
- **There's no IR blaster in HA.** `remote.living_room` is the Apple TV integration's remote.
- **UniFi sees MAC `30:56:0F:AB:05:2E` as a wired client**, hostname `localhost-live`, last seen 2026-12-02 09:36. The TV left HDMI 4 at 09:30. The PS5 (`78:c8:81:d1:83:8b`, Sony Interactive) is wired, last seen 2026-12-01 21:49. Neither has a DHCP reservation.
- **The PC's identity is unconfirmed.** [Loft PC](<../systems/Loft PC.md>) says RX 9070, Wi-Fi, in the loft. The handoff says RX 9070 XT, Ryzen 5 3600, B550I, wired, living room. No System note changes until Aaron says which.
- The OREI BK-401 switch hasn't arrived. The PC parts (Phases 1 to 3) don't depend on it.

## Plan

Phases follow the handoff, changed where the live checks above settled something.

**Phase 0, BK-401 bring-up (when it arrives).** Record which ports the PC and PS5 use. Check 4K120, HDR and VRR through the switch and the 10 ft in-wall run for both devices; on a dropout, plug the device straight into the cable to tell switch from cable. Test auto switching (hold INPUT for 3 s): does it follow each device on wake and away from it on sleep? It detects a source by the HDMI +5V line, so a device that keeps 5V in standby defeats it. Test PS5 CEC through the switch (HDMI Device Link plus BRAVIA Sync); the BK-401 manual doesn't mention CEC. Then decide: drive the PS5 through HA (recommended, and the only option if CEC fails) or keep PS5 CEC; and rely on auto switching or add an IR blaster (none in HA today).

**Phase 1, TV control: use the existing HomeKit entity.** Test from standby: `media_player.turn_on`, then `select_source: HDMI 4`, and time both. If HomeKit can't wake the TV from standby reliably, check the TV's Remote start setting, then fall back to the Bravia integration (un-ignore it, PSK auth, DHCP reservation for the TV).

**Phase 2, HA logic (Tier 1: new scripts, helpers and automations).**
- `script.gaming_device_awake` (field `device`: `pc` or `ps5`). If the TV is off, turn it on, wait for `on` (about 20 s, one retry), then `select_source: HDMI 4`, and re-send once after about 2 s. If IR control is in use, send the BK-401 IN code for that device.
- `script.gaming_device_asleep` turns the TV off only if all of these are true: the TV is on, its source is `HDMI 4`, and the other gaming device isn't awake. Optionally add a 30 to 60 s delay that's cancelled if either device wakes. If the other device is awake and IR is in use, switch the BK-401 to it instead of turning the TV off.
- `input_boolean.gaming_pc_awake`, set by a webhook automation (`local_only: true`; payload `event`: `boot`, `resume` or `suspend`). The webhook ID goes in a 1Password item that Aaron stores; the repo holds only an `.example`.
- Optional: a Ping sensor on the PC's IP to correct the boolean if a webhook is missed. Not a trigger, because it's too slow.

**Phase 3, PC side.** Compare existing agents before building: go-hass-agent and LNXlink (both report Linux power state to HA, and either could run without layering packages) against three small systemd units in `/etc/systemd/system/` that POST to the webhook. The requirements the choice has to meet: the suspend event must reach HA *before* the PC sleeps; the resume event must arrive within seconds; nothing may block sleep when HA is down; and it has to survive Bazzite updates (`/usr` is read-only, `/etc` persists). Custom-unit outline: `tv-sync-suspend.service` (`Before=sleep.target`, short curl timeout), `tv-sync-resume.service` (`After=` the suspend targets, curl retried for about 30 s), `tv-sync-boot.service` (`After=network-online.target`), plus `/etc/tv-sync/notify.sh` and `/etc/tv-sync/env` (mode 600). Files go in `~/homelab` first and into `deployed.tsv`. Leave `fix-gpp0-wake.service` (the B550 GPP0 wake fix) alone.

**Phase 4, PS5 (if Phase 0 picks HA).** Install the `ps5-mqtt` add-on (Tier 2), choosing whichever fork is maintained at the time, and pair it. Then AWAKE calls the awake script with `device: ps5`, STANDBY calls the asleep script, and PS5 HDMI Device Link is turned off.

**Phase 5, stretch (only if Aaron wants it).** The Steam button re-asserts the input; TV off puts the PC to sleep; Wake-on-LAN for the PC from HA (wired, so WoL is possible; check `ethtool` Wake-on).

**Acceptance tests:** from the handoff. (1) Steam button from TV standby gives TV on, HDMI 4, Gaming Mode in about 10 s. (2) PC wake while on the Apple TV follows the takeover policy. (3) PC sleep turns the TV off. (4) PC sleep while the Apple TV is playing leaves the TV on HDMI 2. (5) PS5 awake and PC sleeps: the TV stays on. (6) PC awake and PS5 wakes: HDMI 4 stays, the BK-401 moves to the PS5. (7) PC reboot fires the boot webhook. (8) HA down: the PC sleeps and wakes normally. (9) 4K120, HDR and VRR through the BK-401 for 30 minutes on both devices. (10) Sonos Arc Ultra still plays 5.1 after an HA power-on.

**Rollback:** disable the PC units and delete `/etc/tv-sync/`; disable the HA automations; re-enable PS5 HDMI Device Link and BRAVIA Sync; set the BK-401 input by hand.

## Decisions

- **2026-12-02 (Claude): control the TV through the existing HomeKit Controller entity, not the Bravia integration, pending the standby-wake test.** It already pushes power state and current source, which is everything the asleep-script guards need. It needs no PSK setup and no polling; the HA docs warn that Bravia polling can raise standby draw to about 15 W. Bravia stays the fallback if HomeKit can't wake the TV from standby.
- **2026-12-02 (Claude): no Bravia or IR-blaster questions for Aaron yet.** HA OS and Mosquitto are confirmed live, Bravia polling is moot with HomeKit, and an IR blaster is needed only if Phase 0 shows auto switching doesn't follow both devices.

## Open questions

- Is the gaming PC the [Loft PC](<../systems/Loft PC.md>), moved and now wired, or a different machine? The 2026-11-08 Big Boi notes also mention a Ryzen 9 5900X in "the gaming PC".
- Is HDMI 4 currently the PC, plugged straight into the TV? If so, the PC flow can be built and tested before the BK-401 arrives.
- Should waking a gaming device take the TV away from the Apple TV or Switch if someone's watching?
- Why was the Bravia integration ignored in 2025-03?
- How do files reach the PC: an SSH key from the ClaudeCode VM (Tier 3) or one-liners Aaron runs?
- BK-401 ports for the PC and PS5 (when it arrives).
