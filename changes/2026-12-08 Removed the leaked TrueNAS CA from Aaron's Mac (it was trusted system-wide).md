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

The TrueNAS web UI (`truenas-cert`, signed by `truenas-ca`) now shows a certificate warning on the Mac until it gets a real certificate in Pillar 3 of [Design and build the home network architecture](<../projects/Design and build the home network architecture.md>). Clicking through on the LAN is acceptable until then. One catch, from 2026-12-08: in a normal window the browser reused a cached login page, so no warning appeared. It then refused the UI's script chunks, with the error "Failed to fetch dynamically imported module …/ui/chunk-….js", and login failed. A private window shows the warning, and clicking through it works. If that gets tiresome, the Mac can trust only the leaf `truenas-cert`. That's safe, because the leaf key was never exposed. Its SHA-256 fingerprint, read from the API, is `CD:5C:A5:8A:C2:18:92:FB:44:70:FF:94:2A:62:F8:16:AD:C1:08:46:BF:32:F9:3D:7B:3D:A3:0D:9B:43:9C:72`.

## Still open

- ~~iPhone~~: checked by Aaron the same day. There's no TrueNAS entry under Settings → General → About → Certificate Trust Settings, so the phone never trusted the CA.
- ~~Big Boi~~: done the same day. With Aaron's yes, Aaron unticked Add to Trusted Store on `truenas-ca` in the TrueNAS UI. Claude confirmed `add_to_trusted_store: false` through the API, and the UI still answers 200. Beforehand Claude had checked that nothing on Big Boi relies on that trust (see finding 11).
- Retire `truenas-ca` for good in Pillar 3.
