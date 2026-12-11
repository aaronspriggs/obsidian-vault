---
type: task
status: done
system:
- '[[U7-Pro-Wall-Front]]'
completed: 2026-12-11
---

# Design and print a single-gang bracket for the U7 Pro Wall

## Outcome

The [U7-Pro-Wall-Front](<../systems/U7-Pro-Wall-Front.md>) AP is wall-mounted in Aaron's office on a vertical new-work low-voltage box, open through, as of 2026-12-11. Aaron had thrown out the stock aluminium bracket. He drilled the U7 Pro Wall Table Stand's plastic insert, which carries the same AP interface, for the box's 6-32 screws and a cable hole, and mounted it on the box. Nothing was printed. The run in that box was re-terminated the same day ([change](<../changes/2026-12-11 Re-terminated the Front AP's cable at the wall end.md>)), and the AP is back on Enterprise 48 port 30 at 2.5 GbE.

If the insert ever fails, the printed copy is the fallback. Draft v0 is in the repo at [`hardware/u7-pro-wall-bracket/`](https://github.com/aaronspriggs/spriggs-homelab/tree/main/hardware/u7-pro-wall-bracket). Values marked E in the file still need measuring: the side tabs, the ledge and its catches, the shoulder and the latch position. After that comes a fit-test print (`part = "fit_test"`). Its drilling layout matches the one Aaron used: 6-32 holes on the centre line 25.6 and 108.9 mm from the top, countersunk, and a 1 in cable hole at 67 mm.

## Decisions

- 2026-12-11 (Aaron): drill the stand's own insert first, giving up the table stand, because it's the smallest change. This replaced Claude's earlier preference for a printed copy that would keep the stand intact.
- 2026-12-11: build rather than buy. Searches found printed mounts only for the U7 Pro XG/XGS and the round APs. The U7 Pro Wall stands and the corner mount found still bolt to the metal bracket. MakerWorld 2074589 ("U7 Pro Wall - Flush mount") couldn't be read (403), and its snippet describes a recessed in-wall mount. Claude couldn't confirm that Ubiquiti sells a spare bracket.
- 2026-12-11: OpenSCAD on the ClaudeCode VM for the printed model. It's parametric plain text that lives in the repo. Rejected: a hand-written STL generator (no boolean operations) and manifold-3d over npm (an extra toolchain).

## Links

- [Installed OpenSCAD on the ClaudeCode VM and drafted the U7 Pro Wall bracket](<../changes/2026-12-11 Installed OpenSCAD on the ClaudeCode VM and drafted the U7 Pro Wall bracket.md>), commit [65bd26d](https://github.com/aaronspriggs/spriggs-homelab/commit/65bd26d)
- [Re-terminated the Front AP's cable at the wall end](<../changes/2026-12-11 Re-terminated the Front AP's cable at the wall end.md>)
- Ubiquiti guides: [U7 Pro Wall](https://dl.ui.com/qig/u7-pro-wall/), [Table Stand](https://dl.ui.com/qig/uacc-u7-pro-wall-ts/)
