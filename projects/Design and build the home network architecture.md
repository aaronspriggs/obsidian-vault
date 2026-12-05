---
type: project
status: active
priority: high
system:
- '[[UniFi (UDM Pro)]]'
- '[[TrueNAS SCALE (Big Boi)]]'
- '[[Home Assistant (integrations and automations)]]'
- '[[Dockhand]]'
next_step: '2026-12-05: pillar outline drafted, not yet agreed. Aaron confirms which existing projects come under this one, whether servers move to a VLAN, and where DNS runs; then Claude reparents the agreed notes and writes Pillar 0 (foundations). Ting install 2026-12-07 goes first; no other network changes that week.'
---

# Design and build the home network architecture

## Goal

One deliberate design for the whole home network, built in a planned order instead of as separate projects that each touch the same pieces. It covers both WANs, addressing and VLANs, DNS and ad blocking, names and certificates for every internal service, what the internet can reach, and how all of it is watched.

## Status

Started 2026-12-05 (Aaron: "approach this holistically … orchestrate all of them together as one big project. Ad blocking through pihole or another service should be included here too … make this a full network architecture project"). The pillar outline below is a draft for Aaron to confirm. No existing note has been reparented yet.

## Pillars (draft outline)

Each pillar becomes its own child note with `parent` set to this one, or reuses an existing project note. "Existing" lists the notes that would come under it.

0. **Foundations (decisions, no changes).** These are the choices every later pillar depends on.
   - Addressing plan: the VLAN list and subnets, and whether the servers move off 192.168.1.0/24. Moving them changes IPs in NFS exports, Kuma, DHCP reservations, the repo and the vault.
   - Naming scheme: a dedicated subdomain (for example `*.home.thespriggs.com` or `*.lan.thespriggs.com`), so one wildcard certificate covers every internal service.
   - Where DNS runs. The Pi-hole note rules out Big Boi; the candidates are a dedicated Pi or the planned second rack server.
1. **WAN and edge.** Ting Fiber as primary with CenturyLink as failover, an alert for silent fail-back, DDNS, the WireGuard endpoint and port forwards on the right WAN. Existing: [Bring Ting Fiber 2000 online as a second WAN on the UDM Pro](<Bring Ting Fiber 2000 online as a second WAN on the UDM Pro.md>) (install 2026-12-07, fixed date).
2. **DNS and ad blocking.** UDM native Ad Blocking vs Pi-hole (or AdGuard Home), DHCP DNS handout, and local split-horizon records for the internal names. Local records mean no LAN IPs in public Cloudflare DNS. Existing: [Set up Pi-hole for local DNS and ad-blocking](<Set up Pi-hole for local DNS and ad-blocking.md>).
   - To check, not yet known: encrypted-DNS clients (iCloud Private Relay, browser secure DNS) bypass both filtering and local records.
   - Also to check: whether the UDM's port-53 interception makes UDM local records visible to clients still set to 1.1.1.1.
3. **Internal TLS and service access.** The questions here:
   - Where the certificate comes from. Leaning Let's Encrypt via Cloudflare DNS-01 with a wildcard (Aaron, 2026-12-05).
   - How each service serves HTTPS. Still open: native TLS per app, one reverse proxy on Big Boi for every Docker app, or Dockhand only for now.
   - TLS on the HA VM for HA and ha-mcp.
   - Replacing the TrueNAS UI certificate and retiring `truenas-ca` (hardening finding 11).
   - MQTT and the claude-fix listener.
   - Binding each app's plain HTTP port off the LAN, and rotating the `dh_` tokens afterwards.

   Existing notes: [Serve Dockhand over HTTPS and review its settings](<Serve Dockhand over HTTPS and review its settings.md>) and [Set up Nginx Proxy Manager](<Set up Nginx Proxy Manager.md>). The Nginx Proxy Manager note's `.home` plan would be replaced by the naming scheme.
4. **Segmentation.** VLANs (servers, trusted, IoT, cameras, guest) with zone firewall policies, and Wi-Fi via PPSK or separate SSIDs. The trusted SSID moves to WPA3 with PMF required. It also has to keep mDNS working across VLANs for HomeKit through Scrypted, Sonos, Hue, Lutron and HA discovery. The new Protect cameras land straight on the camera VLAN. Hardening findings 1 and 9. It's the most disruptive pillar, so it goes after DNS and TLS: once services are reached by name, IP moves become record edits.
5. **External exposure.** The Plex forward stays (decided 2026-12-05), WireGuard stays a forward, and Cloudflare Tunnel is considered for anything new that faces the public, such as Seerr. Existing: [Cloudflare Tunnel - WAF for public-facing services](<Cloudflare Tunnel - WAF for public-facing services.md>) and [External Request Access — Seerr + Discord Integration Research](<External Request Access — Seerr + Discord Integration Research.md>) (exposure part only).
6. **Security baseline and monitoring.** Ongoing work, alongside the build pillars:
   - IPS moves from notify to block after review (around 2026-12-11), with honeypot and IPS alerts.
   - The UniFi settings walk-through (Aaron asked 2026-12-05).
   - Account MFA checks (finding 8), naming the unknown clients, and the Shodan check.
   - Whether the read-only TrueNAS key can read other secrets the way it read the CA key.
   - The repo code audit.

   Existing: [Harden home network security](<Harden home network security.md>) (keeps the findings list; its Plan steps 3–5 hand off to Pillars 3–5) and [Get full use out of the UDM Pro (segmentation, security, built-in features)](<Get full use out of the UDM Pro (segmentation, security, built-in features).md>).

**Order:** Pillar 1 on 2026-12-07 with nothing else that week, then Pillar 0, then 2 → 3 → 4, with 5 when a new public service comes up. Pillar 6 runs alongside. Finding 11's interim fix doesn't wait for the order.

**Linked, not under this project:** `parent` takes a single value, and these already have parents or are physical work. [Move the homelab into the 30U floor rack](<Move the homelab into the 30U floor rack.md>) and [Re-terminate and label the patch panels for the 30U rack](<Re-terminate and label the patch panels for the 30U rack.md>) are nearly done. [Migrate cameras from Nest to UniFi Protect](<Migrate cameras from Nest to UniFi Protect.md>) decides the camera VLAN's devices. [Scrypted — UniFi Camera HomeKit Bridge](<Scrypted — UniFi Camera HomeKit Bridge.md>) is an mDNS dependency for Pillar 4. [Switch ha-mcp auth to Home Assistant sign-in (OAuth)](<Switch ha-mcp auth to Home Assistant sign-in (OAuth).md>) interacts with ha-mcp TLS.

## Decisions

- **2026-12-05, one umbrella project for the network (Aaron).** The hardening, UDM, Pi-hole, proxy, Dockhand HTTPS, Cloudflare Tunnel and Ting work kept touching the same pieces: names, certificates, DNS and addressing. Building them separately would mean redoing work, for example issuing certificates before deciding names, or re-addressing servers after hard-coding IPs into certificates and DNS. Rejected: keeping [Harden home network security](<Harden home network security.md>) as the umbrella, because it is already over the note-size limit and is framed as security fixes rather than design.

## Open questions

- Which existing projects come under this one (list above), and does the UDM full-use project become part of Pillar 6, or get deprecated into this note?
- Do the servers move to a server VLAN?
- Where does DNS run: a dedicated Pi or the second rack server?
- For Pillar 3: native TLS per app, one proxy, or Dockhand first?
