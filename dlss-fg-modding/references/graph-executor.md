# Executing DLSS-G's dispatch graph yourself (310.1 model, Vulkan, SM86)

Why you would: NVIDIA's 310.1 snippet refuses `multiFrameCount > 1` (`bug-catalog.md` B5), and upstream
sm86 re-executes the same model with its own scheduler. The dispatch graph that scheduler follows is
published inside its DLL. Running it yourself gives exact 2X without the snippet's banner, multi-frame
generation at any phase, and HDR by changing only formats. Distilled from the worked example's Stage G
(2026-09-12 to 2026-09-14): `docs/DLSSG-GRAPH-EXECUTOR.md`; code `src/dlssg_graph_*.h`,
`src/dlssg_graph_live_vk.cpp`; harness `tools/dlssg-harness` (`graph_trace.h`, `graph_exec.h`,
`fit_graph_*.py`).

## Digest

- §1 verify the graph against your own snippet first; §2 symbols and sizes; §3 resources, modules,
  samplers, weights, barriers; §4 per-frame bytes; §5 multi-frame; §6 cost; §7 live integration;
  §8 limits and asset policy.
- Corrected in place: the module identity, sampler mapping, history and resource entries in §3, and the
  reset matrices and `mvecScale` site in §4. The evidence chains are B6-B9.

## §1. The graph is a recording of our own snippet — VERIFIED 2026-09-12 (G1)

- **Source.** Upstream sm86 0.2.4's `version.dll` carries three resources:
  - RCDATA 30003, the graph: 138 buffers and 140 ops, with grid expressions, parameter blobs, texture
    bindings and patch variables. Its `geometry_abi` is `310.1-native` and its `source_runtime_sha256`
    is `c989c0eb...`, the bundled snippet this stack runs.
  - RCDATA 30002, the weights manifest: 67 tensors with offsets into the snippet and SHA-256s.
  - RCDATA 30001, the model payload.
- **Verify before building.** Record every `vkCmdCuLaunchKernelNVX` the snippet issues, forwarding each
  unmodified, and compare op by op. Result: reset 11 dispatches, frame 77, with 0 entry, block or
  kernel-index mismatches. Exclude `cuda_font_kernel` (the banner, B13). Walk the CUDA extras array
  properly (B19).
- **Phases:** `reset` 18 ops (11 dispatches), `reset_more` 2, `frame` 82 (77 dispatches), `more` 38
  (35 dispatches). The `time` patch variable sits at four sites, all in the frame's tail.

## §2. Symbols are per-site labels; sizes are formulas with a regime switch — VERIFIED 2026-09-12 (G2)

- `time` = 0.5 at 2X. The model is a PHASE interpolator, so 3X is the same model at 1/3 and 2/3.
- 36 of 40 symbols have a single scope. `w`, `h`, `inv_w` and `inv_h` mean the display size at some
  sites, the render size at others, and 1/render² at a third. Fit a scope per site, which needs a sample
  with render ≠ display (`methodology.md` §8).
- The fitted model:

```
ds = (display_h >= 1080) ? 4 : 2        cs = 2
pw, ph = pad(W, 16*ds), pad(H, 16*ds)   dw, dh = pw/ds, ph/ds
fw, fh = cw, ch = W/2, H/2              nw, nh = pad(ceil(W/4), 32), pad(ceil(H/4), 32)
p4 = ceil(W|H / 16)    f4 = ceil(W|H / 32)    p8 = ceil(/256)    f8 = ceil(/512)
pl = ceil(log2(W))     fl = ceil(log2(W/2))   *_extra = level - 9
px, py = W >> pl_extra, H >> pl_extra   fx, fy = fw >> fl_extra, fh >> fl_extra
nx, ny  = floor((nw*4 - W)/8), floor((nh*4 - H)/8)      na = nw * nh
nxr, nyr = ceil (same)                  radius2 = (H/30)^2   motion_radius2 = (H/100)^2
```

- **Traps:**
  - `ds` keys off display HEIGHT alone. A 1440p fit is right at 1080p and wrong at 720p; 3440x720 and
    1280x1440 settled it.
  - `ny` and `nyr` tie at every resolution except 1600x900: prefer the graph's own symbol name, and
    override it only where data contradicts it.
  - Compute `radius2` in double and round once. Squaring a rounded float gives 207.359985 where the
    snippet passes 207.360001.
- **Validation:** 437/437 patch sites and 88/88 grids at six resolutions that were not fitted, from
  1280x1440 to 3440x720.

## §3. Resources, modules, samplers, weights, barriers — VERIFIED 2026-09-12/13

- **`resource_id` is a per-dispatch SLOT, not a resource.** Id 50 is the back buffer at some dispatches
  and the hudless at others; ids 34-38 slide over a six-level pyramid. Resolve every slot through the
  snippet's own `vkCreateImage`, `vkCreateBuffer`, `vkCreateImageView`, `vkGetImageViewHandle64NVX` and
  `vkGetBufferDeviceAddress` calls, which the kernel bridge already wraps.
- **Externals:** 50 colour and hudless (sampled), 51 motion, 52 depth, 53 the interpolated output
  (storage). The evaluate also does one `vkCmdCopyImage` from the back buffer to `OutputReal`.
- **Identity is the snippet's OBJECT:** 132 resources, 25 images. 🔴 CORRECTED 2026-09-13: the first fit
  keyed identity differently, produced 52 images, and rendered black (B6).
- **Kernels by recorded module RVA and size, never by entry name:** 59 kernels, 20 from the backend's
  table and 39 from the snippet's own addresses, all created with 64-bit texturing mode (B6).
- **Samplers:** exactly two, both `CLAMP_TO_EDGE`, normalised coordinates, no mips, no compare. Graph
  `filter` 0 = LINEAR, 2 = NEAREST, -1 = storage image. 🔴 CORRECTED 2026-09-13: first read the other way
  round (B7).
- **History:** 7 pairs over 24 slots alternate every frame. Swap them on odd parity since the last reset;
  the alternation restarts at every reset (B8).
- **Weights:** read `source_bytes` from the snippet on disk at `source_file_offset`, zero-pad to `bytes`,
  and verify each SHA-256 (B20). Nothing is redistributed.
- **Formats observed** (DXGI → Vulkan): 61→R8_UNORM, 10→R16G16B16A16_SFLOAT, 16→R32G32_SFLOAT,
  41→R32_SFLOAT, 34→R16G16_SFLOAT, 54→R16_SFLOAT.
- **Memory:** ~704 MB at 3440x1440 (500.7 MB of images, 202.9 MB of buffers). The snippet makes one
  allocation per resource, memory type 1, with buffers allocated for DEVICE_ADDRESS.
- **Barriers:** the published graph has none; the snippet barriers each resource,
  `ALL_COMMANDS → ALL_COMMANDS SHADER_READ|SHADER_WRITE`. A global barrier after every dispatch costs the
  same. With NO barriers the kernels race and 3 of 4 frames differ: barriers are required.

## §4. Per-frame bytes — VERIFIED 2026-09-13

| blob site | contents |
|---|---|
| k49 `+80` | `clipToPrevClip`, exactly as passed to the evaluate (not transposed) |
| k59 `+160` | `prevClipToClip`, likewise |
| k53 `+80`, k49 `+72`, k59 `+152`, k48 `+144` | flags, `1` in every live frame |
| k53 `+176` | `mvecScale / render size` |
| k53 `+120` | an 8-byte seed; leaving the graph's constant gave bit-identical output on every replay (HYPOTHESIS beyond them) |

- 🔴 CORRECTED 2026-09-13: the matrices go into the RESET phase too, and the `+176` site is not
  `1/render²`. Both errors were invisible on the reset frame (B9).
- Everything else comes from the graph: the executor needs no blob from the snippet.

## §5. Multi-frame: `more` is the frame phase's tail — VERIFIED 2026-09-13 (G4)

- `more` is frame ops 44-81, op for op. The 44-op head (flow, feature pyramid, first network) runs once
  per real frame; the tail re-runs per extra generated frame.
- **Alias:** ids 21 and 22 share one image in the snippet, which never needs both at once. `more` does,
  so give id 22 its own resource.
- `more` has no recording, so its patch sites take the scope of their mirrored frame sites (166 sites).
- **Three oracles, all bit-identical:**
  - `more` at 0.5 after `frame` at 0.5 equals the frame.
  - 4X's middle frame (0.5) equals the snippet's frame.
  - 3X's `more` at 2/3 equals a plain `frame` at 2/3.
  A generated frame's `time` does not leak into history.
- **Order at N generated frames:** `frame` at 1/(N+1) into output 0, then `more` at k/(N+1) into output
  k-1, all in one command buffer.
- **Present path:** acquire images while more than three remain (keeping two spares, B12), and copy each
  ring image into its swapchain image. Present generated frame 1 on wake, frame k at
  `first_return + k·step − call_cost`, and the real frame at `N·step − call_cost`, where
  `step = evaluate interval / (N+1)`.
- **The picture at 3X is exact, and the model shows "bubbling" away from 0.5** (B11). 2X ships.

## §6. Cost — VERIFIED

- **Harness, alternated in one loop** (`methodology.md` §7):

  | configuration | ms per real frame | against the snippet's 2X |
  |---|---|---|
  | 2X | 4.53 | 0.96x |
  | 3X | 6.62 | 1.40x |
  | 4X | 8.63 | 1.82x |

  One `more` costs 2.05 ms, 45% of a `frame`.
- **In game at 3440x1440, RTX 3090:**
  - executor 2X: 2.90-3.37 ms, against the snippet's 3.45-3.52;
  - 3X: 4.21-4.33 ms;
  - 2X in HDR: 3.46-3.50 ms.
  Recording costs a mean of 159-318 µs of CPU per frame, with spikes to 1-2.7 ms.
- **Why it is cheaper than the snippet:** it skips the 22 banner launches and the snippet's `OutputReal`
  copy (0.17 ms, measured in one loop). About 0.25 ms of the in-game gap is unexplained.

## §7. Live integration — VERIFIED 2026-09-13/14 (S6-019 to S6-024)

- **Modes** (`DlssgGraphExec`):
  - 0: NVIDIA's snippet alone.
  - 1: the executor beside it, with parity pairs compared on a worker thread (the reset and the frame
    after it, a pair every 600 frames, every F8 frame), banner rows masked.
  - 2: the executor in place of the snippet (default).
- **The snippet's FEATURE is still created:** it hosts the loaded 310.1 module and the kernel table the
  executor launches.
- **Create and failure:** create the executor right after the feature, at the same size, and wait for the
  snippet's first reset. Any create or record failure stops it for the session. The snippet then
  evaluates, with a forced reset if the executor served the frames before, because the snippet's history
  stops at its last evaluate.
- Per evaluate: NVX handles for the input views with the executor's own samplers, its own outputs, and an
  SEH guard.
- **Formats:** one output set per format, swapped at a switch with a reset and freed only at shutdown
  (`hdr.md` §3).
- **Parity in game:**
  - Beside the snippet: 78 pairs, 63 bit-identical, and 15 that differ only in the banner rows (S6-019).
  - Standing alone: an offline snippet replay against the live exports matched on 99.6788%, which is
    every pixel except the banner (S6-020, S6-022).

## §8. Limits and asset policy

- **Resolution:** the binding table was fitted in the `ds == 4` regime (display height ≥ 1080). Below
  that, the snippet's suballocator re-aliases 15 of 393 slots. The executor should refuse there and leave
  2X to the snippet (HYPOTHESIS: stated in the project record, not built as a guard).
- **The ceiling:** the published graph is the LEGACY schedule. It reproduces legacy-class cost per op, not
  upstream's 26-35% fusions (`ampere-sm86.md`).
- **Assets:** the graph and manifest are read from the user's own pinned 0.2.4 DLL, mapped as data and
  hash-checked. The weights are read from the loaded 310.1 snippet. No model, weight or kernel bytes are
  committed or redistributed.
