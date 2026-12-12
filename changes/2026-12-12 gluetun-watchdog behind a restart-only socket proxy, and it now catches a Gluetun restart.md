---
date: 2026-12-12
type: fix
system:
- '[[Servarr Stack (Docker Compose)]]'
- '[[Dockhand]]'
project: '[[Harden home network security]]'
commit: https://github.com/aaronspriggs/spriggs-homelab/commit/7326bc2
---

## What changed

`gluetun-watchdog` in the servarr stack no longer mounts the Docker socket, and it no longer runs `alpine:latest` with an `apk add docker-cli` on every start.

- **Image.** It runs `docker:29.10.0-cli`.
- **Docker access.** It reaches Docker only through a new container, `servarr-socket-proxy` (`lscr.io/linuxserver/socket-proxy:3.4.9-r0-ls109`). The proxy runs read-only, mounts the socket `:ro`, and is set to `CONTAINERS=1`, `ALLOW_RESTARTS=1`, `POST=0`. That allows container reads plus restart, stop and kill; create, exec and every other write are refused.
- **Network.** The two share only `servarr-dockerproxy`, an internal, IPv4-only network. The watchdog left `servarrnetwork`, so nothing behind Gluetun can reach the proxy, and the watchdog can't take Gluetun's 172.39.0.2 any more.

Testing turned up an older bug, and that is fixed too: **the watchdog never caught a plain Gluetun restart.** Docker keeps a container's last health status across a restart, so Gluetun read `healthy` throughout one, and the old "restart dependents while Gluetun isn't healthy" check never fired. The watchdog now compares start times instead. Once Gluetun is healthy, it restarts `nzbget` or `prowlarr` if either started before Gluetun last did.

## Why

Audit finding 5 ([audit](<2026-12-12 Security audit of the homelab repo (Cloudflare unit review and Trail of Bits sharp-edges).md>)): the full socket is root on Big Boi, and `latest` plus a package install on every start is a fresh supply-chain fetch each time. Plan step 6.4, Tier 2.

Rejected:
- Tecnativa's proxy, because its README doesn't say its restart rules work with POST off;
- autoheal and deunhealth, because both need the full socket themselves.

The watchdog bug means the runbooks' "the watchdog restarts NZBGet and Prowlarr within 30 s" was never true for a plain restart. The logic was unchanged since the stack was built.

## How

Each change was a repo commit, pushed to Dockhand with `PUT /api/stacks/servarr/compose` and `forceRecreate: false`, under maintenance mode (05:08–05:21 UTC):
- [ba55c76](https://github.com/aaronspriggs/spriggs-homelab/commit/ba55c76) added the proxy and pinned the images;
- [057b240](https://github.com/aaronspriggs/spriggs-homelab/commit/057b240) made the new network IPv4-only (the 2026-10-14 `ParseAddr` gotcha);
- [7326bc2](https://github.com/aaronspriggs/spriggs-homelab/commit/7326bc2) switched the watchdog to start times.

Only the watchdog and the proxy were created or recreated; Gluetun and the apps kept running. Before the first deploy, the live compose matched the repo.

**Test.** Gluetun was restarted through Dockhand twice.
- **First restart (old logic), 05:11.** The proxy logged every 30 s read as 200, but nothing fired. NZBGet and Prowlarr stayed `Up` without network until Claude restarted them at 05:17, about 6 minutes down.
- **Second restart (new logic), 05:18:20.** The watchdog logged "gluetun started at 05:18:20, after nzbget …" at 05:18:35. The proxy logged `POST /containers/nzbget/restart` and `/prowlarr/restart`, and both apps answered again. Later cycles only read; there was no restart loop.

The shell logic was first tested under busybox `sh` with a fake `docker` in five cases: Gluetun newer, dependents newer, Gluetun not healthy, Docker unreachable, and the same second. The compose block was checked to unescape to the same script.

**Not verified.** That the proxy refuses a create or exec. Its network is internal, so it can't be reached from the ClaudeCode VM; this rests on linuxserver's README ("only `GET` and `HEAD` … when `POST=0`"; `ALLOW_RESTARTS` "work[s] even when `POST=0`").

**Pinned tags.** These two containers get no image updates until their tags are changed in the repo.

## How to verify / roll back

Verify:
- `dockhand-api "/api/containers?env=1"` lists `servarr-socket-proxy` and `gluetun-watchdog` running;
- the proxy's logs (`/api/containers/servarr-socket-proxy/logs?env=1&tail=4`) show a `GET /containers/<name>/json` every 30 s, answered 200;
- after any Gluetun restart, the watchdog's log shows a "restarting nzbget" and a "restarting prowlarr" line, and `:6789` and `:9696` answer.

Roll back: `git revert 7326bc2 057b240 ba55c76`, then deploy the compose the same way. The old watchdog comes back with its full socket, and with its blind spot.
