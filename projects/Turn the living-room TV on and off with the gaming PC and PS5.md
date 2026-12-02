---
type: project
status: active
priority: medium
system:
- '[[Home Assistant (integrations and automations)]]'
- '[[Gaming PC (Bazzite)]]'
next_step: '2026-12-02: Aaron creates a 1Password item in Homelab - Claude holding a random webhook ID and gives Claude the item ID, with a yes for the webhook automation (Tier 3, token). Then Claude tests the automation with a suspend POST while the TV is off, and in a session with Aaron in the room runs script.gaming_device_awake (HomeKit standby wake) and has him deploy tv-sync from the paste block.'
---

## Goal

When the gaming PC (Bazzite) or the PS5 wakes, Home Assistant turns the living-room Sony X95K on and switches it to HDMI 4. When the device sleeps, HA turns the TV off, but only if nothing else is using it. Both devices should behave the same way, without HDMI-CEC from the PC: its GPU's native HDMI has no CEC. Aaron's plan came from a claude.ai handoff on 2026-12-02. This note holds the plan from here on.

## Status (2026-12-02)

HA scripts and helpers are built, the PC units are in the repo, and nothing is wired up yet: no webhook automation exists, so nothing calls the scripts ([change note](<../changes/2026-12-02 Built the HA scripts and PC units for living-room TV wake and sleep.md>)). The PC is the [Gaming PC (Bazzite)](<../systems/Gaming PC (Bazzite).md>), currently plugged straight into TV HDMI 4, so the PC flow can be finished and tested before the OREI BK-401 arrives.

Checked live on 2026-12-02: HA is HA OS with Mosquitto already running. The TV is in HA through HomeKit Controller as `media_player.living_room_tv_television`, which pushes power state and `source` and lists the exact string `HDMI 4` (`media_player.living_room_tv` is its Cast entity). The Bravia integration entry has been ignored since about 2025-03-26, for a reason Aaron doesn't remember. There's no IR blaster: `remote.living_room` is the Apple TV's. The PS5 (`78:c8:81:d1:83:8b`) and the PC (`30:56:0F:AB:05:2E`) are wired UniFi clients without DHCP reservations.

Built: `input_boolean.gaming_pc_awake`, `input_boolean.ps5_awake`, `script.gaming_device_awake` and `script.gaming_device_asleep` (behaviour in Plan, Phase 2), and `gaming-pc/tv-sync/` in the repo ([b7ec303](https://github.com/aaronspriggs/spriggs-homelab/commit/b7ec303)).

## Plan

Phases follow the handoff, changed where the live checks above settled something.

**Phase 0, BK-401 bring-up (when it arrives).** Record which ports the PC and PS5 use. Check 4K120, HDR and VRR through the switch and the 10 ft in-wall run for both devices; on a dropout, plug the device straight into the cable to tell switch from cable. Test auto switching (hold INPUT for 3 s): does it follow each device on wake and away from it on sleep? It detects a source by the HDMI +5V line, so a device that keeps 5V in standby defeats it. Test PS5 CEC through the switch (HDMI Device Link plus BRAVIA Sync); the BK-401 manual doesn't mention CEC. Then decide: drive the PS5 through HA (recommended, and the only option if CEC fails) or keep PS5 CEC; and rely on auto switching or add an IR blaster (none in HA today).

**Phase 1, TV control: use the existing HomeKit entity.** Test from standby: `media_player.turn_on`, then `select_source: HDMI 4`, and time both. If HomeKit can't wake the TV from standby reliably, check the TV's Remote start setting, then fall back to the Bravia integration (un-ignore it, PSK auth, DHCP reservation for the TV).

**Phase 2, HA logic (Tier 1: new scripts, helpers and automations).**
- Built: `script.gaming_device_awake` (mode restart). If the TV isn't on, `turn_on` and wait up to 20 s for `on`, a second try if not, then stop with an error. Then `select_source: HDMI 4`, and re-send once if the source isn't `HDMI 4` after 2 s. It takes the TV from the Apple TV or Switch (Aaron, 2026-12-02). A `device` field and the BK-401 IN code come only if IR control is added.
- Built: `script.gaming_device_asleep` (mode restart). Wait 30 s, then turn the TV off only if `input_boolean.gaming_pc_awake` and `input_boolean.ps5_awake` are both off, the TV is on, and its source is `HDMI 4`. The caller turns its own boolean off first, so the guard needs no `device` field. If IR control is added, switching the BK-401 to the other device goes here.
- To build on Aaron's yes: automation "Gaming PC power - living-room TV" (mode restart) with a webhook trigger (`local_only: true`, POST, ID read from the 1Password item). `boot` or `resume` turns `input_boolean.gaming_pc_awake` on and runs the awake script; `suspend` or `shutdown` turns it off and runs the asleep script. Test before the PC is involved: with the TV off, POST `{"event":"suspend"}` from the ClaudeCode VM and read the trace. Never POST `boot` or `resume` without Aaron in the room.
- Optional: a Ping sensor on the PC's IP to correct the boolean if a webhook is missed. Not a trigger, because it's too slow.

**Phase 3, PC side (built in the repo, not deployed).** Two units and a script in [`gaming-pc/tv-sync/`](https://github.com/aaronspriggs/spriggs-homelab/tree/main/gaming-pc), described in its README: `tv-sync-sleep.service` sends `suspend` before sleep (one try, 3 s) and `resume` after (retried for about 30 s); `tv-sync-boot.service` sends `boot` once the network is up (it doesn't hold up boot) and `shutdown` at power-off, skipped on a reboot so the TV doesn't go off and back on. Scripts run through `bash` so SELinux doesn't need an exec label on `/etc`. Aaron deploys from a paste block (quoted heredocs, `umask 077` for the env file) with the webhook ID filled in from 1Password, then pastes back `sha256sum` of the deployed files for the change note. If the first run fails, look for an SELinux AVC denial in the journal. The deploy is itself the live test, so it happens with Aaron in the room, after the awake script has been run from HA on its own.

**Phase 4, PS5 (if Phase 0 picks HA).** Install the `ps5-mqtt` add-on (Tier 2), choosing whichever fork is maintained at the time, and pair it. Then AWAKE calls the awake script with `device: ps5`, STANDBY calls the asleep script, and PS5 HDMI Device Link is turned off.

**Phase 5, stretch (only if Aaron wants it).** The Steam button re-asserts the input; TV off puts the PC to sleep; Wake-on-LAN for the PC from HA (wired, so WoL is possible; check `ethtool` Wake-on).

**Acceptance tests:** from the handoff. (1) Steam button from TV standby gives TV on, HDMI 4, Gaming Mode in about 10 s. (2) PC wake while on the Apple TV follows the takeover policy. (3) PC sleep turns the TV off. (4) PC sleep while the Apple TV is playing leaves the TV on HDMI 2. (5) PS5 awake and PC sleeps: the TV stays on. (6) PC awake and PS5 wakes: HDMI 4 stays, the BK-401 moves to the PS5. (7) PC reboot: shutdown is skipped, the boot webhook fires, and the TV stays on HDMI 4. (8) HA down: the PC sleeps and wakes normally. (9) 4K120, HDR and VRR through the BK-401 for 30 minutes on both devices. (10) Sonos Arc Ultra still plays 5.1 after an HA power-on.

**Rollback:** disable the PC units and delete `/etc/tv-sync/`; disable the HA automations; re-enable PS5 HDMI Device Link and BRAVIA Sync; set the BK-401 input by hand.

## Decisions

- **2026-12-02 (Claude): control the TV through the existing HomeKit Controller entity, not the Bravia integration, pending the standby-wake test.** It already pushes power state and current source, which is everything the asleep-script guards need. It needs no PSK setup and no polling; the HA docs warn that Bravia polling can raise standby draw to about 15 W. Bravia stays the fallback if HomeKit can't wake the TV from standby.
- **2026-12-02 (Aaron): the PC is the former Loft PC, moved to the living room;** HDMI 4 is the PC directly until the BK-401 arrives.
- **2026-12-02 (Aaron): waking a gaming device takes the TV from the Apple TV or Switch.**
- **2026-12-02 (Aaron): no SSH from the ClaudeCode VM to the PC; he deploys files himself.** Claude agreed: a key for a few files deployed once isn't worth it. The cost is no `make check` coverage, so deployed checksums go in the change note.
- **2026-12-02 (Aaron): the TV wake test happens later, with him.**
- **2026-12-02 (Claude): custom systemd units on the PC, not go-hass-agent or LNXlink.** The deciding requirement is that the suspend event reaches HA before the PC sleeps. go-hass-agent's Power State sensor only listens for logind's `PrepareForSleep` signal on the system bus ([powerState.go](https://github.com/joshuar/go-hass-agent/blob/main/platform/linux/power/powerState.go)). Its only inhibitor lock is a block-mode user control ([inhibit.go](https://github.com/joshuar/go-hass-agent/blob/main/platform/linux/power/inhibit.go)), so nothing holds sleep until the state is sent. Its RPM would also need rpm-ostree layering, or a container with system D-Bus access. LNXlink (MQTT) documents a suspend control but no pre-sleep hook ([docs](https://bkbilly.gitbook.io/lnxlink)). A unit ordered `Before=sleep.target` runs before systemd suspends, by design.
- **2026-12-02 (Claude): the webhook ID is treated as a credential (Tier 3, token).** Aaron generates it and stores it in 1Password; Claude reads it with `homelab-secret` and never writes it to the repo, vault or scratch files.
- **2026-12-02 (Claude): a 30 s delay before the TV turns off.** It covers a quick sleep-then-wake. Rejected: no delay, which would blank the TV on every brief sleep.

## Open questions

- GPU and CPU: RX 9070 or 9070 XT, and Ryzen 5 3600 or 9 5900X ([System note](<../systems/Gaming PC (Bazzite).md>))?
- BK-401 ports for the PC and PS5 (when it arrives).
