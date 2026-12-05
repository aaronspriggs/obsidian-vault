---
type: project
status: active
priority: medium
next_step: '2026-12-05: findings 3, 5, 6 and the 2FA half of 4 are fixed. Next: review IPS detections around 2026-12-11 and switch to Notify and Block; then pick from plaintext credentials (step 4), Plex forward rate limiting, or segmentation as a child project.'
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

Active since 2026-12-03 (Aaron: "let's kick this project off"). Split out of [Get full use out of the UDM Pro (segmentation, security, built-in features)](<Get full use out of the UDM Pro (segmentation, security, built-in features).md>) the same day because security reaches past UniFi. The read-only audit (Plan step 1) ran on 2026-12-03 ([change note](<../changes/2026-12-03 Audited home network security (read-only, step 1 of the hardening project).md>)); the findings are below. Fixed so far: finding 3 (UDM protections, 2026-12-04) and finding 5 (Big Boi SSH key-only as `truenas_admin`, weak ciphers off, 2026-12-05) and the 2FA half of finding 4 (2026-12-05). Finding 6 too: the Plex VM is key-only since 2026-12-04. Still waiting on Aaron: the checks Claude can't make (list at the end of Findings).

## Findings (audit 2026-12-03, ranked)

**What's already right.** The internet sees two ports. Port 51820 (WireGuard) reaches the UDM, and port 32400 reaches the Plex VM. Every other inbound path is blocked by UniFi's predefined zone policies (65 predefined, 0 custom). UPnP is off. IPv6 is off on both WANs. The UDM's admin UI isn't open on the WAN. Every online UniFi device is on current firmware, with auto-upgrade at 03:00. The USW Pro Max 16 PoE and the Basement Flex 2.5G were offline at audit time, so their firmware state is unknown. UniFi OS is 6.0.19 and Network is 11.1.61. TrueNAS 25.04.2.6 shows no update on its train. HA has no Nabu Casa cloud link, so remote access goes only through WireGuard, and HA has no SSH listening. The ClaudeCode VM accepts SSH keys only and refuses root login.

1. **High: flat LAN with about 40 cloud IoT devices next to the servers.** All 59 clients share 192.168.1.0/24, and `default_security_posture` is `ALLOW_ALL`. The IoT devices include Twinkly ×5, Litter Robot, Prusa MK4, Dyson ×2, Meross, Dreame vacuum, Levoit, ChargePoint, Enphase Envoy, Rachio, Flo, ecobee ×2, Nest/Google ×6, WiiM and Sonos ×8. Any one of them can reach Big Boi's SMB/NFS, HA, Dockhand and the ClaudeCode VM. → Plan step 3.
2. **High: admin credentials cross the LAN in plaintext.** These are Dockhand's full-admin tokens, the forms logins of Sonarr, Radarr and Prowlarr (all over HTTP), MQTT on HA port 1883, and the claude-fix listener's bearer token (HTTP on port 8765, which listens on all interfaces). Finding 1 makes this worse. → Plan step 4.
3. **High: the UDM's threat features are all off.** IDS/IPS is `disabled`, region blocking (`usg_geo`) is off, there are no DNS filters, and the honeypot is off. → Plan step 2.
4. **2FA fixed 2026-12-05 ([change](<../changes/2026-12-05 Turned on 2FA for the TrueNAS web UI (truenas_admin, Proton Authenticator).md>)); the UI still listens on every interface.** Was: **High: TrueNAS admin has no 2FA.** `truenas_admin` is FULL_ADMIN, password-only, and 2FA is disabled system-wide. The web UI listens on every interface (HTTP 80 redirects to 9443) with an empty allowlist.
5. **Fixed 2026-12-05 ([change](<../changes/2026-12-05 Big Boi SSH is key-only, weak ciphers off; admin SSH moves to truenas_admin.md>)): SSH is key-only as `truenas_admin` and both weak ciphers are off.** Was: **Medium: TrueNAS SSH allows weak ciphers.** `weak_ciphers` is `["AES128-CBC","NONE"]`. TrueNAS's docs say NONE allows "unencrypted SSH connections". In practice it adds HPN's `NoneEnabled yes`, so the session stops encrypting after authentication if the client asks for it ([SCALE 24.04 SSH screen](https://www.truenas.com/docs/scale/24.04/scaleuireference/systemsettings/services/sshservicescreenscale/)). No recorded decision says either cipher is needed. Password SSH is on for `aspriggs`. The System note already records "2FA not configured" for `truenas_admin`, with no reason given.
6. **Fixed 2026-12-04 ([change](<../changes/2026-12-04 Plex VM SSH is key-only (cloud-init had left password login on).md>)): the cause was `50-cloud-init.conf`, now `no`.** Was: **Medium: the Plex VM still offers SSH password login.** `99-local.conf` says `PasswordAuthentication no`, yet the server advertises `publickey,password`. The likely cause is that `50-cloud-init.conf` sets it to yes, and sshd takes the first value it reads. `claude` can't read that file, so this needs confirming with sudo.
7. **Accepted 2026-12-05 (see Decisions): the forward stays open, US-only, IPS-inspected.** Was: **Medium: Plex's port forward accepts any source** (no source limit and no geo-blocking). → Plan step 5 and the [hardening review](<UDM Pro hardening review (UPnP, geo restrictions, rate controls).md>).
8. **Medium: the UDM can be managed from the cloud.** UniFi cloud sign-in (`unifi_idp_enabled`), Teleport and Site Magic site-to-site VPN are all on. Their exposure is the Ubiquiti account, so that account needs MFA, and Teleport and Site Magic should be turned off if they're unused.
9. **Low: Wi-Fi.** "Ayo Rivah" runs WPA2/WPA3 transition mode with PMF optional, kept that way for older IoT devices. After segmentation, the trusted SSID can move to WPA3 with PMF required.
10. **Low: one TrueNAS API key never expires.** It's `claude-readonly` (read-only).

**Claude can't check these; Aaron confirms them.** First, look up the WAN IP on Shodan. Second, confirm MFA on the Ubiquiti account, the Plex account, Cloudflare, 1Password, every HA user, Dockhand and Kuma. Third, identify these clients: .41 (Wistron Neweb), .51 (Shenzhen Intelliro), .60 (u-blox), .98 (Chongqing Fugui), .124, .178, and .213 (Google). The wired `mbp-017446` is Aaron's MacBook, which has a key on the ClaudeCode VM. Two `g6-instant` entries also appear, at .99 and .236.

**Who can make the fixes.** Claude's accounts are read-only on UniFi, and on TrueNAS they can't touch auth or SSH settings. So the quick wins for findings 3, 4, 5, 6 and 8 are either Aaron's steps or need wider Claude access first. Auth and TLS changes are Tier 3.

## Plan

1. **Read-only audit (Claude, Tier 1). Done 2026-12-03; see Findings.**
   - **Internet exposure.** Check port forwards (32400 for Plex and 51820 for WireGuard as of 2026-11-08), UPnP leases, DDNS names and firewall rules on both WANs. Ting Fiber is coming as WAN2, so check that WAN2 doesn't open anything new. To see what the internet sees, Aaron looks the WAN IPs up himself on a passive scanner such as Shodan (`https://www.shodan.io/host/<WAN IP>`). Claude doesn't send the home's IPs to an outside service.
   - **Accounts.** List every admin login (UniFi OS and Ubiquiti cloud access, TrueNAS, HA, Dockhand, Plex, the arr apps, Kuma) and whether it has MFA.
   - **Patch state.** Firmware and OS update state of the UDM, switches, APs and VMs.
   - **Plaintext credentials.** List every service where credentials cross the LAN over plaintext HTTP.
   - **Client inventory.** Every client on 192.168.1.0/24, classified by trust level (server, personal device, IoT, camera, guest).
2. **UDM Pro protections. Done 2026-12-04, alerts included ([alerting change](<../changes/2026-12-04 UniFi honeypot and IPS detections now alert through HA (Alarm Manager webhook to Alert2).md>)); the switch to blocking is still to come** ([change](<../changes/2026-12-04 Turned on UDM Pro IPS (notify), honeypot and inbound US-only region blocking; removed Teleport.md>)). Turn on IDS/IPS and region blocking, and review UPnP and rate controls: [UDM Pro hardening review (UPnP, geo restrictions, rate controls)](<UDM Pro hardening review (UPnP, geo restrictions, rate controls).md>). IDS/IPS was off as of 2026-11-08. IPS on the UDM Pro costs WAN throughput, so check its rated IPS throughput before Ting Fiber 2000 is live. Send IDS/IPS alerts into HA through the existing Alert2 pipeline.
3. **Segmentation.** Add VLANs for IoT, cameras (Protect), guests and possibly servers, with zone-based firewall rules. Consider PPSK (one SSID, a passphrase per VLAN) over extra SSIDs. Disruptive: use maintenance mode, and make it Tier 2 or 3 when it happens.
4. **Plaintext credentials off the LAN.** [Serve Dockhand over HTTPS and review its settings](<Serve Dockhand over HTTPS and review its settings.md>), which also covers ha-mcp, plus anything else step 1 finds.
5. **Fewer open ports.** Decide whether Plex and other public services stay on port forwards or move behind [Cloudflare Tunnel - WAF for public-facing services](<Cloudflare Tunnel - WAF for public-facing services.md>). WireGuard stays a forward, because a tunnel can't carry it.
6. **Code audit of the repo** with Cloudflare's security-audit skill and Trail of Bits' `insecure-defaults`, `sharp-edges` and `supply-chain-risk-auditor` (see Decisions). Point it at `~/homelab`. The scripts, systemd units, compose files and HA YAML there include real trust boundaries, such as the claude-fix webhook listener that lets an HA tap start a Claude run, and secret handling through `homelab-secret`. Run it once, in a fresh session, scoped to the repo, and treat it as partial coverage. Its reports land on the VM's unbacked disk, so the findings are summarised into this note (no secrets) when the run ends.

## Decisions

- **2026-12-03, split from the UDM Pro project (Aaron).** Security is big enough to stand alone, and the UDM project framed it only as "use the built-ins", which left out Dockhand's plaintext tokens, internet-exposed services and account MFA. The UDM project keeps the non-security built-ins: WAN failover, QoS, DNS/Pi-hole and syslog. Rejected: broadening the UDM project into a security project, because it would then reach well past UniFi.
- **2026-12-03, Cloudflare's security-audit skill is for repo code, not the network.** Aaron asked to consider [cloudflare/security-audit-skill](https://github.com/cloudflare/security-audit-skill) (MIT; [announcement](https://blog.cloudflare.com/build-your-own-vulnerability-harness), 2026-06-18). It audits a source-code repository in six phases (recon, parallel hunter agents, independent verifiers, schema-validated findings, report). It explicitly won't touch live systems: "Do not probe deployed endpoints, external services, shared infrastructure, production identities". Deployment facts missing from the repo become `needs_validation`, not findings. So it doesn't cover steps 1 to 5. Those come from `unifi-api`, `truenas-api` and the UDM's own features. It fits step 6, the code in `~/homelab`.
  - **Install:** `npx skills add https://github.com/cloudflare/security-audit-skill --skill security-audit`. Needs Node.js. It writes reports to `~/security-audit-skill/<repo>/run-<N>`, outside the repo, so they can't be committed by accident. The VM has no OS-enforced sandbox, so the skill won't run target code and leaves those leads as `needs_validation`. That's acceptable here.
  - **Before installing:** read its SKILL.md in full first, because it's third-party instructions loaded into Claude.
  - **Cost:** it runs many parallel subagents. A full run is heavy on Claude Pro and could use most of a 5-hour usage window. Cloudflare says a single run finds roughly half of what repeated runs find. One scoped run, not a recurring one.

- **2026-12-03, other security skills surveyed (Aaron asked).** None covers UniFi, TrueNAS or Home Assistant. The network, NAS and HA work stays with Claude's own API reads and the vendors' built-ins.
  - **Use: [Trail of Bits skills](https://github.com/trailofbits/skills).** Published by a security firm, CC BY-SA 4.0. Add `insecure-defaults` and `sharp-edges` to step 6, plus `supply-chain-risk-auditor` for the repo's Python dependencies. All three are read-only against code. Whether they understand shell, systemd and compose files isn't stated, so check that on the first run.
  - **Borrow without installing: GoldenWing's [docker-container-security and vps-hardening](https://github.com/GoldenWing-360/claude-security-skills).** MIT, but one person maintains them and the repo has 23 stars. Their checklists are worth using in the container and VM steps: non-root, `cap_drop`, `no-new-privileges`, binding ports to 127.0.0.1, and the warning that Docker bypasses UFW.
  - **Rejected: the community `/hardening` skill ([anthropics/skills#766](https://github.com/anthropics/skills/discussions/766)).** It changes live hosts (SSH, firewall, sysctl, a GRUB password), installs Nmap, Nikto and John the Ripper on the target, has only been tested on Ubuntu 24.04, and its results are self-reported.
  - **Rejected: the rest.** Snyk Fix needs a Snyk account and edits code. SecSkills and the SecLists bundles are offensive tooling. The vendor "best of" lists are mostly web-app and smart-contract skills.
  - **Install policy, from Snyk's ToxicSkills research (prompt injection in 36% of skills tested).** Read every skill's SKILL.md and bundled scripts in full before installing it.

- **2026-12-03, UDM batch (Aaron's answers):**
  - **Who makes the changes.** Aaron makes the UDM changes in the UI. Claude gives exact paths and values and verifies each one with the read-only API. Rejected for now: a write-capable UniFi account for Claude. Revisit at segmentation, which needs dozens of changes.
  - **Region blocking.** Inbound only, everything except the US. Aaron accepts that WireGuard won't connect from abroad and that non-US Plex users are cut off. Outbound stays open.
  - **Site Magic** goes off. The controller has one site (`default`), so it has nothing to connect to.
  - **Teleport.** Aaron isn't sure whether he uses it. He checks the Teleport client list in the UI before it's turned off. WireGuard (three peers: aaron-iphone, aaron-mac, aaron-ipad) stays the remote-access path.
  - **IDS/IPS and honeypot.** IPS starts in Notify mode with all categories on LAN, and the honeypot goes on at 192.168.1.2, outside the DHCP pool. After about a week of reviewing alerts, IPS moves to Notify and Block.
  - **Alerts.** Alarm Manager sends to an HA webhook, which feeds Alert2, so these alerts sit with the other homelab alerts, follow maintenance mode, and get ack/snooze and fire counts. Rejected: UniFi app push on its own, which would be a second alert stream that maintenance mode can't mute. If Alarm Manager has no webhook action, the fallback is a poller on this VM reading the read-only API.
  - **Region blocking has to pass a test.** It doesn't count as done until a reply from a non-US server gets back in. That protects Zoom and Teams peer-to-peer calls and any foreign work VPN gateway, for Aaron and his wife. If replies are dropped, the toggle is replaced by a zone policy that blocks only new connections from non-US sources.
- **2026-12-05, the Plex 32400 forward stays (Aaron).** Today only Aaron and his wife watch remotely, but Aaron wants to invite others later, so closing it in favour of WireGuard was rejected. UniFi has no rate limiting for a port forward: `src_limiting_enabled` restricts the forward to listed source IPs, which would break cellular and invited viewers. Rate-limiting 32400 with nftables on the Plex VM was rejected too: Plex sign-in goes through plex.tv tokens, so there's no password form to brute-force, and a connection cap mostly throttles normal clients. What covers the forward: US-only region blocking, IPS on the Plex VM's traffic, and weekly Plex updates (homelab-update). Invited viewers outside the US will be blocked by region blocking; revisit then. Plex's Secure connections = Required was offered and not taken (Plex still answers plain HTTP on 32400; some older clients fail under Required).

## Open questions

- Do the servers (Big Boi, the HA VM, the ClaudeCode VM, the Plex VM) stay on the current LAN or move to a server VLAN? Re-addressing touches DHCP reservations, NFS exports, Kuma monitors, and IPs hard-coded in the repo and the vault.
- Which IoT devices must stay reachable from HA across VLANs, and does the UDM's mDNS reflection plus firewall rules cover Hue, Lutron, Sonos, HomeKit through Scrypted and HA discovery? This is the main risk of segmenting.
- Priority relative to the Ting WAN and rack work: medium for now.
