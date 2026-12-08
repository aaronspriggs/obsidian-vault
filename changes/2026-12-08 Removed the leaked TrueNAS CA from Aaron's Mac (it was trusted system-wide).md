---
date: 2026-12-08
type: fix
system:
- '[[TrueNAS SCALE (Big Boi)]]'
project: '[[Harden home network security]]'
---

## What changed

Aaron ran Claude's one-line removal on his MacBook on 2026-12-08. It removed the internal CA `truenas-ca` (CN "TrueNAS Certificate Authority"), whose private key the read-only TrueNAS API key can read (hardening finding 11), from the Mac. The output showed where it had been:

- **User-level trust settings:** none ("could not be found").
- **Admin (system-wide) trust settings:** present. `sudo security remove-trusted-cert -d` succeeded silently. So the Mac trusted the CA for every user, and anyone holding the leaked key could have impersonated any website to the Mac from a position on its traffic.
- **The certificate itself:** it was in the System keychain. The unprivileged delete failed with a write-permissions error and the `sudo` delete from `/Library/Keychains/System.keychain` succeeded.

Afterwards the check printed nothing. It's `security find-certificate -a -c "TrueNAS Certificate Authority"` plus `security dump-trust-settings` with and without `-d`. The CA is gone from both keychains and has no trust settings left.

## Effect

The TrueNAS web UI (`truenas-cert`, signed by `truenas-ca`) now shows a certificate warning on the Mac until it gets a real certificate in Pillar 3 of [Design and build the home network architecture](<../projects/Design and build the home network architecture.md>). Clicking through on the LAN is acceptable until then.

## Still open

- ~~iPhone~~: checked by Aaron the same day. There's no TrueNAS entry under Settings → General → About → Certificate Trust Settings, so the phone never trusted the CA.
- Big Boi: stop TrueNAS trusting `truenas-ca` for its own outbound TLS. Tier 3, waiting on Aaron's yes.
- Retire `truenas-ca` for good in Pillar 3.
