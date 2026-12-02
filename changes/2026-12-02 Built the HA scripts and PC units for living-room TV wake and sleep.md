---
date: 2026-12-02
type: config
system:
- '[[Home Assistant (integrations and automations)]]'
- '[[Gaming PC (Bazzite)]]'
project: '[[Turn the living-room TV on and off with the gaming PC and PS5]]'
commit: https://github.com/aaronspriggs/spriggs-homelab/commit/b7ec303
---

## What changed

In Home Assistant (Tier 1, new items, through ha-mcp): helpers `input_boolean.gaming_pc_awake` and `input_boolean.ps5_awake` (area Living Room), and scripts `script.gaming_device_awake` and `script.gaming_device_asleep`, which target `media_player.living_room_tv_television` (HomeKit Controller). Nothing calls them yet. In the repo: `gaming-pc/tv-sync/` (`notify.sh`, `tv-sync-sleep.service`, `tv-sync-boot.service`, `env.example`) and `gaming-pc/README.md`, not deployed. In the KB: [Gaming PC (Bazzite)](<../systems/Gaming PC (Bazzite).md>) created, and [Loft PC](<../systems/Loft PC.md>) deprecated in its favour, after Aaron confirmed it moved to the living room.

## Why

First build step of the [project](<../projects/Turn the living-room TV on and off with the gaming PC and PS5.md>): the gaming PC has no HDMI-CEC, so HA drives the TV from the PC's power events. The behaviour and the reasons for HomeKit over Bravia and custom units over go-hass-agent are in the project's Plan and Decisions.

## How

Helpers with `ha_config_set_helper`, scripts with `ha_config_set_script`. The awake script keeps two `wait_template` steps on purpose (the TV may already be on when the wait starts); everything else uses native conditions. Repo files linted with shellcheck.

## How to verify / roll back

Verify: both scripts and helpers exist in HA; no automation references them yet. Roll back: delete the two scripts and two helpers in HA, which Claude created, so no other consumer exists. Nothing is deployed on the PC.
