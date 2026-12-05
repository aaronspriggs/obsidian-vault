---
date: 2026-12-04
type: config
system:
- '[[UniFi (UDM Pro)]]'
- '[[Home Assistant (integrations and automations)]]'
project: '[[Harden home network security]]'
commit: https://github.com/aaronspriggs/spriggs-homelab/commit/22d2763
---

## What changed

- **UniFi Alarm Manager (Aaron, in the UI).** New alarm "HA - security events". It triggers on Security → Honeypot Triggered and Threat Detected, applies to the Dream Machine Pro, and has one action: Custom Webhook, POST, Default Content, no auth, sent to HA's webhook. "Blocked by Firewall" is deliberately left out, because region blocking would make it fire constantly. There's no Notify action, so this doesn't become a second alert stream.
- **HA automation `automation.unifi_security_alarm_relay` (Claude).** Webhook trigger, POST only, `local_only`. It turns the payload into `alert2.report`, using `homelab.unifi_honeypot` or `homelab.unifi_threat`, and writes a logbook line. The webhook ID is stored only in the automation and the UniFi alarm, never in the vault.
- **Alert2 (repo `ha/alert2.yaml`, [commit](https://github.com/aaronspriggs/spriggs-homelab/commit/22d2763)).** Two new tracked alerts:
  - `unifi_honeypot`: medium, "🍯 Honeypot triggered", Snooze button.
  - `unifi_threat`: low and passive, "🛡️ UniFi detected a threat", FYI. It stays FYI while IPS runs in notify mode.
  - Applied with `ha_config_set_yaml` (add, `tracked` key), then `alert2.reload`.

## Why

Option 1 from the hardening project: the UDM pushes events to HA, so these alerts follow the homelab push rules, maintenance mode, ack/snooze and fire counts.

Rejected: a system-log poller on the ClaudeCode VM. It would mean roughly 700 read-only logins a day to a UDM whose certificate isn't verified. Also rejected: UniFi app push on its own, which would be a second stream that maintenance mode can't mute.

## Payload (UniFi Network 11.1.61)

`name` ("Honeypot Triggered" / "Threat Detected"), `message` ("Honeypot triggered by <client>."), `severity`, `alarm_id`. The client details sit under `parameters`: `UNIFIclientAlias`, `UNIFIclientHostname`, `UNIFIclientMac`, plus `UNIFIutcTime`.

## How to verify

Connect to 192.168.1.2 (`timeout 3 bash -c "</dev/tcp/192.168.1.2/80"`) from a LAN client. Within about a second, `automation.unifi_security_alarm_relay` runs and `alert2.homelab_unifi_honeypot` fires. Tested 2026-12-04 21:15 from the Plex VM.

The UDM logs a hit only once per client for a while. Two repeat attempts from the ClaudeCode VM within 15 minutes of its first hit sent nothing, so test from a client that hasn't hit it recently. The push itself was held because maintenance mode had been on since 2026-11-22.

## Rollback

Delete the alarm in UniFi Alarm Manager, delete the automation, remove the two `tracked` entries, apply, and run `alert2.reload`.
