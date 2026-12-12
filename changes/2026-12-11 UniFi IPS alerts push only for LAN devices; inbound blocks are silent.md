---
date: 2026-12-11
type: config
system:
- '[[Home Assistant (integrations and automations)]]'
- '[[UniFi (UDM Pro)]]'
project: '[[Harden home network security]]'
commit: https://github.com/aaronspriggs/spriggs-homelab/commit/0055e7a
---

## What changed

Aaron asked for this right after IPS went to Notify and Block: "Honestly I don't need push notifications for these unless there's something that's a major concern."

- **Alert2 ([commit](https://github.com/aaronspriggs/spriggs-homelab/commit/0055e7a), `ha/alert2.yaml` → `tracked:`).** `unifi_threat` now has `notifier: "[]"`, so it never pushes. It still records fire counts, last message and history. New `unifi_threat_outbound` is medium with a Snooze button. It was applied with `ha_config_set_yaml` (add, `tracked` key), then `alert2.reload`.
- **`automation.unifi_security_alarm_relay`.** It routes on `parameters.UNIFIdirection`:
  - a honeypot hit goes to `unifi_honeypot`, as before;
  - `incoming` goes to `unifi_threat`;
  - anything else, meaning a LAN device going out or talking internally, goes to `unifi_threat_outbound`.
  - some events carry only `src` and `dst`, with no `UNIFIdirection` (the 2026-12-07 detection in UniFi's log, for one). For those, a private `src` (10/8, 127/8, 172.16/12, 192.168/16) or no `src` at all counts as outgoing, and any other `src` as incoming. Without this, a sparse inbound scan would have pushed as a LAN device. The fallback was added after review the same evening and checked with `ha_eval_template` (192.168.1.156 → outgoing, 161.35.127.76 → incoming, 172.31.0.1 → outgoing). Those events also have no signature, so their message has no "Blocked: …" suffix.

  The message now ends with "Blocked: <signature>." or "Allowed: <signature>.", taken from `act` and `UNIFIipsSignature`. The variable that holds the message is now `report_message`, last in the variables block, so it renders after `outcome`.
- **`automation.homelab_alerts_09_00_report`.** `alert2.homelab_unifi_threat` is left out of the overnight list (new `silent` list in the `report` variable), so overnight scanners don't produce a morning push.

The honeypot alert is unchanged (medium, Snooze).

## Why

Inbound detections in block mode are internet scanners on the Plex forward that the UDM already dropped: 16 in a week, with nothing to do about any of them. A detection from a device inside the house is different. It's either a false block breaking something (see the exclusions in the [IPS change](<2026-12-11 UDM Pro IPS switched to Notify and Block, with detection exclusions for GitHub and Umbrella block pages.md>)) or a compromised device, so it pushes.

Rejected: dropping inbound events in the relay without an Alert2 report. That would lose the fire counts the monthly alert prune reads.

## How to verify

- In block mode, real events arrive as `name: "Threat Detected and Blocked"`, `act: blocked`, `deviceEventClassId: 201`. The first was 2026-12-11 18:24 MST. The existing alarm "HA - security events" already forwards them, so Alarm Manager needed no change.
- Test, 2026-12-11 19:34 MST. Maintenance mode had already turned itself off at 17:54, after its 2 h timer, so the outbound tests pushed to Aaron's phone; Claude had wrongly said they would be muted. The test: two fake POSTs from the ClaudeCode VM to the relay's webhook, messages starting "TEST 2 (Claude, 2026-12-11)". The `incoming` one landed in `alert2.homelab_unifi_threat` and the `outgoing` one in `alert2.homelab_unifi_threat_outbound`, both ending "Blocked: TEST … signature." An earlier pair at 19:33 showed the ordering bug, now fixed. Aaron confirmed the outbound test pushes reached his phone (2026-12-11). These four test fires count toward both alerts' fire counts.
- The 09:00 report's `report` template renders with `strict` and leaves `alert2.homelab_unifi_threat` out.

## Rollback

Remove `notifier: "[]"` and the `unifi_threat_outbound` entry from `tracked:`, apply, and run `alert2.reload`. In the relay, set the `alert2.report` name back to `{{ 'unifi_honeypot' if is_honeypot else 'unifi_threat' }}`, and its message to the message without the outcome. In the 09:00 report, remove the `silent` list.
