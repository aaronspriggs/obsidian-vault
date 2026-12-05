---
date: 2026-12-04
type: config
system:
- '[[Plex Media Server]]'
project: '[[Harden home network security]]'
---

## What changed

Aaron made these changes on the Plex VM (192.168.1.116) on 2026-12-04, with Claude guiding.

- **Aaron's Mac key added to `plexadmin`** with `ssh-copy-id` (the key is `~/.ssh/id_ed25519.pub` on his MacBook). A key-only login test printed `key-ok`.
- **`PasswordAuthentication` set to `no` in `/etc/ssh/sshd_config.d/50-cloud-init.conf`** (it was `yes`). `sshd -t` passed and sshd was reloaded. `sshd -T` now reports `passwordauthentication no`.

## Why

Finding 6 in [Harden home network security](<../projects/Harden home network security.md>). `99-local.conf` already said `no`, but sshd takes the first value it reads from `sshd_config.d`, and cloud-init's `50-` file sorts first, so password login stayed on. The fix edits the file that wins rather than adding another.

Cloud-init could rewrite `50-cloud-init.conf` if its SSH module runs again (it normally only does on first boot). The check below catches that.

## How to verify

- From any LAN host, `ssh -o PreferredAuthentications=none plexadmin@192.168.1.116` ends with `Permission denied (publickey)`. Seen 2026-12-04, and again 2026-12-05 for both `plexadmin` and `claude`.
- `ssh plex 'echo ok'` from the ClaudeCode VM still works (user `claude`, key `id_ed25519_plex`).
- On the VM: `sudo sshd -T | grep -i passwordauthentication` prints `passwordauthentication no`.

## Rollback

On the VM's SPICE console (TrueNAS → Virtual Machines → Plex → Display), set `PasswordAuthentication yes` in `50-cloud-init.conf`, then `sudo sshd -t && sudo systemctl reload ssh`.
