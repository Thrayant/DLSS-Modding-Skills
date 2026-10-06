# DLSS-G in HDR: an scRGB game through an HDR10 model path

Distilled from the worked example's Stage H (S6-025 to S6-028, 2026-09-14): `docs/DLSSG-HDR.md`,
`src/dlssg_hdr_vk.h`, `src/shaders/hdr_encode.comp`, `hdr_decode.comp`, and the harness's
`hdr_convert_test.h`. The game presents FP16 scRGB (`R16G16B16A16_SFLOAT`, `EXTENDED_SRGB_LINEAR`), and so
does its hudless.

## Digest

- §1 310.1's schedule does not change in HDR10; §2 the conversion passes; §3 a game that starts SDR and switches.
- §4 accuracy, cost and how to verify the encode in game; §5 open questions.

## §1. NVIDIA's HDR path changes nothing but the formats — VERIFIED 2026-09-14 (H1, H2)

- **The guide:** HDR input is HDR10 PQ in `A2B10G10R10_UNORM_PACK32`, and scRGB is "not suitable".
  310.1 CREATES a feature in both A2B10G10R10 and FP16 (S6-005), but only HDR10 was ever evaluated.
- **H1, harness:** the world replay was converted on the CPU to Rec.2020 PQ 10-bit at 203 nits paper white
  (BT.2408 reference white), with `colorBuffersHDR=1`.
  - All 4 evaluates succeed.
  - Dispatches, kernels, grids, blob sizes, all 187 internal images and every command event are identical to SDR.
  - No parameter byte depends on HDR. One byte that differed was a per-run reset value, shown by a second SDR control run.
- **The model reads PQ values as it reads sRGB values.** Its HDR output, decoded, differs from SDR on
  moving edges (PSNR 35.6-39.3 dB), with no artifact that SDR lacks.
- **H2:** the graph executor in A2B10G10R10 is bit-identical to the snippet (`VERDICT 4/4`); the poison arm
  at `time = 0.25` gives 1/4. Compare the PACKED bytes, not a decode.
- **A health-check limit:** round-tripping sRGB8 content through PQ10 moves up to 13/255 at the sRGB toe on
  saturated primaries (10-bit quantisation). That limits sRGB8 comparisons only; the live path never
  returns to sRGB8.

## §2. The conversion — VERIFIED 2026-09-14 (H3)

```
scRGB FP16 back-buffer copy + FP16 hudless
  -> Encode: Rec.709 -> Rec.2020 (BT.2087), x80 nits (scRGB 1.0 = 80 nits), PQ (ST 2084), 10 bit
  -> NVIDIA's feature and the executor in A2B10G10R10_UNORM_PACK32, colorBuffersHDR = true
  -> Decode, once per generated frame: PQ -> nits, /80, Rec.2020 -> Rec.709, into the FP16 ring image
```

- **The real frame never leaves FP16;** only generated frames pass through 10 bits.
- **Passes:** GLSL compute with a combined-image-sampler source (an immutable nearest sampler) and a
  storage target, a push constant for the size, 16x16 work groups. Descriptor sets are cached per
  (pass, source view, layout, target view) and freed BEFORE the views they name are destroyed.
- **Toolchain on Windows:** the Windows SDK's `dxc.exe` is built without SPIR-V (`SPIR-V CodeGen not
  available`). RenderDoc ships `plugins\spirv\glslangValidator.exe`. Embed the SPIR-V as a header.
- **Placement:** in the present command buffer, inside the evaluate's timestamps: two encodes before the
  evaluate, one decode per generated frame after it. A decode that cannot be recorded presents a duplicate.

## §3. The game may start SDR and switch mid-session — VERIFIED 2026-09-14 (S6-025 to S6-027)

- **Origins:** SDR first (fmt 37); HDR (fmt 97) ~8 s later, whatever the setting. Toggling HDR in the menu
  switches both ways, and one S6-027 session saw four switches.
- A feature and executor made in the first format serve nothing after the switch (`bug-catalog.md` B14).
- **Design:**
  - **The executor** keeps one output set per format. It creates a set on first use, swaps at the switch,
    and waits for a reset. Nothing is freed until shutdown, because earlier command buffers may still name
    the old set. A third format is declined.
  - **The live module** forces a counted reset when the model format changes.
  - **NVIDIA's snippet** evaluates only in its own feature's format; any other frame is a duplicate.
- Log the present format and the model format separately (the S6-025 decline line printed one as the other).

## §4. Accuracy, cost and verification — VERIFIED 2026-09-14

- **10-bit encode against a double-precision CPU reference:** 96.9% of codes exact, 3.1% off by one
  (float32 rounding), none off by more.
- **Round trip (in-gamut channels above 0.1 nits):** 10-bit median 0.31%, p99 1.30%. PQ kept in FP16 gives
  0.18% / 0.50% for +0.01 ms, because half precision in [0.5, 1) is four times finer than 1/1023.
  Decision: 10-bit in the live path, since executor parity was proven there; float PQ is the first A/B if
  banding is ever reported.
- **Pass cost at 3440x1440:** encode 0.065 ms, decode 0.058 ms (float PQ 0.073 / 0.063).
- **In game:** DLSS-G GPU 3.46-3.50 ms in HDR against 2.90-3.19 in SDR. The v2 copies are 0.078 / 0.073 ms
  (FP16 is twice the bytes). The passes explain ~0.19 ms; the rest is not attributed.
- **Verify the encode in game:** decode the executor's `OutputReal` from an F8 export and compare it with
  the presented FP16 frame. Result: mean luminance ratio 1.0002, per-pixel median 0.28%, p99 0.91%, which
  is the offline round trip. The hudless reads 0.991: the scene minus its UI.
- **An oracle that fails on bright channels** is probably the oracle (B21).

## §5. Open

- Generated frames read 3-7% darker than the present in F8 exports, in SDR as well (B17).
- Float PQ has not been needed, and FP16 model outputs have never been compared against anything.
