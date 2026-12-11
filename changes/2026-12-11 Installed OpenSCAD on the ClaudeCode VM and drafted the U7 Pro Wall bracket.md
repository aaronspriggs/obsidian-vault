---
date: 2026-12-11
type: install
system:
- '[[ClaudeCode (VM)]]'
- '[[U7-Pro-Wall-Front]]'
project: '[[Design and print a single-gang bracket for the U7 Pro Wall]]'
commit: https://github.com/aaronspriggs/spriggs-homelab/commit/65bd26d
---

# Installed OpenSCAD on the ClaudeCode VM and drafted the U7 Pro Wall bracket

## What changed

OpenSCAD 2021.01 is installed on the ClaudeCode VM from Ubuntu's apt repo (`--no-install-recommends`). It renders printed parts to STL. A draft parametric model of the U7 Pro Wall single-gang bracket is in the repo at [`hardware/u7-pro-wall-bracket/u7-pro-wall-bracket.scad`](https://github.com/aaronspriggs/spriggs-homelab/blob/main/hardware/u7-pro-wall-bracket/u7-pro-wall-bracket.scad). The repo README lists `hardware/`, and the `claudecode-vm/` README now has the OpenSCAD install line for a rebuild.

## Why

The [project](<../projects/Design and print a single-gang bracket for the U7 Pro Wall.md>) needs a printed bracket, and OpenSCAD keeps the part parametric in a plain-text file the repo can hold. It was chosen over a hand-written STL generator (no boolean operations) and over the manifold-3d npm package (a second toolchain nobody else uses). The draft copies the AP face of the Table Stand's plastic insert from Aaron's caliper readings and photos. Every value is marked in the file as measured (M), scaled from a photo (P) or estimated (E).

## How

`sudo apt-get install -y --no-install-recommends openscad`, then `openscad -o <part>.stl <part>.scad`. OpenSCAD has no display on the VM, so PNG export fails. Previews come from a throwaway stdlib-only STL rasteriser in the session scratchpad, which wasn't kept.

## Verify / roll back

`openscad --version` prints 2021.01. To remove it: `sudo apt-get remove openscad`.
