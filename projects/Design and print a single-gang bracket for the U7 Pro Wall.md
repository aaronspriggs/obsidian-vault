---
type: task
status: active
priority: low
system:
- '[[U7-Pro-Wall-Front]]'
- '[[U7-Pro-Wall-Back]]'
next_step: '2026-12-11: Aaron answers which AP and box, and sends the bracket photo and caliper readings; then Claude models the bracket.'
---

# Design and print a single-gang bracket for the U7 Pro Wall

## Goal

Make a printed replacement for the U7 Pro Wall's stock aluminium bracket, which Aaron threw out, so one U7 Pro Wall can go on a US single-gang box. Print it on the Prusa MK4.

## Status

2026-12-11: no existing design was found, so Claude designs one. The stock bracket already mounts on a single-gang box with two 6-32 screws (method C in the [installation guide](https://dl.ui.com/qig/u7-pro-wall/#C)), so the printed part copies its AP-side features and uses the same box screws. The AP-side geometry has to be measured from a bracket still on the wall (Front or Back AP). Waiting on Aaron's answers and measurements.

## Plan

1. Aaron says which AP and where it goes, and describes the box: new-work or old-work, orientation, and whether its face sits flush with the drywall.
2. Aaron pops one installed AP off its bracket. He sends a straight-on photo of the bracket with a ruler in the plane of the plate, plus caliper readings of its tabs and latch.
3. Claude writes a parametric model in `~/homelab` and renders an STL on the VM.
4. Aaron prints a thin test-fit slice of the AP-side features, then the full part in PETG.
5. Claude records the change and links the commit.

## Decisions

- 2026-12-11: build it ourselves. Searches found printed mounts only for the U7 Pro XG/XGS and the round APs. The U7 Pro Wall stands and the corner mount found still bolt to the metal bracket. One MakerWorld "U7 Pro Wall - Flush mount" (model 2074589) couldn't be read (403), and its snippet describes a recessed in-wall mount, not a gang-box bracket. Rejected: asking Ubiquiti for a spare bracket, which Claude couldn't confirm is sold. Aaron chose to make one.

## Open questions

- Which AP, and where.
- Box type and orientation.
- Filament on hand: PETG suits a warm AP better than PLA.
