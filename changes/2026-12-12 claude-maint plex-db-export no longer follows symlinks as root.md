---
date: 2026-12-12
type: fix
system:
- '[[Plex Media Server]]'
- '[[Big Boi storage (pool, datasets, shares, backups)]]'
project: '[[Harden home network security]]'
commit: https://github.com/aaronspriggs/spriggs-homelab/commit/5a9bfd0
---

## What changed

`/usr/local/sbin/claude-maint plex-db-export` on the Plex VM was rewritten.
- It reads the Plex DB backup pair and `Preferences.xml` as the `plex` user (`runuser -u plex -- cat`), not as root.
- It builds the archive in root's own temp directory.
- It writes to `/mnt/dvr/.plex-db-export` only after checking that the directory is a real directory on the `/mnt/dvr` mount. It then enters it and writes with relative names: `install -T` removes an existing target instead of writing through it, and `mv -T` renames.

## Why

A medium finding of the [code audit](<2026-12-12 Security audit of the homelab repo (Cloudflare unit review and Trail of Bits sharp-edges).md>). The verb ran as root, followed symlinks in the Plex-owned Databases directory, and followed them on the `plex_recordings` share, which others can modify (everyone@ MODIFY). A live check showed the `claude` user on the Plex VM can write `/mnt/dvr`. So `claude`, or a compromised Plex (which faces the internet), could make root copy a root-only file into the backup, or overwrite any file. That is well beyond the wrapper's fixed verbs. Tier 3 (a sudo wrapper); Aaron approved it in the fix plan on 2026-12-12.

## How

Claude committed the change and copied it to the Plex VM's `/tmp`. Aaron installed it as `plexadmin` after a `sha256sum -c` check, using the Deploy procedure in `plex-vm/README.md`. Before deploying, Claude checked locally that GNU `install -T` replaces a symlinked target rather than writing through it. Deployed hash `9a18d659…53446b7` matches the repo.

## How to verify / roll back

Verify: `ssh plex sudo /usr/local/sbin/claude-maint plex-db-export` prints `exported …`. The run on 2026-12-12 at 04:50 UTC wrote a 27.5 MB `plex-db.tar.gz`, mode 600, and the B2 pre-script on Big Boi copies it as before. Roll back: `git revert 5a9bfd0`, then Aaron reinstalls the old file the same way.
