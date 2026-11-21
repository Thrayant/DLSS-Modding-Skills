# Bug catalogue — DLSS-G retrofit (NGX direct, Vulkan / DXVK, SM86)

Distilled from Assassin's Creed Origins, builds S6-001 to S6-039 (2026-09-09 to 2026-11-08). Numbers are
never reused. Each entry: **Symptom**, **Cause**, **How it was found**, **Fix**, **Verify**. VERIFIED
means measured (date and build or harness run given); HYPOTHESIS means not run; OPEN means the cause is
not established.

## Index

| The user or the log reports | Entry |
|---|---|
| death or a fault at the first DLSS-G create through the sm86 proxy on Vulkan | B1 |
| "Quit to desktop" hangs after a DLSS-G fault | B2 |
| VRAM grows each time the feature is recreated | B3 |
| one long hitch when DLSS-G first evaluates | B4 |
| `InvalidParameter` for `multiFrameCount > 1` | B5 |
| graph executor output black while `OutputReal` matches | B6 |
| executor frame 1 wrong on ~23% of pixels after a matching reset | B7 |
| executor frames alternate right / wrong | B8 |
| executor right on the reset frame of a game capture, wrong after it | B9 |
| executor "25% slower than NVIDIA's runtime" | B10 |
| 3X/4X "bubbling", frames merging into each other | B11 |
| multi-frame ratio short, acquire timeouts | B12 |
| a thin text line at the top left of generated frames | B13 |
| HDR sessions still use the old interpolator | B14 |
| freeze at start after deleting the old interpolator's DLL | B15 |
| Vulkan presents stop for seconds after an HDR / display settings change | B16 (OPEN) |
| generated frames measure a few percent darker in captures | B17 (OPEN) |
| DLSS-G slower after menus or DLAA frames | B18 |
| a launch recorder shows zero parameter bytes | B19 |
| a weight tensor fails its hash | B20 |
| an HDR conversion test fails on a few very bright channels | B21 |
| a newer runtime (310.9.16, upstream 0.4.0) refuses the create on Ampere + Vulkan with `0xBAD00002` | B22 |
| fps counter doubles with FG on, motion no smoother — the player runs at 100% (DLAA) | B23 |
| FG ticked, no generated frame and no present-path lines, on DXVK ZenNV / WinNV | B24 |
| moving the present path to DXVK 3.x: what breaks before anything is seen | B25 (prevented, not observed) |
| FG on WinNV's native presenter halves the real frame rate | B26 |
| preset C (FG Lite) selected, no fps change - it used to help | B27 |

## B1 — The game dies (or faults under a guard) at the first DLSS-G create through the sm86 proxy on Vulkan

- **Symptom:** the process dies inside `NGX_VK_CREATE_DLSSG` a few seconds after launch, with no crash
  report (the game's top-level filter displaces yours). Under an SEH guard it logs
  `0xC0000005 = nvngx_dlssg.dll+0x65119` within 1 ms, in every format.
- **Cause (VERIFIED 2026-09-10, S6-005):** the bundled 310.1 snippet's first `vkCreateCuModuleNVX` returns
  `VK_ERROR_INITIALIZATION_FAILED` (-3): its original modules carry PTX for `sm_120`/`sm_89` only. The
  cleanup then dereferences a null kernel descriptor. The proxy's backend has SM86 replacements, but its
  hooks substitute them through NvAPI (D3D12), not Vulkan.
- **How it was found:** runs 2-3 first blamed the buffer-device-address feature bit (dead: DXVK had it
  on), then "the snippet's own code". A tracer on NGX's Vulkan proc-address callbacks showed the -3.
- **Fix:** the Vulkan kernel bridge (`ampere-sm86.md`, "The Vulkan kernel bridge"). Wrap the callbacks,
  intercept only `vkCreateCuModuleNVX`, and substitute the installed SM86 cubin that the backend's
  72-entry RVA table maps. Hash-pin the runtime and the backend.
- **Verify:** create `Success` in ~20 ms in every format, 28 substitutions per feature. A synthetic moving
  rectangle's generated centroid lands at the expected midpoint (243.5 / 251.46 / 259.45 against
  243.5 / 251.5 / 259.5).

## B2 — "Quit to desktop" hangs after a DLSS-G create faulted

- **Symptom:** exit never completes. The destroy thread sits in `SleepConditionVariableSRW` ←
  `nvngx_dlssg` `Shutdown1` ← `NVSDK_NGX_VULKAN_ShutdownCommon`.
- **Cause (VERIFIED 2026-09-09, run 3):** the half-built create never started the worker `Shutdown1` waits on.
- **How it was found:** a dump of the hung process (`tools/Take-Dump.ps1`), then `stackdump.exe -all`.
- **Fix:** latch any DLSS-G fault, and skip NGX shutdown at exit when one occurred. Continuing after the
  fault is only half of the guard.
- **Verify:** clean exit after a caught fault; NGX shutdown still runs when nothing faulted.
- **Not this bug:** a sandboxed harness run stuck in `NvTelemetryAPI64.dll` → `nvapi64.dll` at shutdown is
  a sandbox artifact; the same run exits cleanly outside the sandbox (2026-09-09).

## B3 — VRAM climbs each time the DLSS-G feature is recreated

- **Symptom:** device-local memory rises ~500 MB per 3440x1440 create/release cycle and ~220 MB per
  1920x1080 cycle (23.7 MB → 1,888 MB over four cycles), and 1,537 MB is still held after NGX shutdown.
- **Cause (VERIFIED 2026-09-11, Stage D4):** 310.1 with the SM86 adapter does not return memory on
  `ReleaseFeature`, even after `vkDeviceWaitIdle`, with or without `FreeMemOnReleaseFeature=1`. Snippet
  cache or adapter imports: HYPOTHESIS, not investigated.
- **How it was found:** `VK_EXT_memory_budget` heap usage logged after every release in the harness.
- **Fix:** one feature per back-buffer size and format, never released before shutdown; other sizes are
  declined (`feature-size`).
- **Verify:** memory is flat across a session.
- **310.1 only.** 310.9.16 (upstream 0.4.0) returns its memory on release: five 3440x1440 cycles end at the
  same 92.9 MB (VERIFIED 2026-10-16, harness). Re-create it instead of declining (`live-integration.md` §10).

## B4 — One long hitch the first time DLSS-G evaluates in game

- **Symptom:** ~116 ms of CPU on DXVK's present thread in the interval that contains the create
  (`cpu mean 567.1 max 116520.8 us`). Later intervals are mean 314-436 µs, max 2.4-3.1 ms.
- **Cause (VERIFIED 2026-09-12, S6-015):** the snippet warms itself up on its first evaluate.
- **Fix:** HYPOTHESIS, not built. Create AND warm the feature where a stall is allowed (a loading
  screen), not at the first eligible present. The worked example still takes the hitch once per session.
- **Verify:** the first interval's `cpu max` close to the steady maximum.

## B5 — `multiFrameCount > 1` returns `InvalidParameter`: no multi-frame from NVIDIA's runtime

- **Symptom:** `evaluate -> InvalidParameter (0xBAD00005)` for counts 2 and 3 at every index; count 1
  reproduces the baseline bytes.
- **Cause (VERIFIED 2026-09-12, harness T2):** the 310.1 snippet validates the COUNT and refuses it (it
  advertises `MultiFrameCountMax=1`). Stock 310.9.1 on Ampere without the proxy initialises nothing
  (`Available=0`, `0xBAD0000B`), so a newer DLL is not a route either.
- **How it was found:** a harness option that sets only those two fields, with a count=1 control arm.
- **Fix:** execute the model's published dispatch graph yourself and drive its `time` variable
  (`graph-executor.md`). Never synthesise a frame by interpolating a generated frame against a real one.
- **Verify:** `more` at 0.5 is bit-identical to the snippet's frame.

## B6 — The graph executor's generated frame is black while its OutputReal matches

- **Symptom:** interpolated output RGB 0, alpha 255, on frames 1-3; the reset frame and `OutputReal` match
  outside the banner.
- **Cause (VERIFIED 2026-09-12/13, two errors):**
  - (a) kernels were chosen by entry name. `k_conv_fp16_nhwc` is the entry point of 20+ modules, and 60
    of the 77 frame dispatches launch modules the snippet creates from its own addresses, outside the
    backend's table.
  - (b) the fitted binding table split one physical image into several resources: 52 images where the
    snippet creates 25. Reset op 6 wrote graph id 6 into our resource 5; op 8 read id 6 from resource 19,
    which nothing wrote.
- **How it was found:** (a) from the recorded module RVAs; fixing it left the output black. (b) from
  comparing every internal resource against the snippet's own object after the reset frame, in
  first-bind order (`res 19 ... DIFFERS ... nonzero ours 0`).
- **Fix:** take each kernel's module by recorded RVA and size; key resource identity on the snippet's object.
- **Verify:** reset state `24 identical, 0 DIFFER` (132 resources, 25 images).

## B7 — The executor's frame 1 differs on ~23% of pixels although every resource matched before it

- **Cause (VERIFIED 2026-09-13):** the graph's `filter` 0 is the LINEAR sampler and 2 the NEAREST one;
  the first reading had them swapped. The swap is invisible wherever a kernel samples at texel centres,
  which is why the reset phase matched.
- **How it was found:** four instruments, in order:
  1. State digests before frame 1: 132 identical, which killed "bad history".
  2. The recorded clears and fills: all agree.
  3. A per-op localiser: first divergence at frame op 10, kernel 55.
  4. Copies recorded INTO the snippet's own command stream around that launch: same module, blob and
     inputs, different output.
  The recorded samplers' filter fields then read `filter 0 -> LINEAR 21 slots, filter 2 -> NEAREST 31`.
- **Fix:** 0 → linear, 2 → nearest, -1 → storage image (no sampler).
- **Verify:** `resources vs the snippet after frame 1: 132 identical`.

## B8 — Executor frames alternate: frame 1 right, frame 2 wrong, frame 3 right

- **Cause (VERIFIED 2026-09-13):** the snippet alternates seven history resource pairs between frames
  (24 of 344 frame slots swap), and the table had been fitted on one evaluate. The alternation restarts at
  every reset (VERIFIED in game, S6-019).
- **How it was found:** slot-by-slot comparison of the bindings of evaluates 1, 2 and 3.
- **Fix:** measure the pairs and swap them on frames of odd parity since the last reset. A `more` phase
  takes the same orientation as its frame (oracle: `more` at 0.5 == the frame).
- **Verify:** `VERDICT 4/4`; in game, both orientations match 600 frames after a reset.

## B9 — On a game capture the executor's reset frame matches and every later frame differs

- **Cause (VERIFIED 2026-09-13, G5a):**
  - (a) the reset phase also carries the evaluate's `clipToPrevClip` / `prevClipToClip`; the first
    capture's reset frame happened to equal the graph's constants.
  - (b) a parameter site fitted as `1/rw^2` is `mvecScale / render width`: every earlier recording had
    passed `mvecScale = 1/rw`, and the game passes -1.
- **How it was found:** a byte-run logger in the patcher, compared against the snippet's blob. A control
  arm that copied every known per-frame range still failed, on the k53 `+176` range alone.
- **Why it is invisible on the reset frame:** the reset phase WRITES history; the next frame is the first
  to read it.
- **Fix:** write the matrices in the reset phase too; take `mvecScale` as an input.
- **Verify:** the S6-015 live clip gives `VERDICT 4/4` with 8 differing blob bytes per frame, the seed only.

## B10 — The executor measures 25% slower than NVIDIA's runtime for the same work

- **Cause (VERIFIED 2026-09-13):** two timing contexts, not two costs. Interleaved in one loop, the
  executor is 0.17 ms faster (`methodology.md` §7).
- **Fix:** time the two alternately, repeat by repeat, in one process.

## B11 — At 3X or 4X the tester sees "bubbling", frames merging, while delivery is exact

- **Cause (VERIFIED 2026-09-13, S6-022):** the 310.1 model's content at phases 1/3 and 2/3, faithfully
  executed. Neither the executor, the `more` phase nor the present path is at fault.
- **How it was found (`methodology.md` §11):**
  - A reversed `time` was killed offline: the 1/3 frame is nearer the previous real frame on all three
    moving frames.
  - The content control (both slots at 0.5) removed the artifact.
  - The in-game 1/3 frames equalled the offline executor's, 0 px different.
- **Fix:** none in the pipeline; ship 2X by default. Revisit only with ground-truth error of the model
  away from 0.5, measured on a 3x-rate capture.
- **Verify:** `DlssgMultiFrameHalf=1` removes the artifact at unchanged delivery.

## B12 — Multi-frame RATIO falls between 2 and N; acquires run short or time out

- **Cause:** each generated frame holds its own swapchain image beside the real one and a spare. With one
  spare, the extra acquire timed out ~1 in 350 frames at 2X on 3 images (VERIFIED 2026-08-10, FSR era);
  the N-frame generalisation is REASONED (S6-023).
- **Fix:**
  - Set `dxgi.numBackBuffers >= N + 2` (generated-image room = images - 3, which keeps two spares).
  - Acquire only what fits, and record only what was acquired.
  - Log at swapchain creation whether N fits, or a WARNING naming the value to set.
- **Verify:** `v2 multi-frame: short of images 0, repeated 0` and RATIO N.00x (S6-021: 2.99-3.00x on 8 images).

## B13 — A thin text line at the top left of every generated frame

- **Symptom:** `NVIDIA DLSSG v310.1.0 CL 35398403 - endpoint - Release - DD v616.64 - VK - Warp: Off -
  Output 3440x1440 - MVec 1720x720 - 2x - Hudless: Yes - UIAlpha: No`, 12 px tall, rows 8-20.
- **Cause (VERIFIED 2026-09-13, S6-019):** the release 310.1 snippet draws it with `cuda_font_kernel`
  (22 launches per evaluate, absent from the published graph) into `OutputInterp` AND `OutputReal`.
  Presenting the snippet's generated frame put it on screen for four builds, and nobody noticed.
- **It also breaks naive bit-exact checks:** mask the band by ROWS. The text in `OutputInterp` is not
  pixel-identical to the text in `OutputReal`, so a mask built from `OutputReal` missed 17-226 edge pixels.
- **Fix:** present the graph executor's frame, which draws no banner.
- **Verify:** a snippet replay against an executor export differs by `15912 px, rows (8, 20)` and nothing else.

## B14 — HDR sessions keep using the old interpolator; DLSS-G never evaluates an HDR frame

- **Symptom:** the tester sees FSR's overlay warping in HDR only. The log shows `handed to FSR 218,
  declined feature-size 218 ... feature 3440x1440 fmt 37 ... hdr evaluates 0`.
- **Cause (VERIFIED 2026-09-14, S6-025):** Origins' swapchain always starts SDR (fmt 37) and enters HDR
  (fmt 97) ~8 s later. The feature and executor were created in the first format and never recreated,
  so every HDR present was declined. The decline line printed the MODEL format (64) as the present's,
  which misled.
- **How it was found:** the shim log's swapchain timestamps, and the tester's eye (overlay warping means FSR).
- **Fix (`hdr.md` §3):**
  - Keep one executor output set per format, and swap sets on a switch, starting from a reset.
  - The snippet serves only its own feature's format; anything else is a duplicate.
  - Log the present format and the model format separately.
- **Verify:** `DLSS-G's format switches 37 -> 64 ... starts from a reset`, then `hdr evaluates ~600,
  handed to FSR 0`. S6-027 exercised four switches in both directions.

## B15 — The game freezes in its first seconds after the old interpolator's DLL is removed

- **Cause (VERIFIED by reading, 2026-09-14; the freeze was prevented, not observed):** retiring FSR
  re-arms `fsr3-fg-modding` F3. That skill's F3 and `references/dxvk-integration.md` §2 hold the
  mechanism: FG mode hides DXVK's present-wait, present-id and swapchain-maintenance
  extensions, or DXVK waits on present fences the present path drops. F3's fix keyed FG mode on the FSR
  DLL's presence beside the shim. So removing that DLL, even after nothing loads it, turns FG mode off,
  and the v2 path still presents with `pNext: (none)`.
- **How it was found:** grepping every component for the DLL's name before removing it (`methodology.md` §9).
- **Fix:** the add-on file beside the shim triggers FG mode too; the log names the trigger.
- **Verify:** `device-extension enumeration filter engaged (FG mode auto-detected from
  ACOrigins-DLSS-FG.addon64)` with the DLL absent (S6-028 run).

## B16 — OPEN: Vulkan presents stop for ~7 s after an HDR or display settings change, then recover

- **Symptom (2026-09-14, S6-027):** `*** WATCHDOG: no Vulkan present progress for 5062 ms ... our Vulkan
  present RETURNED`, while D3D11 presents continue at 60 fps. No `vkQueuePresentKHR` reaches the shim for
  6.8 s, then the stack recovers through `VK_ERROR_OUT_OF_DATE_KHR` and two swapchain rebuilds.
- **Cause:** HYPOTHESIS, uninstrumented: DXVK skipping presents while the window or display mode changes.
  It did not recur across the next run's HDR switch, and no earlier run changed display settings mid-session.
- **Not reproduced at that size, 2026-09-18 (S6-032):** a session with an in-game SDR->HDR toggle and
  an HDR->SDR toggle back stalled the display ONCE per switch - `displayed real->real` maxima of 498 ms
  and 577 ms, with `TIMEOUTS 1` in each of those two windows and 0 in every steady one. No watchdog line
  at all. So half a second is what tearing the interpolation ring down and rebuilding it costs, and the
  7 s case is something else - most likely the DISPLAY SETTINGS change S6-027 made, not the format switch.
- **Next:** if it recurs without a settings change, instrument DXVK's present-skip reason first. Reproduce
  it by changing display settings mid-session, not by toggling the game's HDR.

## B17 — OPEN: generated frames measure 3-7% darker than the presented frame in captures

- **Symptom:** mean luminance, generated / presented, on F8 exports: 0.951-0.969 in HDR (1.0002 on a
  reset frame), 0.926-0.955 in SDR (S6-022 2X capture).
- **Known (VERIFIED 2026-09-14):** not the HDR passes (decoded `OutputReal` vs present 1.0002; identical
  frames offline differ by under 0.1% between SDR and HDR10) and not HDR-specific. The tester sees no
  brightness flicker. Cause not investigated.

## B18 — DLSS-G gets ~32% slower after the render size changed (a menu or DLAA frame at output size)

- **Cause (VERIFIED 2026-09-11, Stage D6b):** one feature used across a render-size switch stays correct
  but slower: 3.44 ms fresh against 4.55 ms after the switch (reset frames 0.49 against 0.78 ms).
- **Fix:** evaluate only upscaled frames; count native-size frames as declined and present a duplicate.
- **Verify:** `declined native N` only in menus and loading.

## B19 — A dispatch recorder reports zero parameter bytes

- **Cause (VERIFIED 2026-09-12, G1):** `VkCuLaunchInfoNVX.extraCount` counts the CUDA `extra` descriptor,
  not its slots. `pExtras[0]` is `0x1` = `CU_LAUNCH_PARAM_BUFFER_POINTER`, and the array is
  `{BUFFER_POINTER, blob, BUFFER_SIZE, &size, END}`.
- **How it was found:** cross-checking recorded blob sizes against the graph's declared sizes.
- **Fix:** walk the array to `END` and take the length from the `BUFFER_SIZE` slot.
- **Verify:** every blob's size equals the graph's (88/88).

## B20 — A graph weight tensor fails its SHA-256 (for example `dl2.weight.01`)

- **Cause (VERIFIED 2026-09-12, G3d):** 26 of the 67 tensors are shorter in the snippet than the buffer
  they fill. The manifest's `bytes` is the buffer size, `source_bytes` the data, `zero_padding` the rest.
- **Fix:** read `source_bytes` at `source_file_offset`, then zero-fill.
- **Verify:** 67/67 tensors hash-verified. Without the hash, 26 subtly wrong tensors would have rendered a
  plausible wrong picture.

## B21 — A GPU-versus-CPU HDR decode test "fails" on a handful of very bright channels

- **Symptom:** 12 channels per path outside tolerance at ~65 scRGB (~5,200 nits).
- **Cause (VERIFIED 2026-09-14, H3):** the oracle. Half-float steps are 0.0625 at 64, and the tolerance
  allowed less than 1.5 steps.
- **Fix:** a tolerance of two half steps plus float32 precision of the largest term.
- **Verify:** 0 of 14,860,800 channels outside on both paths.

## B22 — DLSS-G 310.9.16 refuses the create on Ampere + Vulkan with `0xBAD00002`

- **Symptom:** with upstream 0.4.0 installed, capability reads `FrameGeneration.Available=1`, then
  `NGX_VK_CREATE_DLSSG -> PlatformError (0xBAD00002)` in ~2 ms. No fault (contrast B1). NGX's own log:
  `NGXCubinVulkan::CreateKernel: vkCreateCuModuleNVX() for Kernel_BlendCandidatesFused failed -3`.
- **Cause (VERIFIED 2026-10-16, harness):** 310.9.16's image kernels are sm_89 cubins and sm_89 / sm_120
  PTX; upstream substitutes them only through its NvAPI (D3D12) hooks. Its frame-generation route does not
  cover Vulkan.
- **How it was found:** the harness with `-TraceVulkan` and NGX's log routed to the harness log.
- **Fix:** the kernel-pack bridge (`ampere-sm86.md`, 0.4.0 item 3): substitute the pack's stock sm_86
  cubin for every blob the manifest names, keyed by the blob's SHA-256 and size.
- **Verify:** create `Success` in ~36 ms, `substitutions 26, passthrough 108`; generated centroids at the
  expected midpoints.

## B23 — FG "works" at 100% (DLAA) but motion is not smoother

- **Symptom:** the fps counter doubles with Frame Generation on; the player feels no extra smoothness.
  The log: `declined native` climbing, no `the feature serves render size …` at the display size.
- **Cause (VERIFIED from logs 2026-10-16, S6-033):** the adapter declined every native-size frame since
  E1 (B18: a feature reused across a size switch is ~30% slower) and showed it twice. A DLAA player
  therefore got duplicates only, and the doubled present count looked like FG.
- **How it was found:** reading the session's interval lines against the player's resolution setting
  (100%) instead of the switch state.
- **Fix (S6-034, HYPOTHESIS in game):** on 310.9.16 one feature serves one render size; a different size
  is declined until it has held for 120 unbroken presents, then the feature is re-created for it. Native
  size costs what upscaled costs offline. 310.1 keeps declining (B3 forbids re-creating it).
- **Verify:** `the feature serves render size 3440x1440 (native - DLAA)`; `GENERATED FRAME BY: dlssg N`
  at 100%. Lesson: a "doubled fps" is a present count, not proof of generated frames — read `dlssg N`.

## B24 — FG never runs on DXVK ZenNV / WinNV: the native DXGI presenter has no VkSwapchain

- **Symptom:** Frame Generation ticked, DLSS works, but no `v2: riding real swapchain`, no DLSS-G create,
  no generated frame. `dxvk.conf` has `dxvk.windowsPresentation = dxgi` — or no such line, because
  `auto` resolves to `dxgi` on an NVIDIA adapter.
- **Cause (VERIFIED 2026-11-08, from the source and the logs):** the present path rides
  `vkQueuePresentKHR`/acquire through the vulkan-1 shim. WinNV's native presenter (`dlss-modding`
  `dxvk-vulkan.md` §12) presents through its own DXGI swapchain and creates no VkSwapchainKHR.
- **Fix:** either `windowsPresentation = vulkan` (the old path, with the driver's present method deciding
  HDR/VRR), or port the present path to WinNV's frame-generation provider ABI (`live-integration.md`
  §11). The worked example (S6-036) detects the native presenter (`IDXGISwapChainWinNV` on the swapchain),
  turns FG off for the session, skips the hudless and the packet copies, and offers the switch in the overlay.
  The `vulkan` way loses HDR on present method Auto in a borderless window (`dlss-modding` dxvk-vulkan.md §9;
  run 34), so the port is THE fix: built in S6-038 (`live-integration.md` §11), not yet run.
- **Verify:** `swapchain: presented by DXVK ZenNV's NATIVE DXGI presenter` and a greyed FG control; with
  `vulkan`, `v2: riding real swapchain … (4 images …)`; S6-038: `fg-native: frame generation REGISTERED`.

## B25 — DXVK 3.x under a present-doubling path: four things that break before anything is seen

- **Status: prevented, not observed** (S6-035, 2026-11-08, read in ZenNV 3.1.1's source; the run that
  would show them crashed earlier on `dlss-modding` B39).
- **1. The renamed present extensions.** FG mode hid `VK_KHR_present_wait`, `VK_KHR_present_id` and
  `VK_EXT_swapchain_maintenance1` so DXVK would not attach present IDs/fences the doubled presents never
  carry (the first bring-up deadlocked in `vkWaitForFences` after image-count presents). DXVK 3.1 drives
  `VK_KHR_swapchain_maintenance1`, `VK_KHR_present_id2` and `VK_KHR_present_wait2` instead, and a 3.1
  device on the old list enabled all three. All are optional in 3.1; without a present ID DXVK also turns
  `VK_NV_low_latency2` off itself.
- **2. The image count.** `dxgi.numBackBuffers` no longer exists; 3.1 asks for the surface minimum + 1 = 3.
  Present doubling needs two spares (ACQ-TIMEOUT ~1 in 350 at 3): raise `minImageCount` to 4 in the
  shim's `vkCreateSwapchainKHR`, with the same revert-and-retry as every other override.
- **3. Every `GetVulkanImageInfo` under ReShade** — `dlss-modding` B39; the hudless producer is the first caller.
- **4. The descriptor heap** (added S6-037): DXVK ≥ 3.0 binds `VK_EXT_descriptor_heap` on NVIDIA ≥ 595.84, and
  CUDA work in your own command buffer then indexes DXVK's heap — `dlss-modding` B41, OBSERVED for DLSS SR (black
  offline, a GPU fault in game). The DLSS-G create, the per-present evaluate and the graph executor's
  `vkCmdCuLaunchKernelNVX` are the same class: bind one empty legacy descriptor set before them (ACO DXVK
  `dlssg_live_vk.cpp`, `src/vk_driver_descriptor_heap.h`). Prevented, not observed for DLSS-G.
- **Verify:** shim `minImageCount: DXVK asked for 3 -> RAISED TO 4`, no `<<STRIPPED-EXT>>` line,
  `v2: riding real swapchain … (4 images …)`.

## B26 — FG on WinNV's native presenter halves the real frame rate: the interval fed back its own pacing

- **Symptom:** WinNV's bridge registered, nearly every callback generates (`generated` ≈ `callbacks`, WinNV
  `failures 0`), yet the displayed rate barely rises: the game's own frame time doubles with FG on (ACO
  S6-038: 13.9-15.1 ms off, 28-30 ms on) "with and without framerate limit".
- **Cause (from the log, 2026-11-08):** `realFrameIntervalUs` was an average of Present-to-Present on the
  game's thread. WinNV shows each group over that interval and the game's Present waits for room, so with
  FG on no sample can be shorter than the interval given: the estimate is neutral to its own error and
  each hitch (a 191 ms re-create, the SDR→HDR switch) ratchets it (16.7 → 45.6 ms). WinNV's
  `FRAME-GENERATION.md` says not to feed its waits back; the FSR-era S5-001 was the same loop.
- **Fix:** an estimate that CONTRACTS when it is too slow: 95% of each sample (while throttled the game is
  held to exactly the interval, so it shrinks ~0.75% per frame until the game runs free, then settles at
  95% of the true cadence) and one sample may raise it by at most 50%. A limiter that waits in the
  before-present event (FrameLimiter) is inside the samples, so a cap is followed. ACO DXVK S6-039
  `src/fg_native.cpp`. HYPOTHESIS until run 36.
- **Verify:** the `fg-native: interval` line - given ≈ 0.95 × measured, the game's Present call short
  against the frame; the game's frame time with FG on ≈ with it off.

## B27 — Preset C (FG Lite) selected, no fps change: the proxy pins its own ini's preset

- **Symptom:** the mod's preset C (`DLSSG.LiteCandidateBlendingEnabled=1` at create) used to cut DLSS-G's cost by
  ~38%; after an upstream update it changes nothing ("enabling preset C doesn't provide me with a performance boost
  which wasn't the case previously"). Creates succeed, the log says preset C.
- **Cause (VERIFIED 2026-11-13, harness, ACO DXVK S6-069):** dlssg_for_sm86 **0.4.1** pins `dlssg_sm86.ini [DLSSG]
  Preset` (A/B/C) on every feature, over the game's `DLSSG.*` preset parameters and the driver preset `0x10E41DF1`,
  and removed 0.4.0's `Auto` (the value that let them through; its INSTALL.en.md, C102, 2026-10-22). It reads the file
  once, at process start. The installed file said `Preset=A`.
- **How it was found:** the package's own docs, then the harness with the parameter and the file crossed (proxy041,
  S6-007 clip, 3440x1440, GPU ms per generated frame, minima): file A + parameter C 3.25; file C + parameter C 2.09;
  file A + parameter A 3.25; file C + parameter A 2.09. The file alone decides.
- **Fix:** the mod writes the player's choice into the proxy's file (one value, byte-preserving: upstream's UTF-8 with
  Chinese comments, never WritePrivateProfileString; sibling + rename) and says it applies at the next launch; what
  runs this session = the file's value read before the mod first writes it, and the create parameter and any
  "preset changed -> re-create" logic follow THAT (a pin makes a live re-create pointless). `Auto` / no file: keep the
  parameter path. ACO DXVK `src/config.cpp` (`sync_proxy_preset`), offline test `tools/proxy-preset-test`.
- **Verify:** harness numbers above; in game, C after a restart lowers the frame time where the frame is GPU-paced.
- **Generalises:** after installing a new upstream, re-time every create-time switch the mod sets - the proxy's ini
  may now override it, silently.

## B28 — Screen edges warp ("blurred, swirled") and background smears around characters on camera turns
- **Symptom:** with FG on, fast turns leave a blurred, swirling band along the screen borders and a smear where
  background is revealed beside the character; worse the faster the turn. Native-looking otherwise.
- **Cause (VERIFIED offline 2026-11-18, ACO DXVK S6-081, DECISIONS §82):** the motion vectors reached DLSS-G at
  1/render-size of their length. NGX's direct DLSS-G reads `mvecScale` as "stored vector -> RENDER PIXELS" (its kernel
  divides it by the render size), like DLSS SR's `InMVScale`; the mod passed the normalised scale Streamline documents
  (-1 for raw UV, 1/size for pixels). With vectors ~0 it interpolated from colour alone, which fails near the borders
  and in disocclusions. **Fix:** `mvecScale = -render size` for current-minus-previous UV (x1 for pixel vectors):
  pan 2 deg 11.54 -> 1.90, fast pan 29.8 -> 4.4 (x1000 luma). The optimum is sharp at exactly the render size (half or
  1.5x: 7-12), so a sweep finds it. Depth, the clip<->prevClip matrices and the hudless are used too and were right
  (DECISIONS §83, `ngx-dlssg-contract.md` "What 310.9.16 reads").
- **Why it hid for two months:** zero, negated and doubled vectors all "changed nothing" - true of vectors scaled to
  ~0 as well. A poison arm cannot tell "ignored" from "scaled away"; a SCALE SWEEP over decades can. And the depth
  and camera arms ran on a pure camera pan, where neither can act (no parallax): poison an input on content where
  it matters.
- **Found by:** a ground-truth FG harness - render 4 real frames plus the TRUE half-way frames, write them in the live
  packet's formats (camera through the mod's own converter), replay through the game's runtime + proxy, score against
  the truth - then a poison arm on every input. Every "identical" result needs one (the earlier "raw R16G16 motion is
  bit-identical to pixels/size" check was this finding in disguise).
- **Fix (ACO DXVK S6-073, `src/shaders/fg_assist.comp`, `src/dlssg_assist_vk.h`):** after DLSS-G, rebuild each pixel
  from the two real HUDLESS frames along the game's vectors (cur(x - d/2), prev(x + d/2), on-screen only), keep it
  only where the two candidates agree (luma within 6..16 codes) and the motion is non-trivial (|d/2| >= 8 px for full
  weight), and leave HUD pixels (back buffer != hudless in either frame) as DLSS-G made them. Offline: whole-frame error
  3-4x lower on pans, orbits and strafes, near-character background ~40% lower, HUD unchanged, ~0.15 ms per frame at
  3440x1440. Keep a copy of the previous frame's model colour and hudless; skip across gaps, resets, format changes.
- **Verify:** a live overlay toggle while turning; the interval line counts assisted frames.

## B29 — Preset C (FG Lite) shows a double image on every turn
- **Cause (VERIFIED offline 2026-11-17, same stack as B28):** the vectors arrived at 1/1720 of their length (B28's
  scale bug), and C then blended along that near-zero motion: its generated frame was the 50/50 blend of the two
  real frames to 0.23 of a level, at every pan speed tried, with the proxy's optimized kernels on or off.
- **Fix (VERIFIED offline 2026-11-21, ACO DXVK S6-096, DECISIONS §96):** the B28 scale fix (`mvecScale = -render
  size`) fixes C too. C skips the DL2 network for `Kernel_BlendCandidatesFGLite`, and its candidates follow the
  motion once the motion is right. On 9 ground-truth clips (x1000 luma, HUD lock on), C matches A within 2% on 8
  (pan 4 4.37 vs 4.40, orbit 4 3.90 vs 3.91, thin poles 3.04 vs 3.07) and is 4% worse on water + smoke. It is
  weaker only right beside a moving character (4-16 px band 13.1 vs 7.4) and on moving objects in water + smoke.
  It costs 2.09 vs 3.25 ms per generated frame on an RTX 3090 at 3440x1440. The motion assist now HURTS C, as it
  does A (thin poles 3.04 -> 5.18). Ship C without the assist; the tester saw no difference from A.
- **Why online benchmarks show the presets at almost the same fps:** on the 3090 the network C skips is ~1.2 ms of
  every generated frame through the sm86 port. HYPOTHESIS: on the RTX 40/50 cards most benchmarks use, it is a
  much smaller share of the frame.

## B30 — The HUD warps for a moment after frame generation is switched back on (or after any reset)
- **Symptom:** HUD text (quest text, prompts) is dragged along with the scene on a camera turn right after FG is
  re-enabled, a loading screen or a cut, then settles. Easy to blame the toggle's plumbing.
- **Cause (VERIFIED offline 2026-11-17, DLSS-G 310.9.16 + dlssg_for_sm86 0.4.1, ACO DXVK S6-074):** nothing in the
  toggle itself: the hudless pairs by frame id, the gap reset fires, and DLSS-G outputs the real frame exactly on the
  reset frame. This runtime ignores the hudless (black, HUD-included, at the reset or for every frame: HUD within 0.1
  x1000) and learns that the HUD is static from the colour images, again after every reset: on a 4 deg/frame pan the
  quest text scored 48 / 63 / 42 on the first generated frames after the re-enable vs 0.2-0.5 settled (HDR10 134-240).
- **Found by:** a ground-truth replay with a mid-clip "FG off" (time gap + reset), an overlay at re-enable, wrong
  hudless arms, and per-HUD-element scoring per frame (`D:\Claude-data\fg-gt\tools\fgtoggle.ps1`, `fgscore2.py`).
- **Fix:** HUD LOCK in a post pass over DLSS-G's frame: where a pixel is HUD (back buffer != hudless) in BOTH real
  frames, fit one unchanged layer, (B_cur - B_prev) = k (H_cur - H_prev) with k = 1 - alpha, reject a residual above ~6
  codes (animated HUD stays DLSS-G's), and write B_cur + k (bg - H_cur) with bg = the hudless background moved along the
  game's motion. Opaque HUD becomes the real frame's exactly. Harness: quest text 0.00, whole HUD halved at every speed,
  moving HUD (scrolling compass, world markers) unchanged. `src/shaders/fg_assist.comp`, DECISIONS §72.
- **Verify:** the overlay toggle while turning just after re-enabling FG.

## B31 — Frame generation costs 3+ ms per generated frame (and DLSS-G ignores the motion data anyway)
- **Symptom:** FG at 2X takes a large share of a GPU-bound frame (DLSS-G 310.9.16 preset A 3.26 ms, C ~2.1 ms per
  generated frame at 3440x1440 on an RTX 3090). (Until S6-081 its vectors arrived scaled to ~0, B28.)
- **Finding (VERIFIED offline 2026-11-17, ACO DXVK S6-075, ground-truth harness):** preset C measured as a plain 50/50
  blend (B29; true only while the vectors were mis-scaled), so the frame can be built without DLSS-G. A forward-projected generator - each current pixel splatted to
  mid-time along its own vector with an atomicMax depth test, holes filled from the farthest neighbour's motion, both
  hudless frames fetched along that motion, each frame's depth deciding which one sees the surface, Catmull-Rom fetches,
  HUD lock (B30) - beat DLSS-G A + assist on every clip (orbit 1.85 vs 3.03, fast pan 4.27 vs 7.32, x1000 luma) at
  0.375 ms per generated frame. A GATHERED motion (the vector the current frame has at x) fails wherever something
  moved across x - a near object under parallax came out half background; forward projection is the step that matters.
- **An older DLSS-G is no way out (VERIFIED offline 2026-11-18, DECISIONS §81):** 310.1 through the legacy 0.1.0
  proxy scores within 0.05 of 310.9.16 on 9 ground-truth clips, raw and assisted, and ignores the vectors too
  (x0 / x1 / x2 identical). Don't port an old runtime for quality.
- **Weak spot (measured):** content the game moves without vectors (zeroed-vector region: 14.7 vs DLSS-G ~4) - it is
  blended; HUD that animates in place cannot move (shown from the current frame).
- **Fix / use:** ship it beside DLSS-G as a live choice. Named **Vector** since S6-076 ("Own" in S6-075):
  `src/shaders/fg_vector.comp`, `src/fg_vector_vk.h`, `[FrameGeneration] Generator = DLSSG | Vector`, DECISIONS §73, §75.
- **S6-077, the generator rebuilt (VERIFIED offline 2026-11-18, 13 ground-truth clips, DECISIONS §76).** Each step
  scored alone on the harness. Luma error x1000, S6-076 -> S6-077:
  - **The camera's exact halfway pose** was the biggest single gain: fast pan 4.27 -> 2.16, fast orbit 3.80 -> 1.86.
    - Screen-space halving is wrong under perspective: up to ~4 px at the edges of a 21:9 view turning 4 deg/frame.
    - The halfway pose comes from clipToPrevClip: T = P^-1 C P is rigid; take the half rotation (quaternion
      halfway to identity) and t_h = (R_h + I)^-1 t. Self-check: c2m^2 = clipToPrevClip to 1e-7.
    - Object motion is halved linearly on top: (c - mv) - camera-only previous position.
  - **Uncovered background found IN the previous frame** gave thin poles 2.85 -> 2.32 and silhouettes 12 -> 5.5.
    - It uses fixed-point iteration on the previous depth, with static surfaces and the camera alone:
      mid = c2m * c2p^-1 * prev.
    - The old fill took the farthest neighbour's motion, which showed sky through a pillar a near pole had just
      uncovered.
    - A wider neighbour search measured no better, because the holes are wider than any window.
  - **A per-pixel candidate search** (the splat's distinct surfaces, refined by one fixed-point step through a
    render-res displacement image, nearest match wins) plus a **clean-edge test** (a frame's sample counts only
    with no nearer surface in its 2x2 texels): this removed a dark seam beside silhouettes (anti-aliased edge colour
    on a "visible" sample).
  - **Rejected, measured:**
    - Preferring the current frame where both agree: worse.
    - Running the search only at edges: faster, but it lost the refinement inside surfaces.
    - **The quadratic (uniform-acceleration) camera**: accelerating pan 4.69 -> 1.94, but 15% frame-time jitter
      made it 1.26 -> 3.67. A game's dt jitter reads as acceleration, so it stays off.
  - Cost about 1.5x S6-076 (all under GPU load). The search was 2 ms run naively; a displacement image, one step
    and merged duplicates brought it to +0.5 ms.
- **S6-082 (VERIFIED offline 2026-11-18, DECISIONS §84): cost.** Time each pass with timestamps inside the pass's own
  Record and read the driver's register counts (VK_KHR_pipeline_executable_properties) before guessing. On a 3090 at
  3440x1440 the generation pass was 70% of 1.23 ms and spread over many features; the two wins: (1) skip the per-pixel
  surface search where the mid-time 3x3 neighbourhood is one surface, decided once per render texel in shared memory
  (GEN -28%, scores unchanged); (2) a per-tile pass whose gate uses 16 of 64 threads wastes the launch - batch four
  tiles per workgroup (gate 0.12 -> 0.04 ms), and a block search on a regular grid touches far fewer distinct
  positions than candidates x samples (243 x 16 -> 3 x 20 x 20): fetch them once into shared memory. Vector ~0.9 ms.
- **S6-083 (VERIFIED offline 2026-11-19, DECISIONS §85): real frames and curved motion.** Four consecutive captured
  game frames make a ground truth: interpolate K -> K+2 with motion and camera composed over both steps, score against
  K+1. Give the generator the TRUE in-between camera - real camera speed is uneven over two steps and an exact
  halfway pose then loses to linear halving by luck (17.4 vs 12.1; with the true camera 9.8). Real frames exposed what
  synthetic clips did not: a per-tile image flow drawing 8x8 squares on an animated character, and a per-pixel flow
  that wins on synthetic no-vector content (5.44 -> 3.45) but fires on skin. Objects: per-pixel uniform acceleration
  from the previous frame's vectors at the previous position (+ (obj - obj_prev) / 8), last frame's motion scaled by
  the frame-step ratio the camera gives (else uneven frame times read as acceleration): swinging character 116 -> 47.
- **S6-080 (VERIFIED offline 2026-11-18, DECISIONS §80): HUD that moves** (a compass scrolling with the yaw,
  world-anchored markers), rebuilt halfway along its own motion from the back buffer and the hudless.
  - **What moved:** HUD pixels S6-074's one-layer lock cannot hold in place. Never a luma-change test: translucent
    static text over a moving scene reads as change, and repeating glyphs then match (quest text 0 -> 82).
  - **Match on the lock's own residual**, every pixel of the tile including static HUD, residual within tolerance
    = 0. Colours and the HUD layer (back buffer - hudless) both carry the scene under a translucent band and
    follow the scene's motion; moved pixels alone let a tick's single column slide along its width.
  - **Periodic HUD** (ticks 80 px apart): an L1 penalty on |d| from ZERO, not from the nearer seed (the scene's
    motion pulls it to the alias). 8-bit rounding of a translucent band outweighed the penalty until the tolerance
    dead zone.
  - **Reject trivial matches:** where HUD just left, any small shift matches; require the match to fail 4 px off it.
  - **Aperture:** a marker's straight edges match anywhere along them; let the 3x3 tiles' motions compete per pixel
    in the generator, on the pair's one-layer fit.
  - **Results:** dynamic compass 42 -> 2.5 / 43 -> 4.3 (DLSS-G 22 / 24), marker 160 -> 8-14; +0.11 ms after the
    search was spread over all 64 threads (single-thread 128-fetch chains cost +0.42 ms).
- **S6-079 (VERIFIED offline 2026-11-18, DECISIONS §79): content without motion vectors** (water, smoke, fire,
  moving shadows).
  - **Detect** per 8x8 tile whether the game's motion explains it (current vs previous along each sample's own
    vector). Only there, **search** the image displacement with one 64-thread workgroup per tile, seeded with the
    game's motion, zero, and the camera's own motion at that depth (that last seed made the zeroed-vector case
    work: 14.7 -> 5.5).
  - **Use** the flow only where both frames see the surface and it explains the tile 40% better, weighted per pixel
    by a 5-tap residual.
  - **Results:** water 3.09 -> 2.45 (DLSS-G 2.36); mover silhouettes -30-50%.
  - **One thread per tile was latency-bound** (+1.9 ms); the parallel version is ~3x cheaper.
  - **The RTX 3090's OFA through VK_NV_optical_flow:** 4x4 grid FAST 1.09 ms at 1720x720, plus latency;
    1x1 MEDIUM gave DEVICE_LOST. Not worth a shim-added queue on DXVK's device.
- **S6-078 (VERIFIED offline 2026-11-18, DECISIONS §77), from the residuals:**
  - **Background hidden in BOTH real frames.** A far wall sweeping 59 px a frame behind two near poles is
    occluded in each real frame by a different pole.
    - The fallback copied the current frame at x, which is the occluder, so a ghost copy of it appeared.
    - Continue the farthest nearby surface instead (anything at least 3% farther than the occluder):
      thin poles 2.31 -> 2.15, p99 189 -> 127.
    - Diagnose with the raw clip values (depth, motion at the band), not the picture.
  - **Camera acceleration, GATED.** Apply only the part of this frame's acceleration that the previous frame's
    agrees with: a1 * clamp(a0.a1 / a1.a1, 0, 1). Frame-time jitter flips its sign, a real one does not.
    - Accelerating pan 4.68 -> 1.93.
    - Cost: +0.08 to +0.13 at +-5% frame times, and +0.3 to +0.46 at +-15% (ungated: +2.4).
  - **Measured no:** a sharpness-weighted blend (the blur is the kernel's, not the phase's); a sharper cubic
    (crisper, not lower error); edge photo-consistency (gives foreground pixels to the background).

