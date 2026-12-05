---
type: project
status: backlog
priority: medium
system:
- '[[UniFi (UDM Pro)]]'
parent: '[[Design and build the home network architecture]]'
---

# Get full use out of the UDM Pro (segmentation, security, built-in features)

## Goal

Use the UDM Pro's built-in features (WAN failover, traffic rules, DNS, logging) before adding hardware or containers. Segmentation and the security features moved to [Harden home network security](<Harden home network security.md>) on 2026-12-03; the title still names them because notes are never renamed.

## Status

Backlog since 2026-11-08 (Aaron: "at some point"). Not started. The first step is a read-only `unifi-api` check of which of the built-ins below are on or off.

2026-12-05 (Aaron): after the UDM security batch he wants to go further through the UniFi settings, having seen a lot that wasn't touched. Start with a read-only `unifi-api` pass over every settings section (Network, WiFi, Gateway, CyberSecure, System), list what's on, off or default with a recommendation each, then walk it with Aaron. Security-relevant findings go to [Harden home network security](<Harden home network security.md>).

2026-12-05 (Aaron): this project is now under [Design and build the home network architecture](<Design and build the home network architecture.md>). The UniFi settings discovery pass above is that project's Pillar 0 discovery step and runs early, because what it finds may change how the later pillars are done. The rest of this note (QoS, syslog) is folded into Pillar 6.

## Plan

These are candidate areas to evaluate, not decided scope.

- **DNS:** the native Ad Blocking toggle vs Pi-hole is tracked in [Set up Pi-hole for local DNS and ad-blocking](<Set up Pi-hole for local DNS and ad-blocking.md>). Local DNS host records were deferred earlier and are worth revisiting alongside it.
- **WAN failover:** "Internet 2" is configured but has no port; [Bring Ting Fiber 2000 online as a second WAN on the UDM Pro](<Bring Ting Fiber 2000 online as a second WAN on the UDM Pro.md>) fills it.
- **Traffic and QoS rules.**
- **Syslog and alerts into HA** through the existing alerting pipeline. IDS/IPS alerts specifically are in the security project.

## Decisions

- **2026-12-03 (Aaron):** segmentation, IDS/IPS, region blocking and the UPnP/geo/rate review moved to [Harden home network security](<Harden home network security.md>), which reaches past UniFi (Dockhand, exposed services, account MFA).
