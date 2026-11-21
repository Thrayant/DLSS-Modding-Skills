# Superseded beliefs

What this skill once said, and the run that replaced it. The other files state only the current truth.

| belief | replaced by |
|---|---|
| preset C (FG Lite) is a 50/50 cross-fade, usable only with the motion assist (B29, 2026-11-17) | 2026-11-21 (ACO DXVK S6-096, DECISIONS §96): measured while the vectors were 1/1720 of their length; at the right scale C matches A within 2% on 8 of 9 clips for ~2/3 of A's GPU time, and the assist hurts it |
| DLSS-G on sm86 does not use the game's motion vectors, depth, camera or hudless; it interpolates from colour alone (B28, 2026-11-17) | 2026-11-18 (S6-081, DECISIONS §82): the vectors were passed at the normalised scale, 1/1720 of their length; at `mvecScale = -render size` DLSS-G uses them (pan 11.54 -> 1.90). Depth, the clip<->prevClip matrices and the hudless are used too (DECISIONS §83: the depth/camera arms had run on a pure pan) |
| DLSS-G on Ampere + Vulkan is blocked until the sm86 proxy ships Vulkan support; the snippet faults "before any kernel", in code the caller cannot influence | S6-005 (2026-09-10): the snippet's first `vkCreateCuModuleNVX` fails (PTX for sm_120/sm_89 only); the Vulkan kernel bridge substitutes the SM86 cubins and the create succeeds in three formats (B1) |
| a newer DLSS-G runtime would give multi-frame on Ampere | harness T2: 310.1 refuses `multiFrameCount > 1`; stock 310.9.1 initialises nothing on Ampere; the graph executor delivers 3X/4X (B5) |
| `Mode=Pinned` on NVIDIA's 310.9.1 is a route worth a run | harness T1: `Available=0`, `0xBAD0000B` without the proxy |
| DLSS-G on a 3090 costs "several times" NVIDIA's 1.78 ms | measured 3.03-3.13 ms at 3440x1440 |
| the release snippet draws no debug text unless `OutputReal` is fed | it draws a version banner on every generated frame and on `OutputReal` (B13) |
| the v2 present path runs inside DXVK's queue lock, so the DLSS-G create can take it | it does not; taking it self-deadlocked; the live module never takes it |
| the hudless scratch sits in `GENERAL` | DXVK reports `SHADER_READ_ONLY_OPTIMAL`; transition from what it reports |
| the jitter's units (clip vs pixels) must be settled | 310.1 ignores `jitterOffset` (clip, pixel, zero: bit-identical) |
| `mvecScale = {-1/w, -1/h}` for UV vectors | raw UV takes `{-1,-1}`; the other normalises twice |
| HDR needs a hypothetical PQ10 conversion; SDR first | built and verified: scRGB → HDR10 encode, FP16 decode (`hdr.md`) |
| key the DLSS-G packet by frame id | the dispatch's frame id runs ahead of the queue on 0.25% of presents; select by queue order (S6-014) |
| keep the retired FSR interpolator's code dormant | removed at S6-031: a dormant integration costs reading, not running |
| "four mutexes and a heap node" are the observer's remaining cost | S6-029: lock contention, not work; per-context slots cut it 19x under threads |
| graph `filter` 0 = NEAREST, 2 = LINEAR; identity keyed per slot; matrices only in the frame phase | B7, B6, B9 |
| `FgBackend` was planned and never implemented | implemented at S6-015, then deleted with the second generator at S6-031 |
| after 0.3.x a newer DLSS-G model is LESS reachable, because upstream stopped publishing the dispatch graph | 0.4.0 (2026-10-16, harness): NVIDIA's own 310.9.16 evaluate runs on Vulkan once its image kernels are substituted from upstream's pack by blob hash; no graph needed (`ampere-sm86.md` 0.4.0) |
| one DLSS-G feature per size and format, never released (B3) — as a general rule | 310.1-specific: 310.9.16 returns its memory on release, so it is re-created on format, size and preset changes (`live-integration.md` §10) |
| E1: decline every native-size (DLAA) frame, because a feature reused across sizes is slower (B18) | B23 (S6-034): a DLAA player then never gets a generated frame; on 310.9.16 one feature per render size, re-created after 120 steady presents |
| the DLSS-G present path runs on any DXVK the shim can load into | B24/B25 (2026-11-08): DXVK ZenNV's native presenter has no VkSwapchain, and DXVK 3.x renames the present extensions and drops `dxgi.numBackBuffers` |