---
status: active
category: hardware
---

The Bazzite gaming PC (Steam Gaming Mode, KDE) in the living room, wired, on TV HDMI 4. It was the [Loft PC](<Loft PC.md>) until Aaron moved it downstairs (confirmed 2026-12-02). CPU and GPU confirmed by Aaron on 2026-12-03.

## Overview

The household's PC for couch gaming, woken with the Steam Controller. Home Assistant turns the living-room TV on and off as it wakes and sleeps ([project](<../projects/Turn the living-room TV on and off with the gaming PC and PS5.md>)). Its GPU is also a candidate for pooled local-LLM inference with the [Workstation (Desktop)](<Workstation (Desktop).md>), as noted when it was the Loft PC.

## Access

No SSH from the ClaudeCode VM: Aaron chose to deploy files by hand (2026-12-02). He runs the commands Claude gives him and pastes back the output.

## Config

- **CPU:** AMD Ryzen 5 3600 (Aaron, 2026-12-03).
- **GPU:** PowerColor Hellhound Radeon RX 9070 16 GB, the non-XT (RDNA 4, gfx1201), bought on Amazon 2026-07-15 (Aaron, 2026-12-03). llama.cpp runs on it through Vulkan or ROCm; a 2026 benchmark found Vulkan faster for token generation and ROCm with flash attention faster for prompt processing on the RX 9070 XT ([write-up](https://vachsark-homepage.pages.dev/blog/vulkan-beats-rocm)).
- **Motherboard:** Gigabyte B550I Aorus Pro AX (from the 2026-12-02 handoff; not checked on the machine). RAM not recorded.
- **OS:** Bazzite (immutable Fedora). `/usr` is read-only (ostree); `/etc` and `/var` persist across updates, so host changes go in `/etc`. Extra software goes in a container (Distrobox or Podman), not layered.
- **Video:** the GPU's native HDMI to TV HDMI 4 (Enhanced format, VRR). No DP-to-HDMI adapter, so no HDMI-CEC: amdgpu exposes no `/dev/cec*` on native HDMI. An OREI BK-401 switch will go between the PC, the PS5 and HDMI 4 when it arrives.
- **Network:** wired, onboard LAN MAC `30:56:0F:AB:05:2E` (UniFi client, hostname `localhost-live`, no DHCP reservation, checked 2026-12-02). Wake on LAN is on in the BIOS; not checked in Linux.
- **Sleep:** started from Gaming Mode (Steam → Power → Sleep); wakes from the Steam Controller. `/etc/systemd/system/fix-gpp0-wake.service` disables GPP0 in `/proc/acpi/wakeup` to stop the Gigabyte B550 instant-wake bug. Don't change or remove it.
- **TV sync:** `tv-sync` units ([repo](https://github.com/aaronspriggs/spriggs-homelab/tree/main/gaming-pc)) post boot, resume, suspend and shutdown to an HA webhook. Not deployed yet.

## Dependencies

Home Assistant (webhook automation and TV scripts) for the TV sync. Nothing depends on the PC.

## Decisions

- **2026-12-02 (Aaron): no SSH access for Claude.** A key for a handful of files deployed once isn't worth the exposure; the cost is that `make check` can't watch them, so deployed checksums go in the change note.

## Open work

![[Projects.base#Open for this system]]

## Runbooks

![[Runbooks.base#For this system]]

## Recent changes

![[Changes.base#For this system]]

## Related

Repo: `gaming-pc/` in spriggs-homelab.
