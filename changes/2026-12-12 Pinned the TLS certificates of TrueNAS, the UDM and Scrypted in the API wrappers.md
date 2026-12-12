---
date: 2026-12-12
type: fix
system:
- '[[ClaudeCode (VM)]]'
- '[[TrueNAS SCALE (Big Boi)]]'
- '[[UniFi (UDM Pro)]]'
project: '[[Harden home network security]]'
commit: https://github.com/aaronspriggs/spriggs-homelab/commit/77ca620
---

## What changed

Four tools on the ClaudeCode VM now check each server's TLS certificate against a pinned SHA-256 fingerprint and refuse before sending any credential:

- `truenas-api` (read-only key and `claude-maint` write key), pinned to Big Boi `cd5ca58a…439c72`;
- `truenas-alert-relay` (read-only key every 5 min), same pin;
- `unifi-api` (UniFi read-only login), pinned to the UDM `b4b09dba…3b3878`;
- `scrypted-api` (Scrypted admin login), pinned to `4F:66:6E:4E…0F:1A`.

`scrypted-api` no longer sets `NODE_TLS_REJECT_UNAUTHORIZED=0`, which had turned verification off for the whole process. It now trusts the Scrypted certificate for that host and port only; every other connection gets Node's normal checks.

## Why

Fixes the three high findings of the [code audit](<2026-12-12 Security audit of the homelab repo (Cloudflare unit review and Trail of Bits sharp-edges).md>), plus `unifi-api`. All four connected with certificate checks off, so any device on the flat LAN that intercepted the connection received the credential. TrueNAS's automatic revocation of keys sent over plain HTTP never fired, because the transport was TLS. Tier 3 (TLS); Aaron approved the plan on 2026-12-12.

## How

- **TrueNAS (websocket-client).** It compares `ws.sock.getpeercert(binary_form=True)` with the pin after the handshake and before `auth.login_ex`.
- **UniFi.** urllib3's `assert_fingerprint` is set through a mounted `requests` adapter, so the check runs inside the handshake.
- **Scrypted.** `@scrypted/client` takes no TLS options, so `tls.connect` is wrapped for 192.168.1.218:10443. The wrapper adds the certificate as the CA and a `checkServerIdentity` that compares `fingerprint256`.

Pins were taken from this VM with `openssl s_client` on 2026-12-12. Each tool was tested with the real pin (works) and a wrong one (refused before the login, with the seen fingerprint in the error). The tools were deployed by `install` to the paths in `deployed.tsv`, and `make check` was clean afterwards.

**When a certificate changes**, the tool refuses and prints the new fingerprint. Verify that fingerprint on the host itself, not from the same connection, then update the constant in the repo and redeploy.
- The UDM's self-signed certificate expires 2027-01-04, and UniFi OS replaces it itself, so `unifi-api` will need a new pin then.
- Scrypted's expires 2031-10-17.
- Big Boi's is replaced in Pillar 3 (ACME, finding 11). The Big Boi pin also means the leaked `truenas-ca` can't vouch for an impostor.

## How to verify / roll back

Verify: `~/.local/bin/truenas-api system.version`, `~/.local/bin/unifi-api stat/sysinfo` and `~/.local/bin/scrypted-api devices` all answer. The Uptime Kuma push monitor for the relay stays up. Roll back: `git revert 77ca620`, then reinstall the four files.
