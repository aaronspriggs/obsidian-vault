---
date: 2026-12-05
type: config
system:
- '[[TrueNAS SCALE (Big Boi)]]'
project: '[[Harden home network security]]'
---

## What changed

Aaron made these changes in the TrueNAS UI (25.04.2.6) on 2026-12-05, with Claude guiding. Claude checked them afterwards through `truenas-api` and by probing port 22 from the ClaudeCode VM.

- **Aaron's Mac key added to `truenas_admin`** (Credentials → Users → Edit → Authorized Keys; the key is `~/.ssh/id_ed25519.pub` on his MacBook). Tested from the Mac with key-only auth: it logs in. `sudo` there asks for the `truenas_admin` password (1Password **TrueNAS - Admin**); it stays that way on purpose, so the Mac key alone doesn't give root.
- **Password SSH off for every user** (System → Services → SSH → Allow Password Authentication unticked). `ssh.config` `passwordauth: false`.
- **Weak ciphers removed** (same dialog, Advanced Settings). `weak_ciphers: []`, so both `AES128-CBC` and `NONE` (HPN's `NoneEnabled`) are gone.
- **`aspriggs` no longer has any SSH route.** Its home is `/var/empty`, so it can't hold a key, and password login is now off service-wide. It stays the SMB account for the `BIGBOI` share; its other settings (including `wheel` membership and its sudo entry) weren't touched.

## Why

Findings 5 and the SSH half of the TrueNAS finding in [Harden home network security](<../projects/Harden home network security.md>): password SSH on a sudo user and two weak ciphers no decision had asked for.

The first try was a key on `aspriggs`. TrueNAS refused it twice: "Home directory is not writable, leave this blank", and "wheel: membership of this builtin group may not be altered" (25.04 rejects any user save that names the built-in `wheel` group, and the edit form re-sends the user's current groups). Giving `aspriggs` a home and removing `wheel` would have meant two permission changes on the SMB account just to keep it as an SSH login. `truenas_admin` already had a writable home and password SSH off, so the key went there and password auth was turned off for the whole service instead of per user.

## How to verify

- `truenas-api ssh.config` shows `passwordauth: false` and `weak_ciphers: []`.
- From any LAN host, `ssh -o PreferredAuthentications=none truenas_admin@192.168.1.248` ends with `Permission denied (publickey)`: only keys are offered. Seen 2026-12-05 for both `truenas_admin` and `aspriggs`.
- `ssh -c aes128-cbc x@192.168.1.248` fails with "no matching cipher found". The server offers chacha20-poly1305, aes128/192/256-ctr and aes128/256-gcm. Seen 2026-12-05.
- From Aaron's Mac: `ssh -o PreferredAuthentications=publickey truenas_admin@192.168.1.248 'echo key-ok'` prints `key-ok`.

## Rollback

System → Services → SSH → Configure: tick Allow Password Authentication again, and re-add weak ciphers under Advanced Settings only if a specific client needs them. If the Mac key is lost, use System → Shell in the web UI (`truenas_admin`, 1Password **TrueNAS - Admin**) and add a new key to `truenas_admin`.
