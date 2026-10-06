# The DLSS-G NGX contract (Vulkan), from the 310.6 SDK headers and the 310.5 guide

Everything here is read off `C:\Claude\dlss-sdk\include\nvsdk_ngx_defs_dlssg.h`,
`nvsdk_ngx_params_dlssg.h`, `nvsdk_ngx_helpers_dlssg_vk.h` and the text of
`doc\DLSS-FG Programming Guide.pdf` (extracted 2026-09-09). Nothing below has run yet unless a
line says VERIFIED.

## Digest

- Newest: "Inputs, against FSR FG" (moved here from `SKILL.md` 2026-09-14), with what 310.1 actually did
  to each input.
- 🔴 corrections (2026-09-11 to 2026-09-14, from harness and game runs): layouts, `jitterOffset` (ignored
  by 310.1), `mvecScale` for raw UV, `multiFrameCount` (refused), `OutputDisableInterpolation` (never
  written), the Vulkan create helper's parameters, the queue lock, and the release snippet's banner.

## Feature id, capability, requirements

- Feature id: `NVSDK_NGX_Feature_FrameGeneration = 11`. The snippet is `nvngx_dlssg.dll`; the NGX
  core loads it from the app directory list given at `NVSDK_NGX_VULKAN_Init_with_ProjectID`, falling
  back to the driver's model store (`C:\ProgramData\NVIDIA\NGX\models\dlssg\...` — on this machine
  that is 310.9.0, "NVIDIA DLSS-G MFGLW").
- Capability block (`NVSDK_NGX_VULKAN_GetCapabilityParameters`, NGX-owned, the same block the SR
  path already reads): `FrameGeneration.Available`, `FrameGeneration.FeatureInitResult`,
  `FrameGeneration.NeedsUpdatedDriver`, `FrameGeneration.MinDriverVersionMajor/Minor`,
  `DLSSG.MultiFrameCountMax` (≤1 or absent = 2× only).
- `NVSDK_NGX_VULKAN_GetFeatureRequirements(instance, physicalDevice, &discovery, &req)`:
  `req.FeatureSupported` is a bitfield — 0 supported, 1 CheckNotPresent, 2 DriverVersionUnsupported,
  **4 AdapterUnsupported**, 8 OSVersionBelowMinimum, 16 HardwareSchedulingDisabled(?), 32
  NotImplemented (read the enum in `nvsdk_ngx_defs.h`); `MinHWArchitecture`, `MinOSVersion`.
- `NVSDK_NGX_VULKAN_GetFeatureDeviceExtensionRequirements(instance, physicalDevice, &discovery,
  &count, &names)` and the instance variant: the extensions the device MUST have been created with.
  The DXVK shim injects a fixed list at `vkCreateDevice` (push_descriptor, NVX_binary_import,
  NVX_image_view_handle for DLSS SR); whatever DLSS-G adds goes into that list after run 1 logs it.

## Create

```c
NVSDK_NGX_DLSSG_Create_Params c = { Width, Height, NativeBackbufferFormat /* VkFormat */,
                                    RenderWidth, RenderHeight, DynamicResolutionScaling };
NGX_VK_CREATE_DLSSG(cmd, creationNodeMask=1, visibilityNodeMask=1, &handle, params, &c);
```
- `params` = a FRESH `NVSDK_NGX_VULKAN_AllocateParameters` block, one per feature (the SR path
  crashed twice by passing the capability block — B21 in `dlss-modding`).
- Optional create-time keys: `DLSSG.ResourceAlwaysProvidedFlags` / `ResourceNeverProvidedFlags`
  (bitmask of `NVSDK_NGX_DLSSG_ResourceFlags_*`, lets the snippet skip VRAM),
  `DLSSG.UserInterfaceRecompositionEnabled` (needs hudless + UI/UIAlpha at evaluate),
  `DLSSG.AsyncCreateEnabled`, `DLSSG.Width/Height` (override the generic ones),
  `DLSSG.InternalWidth/Height`, `DLSSG.DynamicResolution`.
- 🔴 CORRECTED 2026-09-11 (read off the SDK in Stage D): the Vulkan helper `NGX_VK_CREATE_DLSSG` forwards
  width, height and back-buffer format ONLY. Unlike the D3D helper it never passes `RenderWidth`,
  `InternalWidth` or `DynamicResolution`, so the render size arrives per evaluate from the subrects.
- Recorded into a command buffer, submitted and fence-waited synchronously, under DXVK's
  submission-queue lock, exactly like the SR feature create in `dlss_vk.cpp`.
  🔴 CORRECTED 2026-09-12: a create from DXVK's present thread must NOT take the queue lock; the present
  path there holds none (`live-integration.md` §2).
- Formats: the guide's HDR recommendation is `VK_FORMAT_A2B10G10R10_UNORM_PACK32` with PQ; SDR is
  the swapchain's UNORM format. **scRGB / FP16 is called out as not suitable.** Run 1 tries
  B8G8R8A8_UNORM, A2B10G10R10_UNORM_PACK32 and R16G16B16A16_SFLOAT so the DLL answers this itself.
  🔴 VERIFIED 2026-09-10/14: through the SM86 bridge all three formats CREATE; R8G8B8A8 and A2B10G10R10
  EVALUATE (FP16 was never evaluated), and HDR goes through an HDR10 encode (`hdr.md`).
- VRAM (guide): ~272 MB 1080p, 489 MB 1440p, 725 MB 4K. `NGX_VK_ESTIMATE_VRAM_DLSSG` asks the
  snippet through the capability block's `DLSSG.EstimateVRAMCallback`.
  🔴 VERIFIED 2026-09-11: on 310.1 + SM86, ~500 MB per 3440x1440 feature, and it is not returned on
  release (`bug-catalog.md` B3).

## Evaluate (one call per generated frame)

```c
NVSDK_NGX_VK_DLSSG_Eval_Params e = { pBackbuffer, pDepth, pMVecs, pHudless, pUI, pUIAlpha,
    pBidirectionalDistortionField, pOutputInterpFrame, pOutputRealFrame, pOutputDisableInterpolation };
NVSDK_NGX_DLSSG_Opt_Eval_Params o;   // matrices, jitter, mvecScale, camera, flags, subrects, MFG
NGX_VK_EVALUATE_DLSSG(cmd, handle, params, &e, &o);
```
Each `NVSDK_NGX_Resource_VK` is an image view + image + subresource range + format + w/h +
`ReadWrite` (true iff the image has `VK_IMAGE_USAGE_STORAGE_BIT`), the same struct the SR path builds
in `resource_for()`. Layouts: the guide does not name one for Vulkan; the SR path hands everything
over in `VK_IMAGE_LAYOUT_GENERAL` and that is the starting HYPOTHESIS here.
🔴 VERIFIED 2026-09-12 (S6-015): `GENERAL` for the evaluate works. Transition each input from the layout
DXVK actually reports (the hudless was `SHADER_READ_ONLY_OPTIMAL`, not the predicted `GENERAL`) and
restore it afterwards (`live-integration.md` §4).

Per-frame `Opt_Eval_Params` the guide says "must be filled":
- `reset` (scene cut), `notRenderingGameFrames` (menu/video), `depthInverted`,
  `cameraMotionIncluded` (MVs contain camera motion — true for ACO's TAA vectors), `orthoProjection`
  (false), `colorBuffersHDR`.
- `mvecScale[2]`: pixel-space vectors → `{1/w, 1/h}`; already-[-1,1] → `{1,1}`; sign must match
  "current → previous" (the guide: *"the distance the object at that pixel would need to move to
  reach its position in the previous frame"*).
  🔴 VERIFIED 2026-09-11 (D6a): raw UV vectors (current minus previous) with `{-1,-1}` give output
  bit-identical to pixel vectors with `1/size`.
- `jitterOffset[2]` ("clip space jitter offset") — units to be confirmed against the SR path's
  pixel jitter (HYPOTHESIS: clip = 2·pixel/size).
  🔴 CORRECTED 2026-09-11 (D6c): 310.1 ignores it here: clip, pixel and zero jitter give bit-identical output.
- Matrices, row-major `float[4][4]`, **no jitter**: `cameraViewToClip`, `clipToCameraView`,
  `clipToLensClip` (identity without lens distortion), `clipToPrevClip`, `prevClipToClip`.
- `cameraPos/Up/Right/Fwd`, `cameraNear/Far/FOV(radians, vertical)/AspectRatio`,
  `cameraPinholeOffset`.
- `multiFrameCount` (1 = 2×) and `multiFrameIndex` (1..count), one evaluate per generated frame.
  🔴 CORRECTED 2026-09-12 (harness T2): the 310.1 snippet rejects any count above 1 with `InvalidParameter`
  (B5). Multi-frame on that model comes from executing its graph (`graph-executor.md`).
- Subrects default to full extent; `DLSSG.EvalFlags_UpdateOnlyInsideExtents` optional.
- Depth heuristics: `DLSSG.LinearizedDepth_Scale` (1.0), `LinearizedDepth_NearFarPartition` (600),
  `MinRelativeLinearDepthObjectSeparation` (40) — "most integrations do not need to modify these".

Outputs: `pOutputInterpFrame` (same format as the backbuffer, full resolution; the generated
frame), `pOutputRealFrame` (optional copy of the backbuffer with the snippet's debug overlay —
present THIS as the real frame if you want the overlay every frame), `pOutputDisableInterpolation`
(4-byte buffer; first byte true = do not show the generated frame this frame).
🔴 VERIFIED 2026-09-11/12: 310.1 never wrote `pOutputDisableInterpolation`: not offline on reset, normal or
`notRenderingGameFrames` frames, and not on 2,972 live evaluates.

## Presenting (the guide, §7)

- Present the generated frame as soon as the evaluate completes; present the retained real frame
  half a frame later, from a thread other than the render thread. Equal spacing between every
  presented frame; with MFG, all generated frames in order, then the real one.
- The snippet's debug overlay (dev builds; hotkeys `ctrl+shift+…`, a JSON keybinds file) draws onto
  `OutputReal` — it flickers if drawn only onto generated frames.

## Debug aids worth knowing before they are needed

- Registry `ngx_log_*.reg` files under `C:\Claude\dlss-sdk\utils` turn on NGX's own log window /
  file; `ngx_driver_onscreenindicator.reg` paints the DLSS/DLSS-G indicator.
- `DLSSG.UserDebugText` puts a string into the snippet's overlay.
- Dev DLL `lib\Windows_x86_64\dev\nvngx_dlssg.dll` (13.9 MB) has the visualisers (depth, hudless,
  MV resampling test, UI hints test); the rel DLL (7.5 MB) does not.
  🔴 CORRECTED 2026-09-13 (S6-019): the RELEASE 310.1 snippet the sm86 proxy bundles still draws a version
  banner (`NVIDIA DLSSG v310.1.0 ... VK ...`, rows 8-20) onto `OutputInterp` AND `OutputReal` on every
  evaluate, with 22 `cuda_font_kernel` launches (B13).

## Inputs, against FSR FG (moved from `SKILL.md` on 2026-09-14; worked example: ACO)

| Input | FSR 3.1.4 | DLSS-G | Where it comes from on ACO |
|---|---|---|---|
| Real frames (UI included) | `presentColor` at present | `pBackbuffer`, and `pOutputInterpFrame` in the SAME format | the private `src_image` copy the v2 present path already makes |
| Depth | device depth at the SR evaluate (prepare) | device depth at the present-time evaluate, `depthInverted` flag; internally linearised as `1/depth` | `fg_depth` (reversed-Z, synthesised by the MV decode) — must be COPIED at the SR evaluate so it survives to present time (HYPOTHESIS: a private copy is needed; the game reuses its depth) |
| Motion vectors | UV-space, scale `{-w,-h}` | **pixels, current → previous, at MV resolution**, `mvecScale` normalises to [-1,1] | the decoded MVs; same sign as the SR path, so `mvecScale = {-1/w, -1/h}` if they are UV-space (HYPOTHESIS: sign) |
| Jitter | SR jitter | `jitterOffset[2]` "clip space" | the TAA cbuffer shadow the SR path reads |
| HUD-less | `HUDLessColor` | `pHudless` — must equal the backbuffer for every non-UI pixel | the MRT hudless scratch ring (mode 7), unchanged |
| UI | (none, FSR subtracts) | optional `pUI` (premultiplied RGBA) or `pUIAlpha` — with hudless, enables UI Recomposition (`DLSSG.UserInterfaceRecompositionEnabled`, create-time) | not produced today; the composite draw could emit it as a third MRT (HYPOTHESIS) |
| Camera | near + vertical FOV | `cameraViewToClip`, `clipToCameraView`, `clipToPrevClip`, `prevClipToClip`, pos/up/right/fwd, near/far/FOV/aspect — "must be filled", matrices WITHOUT jitter | ACO binds its camera matrices in CB1 and `worldViewProjPrevFrame` in CB3 at the TAA draw (`capture.cpp` already fetches both for the MV decode) |
| Frame ID | `frameID` +1 per frame | optional `DLSSG.BackbufferFrameID` +1 per real frame even while FG is off | the v2 pending frame id |
| HDR | scRGB FP16 accepted, needs `minMaxLuminance` | **scRGB is explicitly NOT accepted**; recommended HDR10 in `VK_FORMAT_A2B10G10R10_UNORM_PACK32` | ACO presents FP16 scRGB (fmt 97) in HDR → HDR needs a PQ10 conversion pass in and out (HYPOTHESIS; SDR first) |
| Multi-frame | 1 generated frame | `multiFrameCount` 1..`DLSSG.MultiFrameCountMax`, one evaluate per generated frame | 2× only until the cost is measured |

Optional-but-useful: `DLSSG.OutputReal` (DLSS-G copies the backbuffer into it — the guide
recommends presenting THAT as the real frame, which is what the v2 path's private copy already
does), `DLSSG.OutputDisableInterpolation` (a 4-byte buffer the snippet sets when it wants the
generated frame dropped, e.g. its own menu detection), `DLSSG.NotRenderingGameFrames` (menus /
videos), `DLSSG.Reset` (scene cut — the SR path already finds the cut, B34).

🔴 CORRECTED 2026-09-14, row by row, from what ran (S6-005 to S6-028):
- **Depth:** VERIFIED that a private copy is needed. Each SR evaluate copies depth and motion into a
  packet (`frame-association.md` §4). The raw infinite `0.1/viewZ`, with an infinite projection, is what
  feeds DLSS-G (`live-integration.md` §1).
- **Motion vectors:** `{-1/w, -1/h}` would normalise UV a second time. The decode's raw
  current-minus-previous UV takes `mvecScale {-1,-1}`.
- **Jitter:** 310.1 ignores `jitterOffset`.
- **UI:** not needed. The hudless alone gives UI that does not warp; FSR's subtraction warped the overlay
  (`live-integration.md` §6).
- **HDR:** VERIFIED in game. Encode scRGB to HDR10 PQ for the feature and decode the generated frames
  back to FP16 (`hdr.md`).
- **Multi-frame:** 310.1 rejects `multiFrameCount > 1`; the graph executor delivers 3X and 4X exactly
  (`graph-executor.md` §5).
- **`OutputDisableInterpolation`:** never set by 310.1. Count it, do not honour it.
