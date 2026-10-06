# DX11 / Luma Framework DLSS integration playbook

Verified in-game on Assassin's Creed Origins. Repo: `C:\Claude\dev\Luma-Framework`. Key files:

| File | Role |
|---|---|
| `Source/Core/dlss/DLSS.cpp` / `.h` | NGX wrapper, game-agnostic. D3D11 backend + Vulkan-on-DXVK backend (`DLSSVkBackend`). |
| `Source/Core/includes/super_resolution.h` | The SR interface game modules talk to (impl-agnostic; DLSS is one impl, FSR-SR another). |
| `Source/Core/core.hpp` | Framework core — compiled INTO each game's addon separately, so core edits only affect the game you rebuild. |
| `Source/Games/Assassins Creed Origins/main.cpp` | The hardened worked example (~2100 lines). Read it alongside this file. |
| `Source/Games/Dishonored 2/` | Closest *minimal* analog: deferred-context TAA replacement, inline same-frame evaluate. |
| `Source/Games/Final Fantasy XV/` | Has a "Decode MVs CS" — the MV-decode compute shader pattern. |

Game modules subclass `Game` and override hooks: `OnLoad`, `OnInit`, `OnInitDevice`,
`OnInitSwapchain`, `OnDrawOrDispatch` (or self-registered lean draw handlers — see §5),
`OnPresent`, `CleanExtraSRResources`, `OnDestroyDeviceData`. Custom per-device state goes in a
`GameDeviceData` subclass.

**Framework gotchas that bite EVERY new game module — handle in the first hour:**
- Base `GameDeviceData` has **no virtual destructor**. If you add com_ptr members and don't
  override `OnDestroyDeviceData`, every device teardown leaks all of them.
- Override `CleanExtraSRResources` — it must free every private texture AND clear every cache
  that references them (output-history rings, SRV caches), or toggling SR off/on uses stale
  handles.
- ReShade creates several short-lived **probe devices** per launch (WARP/feature-level probes,
  D3D10 devices with null immediate context). They fail shader creation ~160 times, fire
  compat asserts, and never render. Log the device pointer everywhere; only the device that
  gets a swapchain and deferred contexts is real. Never run expensive init for probes (see the
  deferred-NGX-init pattern in dxvk-vulkan.md — a real intermittent crash came from this).
- If the game has no `Settings.hlsl`, every shader-define falls back to C++ defaults silently —
  check what `POST_PROCESS_SPACE_TYPE` etc. resolve to instead of assuming.

## §1 Recon: find the TAA pass and get ground truth

1. Build the game module in DEVELOPMENT config. Use Luma's **"Dump Trace to File"** (overlay →
   Captured Commands tab) on a representative gameplay frame (not a menu). Trace line format:
   `type=Shader | PS=0xHASH | ... | SRVn(hash,fmt,WxH) | RTVn(...)`.
2. Shortlist TAA candidates: a full-res color draw sampling {current color, a history/
   accumulation texture, motion-looking data, depth}. TAA is usually one of the last few
   full-screen passes before post/UI.
3. Dump the candidate's `.cso` and run `fxc /dumpbin` (exact command in tools-reference.md).
   The reflection block prints the developers' own binding names. ACO's TAA (`PS 0x067B4D18`):

   | Slot | Reflection name | Format (SDR) | Meaning |
   |---|---|---|---|
   | t86 | TemporalAA_Color | R8G8B8A8_UNORM | pre-resolve jittered color → DLSS source |
   | t87 | TemporalAA_Motion | R8G8B8A8_UNORM | PACKED motion vectors (not color!) |
   | t88 | TemporalAA_Depth | R32_FLOAT | linear view-space depth |
   | t89 | TemporalAA_ResponsiveAA | R8_UNORM | responsive/bias mask |
   | t90/t91 | *Accumulation | | history — DLSS doesn't need these |
   | CB5 | TemporalAA_cbuffer | | f[4..5]=FullResSize f[6..7]=FullResSizeInv f[8..9]=LowResSize f[10..11]=LowResSizeInv f[12..13]=SubPixelJitter (pixels) |

4. **Read the shader body**, not just the header. Three things live in the disassembly that you
   cannot get anywhere else:
   - The **MV decode arithmetic** (§3) — copy it verbatim into your decode CS.
   - The **history sampling convention** (`uv - motion` vs `uv + motion`) — determines your MV
     scale signs.
   - **Special-case branches** — ACO's TAA had a far-depth branch reprojecting sky via camera
     matrices instead of the MV texture (cb1[57..60] ClipXYZToWorldPos ×
     cb3[12..15] worldViewProjPrevFrame). Miss such a branch and you inherit its bug class (B4).
5. Record every finding with its evidence in the project log. You WILL need to re-verify all of
   it in HDR later (§6) — a table makes the diff trivial.

## §2 Replace the TAA draw (DLAA path)

**Architecture:** intercept the draw whose PS hash == TAA hash → capture inputs → skip the draw
(or let it run and overwrite, §5) → evaluate DLSS later on the immediate context → copy DLSS
output into the game's TAA output texture, so every downstream pass reads "TAA output" none the
wiser.

**Why the delay:** engines record TAA on **deferred contexts** (worker threads); NGX D3D11
evaluates only on the **immediate context**. So capture at draw time queues a pending evaluate;
the flush happens when the immediate context executes the command list that contained the TAA
draw (`OnExecuteSecondaryCommandList` — compare list pointers; `FinishCommandList` on worker
threads must only *swap markers*, never flush — flushing there froze the game). `OnPresent`
remains a last-resort flush for the DLAA path only.

**The two capture laws** (violating either produced weeks of ACO bugs):

1. **Snapshot inputs into private stable textures at the draw position, in the same command
   list.** The engine reuses/ping-pongs every resource; a raw pointer captured now is someone
   else's data by evaluate time (B1). Pattern:

   ```cpp
   // At the TAA draw, on the RECORDING context (deferred or immediate):
   // 1. read current bindings
   ctx->PSGetShaderResources(86, 4, srvs);            // color/motion/depth/responsive
   ctx->OMGetRenderTargets(1, &rtv, nullptr);         // TAA output = where DLSS output must land
   ctx->PSGetConstantBuffers(5, 1, &cb5);             // identifies WHICH cbuffer object is bound (jitter comes from its shadow, §3)
   // 2. copy each input into a private texture owned by us, RIGHT HERE in the same list
   ctx->CopyResource(snapshot.color.get(), color_res.get());
   ctx->CopyResource(snapshot.depth.get(), depth_res.get());
   // 3. decode MVs NOW (the dispatch doubles as the freshness snapshot)  §3
   // 4. queue a PendingSREvaluate entry; DO NOT evaluate here
   ```

2. **Evaluate same-frame, at TAA's pipeline position.** Deferring to Present is one frame late
   AND your output copy clobbers whatever the game rendered into the TAA output texture after
   the TAA pass — distant water, the low-res post chain (B2: magenta bands, loading black
   screens, shimmer, all at once).

**Pipelined-engine hardening.** These are not optional refinements; a modern engine WILL:
- record frame N+1 on workers while frame N executes → one pending slot gets overwritten →
  **use a small mutex-guarded queue** (ACO: deque, max 3, with per-entry ready flags and
  aging-out after 2 presents);
- overwrite single-buffered snapshots before the pending evaluate consumed them → **snapshot
  ring** (ACO: 3 sets of color/depth/responsive/decoded-MV, ring index advanced under the same
  mutex at each capture);
- rotate the TAA output through several textures (ACO: period-3) and submit TAA(N+1) before
  the frame-N consumer → all pairing must be by **texture identity at execute time** (§4).

**Failure posture:** every step null-guarded; any missing binding → return without queueing →
the game renders its vanilla TAA frame. A capture bug must cost one soft frame, never a crash.

**Output delivery:** create `sr_output_color` (UAV-capable, format **copied from the TAA output
desc** — never hardcoded; this is what made HDR free later) and after evaluate,
`CopyResource(taa_output_texture, sr_output_color)`.

## §3 Inputs, one at a time

Bring-up order and the reason for it: **color+depth+jitter with zero MVs first** (expect: stable
image, ghosting on movement — that's HEALTHY for this stage; instability here means jitter or
staleness bugs, and you want those cornered before MVs add a second moving part). Then real MVs
(ghosting gone). Then bias mask (water/particles improve). One user run per step; each behind a
dev toggle (`test_use_decoded_mvs`, `test_use_bias_mask`, `test_flip_jitter_x/y`,
`test_dlss_linear_color`, …) surfaced in `DrawImGuiDevSettings` so isolation needs no rebuild.

### Jitter (the most dangerous input)

> 🔴 **Three questions, in this order, and each has its own failure mode.**
>
> 1. **Is it ARRIVING?** A `Map`/`Unmap` shadow is silently dead against a `DEFAULT` cbuffer written
>    with `UpdateSubresource`. DLSS then runs on a constant `(0,0)` and *blurs pleasantly* — it looks
>    like success. Watch all three write routes and carry a **liveness** counter that separates
>    "found the buffer, never saw it written" from "never found it". **B31.**
> 2. **Is the SIGN right?** It is the same decision as the motion-vector sign — NVIDIA require both
>    to share a direction system (guide §3.7.3.4). Flip `InMVScaleX/Y` for an engine and you must
>    flip the jitter with it. On a *symmetric* pattern the wrong sign is invisible in every still
>    frame and shows only as a fine wobble in motion. **B32.**
> 3. **Is the PATTERN any good?** Do not assume Halton. Log 16 *consecutive* frames (§23a) and count
>    the distinct positions. A 2-phase pattern caps how much DLSS can reconstruct no matter what
>    else you do, and it is not something an add-on can fix.


The failure mode is subtle — wobble/"parts of the image trying to move"/hitching that everyone
(including you) will misattribute to MVs or pacing (B5). Hard-won rules:

- The engine Map/Unmap's the jittered cbuffer from worker threads; you shadow the writes.
  **Never key the shadow on buffer-object pointer identity** — engines rename ONE
  `ID3D11Buffer` across unrelated data in a map-discard ring, and round-robin SEVERAL buffer
  objects for the same logical cbuffer. Both happened; the first fed DLSS denormal garbage as
  jitter, the second fed it 4-8-frame-stale jitter.
- **Fingerprint the layout before accepting a write** (fields verified from reflection):

  ```cpp
  static bool LooksLikeTAACbuffer(const float* f)
  {
     // FullResSize (f[4..5]) x FullResSizeInv (f[6..7]) ≈ 1, same for the LowRes pair,
     // and |SubPixelJitter| (f[12..13]) <= 8. False positives: practically impossible.
     auto rec_ok = [](float a, float inv) { return a > 8 && a < 20000 && fabsf(a * inv - 1.f) < 0.01f; };
     return rec_ok(f[4], f[6]) && rec_ok(f[5], f[7]) && rec_ok(f[8], f[10]) && rec_ok(f[9], f[11])
         && fabsf(f[12]) <= 8.f && fabsf(f[13]) <= 8.f;
  }
  ```
- **Per-buffer-object shadow table** (ACO: 16 slots): adopt any write-mapped buffer whose
  ByteWidth matches the TAA cbuffer's (learned at first capture), validate by fingerprint at
  Unmap, read the shadow of the buffer *actually bound* at capture time. Keep a global
  last-known-good as fallback + a rate-limited "jitter fallback" warning — a nonzero steady rate
  of that warning IS a bug (one frame of another thread's jitter per occurrence).
- Put a **negative cache** in the Map hook (direct-mapped array of rejected buffer pointers;
  benign races acceptable) — engines map cbuffers at enormous rates and per-map descriptor
  queries are a measurable tax at all resolutions.
- Sanity-check semantics once: jitter values must CHANGE every frame, cycling a small sequence
  (ACO: 8-phase). Identical across frames = stale shadow. Denormals (1e-43) = garbage accepted.
  Units: ACO's field was already in pixels — a leftover UV→pixel conversion on it was one of the
  first-day bugs.

### Motion vectors

- If the game packs MVs (ACO: two 12-bit values in RGBA8: `X12=(R8<<4)|(G8>>4)`,
  `Y12=((G8&15)<<8)|B8`, `v=clamp(X12/2047 - 1, -1, 1)` with 2047=zero, then
  `motion_uv = sign(v) * v^4 * 0.2`), write a decode CS to R16G16_FLOAT UV-space. The decode
  arithmetic appears VERBATIM in the TAA disassembly (ACO: three identical occurrences).
  Register it via `native_shaders_definitions` ("Convert MVs CS"; FFXV precedent). Dispatch at
  the capture position into the snapshot-ring's MV texture.
- Convention: game samples history at `uv - motion` ⇒ `mvs_x/y_scale = -render_w/-render_h`
  hands DLSS its expected "previous − current, in pixels" unchanged. Verify against the
  disassembly, don't assume.
- Replicate any far-depth/sky branch (needs depth + the camera cbuffers, all bindable at the
  dispatch site) or panning smears the sky (B4).
- Keep a 1×1 zero-MV fallback texture for frames before the CS compiles (Luma compiles custom
  shaders asynchronously at boot).

### Depth, exposure, mask, color-space

- Depth: feed TAA's own depth input. DLSS tolerated ACO's linear view-space (non-[0,1]) depth
  fine — but `inverted_depth` must match the ordering (larger=farther ⇒ false). It drives
  silhouette motion dilation; the wrong flag produced patchy dragging around moving characters.
- Exposure: 1×1 FP32 texture, constant 1.0 for post-tonemap input.
- Bias mask: game's responsive-AA texture → NGX `pInBiasCurrentColorMask`, snapshotted like the
  rest. Fixed ACO's flat wrong-colored sea band.
- `settings.hdr` = "input is linear". 8-bit post-tonemap ⇒ false. Note Luma's own display
  composition can fight you here: a composition pass expecting a linearized swapchain will
  darken/crush a plain UNORM SDR game — ACO ships `force_disable_display_composition = true`
  for both modes (the game owns final encoding).
- `settings.render_preset` forwarding: check it actually reaches the NGX wrapper — ACO's preset
  dropdown was silently dead for weeks because the field was never forwarded.

## §4 True upscaling (render res < display res)

**Step 0 — verify the pipeline shape in-game; do NOT trust assumptions.** ACO at "70% Resolution
Modifier" reported FullResSize == LowResSize == 2408×1008 in CB5 and the NGX HUD showed
`2408,1008 -> 2408,1008`: the ENTIRE frame (TAA and all post) renders reduced, and one late pass
spatially stretches to display res (UI stays native). So naive TAA-position DLSS = DLAA at
render res + cheap stretch = blurry (B8). Log render vs output dims at your evaluate from day
one — it's one line and it catches this class instantly.

**Step 1 — find the real consumer.** One-shot diagnostic: log every draw that samples a
render-res texture onto a strictly-larger RT, keyed (PS hash, SRV slot), once per key. Then
**cross-check each candidate against its shader reflection** — stale leftover bindings produce
false positives in slots the shader never declares (this burned a whole round: the "t25 scene
consumer" didn't exist). ACO ground truth: UI-composite PS `0x0E86EA53` (SDR) /
`0x5410D34A` (HDR) — t87 = ONE trilinear sample of the TAA output (that sample IS the game's
upscaler), t86 = display-res UI overlay, then brightness encode.

### §4.1 The consumer may not be the pass the last game used — and the search space is CLOSED

Both AC mods take over a **UI-composite** pass whose single trilinear sample of the TAA output *is*
the game's upscaler. Ghost Recon Wildlands inherited that assumption and it was wrong: the matched
full-screen copy ran 360 times per interval at 1720×720 → 1720×720, with a `larger` counter — measured
from the *sampled texture's own* size, so a genuine negative rather than an unreachable one — flat at
zero for a whole session. **The real consumer was a different shader the mod did not name.**

**Do not hunt blindly, enumerate.** A D3D11 copy **cannot resize**: `CopyResource` requires identical
extents and `CopySubresourceRegion` copies a box 1:1. So the pass that stretches the frame is a
**draw or a dispatch**, and there is no third option. Scan both — the existing Step 1 diagnostic only
covers draws.

What Wildlands' scan found, and it is worth seeing how small these passes are:

```
SCALING DRAW: shader 0xC07F32E0 reads slot 0 1720x720 fmt=24 -> writes 3440x1440 fmt=28
SCALING DRAW: shader 0xC07F32E0 reads slot 1 1720x720 fmt=41 -> writes 3440x1440 fmt=28

    sample o0.xyzw, v1.xy, t0.xyzw, s12      // colour, at the DESTINATION's uv
    sample r0.x,    v1.xy, t1.xyzw, s10      // depth
    mov    oDepth,  r0.x
```

440 bytes. Colour **and** depth, both sampled at the target's own UV and both written out, so when
the target is larger the *sampler* does the upscaling. Take it over by creating the NGX feature
render → display and rebinding `t0`; the stretch collapses to a 1:1 sample and the depth write is
left completely alone.

**Bound the ratio — it is the concrete fix for the stale-binding false positives Step 1 warns about.**
A draw's SRV slots keep whatever the previous draw left bound whether this shader declares them or
not, so "strictly smaller in both axes" also matches every 4×4 colour LUT and 64×64 noise texture in
the frame. Wildlands' first scan spent **8 of its 10 finding slots on exactly that, inside two
seconds, and then stopped looking.** One multiply fixes it:

> **Nothing upscales by more than ~4× per axis** — DLSS's own most aggressive mode is 3× and a
> resolution slider bottoms out well above that — while every stale-binding false positive was under
> 1/25th. Require `src × 4 ≥ dst` on both axes.

**Design the scan so it survives to find anything:**

- **Gate on the game actually rendering below display resolution.** Publish the render size from the
  TAA draw's own output texture — the swapchain is display-sized whatever the game's ini says. At
  100% the scan never inspects a draw.
- **Query the render target FIRST.** In a reduced-res frame nearly every draw writes a render-res
  target, so the eight SRV queries only ever run for the handful already writing display-res.
- **A full-screen pass is ≤ 6 vertices and one instance.** Testing that first keeps the scan off the
  ~9 000 geometry draws a frame a modern engine issues.
- **Bound it twice** — a per-frame probe budget and a total-findings cap — so a mistaken gate costs
  a bounded number of COM calls rather than an unbounded one.
- **Subscribe to `dispatch` only when the key is on**, from `init_device` rather than `DllMain`
  (which runs under the loader lock, before an ini can be read). Subscribing to an event is what
  makes ReShade intercept it process-wide, so an always-on handler taxes every compute shader in the
  game forever to serve a switch that ships off.
- **Make it state its own null.** `scan: N display-res targets inspected, M named` separates *"the
  scaling is neither a draw nor a dispatch"* from *"the switch is off"* from *"the game is at 100%"* —
  three states that are otherwise the same empty log.
- **Report the CRC-32 ready to paste into your shader-extraction tool.** The point of the scan is to
  reach disassembly, so the next step is designed from bytecode rather than from another test run
  (§21a).

⚠ **Whatever it names, the pairing key still cannot simply be relaxed.** The redirect needs a *second
positive identification*, not a weaker one — on Wildlands the scan's own counters then showed
`known=0`, i.e. the pass samples the post chain's output rather than a TAA target, so the answer is
to track *that* texture the way TAA outputs already are. Never drop the requirement that the source
be a texture you watched something known write: that requirement is what stops the redirect reaching
the engine's final blit of the finished, UI-composited image into the swapchain.

**Step 2 — the takeover design** (final, after 10 rounds — the invariants are load-bearing):

- **At the TAA position** (below 100% only): record a *passthrough copy* (jittered pre-TAA color
  → TAA output texture) instead of running DLSS there, and mark the pending entry
  "upscale-mode". The game's post chain then processes the jittered low-res frame into the TAA
  output texture — which is exactly the input DLSS wants, *after* post.
- **Evaluate late** ("late-insertion DLSS"): flush the pending evaluate right before the
  command list containing the composite draw executes on the immediate context — source = the
  TAA output texture read live (now containing the completed post-processed low-res frame) →
  full-res `sr_output_color`.
- **Redirect the composite draw**: when a draw with the composite PS hash samples this frame's
  TAA output at the scene slot onto a strictly-larger RT, rebind that SRV slot to the full-res
  DLSS output SRV around the draw.
- **Pairing invariants** (each earlier alternative is DEAD — see B6's diagnosis narrative):
  - Pair consumer↔evaluate at **execute time by texture identity** — record which texture each
    consumer list samples; at its execute, flush the newest ready entry with output==that
    texture; drop only older *same-texture* entries; leave other-texture entries alone (they
    belong to a neighboring frame's composite).
  - Detect "is this SRV the scene" against a **history ring of distinct TAA output textures**
    (ACO rotated through 3), never against transient last-output or the pending queue.
  - `OnPresent` leaves upscale entries completely alone (a ready one at Present is NEXT frame's
    evaluate waiting for its consumer, not an orphan); age out genuine orphans after 2 presents.
- **Gating & degradation:** the whole redirect path is gated on the composite hash (cheap,
  computed per-draw anyway). Hash gone after a game patch → latch never sets → DLAA-at-render-res.
  At exactly 100% nothing engages → pure DLAA path. Uncapped menus render ~2× the composite
  rate → every-other-frame "drops" there are the game skipping composites, NOT a bug.

**Step 3 — mip LOD bias** must ship with upscaling or textures stay render-res soft (B9).
Luma machinery: `enable_samplers_upgrade` + `device_data.texture_mip_lod_bias_offset` applied to
anisotropic samplers in the sampler hooks.

⭐ **USE NVIDIA'S FORMULA. DO NOT INVENT A RAMP.** The DLSS Programming Guide specifies

```
bias = log2(render_height / output_height) - 1.0
```

and Luma already implements it as `SR::GetMipLODBias` (`Source/Core/includes/super_resolution.h`).
**Every Luma game module calls it — except ACO, which for a year shipped its own linear ramp**
`-3 * (1 - clamp(render_h/output_h, 0.5, 1.0))`, corrected 2026-08-08. The ramp under-biased
everywhere and the gap widened toward native:

| render scale | hand-rolled ramp | NVIDIA |
|---|---|---|
| 50% | −1.5 | **−2.0** |
| 67% | −1.0 | **−1.58** |
| 100% (DLAA) | 0.0 | **−1.0** |

The −1.0 at DLAA is the counter-intuitive one and it is not over-sharpening: **DLSS jitters and
accumulates across frames, so it resolves more detail than a 1:1 mip chain was ever built to
supply.** The ACO comment justifying 0 at native ("no bias, so no over-sharpening") was a
plausible-sounding assumption that the reference flatly contradicts — which is §A3 (read the
reference for its *cases*, not just its arithmetic) landing on a one-line constant.

Also note the ramp clamped its *input* at 0.5, silently pinning the bias for anyone running below
50% render scale. The formula needs no clamp; it is well-behaved at any ratio.

Framework trap: the `init_sampler` hook must be registered **unconditionally at
DLL attach** — game flags set in async `OnInit` arrive too late, the sampler map stays empty,
and the feature is silently inert (`registered_samplers=0` is the tell; this shipped broken once).
Too much negative bias = shimmer. Textures only — does nothing for particles (B10).

## §5 Performance (CPU-bound)

Two independent taxes; measure before optimizing (`LUMA_PERF_COUNTERS` pattern in
tools-reference.md):

> 🔴 **CORRECTED 2026-10-07: Tax 1 was NVIDIA's on-screen DLSS indicator.** With
> `ShowDlssIndicator` off, the native D3D11 evaluate costs 0.06-0.10 ms on Luma (ACO, RTX 3090);
> on, 1-6 ms. Everything in Tax 1 below was measured with it on. See `bug-catalog.md` B11.

**Tax 1 — NGX D3D11 evaluate internally syncs with the GPU.** Timer signature: per-evaluate cost
scales with scene weight (1.2 ms light → 6 ms heavy = GPU-backlog-proportional). GPU-bound it
hides in idle time; CPU-bound it collapses CPU/GPU pipelining (frame ≈ CPU+GPU instead of
max(CPU,GPU); the tell: GPU under-utilized AND CPU not maxed, simultaneously). Structural inside
nvngx_dlss's D3D11 layer — unfixable on ANY D3D11 runtime including DXVK's D3D11.
Mitigation: one `Flush()` on the immediate context when the frame's main rendering is fully
submitted (reduces backlog at sync time — measured: reduces the timer, barely moves fps, because
the damage is the rendezvous itself, not its duration). **Real fix: the NGX Vulkan backend on
DXVK** (evaluate = pure command recording) — see dxvk-vulkan.md. Post-fix: ~0.25 ms flat.

🔴 **CORRECTED 2026-09-04 — the diagnosis above is right and its ATTRIBUTION is wrong, which cost a
whole project.** The stall is not something `nvngx_dlss` does to you, and "Real fix: the Vulkan
backend" names the wrong cause. It is what happens to **the render thread's FIRST SUBMISSION of a
frame**; NGX's evaluate was merely standing where that lands.

Measured on a native-D3D11 game with the upscaler moved to our own D3D12 device (RTX 3090):
`ngx eval` **5.83 ms** on D3D11, our own `ID3D11DeviceContext4::Signal` **5.77 ms** in the same
position, and a **second Signal in the same frame 0.01 ms**. Same cost, different owner.

And DXVK's *safe* Vulkan submit path pays it too — §2's own sub-timers read **`flush 5380`** µs. What
actually bought the 0.25 ms was the **async-submit bridge**: joining a `vkQueueSubmit2` DXVK's own
thread was already making. **The fix is "never submit from the render thread"; the API is
incidental.** bug-catalog B11 carries the eleven-build elimination.

**Tax 2 — framework per-draw handler chains** cost ACO 15-20% CPU-bound fps. Measured facts:
ReShade's draw-event *emission* is cheap (no-op handlers = free at ~113-157 draws/frame);
Luma core's OnDraw/HandleDraw bodies were the entire tax. Shipping design:
- `LUMA_DISABLE_DRAW_HOOKS=1` compiles core's draw handlers out (dev builds keep them for trace
  tooling: guard is `#if !LUMA_DISABLE_DRAW_HOOKS || DEVELOPMENT`).
- The game registers its OWN lean draw+draw_indexed handlers: fetch private cmd-list data, check
  the PS hash against two small lists (TAA, composite), dispatch to CaptureTAAPass /
  RedirectCompositeAtDraw on match. 0.01 ms/frame measured.
- **The ordering trap that killed redesign v1:** `game->OnLoad` registrations run BEFORE core's
  (core.hpp ~15273 vs ~15297), so on shared events the game handler fires FIRST and reads the
  PREVIOUS event's derived state (pipeline hashes not yet updated for this bind). Draw-time
  reads are safe (hashes were written during earlier bind events); bind-transition-time and
  push-descriptor-time reads of hash state are NOT. Three diagnostic rounds (funnel counters →
  bind classification → exact-match counters at three observation points) were needed to corner
  this — that final probe's decision-table design is methodology §4's exemplar.
- Micro-hygiene worth keeping: hash-gate any per-draw COM queries; negative-cache Map-hook
  lookups; early-out core handlers when their feature flags are off.

Baseline sanity: Luma+lean handlers+SR None ≈ free (122 vs 121 fps measured). If YOUR integration
shows a gap with SR off, the tax is in a hook body, findable with the counters.

## §6 HDR

Boot-time detection, no live switching: `OnInitSwapchain` reads the backbuffer format —
`R16G16B16A16_FLOAT` ⇒ HDR else SDR. Keyed to the *game's* HDR toggle (it changes the swapchain
format), independent of the Windows desktop toggle.

Re-verify everything with an HDR trace (use a trace-mode `#define` that forces SR off for one
run so the capture shows the vanilla pipeline). ACO's HDR diff, as the template of what to check:
- TAA hash: SAME (`067b4d18`) — capture keeps engaging. Check yours.
- t86 color: became FP16 **linear** ⇒ `settings.hdr = true` now. Depth/motion/mask unchanged.
- All private textures MUST inherit formats from source/output descs (if you hardcoded UNORM
  anywhere, HDR breaks here — ACO needed zero code changes because of the copy-the-desc rule).
- The composite/upscale pass is a **DIFFERENT hash** in HDR (`5410d34a` vs `0e86ea53` — it bakes
  the output encoding). Same slot layout. Register both hashes; the redirect is format-agnostic.
- RCAS/sharpen passes need a paper-white scale in HDR (the 0-1 assumption breaks).
- Presentation chain on DXVK (FSE, SetColorSpace1, enableHDR) — dxvk-vulkan.md §6; and test HDR
  only in a config that can actually display it (B13's trap: trace mode disables DLSS which
  disables FSE which disables HDR scanout — the test config itself couldn't show HDR).

## §7 Ship & maintain

- One publishing-config addon in the game folder (project convention: keep a `.pre-<phase>`
  rollback copy until the next phase settles, then delete). Verify the post-build copy actually
  ran — ACO's failed silently; deploy manually and check timestamps. Watch for surprising
  TargetNames (ACO's addon really is named with a leading dash).
- Strip diagnostics per methodology §11. Keep gated: perf counters, VEH crash logger, trace-mode
  toggle. Keep always-on: rate-limited anomaly warnings (jitter fallback / starved consumer /
  stale drop) — your early-warning system for game patches.
- A sharpness slider, if wanted: NGX's own sharpening is deprecated (no-op on transformer
  presets) — add your own RCAS pass on the DLSS output with copy-back, which keeps it
  path-agnostic (DLAA and upscaling both inherit it with zero changes to the delicate paths).
- Sync the user's restore package (authoritative addon + all stack DLLs + a README of byte
  sizes). Update project memory with final state + any parked items with their retry plans.
