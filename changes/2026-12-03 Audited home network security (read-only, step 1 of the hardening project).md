---
date: 2026-12-03
type: research
system:
- '[[UniFi (UDM Pro)]]'
- '[[TrueNAS SCALE (Big Boi)]]'
- '[[Plex Media Server]]'
- '[[Home Assistant (integrations and automations)]]'
project: '[[Harden home network security]]'
---

## What changed

Nothing on any live system; read-only audit. The ranked findings are in [Harden home network security](<../projects/Harden home network security.md>) → Findings.

## Why

Plan step 1 of the hardening project: know what the internet and each LAN device can reach before changing anything.

## How

- **UniFi:** one `unifi-api` call reading `rest/portforward`, `rest/setting`, `stat/device`, `stat/sysinfo`, `rest/networkconf`, `rest/wlanconf`, `stat/sta`, the v2 `firewall-policies` and `firewall/zone`. Output was summarised in the session scratchpad and deleted afterwards. No raw dumps were kept.
- **TrueNAS:** `truenas-api` reads of `system.info`, `auth.twofactor.config`, `user.query`, `ssh.config`, `service.query`, `system.general.config`, `update.check_available` and `api_key.query`.
- **arr apps:** `arr-api` reads of `config/host`.
- **Plex VM:** checked over `ssh plex`.
- **SSH password exposure:** an SSH login attempt with public keys disabled, to see which auth methods each host advertises.
- **HA:** `ha-mcp` showed no cloud integration. A TCP connect test found ports 8123, 1883 and 4357 open, and 22 closed.

## How to verify

Re-run the same reads; compare against the Findings list.
