---
type: task
status: done
priority: low
system:
- '[[UniFi (UDM Pro)]]'
parent: '[[Harden home network security]]'
notion_id: 3e97ae76-22ba-8125-be50-fc7fe58e0a22
completed: 2026-12-05
---

From UDM Pro Known Gaps (2026-09-28). Part of [Harden home network security](<Harden home network security.md>).

## Outcome

Done 2026-12-05. UPnP is off (verified 2026-12-03). Region blocking allows incoming traffic from the US only ([change](<../changes/2026-12-04 Turned on UDM Pro IPS (notify), honeypot and inbound US-only region blocking; removed Teleport.md>)). Rate limiting on the Plex forward isn't available on UniFi, and the forward stays as it is.

## Decisions

- **2026-12-05: no rate limiting on the Plex forward.** UniFi port forwards have no rate limit; `src_limiting_enabled` restricts sources to listed IPs, which would break remote viewing. The reasoning, and why the forward stays open, is in the parent project's Decisions.

## Links

- [Harden home network security](<Harden home network security.md>), findings 7 and 8.
