---
name: dlss-fg-modding
description: Retrofitting NVIDIA DLSS Frame Generation (DLSS-G / DLFG) into a game that never shipped it, through NGX's direct Vulkan interface with no Streamline, on DXVK (D3D11 → Vulkan) — including RTX 30-series (Ampere, SM 8.6) via dlssg_for_sm86 and a Vulkan kernel bridge (runtime 310.1 with your own graph executor, or 310.9.16 with preset C / FG Lite), and HDR scRGB games through HDR10. Use when replacing FSR 3.1 frame generation with DLSS-G, porting a new dlssg_for_sm86 release, wiring its inputs (depth, motion, hudless, camera), adding a DLSS-G preset or on/off switch, or when DLSS-G crashes or refuses to create, rejects multiFrameCount, shows a version banner, bubbles at 3X, or HDR stays on the old interpolator.
---

# DLSS Frame Generation Modding (NGX direct, Vulkan / DXVK, Ampere)

## Scope

- **Covers:** capability and create on Vulkan, and on Ampere through the sm86 proxy plus a Vulkan kernel
  bridge. Camera observation on a deferred-context D3D11 engine, and frame association for a present-time
  evaluate. The live adapter, and putting DLSS-G on screen in an existing architecture-B present path.
  Executing the model's dispatch graph yourself (exact 2X, multi-frame), HDR through HDR10, and retiring
  the interpolator you replaced — at runtime, then out of the stack, then out of the source. Moving to a
  newer runtime (310.9.16, upstream 0.4.0): its kernel pack, preset C, re-creating the feature, switches.
- **Distilled from** Assassin's Creed Origins on DXVK 2.5.3, RTX 3090, builds S6-001 to S6-032
  (2026-09-09 to 2026-09-18, the last a passed run with DLSS-G as the only generator), S6-033/034
  (2026-10-16: 310.9.16; first generated in game 2026-11-08, run 31) and S6-035/036 (2026-11-08: the
  stack on DXVK ZenNV 3.1.1 — B23-B25, `live-integration.md` §11). Worked example: `C:\Claude\AC Origins DLSS (DXVK)`. Its `CLAUDE.md` top
  block names the installed build; its `docs/DLSSG-*.md` hold one file per stage. **2026-12-11: that repo was deleted
  from the PC (AMD GPU now); it is the private GitHub `Thrayant/ACOrigins-DLSS-DXVK`, and Origins commit hashes quoted
  in this skill are pre-rewrite** (`dlss-modding` `references/game-anvilnext.md`).
- **Excludes, and points at:** the present path, pacer, hudless producer and DXVK shim
  (`fsr3-fg-modding`), and the NGX Vulkan SR backend (`dlss-modding`). DLSS-G reuses both unchanged.

## Standing warnings

1. **On Ampere + Vulkan the proxy alone cannot create; a kernel bridge fixes it, and the proxy is the
   user's decision.** Upstream substitutes kernels only through NvAPI (D3D12), so NGX's Vulkan path imports
   the runtime's sm_89 modules and fails: 310.1 faults (B1), 310.9.16 refuses with `0xBAD00002` (B22).
   Substitute sm_86 modules at `vkCreateCuModuleNVX` (`ampere-sm86.md`). The 0.1.0 proxy is flagged by
   Defender; 0.4.0 scans clean — either way it is installed only on the user's word, never by a deploy script.
2. **Every "it works" needs a bit-exact oracle and a poison arm.** Replay the exact bytes the live feature
   was given and compare bit for bit. Pair every IDENTICAL with a deliberately wrong run: three of four
   "identical" kernels were void (`methodology.md` §4-§5).
3. **Failures here render plausible wrong pictures, not errors.** Resource identity, the sampler mapping,
   per-site symbol scopes, history alternation, weight padding and a reset phase's matrices were each
   silently wrong once (B6-B9, B19-B20). Compare internal state against the reference, not the picture.
4. **The game may not be in the format you test.** Origins starts every session SDR and switches to HDR
   seconds later, so a feature made in the first format sent HDR back to FSR (B14). Handle format switches,
   and check any premise about the game in its own logs first (`methodology.md` §10).
5. **Retire the old interpolator one variable at a time, and find what else keys off its NAMES.** Present
   a duplicate, never hand a frame back. The shim's FG mode depended on FSR's DLL existing (B15,
   `methodology.md` §6, §9). When its code finally goes, the renames are the risk, not the deletion: an
   ini SECTION is a switch too, three couplings in the present path are silent if broken, and a rename
   retires the CHECKS written against the old name (`methodology.md` §12, `live-integration.md` §9).
   Done on this project, and it passed: run 28.
6. **Read `dlssg N`, not the fps counter, and know which presenter the host has.** Doubled presents of
   duplicates read as FG to a player for a whole cycle (B23). A DXVK that presents through native DXGI
   (WinNV / ZenNV) has no VkSwapchain for a present-path generator at all (B24); DXVK 3.x also changes
   four things under one that does (B25), one of them DLSS reading DXVK's descriptor heap.

## Session-start protocol

1. **In the worked example:** read `CLAUDE.md`'s top block for the build actually installed, then the stage
   doc it names. Read the game log's first line (the build marker) before trusting any symptom.
2. **Read what was on screen, not what ran:** `dlssg-packet: ... GENERATED FRAME BY: dlssg N, duplicate N,
   declined N` (`fsr N` before S6-031), `dlssg-live: interval`, `dlssg-graph: interval` and
   `v2 COVERAGE: RATIO`. The present path's own log is `aco_present.log` (`aco_fsrfg.log` before S6-031).
3. **Before diagnosing,** open `references/bug-catalog.md`, then `run-ledger.md` for what was already tried.
4. **Keys.** Since S6-033 the log names the runtime first: `dlssg-live: RUNTIME 310.9.16` or `310.1`. Live
   player keys: `[DLSS] Enabled`, `[FrameGeneration] Enabled`, `[FrameGeneration] Preset=A|C`; the SR
   kernels choice is upstream's `dlssg_sm86.ini [SuperResolution] Mode`. `[Debug]`, read at startup:
   `DlssgGraphExec`, `DlssgFrameMultiplier`, `DlssgMultiFrameHalf`, `DlssgNativeKernels` (310.1 only),
   `DlssgProbe`, `DlssgCapture` (2 = the F8 identity capture). `FgBackend`, `DlssgPresent` and `DlssgHdr`
   were deleted at S6-031 with the second generator.
5. **In a new game:** start at `methodology.md` §3 (the capability and create probe), then
   `live-integration.md` §1 (what to settle offline) before any live evaluate.

## Quick triage

| The user or the log reports | Read |
|---|---|
| crash or fault at the first DLSS-G create (sm86 proxy, Vulkan) | B1 |
| `0xBAD00002` at create with upstream 0.4.0 / runtime 310.9.16 | B22, `ampere-sm86.md` 0.4.0 |
| exit hangs after a DLSS-G fault | B2 |
| VRAM grows whenever the feature is recreated | B3 (310.1 only) |
| a preset C / FG Lite option, DLSS or FG on/off switches, the feature after an HDR or resolution change | `live-integration.md` §10, `ngx-dlssg-contract.md` (Create) |
| INT8 super resolution "does nothing" | `ampere-sm86.md` 0.4.0 item 6 — HDR input only |
| one long hitch when DLSS-G starts | B4 |
| screen edges warp / blur on camera turns, smear around characters (310.9.16 on sm86) | B28 |
| DLSS-G seems to ignore an input (vectors, depth, camera, hudless) | B28, `ngx-dlssg-contract.md` "What 310.9.16 reads" |
| preset C shows a double image when turning, or "is C worth it" | B29 |
| HUD warps for a moment after FG is switched back on, a load or a cut | B30 |
| FG too expensive on the GPU / "make FG lighter" / an own frame generator | B31 |
| `InvalidParameter` for `multiFrameCount > 1`, or "how do I get 3X" | B5, `graph-executor.md` |
| our executor's frame black, alternating, or wrong only after the reset frame | B6, B7, B8, B9 |
| our executor "slower than NVIDIA's runtime" | B10 |
| 3X "bubbling", frames merging into each other | B11 |
| multi-frame ratio short, acquire timeouts | B12 |
| a thin text line at the top left of generated frames | B13 |
| HDR still uses the old interpolator, overlay warps only in HDR | B14 |
| freeze at start after deleting the FSR DLL | B15 |
| "delete the old interpolator's code", "clean up the dead integration" | `live-integration.md` §9, `methodology.md` §12 |
| a setting stopped applying after a rename, or fullscreen/VRR changed from a cleanup commit | `methodology.md` §12 |
| screen stops for seconds after an HDR or display settings change | B16 |
| generated frames slightly darker in captures | B17 |
| DLSS-G slower after menus or DLAA | B18 |
| a recorder shows zero parameter bytes, or a weight hash fails | B19, B20 |
| an HDR conversion test fails on bright pixels | B21 |
| camera matrices wrong or missing, or observation costs ms of CPU | `camera-observation.md` §1-§3, §7 |
| inputs from the wrong frame, a present showing another frame's packet | `frame-association.md` §4-§5 |
| a kernel swap "identical", or porting upstream's speedups | `methodology.md` §5, `ampere-sm86.md` |
| "upstream has updated, port it" / a newer DLSS-G model / the graph asset missing | `ampere-sm86.md` "Upstream 0.4.1", "0.4.0", then "0.3.0-0.3.3" |
| a GPU saving invisible in fps | `methodology.md` §7 |
| preset C (FG Lite) changes nothing after an upstream update | B27 - the proxy's ini pins the preset |
| fps doubles with FG, motion no smoother, player at 100% (DLAA) | B23 — read `dlssg N`, not the fps counter |
| FG never runs on DXVK ZenNV / WinNV (native DXGI presenter), or porting FG to WinNV's provider ABI | B24, `live-integration.md` §11 (built S6-038) |
| moving the present path to DXVK 3.x, or "the game vanishes" on it | B25, then `dlss-modding` B39 |
| DXVK 3.x: black screen / GPU fault right after the first DLSS or DLSS-G work | `dlss-modding` B41, B25 item 4 |
| FG on WinNV's native presenter generates but the game's own frame rate halves | B26 |
| HDR dark / blown out whatever FG and DLSS do | `dlss-modding` B40 — Windows' own HDR state first |

## File map

| File | Read it when |
|---|---|
| `references/methodology.md` | Planning any step: the rules that took DLSS-G from a faulting create to 2X on screen, HDR, and the old interpolator gone. §4-§7 first, §12 before any cleanup; §1-§3 are the original design facts. |
| `references/bug-catalog.md` | Before diagnosing any symptom: B1-B31, symptom → cause → evidence → fix → verify. |
| `references/ngx-dlssg-contract.md` | Writing the create or evaluate call: every parameter from the 310.6 headers, what 310.1 actually does with each input, and 310.9.16's additions (preset C). |
| `references/ampere-sm86.md` | RTX 30-series: upstream 0.4.1 (newest) and 0.4.0 and their kernel packs, the proxy, the Defender finding, the Vulkan kernel bridges, upstream and forks, the one portable 0.2.4 kernel, INT8 SR. |
| `references/camera-observation.md` | Camera matrices from a deferred-context D3D11 game: context identity, vtable hooks, shadow maps, contention (§7), conversion (§8). Read §1-§2 first. |
| `references/frame-association.md` | Proving camera, depth, motion, hudless and back buffer belong to one frame for a present-time evaluate: the packet ring and queue order. |
| `references/live-integration.md` | The live adapter: offline answers first, locks, the create, one evaluate, resets and records, on screen, retiring the old interpolator and then deleting it (§9), moving to a newer runtime with re-creation and switches (§10), DXVK ZenNV's two presenters and the WinNV frame-generation ABI port (§11). |
| `references/graph-executor.md` | Running the 310.1 model's dispatch graph yourself: verifying the graph, symbols, resources, per-frame bytes, `more` for multi-frame, cost, live modes. |
| `references/hdr.md` | HDR (scRGB) games: the HDR10 encode and decode passes, games that start SDR and switch, accuracy and cost. |
| `references/run-ledger.md` | What each tester run asked, predicted and showed, S6-001 to S6-039, with the dead hypotheses kept. Run 28 PASSED 2026-09-18; runs 29-34 (310.9.16, DLAA, the HDR report, the ZenNV crash, the descriptor-heap freeze, native HDR right / Vulkan HDR broken); run 35 (S6-038: the bridge works, B26), run 36 (S6-039) pending. |
| `references/superseded.md` | Before re-proposing an idea: what this skill once said and the run that replaced it. |

## Legend

- **VERIFIED:** measured. The entry says when (date) and on what (build, harness run or game run).
- **HYPOTHESIS:** reasoned or planned, not run. Never write a fix as fact before it has run.
- **OPEN:** observed; the cause is not established.
- The files state the current truth; earlier beliefs and what replaced them are in `superseded.md`.
