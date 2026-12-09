---
date: 2026-12-08
type: fix
system:
- '[[UniFi (UDM Pro)]]'
---

## What changed

Nothing on any system: read-only diagnosis. Aaron reported a new G6 Instant stuck on "Preparing update" since he plugged it in; "Update now" spins for minutes, then the camera is still on the old version with the update offered again, and pulling its power didn't help.

## Findings

Read live with `unifi-api /api/system` (`devices.protect`) and `stat/sta`. The stuck camera is **Loft** (MAC a8:9c:6c:22:65:e8, .93): firmware `4.99.78.M_0af68bc.250924.1502` (the build it shipped with, dated 2025-09-24), `firmwareStatus: updatePending`, `updateAvailable: 5.6.25`. Poppy's Room and Downstairs are on `UVC.SAV539g.v5.6.25.67.e213b15.261116.1110`, so the console and Protect can deliver 5.6.25; Downstairs, adopted 2026-11-28, updated without trouble.

Loft's `startupTime` is 2026-12-06 01:56 UTC, 23 minutes after adoption (Aaron's power pull), and its Wi-Fi uptime agrees. A firmware flash reboots the camera, so none of the "Update now" attempts reached the flash: they fail while Protect prepares or transfers the image. Wi-Fi isn't the likely cause: −64 dBm on U7 Pro - Upstairs, ch 36, 120/135 Mbps, satisfaction 100.

Firmware 5.6.25 for platform sav539g (G6 Instant/Turret/Bullet), from Ubiquiti's `fw-update.ui.com/api/firmware-latest` (released 2026-12-04): `https://fw-download.ubnt.com/data/uvc/1f38-sav539g-5.6.25-b4498e30-ff6d-5d2b-bfb9-3584ffdb5e01.bin`, 114,246,804 bytes, sha256 `02c439f95775299e49f83477890c1a0e282a9841a4bc845705d394fbe5e64c3a`.

## Next

Claude can't push it (`claude-readonly` gets 403 from Protect). Aaron's steps, least disruptive first: restart the Protect app and retry; upload the .bin by hand in Protect; last resort, unadopt, factory reset and re-adopt, which may give Loft a new Protect ID and so new HA entities, a missing `homelab_watch` label, a broken offline alert and a broken Scrypted device to fix afterwards. A flash or reset takes Loft offline; `alert2.homelab_uvc_g6_instant_a89c6c2265e8_offline` fires after 5 minutes unavailable.

## Update 2026-12-09

Aaron restarted the Protect application (console settings → Control Plane → Applications) and updated Protect, then retried. Read live at about 00:20 UTC with `unifi-api /api/system`: Loft flashed and rebooted at 00:13:57 UTC and now runs `5.5.31.66558b0.261001.1419`, still `updatePending` to 5.6.25. So the camera went from its shipped 4.99.78 to an intermediate 5.5.31, and a second update to 5.6.25 is still needed. Its offline alert didn't fire. The Protect version isn't readable with `claude-readonly`.

Aaron pressed Update again. Verified live at about 00:30 UTC: Loft rebooted at 00:22:48 UTC onto `UVC.SAV539g.v5.6.25.67.e213b15.261116.1110`, `upToDate`, the same build as the other two cameras. Its offline alert didn't fire.

**Fix, for the next camera that won't leave its shipped firmware:** restart the Protect application, update Protect, then press Update on the camera. It may take two hops (here 4.99.78 → 5.5.31 → 5.6.25); check after each with `unifi-api /api/system` (`devices.protect`).
