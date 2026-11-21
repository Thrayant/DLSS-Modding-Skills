# Live integration: from a verified feature to DLSS-G on screen

Distilled from the worked example's Stages D, E1, E2 and E2b (S6-015 to S6-017, 2026-09-11/12), the FSR
retirement (S6-027/S6-028, 2026-09-14) and the removal of its code (S6-031, 2026-09-17). The present
path is `fsr3-fg-modding`'s architecture B (the "v2" path) and is not re-derived here; this file is what
changes around it. Project records: `docs/DLSSG-STAGE-D.md`, `DLSSG-STAGE-E.md`, `DLSSG-STAGE-E2.md`,
`DLSSG-HDR.md` §H6, `FSR-REMOVAL-S6-031.md`.

## Digest

- §1 the offline answers to settle before any live evaluate; §2 threads and locks; §3 the create.
- §4 one evaluate; §5 resets, records and the validity flag; §6 putting the frame on screen.
- §7 stopping the old interpolator's work; §8 retiring its runtime and its files; §9 removing its
  code, and the three couplings the present path cannot lose.
- §10 (2026-10-16): moving to a newer runtime — detection, re-creating the feature, preset C, and the
  player's DLSS / FG switches.
- **§11 (newest, 2026-11-08): DLSS-G on DXVK ZenNV / WinNV — the two presenters, what the Vulkan path
  needs on DXVK 3.x, and the port to WinNV's frame-generation provider ABI. HYPOTHESIS; not run.**

## §1. Settle these offline first — VERIFIED 2026-09-11 (harness, 310.1 + SM86 bridge, Stage D)

| question | answer measured |
|---|---|
| determinism | a repeat run is bit-identical on every frame, both outputs |
| the game's own format (R8G8B8A8) | creates, evaluates, bit-identical to B8G8R8A8 |
| `OutputDisableInterpolation` | never written: a sentinel survives on reset, normal and `notRenderingGameFrames=1` frames |
| create / release cycles | SR and DLSS-G coexist; memory is not returned on release (`bug-catalog.md` B3) |
| depth form | the MV decode's infinite reversed depth (`0.1/viewZ`) with an infinite projection (`p22 = 0, p23 = near`) evaluates; generated frames 83-88% bit-equal to the finite form, PSNR 52.8-59.1 dB. Infinite chosen; no ground truth decides which is closer |
| motion form | raw R16G16 UV (current minus previous) with `mvecScale {-1,-1}` is bit-identical to pixel vectors with `1/size` |
| jitter | clip, pixels and zero give bit-identical output: 310.1 ignores `jitterOffset` here |
| hudless as its own image | bit-identical |
| one feature across a render-size switch | correct, but 32% slower afterwards (B18) |

## §2. Threads and locks — VERIFIED 2026-09-12

- SR evaluates on the render thread; DLSS-G evaluates on DXVK's present thread. One mutex wraps EVERY NGX
  call from the add-on; nothing proves NGX's global state is thread-safe across features.
- Lock order: `[DXVK queue lock, SR create/release only] → live-module mutex → NGX mutex`. The NGX mutex is
  never held while taking another lock or waiting on a fence.
- The v2 present path does NOT run inside DXVK's queue lock, and taking `LockSubmissionQueue` there
  self-deadlocked during FSR bring-up. The live module never takes DXVK's queue lock, not even for its
  create on that thread.
- DLSS-G records into the SAME command buffer as the present path's own work. One command buffer keeps
  each present's binary semaphores at exactly one waiter.

## §3. The create — VERIFIED 2026-09-11/12

- `NGX_VK_CREATE_DLSSG`'s Vulkan helper passes width, height and back-buffer format only. Unlike the D3D
  helper, it never passes `RenderWidth`, `InternalWidth` or `DynamicResolution`: the render size comes
  per evaluate from the depth and motion subrects.
- **Setup:** a fresh parameter block, and the module's own command pool, command buffer and fence on the
  present thread, submitted on DXVK's queue with the fence waited at most 2 s.
- **Failure:** an SEH guard around the create. A fault latches, and NGX shutdown is skipped at exit (B2).
- **Lifetime:** one feature per back-buffer size and format, never released before shutdown (B3). Create
  took 15.8 ms in the harness and 21-22 ms in game.
- The first evaluate stalls once, for ~116 ms (B4).

## §4. One evaluate — VERIFIED 2026-09-12 (S6-015, E1)

| input | source on the worked example | form and layout |
|---|---|---|
| depth | the packet's private `R32_SFLOAT` (`frame-association.md` §4) | raw `0.1/viewZ`; camera converted in infinite mode |
| motion | the packet's private `R16G16_SFLOAT` | raw decode UV, `mvecScale {-1,-1}` |
| back buffer | the present path's private copy of the swapchain image | `SHADER_READ_ONLY_OPTIMAL` at the call → `GENERAL` for the evaluate → restored |
| hudless | the slot published for the packet's frame | the layout DXVK REPORTS → `GENERAL` → restored |
| outputs | private images with storage, sampled and transfer usage | `GENERAL` |
| validity | a 256-byte device buffer | zeroed before each evaluate |

- Transition from what `GetVulkanImageInfo` reports, never from a prediction: the hudless scratch was
  expected in `GENERAL` and DXVK reported `SHADER_READ_ONLY_OPTIMAL` (5).
- Image views are created per evaluate and destroyed at settlement, so there is no cache to invalidate
  when the present path rebuilds its images.
- Layout-restoring barriers are recorded even after a failure, so other consumers' layouts hold.
- Evaluate only upscaled frames; native-size frames are declined and counted (B18).
- **Measured:** 3,187 evaluates, 0 failed, 0 faults. GPU median 3.03-3.13 ms; frame time unchanged at the
  60 fps cap; ~0.35 ms of present-thread CPU per evaluate. An offline replay of the live bytes matched
  100.0000% (`methodology.md` §4).

## §5. Resets, records and the validity flag — VERIFIED 2026-09-12

- **Reset rule:** reset unless the previous evaluate was frame − 1, at the same render size, and reached
  the GPU. Also reset on a camera reset, an SR reset, or a forced reset (the first F8 frame). Count each
  reason separately. E1 counted `first 1, forced 1, gap 13, sr-reset 6, extent 0, camera 0, unsubmitted 0`.
- **Records keyed by fence**, like the packet ring (`frame-association.md` §4). A present naming fence F
  settles F's older record. Submitted → complete: harvest validity, timestamps and exports, destroy the
  views. Recorded but never submitted → abandoned, and the next evaluate resets as `unsubmitted`.
  Device idle settles everything.
- **Validity:** read `OutputDisableInterpolation` only after its own fence, never last frame's. 310.1 never
  wrote it on 2,972 live evaluates, as offline. Count it and do not honour it: honouring it means
  presenting a frame late.

## §6. On screen — VERIFIED 2026-09-12 (S6-016, E2)

- Evaluate into the private output, then copy it into the present path's ring image (0.034 ms at
  3440x1440). Writing the ring directly would alternate the output image frame to frame, which nothing
  offline had tested; the copy keeps every DLSS-G-facing resource the one E1 proved.
- **The consumer returns a tri-state:**
  - `-1`: the old interpolator keeps this present (backend off or faulted, an unsupported format).
  - `0`: DLSS-G owns the present but produced nothing, so the present path shows a duplicate.
  - `1`: DLSS-G wrote the frame.
- The key `DlssgPresent` 0/1 rolls back to E1 with no rebuild.
- **Result:** `GENERATED FRAME BY: dlssg 600, duplicate 0, fsr 0` every interval; GPU 3.16-3.32 ms.
  Frame time was 16.67-17.10 ms, against 16.71-17.67 with FSR on screen, because FSR's ~1.25 ms dispatch
  stopped. Tester: "It looks great, especially compared to FSR FG."
- **Pacing:** the halves were 8.37 / 8.36 ms with capture off, against FSR's 8.58 / 8.74. `pace_err`
  equals the real present call's cost by construction (it is stamped after `vkQueuePresentKHR` returns);
  that call rose from 0.78 to 1.03 ms because the generated copy now waits on DLSS-G. No pacer change.
- **F8 exports** copy three 19.8 MB images inside the present command buffer and cause hitches: arm them
  only for identity checks.
- **The DLSS overlay stopped warping.** DLSS-G takes the hudless as an input, where FSR subtracts it.

## §7. Stop the old interpolator's remaining work — VERIFIED 2026-09-12 (S6-017, E2b)

- Latch "DLSS-G owns presentation" at the present, because that is the only place the owner is known.
- Skip only FSR's prepare DISPATCH. The frame-id publish below it must still run, because the packet is
  selected by that id.
- **Hand-back guard:** FSR looks its prepare up by `frameID % N`. When the latch goes 1 → 0, skip FSR's
  dispatch once and show a duplicate, and log it.
- **Saved:** ~0.21 ms per real frame, visible only in the real present call (0.844 → 0.630 ms) and in
  `|pace_err|`; frame time unchanged at the cap.
- DLSS-G's own timestamp rose 3.23-3.32 → 3.59-3.66 ms. HYPOTHESIS: a longer span with the same work (it
  starts earlier and overlaps the game's rendering). Not measured.

## §8. Retire the old runtime, then its files — VERIFIED 2026-09-14 (S6-027, S6-028)

- **Runtime (H6a):** when DLSS-G covers every format (all keys at their defaults), do not load
  `amd_fidelityfx_vk.dll`, create no FG context, and configure, prepare or dispatch nothing. The present
  gate must not wait on the missing context, and the frame-id publish stays.
- **Make "not loaded" checkable:** log `FSR 3.1 runtime NOT loaded`, and on every swapchain creation log
  whether the module is in the process (`GetModuleHandle`). Leave the DLL in place for that run, so a
  failure cannot be the file's absence.
- **Files (H6b):** remove the file only after finding every presence check (B15, `methodology.md` §9).
  Merge the user's ini values onto the new template, dropping only named keys.
- Then remove the code (§9): the cost of a dormant integration is reading it, not running it.
- **Results:**
  - H6a: 13,376 frames generated by DLSS-G, 0 by FSR, across four format switches; `not-ready 0`.
  - H6b: the same counters with the DLL absent, and the shim's filter line naming the add-on as trigger.

## §9. Then remove its code — the three couplings the present path cannot lose — VERIFIED 2026-09-17 (S6-031)

The present path (`fsr3-fg-modding`'s architecture B) was built around the old interpolator and is what
DLSS-G still presents through. Deleting the interpolator out of it is a rename-and-trim, not a rewrite:
device registry, swapchain adapters, present doubling, presenter thread, pacer, hudless ring, watchdog
and breadcrumbs are all kept. **Three couplings are load-bearing, and each one is silent if broken.**

1. **The frame-id publish at the SR evaluate.** `OnSrEvaluate` must still increment `fg_frame_id`,
   advance the hudless slot and publish the pending id. The packet is selected BY that id (§4,
   `frame-association.md`), so losing it costs every generated frame and reads as "no smoothness" with
   nothing in any log. This is the same line §7 protects when it skips the old dispatch.
2. **The `src_image` layout contract.** The present path hands the back-buffer copy over in
   `SHADER_READ_ONLY_OPTIMAL` and expects it back in exactly that layout; the hudless goes back to the
   layout DXVK reported (never `UNDEFINED` — transitioning from a layout an image is not in discards its
   contents). The restoring barriers must run on EVERY path, including after a fault. The comments that
   said "FSR's dispatch follows and expects this" are the only record of why, so they get rewritten, not
   deleted.
3. **The shim's FG-mode trigger.** It keyed on the old DLL's presence (B15, `methodology.md` §9) and
   must key on the add-on's own file name once that DLL is gone. Without FG mode DXVK keeps
   `VK_KHR_present_wait` / `present_id` / `EXT_swapchain_maintenance1`, attaches present fences the
   doubled presents never carry, and deadlocks after exactly image-count presents.

**Delete the shim's surplus too, but price it.** The shim reserved three extra queues (present,
image-acquire, async-compute) for the old interpolation swapchain; the v2 path only ever fetched the
present one, so `vkCreateDevice` now reserves ONE and the compute-family search goes with it. Two queues
of capacity go back to DXVK. That is a real behaviour change, so it belongs in the run's decision table
as the first suspect for a boot hang.

**Keys that can only take one value are a lie about what is configurable.** `FgBackend`,
`DlssgPresent` and `DlssgHdr` all defaulted to 1 and 1 was now unconditional, so all three were deleted
rather than pinned. What stayed configurable: `DlssgGraphExec`, `DlssgFrameMultiplier`,
`DlssgMultiFrameHalf`, `DlssgNativeKernels`, `DlssgProbe`, `DlssgCapture`.

**Also removed with it, because only it read them:** the ground-truth CHAINED motion field (a shader, a
compute pass, one render-res texture plus a UAV and an SRV per ring slot, and the `SrVkPostEvaluateInfo`
fields carrying it), the motion-vector dump harness, and the vendored `ffx-api` headers. The evaluate
resolves 8 surfaces instead of 9.

**Keep the attribution.** The old vendor's licence notice stays if any of your own code reimplements
their algorithm — here `rcas.hlsl` is our HLSL of AMD's RCAS, so AMD's MIT notice was retitled, not
dropped.

## §10. Moving to a newer runtime, re-creating the feature, and player switches — HYPOTHESIS in game (S6-033, deployed 2026-10-16, not yet run); the offline parts VERIFIED

The worked example moved from 310.1 (its own graph executor) to 310.9.16 (NVIDIA's evaluate, upstream
0.4.0, `ampere-sm86.md`). What the move needed around the adapter:

1. **Detect the runtime; do not configure it.** Which `nvngx_dlssg.dll` NGX loads is decided by the proxy
   the user installed, and it is in the process from the capability query on. At the first create, hash the
   loaded module's file and arm the matching kernel bridge. Both bridges hang off the one proc-address seam
   NGX was initialised with, so the wrapper must dispatch at call time (the pack bridge when armed, else the
   RVA bridge). Keys that belong to the old runtime's path (executor, native kernel, multiplier) stand down,
   and so does the executor itself — re-check on every device configure, or a second device brings it back.
2. **Re-create instead of declining, where the runtime frees memory.** On 310.9.16 (B3 does not apply) the
   feature follows a format change (SDR → HDR seconds after start, the player's HDR toggle), a back-buffer
   size change and a preset change. Before the release, wait every SUBMITTED record's fence (at most the
   present ring's buffers, one frame of GPU work), settle all records (unsubmitted ones never ran), then
   release, destroy the feature's images, reset history; the next evaluate creates afresh from a reset.
   Do it on the evaluating thread under the module mutex; never wait a fence the present path has not
   submitted. Cost: ~0.2 s once per change.
3. **Preset C is a create parameter** (`ngx-dlssg-contract.md`), so the overlay control only stores the
   choice; the evaluate path compares it with the feature's and re-creates.
4. **A player's FG switch belongs at the point a menu frame passes through:** after the pending-evaluate
   flag is consumed, before any acquire, counted in the coverage line so the decline sum still closes. The
   packet ring supersedes the unconsumed packets; the first frame back is a `gap` reset. Skip the hudless
   producer while it is off. FG needs the SR evaluate's inputs, so the SR switch implies FG off.
5. **A pass-through present on the FG swapchain must wait for a queued real frame** (`fsr3-fg-modding`'s
   presenter thread): otherwise every hand-over from generated pairs to pass-through (menus, the FG switch,
   a skipped acquire) can present frame N+1 before the presenter's paced frame N. The bounded idle-wait the
   generated path already uses (half a frame, <= 8 ms, only while an item is pending) is enough.

Record: the worked example's `docs/DECISIONS.md` §21 and `docs/S6-033-RUN.md` (the decision table).

## §11. DLSS-G on DXVK ZenNV / WinNV — the two presenters — HYPOTHESIS (S6-035/036, 2026-11-08)

DXVK ZenNV (DXVK 3.1.1 + WinNV) can present two ways, chosen by `dxvk.windowsPresentation` in `dxvk.conf`
(`dlss-modding` `dxvk-vulkan.md` §12); `auto`/absent means the native one on NVIDIA.

1. **`vulkan` — the present path as built.** It needs B25's three changes on DXVK 3.x (the renamed
   present extensions hidden, `minImageCount` raised to 4, `GetVulkanImageInfo` guarded per `dlss-modding`
   B39). HDR and VRR then depend on the driver's Vulkan/OpenGL present method, and `dxgi.enableHDR` makes
   the game believe Windows is in HDR whether it is or not (`dlss-modding` B40).
2. **`dxgi` — WinNV's native DXGI presenter.** Independent flip, VRR and Windows-owned HDR, and the game
   sees Windows' real HDR state. There is no VkSwapchain, so the shim's acquire/present routing never
   fires (B24). Frame generation there goes through **WinNV's frame-generation provider ABI v1**
   (`C:\Claude\DXVK ZenNV\docs\FRAME-GENERATION.md`, `include/winnv/winnv_frame_generation.h`). The
   worked example detects this presenter and turns FG off until the port exists.

**Built in S6-038 (2026-11-08, not yet run)** — `src/fg_native.*` in the worked example; what the mapping
below became, and the four places it had to differ:
- **Creates leave the callback.** `RecordFrame` may not submit or wait, but a DLSS-G (re)create submits its
  init command buffer and waits. The evaluate parks the request (`Inputs::defer_create`) and the game's
  present thread runs it before the next Present, under DXVK's submission-queue lock (that thread shares
  DXVK's queue; the v2 path never needed the lock because it submitted from DXVK's own thread).
- **Fences become slot keys.** Everything keyed by the v2 present fence (packet leases, DLSS-G records) is
  keyed `slot + 1`; WinNV reuses a slot only after its previous use completed, the promise a re-used v2
  fence carried. "Is it done" and the re-create's wait read WinNV's completion timeline
  (`vkGetSemaphoreCounterValue` / `vkWaitSemaphores`), never `vkGetFenceStatus` on a key.
- **The packet is chosen by tag, not queue order.** `SetFrameGenerationFrameId(fg_frame_id)` on the present
  thread names the SR evaluate of the frame being presented exactly; 0 when no evaluate ran since the last
  Present. The frame id must still advance without a v2 swapchain (it had stopped there).
- **DXVK's heap IS bound in this command buffer**, unlike the v2 path's own one: the empty legacy descriptor
  set (`dlss-modding` B41) is not optional here. DXVK flushes the command list right after the callback.
- Plus a full memory barrier at the top of `RecordFrame` (packet copies and hudless were written earlier on
  the same queue), `realImage` passed as the back buffer in GENERAL (F8's present readback skipped), and
  `generatedImages[0]` as the output. Skipped: a harness for this stage — the ABI's own mechanics are
  qualified by ZenNV's `verify-fg.py`; the new part needs the whole stack.

**Measured cost of the bridge (run 37, WinNV):** ABI v1 admits ONE group in flight — the next
`acquireNextImage` waits until the previous group (generated + real) has been displayed. With FG on, the
game's Present was held 5.7-7.9 ms and its own frame went from ~14.9 to 17.4-20.0 ms, so the output is
~1.6x, not 2x, at a ~67 fps base. A deeper queue would need the ABI to change (ZenNV's side). The
worked example PARKED this line on 2026-11-08 (branch `experimental/zennv-native-fg`) and went back to
its shipped 310.1 build on DXVK 2.5.3.

**ZenNV ZN-017 (2026-11-21) lifts it without an ABI change** (ZenNV `docs/ZENNV-017-FG-DEPTH.md`):
`dxvk.zenNvFgGroupsInFlight = 2` (default; 1 = WinNV) lets the app acquire while the previous group is
still paced, bounded by the 3 slots and each slot's consumed value; `dxvk.zenNvFgPaceSpinUs` spins the last
N us before each output deadline, because the waitable timer woke ~250 us late per output and each output
anchors on the actual call, so the lateness added up (~4% throughput). VERIFIED on ZenNV's hidden-desktop
bench only (9 ms CPU / 12.5 ms GPU): FG off 12.52 ms, depth 1 14.55, depth 2 13.05, depth 2 + spin 600
12.50 with exact spacing; latency = FG off + 2-3 ms. A mod using this presenter should set the spin (600,
~0.7 ms of one core per real frame on ZenNV's worker) and keep its own pacer off. Nothing changes in the
provider: the same `RecordFrame` serves both depths. The worked example's first game run of it is S6-094
(OPEN, its DECISIONS §94); it also keeps the game's AMD identity there (`hideNvidiaGpu = True` + an AGS
stand-in for HDR), so the A/B against layered changes only the presenter and the DXVK version.

**The port, as mapped before it was built:**

| the v2 present path today | under WinNV's ABI |
|---|---|
| shim hooks acquire/present; second acquire; presenter thread; pacer | WinNV owns slots, generated images (up to 5 per slot, GENERAL, display-ready), CPU-paced delivery and ordering; the pacer and the present doubling go away |
| packet chosen by queue order at present | `IDXGISwapChainWinNV::SetFrameGenerationFrameId(packet id)` on the app's present thread before each real `Present` (ReShade's present event); `RecordFrame` receives it as `userFrameId` |
| DLSS-G evaluate recorded into our own present command buffer, own queue | `RecordFrame` on DXVK's CS thread into DXVK's already-recording graphics command buffer; `realImage` is the final composed image, read-only, GENERAL; leave every image GENERAL; bind your own state; never submit, wait, take DXVK's queue lock or call D3D11/DXGI from the callback |
| HDR10 encode/decode around the evaluate | `frame.flags` `WINNV_FG_COLOR_SCRGB` / `WINNV_FG_COLOR_HDR10` select it per frame |
| reset on the first evaluate after a create | `WINNV_FG_RESET_HISTORY` on the first callback of every resource generation |
| a declined frame is shown twice | return `S_FALSE` / zero outputs: WinNV shows the real frame only (no duplicate) |
| our fences hold the packet until the GPU is done | WinNV's `completionSemaphore`/`completionValue` (wait-only); slot reuse implies the previous use completed |

Settle offline first, in this order: (a) the interface is reachable from the add-on — ReShade's
`swapchain::get_native()` is DXVK's swapchain, which answers `IDXGISwapChainWinNV` (the S6-036 detection
already does this); (b) the packet's depth/motion and the hudless are the mod's images, so their memory
dependencies must be in DXVK's command buffer before the evaluate (they were produced on other
submissions: semaphore waits or a queue order the ABI guarantees — read it, do not assume); (c) NGX's
DLSS-G evaluate recording into a command buffer it did not begin, on the CS thread, with DXVK's state
re-bound after it — a harness case before any game run; (d) the real image includes the UI, so the
hudless stays mandatory. Then one evaluate at 2X in SDR, as §4.
