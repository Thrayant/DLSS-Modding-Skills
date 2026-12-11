# The DLSS-G NGX contract (Vulkan), from the 310.6 SDK headers and the 310.5 guide

(2026-12-11: `C:\Claude\dlss-sdk` was deleted with the move to an AMD GPU; the headers are in `github.com/NVIDIA/DLSS`.)
Read off `C:\Claude\dlss-sdk\include\nvsdk_ngx_defs_dlssg.h`, `nvsdk_ngx_params_dlssg.h`,
`nvsdk_ngx_helpers_dlssg_vk.h` and `doc\DLSS-FG Programming Guide.pdf`, then checked against the 310.1
runtime in the harness and the game (S6-005 to S6-028). Lines marked VERIFIED ran; the rest is the
SDK's word.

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
- **310.9.16 additions (VERIFIED 2026-10-16, harness):** `DLSSG.LiteCandidateBlendingEnabled` = 1 is
  **preset C (FG Lite)** — a generated frame skips the DL2 network for `Kernel_BlendCandidatesFGLite`, -38%
  GPU on a 3090; it is read at create, so a change means a new feature. 310.9.16 logs a deprecation warning
  for the generic `Width/Height` the Vulkan helper writes: set `DLSSG.Width/Height` too. The "render
  preset" A/B is one boolean, UI recomposition; inside CreateFeature the driver's preset (DRS
  `0x10E41DF1`, which `= 3` also selects Lite) outranks the game's `DLSSG.UserInterfaceRecompositionEnabled`,
  which outranks the default (upstream's disassembly of the resolver, not re-derived here).
- The Vulkan helper `NGX_VK_CREATE_DLSSG` forwards width, height and back-buffer format ONLY. Unlike the
  D3D helper it never passes `RenderWidth`, `InternalWidth` or `DynamicResolution`: the render size
  arrives per evaluate from the subrects.
- Recorded into a command buffer, submitted and fence-waited synchronously. A create from DXVK's
  present thread must NOT take the submission-queue lock (that thread holds none; `live-integration.md`
  §2); the SR create on the render thread does take it.
- Formats: the guide recommends HDR10 PQ in `VK_FORMAT_A2B10G10R10_UNORM_PACK32` and calls scRGB FP16
  unsuitable. VERIFIED 2026-09-10/14: through the SM86 bridge B8G8R8A8, A2B10G10R10 and FP16 all create;
  R8G8B8A8 and A2B10G10R10 evaluate (FP16 never evaluated); HDR goes through an HDR10 encode (`hdr.md`).
- VRAM: guide ~272 MB 1080p, 489 MB 1440p, 725 MB 4K (`NGX_VK_ESTIMATE_VRAM_DLSSG`). VERIFIED on 310.1 +
  SM86: ~500 MB per 3440x1440 feature, not returned on release (`bug-catalog.md` B3). 310.9.16 returns it.

## Evaluate (one call per generated frame)

```c
NVSDK_NGX_VK_DLSSG_Eval_Params e = { pBackbuffer, pDepth, pMVecs, pHudless, pUI, pUIAlpha,
    pBidirectionalDistortionField, pOutputInterpFrame, pOutputRealFrame, pOutputDisableInterpolation };
NVSDK_NGX_DLSSG_Opt_Eval_Params o;   // matrices, jitter, mvecScale, camera, flags, subrects, MFG
NGX_VK_EVALUATE_DLSSG(cmd, handle, params, &e, &o);
```
Each `NVSDK_NGX_Resource_VK` is an image view + image + subresource range + format + w/h +
`ReadWrite` (true iff the image has `VK_IMAGE_USAGE_STORAGE_BIT`), the same struct the SR path builds
in `resource_for()`. Layouts (VERIFIED 2026-09-12, S6-015): `GENERAL` for the evaluate; transition
each input from the layout DXVK actually reports (the hudless was `SHADER_READ_ONLY_OPTIMAL`) and
restore it afterwards (`live-integration.md` §4).

Per-frame `Opt_Eval_Params` the guide says "must be filled":
- `reset` (scene cut), `notRenderingGameFrames` (menu/video), `depthInverted`,
  `cameraMotionIncluded` (MVs contain camera motion — true for ACO's TAA vectors), `orthoProjection`
  (false), `colorBuffersHDR`.
- `mvecScale[2]`: **NGX's direct DLSS-G wants the vectors in RENDER PIXELS** - raw UV (current minus previous)
  → `{-w,-h}`, pixel vectors (previous minus current) → `{1,1}`. The header's comment ("normalize ... [-1,1]") is
  Streamline's convention; passed to NGX it hands DLSS-G 1/size of the motion (B28; VERIFIED 2026-11-18 by a scale
  sweep, a sharp optimum at exactly the render size). Sign: "current → previous" (the guide: *"the distance the
  object at that pixel would need to move to reach its position in the previous frame"*). D6a's `{-1,-1}` = `1/size`
  equivalence holds - both were wrong.
- `jitterOffset[2]` ("clip space"): VERIFIED (D6c) that 310.1 ignores it — clip, pixel and zero jitter
  give bit-identical output. **310.9.16 too** (2026-11-08, harness replay of a world clip): jitter 0,
  `cameraFar` 1e7 and `cameraFOV` x1.10 each give bit-identical generated frames, the overrides confirmed
  in the evaluate parameters — so a picture fault on 310.9.16 is never these scalars. Re-test per runtime.
- **What 310.9.16 reads (VERIFIED 2026-11-18, ACO harness, DECISIONS §83):** the vectors (above); depth - with a
  sharp optimum, because it must be consistent with `clipToPrevClip` (x0.8 or x1.25 costs 20-38%, constant or
  previous-frame depth up to 3x, `depthInverted` wrong up to 4x); `clipToPrevClip`/`prevClipToClip` (identity,
  exchanged or transposed: up to +46% on parallax); the hudless (static HUD drags ~70% more without it). No effect at all:
  `cameraPos/Up/Right/Fwd`, `cameraMotionIncluded`, `jitterOffset`, `cameraFar`, `cameraFOV`; the depth heuristics
  are right at their defaults. Poison an input on content where it can act: a pure pan has no parallax, so depth and
  camera "change nothing" there.
- Matrices, row-major `float[4][4]`, **no jitter**: `cameraViewToClip`, `clipToCameraView`,
  `clipToLensClip` (identity without lens distortion), `clipToPrevClip`, `prevClipToClip`.
- `cameraPos/Up/Right/Fwd`, `cameraNear/Far/FOV(radians, vertical)/AspectRatio`,
  `cameraPinholeOffset`.
- **Preset B (310.9.x)** is one create-time boolean, `DLSSG.UserInterfaceRecompositionEnabled`
  (upstream dlssg_for_sm86 0.4.0 `docs/ARCHITECTURE.md`, `INSTALL.en.md`): the HUD-less colour and a
  separate "UI colour + alpha" plane (`DLSSG.UI`) are interpolated apart, so a static HUD is not dragged.
  Without a UI plane in the evaluate it is a no-op (upstream logs `preset_ineffective`). Preset C =
  `DLSSG.LiteCandidateBlendingEnabled`. 310.1 has neither.
- `multiFrameCount` (1 = 2×) and `multiFrameIndex` (1..count), one evaluate per generated frame.
  VERIFIED (harness T2): 310.1 rejects any count above 1 with `InvalidParameter` (B5); multi-frame on
  that model comes from executing its graph (`graph-executor.md`).
- Subrects default to full extent; `DLSSG.EvalFlags_UpdateOnlyInsideExtents` optional.
- Depth heuristics: `DLSSG.LinearizedDepth_Scale` (1.0), `LinearizedDepth_NearFarPartition` (600),
  `MinRelativeLinearDepthObjectSeparation` (40) — "most integrations do not need to modify these".

Outputs: `pOutputInterpFrame` (same format as the backbuffer, full resolution; the generated
frame), `pOutputRealFrame` (optional copy of the backbuffer with the snippet's debug overlay —
present THIS as the real frame if you want the overlay every frame), `pOutputDisableInterpolation`
(4-byte buffer; first byte true = do not show the generated frame this frame). VERIFIED: 310.1 never
wrote `pOutputDisableInterpolation` (offline on reset, normal and `notRenderingGameFrames` frames, and
on 2,972 live evaluates) — count it, do not honour it.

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
  MV resampling test, UI hints test); the rel DLL (7.5 MB) does not. But the RELEASE 310.1 snippet the
  sm86 proxy bundles still draws a version banner (`NVIDIA DLSSG v310.1.0 ... VK ...`, rows 8-20) onto
  `OutputInterp` and `OutputReal` on every evaluate, with 22 `cuda_font_kernel` launches (B13).
- On native D3D11 the separate DLSS-SR on-screen indicator (`ShowDlssIndicator`) costs 1-6 ms of CPU per
  evaluate (`dlss-modding` B11); keep it off for any measurement.

## Inputs, against FSR FG — what ran on ACO (S6-005 to S6-028)

| input | FSR 3.1.4 | DLSS-G | on ACO (VERIFIED) |
|---|---|---|---|
| real frame (UI included) | `presentColor` at present | `pBackbuffer`; `pOutputInterpFrame` in the same format | the v2 present path's private `src_image` copy (bit-exact in SDR, `frame-association.md` §6) |
| depth | device depth at the SR evaluate | device depth at the present-time evaluate, `depthInverted`; linearised internally as `1/depth` | the MV decode's infinite reversed `0.1/viewZ`, copied into a packet at each SR evaluate (the game reuses its depth), with an infinite projection (`live-integration.md` §1) |
| motion vectors | UV, scale `{-w,-h}` | current → previous, `mvecScale` → render pixels | the decode's raw current-minus-previous UV with `mvecScale {-w,-h}` since S6-081 (`{-1,-1}` before = 1/1720 of the motion, B28) |
| jitter | SR jitter | `jitterOffset` "clip space" | ignored by 310.1 |
| hudless | `HUDLessColor` | `pHudless`, equal to the back buffer outside the UI | the MRT hudless ring; FP16 scRGB in HDR |
| UI | none (FSR subtracts) | optional `pUI`/`pUIAlpha` for UI recomposition | not given; the hudless reduces HUD drag, but static HUD text still drags on fast turns (quest 26.8 at 4 deg/frame), so the mod's HUD lock rebuilds it (B30) |
| camera | near + vertical FOV | view↔clip matrices, `clipToPrevClip`, `prevClipToClip`, pos/axes, near/far/FOV/aspect, no jitter | observed from CB1/CB3 at the TAA draw (`camera-observation.md`) |
| frame id | `frameID` +1 | optional `DLSSG.BackbufferFrameID` | the v2 pending frame id; packets matched by queue order (`frame-association.md` §5) |
| HDR | scRGB with `minMaxLuminance` | HDR10 PQ in A2B10G10R10 (scRGB "not suitable") | encode scRGB → HDR10 in, decode generated frames → FP16 out (`hdr.md`) |
| multi-frame | 1 generated frame | `multiFrameCount` up to `MultiFrameCountMax` | 310.1 refuses > 1; the graph executor delivers 3X/4X exactly (`graph-executor.md` §5) |

Also: `DLSSG.OutputReal` (present it as the real frame, which the private copy already is),
`DLSSG.NotRenderingGameFrames` (menus, videos), `DLSSG.Reset` (scene cuts — the SR path finds them,
`dlss-modding` B34). `OutputDisableInterpolation` is never set by 310.1: count it, do not honour it.
