---
date: 2026-12-08
type: config
system:
- '[[Home Assistant (integrations and automations)]]'
project: '[[Rack Infrastructure — UPS + Power Management]]'
---

## What changed

On 2026-12-08, with Aaron's yes (Tier 2), Claude edited `automation.homelab_maintenance_mode` through ha-mcp: the "off" branch, which sends the "🔧 Maintenance over" push. The `still_open` variable now lists **every** `alert2` entity with `domain: homelab` that is on. Before, it listed only those whose `last_on_time` was at or after the moment maintenance mode turned on. The `since` variable is gone, and the all-clear message now reads "No homelab alert is open." The title, interruption level, quiet hours (09:00–22:00) and Open dashboard button are unchanged. The automation reloaded with no validation error (config hash `da63e8466d7a2838`).

## Why

TrueNAS raised `UPSCommbad` at 22:32 MT on 2026-11-22, about a minute before maintenance mode went on for the rack cutover. The relay's push came under the mute, and the old summary skipped the alert because it had started before maintenance. Big Boi then went 12 days without a working UPS monitor before anyone saw it (2026-12-08; see [Rack Infrastructure — UPS + Power Management](<../projects/Rack Infrastructure — UPS + Power Management.md>)).

## Rollback

The old `still_open` template was:

```
{% set ns = namespace(l=[]) %}{% for a in states.alert2 if a.state == 'on' and a.attributes.get('domain') == 'homelab' %}{% set t = a.attributes.get('last_on_time') %}{% if t and as_datetime(t) >= as_datetime(since) %}{% set ns.l = ns.l + [a.name] %}{% endif %}{% endfor %}{{ ns.l }}
```

It went with `since: "{{ trigger.from_state.last_changed }}"`, and the all-clear message was "Nothing that broke during it is still broken."

## Not tested live

Not tested live yet. No homelab alert is open now, so the template renders `[]`. The next time maintenance mode turns off, the push is the test.
