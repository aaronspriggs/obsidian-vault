---
type: project
status: active
priority: high
system:
- '[[UniFi (UDM Pro)]]'
- '[[TrueNAS SCALE (Big Boi)]]'
- '[[Home Assistant (integrations and automations)]]'
- '[[Dockhand]]'
next_step: '2026-12-08: Pillar 0 discovery and decisions done (only the second server stays open, parked until the Big Boi rebuild). Next: the UDM quick-fix sitting (list and UI paths in Get full use out of the UDM Pro), under maintenance mode; IPS to Notify and Block around 2026-12-11 (Harden project); then Pillar 3 can start with the TrueNAS certificate (finding 11).'
---

# Design and build the home network architecture

## Goal

One deliberate design for the whole home network, built in a planned order instead of as separate projects that each touch the same pieces. It covers both WANs, addressing and VLANs, DNS and ad blocking, names and certificates for every internal service, what the internet can reach, and how all of it is watched.

## Status

Started 2026-12-05 (Aaron: "approach this holistically … orchestrate all of them together as one big project. Ad blocking through pihole or another service should be included here too … make this a full network architecture project"). Aaron agreed the pillars and scope the same day, and the notes listed under them now have `parent` set to this one.

2026-12-08: Ting (Pillar 1) is live and healthy. Pillar 0's discovery pass and segmentation cost are done ([change note](<../changes/2026-12-08 UniFi settings discovery pass and segmentation cost (read-only, Pillar 0).md>)); server layout, naming and Wi-Fi decisions followed (Decisions), and the addressing plan is in the Pillar 4 note. **Pillar 0 is done** except the second server, which waits for the Big Boi rebuild.

## Pillars

Each pillar becomes its own child note with `parent` set to this one, or reuses an existing project note. "Existing" lists the notes that would come under it.

0. **Discovery and foundations (reads and decisions, no changes).**
   - **UniFi settings discovery first** (Aaron, 2026-12-05). Do a read-only `unifi-api` pass over every settings section (Network, WiFi, Gateway, CyberSecure, System), list what's on, off or default with a recommendation for each, and walk it with Aaron. The pass is defined in [Get full use out of the UDM Pro](<Get full use out of the UDM Pro (segmentation, security, built-in features).md>). What it finds may change how later pillars are done.
   - **Measure what segmentation would cost.** Find the UDM Pro's routing throughput between VLANs with IPS on (IPS covers LAN traffic since 2026-12-04), and which clients move a lot of data to Big Boi.
   - **Addressing plan.** The VLAN list and subnets. Servers stay on 192.168.1.0/24 with trusted clients (decided 2026-12-08, option C).
   - **Naming scheme.** Decided 2026-12-08: flat `<service>.thespriggs.com`, internal-only records.
   - **The second rack server.** It hosts DNS (Aaron, 2026-12-05). Choose its OS and whether other services move to it. It can only be built after the Big Boi rebuild, because Big Boi's new case frees the old 2U case ([Rebuild Big Boi](<Rebuild Big Boi into a new case with an HDD pool for bulk media.md>)). Also decide a DNS fallback for when that one box is down, and its UPS shutdown (it needs its own NUT client).
1. **WAN and edge.** Ting Fiber as primary with CenturyLink as failover, an alert for silent fail-back, DDNS, the WireGuard endpoint and port forwards on the right WAN. Existing: [Bring Ting Fiber 2000 online as a second WAN on the UDM Pro](<Bring Ting Fiber 2000 online as a second WAN on the UDM Pro.md>) (install 2026-12-07, fixed date).
2. **DNS and ad blocking.** UDM native Ad Blocking vs Pi-hole (or AdGuard Home), DHCP DNS handout, and local split-horizon records for the internal names. Local records mean no LAN IPs in public Cloudflare DNS. Existing: [Set up Pi-hole for local DNS and ad-blocking](<Set up Pi-hole for local DNS and ad-blocking.md>).
   - To check, not yet known: encrypted-DNS clients (iCloud Private Relay, browser secure DNS) bypass both filtering and local records.
   - Checked 2026-12-11: the UDM does not intercept port 53. `dig @1.1.1.1 id.server CH TXT` answers `den01` (Cloudflare Denver), so UDM local records are invisible to clients set to 1.1.1.1. DHCP has to hand out the local resolver.
3. **Internal TLS and service access.** The questions here:
   - Where the certificate comes from. Leaning Let's Encrypt via Cloudflare DNS-01 with a wildcard (Aaron, 2026-12-05).
   - How each service serves HTTPS. Still open: native TLS per app, one reverse proxy on Big Boi for every Docker app, or Dockhand only for now.
   - TLS on the HA VM for HA and ha-mcp.
   - Replacing the TrueNAS UI certificate and retiring `truenas-ca` (hardening finding 11). This can go first in this pillar, once the naming scheme is set. The step list is in the finding. The CA is already removed from Aaron's Mac, and Big Boi's own trust of it is being turned off (2026-12-08).
   - MQTT and the claude-fix listener.
   - Binding each app's plain HTTP port off the LAN, and rotating the `dh_` tokens afterwards.

   Existing notes: [Serve Dockhand over HTTPS and review its settings](<Serve Dockhand over HTTPS and review its settings.md>) and [Set up Nginx Proxy Manager](<Set up Nginx Proxy Manager.md>). The Nginx Proxy Manager note's `.home` plan would be replaced by the naming scheme.
4. **Segmentation.** Child note: [Segment the home network into home, IoT, camera and guest networks](<Segment the home network into home, IoT, camera and guest networks.md>) (addressing plan drafted 2026-12-08). VLANs (servers, trusted, IoT, cameras, guest) with zone firewall policies, and Wi-Fi via PPSK or separate SSIDs. The trusted SSID moves to WPA3 with PMF required. It also has to keep mDNS working across VLANs for HomeKit through Scrypted, Sonos, Hue, Lutron and HA discovery. The new Protect cameras land straight on the camera VLAN. Hardening findings 1 and 9. It's the most disruptive pillar, so it goes after DNS and TLS: once services are reached by name, IP moves become record edits.
5. **External exposure.** The Plex forward stays (decided 2026-12-05), WireGuard stays a forward, and Cloudflare Tunnel is considered for anything new that faces the public, such as Seerr. Existing: [Cloudflare Tunnel - WAF for public-facing services](<Cloudflare Tunnel - WAF for public-facing services.md>) and [External Request Access — Seerr + Discord Integration Research](<External Request Access — Seerr + Discord Integration Research.md>) (exposure part only).
6. **Security baseline and monitoring.** Ongoing work, alongside the build pillars:
   - IPS moves from notify to block after review (around 2026-12-11), with honeypot and IPS alerts.
   - The UniFi settings walk-through (Aaron asked 2026-12-05).
   - Account MFA checks (finding 8), naming the unknown clients, and the Shodan check.
   - Whether the read-only TrueNAS key can read other secrets the way it read the CA key.
   - The repo code audit.

   Existing: [Harden home network security](<Harden home network security.md>) (keeps the findings list; its Plan steps 3–5 hand off to Pillars 3–5) and [Get full use out of the UDM Pro (segmentation, security, built-in features)](<Get full use out of the UDM Pro (segmentation, security, built-in features).md>).

**Order:** Pillar 1 goes on 2026-12-07, with nothing else that week. Next, Pillar 0's discovery and decisions. Then 2 → 3 → 4, with 5 whenever a new public service comes up, and Pillar 6 running alongside. Pillar 2 waits for the second server, and so waits for the Big Boi rebuild. Pillar 3 can start before it, but local DNS records only exist once Pillar 2 is done. Until then the names need either public Cloudflare records or temporary records on the UDM; decide which when Pillar 3 starts. Finding 11's interim fix doesn't wait for the order.

**Linked, not under this project:** `parent` takes a single value, and these already have parents or are physical work. [Move the homelab into the 30U floor rack](<Move the homelab into the 30U floor rack.md>) and [Re-terminate and label the patch panels for the 30U rack](<Re-terminate and label the patch panels for the 30U rack.md>) are nearly done. [Migrate cameras from Nest to UniFi Protect](<Migrate cameras from Nest to UniFi Protect.md>) decides the camera VLAN's devices. [Scrypted — UniFi Camera HomeKit Bridge](<Scrypted — UniFi Camera HomeKit Bridge.md>) is an mDNS dependency for Pillar 4. [Switch ha-mcp auth to Home Assistant sign-in (OAuth)](<Switch ha-mcp auth to Home Assistant sign-in (OAuth).md>) interacts with ha-mcp TLS.

## Decisions

- **2026-12-05, one umbrella project for the network (Aaron).** The separate projects kept touching the same pieces (names, certificates, DNS, addressing), so building them apart would mean redoing work. Rejected: [Harden home network security](<Harden home network security.md>) as the umbrella, being framed as security fixes rather than design.

- **2026-12-05, scope (Aaron: "This sounds good").** Under this project: Ting, Pi-hole, Nginx Proxy Manager, Dockhand HTTPS, Cloudflare Tunnel, [Harden home network security](<Harden home network security.md>) and the UDM full-use project. The Seerr external-access project is linked, not a child, because most of it is the Discord and request work. Aaron added the UniFi settings discovery as an early stage, because "that may inform how we do some other steps".
- **2026-12-05, DNS runs on the second rack server (Aaron).** Rejected: a dedicated Pi, which the Pi-hole note had suggested. Rejected earlier: Big Boi, because every TrueNAS reboot would take DNS down for the whole house. The cost is that Pillar 2 waits for the Big Boi rebuild.

- **2026-12-08, server layout C (Aaron: "C I'm ok with yes").** Servers and trusted clients stay together on 192.168.1.0/24; IoT, cameras and guests move to new VLANs. Why: trusted-client to NAS transfers stay switched at line rate in the Enterprise 48, so a future 10 GbE workstation isn't capped by the UDM's routing (rated 3.5 Gbps with IPS, shared with WAN). Rejected: A (trusted clients on their own VLAN), which routes every NAS transfer through the UDM; B (servers re-addressed), which has the same cap plus every server IP changing. C can still become A later with only a DHCP change for clients. Accepted cost: laptops and phones reach the servers' plain-HTTP ports until Pillar 3. The iperf3 inter-VLAN test was dropped: under C only small flows route (IoT to HA, Plex streams to TVs).
- **2026-12-08, internal names are flat `<service>.thespriggs.com` (Aaron's preference over `*.home.thespriggs.com`, which he found long).** For example `plex.thespriggs.com`, `truenas.thespriggs.com`. They resolve only on local DNS (and over WireGuard), never in public Cloudflare DNS. Rule: a name is either internal or public, never both. Trade-offs accepted: a wildcard `*.thespriggs.com` certificate would also be valid for public names such as a future Seerr, and per-name certificates would put internal hostnames in Certificate Transparency logs; Pillar 3 picks between them. The `localdomain` DHCP domain changes with this.
- **2026-12-08, the UDM quick fixes wait (Aaron).** They're done in a separate step once the remaining Pillar 0 decisions are made.

- **2026-12-08, Wi-Fi: rename everything now, one consistent scheme (Aaron: "now is the time if we're going to make any changes that we do it and just rip the bandaid").** Each network's SSID says what it is, working names "Ayo Rivah - <role>" (or a new base name; final names later). Accepted cost: every Wi-Fi device rejoins, IoT through each vendor's app. Plan: run the old "Ayo Rivah" alongside the new SSIDs while devices move, then retire it. Rejected: keeping "Ayo Rivah" as the IoT SSID to avoid re-pairing.
- **2026-12-08, SSID names, refining the rename decision (Aaron):** Home keeps "Ayo Rivah"; every other network is "Ayo Rivah - <role>". Only IoT devices rejoin; the parallel-old-SSID plan is no longer needed. Details in the Pillar 4 note.
- **2026-12-08, guest network: yes (Aaron).** Internet only; it exists so a shared Home password never puts strangers on the server network.
- **2026-12-08, Apple TVs, HomePods and Sonos stay on the trusted network; non-Apple smart TVs go to IoT (Aaron agreed; "the 'wife approval factor' here will be very important").** Check her daily flows (AirPlay, HomeKit, Sonos) before and after the move.

## Open questions

- Server layout and naming: decided 2026-12-08 (see Decisions; the options considered are in the [discovery change note](<../changes/2026-12-08 UniFi settings discovery pass and segmentation cost (read-only, Pillar 0).md>) and git history).
- The second server's OS, and what else moves to it.
- For Pillar 3: native TLS per app, one proxy, or Dockhand first? Input 2026-12-12: Aaron kept Dockhand's HTTPS in Pillar 3 rather than pulling it forward; Claude suggests Dockhand first within it, because its `claude` token is full admin on Big Boi's Docker and crosses the LAN in clear on every call ([decision](<Serve Dockhand over HTTPS and review its settings.md>)).
