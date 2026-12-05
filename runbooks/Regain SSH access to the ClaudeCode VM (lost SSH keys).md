---
kind: recovery
status: active
system:
- '[[ClaudeCode (VM)]]'
- '[[TrueNAS SCALE (Big Boi)]]'
---

# Regain SSH access to the ClaudeCode VM (lost SSH keys)

How to get back into the ClaudeCode VM when no machine with an authorized SSH key is left (both Macs lost), without rebuilding it. Not yet tested: written 2026-11-30 from the live disk layout, the TrueNAS VM definition and the account status.

## When to use

`ssh aspriggs@192.168.1.156` can't succeed from any machine you have. The VM accepts only keys (`PasswordAuthentication no`, `KbdInteractiveAuthentication no`) and both `aspriggs` and `root` have locked passwords (`passwd -S` shows `L`, checked 2026-11-30), so the console offers no login either. The VM itself is fine. If the VM or its disk is lost, use [Rebuild the ClaudeCode VM from scratch](<Rebuild the ClaudeCode VM from scratch.md>) instead.

Try the routes in order. Each one needs less than the one after it.

1. **Remote Control:** needs the Remote Control service up with a valid Claude login on the VM. Any device signed in to claude.ai works.
2. **Mount the VM's disk on Big Boi:** needs only Big Boi and the TrueNAS login.
3. **Boot to a root shell from the VM console:** needs the TrueNAS web UI. Use it only if route 2 fails.
4. **Rebuild:** the runbook linked above.

## Prerequisites

- A new key pair on the replacement machine: `ssh-keygen -t ed25519`. You need the one line in `~/.ssh/id_ed25519.pub`.
- For routes 2 and 3: a browser or SSH client on the LAN, and the TrueNAS login from 1Password (item named in [TrueNAS SCALE (Big Boi)](<../systems/TrueNAS SCALE (Big Boi).md>), Access). SSH to Big Boi as `aspriggs` accepts a password, so it doesn't need a key.

## Steps

**Route 1: Remote Control**

1. On any device signed in to claude.ai (iOS app, or claude.ai/code in a browser), open a session on "ClaudeCode VM".
2. Paste the new `.pub` line and ask Claude to append it to `/home/aspriggs/.ssh/authorized_keys`. tier3-guard holds the write until you approve it.
3. If the session fails with "authentication failed", the VM's Claude login has lapsed ([Claude Code (Remote Control service)](<../systems/Claude Code (Remote Control service).md>), Access). Fixing that needs SSH, so go to route 2.

**Route 2: mount the VM's disk on Big Boi** (about 10-15 minutes, VM down the whole time)

1. TrueNAS UI (https://192.168.1.248:9443) → Virtualization → ClaudeCode → **Stop**, and wait until it shows Stopped. The disk must never be mounted on Big Boi while the VM runs: two kernels writing one ext4 filesystem corrupts it. If HA is up, turn on `input_boolean.homelab_maintenance_mode` first so the Kuma `ClaudeCode VM` alert stays quiet.
2. Open a shell on Big Boi with `ssh truenas_admin@192.168.1.248` (Aaron's Mac key; Big Boi is key-only since 2026-12-05) or System → Shell in the UI.
3. Mount the VM's root filesystem, which is partition 1 (`cloudimg-rootfs`, ext4) of zvol `Big+Boi/vmstore/claudecode_disk`:
   ```
   sudo mkdir -p /mnt/ccrescue && sudo mount /dev/zvol/Big+Boi/vmstore/claudecode_disk-part1 /mnt/ccrescue
   ```
   If that device isn't found, list the real names with `ls /dev/zvol/Big+Boi/vmstore/`.
4. Add the key, set its owner and unmount. The owner is numeric because `aspriggs` is UID 1000 on the VM but UID 3000 on TrueNAS:
   ```
   echo 'ssh-ed25519 AAAA...new-key' | sudo tee -a /mnt/ccrescue/home/aspriggs/.ssh/authorized_keys && sudo chown 1000:1000 /mnt/ccrescue/home/aspriggs/.ssh/authorized_keys && sudo umount /mnt/ccrescue
   ```
5. Run `mount | grep ccrescue`; it must print nothing. Then start the VM in the UI.

**Route 3: root shell from the console** (fallback if route 2 fails)

1. TrueNAS UI → Virtualization → ClaudeCode → **Display**. It opens the SPICE console in the browser, and only works from the LAN (bound to 192.168.1.248).
2. Restart the VM and press Esc repeatedly right after the firmware screen. The cloud image hides the GRUB menu, so you have to catch it.
3. Highlight the Ubuntu entry and press `e`. Add `init=/bin/bash` to the end of the `linux` line, then press Ctrl-X.
4. At the root prompt, run `mount -o remount,rw /` and then `passwd aspriggs` to set a temporary password, followed by `sync` and `reboot -f`.
5. Log in at the console as `aspriggs` with that password. SSH still refuses passwords, so add the key from the console: type it into `~/.ssh/authorized_keys`, or fetch it from GitHub with `curl -s https://github.com/aaronspriggs.keys >> ~/.ssh/authorized_keys` if the new key is on your GitHub account.
6. Lock the password again with `sudo passwd -l aspriggs`.

## Verify

`ssh aspriggs@192.168.1.156` from the new machine logs in without a password. Then:

- `systemctl status claude-remote-control` shows active.
- "ClaudeCode VM" appears at claude.ai/code.
- After route 3, `sudo passwd -S aspriggs` shows `L`.

Ask Claude to remove the lost machines' lines from `authorized_keys` and update the key list in [ClaudeCode (VM)](<../systems/ClaudeCode (VM).md>), Access. If maintenance mode was turned on, turn it off. Set `last_tested` here.

## Rollback

Route 2 only appends one line to one file. If the VM doesn't boot afterwards, stop it and run `sudo e2fsck -f /dev/zvol/Big+Boi/vmstore/claudecode_disk-part1` on Big Boi with the disk unmounted. Then mount it as in steps 2-3, delete the added line and unmount. Route 3 changes nothing permanent: the GRUB edit lasts one boot, and the password is locked again in step 6.
