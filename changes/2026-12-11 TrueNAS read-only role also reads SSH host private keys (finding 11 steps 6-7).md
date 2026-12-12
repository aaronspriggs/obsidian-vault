---
date: 2026-12-11
type: research
system:
- '[[TrueNAS SCALE (Big Boi)]]'
- '[[ClaudeCode (VM)]]'
project: '[[Harden home network security]]'
commit: https://github.com/aaronspriggs/spriggs-homelab/commit/4d5c84c
---

## What was found

This is step 7 of finding 11: does the bug that showed the read-only key the CA's private key expose other secrets? The key is `claude-readonlyapi`, in the built-in **Read-Only Administrator** privilege (`READONLY_ADMIN`), on TrueNAS-25.04.2.6. A scratch scanner on the ClaudeCode VM called 37 query and config methods as that key. It reported only each secret-looking field's path, length and whether it was masked, never a value.

- **New: `ssh.config` returns Big Boi's SSH host private keys in clear.** `host_rsa_key`, `host_ecdsa_key` and `host_ed25519_key` each decode to a "PRIVATE KEY" block; the `_pub` fields hold the public keys. With these keys, anyone holding the read-only key could impersonate Big Boi's SSH server to an admin.
- **Known: `certificate.query`** masks the leaf `privatekey` but returns the nested `signedby.privatekey` (the `truenas-ca` key) in clear.
- **Masked as expected:**
  - `cloudsync.credentials.query` `provider.key` (B2) and `cloudsync.query` `encryption_password`;
  - users' `unixhash`, `smbhash` and `password_history`; `api_key.query` `keyhash`;
  - `mail.config` `pass`; `snmp.config` v3 passwords; `ldap.config` `bindpw`; `truecommand.config` `api_key`;
  - VM display `password`s;
  - `app.config dockhand` (no secret fields at all).
- **Empty here**, so not tested: keychain credentials, ACME authenticators, replication, rsync, app registries, iSCSI auth, keytabs, init scripts.
- **Not exposed so far.** The SSH host keys never reached a transcript: the only earlier session that read `ssh.config` (2026-12-11) filtered the output first, and a search of every transcript on the VM finds no key material. No rotation is needed for them. The read-only key itself is due for rotation in the week of 2026-12-21.

## What changed

`truenas-api` ([commit 4d5c84c](https://github.com/aaronspriggs/spriggs-homelab/commit/4d5c84c)) now redacts before printing, the way `unifi-api` does:
- fields named like a secret (`passw`, `passphrase`, `secret`, `token`, `psk`, `private`, `…_key`, `key`, `…hash`);
- any value that is a PEM or base64-PEM private key.

Masked `********` values and `_pub` keys pass through. Tested on `ssh.config` (3 redacted, public keys intact), `certificate.query` (CA key redacted), `cloudsync.query` (nothing redacted; `check-drift` reads its `pre_script`) and `system.general.config`. Deployed to `~/.local/bin`; `make check` passes. The memory note on this leak was updated to match.

## Report to TrueNAS (draft for Aaron, step 6)

This goes to TrueNAS's private portal, **https://security.truenas.com/**, under "Reporting Previously Unknown Vulnerabilities". Their [SECURITY.md](https://github.com/truenas/middleware/blob/master/SECURITY.md) asks for security bugs there, not in public issues. Aaron submits it from his account.

> **Title:** Read-Only Administrator role can read the internal CA private key (certificate.query) and SSH host private keys (ssh.config)
>
> **Version:** TrueNAS-25.04.2.6 (SCALE)
>
> **Summary:** A user or API key in the built-in Read-Only Administrator privilege (role READONLY_ADMIN) receives private key material in clear from two API methods, while the equivalent fields elsewhere are masked as "********".
>
> 1. `certificate.query`: for a certificate signed by an internal CA, the leaf `privatekey` is masked, but the nested `signedby` object (the CA) includes `privatekey` in clear (full PEM). The `select` query option did not remove it.
> 2. `ssh.config`: `host_rsa_key`, `host_ecdsa_key` and `host_ed25519_key` are returned in clear (base64-encoded PEM private keys).
>
> **Steps to reproduce:**
> 1. Create a local user in the Read-Only Administrator privilege and an API key for it.
> 2. Over the JSON-RPC websocket (`wss://<host>/api/current`), log in with that key (`auth.login_ex`, API_KEY_PLAIN).
> 3. Call `certificate.query` on a system whose UI certificate is signed by an internal CA, and look at `[].signedby.privatekey`.
> 4. Call `ssh.config` and look at `host_*_key`.
>
> **Expected:** private key fields are redacted for read-only roles, as `privatekey` on the leaf certificate, cloud credentials, user hashes, mail and LDAP passwords already are.
>
> **Impact:** A read-only administrator, or anyone who obtains a read-only API key (often stored on monitoring or automation hosts precisely because it is "read-only"), can get:
> - the internal CA's key, and with it issue certificates trusted by any client or system that trusts that CA, including TrueNAS's own system trust store if "Add to Trusted Store" is set;
> - the SSH host keys, and with them impersonate the NAS's SSH server to an administrator (man-in-the-middle of admin SSH sessions).
>
> **Found:** 2026-12-05 (CA key) and 2026-12-11 (SSH host keys).

## Rollback

Restore the previous `truenas/truenas-api` from git and reinstall it to `~/.local/bin`. That brings back raw printing, so it isn't recommended.
