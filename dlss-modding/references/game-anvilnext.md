# AC Origins / Odyssey (AnvilNext 2.0) — where the game facts are

The AC Origins mods were this skill's main worked example. **On 2026-12-11 both Origins repos were deleted from Thrayant's
PC** (`C:\Claude\AC Origins DLSS`, `C:\Claude\AC Origins DLSS (DXVK)`), along with their `D:\Claude-data\aco-*` captures,
the Origins sessions and the Origins-only memory notes. He moved to an AMD Radeon RX 9070 XT and no longer plays Origins.
If he ever wants FSR in an AnvilNext game, these pages and the two GitHub repos are what is left:

| where | what |
|---|---|
| GitHub `Thrayant/ACOrigins-DLSS` (public) | the native D3D11 mod's source (P4-032 = 1.1.0 + later fixes), README, the `llm-guide` |
| GitHub `Thrayant/ACOrigins-DLSS-DXVK` (private) | the DXVK mod with its full history and `docs/DECISIONS.md` §1-§102; `docs/archive/`: the native mod's full history (bundle), the session digests, the retired memory notes, and the old -> new commit maps. **Every Origins commit hash quoted in these skills is pre-rewrite**: map it with `docs/archive/COMMIT-MAP-*.txt` |
| GitHub `Thrayant/ACOdyssey-DLSS` (private) | the Odyssey native mod (port of Origins P4-018/019, `ODY-006`); `docs/origins/` holds copies of the Origins `ARCHITECTURE.md`, `CROSS-REPO-2026-08-18.md`, `LEGAL.md`, `NATIVE-FG-STUDY.md` |
| GitHub `Thrayant/ACOdyssey-DLSS-DXVK` (private), **AC Odyssey DLSS (DXVK)** | the Odyssey DXVK mod (named `AC Odyssey DLSS + FSR FG (DXVK)` until 2026-12-11): the last live FSR 3.1 frame-generation code (`src/fsr3fg*.h`, `src/hudless.cpp`) and the self-built `third-party/amd_fidelityfx_vk.dll` (+ the build before it) |

Both Odyssey repos were deleted from the PC on 2026-12-11 as well, after upload; their hashes are pre-rewrite too
(`docs/archive/COMMIT-MAP.txt` in each). Nothing AnvilNext is left locally: clone from GitHub (`gh repo clone Thrayant/<repo>`).

## The facts, by anchor (VERIFIED on Origins; Odyssey shares the engine)

| fact | anchor |
|---|---|
| TAA pass `PS 0x067B4D18`: inputs t86-t91 by reflection name, three outputs | `integration.md` §1 |
| packed RGB8 motion vectors (two 12-bit fields, `/2047`, quartic companding, x0.2 UV), one negation for NGX | `integration.md` §3 |
| motion is invalid at far depth: past `MaxViewDepthParams` the TAA camera-reprojects; decode at the TAA draw on the game's deferred context | `integration.md` §3; `bug-catalog.md` around `MaxViewDepthParams` |
| the UI composite (`0x0E86EA53` SDR, `0x5410D34A` HDR) reads the TAA output; deliver there | `integration.md` §4 |
| no TAA resolve on 15-25% of cutscene frames (ping-pong pair) | B24 |
| the screen-fixed vignette is baked into the TAA input; take it out before the upscaler, re-apply after | B42 |
| the HDR scene in FP16 holds PQ / BT.2020 code values, not linear light; 8-bit PQ targets too | B44, `integration.md` §6 |
| the exe is tamper-checked (never patch its IAT/code; hook the system DLL) | B47 |
| NGX's D3D11 evaluate is the CPU tax when CPU-bound | B11 |
| the game branches on the GPU vendor ID: its AMD path is faster and drives HDR through AGS | `dxvk-vulkan.md` (AGS stand-in) |
| a RenoDX build can cost the CPU-bound frame rate; check its build date first | `bug-catalog.md` (RenoDX) |
| FSR 3.1 upscaling through Luma's DX11 backend: works, but the Luma port stalled and was abandoned (its repo is deleted too) | `integration.md` §8 |
| FSR frame generation: disocclusion false positives on flat floors (`FFX_DISOCC_GRAD_K`) | `fsr3-fg-modding` bug catalogue |

## What changes on the AMD GPU (HYPOTHESIS until a run)

- Native D3D11 on an AMD card puts the game on its own AMD path with the real `amd_ags_x64.dll`, so the DXVK mod's
  NVIDIA-identity and AGS stand-in work is moot.
- FSR 3.1 has no D3D11 backend. The routes are Luma's DX11 FSR (stalled before, `integration.md` §8), a D3D12 side
  device (the Origins `NATIVE-FG-STUDY.md`, copied into `ACOdyssey-DLSS` `docs/origins/`), or DXVK + FSR's Vulkan
  backend (the Odyssey DXVK mod's route, `ACOdyssey-DLSS-DXVK`).
- Every input fact above is vendor-neutral: it is the game's data, not NGX's.
