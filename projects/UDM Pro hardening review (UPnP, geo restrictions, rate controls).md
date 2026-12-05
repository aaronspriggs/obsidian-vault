---
type: task
status: backlog
priority: low
system:
- '[[UniFi (UDM Pro)]]'
parent: '[[Harden home network security]]'
notion_id: 3e97ae76-22ba-8125-be50-fc7fe58e0a22
---

From UDM Pro Known Gaps (2026-09-28), already marked Deferred there.

## Goal

Review UPnP, country/geo blocking and rate limits on the UDM Pro, given the open 32400 (Plex) and 51820 (WireGuard) forwards.

## Status

2026-12-04: two of the three items are covered. UPnP is off (verified 2026-12-03), and region blocking is on for incoming traffic, US only ([change](<../changes/2026-12-04 Turned on UDM Pro IPS (notify), honeypot and inbound US-only region blocking; removed Teleport.md>)). Still open: rate limiting on the Plex forward, where `src_limiting_enabled` is false.
