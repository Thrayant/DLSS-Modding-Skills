# DLSS on DXVK: load chains, dxvk-nvapi, the vulkan-1 shim, and the NGX Vulkan backend

## Digest — moved here from SKILL.md's file map on 2026-09-09

Verbatim. These are the accreted one-paragraph summaries and corrections that used to sit in the skill's file-map table; the newest entries are usually the most important, and several correct older sections of this file. Read them before the section they name.

- ⭐ **§11 IS THE ROUTE §8 AND §10 BOTH MISSED: they enumerated ways to CONFIGURE NVIDIA's presenter and concluded layering is the only path to VRR — but nothing says the DRIVER must create the DXGI swapchain. An add-on can hook `vkQueuePresentKHR`, export the finished image through a shared NT handle, and present it through ITS OWN flip-model DXGI swap chain on the game's HWND, from its own thread — which is independent flip + VRR with the present method left at NATIVE, and without the layered path's blocking present (~20% fps, no presenter thread in DXVK 2.5.3). The hard half is MEASURED: a D3D12 swap chain on a D3D11 app's HWND, 2.000×, SUCCESS every present; the copy costs 0.06 ms at 3440×1440. The whole risk is TWO PRESENTERS ON ONE HWND — B33's deadlock has that exact signature — so prototype that first. And the meta-lesson: when every option in a survey configures one component, the survey has silently assumed it; ask what happens if you REPLACE it.**
- The game runs (or should run) on DXVK; anything involving the Vulkan backend, shims, FSE/G-Sync/HDR presentation.
- **§8 answers "can we get VRR without the NVCP DXGI-layering tax?" — no, and it names every route (Profile Inspector `0x000802A5`, Special K, DWM registry, Borderless Gaming, dgVoodoo2, app-controlled FSE) so nobody re-derives it. Read the presentation mode FIRST: if it already says independent flip, the whole category is moot.**
- 🔴 **§10 CORRECTS §8 AND §9 ON VRR, and it is the correction that ended a project: VRR is gated on DWM INDEPENDENT FLIP, which Windows 11 grants to DXGI FLIP-MODEL swapchains. NVIDIA native Vulkan WSI does not produce one - its presents land in COMPOSED FLIP and never get VRR, whatever the per-app G-Sync mode says. So layering is not one route to VRR, it is the ONLY one - and on some titles layering DEADLOCKS the game outright (B33). Before promising VRR on a DXVK title, toggle the layered present method on the BARE GAME: two minutes, and it decides whether VRR is reachable at all.**
- 🔴 **§9 CORRECTS §6 AND §8: the presentation trade is THREE-way (fps × alt-tab × HDR), not two. Native present + `allowFse=False` + per-app G-Sync is fast, alt-tabs and does VRR — and GPU-FAULTS THE MOMENT HDR IS ENABLED. §6's "and ONLY under exclusive scanout" is load-bearing, not a quality caveat: without it DXVK still builds a correct scRGB presenter and then dies presenting into it. When you write down a configuration trade, list every feature that configuration is currently delivering, not just the one being argued about.**

## §0 Why DXVK at all — and when to recommend it

> 🔴 **CORRECTED 2026-10-07: the CPU-cost argument below was NVIDIA's on-screen DLSS indicator.**
> With `ShowDlssIndicator` off, native D3D11 NGX costs 0.06-0.10 ms (`bug-catalog.md` B11), so
> DXVK is not a performance fix for DLSS. It is still the host for DLSS-G (`dlss-fg-modding`).

NGX's D3D11 evaluate owns submission and internally GPU-syncs (bug B11): a structural CPU-bound
performance killer that follows you onto DXVK's D3D11 too. The escape is NGX's **Vulkan**
backend — evaluate only *records* into a command buffer you own — reachable from a D3D11 game by
running it on DXVK and using DXVK's Vulkan interop interfaces. End state on ACO: DLSS at
near-native CPU cost, stable, with exclusive fullscreen + G-Sync + HDR.

Decision guide: if the game is comfortably GPU-bound with DLSS on, the plain NGX D3D11 path is
fine and this entire file is optional complexity — don't pay it. Pay it when CPU-bound loss is
measured and matters, or when the user independently wants DXVK (some games run better on it).

All findings below: DXVK **2.5.3**, dxvk-nvapi **0.9.2**, NVIDIA driver **595.97**, RTX 3090,
nvngx_dlss **310.6.0**. Re-verify anything version-sensitive when any of those move (§5).

Where things live in the repo:
- `Source/Core/dlss/DLSS.cpp` — `DLSSVkBackend` (the whole Vulkan backend, ~heavily commented),
  `DxvkQueueLock`, `EnsureVkNgxInitialized` (deferred init), async-submit machinery.
- `Source/Games/Assassins Creed Origins/shims/` — `vulkan1_shim.cpp`, `dinput8_proxy.cpp`,
  `.def` files, `README.md` with build commands and the G-Sync/FSE findings write-up.
- `Source/External/DXVK/dxvk_interop.h` — minimal vendored `IDXGIVkInteropDevice/Surface`.
- `Source/External/NGX/` — NGX Vulkan headers, **v3.7.20 matching the vendored SDK**. Mixing
  header generations causes enum redefinitions (`Resource_VK_Type` clash) — if you refresh NGX
  headers, refresh the whole set from one release.

## §1 The load-chain problem (read this before touching any DLL)

Every mystery in this section reduces to the Windows loader's **basename rule**: the FIRST
module loaded under a given base name wins every later relative `LoadLibrary("name.dll")`.
When a DLL "isn't being used", ask: who loaded a module with that basename first, and from where?
(`dumpbin /imports`, Process Explorer's module list, or a missing expected log file are your
instruments.)

Final working game-folder layout (each line exists for a diagnosed reason):

```
ACOrigins.exe
dxgi.dll            ← ReShade/Luma (game-facing DXGI)
dxgi_dxvk.dll       ← DXVK's dxgi, renamed (ReShade [PROXY] target)
d3d11.dll           ← DXVK
nvapi64.dll         ← dxvk-nvapi
dinput8.dll         ← tiny proxy that STATICALLY IMPORTS nvapi64.dll (preload trick)
vulkan-1.dll        ← our shim (extension injector + async-submit bridge)
vulkan_real.dll     ← copy of the system Vulkan loader (shim forwards to it)
nvngx_dlss.dll      ← DLSS network
dxvk.conf           ← dxgi.hideNvidiaGpu=False, dxvk.allowFse=True, dxgi.enableHDR=True, ...
-<Game>.addon       ← the Luma addon (single publishing build)
ReShade.ini         ← [PROXY] EnableProxyLibrary=1, ProxyLibrary=dxgi_dxvk.dll
```

Why each link is shaped this way (the failed alternatives, so nobody retries them):
- **ReShade as `dinput8.dll` FAILS**: it loads, but registers its D3D11/DXGI hooks against
  system32 paths only → never hooks the app-local DXVK the game renders through → no overlay,
  addon only sees probe devices. The `[PROXY]` mechanism is the fix: when ReShade *is*
  `dxgi.dll` with a ProxyLibrary set, it forwards DXGI exports to DXVK's dxgi AND registers
  `d3d11.dll` by bare name, which matches the loaded app-local DXVK d3d11 (verified in ReShade
  source: `dll_main.cpp` + `hook_manager.cpp`).
- **dxvk-nvapi as app-dir `nvapi64.dll` alone FAILS**: the game loads NVAPI with system32
  semantics before anything app-local runs; nvngx's later relative load then binds to REAL
  NVAPI, which cannot answer GPU-arch queries for a DXVK device. Symptom: nvngx log stops right
  before "Loading NGXCubin kernels", `SuperSampling_Available=0`, DLSS grayed out (B15).
  Diagnosis that proved it: `DXVK_NVAPI_LOG_LEVEL=info` set and inherited, yet NO dxvk-nvapi log
  appeared → the DLL was never loaded at all. Fix: the exe statically imports dinput8.dll, so a
  proxy dinput8 that *statically imports* nvapi64.dll forces the loader to resolve nvapi64 from
  the exe's dir at process init — winning the basename race for all later loads. (Static import
  = loader-safe; never LoadLibrary from DllMain.)
- **`dxvk.conf: dxgi.hideNvidiaGpu = False`** is required so the game/NGX see an NVIDIA GPU.
  Note the game may read real nvapi directly for its GPU-name UI — mixed vendor state is normal.
- **vulkan-1.dll shim**: DXVK loads the Vulkan loader by bare name → app-dir proxy intercepts
  everything (§2). MSVC gotcha: `.def`-file export *forwarders* silently fail — use
  `#pragma comment(linker, "/export:vkX=vulkan_real.vkX")` per export. Ship the full-export
  variant (~265 forwarders, generated from `dumpbin /exports` of the system loader) so overlays
  that inspect the module (RTSS) see a normal loader surface.

## §2 The vulkan-1.dll shim — what it must do and why

**Extension injection.** NGX DLSS-Vulkan needs device extensions stock DXVK doesn't enable, and
DXVK has no config to add device extensions — hence the shim wraps
`vkGetInstanceProcAddr`/`vkCreateDevice` and appends (only if driver-supported and not already
present; log each injection):
- `VK_KHR_push_descriptor` — without it NGX logs "Failed to load VK device function:
  vkCmdPushDescriptorSetKHR" at init, then **calls the null pointer during feature creation** =
  instant crash. DXVK 2.5.3 never enables it.
- `VK_NVX_binary_import` + `VK_NVX_image_view_handle` — DXVK 2.5.3 enables these itself;
  **DXVK 3.0 stopped** ("vkCreateCuModuleNVX not available" in NGX log). Inject both always;
  they dedupe as already-enabled on 2.5.3.
Defensive pairing in DLSS.cpp: if `vkCmdPushDescriptorSetKHR` is unresolvable at backend init →
warn "shim not installed?" → fall back to NGX D3D11 instead of crashing. Every shim dependency
needs a fallback like this; the shim can silently lose the basename race (e.g. something loads
the system loader by full path first) — `vulkan1_shim.log` existing is your liveness check.

**RTSS layer kill switch.** Shim DllMain sets `DISABLE_RTSS_LAYER=1`: RTSS's implicit Vulkan
layer faults inside the NVIDIA ICD when baked into DXVK's instance (RTSS resident before launch
= endless access-violation storm at startup). The env var is the layer manifest's own
`disable_environment` kill switch — process-scoped, set before the loader enumerates layers;
RTSS's runtime overlay hooks still work. Independent rule regardless: launch game first, THEN
overlays (B18).

**The async-submit bridge** (the perf jewel — read with DLSS.cpp side by side):
- Problem it solves: even on the Vulkan backend, the *safe* submission protocol
  (`FlushRenderingCommands` → `LockSubmissionQueue` → `vkQueueSubmit` → release) costs
  ~5.4 ms/frame on the render thread (FlushRenderingCommands drains DXVK's CS thread — measured
  with per-stage sub-timers: resolve 1 µs, acquire 10, record 240, **flush 5380**, lock 24,
  submit 18).
- Design: the addon Signals an `ID3D11Fence` (D3D11.4) with a high-magic marker value
  (base `0x4C554D41'00000000`, "LUMA"<<32 — far above DXVK's small internal timeline values)
  right after the producer copies, then `Flush()`es (creates a submission boundary). DXVK turns
  the Signal into a timeline-semaphore signal on its real `vkQueueSubmit2`. The shim's
  vkQueueSubmit2 hook (installed via a vkGetDeviceProcAddr wrapper) scans
  `pSignalSemaphoreInfos[].value` for LUMA-range markers and injects the pre-recorded NGX
  command buffer immediately AFTER the carrying batch, on the same thread (externally
  synchronized = legal; ordering exact by construction).
- Hardening from real failures: markers can surface >1 frame late when presents block DXVK's
  submit thread — late injection is STILL correctly ordered (injection happens inside the hook
  invocation of the exact carrying batch), so don't cancel early: keep a FIFO of pendings
  (8), drain all with marker ≤ the highest seen, and only sync-fallback markers ≥4 evaluates old.
  A per-marker stats export (scanned/injected/missed) settled every "is the bridge working"
  question in one run — build it in from the start.
- Result: evaluate CPU 5.8 → 0.22-0.88 ms; occasional benign "missed marker → sync fallback"
  once per feature recreation.

## §3 The NGX Vulkan backend (DLSS.cpp `DLSSVkBackend`)

- **Detect DXVK** by QI'ing `IDXGIVkInteropDevice` off the D3D11 device — DXVK-only interface;
  its absence = native D3D11 → use the NGX D3D11 backend. Also gate on vendor
  (`IsNvidiaDevice`, 0x10DE).
- **Init**: `NVSDK_NGX_VULKAN_Init_with_ProjectID` on DXVK's own VkInstance/PhysicalDevice/
  VkDevice (fetched via the interop device; `vkGetInstanceProcAddr` from vulkan-1.dll;
  `VK_NO_PROTOTYPES`, everything else via vkGetDeviceProcAddr; the static `nvsdk_ngx_d.lib` has
  the VULKAN exports — no vulkan-1.lib needed).
- **DEFER INIT TO FIRST REAL USE.** This is load-bearing, not style (B14 cause #2): ReShade
  probe devices otherwise run ~8 full `VULKAN_Init`+`Shutdown1` cycles per launch, churning
  NGX's process-global CUDA/cubin state after the real device's NGX instance exists →
  intermittent (2/5 runs) AV in `nvcuda64.dll` at first feature use. Pattern: backend object
  created NGX-free at device init with `vk_ngx_init_state = 0`; `EnsureVkNgxInitialized` runs
  at the top of the first real `UpdateSettings` (probe devices never call it); state −1 on
  failure → D3D11 fallback; `Deinit` only shuts down NGX when state > 0.
- **Per evaluate**: resolve the D3D11 input textures via
  `IDXGIVkInteropSurface::GetVulkanImageInfo` (VkImage + layout + create-info); cache the
  VkImageViews, clear + fence-wait the cache at feature recreation; ring of command
  buffers+fences (wait only on slot reuse); barriers default-layout→GENERAL around
  `NGX_VULKAN_EVALUATE_DLSS_EXT` and back (ALL_COMMANDS both ways — coarse but correct; the
  submit sits between full DXVK submissions anyway).
- **Queue discipline** (B14 cause #3): NGX feature **create/release/shutdown** do internal work
  on queue 0 — the very queue DXVK's submission thread pumps. Wrap those calls in the interop
  `LockSubmissionQueue`/`ReleaseSubmissionQueue` (RAII `DxvkQueueLock`). **NEVER wrap NGX
  *Init*** — init spends ~0.5 s loading cubins, touches no queue, and holding the submission
  lock while a loading screen presents = deadlock (a real one: DLSS-enabled-at-boot hung the
  loading screen; mid-game enables had survived by thread-timing luck).
- **Feature creation** is recorded+submitted+fence-waited synchronously (one-off, cheap).
  Ordering note for the evaluate call site: it must run where all input-producing lists are
  already executed (the consumer-list execute hook satisfies this by construction).
- **Teardown**: destructor branches VULKAN vs D3D11 release calls on the backend flag;
  keep the interop ComPtr alive past backend deletion; `NVSDK_NGX_VULKAN_Shutdown1(vk_device)`
  under the queue lock; only if init ever succeeded.

## §4 The startup-crash family — how to tell the five apart (B14 expanded)

"It crashes when I enable DLSS" on this stack has had FIVE distinct root causes. Distinguish by
log signature BEFORE theorizing:

| Signature | Cause | Fix |
|---|---|---|
| NGX log: "Failed to load VK device function: vkCmdPushDescriptorSetKHR" earlier in the run | push_descriptor not enabled | shim injection (§2) |
| NGX log: "vkCreateCuModuleNVX ... not available - Request VK_NVX_binary_import" | DXVK 3.0 dropped NVX exts | shim injects them (§2) |
| Intermittent (~2/5 runs); crash logger: `nvcuda64.dll+offset` ~1 ms AFTER "CreateFeature ... submitted and waited"; ~8× "running through Vulkan" lines earlier | probe-device NGX churn | deferred NGX init (§3) |
| Hang (not crash) during a LOADING screen with DLSS enabled at boot; logs end mid-cubin-init | submission-queue lock held across NGX Init | never lock around Init (§3) |
| DXVK 3.0.x only; heap-corruption signatures that MOVE between runs, always shortly after feature creation; SR-disabled build is stable | NGX × DXVK 3.x interop | parked; port work-item in §5 |

Meta-lesson: the middle three were serially misattributed (to RTSS, to the full-export shim, to
queue races) because each crash followed a recent change. Intermittent crash + recent change =
false conviction machine; demand multiple runs per configuration (methodology §6).

## §5 DXVK version compatibility (as of 2026-07)

- **2.5.3 = the known-good baseline.** Everything above verified there.
- **2.6.2 / 2.7.1 — the shim blocks these, not NGX (2026-07-19, ACO, NVIDIA 595.97).**
  - ~~ACO map-rendering regression (upstream dxvk#5356)~~ **FALSE — retracted.** dxvk#5356 is an
    **AMD proprietary Windows driver** bug on an RX 7900 XTX ("works fine on RADV"), closed
    COMPLETED 2026-06-16. It never applied to NVIDIA, and it was the bad evidence that excluded
    the entire 2.6–2.7 range for months.
  - **VANILLA DXVK 2.7.1 is CLEAN on ACO** — SDR at every resolution modifier, *and* HDR,
    including the Windows-independent in-game HDR flip (FSE path: `VK_EXT_full_screen_exclusive`
    + `VK_EXT_hdr_metadata`, both enabled : 1). The DXVK versions themselves are fine here.
  - **The MODDED stack crashes on both 2.6.2 and 2.7.1; the vulkan-1 shim is the cause.**
    Bisection: removing `vulkan-1.dll` entirely **stops the crash**, at the cost of falling back
    to the NGX D3D11 backend (B11 tax — overlay reads "D3D11 cubin", ~60fps vs ~110 baseline at
    50% render scale). The crash reproduces with **SR = None**, so **NGX/DLSS is NOT the cause**,
    and FG was compiled out (`ACO_FSRFG 0`) with no FSR DLL deployed.
  - Crash point MOVES by version: 2.7.1 died inside NGX feature creation; 2.6.2 got further and
    died inside swapchain creation (`Presenter: Actual swapchain properties:` header logged, the
    properties never written; `ACOrigins_dxgi.log` 0 bytes). Per B14 discipline these are
    different crashes — do not collapse them.
  - **Identified shim defect (necessary but NOT sufficient):** `Hook_vkCreateDevice` reserved 2–3
    extra graphics-family queues for the FSR frame-interpolation swapchain, gated on
    `g_fg_queues.valid` — a flag that same block sets, making it effectively **unconditional**,
    firing even with FG compiled out. Its comment claims "DXVK's own queue indices are untouched":
    true on 2.5.3, false on 2.6+. **Gating it on `g_fg_mode` did NOT fix the crash**, so something
    further in the shim is also 2.6+-incompatible. Untested candidates: the
    `VK_SHIM_FULL_EXPORTS` ~255-export forwarding to `vulkan_real.dll`, the `vkQueueSubmit2`
    marker-injection hook, or the device-extension enumeration filter.
  - **Consequence:** the NGX Vulkan backend *requires* the shim, so on 2.6.2/2.7.1 the choice is
    shim-crash or D3D11-backend CPU tax. Porting the shim to 2.6+ queue/present behaviour is the
    work item; until then **2.5.3 is the only version that runs the full modded stack.** ACO
    project PARKED here 2026-07-19 at the user's call.
  - Tension worth resolving if anyone resumes: 3.0.x below was bisected as "base
    Luma/ReShade/shim interop CLEAN, NGX interop not" — yet on 2.6.2 the shim crashes with NGX
    entirely out of the picture. One bisection is incomplete; plausibly the 3.0.1 crash was also
    the shim, with NGX miscredited because SR=None was never tested there.
- **3.0.x**: (a) rendering artifacts below 100% render scale (vertex spikes/white polygons),
  present with VANILLA DXVK too, never resolved — new dxbc-spirv compiler +
  VK_EXT_descriptor_heap binding model on NVIDIA ≥595.84; (b) NGX feature creation → heap
  corruption (§4 row 5), bisected: base Luma/ReShade/shim interop is CLEAN on 3.0.1, the NGX
  interop path is not. Recorded work item for a future 3.x attempt: port the interop usage
  (GetVulkanImageInfo etc.) and get/await a dxvk-nvapi built for 3.x (0.9.2 predates it) —
  the hooks themselves carry over. Also measured: 3.0.1 brought NO real perf gain over 2.5.3
  here (the "+27%" was a benchmark-area confounder — methodology §6).
- Config keys change silently across versions: `dxvk.conf` accepts unknown keys without
  complaint (they're inert), and keys get added/removed (`dxvk.allowFse` exists in 2.5.3;
  `dxgi.numBackBuffers`/`d3d11.ignoreGraphicsBarriers` died by 3.0). Ground-truth a key against
  the actual binary: `grep -aoE "dxvk\.[a-zA-Z]+" d3d11.dll | sort -u` (same for `dxgi\.` /
  `d3d11\.`). An inert misspelled key wasted a debugging day ("dxgi.tearFree" — real key is
  `dxvk.tearFree`).
- Barrier-skipping perf hacks (`d3d11.relaxedBarriers`, `d3d11.ignoreGraphicsBarriers`) CAN
  cause artifacts — first suspects if new flicker appears after conf changes.

## §6 Exclusive fullscreen, G-Sync, HDR — the dependency ladder

Driver-imposed chain, each rung requiring the previous (NVIDIA 595.97, native Vulkan present):

```
prevent_fullscreen_state=false (Luma)  →  real FSE requests reach DXVK
   + dxvk.allowFse=True (dxvk.conf)    →  swapchain carries FULL_SCREEN_EXCLUSIVE_ALLOWED
   + DLSS actively evaluating AT BOOT  →  driver auto-engages exclusive scanout
   ⇒ G-Sync/VRR works                  →  and ONLY under exclusive scanout:
   + dxgi.enableHDR=True (dxvk.conf)   →  DXVK may accept HDR colorspaces
   + SetColorSpace1(scRGB G10) call    →  DXVK actually creates the HDR presenter
   ⇒ real HDR scanout (Windows desktop HDR toggle NOT required)
```

### ⚠ The ladder has a cost you must price before climbing it (measured 2026-07-26)

**`allowFse=True` breaks alt-tab, and DXVK documents this** — verbatim from upstream `dxvk.conf`:
*"Certain features, such as variable refresh rate or HDR, will not work without this setting,
however enabling it will break certain games that use additional GDI windows, and it will also
break alt+tab."* So on this stack **VRR and working alt-tab are mutually exclusive**: one dial,
two ends, no third setting. Do not go hunting for the alt-tab bug inside your mod — a whole build
was spent doing exactly that.

**The escape route works.** NVCP → Manage 3D settings → your exe → **Vulkan/OpenGL present method
= "Prefer layered on DXGI Swapchain"**, with `allowFse=False` — the driver copies each Vulkan
presentable image into an internal DXGI flip-model swapchain, which DWM will grant independent
flip. Result: HDR correct *and* dynamic, G-Sync engages, alt-tab clean, borderless. Two
refinements: G-Sync "**Full screen only**" is sufficient (no need for "windowed and full screen"),
and RTSS only needs disabling **in RTSS** (Global + per-process profile) — it may stay resident.

**And it costs about 20%** (ACO, 3440×1440: 95–105 fps → 80–85). The decisive measurement is
`dxvk.hud = full`'s **`gpuload`: 90% layered vs 100% unlayered.** At 100% the unlayered path is
GPU-bound, so the layering tax lands on *both* sides — roughly 1 ms of extra GPU work (the copy +
composition) plus ~1.2 ms of present-side CPU stall.

**Consequence: stop tuning `dxvk.conf` for it.** The cost lives inside the NVIDIA driver, past
the point where DXVK has any say — no key reaches it. `dxgi.maxFrameLatency = 2` +
`numBackBuffers = 3` recover the reachable part (they must move *together*: with 2 back buffers
on the flip model the CPU can only ever be one frame ahead, so raising latency alone changes
nothing). `d3d11.cachedDynamicResources = "c"` was tested on a ~2800-draws/frame engine and
**reverted** — fps flat, `gpuload` 85→90%, i.e. the bottleneck moved rather than shrank.

Findings behind each rung (all tested, several the hard way):
1. **Luma blocks fullscreen by default** (`prevent_fullscreen_state = true` swallows
   `SetFullscreenState(TRUE)`). Tell: the call returns in ~3 ms with zero "Setting display
   mode" lines in DXVK's dxgi log; a real modeset takes 50-200 ms plus a monitor blank. Set it
   false for DXVK games (per-game OnInit).
2. **The driver's auto-FSE heuristic keys on an actively-evaluating DLSS feature at boot.**
   Proven by A/B: DLSS-on-at-boot runs got FSE+G-Sync; SR-None boots never did; initializing
   NGX/CUDA early WITHOUT evaluating did NOT satisfy it (warmup implemented, tested, falsified,
   removed); explicit app-controlled acquire (`vkAcquireFullScreenExclusiveModeEXT`) is refused
   `VK_ERROR_INITIALIZATION_FAILED` unconditionally (implemented, tested, removed). Nothing
   app-side forces it. Consequence to document for users: SR=None boots = composited, no
   fullscreen VRR. A driver update may change this heuristic — retest before re-engineering.
3. **HDR presentation**: the game may never call `SetColorSpace1` (native DXGI auto-negotiates
   HDR from an FP16 swapchain; DXVK does NOT — it only switches on an explicit call). Do it in
   `OnInitSwapchain` when HDR is detected: QI `IDXGISwapChain3` on the native swapchain,
   `CheckColorSpaceSupport(DXGI_COLOR_SPACE_RGB_FULL_G10_NONE_P709)`, then `SetColorSpace1`;
   re-fires naturally on the SDR→HDR ResizeBuffers.
4. **The decisive verification is DXVK's "Presenter:" log block** — `Format:
   VK_FORMAT_R16G16B16A16_SFLOAT, Color space: VK_COLOR_SPACE_EXTENDED_SRGB_LINEAR_EXT` = real
   HDR scanout. `R8G8B8A8_UNORM / SRGB_NONLINEAR` = the display is getting SDR no matter what
   every upstream layer reports (B13's exact signature: DXGI-level SetColorSpace1 SUCCEEDED
   while the presenter stayed 8-bit). Trust the presenter block over everything.
5. Monitor blanks ~1 s at launch/alt-tab under DXVK fullscreen = real display modesets (DXVK
   does ChangeDisplaySettingsEx, even for the game's 720p intro videos). Harmless; warn the user.
6. Windowed/borderless alternatives: NVCP "Vulkan present method = layered DXGI swapchain"
   gives windowed G-Sync but costs 15-20% (inherent) and delays async-submit markers — measured,
   abandoned. FSE is the way on this stack.

## §6b Silencing the whole stack's logs for a shipping build — and the trap in it (2026-08-09)

Four log producers, four different switches. Getting three right and one wrong leaves a game folder
still writing megabytes a session:

| producer | switch |
|---|---|
| your add-on | your own `#define` (methodology §11) |
| your shim / proxy DLLs | the same `#define`, one guarded line each at the log funnel |
| **ReShade** | **`[INSTALL] Logging=0` in `ReShade.ini`** — its own documented switch, no fork patch needed. The test is `config.get("INSTALL","Logging")` OR'd with `!config.has(...) && !GetEnvironmentVariableW(L"RESHADE_DISABLE_LOGGING",...)`, so the key's *presence* at 0 is what disables it |
| **DXVK** | **the `DXVK_LOG_LEVEL` env var only.** `dxvk.logLevel` / `dxvk.logPath` do not exist as `dxvk.conf` keys. Set it from a DLL the game imports — DXVK builds its logger lazily at first use (factory/device creation), so any `DllMain` beats it |

🔴 **THEN VERIFY THE VALUE, NOT JUST THE KEY.** On ACO the variable was set to `none` — the value
DXVK's upstream source accepts — and it silently did nothing for weeks, because **`none` is not in
the shipped 2.5.3 binary at all**. Byte-scanning the string table around `DXVK_LOG_LEVEL` gives
exactly:

```
[DXVK_LOG_PATH] [DXVK_LOG_LEVEL] [trace] [debug] [error]
```

An unrecognised value falls back to the default, so the "silenced" build kept writing an 84 KB
`ACOrigins_d3d11.log` every session while the code sat there looking correct. `error` is a token
that binary actually has.

**The generalisation is the same mistake in two halves.** The earlier fix correctly byte-scanned to
prove `dxvk.logLevel` *did not exist as a key* — and then trusted upstream documentation for the
*value*. **If a setting is worth verifying against the binary, its accepted values are worth the
same scan.** A silently-ignored config looks exactly like a working one, and nothing in this stack
will tell you which you have.

## §7 Log-reading checklist (what "healthy" looks like)

Run through these after any stack change:

- `ReShade.log`: `[Luma] [NGX] DLSS running through Vulkan on DXVK (async evaluate)` once for
  the REAL device; "NGX Vulkan init deferred to first use" lines for probes; no anomaly streaks.
- `vulkan1_shim.log`: exists (= shim won the basename race); one injection line per extension;
  "injection engaged" once for the async bridge.
- nvngx_dlss log (game dir): must progress past `GetCreationFlags()` → "Loading NGXCubin
  kernels" → `SetGPUArch ... m_gpuArch = 0x...` → "Setting DLAA/DLTSS Cubins". Stops before
  cubins = nvapi binding problem (§1). ("Erasing cache helper" lines are routine noise.)
- DXVK d3d11 log: enabled-extension dump contains the injected extensions; the "Presenter:"
  block (§6.4); zero errors.
- Evaluate cost counter: flat ~0.1-0.9 ms regardless of scene weight. Backlog-proportional cost
  = you're on a syncing path somewhere.
- dxvk-nvapi log (only when `DXVK_NVAPI_LOG_LEVEL=info` set): init success requires DXVK's DXGI
  factory — "Querying Vulkan entry point from DXGI factory failed" in a standalone test is
  expected, not a defect.

---

## §8 VRR without DXGI layering — every route, and they are all closed (extends §6; researched 2026-07-28)

§6 establishes the ladder: on DXVK+NVIDIA+Windows you can have **exclusive fullscreen** (fast, VRR and HDR work, **alt-tab breaks**) or **NVCP "Prefer layered on DXGI Swapchain"** (VRR, HDR and alt-tab all work, **~20 fps slower**). Testers reasonably ask whether some third option gets both. **It does not.** This section exists so the next person does not spend a session rediscovering that.

### The one measurement that closes most of it at once

**Run a frame-presentation profiler and read the presentation mode.** On the project behind this skill it reported **`Hardware Composed: Independent Flip` for 11555 of 11557 frames** — on the *layered* path.

**Every third-party tool in this space exists to get an application TO independent flip.** If you are already there, they have nothing to offer, and no amount of window-styling or compositor coaxing will help. One reading eliminates an entire category of proposals. Take it before evaluating any of them.

### The route table

| route | verdict |
|---|---|
| **NVCP "Vulkan/OpenGL present method"** | Exactly **three** values, no hidden fourth: **0 = prefer native (and exclusive fullscreen)** · **1 = prefer layered on DXGI** · **2 = auto**. Settable **per-application** via NVIDIA Profile Inspector, setting ID **`0x000802A5`** — do that so the tax is not global, but it is not a win for the game itself. |
| **Special K** | **Does not support Vulkan.** Its flip-model/VRR forcing is D3D11-only. Its one documented DXVK interaction is hooking **the D3D11 swapchain NVIDIA's layered path creates** — i.e. it *requires* layering rather than replacing it. |
| **Registry `HKLM\SOFTWARE\Microsoft\Windows\Dwm`** (`OverlayTestMode=5`, `EnableOverlay=0`) | These **disable MPO**. That is the fix for *flicker*, and it points the wrong way — it would cost you the independent flip you already have. |
| **Borderless Gaming and friends** | Window styling only. No effect on the presentation path. |
| **dgVoodoo2** | Wraps DDraw/D3D8/9 onto D3D11/12. Irrelevant to a D3D11 title already running on DXVK. |
| **Windows 11 "Optimizations for windowed games"** | Cannot promote a path you are already on. |
| **App-controlled `VK_EXT_full_screen_exclusive`** | Implemented in the shim on this project and **removed again**: NVIDIA (595.97) refuses `vkAcquireFullScreenExclusiveModeEXT` with `VK_ERROR_INITIALIZATION_FAILED` unconditionally and keeps using its own auto-FSE heuristic. `dxvk.allowFse = True` is what permits that heuristic; nothing more can be forced from the app side. |

### The strongest evidence that this is a genuine trade and not your misconfiguration

**DXVK's own changelog swings both ways on it.** 2.5.2 *disabled* exclusive fullscreen by default on Windows "to mitigate alt-tab and GDI integration issues"; 2.5.3 *reintroduced* it as opt-in `dxvk.allowFse` "to address VRR display and HDR concerns". Upstream could not have both either. **Report it to the user as their trade to make, and stop.**

### ⚠ Describe the tax by its MECHANISM, not as "the driver's copy"

It is tempting to explain the layered path's cost as an extra blit into the driver's DXGI swapchain. On this project a better explanation was sitting in our own shim's comments the whole time:

> *"under presents that block DXVK's submission thread (e.g. NVIDIA's layered-DXGI present method), the batch carrying a marker is often submitted more than a frame late"*

A byte-scan of the deployed `d3d11.dll` for thread names finds `dxvk-sub`, `dxvk-que`, `dxvk-cs`, `dxvk-wor`, `dxvk-shader`, `dxvk-cache`, `dxvk-wri` — **no presenter thread in 2.5.3**. So the layered present **blocks the thread that submits GPU work**: the GPU starves, and you get the signature reading of **~82% GPU utilisation at a CPU-bound framerate ceiling**.

**This matters because it changes what a DXVK upgrade is worth.** "DXVK is only ~10% of process CPU, so a newer DXVK is a latency win at best" prices the *work* and ignores the *stall*. DXVK 2.6 "reworked the Vulkan swapchain implementation"; 2.7 adds `VK_EXT_descriptor_buffer`, which its changelog says "significantly reduces CPU overhead … benefiting CPU-bound titles". For a CPU-bound title behind a blocking present, that is a **throughput** candidate. Re-price it rather than dismissing it.

### If your own shim is what pins you to an old DXVK

Find the cheapest experiment that *discriminates* rather than confirms. On this project the shim's device-extension **stripping filter** (which hides `VK_KHR_present_wait`, `VK_KHR_present_id` and `VK_EXT_swapchain_maintenance1` from DXVK so a frame-generation swapchain does not deadlock) auto-enables itself by detecting the FG runtime DLL next to the shim. **So renaming that DLL turns the filter off with no code change** — deploy the new DXVK that way, and if it now boots, the filter is the blocker. Given that 2.6 reworked the swapchain around exactly those extensions, that is the leading hypothesis and it costs one run.

---

## §9 The presentation trade is THREE-way, not two-way — HDR is the third axis (2026-08-07)

§6 and §8 present the choice as **fps vs alt-tab**: exclusive fullscreen (`dxvk.allowFse = True`,
present method 0) is fast and breaks alt-tab; NVCP *"Prefer layered on DXGI Swapchain"* (present
method 1, `allowFse = False`) keeps alt-tab and costs ~20 fps. Both of those descriptions also
quietly assumed HDR kept working, because on this project it always had.

**It does not.** The user later took the third corner of the square — **present method 0 (native)
with `allowFse = False`**, plus per-application G-Sync set to *"Fullscreen and Windowed"* in
NVIDIA Profile Inspector (§8's route table already records that the present method itself is
per-app settable at ID `0x000802A5`; the G-Sync mode is per-app in Inspector too, and is not
exposed in NVCP). SDR ran fine and fast. **Enabling the game's HDR faulted the GPU** ~0.7 s after
the SDR→HDR `ResizeBuffers`: nvlddmkm Event 13 ×4 + Event 153, then `VK_ERROR_DEVICE_LOST` on
every DXVK submission for the rest of the process.

So the real matrix on DXVK + NVIDIA + Windows is:

| present method | `allowFse` | fps | alt-tab | VRR | HDR |
|---|---|---|---|---|---|
| 1 — layered on DXGI | False | −20% | ✅ | ✅ | ✅ (the driver owns the DXGI swapchain) |
| 0 — native | **True** | full | ❌ (DXVK documents this) | ✅ | ✅ (exclusive scanout — §6's ladder) |
| 0 — native | **False** | full | ✅ | ✅ (per-app G-Sync, windowed) | ❌ **GPU fault** |

**What to take from this:**

- **§6's ladder has a load-bearing "and ONLY under exclusive scanout" that is easy to read as a
  quality caveat.** It is not. Without exclusive scanout the native path can still *build* a
  correct scRGB presenter — DXVK will log
  `R16G16B16A16_SFLOAT / VK_COLOR_SPACE_EXTENDED_SRGB_LINEAR_EXT` — and then die presenting into
  it. **Creating an HDR swapchain and scanning one out are two different claims** (methodology
  §18).
- **The layered path was buying HDR too, and nobody priced that**, because HDR worked on both
  paths *while the driver owned the swapchain*. When you write down a configuration trade, list
  every feature that configuration is currently delivering, not just the one being argued about.
- **Before blaming your own present-path code on a native-path HDR fault, check what your stack
  hides from DXVK.** If anything in your shim filters device extensions (FG mode strips
  `VK_KHR_present_wait` / `VK_KHR_present_id` / `VK_EXT_swapchain_maintenance1`), verify the
  filter actually worked: DXVK's log lists what it *believes* it enabled, and
  `Present mode: … (dynamic: yes)` is a tell that it thinks it has swapchain_maintenance1.
  Stripping a name while leaving DXVK's feature struct chained creates a device with features
  enabled for extensions it does not have — undefined behaviour that a driver-owned layered
  swapchain can absorb and the real WSI need not. **Renaming the FG runtime DLL turns that whole
  filter off with no rebuild** (§8 already records this trick) — it is the cheapest discriminator
  you have.

---

## §10 🔴 §8 AND §9 ARE BOTH WRONG ABOUT VRR — and on some titles layering is not available at all (measured 2026-08-26, Ghost Recon Wildlands)

**Two corrections and one dead end, from a project that was abandoned over exactly this.**

### Correction 1 — VRR is gated on INDEPENDENT FLIP, not on the G-Sync profile

§9's matrix says **native + `allowFse = False` + per-app G-Sync "Fullscreen and Windowed" ⇒ VRR ✅**.
That row is false, and it was carried into a third project as prose before anyone re-measured it.

> **VRR needs DWM to grant the window INDEPENDENT FLIP.** Windows 11 grants that to **DXGI
> flip-model swapchains** — that is what its *"Optimizations for windowed games"* / VRR-for-windowed
> switch does, and it is why an ordinary borderless DXGI game gets VRR with **no per-app G-Sync mode
> set at all**. **NVIDIA's native Vulkan WSI does not produce a DXGI swapchain.** Its presents land
> in **composed flip**, and a composed-flip window never gets VRR whatever the profile says.

So the G-Sync application mode was never the gate, and *"set it to Fullscreen and Windowed"* is
harmless advice that fixes nothing. **The layered method is not merely one way to get VRR — it is
the only one**, because wrapping the Vulkan swapchain in a real DXGI flip-model swapchain is
precisely what it does.

⚠ Read the presentation mode with a frame profiler before believing any claim in this area,
including this one. §8's first instruction still stands and is still the cheapest thing you can do.

### Correction 2 — the trade is FOUR-way, and VRR is the axis §9 left out

| present method | fps | alt-tab | HDR | **VRR** |
|---|---|---|---|---|
| 1 — layered on DXGI, `allowFse=False` | −20% | ✅ | ✅ | ✅ |
| 0 — native, `allowFse=True` | full | ❌ | ✅ | ✅ (exclusive scanout) |
| 0 — native, `allowFse=False` | full | ✅ | ❌ GPU fault | ❌ **composed flip** |

§9 added HDR to §6's fps × alt-tab. This adds VRR. **When you write down a configuration trade, list
every feature that configuration is delivering** — §9 said that about HDR and then omitted VRR from
its own table two paragraphs later.

### The dead end: on some titles the layered method DEADLOCKS, and nothing app-side fixes it

Ghost Recon Wildlands on DXVK, NVIDIA 595.97, RTX 3090. With
**"Vulkan/OpenGL present method = Prefer layered on DXGI Swapchain"** the game **never presents a
single frame** — black screen, no `vkQueuePresentKHR` ever, in every configuration tried.

**The signature, from four self-written minidumps:**

```
ReShade `present` fires (frame 1 stamped)
vkCreateSwapchainKHR 3440x1440 -> VK_SUCCESS, 3 images
vkAcquireNextImageKHR           -> VK_SUCCESS, image 0
vkCreateDevice (caller d3d11.dll)      <- 198 ms later, a SECOND VkDevice
...silence. 0 presents, ever.

137 threads; ~29 blocked on the same ntdll SRW/condvar wait
  2-3 threads carry BOTH nvoglv64.dll AND DXVK's d3d11.dll, blocked at IDENTICAL addresses
  our shim: 0 threads      NGX/DLSS: 0 threads
  NVIDIA overlay (NvCamera64), RTSS: loaded, 0 threads
```

**Everything tried, and every one measured dead:**

| tried | result |
|---|---|
| present mode `IMMEDIATE` → `FIFO` (`dxgi.syncInterval 0 → 1`) | took effect; hang **byte-identical**, same instruction offsets, same 5375 ms |
| stripping `VK_KHR_present_wait` / `present_id` / `VK_EXT_swapchain_maintenance1` **names** | armed; still hung — **and it was not a real test**, see below |
| …plus clearing their **feature bits** and unlinking their **pNext structs** | fully armed (`cleared 3 feature bit(s)` every device); still hung. **Clean negative** |
| disabling the NVIDIA overlay | never reached — the overlay is on **0** blocked stacks |
| DXVK 2.5.3 vs 3.0.2 | **both** hang, on vanilla, with no mod installed |
| removing the entire mod | **the hang persists on vanilla DXVK.** This is the decisive one |

⭐ **The decisive measurement is the cheapest: reproduce on VANILLA DXVK with your stack absent.**
That was available from the first day and it is what finally ended the investigation — everything
after it was spent proving a negative that was already established.

**Guidance:**

- **Before promising VRR on a DXVK title, test the layered present method on the bare game.** It is
  a two-minute driver-profile toggle and it decides whether VRR is reachable at all.
- If layering hangs, **VRR is unavailable and there is no app-side workaround.** Say so early. The
  playable configuration is native/Auto — fast, alt-tabs, DLSS works, composed flip, no VRR.
- Do not spend runs looking for it inside your own mod. Four builds and five runs went into levers
  that a vanilla repro had already excluded.

## §11 INDEPENDENT FLIP WITHOUT THE DRIVER SETTING — the one route §8 and §10 both missed (theory, 2026-09-04)

§8 surveyed every route to VRR and closed them all; §10 corrected it to *"layering is the only
one"*. **Both surveyed things that CONFIGURE the existing presenter. Neither considered REPLACING
it**, and that is the route that is left.

### Restate the gate precisely, because it names the fix

§10's finding: **DWM grants independent flip to DXGI flip-model swapchains. NVIDIA's native Vulkan
WSI does not produce one, so its presents land in composed flip and never get VRR.**

Read as a requirement rather than a verdict, that says nothing about *who* must create the DXGI
swapchain. NVIDIA's "layered on DXGI" does it inside the driver — and charges ~20% fps for it,
by a mechanism §8 already identified: **the layered present blocks the thread that submits GPU
work** (byte-scan of DXVK 2.5.3 finds no presenter thread), giving ~82% GPU utilisation at a
CPU-bound ceiling.

**An add-on can create that swapchain itself, and present from its own thread.**

### The design

1. Hook `vkQueuePresentKHR` in the shim — **already built** for the FG stack.
2. Copy (or export) the finished image into a **shared NT-handle texture**
   (`VK_KHR_external_memory_win32`, `D3D12_RESOURCE` / `D3D11_RESOURCE_MISC_SHARED_NTHANDLE`).
3. Present it through **our own `DXGI_SWAP_EFFECT_FLIP_DISCARD` swap chain**, created on a D3D11 or
   D3D12 device we own, on the game's HWND, with `ALLOW_TEARING`.
4. Give DXVK a swapchain it never shows, or suppress its present entirely.

DWM then sees a genuine DXGI flip-model swapchain: **independent flip and VRR become available with
the NVCP present method left at native**, and the layered path's blocking present is never entered.

### Why this is not speculation

The hardest step is **measured, on this hardware**. `AC Origins DLSS + XeFG (DX12)` Phase 2 created
a **D3D12 swap chain on a D3D11 application's HWND** via
`xefgSwapChainD3D12InitFromSwapChainDesc` and presented through it — flat 2.000×, `result=SUCCESS`
every present, RTX 3090. *"Take over the present path from a foreign device on someone else's
window"* is a working capability, not a hope.

The copy is priced too: a **3440×1440 RGBA16F `CopyResource` measured 0.06 ms** on the same GPU, so
step 2 costs well under a tenth of the ~20% the layered path charges.

### The risks, in the order they will bite

| risk | why | mitigation |
|---|---|---|
| 🔴 **Two presenters on one HWND** | DXVK still creates a `VkSwapchainKHR`. **B33's Wildlands deadlock has exactly this signature** — a second `VkDevice` from `d3d11.dll`, then 0 presents ever | make DXVK's swapchain 1×1/hidden, or intercept `vkCreateSwapchainKHR`. **Prototype this FIRST; it is the whole risk** |
| Overlays | ReShade/RTSS/Steam hook whichever presenter they find | decide early whether the proxy sits above or below them |
| HDR | our chain needs `R10G10B10A2`+HDR10 or FP16+scRGB with `SetColorSpace1` | *easier* than DXVK's path — it sidesteps §9's native+`allowFse=False` GPU fault entirely |
| Pacing/latency | we own present, so we own frame pacing | an FG stack needs that anyway (`fsr3-fg-modding` §7) |

### Verdict

**Theoretically sound, and the only route that gets fps + alt-tab + HDR + VRR at once** — the four
corners §10's table shows no existing configuration reaching together. It also removes any
dependence on the NVCP setting, which retires B33's deadlock class by avoiding the code path
rather than fixing it.

⚠ **Confirm with a frame profiler, never by reasoning** — §8's first instruction stands. And run the
two-presenter prototype before anything else: if DXVK and the proxy cannot coexist on one HWND,
nothing downstream matters.

⭐ **The generalisable lesson, and why two sections missed it:** §8 and §10 both enumerated
*settings*. When every option in a survey is a way of configuring one component, the survey has
silently assumed that component. **Ask what happens if you replace it** — that option is never in
the settings dialog, so it never appears in a table built from one.
