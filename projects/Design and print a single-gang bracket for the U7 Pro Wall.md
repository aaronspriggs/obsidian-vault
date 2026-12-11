---
type: task
status: active
priority: low
system:
- '[[U7-Pro-Wall-Front]]'
next_step: '2026-12-11: Aaron drills the stand''s plastic insert for the box (6-32 holes on the centre line 25.6 and 108.9 mm from the top, countersunk; 1 in cable hole at 67 mm) and reports whether the AP locks on. If it does, close this; if not, resume the printed model.'
---

# Design and print a single-gang bracket for the U7 Pro Wall

## Goal

Make a printed replacement for the U7 Pro Wall's stock aluminium bracket, which Aaron threw out, so one U7 Pro Wall can go on a US single-gang box. Print it on the Prusa MK4.

## Status

2026-12-11: no existing design was found, so Claude designs one. It's for the [U7-Pro-Wall-Front](<../systems/U7-Pro-Wall-Front.md>) AP. The box is a vertical new-work low-voltage bracket, open all the way through (Aaron). The stock bracket mounts on a single-gang box with two 6-32 screws 83.3 mm apart (method C in the [installation guide](https://dl.ui.com/qig/u7-pro-wall/#C)), so the printed plate uses the same screws. Aaron no longer has the Front AP's metal plate, only the official U7 Pro Wall Table Stand. The [table stand guide](https://dl.ui.com/qig/uacc-u7-pro-wall-ts/) shows its face carrying the same AP interface as the wall plate: a top latch slot, a bottom L-flange with a catch at each end and a cable notch, and the AP slides down and locks, released with the stand's L-key through the AP's top. So the AP side is measured from the stand and the AP's back. Aaron popped the plastic insert off the stand and sent photos and caliper readings (2026-12-11). Draft v0 of the model is in the repo ([`hardware/u7-pro-wall-bracket/`](https://github.com/aaronspriggs/spriggs-homelab/tree/main/hardware/u7-pro-wall-bracket), commit [65bd26d](https://github.com/aaronspriggs/spriggs-homelab/commit/65bd26d)); see [the change](<../changes/2026-12-11 Installed OpenSCAD on the ClaudeCode VM and drafted the U7 Pro Wall bracket.md>). The values marked E in the file are still estimates. Later on 2026-12-11 Aaron chose to try drilling the stand's plastic insert first; the printed model is the fallback.

## Plan

1. Done 2026-12-11: Front AP; vertical new-work low-voltage bracket, open through.
2. Done 2026-12-11: photos and first caliper readings of the stand's plastic insert; draft v0 written.
3. Aaron measures the E values and photographs the AP's back. Claude updates the model and exports the fit-test slice (`part = "fit_test"`).
4. Aaron prints a thin test-fit slice of the AP-side features, then the full part in PETG.
5. Claude records the change and links the commit.

## Decisions

- 2026-12-11: build it ourselves. Searches found printed mounts only for the U7 Pro XG/XGS and the round APs. The U7 Pro Wall stands and the corner mount found still bolt to the metal bracket. One MakerWorld "U7 Pro Wall - Flush mount" (model 2074589) couldn't be read (403), and its snippet describes a recessed in-wall mount, not a gang-box bracket. Rejected: asking Ubiquiti for a spare bracket, which Claude couldn't confirm is sold. Aaron chose to make one.
- 2026-12-11 (Aaron): try drilling the stand's own plastic insert first, giving up the table stand, before printing. It's the smallest change. The draft model stays in the repo as the fallback. This replaces the decision below, which favoured a printed copy to keep the stand intact.
- 2026-12-11: print a copy of the stand's plastic insert instead of drilling the insert itself. Drilling would wreck the stand and still need a large cable opening cut in it. The copy differs from the original in four ways. It has two countersunk 6-32 holes 83.3 mm apart, centred on the plate face, with the lower one slotted ±2 mm so the plate can be levelled. It has a 44 × 56 mm opening over the box so the cable comes straight out of the wall. The back is flat. The four stand screw holes are left out. The ledge keyhole stays, so the part also works with surface wiring.
- 2026-12-11: OpenSCAD on the ClaudeCode VM for the model. It's parametric plain text that lives in the repo. Rejected: a hand-written STL generator (no boolean operations) and manifold-3d over npm (an extra toolchain).

## Open questions

- Filament on hand: PETG suits a warm AP better than PLA.
