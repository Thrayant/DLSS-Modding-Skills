# DLSS on DXVK — load chain, vulkan-1 shim, NGX Vulkan backend, presentation

Worked example: `C:\Claude\AC Origins DLSS (DXVK)` (DXVK 2.5.3, dxvk-nvapi 0.9.2, NVIDIA 595.97 at the
time, RTX 3090, nvngx_dlss 310.6-310.9.1). Re-verify anything version-sensitive when one of those moves.

**Why DXVK at all, now:** not for DLSS's CPU cost — with NVIDIA's on-screen indicator off, native
D3D11 NGX costs 0.06-0.10 ms (B11). DXVK is the host for DLSS-G on this family (`dlss-fg-modding`)
and for games that simply run better on it. If neither applies, stay native.

## Contents
§1 load chain · §2 the vulkan-1 shim and async submit · §3 NGX Vulkan backend · §4 the startup-crash
family · §5 DXVK versions · §6 FSE, VRR, HDR · §6b silencing logs · §7 healthy-log checklist ·
§8-§11 VRR routes

## §1 The load chain — the basename rule
The first module loaded under a base name wins every later relative `LoadLibrary`. Working layout:

```
dxgi.dll         ReShade (game-facing DXGI), ReShade.ini [PROXY] ProxyLibrary=dxgi_dxvk.dll
dxgi_dxvk.dll    DXVK's dxgi, renamed
d3d11.dll        DXVK
nvapi64.dll      dxvk-nvapi
dinput8.dll      tiny proxy that STATICALLY imports nvapi64.dll (wins the basename race at init)
vulkan-1.dll     our shim (extension injection, async-submit bridge)
vulkan_real.dll  copy of the system loader
nvngx_dlss.dll   DLSS
dxvk.conf        dxgi.hideNvidiaGpu = False, dxvk.allowFse, dxgi.enableHDR, ...
```

- ReShade as `dinput8.dll` hooks only System32 D3D11 and never sees DXVK; as `dxgi.dll` with a
  ProxyLibrary it forwards to DXVK's dxgi and hooks `d3d11.dll` by bare name.
- An app-local `nvapi64.dll` alone loses to the game's early system NVAPI load; NGX then cannot query
  the GPU (B15). The static-import preload fixes it.
- `.def` export forwarders silently fail in MSVC: use `#pragma comment(linker,
  "/export:vkX=vulkan_real.vkX")`; ship the full ~265-export variant so overlays see a normal loader.

## §2 The vulkan-1 shim
- **Extension injection** (only if supported and absent, each logged): `VK_KHR_push_descriptor`
  (without it NGX calls a null `vkCmdPushDescriptorSetKHR` at feature creation), `VK_NVX_binary_import`
  + `VK_NVX_image_view_handle` (DXVK 3.0 stopped enabling them). If push_descriptor is unresolved at
  backend init, warn and fall back to NGX D3D11. `vulkan1_shim.log` existing is the liveness check.
- **RTSS kill switch:** DllMain sets `DISABLE_RTSS_LAYER=1` (B18).
- **Async-submit bridge (VERIFIED):** the safe protocol (`FlushRenderingCommands` → lock → submit)
  costs ~5.4 ms on the render thread because `FlushRenderingCommands` drains DXVK's CS thread
  (sub-timers: record 240 µs, **flush 5380 µs**, lock 24, submit 18). The bridge: the add-on Signals an
  `ID3D11Fence` with a marker value (`0x4C554D41'00000000`+, far above DXVK's timeline) after the
  producer copies and `Flush()`es; DXVK turns it into a timeline-semaphore signal on its real
  `vkQueueSubmit2`; the shim's hook spots the marker and injects the pre-recorded NGX command buffer
  right after that batch, on DXVK's own thread. Keep a FIFO of 8 pendings, drain all markers ≤ the
  highest seen, sync-fall-back only markers ≥ 4 evaluates old; export per-marker stats. Result:
  evaluate 5.8 → 0.22-0.88 ms.

## §3 The NGX Vulkan backend (`DLSS.cpp` `DLSSVkBackend`)
- Detect DXVK by QI'ing `IDXGIVkInteropDevice` off the D3D11 device; gate on vendor 0x10DE.
- `NVSDK_NGX_VULKAN_Init_with_ProjectID` on DXVK's own instance/physical device/device.
- **Defer NGX init to the first real use** (probe devices otherwise run ~8 Init/Shutdown cycles and
  churn CUDA state: intermittent `nvcuda64.dll` AV, B14 #3). State −1 on failure ⇒ D3D11 fallback.
- Per evaluate: `IDXGIVkInteropSurface::GetVulkanImageInfo` for each input; cached views cleared at
  feature recreation; a ring of command buffers + fences; barriers to GENERAL and back.
- **Queue discipline:** wrap feature create/release/shutdown in `LockSubmissionQueue` (they work on
  queue 0, which DXVK pumps); **never** wrap Init (0.5 s of cubin loading under the lock deadlocked a
  loading screen).
- Teardown: branch on the backend; `NVSDK_NGX_VULKAN_Shutdown1` under the lock, only if init succeeded.
- Headers: refresh NGX headers as one set (mixed generations redefine `Resource_VK_Type`).

## §4 "It crashes when I enable DLSS" — five causes
| signature | cause | fix |
|---|---|---|
| NGX log: failed to load `vkCmdPushDescriptorSetKHR` | push_descriptor not enabled | shim injection |
| NGX log: `vkCreateCuModuleNVX ... not available` | DXVK 3.0 dropped NVX | shim injection |
| ~2/5 runs, `nvcuda64.dll+off` ~1 ms after "CreateFeature ... waited"; ~8× init lines earlier | probe-device NGX churn | deferred init |
| hang on a loading screen with DLSS on at boot | queue lock held across Init | never lock Init |
| DXVK 3.0.x only, heap corruption moving between runs | NGX × DXVK 3.x interop | parked |
Intermittent crash + recent change = false conviction; demand several runs per configuration.

## §5 DXVK versions (2026-07)
- **2.5.3:** the only version that runs the full modded stack.
- **2.6.2 / 2.7.1:** vanilla is clean on ACO (SDR, HDR, every resolution modifier); the modded stack
  crashes and **the shim is the cause** (removing it stops the crash at the cost of the D3D11 backend;
  the crash reproduces with SR None). One shim defect found (extra FG queues reserved unconditionally),
  not sufficient. dxvk#5356 was an AMD-driver bug, never an NVIDIA one.
- **3.0.x:** vertex spikes below 100% even on vanilla (new compiler + descriptor heap on NVIDIA
  ≥595.84); NGX interop heap corruption; no real perf gain (the "+27%" was a different area).
- `dxvk.conf` accepts unknown keys silently and keys change between versions: grep the binary
  (`grep -aoE "dxvk\.[a-zA-Z]+" d3d11.dll | sort -u`). ("dxgi.tearFree" cost a day; it is `dxvk.tearFree`.)

## §6 Exclusive fullscreen, VRR, HDR (native Vulkan present)
```
Luma prevent_fullscreen_state=false → real FSE requests reach DXVK
+ dxvk.allowFse=True               → swapchain may go exclusive
+ DLSS actively evaluating at boot → NVIDIA auto-engages exclusive scanout (nothing app-side forces it;
                                     vkAcquireFullScreenExclusiveModeEXT is refused)
⇒ VRR works, and ONLY under exclusive scanout:
+ dxgi.enableHDR=True + SetColorSpace1(scRGB G10) from the mod (DXVK only switches on an explicit call)
⇒ HDR scanout; verify with DXVK's "Presenter:" block (R16G16B16A16_SFLOAT / EXTENDED_SRGB_LINEAR)
```
`allowFse=True` breaks alt-tab (DXVK documents it). The layered present method costs ~20% and keeps
alt-tab (§8-§10).

## §6b Silencing a shipping stack's logs
Your add-on and shims: your `#define`. ReShade: `[INSTALL] Logging=0`. DXVK: only the
`DXVK_LOG_LEVEL` env var, set from a DLL the game imports — and **verify the value against the
binary**: `none` is not in 2.5.3 (its tokens are trace/debug/error), so a "silenced" build kept writing.

## §7 Healthy-log checklist
ReShade.log: one "running through Vulkan on DXVK" for the real device, "deferred to first use" for
probes. Shim log exists with one line per injection. nvngx log progresses through "Loading NGXCubin
kernels" → `SetGPUArch` → cubins. DXVK log: injected extensions present; the Presenter block. Evaluate
cost flat 0.1-0.9 ms. **Indicator state logged.**

## §8 VRR without layering — every configured route is closed
Read the presentation mode first with PresentMon; if it already says independent flip, the third-party
tools have nothing to offer. Routes: NVCP present method (0 native/FSE, 1 layered, 2 auto; per-app via
Inspector `0x000802A5`); Special K (no Vulkan); DWM MPO registry keys (the wrong direction); window
stylers; dgVoodoo2; app-controlled FSE (refused). DXVK's own changelog flip-flopped on FSE (2.5.2
disabled, 2.5.3 opt-in): it is a genuine trade. The layered path's cost: its present blocks DXVK's
submit thread (2.5.3 has no presenter thread), ~82% GPU at a CPU-bound ceiling.

## §9 The trade is four-way (fps × alt-tab × HDR × VRR), measured
| present method | allowFse | fps | alt-tab | HDR | VRR |
|---|---|---|---|---|---|
| 1 layered | False | −20% | yes | yes | yes |
| 0 native | True | full | no | yes (exclusive) | yes |
| 0 native | False | full | yes | **GPU fault** | **no — composed flip** |
List every feature a configuration delivers before trading it.

## §10 VRR is gated on independent flip
Windows grants independent flip to DXGI flip-model swapchains; NVIDIA's native Vulkan WSI lands in
composed flip whatever the G-Sync profile says, so layering is the only configured route. On some
titles layering deadlocks (B33): test it on the bare game before promising VRR.

## §11 The route left: replace the presenter (theory, 2026-09-04)
Hook `vkQueuePresentKHR`, export the finished image through a shared NT handle, present it through
your own flip-model DXGI swapchain on the game's HWND from your own thread: independent flip with the
present method left native, no blocking layered present. Measured parts: a D3D12 swap chain on a D3D11
app's HWND ran at 2.000× (XeFG project); a 3440x1440 FP16 copy costs 0.06 ms. Risk: two presenters on
one HWND (B33's signature) — prototype that first.
