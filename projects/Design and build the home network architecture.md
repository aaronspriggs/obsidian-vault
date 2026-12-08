---
type: project
status: active
priority: high
system:
- '[[UniFi (UDM Pro)]]'
- '[[TrueNAS SCALE (Big Boi)]]'
- '[[Home Assistant (integrations and automations)]]'
- '[[Dockhand]]'
next_step: '2026-12-08: Pillar 0 discovery pass and segmentation cost done (change note 2026-12-08 UniFi settings discovery pass). Waiting on Aaron: server VLAN (options A/B/C in Open questions), naming scheme, and which discovery recommendations to apply. Then the addressing plan.'
---

# Design and build the home network architecture

## Goal

One deliberate design for the whole home network, built in a planned order instead of as separate projects that each touch the same pieces. It covers both WANs, addressing and VLANs, DNS and ad blocking, names and certificates for every internal service, what the internet can reach, and how all of it is watched.

## Status

Started 2026-12-05 (Aaron: "approach this holistically … orchestrate all of them together as one big project. Ad blocking through pihole or another service should be included here too … make this a full network architecture project"). Aaron agreed the pillars and scope the same day, and the notes listed under them now have `parent` set to this one.

2026-12-08: Pillar 1 (Ting) is live and healthy on a live check. Pillar 0's UniFi settings discovery pass and the segmentation-cost measurement are done ([change note](<../changes/2026-12-08 UniFi settings discovery pass and segmentation cost (read-only, Pillar 0).md>)). Main results: traffic between clients and Big Boi is small (Big Boi sent 43.6 GB in about 15 days, to every destination), its large flows are internet downloads that already cross the UDM, and the UDM carried 2,055/2,077 Mbps with IPS in Notify. No inter-VLAN figure is published; a test network with iperf3 would measure it. Next: Aaron's decisions below.

## Pillars

Each pillar becomes its own child note with `parent` set to this one, or reuses an existing project note. "Existing" lists the notes that would come under it.

0. **Discovery and foundations (reads and decisions, no changes).**
   - **UniFi settings discovery first** (Aaron, 2026-12-05). Do a read-only `unifi-api` pass over every settings section (Network, WiFi, Gateway, CyberSecure, System), list what's on, off or default with a recommendation for each, and walk it with Aaron. The pass is defined in [Get full use out of the UDM Pro](<Get full use out of the UDM Pro (segmentation, security, built-in features).md>). What it finds may change how later pillars are done.
   - **Measure what segmentation would cost.** Find the UDM Pro's routing throughput between VLANs with IPS on (IPS covers LAN traffic since 2026-12-04), and which clients move a lot of data to Big Boi.
   - **Addressing plan.** The VLAN list and subnets, and whether servers move (open; see Open questions).
   - **Naming scheme.** A dedicated subdomain (for example `*.home.thespriggs.com`), so one wildcard certificate covers every internal service.
   - **The second rack server.** It hosts DNS (Aaron, 2026-12-05). Choose its OS and whether other services move to it. It can only be built after the Big Boi rebuild, because Big Boi's new case frees the old 2U case ([Rebuild Big Boi](<Rebuild Big Boi into a new case with an HDD pool for bulk media.md>)). Also decide a DNS fallback for when that one box is down, and its UPS shutdown (it needs its own NUT client).
1. **WAN and edge.** Ting Fiber as primary with CenturyLink as failover, an alert for silent fail-back, DDNS, the WireGuard endpoint and port forwards on the right WAN. Existing: [Bring Ting Fiber 2000 online as a second WAN on the UDM Pro](<Bring Ting Fiber 2000 online as a second WAN on the UDM Pro.md>) (install 2026-12-07, fixed date).
2. **DNS and ad blocking.** UDM native Ad Blocking vs Pi-hole (or AdGuard Home), DHCP DNS handout, and local split-horizon records for the internal names. Local records mean no LAN IPs in public Cloudflare DNS. Existing: [Set up Pi-hole for local DNS and ad-blocking](<Set up Pi-hole for local DNS and ad-blocking.md>).
   - To check, not yet known: encrypted-DNS clients (iCloud Private Relay, browser secure DNS) bypass both filtering and local records.
   - Also to check: whether the UDM's port-53 interception makes UDM local records visible to clients still set to 1.1.1.1.
3. **Internal TLS and service access.** The questions here:
   - Where the certificate comes from. Leaning Let's Encrypt via Cloudflare DNS-01 with a wildcard (Aaron, 2026-12-05).
   - How each service serves HTTPS. Still open: native TLS per app, one reverse proxy on Big Boi for every Docker app, or Dockhand only for now.
   - TLS on the HA VM for HA and ha-mcp.
   - Replacing the TrueNAS UI certificate and retiring `truenas-ca` (hardening finding 11). This can go first in this pillar, once the naming scheme is set. The step list is in the finding. The CA is already removed from Aaron's Mac, and Big Boi's own trust of it is being turned off (2026-12-08).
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

**Order:** Pillar 1 goes on 2026-12-07, with nothing else that week. Next, Pillar 0's discovery and decisions. Then 2 → 3 → 4, with 5 whenever a new public service comes up, and Pillar 6 running alongside. Pillar 2 waits for the second server, and so waits for the Big Boi rebuild. Pillar 3 can start before it, but local DNS records only exist once Pillar 2 is done. Until then the names need either public Cloudflare records or temporary records on the UDM; decide which when Pillar 3 starts. Finding 11's interim fix doesn't wait for the order.

**Linked, not under this project:** `parent` takes a single value, and these already have parents or are physical work. [Move the homelab into the 30U floor rack](<Move the homelab into the 30U floor rack.md>) and [Re-terminate and label the patch panels for the 30U rack](<Re-terminate and label the patch panels for the 30U rack.md>) are nearly done. [Migrate cameras from Nest to UniFi Protect](<Migrate cameras from Nest to UniFi Protect.md>) decides the camera VLAN's devices. [Scrypted — UniFi Camera HomeKit Bridge](<Scrypted — UniFi Camera HomeKit Bridge.md>) is an mDNS dependency for Pillar 4. [Switch ha-mcp auth to Home Assistant sign-in (OAuth)](<Switch ha-mcp auth to Home Assistant sign-in (OAuth).md>) interacts with ha-mcp TLS.

## Decisions

- **2026-12-05, one umbrella project for the network (Aaron).** The hardening, UDM, Pi-hole, proxy, Dockhand HTTPS, Cloudflare Tunnel and Ting work kept touching the same pieces: names, certificates, DNS and addressing. Building them separately would mean redoing work, for example issuing certificates before deciding names, or re-addressing servers after hard-coding IPs into certificates and DNS. Rejected: keeping [Harden home network security](<Harden home network security.md>) as the umbrella, because it is already over the note-size limit and is framed as security fixes rather than design.

- **2026-12-05, scope (Aaron: "This sounds good").** Under this project: Ting, Pi-hole, Nginx Proxy Manager, Dockhand HTTPS, Cloudflare Tunnel, [Harden home network security](<Harden home network security.md>) and the UDM full-use project. The Seerr external-access project is linked, not a child, because most of it is the Discord and request work. Aaron added the UniFi settings discovery as an early stage, because "that may inform how we do some other steps".
- **2026-12-05, DNS runs on the second rack server (Aaron).** Rejected: a dedicated Pi, which the Pi-hole note had suggested. Rejected earlier: Big Boi, because every TrueNAS reboot would take DNS down for the whole house. The cost is that Pillar 2 waits for the Big Boi rebuild.

## Open questions

- **Do the servers get their own network, and which network keeps 192.168.1.0/24?** (Aaron asked 2026-12-05; options given 2026-12-08.) Usual practice is a separate server network, with UniFi gear on the default network. The options:
  - **A (Claude's recommendation):** servers and UniFi gear keep 192.168.1.0/24, and trusted clients, IoT, cameras and guests move to new VLANs. Server IPs, NFS exports, DHCP reservations, Kuma monitors and the Plex forward don't change; clients are DHCP and re-address on their own. Cost: UniFi gear shares a zone with the servers, and the few IoT devices HA reaches by IP (Hue, Lutron, HDHomeRun, wall panel) need new reservations and HA updates.
  - **B (textbook):** servers move to a new server VLAN and trusted clients stay. Same isolation as A, but every server IP changes (Big Boi in 21 repo files, HA 13, ClaudeCode 8, Plex 3), plus NFS exports, Kuma, the Plex forward and the WireGuard AllowedIPs.
  - **C (no server separation):** servers and trusted clients share one network; only IoT, cameras and guests move out. Nothing routes between desk and NAS, but every laptop and phone reaches Dockhand, the arr apps and HA's plain-HTTP logins (finding 2) until Pillar 3.
  - **2026-12-08, Aaron is torn between A and C** and doesn't want to cap a future 10 GbE client's transfers to the NAS. Answer given: in A, every trusted client to Big Boi transfer is routed by the UDM (one 10 GbE link up and back, through its CPU and IPS: rated 3.5 Gbps with IPS, shared with Ting's 2 Gbps), so a 10 GbE client would be capped; in C it's switched in the Enterprise 48 at line rate. C to A later is only a DHCP change for clients, because servers keep 192.168.1.0/24 in both. Middle options: put the high-bandwidth workstations on the server network, or give Big Boi a tagged interface in the trusted VLAN with only SMB bound to it (its UI and Docker ports would need binding to the server IP, or they're reachable there too).
  - **Cost of A or B:** client-to-server traffic routes through the UDM with IPS. Measured small (see Status). Keep the VMs in the same network as Big Boi so Plex's NFS stays on `br0`.
- **Naming scheme** (options given 2026-12-08). Constraint: a public CA certificate by DNS-01 needs names under a domain Aaron owns, so `home.arpa` or `.internal` would need a private CA again (what finding 11 retires). Recommendation: `*.home.thespriggs.com`, one wildcard certificate, which also keeps individual hostnames out of Certificate Transparency logs. Cloudflare API tokens are scoped per zone, not per record ([Let's Encrypt community](https://community.letsencrypt.org/t/letsencrypt-dns-01-verfication-api-key-requirements/124859)), so the ACME token could also edit `vpn.thespriggs.com`. The usual fix is a CNAME from `_acme-challenge.home.thespriggs.com` to a separate zone the token is scoped to. Until Pillar 2, DHCP hands out 1.1.1.1, so UDM local records won't resolve for clients unless that changes.
- The second server's OS, and what else moves to it.
- For Pillar 3: native TLS per app, one proxy, or Dockhand first?
