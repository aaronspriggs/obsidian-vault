---
date: 2026-12-05
type: config
system:
- '[[TrueNAS SCALE (Big Boi)]]'
project: '[[Harden home network security]]'
---

## What changed

Aaron turned on two-factor authentication in the TrueNAS UI (25.04.2.6) on 2026-12-05, with Claude guiding. Claude checked the config through `truenas-api` afterwards.

- **Global 2FA on** (System → Advanced Settings → Global Two Factor Authentication). `auth.twofactor.config`: `enabled: true`, `window: 0`, `services.ssh: false`.
- **`truenas_admin` has a TOTP secret** (user icon → Two-Factor Authentication), in Proton Authenticator on Aaron's phone only. `twofactor_auth_configured: true`. Aaron logged out and back in with password plus code: it works.
- **SSH 2FA left off.** SSH has been key-only since [the same day's change](<2026-12-05 Big Boi SSH is key-only, weak ciphers off; admin SSH moves to truenas_admin.md>), and TrueNAS's SSH 2FA only adds a code to password logins.

## Why

Finding 4 in [Harden home network security](<../projects/Harden home network security.md>): `truenas_admin` is FULL_ADMIN and was password-only.

**The secret is not in 1Password (Aaron, 2026-12-05).** A copy next to the password would make a 1Password compromise enough on its own. Recovery doesn't need it: Aaron's Mac SSH key plus the `truenas_admin` sudo password is a separate two-factor path, and the physical console is the last resort.

**API keys are unaffected.** Checked right after the save: `claude-readonlyapi` and `claude-maint` both log in (`auth.me`) with their API keys.

## How to verify

- `truenas-api auth.twofactor.config` shows `enabled: true`.
- `truenas-api user.query '[[["username","=","truenas_admin"]]]'` shows `twofactor_auth_configured: true`.
- The web UI login asks for a code after the password.

## Rollback

If the phone is lost: `ssh truenas_admin@192.168.1.248` from Aaron's Mac, then `sudo midclt call auth.twofactor.update '{"enabled": false}'` (sudo asks for the 1Password **TrueNAS - Admin** password). Log in to the UI, renew the secret under user icon → Two-Factor Authentication, scan it into the authenticator, and turn global 2FA back on. Without the Mac, use a keyboard and monitor on Big Boi's console.
