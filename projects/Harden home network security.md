---
type: project
status: active
priority: medium
next_step: '2026-12-11: IPS is in Notify and Block. Finding 11''s certificate waits for Pillar 2 (local DNS); open there: per-name vs wildcard. Aaron: submit the TrueNAS security report (draft in the 2026-12-11 change note) at security.truenas.com. Optional: turn off Wi-Fi on the three wired Sonos (STP loop, 2026-11-19 change). Aaron: MFA on HA users, Dockhand and Kuma; the Shodan lookup; the unknown clients go into the addressing plan.'
system:
- '[[UniFi (UDM Pro)]]'
- '[[TrueNAS SCALE (Big Boi)]]'
- '[[Dockhand]]'
- '[[Home Assistant (integrations and automations)]]'
parent: '[[Design and build the home network architecture]]'
---

# Harden home network security

## Goal

Know exactly what is reachable from the internet and from each device on the LAN, and cut both down to what's needed: segment the flat LAN, use the UDM Pro's own protections, get credentials off plaintext HTTP, and put MFA on every admin login.

## Status

Active since 2026-12-03 (Aaron: "let's kick this project off"); Pillar 6 of [Design and build the home network architecture](<Design and build the home network architecture.md>) since 2026-12-05. The read-only audit ran 2026-12-03 ([change](<../changes/2026-12-03 Audited home network security (read-only, step 1 of the hardening project).md>)). Fixed: findings 3, 5, 6, and the 2FA half of 4. Slimmed 2026-12-08; the full IPS detection log and earlier wording are in git history.

**IPS in Notify and Block since 2026-12-11** ([change](<../changes/2026-12-11 UDM Pro IPS switched to Notify and Block, with detection exclusions for GitHub and Umbrella block pages.md>)), with detection exclusions for `140.82.112.0/20` (GitHub) and `146.112.61.0/24` (Umbrella block pages). The week's review that led to it: Count to 2026-12-11 05:29 MST, seven days in: 28 `unifi_threat` alerts (`alert2.homelab_unifi_threat` history), no honeypot hits, three kinds. (1) 16 true positives, all inbound to the Plex forward (192.168.1.116:32400) from US cloud and scanner addresses (Azure, Google Cloud, DigitalOcean, Palo Alto's attack-surface scanner; 161.35.127.76 five times) on the CINS Army and DShield reputation lists (signatures seen 2403333, 2403362, 2403520, 2403525, 2402000, 2403516, 2403323, 2403574), all single SYNs except one ET SCAN Zmap User-Agent (Inbound) (2029054, policy "Scanning Activity") from 20.118.219.154 on 2026-12-11 03:31, which completed a handshake and got 670 bytes back from Plex. Internet-wide scanning of an open port; region blocking lets them through because they're in the US, and blocking should drop them, so keep the CINS and DShield signatures on. (2) 4 false positives on ET SCAN Potential SSH Scan OUTBOUND (2003068): git over SSH to GitHub (140.82.112.3/.4, 140.82.114.3) from Aaron's MacBook `mbp-017446` (3) and from the ClaudeCode VM (1, 2026-12-07 21:01, during a run of vault pushes). Blocking would have cut git over SSH on both, hence the GitHub exclusion. (3) New 2026-12-10 09:07: 8 alerts in 6 s on ET USER_AGENTS Observed Suspicious UA (Chrome) (2027916, policy "Malicious User Agents"), Chrome on the MacBook sending HTTP to 146.112.61.106 with `UNIFIdstDomain` chrome.cloudflare-dns.com over Internet 2. 146.112.61.106 is `hit-adult.opendns.com`, a Cisco Umbrella/OpenDNS block page: the Mac's DNS answered Chrome's DNS-over-HTTPS endpoint with a block page, so the Mac resolves through Umbrella, not the 1.1.1.1 the LAN's DHCP hands out: it's Aaron's work machine, which uses Umbrella (Aaron, 2026-12-11). Harmless; excluded on 2026-12-11. Alert2 throttled that burst after four pushes and sent one summary at 10:07. Alert payloads usually carry only `src`, so the push names the IP; the relay reads `UNIFIclient*` only, so `client` stays "an unknown client" for threats.

## Findings (audit 2026-12-03, ranked)

**Already right at audit time.** The internet reaches two ports: 51820 (WireGuard, the UDM) and 32400 (the Plex VM). UniFi's 65 predefined zone policies block the rest; UPnP and IPv6 are off; the UDM's UI isn't on the WAN; firmware current with auto-upgrade at 03:00; HA has no Nabu Casa link and no SSH; the ClaudeCode VM is key-only with no root login.

1. **High: flat LAN with about 40 cloud IoT devices next to the servers** (all 59 clients on 192.168.1.0/24, posture `ALLOW_ALL`). → Pillar 4; layout C decided 2026-12-08 (IoT, cameras out; servers and trusted clients stay).
2. **High: admin credentials cross the LAN in plaintext.** Dockhand's full-admin tokens, the Sonarr/Radarr/Prowlarr logins, MQTT on HA port 1883, the claude-fix listener's bearer token (port 8765, all interfaces), HA itself on plain HTTP 8123 (logins and Companion tokens), and ha-mcp's secret URL on HTTP 9584. → Pillar 3.
3. **Fixed 2026-12-04:** IPS (Notify), honeypot and US-only inbound region blocking on, Teleport removed ([change](<../changes/2026-12-04 Turned on UDM Pro IPS (notify), honeypot and inbound US-only region blocking; removed Teleport.md>)), with alerts into Alert2 ([change](<../changes/2026-12-04 UniFi honeypot and IPS detections now alert through HA (Alarm Manager webhook to Alert2).md>)).
4. **2FA fixed 2026-12-05 ([change](<../changes/2026-12-05 Turned on 2FA for the TrueNAS web UI (truenas_admin, Proton Authenticator).md>)); still open: the TrueNAS UI listens on every interface** with an empty allowlist. → Pillar 3/4.
5. **Fixed 2026-12-05:** Big Boi SSH key-only as `truenas_admin`, weak ciphers (AES128-CBC, NONE) off ([change](<../changes/2026-12-05 Big Boi SSH is key-only, weak ciphers off; admin SSH moves to truenas_admin.md>)).
6. **Fixed 2026-12-04:** the Plex VM is key-only; `50-cloud-init.conf` had left password login on ([change](<../changes/2026-12-04 Plex VM SSH is key-only (cloud-init had left password login on).md>)).
7. **Accepted 2026-12-05:** Plex's forward accepts any US source, IPS-inspected (see Decisions).
8. **Medium: the UDM can be managed from the cloud** (UniFi cloud sign-in on; Site Magic still `enabled` with no local toggle, 2026-12-08). Teleport is off. MFA on the Ubiquiti account: confirmed by Aaron 2026-12-08.
9. **Low: Wi-Fi** runs WPA2/WPA3 transition with PMF optional, for old IoT. → Pillar 4 (trusted SSID to WPA3, PMF required).
10. **Low: the `claude-readonly` TrueNAS API key never expires.**
11. **High, found 2026-12-05: the read-only TrueNAS API key can read the internal CA's private key.** `certificate.query` masks the leaf key but returns the nested `signedby` CA `truenas-ca` with its private key in clear (TrueNAS 25.04.2.6). The key also reached a Claude session transcript on the ClaudeCode VM and the model. Treat `truenas-ca` as exposed. Done so far: removed from Aaron's Mac's System keychain ([change](<../changes/2026-12-08 Removed the leaked TrueNAS CA from Aaron's Mac (it was trusted system-wide).md>)); the iPhone never trusted it; Big Boi's *Add to Trusted Store* unticked by Aaron 2026-12-08 and confirmed `false` (nothing used it: the CA signed only `truenas-cert`, no replication, directory services or KMIP, cloud sync goes to B2's public CA). **To finish, in Pillar 3:**
    1. Naming scheme (decided 2026-12-08: flat `<service>.thespriggs.com`).
    2. Cloudflare token: reuse the existing "UDM Pro DDNS - thespriggs.com" token, which already has Zone DNS:Edit on `thespriggs.com` (Aaron, 2026-12-11).
    3. TrueNAS ACME DNS authenticator; check the read-only key gets the token back masked, without printing it.
    4. ACME certificate for the TrueNAS name, UI switched to it (Tier 3).
    5. Delete `truenas-cert` and `truenas-ca` (Tier 3).
    6. Report the bug to TrueNAS from Aaron's account, at the private portal https://security.truenas.com/ (not public issues). Claude's draft is in the [2026-12-11 change note](<../changes/2026-12-11 TrueNAS read-only role also reads SSH host private keys (finding 11 steps 6-7).md>); Aaron submits it.
    7. Done 2026-12-11 (same change note). `ssh.config` also gives the read-only role the SSH host private keys; they never reached a transcript, so no rotation is needed. Everything else tested is masked. `truenas-api` now redacts private keys before printing.

**Aaron confirms.** MFA: Ubiquiti, Plex, Cloudflare and 1Password confirmed (Aaron, 2026-12-08); still to confirm: every HA user, Dockhand, Kuma. Shodan: Aaron looks up the Ting WAN IP (`https://www.shodan.io/host/<IP>`). Unknown clients (.41 Wistron Neweb, .51 Shenzhen Intelliro, .60 u-blox, .98 Chongqing Fugui, .124, .178, .213 Google, and two `g6-instant` entries at .99 and .236): identified as part of the addressing plan (Aaron's guesses 2026-12-08: .41 loft Hisense TV, .60 the Rivian, .178 Switch 2, .98/.124 still unknown (not Aaron's office Govee, which is .51), .213 a Google speaker or Nest Hub; the two extra `g6-instant` are new G6 Instants he added; details in the Pillar 4 note). `mbp-017446` is Aaron's work MacBook, employer-managed with Cisco Umbrella DNS (Aaron, 2026-12-11); his personal Mac is `Aarons-MacBook-Pro`.

**Who makes fixes.** Claude is read-only on UniFi and can't touch TrueNAS auth or SSH, so UDM and TrueNAS auth fixes are Aaron's steps, verified by Claude. Auth and TLS changes are Tier 3.

## Plan

1. **Read-only audit.** Done 2026-12-03.
2. **UDM protections.** Done 2026-12-04 ([UDM Pro hardening review (UPnP, geo restrictions, rate controls)](<UDM Pro hardening review (UPnP, geo restrictions, rate controls).md>)); Notify and Block since 2026-12-11 ([change](<../changes/2026-12-11 UDM Pro IPS switched to Notify and Block, with detection exclusions for GitHub and Umbrella block pages.md>)). Alerts since 2026-12-11: inbound blocks never push; detections from a LAN device push as medium ([change](<../changes/2026-12-11 UniFi IPS alerts push only for LAN devices; inbound blocks are silent.md>)).
3. **Segmentation, plaintext credentials, open ports.** Handed to Pillars 4, 3 and 5 of the architecture project on 2026-12-05.
4. **MFA and unknown clients.** See Findings.
5. **Code audit of `~/homelab`** with Cloudflare's security-audit skill and Trail of Bits' `insecure-defaults`, `sharp-edges` and `supply-chain-risk-auditor`, once, in a fresh session, scoped to the repo. Reports land on the VM's unbacked disk, so findings are summarised here (no secrets) when the run ends.

## Decisions

- **2026-12-03, split from the UDM Pro project (Aaron).** Security reaches past UniFi (Dockhand tokens, exposed services, account MFA). Rejected: broadening the UDM project.
- **2026-12-03, Cloudflare's [security-audit skill](https://github.com/cloudflare/security-audit-skill) is for repo code only.** It refuses to probe live systems, so it fits step 5, not the network. Install with `npx skills add https://github.com/cloudflare/security-audit-skill --skill security-audit` after reading its SKILL.md in full; reports go to `~/security-audit-skill/<repo>/run-<N>`. One run is heavy on Claude Pro (many subagents) and finds roughly half of what repeated runs find.
- **2026-12-03, other skills surveyed.** Use [Trail of Bits skills](https://github.com/trailofbits/skills) (read-only against code). Borrow GoldenWing's container and VPS checklists without installing (one maintainer). Rejected: the community `/hardening` skill (changes live hosts, installs offensive tools), Snyk Fix (account, edits code), offensive bundles. Read every skill's SKILL.md and scripts before installing (Snyk's ToxicSkills found prompt injection in 36 %).
- **2026-12-03, UDM batch (Aaron).** Aaron makes UDM changes in the UI and Claude verifies by API (a write-capable UniFi account rejected for now; revisit if Pillar 4 needs dozens of changes). Region blocking inbound only, US only, and it had to pass a non-US reply test. Site Magic off. IPS in Notify for about a week, then Notify and Block. Alerts go Alarm Manager → HA webhook → Alert2, not UniFi push alone, so maintenance mode mutes them.
- **2026-12-05, the Plex 32400 forward stays (Aaron).** He wants to invite remote viewers later. UniFi has no per-forward rate limit (`src_limiting_enabled` is a source allowlist), and nftables rate limiting on the Plex VM was rejected because plex.tv tokens leave no password form to brute-force. Coverage: US-only region blocking, IPS, weekly Plex updates. Plex "Secure connections = Required" was offered and not taken.
- **2026-12-08, no paid CyberSecure subscription for now (Aaron agreed).** The free 33,588-signature set already catches the scans, and the UDM is at 80 % memory.
- **2026-12-11, the work MacBook keeps its SSH key on the ClaudeCode VM and stays on the Home network for now (Aaron: "I do sometimes SSH in from here because I just have it up, so let's leave it for now").** Claude had suggested the guest network and removing `aspriggs@mbp-017446` from `authorized_keys`, because the laptop is employer-managed and the VM holds the homelab admin credentials. Revisit when Pillar 4 places clients. Its DNS goes to Umbrella, so it won't resolve the internal names.
- **2026-12-11, IPS to Notify and Block with whole-subnet exclusions (Aaron).** Aaron asked whether to wait for more alerts; Claude said no: a week on Notify had shown a steady pattern, and the new outbound alert catches rare traffic that only shows up later. Per-signature suppression was Claude's first choice, but Network 11.1's UI no longer offers it, so GitHub's git range and the Umbrella block pages are excluded from analysis entirely. If either range moves, one connection is blocked and the alert names the new address. Rejected: SSH over 443 to GitHub (config changes on both machines).
- **2026-12-11, IPS alerts push only for major concerns (Aaron: "Honestly I don't need push notifications for these unless there's something that's a major concern").** Inbound detections (internet scanners, blocked at the edge) never push and are left out of the 09:00 report; they keep their fire counts for the monthly prune. Detections from a LAN device push as medium, and honeypot hits as before. Quiet hours still apply, so an overnight one only shows as a passive line in the 09:00 report. Rejected: dropping inbound events in the relay without reporting them to Alert2 (that would lose the fire counts).
- **2026-12-11, the TrueNAS certificate waits for local DNS (Pillar 2) (Aaron).** Until then `truenas.thespriggs.com` would have nowhere to resolve: clients query 1.1.1.1 directly, and the UDM doesn't intercept port 53 (`dig @1.1.1.1 id.server CH TXT` answered `den01`, Cloudflare Denver), so UDM records stay invisible. Rejected: making the UDM the house DNS now, and hosts-file entries on Aaron's Mac. Accepted: the leaked CA's certificate stays on the TrueNAS UI meanwhile. Nothing trusts that CA any more (Mac, iPhone, Big Boi). Per-name vs wildcard certificate is still open; Aaron wants more information. Token: reuse the UDM DDNS token rather than a dedicated one (Aaron); one secret, shared rotation.

## Open questions

- Which IoT devices must HA reach across VLANs, and does mDNS reflection plus firewall rules cover Hue, Lutron, Sonos, HomeKit via Scrypted and HA discovery? Carried in Pillar 4.
