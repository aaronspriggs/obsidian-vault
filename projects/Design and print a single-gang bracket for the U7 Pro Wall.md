---
type: task
status: active
priority: low
system:
- '[[U7-Pro-Wall-Front]]'
next_step: '2026-12-11: Aaron sends photos and caliper readings of the table stand''s AP face and the AP''s back; then Claude models the bracket.'
---

# Design and print a single-gang bracket for the U7 Pro Wall

## Goal

Make a printed replacement for the U7 Pro Wall's stock aluminium bracket, which Aaron threw out, so one U7 Pro Wall can go on a US single-gang box. Print it on the Prusa MK4.

## Status

2026-12-11: no existing design was found, so Claude designs one. It's for the [U7-Pro-Wall-Front](<../systems/U7-Pro-Wall-Front.md>) AP. The box is a vertical new-work low-voltage bracket, open all the way through (Aaron). The stock bracket mounts on a single-gang box with two 6-32 screws 83.3 mm apart (method C in the [installation guide](https://dl.ui.com/qig/u7-pro-wall/#C)), so the printed plate uses the same screws. Aaron no longer has the Front AP's metal plate, only the official U7 Pro Wall Table Stand. The [table stand guide](https://dl.ui.com/qig/uacc-u7-pro-wall-ts/) shows its face carrying the same AP interface as the wall plate: a top latch slot, a bottom L-flange with a catch at each end and a cable notch, and the AP slides down and locks, released with the stand's L-key through the AP's top. So the AP side is measured from the stand and the AP's back. Waiting on Aaron's measurements.

## Plan

1. Done 2026-12-11: Front AP; vertical new-work low-voltage bracket, open through.
2. Aaron sends straight-on photos of the stand's AP face and the AP's back, each with a ruler, plus caliper readings of the latch slot, bottom flange and catches.
3. Claude writes a parametric model in `~/homelab` and renders an STL on the VM.
4. Aaron prints a thin test-fit slice of the AP-side features, then the full part in PETG.
5. Claude records the change and links the commit.

## Decisions

- 2026-12-11: build it ourselves. Searches found printed mounts only for the U7 Pro XG/XGS and the round APs. The U7 Pro Wall stands and the corner mount found still bolt to the metal bracket. One MakerWorld "U7 Pro Wall - Flush mount" (model 2074589) couldn't be read (403), and its snippet describes a recessed in-wall mount, not a gang-box bracket. Rejected: asking Ubiquiti for a spare bracket, which Claude couldn't confirm is sold. Aaron chose to make one.

## Open questions

- Filament on hand: PETG suits a warm AP better than PLA.
