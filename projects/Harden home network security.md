---
type: project
status: active
priority: medium
next_step: '2026-12-03: Claude runs the read-only audit (Plan step 1) and writes the ranked findings into this note; Aaron does the Shodan lookup of the WAN IP.'
system:
- '[[UniFi (UDM Pro)]]'
- '[[TrueNAS SCALE (Big Boi)]]'
- '[[Dockhand]]'
- '[[Home Assistant (integrations and automations)]]'
---

# Harden home network security

## Goal

Know exactly what is reachable from the internet and from each device on the LAN, and cut both down to what's needed. That means segmenting the flat LAN, turning on the UDM Pro's own protections, getting credentials off plaintext HTTP, and making sure every admin login has MFA.

## Status

Active since 2026-12-03 (Aaron: "let's kick this project off"). Split out of [Get full use out of the UDM Pro (segmentation, security, built-in features)](<Get full use out of the UDM Pro (segmentation, security, built-in features).md>) the same day because security reaches past UniFi. In progress: the read-only audit (Plan step 1) and a survey of other well-regarded security-hardening skills.

## Plan

1. **Read-only audit (Claude, Tier 1).** The audit produces a ranked findings list in this note that drives the steps below.
   - **Internet exposure.** Check port forwards (32400 for Plex and 51820 for WireGuard as of 2026-11-08), UPnP leases, DDNS names and firewall rules on both WANs. Ting Fiber is coming as WAN2, so check that WAN2 doesn't open anything new. To see what the internet sees, Aaron looks the WAN IPs up himself on a passive scanner such as Shodan (`https://www.shodan.io/host/<WAN IP>`). Claude doesn't send the home's IPs to an outside service.
   - **Accounts.** List every admin login (UniFi OS and Ubiquiti cloud access, TrueNAS, HA, Dockhand, Plex, the arr apps, Kuma) and whether it has MFA.
   - **Patch state.** Firmware and OS update state of the UDM, switches, APs and VMs.
   - **Plaintext credentials.** List every service where credentials cross the LAN over plaintext HTTP.
   - **Client inventory.** Every client on 192.168.1.0/24, classified by trust level (server, personal device, IoT, camera, guest).
2. **UDM Pro protections.** Turn on IDS/IPS and region blocking, and review UPnP and rate controls: [UDM Pro hardening review (UPnP, geo restrictions, rate controls)](<UDM Pro hardening review (UPnP, geo restrictions, rate controls).md>). IDS/IPS was off as of 2026-11-08. IPS on the UDM Pro costs WAN throughput, so check its rated IPS throughput before Ting Fiber 2000 is live. Send IDS/IPS alerts into HA through the existing Alert2 pipeline.
3. **Segmentation.** Add VLANs for IoT, cameras (Protect), guests and possibly servers, with zone-based firewall rules. Consider PPSK (one SSID, a passphrase per VLAN) over extra SSIDs. Disruptive: use maintenance mode, and make it Tier 2 or 3 when it happens.
4. **Plaintext credentials off the LAN.** [Serve Dockhand over HTTPS and review its settings](<Serve Dockhand over HTTPS and review its settings.md>), which also covers ha-mcp, plus anything else step 1 finds.
5. **Fewer open ports.** Decide whether Plex and other public services stay on port forwards or move behind [Cloudflare Tunnel - WAF for public-facing services](<Cloudflare Tunnel - WAF for public-facing services.md>). WireGuard stays a forward, because a tunnel can't carry it.
6. **Code audit of the repo** with Cloudflare's security-audit skill (see Decisions). Point it at `~/homelab`. The scripts, systemd units, compose files and HA YAML there include real trust boundaries, such as the claude-fix webhook listener that lets an HA tap start a Claude run, and secret handling through `homelab-secret`. Run it once, in a fresh session, scoped to the repo, and treat it as partial coverage. Its reports land on the VM's unbacked disk, so the findings are summarised into this note (no secrets) when the run ends.

## Decisions

- **2026-12-03, split from the UDM Pro project (Aaron).** Security is big enough to stand alone, and the UDM project framed it only as "use the built-ins", which left out Dockhand's plaintext tokens, internet-exposed services and account MFA. The UDM project keeps the non-security built-ins: WAN failover, QoS, DNS/Pi-hole and syslog. Rejected: broadening the UDM project into a security project, because it would then reach well past UniFi.
- **2026-12-03, Cloudflare's security-audit skill is for repo code, not the network.** Aaron asked to consider [cloudflare/security-audit-skill](https://github.com/cloudflare/security-audit-skill) (MIT; [announcement](https://blog.cloudflare.com/build-your-own-vulnerability-harness), 2026-06-18). It audits a source-code repository in six phases (recon, parallel hunter agents, independent verifiers, schema-validated findings, report). It explicitly won't touch live systems: "Do not probe deployed endpoints, external services, shared infrastructure, production identities". Deployment facts missing from the repo become `needs_validation`, not findings. So it doesn't cover steps 1 to 5. Those come from `unifi-api`, `truenas-api` and the UDM's own features. It fits step 6, the code in `~/homelab`.
  - **Install:** `npx skills add https://github.com/cloudflare/security-audit-skill --skill security-audit`. Needs Node.js. It writes reports to `~/security-audit-skill/<repo>/run-<N>`, outside the repo, so they can't be committed by accident. The VM has no OS-enforced sandbox, so the skill won't run target code and leaves those leads as `needs_validation`. That's acceptable here.
  - **Before installing:** read its SKILL.md in full first, because it's third-party instructions loaded into Claude.
  - **Cost:** it runs many parallel subagents. A full run is heavy on Claude Pro and could use most of a 5-hour usage window. Cloudflare says a single run finds roughly half of what repeated runs find. One scoped run, not a recurring one.

## Open questions

- Do the servers (Big Boi, the HA VM, the ClaudeCode VM, the Plex VM) stay on the current LAN or move to a server VLAN? Re-addressing touches DHCP reservations, NFS exports, Kuma monitors, and IPs hard-coded in the repo and the vault.
- Which IoT devices must stay reachable from HA across VLANs, and does the UDM's mDNS reflection plus firewall rules cover Hue, Lutron, Sonos, HomeKit through Scrypted and HA discovery? This is the main risk of segmenting.
- Priority relative to the Ting WAN and rack work: medium for now.
