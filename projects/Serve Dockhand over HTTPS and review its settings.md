---
type: task
status: backlog
priority: medium
system:
- '[[Dockhand]]'
parent: '[[Design and build the home network architecture]]'
notion_id: 3fa7ae76-22ba-814f-8d25-c3d47bba33b0
---

Extracted 2026-10-15 from the done project [Dockhand - give Claude API access and build out Dockhand as the Docker platform](<Dockhand - give Claude API access and build out Dockhand as the Docker platform.md>) (plan step 6); part of [Harden home network security](<Harden home network security.md>) from 2026-12-03, and of Pillar 3 (internal TLS) of [Design and build the home network architecture](<Design and build the home network architecture.md>) since 2026-12-05. Dockhand is plain HTTP on 192.168.1.248:3001, so logins and the full-admin dh_ tokens (claude, homeassistant) cross the LAN unencrypted. It also covers ha-mcp, the other plaintext HTTP credential path (the done access model project handed it here). TLS changes are Tier 3.

## Research (2026-12-05)

Everything below was checked live or in Dockhand's docs on 2026-12-05.

**What the setup allows.** The TrueNAS catalog app (package 1.1.38; 1.1.54 with Dockhand v1.0.60 is available) has no certificate option. It does accept `network.web_port.host_ips`, so its port can be bound to 127.0.0.1. Dockhand has had native HTTPS since 1.0.33 ([manual, Native HTTPS](https://dockhand.pro/manual#native-https)). It's enabled with `HTTPS_MODE=on`, `HTTPS_CERT_PATH`, `HTTPS_KEY_PATH` and `HTTPS_CA_PATH`. Dockhand doesn't generate certificates, doesn't serve HTTP alongside HTTPS, reads the certificate only at startup, and exits if it can't read it. Behind a proxy it needs `ORIGIN`, `COOKIE_SECURE` and WebSocket pass-through. Ports 443 and 8443 on Big Boi are free.

**Certificate sources.** TrueNAS 25.04 has built-in ACME with a Cloudflare DNS authenticator, but none is configured. Clients resolve through 1.1.1.1, so a UDM local DNS record wouldn't be seen. Names under `thespriggs.com` would therefore need public Cloudflare A records pointing at LAN IPs. Let's Encrypt can't issue for `.home`.

**What this has to cover.** HA (8123) and ha-mcp (9584) are plain HTTP on the HA VM, so they need TLS that terminates there; a proxy on Big Boi can't cover them. Done means `http://192.168.1.248:3001` no longer answers on the LAN, not just that an HTTPS URL exists. The two `dh_` tokens have crossed the LAN in clear, so they get rotated after the cutover.

## Goal

No Dockhand credential crosses the LAN in plaintext, and Dockhand's settings are reviewed and deliberately chosen.

## Plan

1. **HTTPS.** Check whether the TrueNAS catalog app can serve TLS itself (app certificate option) or needs a reverse proxy in front. Then repoint `dockhand-api`, ha-dockhand and the Uptime Kuma monitor. Tier 3 (TLS), so Aaron approves the approach first. Do ha-mcp's HTTPS in the same pass.
2. **Settings review.** Check the global "Newer version tags" setting (matters for pinned tags like `uptime-kuma:2`), image vulnerability scans, image prune (off on Big Boi as of 2026-10-15), and Dockhand's own backup options. Keep `FEAT_API_DOCS` off, because it serves `/api/docs` unauthenticated. Since 2026-12-12 the servarr watchdog and its socket proxy run pinned version tags too.
3. Record the results on the Dockhand system page.

## Decisions

- **2026-12-12, stays in Pillar 3, not pulled forward (Aaron: "if we have to do repeated work let's keep it in Pillar 3").** A self-signed certificate pinned in `dockhand-api` would work before Pillar 2's DNS, but ha-dockhand and the Kuma monitor would be set up twice and the pin redone when the Pillar 3 certificate arrives. The `claude` token's cleartext exposure is accepted until then; the code audit's TLS fixes didn't cover it (accepted risk N1). Claude suggests Dockhand goes first within Pillar 3, since that token is full admin on Big Boi's Docker. Decision in [Harden home network security](<Harden home network security.md>).
