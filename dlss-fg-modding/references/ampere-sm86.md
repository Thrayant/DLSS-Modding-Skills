# DLSS-G on RTX 30-series: the `dlssg_for_sm86` route

Source: https://github.com/sdli1995/dlssg_for_sm86 (first release 2026-09-07; README.en.md read
2026-09-09; the repo holds prebuilt binaries only, no source).

## Digest

- Newest: **"Upstream 0.3.0-0.3.3" (VERIFIED 2026-09-17)** — a rebuilt "bit-identical" kernel set that
  widens nothing, the architecture spoof explained, and the graph dependency that got fragile. Then "The
  Vulkan kernel bridge" (VERIFIED 2026-09-10, the fix for the create fault), "Upstream and forks" (read
  2026-09-10/12), "Optimized 0.2.4 kernels: exactly one is portable" (VERIFIED 2026-09-12).
- "What is validated" carries a 🔴 correction: the create fault is a failed CUDA module import, not code
  the caller cannot influence.
- The 0.3.x section carries a 🔴 on reachability: a newer model is now HARDER to adopt than in September,
  because upstream stopped publishing the dispatch graph.

## What it is

- A **proxy DLL** — `version.dll`, or `alternatives/winmm.dll` for games that do not import
  VERSION.dll — placed beside the game exe with `dlssg_sm86.ini`. ACOrigins.exe imports BOTH
  (VERIFIED with dumpbin 2026-09-09), and the mod already owns `dinput8.dll`, so `version.dll` is
  free.
- It intercepts the load of `nvngx_dlssg.dll` and, in the default `Mode=Bundled`, substitutes an
  **embedded DLSS-G 310.1 runtime** ("including its models and pipeline") plus an **SM86 backend**
  that supplies the kernels as a precompiled sm_86 cubin or as PTX the driver JIT-compiles
  (`KernelImage=Auto|PTX|Cubin`). First launch extracts to `%LOCALAPPDATA%\DlssgSm86\bundles\<id>`.
- It also does "capability reporting" — i.e. it is what makes the NGX side say the feature is
  available on an Ampere adapter. How (hooking the core's capability query, patching the snippet)
  is not documented.
- `MaxGeneratedFrames` 0–3 advertises up to 4× MFG; "the game chooses the actual count".
- Logs `loader_<PID>.jsonl` and `backend_<PID>.jsonl` under `dlssg_sm86\logs` — level 3 traces
  kernel creation and every evaluate. Read these beside the mod's own log on run 1.

## What is validated, and what is not

- VERIFIED by its author: RTX 3080 Ti, driver 591.86, **D3D12**, Honkai Star Rail, Cyberpunk 2077,
  Black Myth: Wukong. Reported gains: ~50 → 80 fps at 2×, ~150 at 4×. "Maximum observed channel
  difference 3/255 against fixed reference images; strict validation remains passed=false."
- **Vulkan: not mentioned in the README, and issue #5 "Vulkan Support" is open on the repo
  (read 2026-09-09).** The DLSS-G snippet has a Vulkan path (real games ship it — Indiana Jones,
  Doom: The Dark Ages, No Man's Sky) and the backend replaces CUDA-level kernels, which are
  API-agnostic in principle. **VERIFIED on ACO / DXVK 2.5.3 / driver 616.64 (runs 2–3):**
  - the proxy's hooks DO cover `NVSDK_NGX_VULKAN_*`: the loader log shows both `nvngx_dlssg.dll`
    requests (game folder, then driver store) redirected to the bundle, `backend_install status 0`,
    `image cubin_sm86`, `executed_on_sm86_hardware true`; the capability block reads
    `FrameGeneration.Available=1`, `FeatureInitResult=0x1`, `MultiFrameCountMax=1`;
  - `GetFeatureRequirements` is NOT spoofed — it still says `AdapterUnsupported`,
    `MinHWArchitecture 0x190` (Ada); informational, the create is not gated on it;
  - **the bundled 310.1 snippet faults inside `NGX_VK_CREATE_DLSSG`** (`0xC0000005`, an
    invalid-pointer READ at `nvngx_dlssg.dll+0x65119`, `mov rax,[rbx+0x10]; mov rcx,[rax]` in an
    entry-iteration loop), within 1 ms, before any `kernel_create` in the backend log, in every
    format tried (B8G8R8A8 first; the guard stops after one fault). Nothing the caller passes
    reaches that code: the SDK's Vulkan DLSS-G create has no queue or queue-family parameters.
    🔴 CORRECTED 2026-09-10 (S6-005, recorded here 2026-09-14): the backend log counts its NvAPI hooks and
    never sees Vulkan imports, so "before any kernel_create" meant nothing. A Vulkan tracer showed the
    snippet's first `vkCreateCuModuleNVX` returning `VK_ERROR_INITIALIZATION_FAILED` (-3); the fault is
    its cleanup dereferencing a null kernel descriptor. The caller CAN influence it: substitute the SM86
    module (the bridge below, `bug-catalog.md` B1).
  - a snippet that faulted there **deadlocks `NVSDK_NGX_VULKAN_Shutdown1`** at exit
    (`SleepConditionVariableSRW` forever) — skip NGX shutdown after a caught fault.
  Untried: `KernelImage=PTX` (unlikely to matter, the fault precedes kernels) and `Mode=Pinned`
  on NVIDIA's own 310.9.1 (expected to fall back to `0xBAD0000B`, since the spoof is what passes
  the adapter check). Both are one ini edit and one run.
  🔴 CORRECTED 2026-09-12 (harness T1): without the proxy, stock 310.9.1 initialises no DLSS-G at all on
  this GPU (`Available=0`, `0xBAD0000B`), so a Pinned 310.9.1 is not a route; the untried runs are moot.
- Frame timing, latency and long-term stability "not yet measured" by the author.
- Not mentioned: HAGS (Streamline's DLSS-G plugin requires hardware-accelerated GPU scheduling; the
  NGX snippet's own stance is unknown), Reflex, HDR.

## 🔴 Windows Defender

On 2026-09-09 Defender blocked `version.dll` (10,522,624 bytes, the repo's own file) on first read
as **`Trojan:Win32/Posilod.CA!cl`, severity 5**, and it could not be inspected at all (strings,
exports, imports all refused). `!cl` is a cloud/ML verdict; a packed proxy DLL that hooks
LoadLibrary and unpacks an embedded payload looks exactly like a loader trojan to such a
classifier, so a false positive is plausible — but nothing here can distinguish the two, and the
file is closed source. **The user decides whether it runs on their machine**; the mod must never
deploy it silently. If they accept it: a Defender exclusion for the game folder (and the extracted
bundle under `%LOCALAPPDATA%\DlssgSm86`), then the proxy + ini beside `ACOrigins.exe`.

The user accepted it on 2026-09-09 via Protection history → Allow (no path exclusion; the file
then read normally and the bundle extracted to `%LOCALAPPDATA%\DlssgSm86\bundles\77a3455e…`).
`version.dll` + `dlssg_sm86.ini` (`Level=3`) sit beside `ACOrigins.exe` by hand; `deploy.ps1`
neither installs nor `-Restore`s them.

## How it fits the mod's stack (VERIFIED 2026-09-09, runs 1–3)

- The NGX core the mod already initialises (`NVSDK_NGX_VULKAN_Init_with_ProjectID`) looks for
  `nvngx_dlssg.dll` in the game folder, then the driver store; the stack carries NVIDIA's own
  310.9.1 so the lookup is deterministic, and in `Bundled` mode the proxy redirects both loads.
- With the proxy absent (run 1): `FrameGeneration.Available=0`, `FeatureInitResult=0xBAD0000B`
  (`UnableToInitializeFeature` — the core loaded the snippet and the snippet's own init refused
  the adapter), every create refused in 0 ms. That is the baseline the proxy's effect is measured
  against; `FeatureSupported & AdapterUnsupported` is reported with or without the proxy.
- Required device extensions, from NVIDIA's own query: `VK_NVX_binary_import`,
  `VK_NVX_image_view_handle`, `VK_KHR_buffer_device_address`, `VK_KHR_push_descriptor`; instance:
  `VK_KHR_get_physical_device_properties2`. The shim injects all four; DXVK 2.5.3 already enables
  the `bufferDeviceAddress` FEATURE in its `Vulkan12Features`, it only omitted the extension name.
- The proxy's `[Debug] MarkGeneratedFrames=1` paints "FG n/m" on generated output — a free
  liveness instrument for the first image run, still unused because no create has succeeded.
- With `version.dll` present, the bundled 310.1 snippet and `sm86_backend.dll` are loaded into the process
  on every launch, whether or not anything creates the feature (VERIFIED run 4): inert without a create.

## The Vulkan kernel bridge — VERIFIED 2026-09-10 (S6-005, a Codex session; recorded here 2026-09-14)

- **What it does.** The worked example's `src/dlssg_sm86_vk.h` adapts NGX's Vulkan proc-address callbacks
  and intercepts only `vkCreateCuModuleNVX`. For a module the backend's table maps, it substitutes the
  installed SM86 cubin, preserving every other field including `pNext`; unmatched modules pass through
  unchanged. It reads the user's installed backend resources in memory: nothing third-party is committed,
  and the proxy stays installed for its redirection and capability hooks.
- **Exact profile, hash-pinned before any private offset is used** (a different runtime or backend declines):

  | file | size | SHA-256 |
  |---|---|---|
  | bundled `nvngx_dlssg.dll` 310.1 | 7,596,088 B | `c989c0ebd9cd21dbf3db0becd857aa1f218068d94da371d924331a6f0fb97525` |
  | `sm86_backend.dll` | 2,518,016 B | `dfb6d0fdea20159a1f0d9a0cd34f25bd4fe2fbf29ec39dee281e63276632ad89` |

  The backend table sits at RVA `0x414C0`: 72 records of 24 bytes (runtime RVA, cubin id, PTX id, reserved,
  name pointer). RCDATA 1000-1071 are cubins, 2000-2071 PTX. Only the cubin route has been run.
- **Evidence.**
  - Harness: a 3440x1440 create in 18.9 ms with 28 substitutions.
  - A synthetic 640x360 moving rectangle: generated centroids 243.5 / 251.46 / 259.45 against the
    expected midpoints 243.5 / 251.5 / 259.5.
  - Game (S6-005): creates in B8G8R8A8 (22 ms), HDR10 (23 ms) and FP16 (20 ms), 84 substitutions, every
    release clean.
- The capability block says `Available=1` while `GetFeatureRequirements` says `AdapterUnsupported`. The
  requirements query does not predict a create through the bridge.
- **Not a snippet deadlock:** a sandboxed harness run that timed out at shutdown was sitting in
  `NvTelemetryAPI64.dll` → `nvapi64.dll`, and the same run outside the sandbox exits cleanly.
- **Independently corroborated 2026-09-12:** the SilyNoMeta fork (v310.9.1-9) carries the same
  `VK_NVX_binary_import` / `vkCreateCuModuleNVX` machinery. It is a Detours-based process proxy, so it does
  not compose with an add-on that calls NGX itself: two interceptions of `vkCreateCuModuleNVX` collide.

## Upstream and forks — read 2026-09-10 and 2026-09-12 (binaries inspected as data, nothing executed)

- **Native 0.2.3 / 0.2.4** (sdli1995): a native C++ D3D12 host, still on the 310.1 model. Its 13 Vulkan
  exports all alias one RVA that returns `0xBAD00004` immediately — stubs. The roadmap leaves Vulkan for a
  future version. Its 144 legacy SM86 resources are byte-identical to the installed backend.
- **0.2.4 carries the dispatch graph** (RCDATA 30001-30003) that `graph-executor.md` executes.
- **`HardwareBilinear`** is approximate hardware bilinear sampling that CHANGES generated pixels, SM86 only
  (upstream ships it off, the SilyNoMeta fork on). It is a GPU-time trade, not a latency setting, and it
  would break a bit-exact oracle.
- **SilyNoMeta fork** (v310.9.1-9): no `NVSDK_NGX_*` exports (it attaches to a process that already calls
  NGX), NVIDIA's stock 310.9.1 embedded bit-identical, and two 70-cubin SM86 packs that share no bytes with
  0.2.4 or the legacy backend. No source. Its X3/X4 temporal-placement fix is a no-op at 2X.
- **tB0nE fork:** a Wine/Proton `version.dll` loader fix only.

## Optimized 0.2.4 kernels: exactly one is portable — VERIFIED 2026-09-12 (harness sweep, S6-018 in game)

- **Census first.** On the Vulkan path 310.1 creates 68 CUDA modules. 29 are in the backend's RVA table
  (indices 39-67); 39 come from the snippet's own addresses (every DL network kernel). Table indices 0-38
  and 68-71 are never created at those addresses, so a substitution there is unreachable, not "identical".
- **The reachable 1:1 space is 58 trials:** only optimized modules 55 and 56 export `main_kernel`. The
  results: 4 IDENTICAL, 15 differ, 21 faulted or hung, 16 never launched, 2 create failed. The poison arm
  voided three of the four identicals (`methodology.md` §5). Substituting by RVA reaches the other 39
  modules, and every one differs or hangs.
- **Why, structurally:** optimized DL kernels declare flat 1-D blocks (`.maxntid N,1,1`) and 3-10x the
  shared memory, while 310.1 launches 3-D blocks (32x4x1, 4x4x16, ...). Upstream's 26-35% lives in a
  schedule this runtime does not run.
- **The one:** legacy kernel 66 (`main_kernel`, snippet RVA `0x724810`) ← optimized resource 3055 (cubin,
  12,448 B; PTX 4055). -0.152 ms, -4.2% of GPU time (median 3.471 vs 3.623 ms over alternated runs); in
  game 3.448-3.520 vs 3.593-3.661 ms.
- **Wiring:**
  - Apply the substitution before `NGX_VK_CREATE_DLSSG`: the runtime reads the kernel table while building
    its modules inside the create.
  - The asset is the user's own pinned 0.2.4 DLL, mapped with `LOAD_LIBRARY_AS_DATAFILE_EXCLUSIVE |
    LOAD_LIBRARY_AS_IMAGE_RESOURCE` so its DllMain never runs, and SHA-256 checked. An absent or wrong
    asset leaves the legacy kernel, logged, never fatal.
  - An ini key rolls it back.

## Upstream 0.3.0-0.3.3: a rebuilt kernel set that changes nothing, and a dependency that got fragile — VERIFIED 2026-09-17

Upstream moved 0.2.4 → 0.3.3 in three days. Re-audited read-only (binaries as data, nothing executed);
the worked example's `docs/DLSSG-UPSTREAM-2026-09-17.md` has the byte-level record. **Four findings, and
the order matters: the one that changed our repo is the last.**

1. **"Bit-identical rebuilt kernels" did not widen the reachable set — measured, not assumed.** 0.3.2
   rewrote the inference kernels and calls the whole optimized set bit-identical to official (0.2.4's was
   lossy, which is why only one kernel survived the sweep above). Re-running the SAME principled matcher on
   the rebuilt set gives **the same 226 (module, slot) trials, zero new trials, and the same two unique
   candidates**. And **both reachable kernels are byte-identical between 0.2.4 and 0.3.3** (cubin and PTX):
   3055→legacy 66 is the one already shipping, 3039→legacy 8 was rejected in 2026-09-12 and has not changed.
   59 of 63 images ARE new — all of them in the fused / shape-selected population. **Rebuilt images do not
   mean substitutable images; match on the PTX's own signature and let the oracle decide.**
2. **Their kernel table now names the fusions out loud.** The backend's optimized table (72-byte records,
   after the 72-entry stock table) carries entry names including `k_conv_fp16_nhwc_fused_up`,
   `k_conv1x1_pair_fused_up`, `conv_dl2_merge_pool`, `conv_dl2_reschain`, two variants per source slot, and
   **nine words of launch geometry per record** — which is the structural proof that these replace several
   graph operations, not one dispatch. ⚠ One field reads as a plausible source RVA and **contradicts the one
   pair verified in game**, so it means something else: the table's source mapping is NOT established from
   the bytes. Validate any decode against a known answer before believing it.
3. **The architecture spoof is a Streamline fix, not an NGX one.** 0.3.3 redirects `nvapi64.dll`'s
   `nvapi_QueryInterface` so `NvAPI_GPU_GetArchInfo` reports Blackwell to the game, because Streamline 2.x
   evicts `sl.dlss_g` inside `slInit` when the adapter is below AD100. Upstream's own doc: it **cannot**
   move the NGX core's `0xbad0000b`. That gate is the core comparing NVAPI's architecture against
   `NVSDK_NGX_GetGPUArchitecture` **exported by the snippet** — so the fix for a real gate is to make that
   export report the PHYSICAL architecture, which is what the proxy does. Useless to a direct-NGX caller
   with no Streamline; valuable as confirmation of which gate is which.
4. 🔴 **A newer model is now LESS reachable, and the schedule you already run may be, too.** 0.3.0 reverted
   from a self-built NGX host to proxying NVIDIA's own scheduler, so **no 0.3.x release carries a dispatch
   graph** — two RCDATA resources per proxy, `{runtime PE, backend PE}`, where 0.2.4 carried the model
   payload, the weight manifest and the complete graph. If your executor reads the graph from that asset at
   runtime (the worked example does, per create), its only sources are the user's installed copy and an
   `archive/` path in a repo whose owner has declared the work finished. **Verify the recovery path by
   downloading it and comparing hashes, name it in the failure message, and record it as a first-class row
   in the versions doc.** Also: 310.9's stock image kernels are sm_89 and cannot be created on Ampere at
   all, so a newer runtime needs upstream's replacement images as well as its schedule.

Upstream has also stated Vulkan support will not continue ("the wrapper layer's own compatibility is the
limit"), so a Vulkan route is now single-implementation again.
