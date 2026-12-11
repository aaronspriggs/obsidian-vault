---
date: 2026-12-11
type: config
system:
- '[[U7-Pro-Wall-Front]]'
- '[[USW Enterprise 48 PoE]]'
project: '[[Design and print a single-gang bracket for the U7 Pro Wall]]'
---

# Re-terminated the Front AP's cable at the wall end

## What changed

Aaron re-terminated the AP end of the Front AP's run (Enterprise 48 port 30, patch B15) from a keystone to a jack, as part of moving the AP onto the single-gang box.

## Why

The AP is going onto the low-voltage box with the drilled Table Stand insert, and the wall end needed a different termination for that.

## How

Claude can't switch PoE off. The `claude-readonly` UniFi account is view-only, and HA's UniFi integration logs in as a non-admin with no port controls. So Aaron unplugged the run at the rack instead. Maintenance mode was on from 21:51 to 22:25 UTC. Claude confirmed the run was dead before Aaron cut it, through `unifi-api` at 21:53 UTC: port 30 had no link, 0 W, and no powered device detected, and the AP was last seen at 21:52:04.

## Verify / roll back

After the re-termination (verified 22:25 UTC through `unifi-api`), port 30 has link at 2500 Mb/s full duplex, PoE Class 4 is detected, and there are 0 rx/tx errors. U7-Pro-Wall-Front is connected again on 8.8.16.20189. Turning maintenance mode off sent the "Maintenance is over, all clear" push (automation trace 22:25:17 UTC, no homelab alert open). Any later link speed below 2500 Mb/s or a rising error count on port 30 points to a pair fault in the new jack.
