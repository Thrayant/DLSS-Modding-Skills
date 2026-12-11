# DLSS-Modding-Skills (private)

Three Claude Code skills, written while retrofitting NVIDIA DLSS, DLSS Frame Generation and Reflex into games that never
shipped them (Assassin's Creed Origins and Odyssey, Ghost Recon Wildlands, Forza Horizon 2 under Azimuth), July to
December 2026:

| skill | what it covers |
|---|---|
| `dlss-modding/` | DLSS Super Resolution (DLAA and upscaling) by replacing a game's TAA, from a ReShade add-on, a Luma Framework module or DXVK with NGX's Vulkan backend; also FSR 3.1 upscaling through Luma. Bug catalogue B1-B55, integration playbook, methodology, DXVK notes, the AnvilNext game facts (`references/game-anvilnext.md`) |
| `dlss-fg-modding/` | DLSS Frame Generation through NGX's direct Vulkan interface on DXVK, including RTX 30-series through `dlssg_for_sm86` |
| `reflex-injection/` | NVIDIA Reflex through NvAPI from a ReShade add-on or DLL proxy: placement, ABI, pacing |

**Install:** copy the three folders into `~/.claude/skills/` (each folder is one skill: `SKILL.md` plus `references/`).

**Notes**
- The history is the slice of the author's local skills repository that touched these three folders (73 commits);
  commit hashes differ from any quoted elsewhere.
- The skills point at a fourth one, `fsr3-fg-modding` (FSR 3.1 frame generation), which is not in this repository, and at
  the mod repositories on GitHub under Thrayant (`ACOrigins-DLSS`, the private `ACOrigins-DLSS-DXVK`, `ACOdyssey-DLSS`,
  `ACOdyssey-DLSS-DXVK`). Paths such as `C:\Claude\...` are the author's machine.
- Snapshot of 2026-12-11. The author's PC has an AMD GPU since 2026-12-10, so nothing here is being developed further.
