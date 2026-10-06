# DLSS integration bug catalog — symptom → diagnosis → fix

## Digest — moved here from SKILL.md's file map on 2026-09-09

Verbatim. These are the accreted one-paragraph summaries and corrections that used to sit in the skill's file-map table; the newest entries are usually the most important, and several correct older sections of this file. Read them before the section they name.

- 🔴 **CORRECTED 2026-10-07: B11 on native D3D11 was the DLSS ON-SCREEN INDICATOR (`ShowDlssIndicator`): on = 1-6 ms per evaluate, off = 0.06-0.10 ms, same build and spot. The entry's top block has the numbers; the bullet below is the older correction and rests on indicator-on data.**
- 🔴 **B11'S FIX LINE WAS WRONG AND IT COST A WHOLE PROJECT: the parenthetical "(NGX D3D12 would equally avoid it — evaluate is record-only there.)" is a HYPOTHESIS WRITTEN AS A FACT, and eleven builds falsified it. Record-only is necessary and NOT sufficient — the cost is being the render thread's FIRST SUBMISSION, so a fence you own prices identically to NGX's (`SIGNAL 5.77 ms`, second Signal in the same frame 0.01 ms). DXVK's safe submit path pays it too (`flush 5380` µs); the async-submit bridge is what wins.** **First stop when debugging any symptom.** B1–B32 with diagnosis narratives, not just fixes.
- 🔴 **B31 and B32 are the two whose symptom is "the mod works". B31: the jitter never ARRIVES — a `Map`/`Unmap` shadow is silently dead against a `DEFAULT` cbuffer written with `UpdateSubresource`, so DLSS runs a whole session on a constant (0,0) and blurs *pleasantly*. B32: it arrives with the WRONG SIGN, which on a symmetric jitter pattern maps the sample set onto itself and changes only which frame is told it is where — a fine wobble in motion, nothing when still, and no counter anywhere that can name it. Neither is in any shader: one is which CPU API wrote a buffer, the other is a convention inside NVIDIA’s DLL.**
- 🔴 **B24 and B25 are the two whose cause is NOT where the symptom points. B24: cutscene flicker at NATIVE res only, with every pairing counter at zero — the ENGINE issues no TAA resolve on 15-25% of cutscene frames, and what flickers is which half of its rotating output pair the composite read; the mirror of B6, and the counter that stays UNCHANGED after the fix is what names the bug. B25: a file-static "current device" pointer in a process where overlays create devices too — diagnosed from the fact that four crash reports carried four DIFFERENT fault addresses, which is a use-after-free where one repeated offset would have been a null deref. ⭐ Read B25's *Verify* section even if you never meet this bug: it is the worked example of confirming a mechanism from ONE user's log, on a machine you cannot reproduce on — by timing (the log ends 1 ms after the only event that arms the only dereference), and of the two ways the confirming instrument lied first. A LIVE-SET counter cannot see CHURN, and a true negative from a machine that never had the disease is not evidence against the defect.**
- **B22 and B23 are the two with no symptom at all, and both are what a PORT silently drops: B22, every cross-process contract the old framework was holding up (named kernel objects have no compile-, link- or load-time representative); B23, a stubbed seam nobody ever filled — because the fallback made "unknown" safe, and the fallback happened to be right on the machine it was written on.**
- 🔴 **B33 is the one that is not a bug in your mod AT ALL: the NVCP "layered on DXGI" present method deadlocks some titles - 0 presents ever, black screen, force-kill - and NOTHING app-side fixes it. Its first instruction is the cheapest measurement in the catalogue: REPRODUCE IT ON VANILLA DXVK WITH YOUR STACK ABSENT. One project spent four builds and five test runs proving levers dead after that repro was already on record.**
- ⭐ **B37 IS B36 CONFIRMED FROM A THIRD DIRECTION, for free, by an instrument built for a DIFFERENT SUBSYSTEM: an FG blend overlay lit up the whole frame border, and the tester independently attributed it to DLSS history on presets K/J without being asked. Two things follow. A FRAME-BORDER ARTIFACT UNDER FG HAS TWO CO-LOCATED CAUSES — FSR's outside-gates genuinely fire there (~7.8% of pixels under motion, and no FG-side fix reaches them: that region is outpainting) AND the K/J pan smear lives there too. Only one has a lever, the preset. And: WHEN YOU BUILD A WHOLE-FRAME VISUALISATION, SHOW IT TO THE TESTER WITHOUT SAYING WHAT TO LOOK FOR — the border finding, a "these were worst-case screenshots, not gameplay" correction, and this confirmation all came out of one free-text reply.**

Every entry was hit, root-caused, and fixed (or proven unfixable) on the ACO project. Entries
carry three parts: the **symptom** as a user would report it, the **diagnosis narrative** (how it
was actually cornered — often the most reusable part), and the **fix + verification**. The
physics behind these (resource reuse, pipelined recording, loader races, colorspace chains) are
engine-independent; expect the same bugs in different costumes.

When debugging: match the symptom here FIRST. If nothing matches, you have a genuinely new bug —
go to methodology.md and start a hypothesis ledger.

---

## B1 — Black screen when DLSS is enabled

**Symptom:** enabling DLSS blanks the scene (UI may survive).
**Diagnosis narrative:** inputs were captured as raw resource pointers at TAA-draw time on a
deferred context; the evaluate ran later (Present). By then the engine's resource
reuse/ping-ponging had repurposed those textures — DLSS was consuming someone else's data.
The tell: artifact severity varied with scene load (reuse pressure), and single-stepping
logic looked flawless because the code WAS flawless — the *data lifetime* was the bug.
**Fix:** snapshot color/depth/mask into private stable textures **at the exact draw position, in
the same command list**. Never carry raw game-resource pointers across time.
**Verify:** stable image across loading screens and heavy scenes (peak reuse pressure).
**This rule has NO safe exceptions on native D3D11** — "the evaluate reads it immediately, so a
snapshot is redundant" cost ACO an 8-round flicker hunt: NGX D3D11's CUDA-side reads are not
in-queue, so even a texture read "at the last moment" must be a snapshot (see B19).

## B2 — Purple/magenta band on distant water + black screen during loading + tree shimmer

**Symptom:** three seemingly unrelated artifacts. Distant sea renders as a flat wrong-colored
(magenta) band; loading/character screens go black; vegetation shimmers on disocclusion.
**Diagnosis narrative:** all one bug — the evaluate was deferred to `OnPresent`, one frame late,
and the DLSS→TAA-output `CopyResource` **clobbered everything the game rendered into that
texture after the TAA pass** (games render distant water and more of the post chain post-TAA;
the pre-TAA color holds a placeholder there — hence magenta). The unifying insight came from
comparing against Dishonored 2, which evaluates INLINE at the vanilla TAA position — the delta
was *when*, not *what*. One fix removed all three symptoms simultaneously (user-confirmed),
which is itself diagnostic: multi-symptom single-cause is common in pipeline-position bugs.
**Fix:** same-frame evaluate at TAA's pipeline position — flush the pending evaluate on the next
immediate-context `ExecuteCommandList` after the TAA list was submitted; Present stays as a
DLAA-only fallback. Gate the flush on the executing context being the immediate one — flushing
inside worker-thread `FinishCommandList` froze the game.

## B3 — Ghosting on foliage/anything moving

**Symptom:** trailing smears behind movers; worse at motion edges.
**Diagnosis:** zero, stale, or wrongly-scaled motion vectors. (Bring-up with intentional zero
MVs *expects* this — it's only a bug once real MVs are wired.)
**Fix:** decode the game's real MV texture (packing arithmetic is verbatim in the TAA
disassembly). Convention check: game samples history at `uv - motion` ⇒
`mvs_x/y_scale = -render_width/-render_height` gives DLSS its expected "previous − current in
pixels" unchanged. `-1/-1` scales are almost always wrong.
**Verify:** pan the camera past high-contrast verticals; strafe past foliage.

## B4 — Sky/far-distance smears while panning (rest of the image fine)

**Symptom:** exactly like B3 but confined to sky/very distant geometry.
**Diagnosis narrative:** the game's MV texture is simply *invalid* for far pixels — its TAA has
a far-depth branch (min-depth-of-3×3-neighborhood beyond a threshold) that ignores the MV
texture and reprojects those pixels via camera matrices (current clip→world × previous-frame
world→clip). Predicted from the disassembly BEFORE it was observed in-game — reading the whole
shader body pays off.
**Fix:** replicate the far-depth branch in the MV-decode CS (needs depth + the same camera
cbuffers; all bindable at the dispatch site). If the reprojection matrices carry per-frame
jitter, subtract the cur/prev jitter delta or distant gradients may moiré.

🔴 **DISPATCH THE DECODE AT THE TAA DRAW, ON THE GAME'S OWN (DEFERRED) CONTEXT.** This is not a
style choice, it is what makes the far branch possible at all: the camera cbuffers are bound on the
pixel stage *at that draw* and are gone by the time a displaced evaluate runs on the immediate
context. `PSGetConstantBuffers` there, `CSSetConstantBuffers` for your CS, three lines.

**No copying is needed and none should be built.** Engines write these with `Map(WRITE_DISCARD)`,
which on a **deferred** context is versioned into the command list — a binding recorded after the
write resolves to *that* version at `ExecuteCommandList`, the same property the colour/depth
snapshot copies already rely on. A second integration reached the opposite conclusion ("a dispatch
here would clobber the game's compute state"), moved the decode to the immediate context, and then
had to plan an entire private-cbuffer subsystem to get the far branch its inputs. The real answer
is to save and restore the compute stage around the dispatch — shader, SRVs, CBs, UAV, unbinding
the UAV *before* restoring — and dispatch where the data is.

⚠ **The far-depth branch is the single most-missed part of an ACO-class MV decode.** A from-scratch
derivation from the disassembly can reproduce the packing constant-for-constant and still miss it,
because a derivation only covers the questions you thought to ask, and "does this input have a
validity domain?" is not an obvious one. If a reference implementation exists and you are allowed
to read it, read it *as well as* deriving — for the cases, not the arithmetic.

## B5 — Image wobbles / "parts try to move" while standing still; hitching at native res

**Symptom:** at rest, patches of the image oscillate; feels like micro-hitching; DoF/motion-blur
OFF makes it *more* visible (blur was hiding it). User phrasing that should trigger this entry:
"parts of the screen trying to move", "seems like jitter is buggy" (the user was right).
**Diagnosis narrative — the two-stage hunt:**
1. Per-frame flow logging included the captured jitter VALUE as a frame fingerprint. It showed
   denormal garbage (3e-43) arriving from ~7 threads: the shadow accepted every write to a
   buffer *object* it had once identified — but the engine renames one `ID3D11Buffer` across
   completely unrelated constant data (map-discard ring). DLSS got random jitter on a large
   fraction of frames. Fix #1: fingerprint the LAYOUT before accepting a write
   (`Size×SizeInv≈1` twice + |jitter|≤8 — see the playbook for code).
2. Still wobbly below 100%: the fingerprint was keyed to a SINGLE buffer pointer, but the engine
   round-robins SEVERAL buffer objects for the same logical cbuffer across recording threads —
   the log showed the captured jitter IDENTICAL for 4-8 consecutive frames while the real
   sequence advances every frame. Fix #2: per-buffer-object shadow table (16 slots), adopting
   any write-mapped buffer of matching ByteWidth, fingerprint-validated at Unmap, reading the
   shadow of the buffer actually bound at capture.
**Meta-lesson:** counters said "60 captures/s ✓" — perfectly healthy-looking. Only logging the
*payload* exposed both stages. When staleness/corruption is suspected, log values, not counts.
**Verify:** captured jitter changes every frame, cycling the sequence; "jitter fallback" anomaly
streak silent in steady state.

## B6 — Flicker / "overlapping elements" / HUD blink — only below 100% render scale

**Symptom:** at reduced render scale, the image flickers a few times per second, like two frames
alternating; the NGX debug HUD itself may blink; "parts freeze for a split second and snap
back". Native res (DLAA) is clean.
**Diagnosis narrative (10 rounds — the DEAD list is the treasure):** the upscale path evaluates
late and must pair each frame's evaluate with *its* composite draw. Everything reasonable was
tried and falsified:
- *Single pending slot* — overwritten by frame N+1's worker-thread recording (HUD flicker #1).
- *Claim-by-record-order* — workers record composites OUT of frame order; mispairs.
- *Evaluate leftovers at Present* — runs one frame EARLY (before that frame's post-TAA lists) →
  composites alternate fully/partially-post-processed frames = "overlapping elements".
- *Drop leftovers at Present* — starves the next consumer → stale frame AND stale HUD.
- *"Newest ready at execute"* — grabs frame N+1's entry every other frame under pipelining.
- *Ping-pong/double-buffer theory* — killed by data: adjacent queue entries shared ONE texture.
- KEY timing fact that reframed everything: the engine's submit thread executes lists as soon as
  they're recorded, so frame N+1's TAA routinely executes BEFORE frame N's Present. A "leftover"
  ready entry at Present is next frame's evaluate WAITING, not an orphan.
**Fix (the invariants that survived):** pair at execute time by texture identity; detect the
scene SRV against a history ring of distinct TAA outputs (the game rotated through 3); flush the
newest ready same-texture entry at its consumer's execute, drop only older same-texture ones;
Present leaves upscale entries alone; age out true orphans after 2 presents; snapshot ring ≥3.
**Verify:** per-600-frame counters captures:consumers:executes = 1:1:1, dropped=0; "starved
consumer" and "stale drop" streaks silent in gameplay. (Uncapped menus legitimately skip
composites — every-other-frame drops THERE are not a bug.)

## B7 — Vignette-like edge darkening; moiré on sky gradients

**Symptom:** subtle dark vignette at all render scales (worst on loading screens); intermittent
moiré/banding shimmer on skies.
**Diagnosis:** not an integration bug — DLSS **preset artifact classes** (transformer presets;
ACO on preset K: edge darkening + moiré on dithered gradients — ACO dithers its sky). Confirmed
by the cheapest possible experiment: the user A/B'd the preset dropdown.
**Fix/decision:** expose the preset dropdown, pick per game/GPU. Data points: CNN presets (E/F)
≈2× cheaper GPU-side with more temporal softness; transformer presets M/L too slow on a
3090-class GPU; K was the shipping choice. Check the dropdown actually forwards to NGX — ACO's
was silently disconnected for weeks (`render_preset` never copied into the evaluate params).
Related: NGX's own sharpness parameter is deprecated and a **no-op on transformer presets** —
for a sharpness slider, run your own RCAS pass on the DLSS output with copy-back (path-agnostic
for DLAA and upscaling both).

## B8 — Everything blurry below 100% render scale (DLSS "on" but soft)

**Symptom:** reduced render scale + DLSS looks barely better than the game's own scaling.
**Diagnosis narrative:** the mental model "the game's TAA is a temporal upscaler" was WRONG —
disproved in one run by logging actual dimensions: NGX HUD showed `2408,1008 → 2408,1008` and
the TAA cbuffer reported FullResSize == LowResSize. The ENTIRE frame renders reduced and a late
pass spatially stretches it; DLSS inserted at TAA ran as render-res DLAA before a cheap stretch.
**Fix:** take over the game's real upscale/composite pass (playbook §4: passthrough copy at TAA,
late-insertion evaluate, composite SRV redirect).
**Verify:** NGX HUD shows `render → display` with differing sizes; image sharpens dramatically.

## B9 — Textures/materials blurry below 100% even after B8

**Symptom:** geometry edges crisp (DLSS working) but surface detail (armor, terrain) soft;
sharpening filters don't recover it.
**Diagnosis:** samplers still pick mips for render res — missing negative mip LOD bias. Also a
silent-failure sub-bug: the bias code was correct but INERT because the sampler-registration
hook was gated on a flag set too late in init (`registered_samplers=0` in a diagnostic log was
the tell — always log the denominator, not just your computed value).
**Fix:** sampler-upgrade hook with bias ramp `-3*(1 - clamp(render_h/output_h, .5, 1))`;
register the creation hook unconditionally at DLL attach. Too far negative = shimmer.
**Verify:** user-visible texture sharpening at 50%; doesn't regress native (bias 0 at 100%).
🔴 **CORRECTED (the ramp was replaced 2026-08-08, recorded here 2026-10-07):** use
`log2(render/output) - 1` — NVIDIA's DLSS guide §3.5 and AMD's FSR docs give the same formula
(−2.0 at 50%, −1.0 at DLAA), and Luma ships it as `SR::GetMipLODBias`. The ramp under-biased
everywhere and pinned below 50%. Easing toward `log2(render/output)` is NVIDIA's documented answer
to shimmer. `dx11-luma-integration.md` §4 Step 3.

## B10 — Fire/smoke/transparent particles ghost or reconstruct poorly

**Symptom:** trails behind fire, smoke, magic effects; sharpening/preset changes don't help.
**Diagnosis:** transparents are drawn WITHOUT motion vectors; DLSS cannot reconstruct what has
no MVs. **Fundamentally unfixable in this pipeline** — no amount of integration work changes it.
**Mitigation, in theory:** the game's responsive-AA/bias mask (→ NGX `pInBiasCurrentColorMask`)
tells DLSS to trust current-frame color there; feeding it fixed ACO's flat wrong-colored sea band.

**🔴 MITIGATION RUN TO A VERDICT ON ACO, 2026-08-09 — IT DOES NOT WORK, AND THE REASON IS NOT THE
ONE YOU WOULD GUESS.** Three runs, on a stack where every step was instrumented:

| | |
|---|---|
| the mask **arrives** | logged by name at render resolution — `t89 CAPTURED 1720x720 DXGI R8_UNORM` → `RESOLVED and passed to NGX, VK R8_UNORM` |
| preset **F consumes it** | the whole-frame 1.0 control visibly shimmers on F and does nothing on K (§16) |
| toggling it **changes nothing** | hot-reloaded so it could be switched under a still camera in one session, not compared across relaunches |

⟹ **the game does not mark its transparents in that texture.** ACO computes
`TemporalAA_ResponsiveAA` for its own TAA and evidently does not flag braziers with it.

**Two things to take from this and not re-derive:**

1. **Check what the game's mask actually CONTAINS before planning around it.** "The engine has a
   responsive-AA mask" does not mean it marks what you need. That it fixed ACO's *sea band* and
   does nothing for ACO's *fire* is the same texture on the same game — the mitigation is
   per-effect, not per-game.
2. **Only the whole-frame control lets you say which.** Without it, run C reads as "the reactive
   mask doesn't help with smoke" — a conclusion about the *technique* drawn from a fact about one
   engine's buffer. See §16's three-way table.

**Remaining route, and price it before starting:** build your own mask by identifying the
transparent draws and rendering coverage alongside them. Large and uncertain — and if you are also
running FSR frame generation, **its prepare dispatch takes only depth and motion vectors**, so a
perfect mask still leaves every generated frame ghosting. With FG on that is half the presented
frames. Set expectations with the user explicitly (document it as a known limitation) instead of
burning rounds on it.

## B11 — Large fps loss ONLY when CPU-bound; GPU under-utilized; microstutter

> 🔴 **CORRECTED 2026-10-07 — on native D3D11 this tax was NVIDIA's on-screen DLSS indicator.**
> VERIFIED on the Luma port of AC Origins (native D3D11, `nvngx_dlss` 310.9.1, RTX 3090, driver
> 616.64, preset K, 1720x720 → 3440x1440): with `HKLM\SOFTWARE\NVIDIA Corporation\Global\NGXCore`
> `ShowDlssIndicator` ON, the NGX D3D11 evaluate cost 1.1 ms at a 160 fps cap and 4.9-5.7 ms in a
> CPU-bound city (73-80 fps); with it OFF, 0.06-0.10 ms and 90-95 fps. Same build, same spot, ten
> minutes apart (Luma ROADMAP runs F7/F8), and the OFF numbers match three earlier sessions (L1-L3)
> that had it off. Ruled out on the way: feature level, input bind flags, FSR in the build, driver,
> DLL, GPU clocks, presentation mode, RTSS, "Threaded optimization". Thrayant found it.
>
> **HYPOTHESIS:** every earlier measurement below — run 17 (native, 2026-08), Wildlands' 2.8 ms, the
> DXVK D3D11-backend reading (its overlay was visibly on: "overlay reads D3D11 cubin") and the XeFG
> D3D12 seam — was taken with the indicator on; none recorded its state.
>
> **Still true:** DXVK's *safe* Vulkan submit path costs ~5.4 ms in `FlushRenderingCommands` (a
> DXVK CS-thread drain, nothing to do with NGX), and the async-submit bridge removes it.
> **Withdrawn:** "structural / unfixable on native D3D11"; "the render thread's first submission
> blocks against the queued-frame limit" as the explanation of NGX's cost (an interpretation fitted
> to indicator-on data); "NGX drains the queue, so Reflex has nothing to do" (`reflex-injection` R11).
> **Before measuring any upscaler CPU cost, read `ShowDlssIndicator` (0 = off) and log it.**

**Symptom:** DLSS costs little when GPU-bound but 30%+ in CPU-bound areas; GPU and CPU both
visibly under-maxed; stutter despite headroom.
**Diagnosis narrative:** per-evaluate timers showed the NGX call scaling with scene weight
(1.2 ms light → 6 ms heavy) = it waits on GPU backlog internally. First mitigation (early Flush
to shrink the backlog) reduced the *timer* but not the fps — which falsified "wait duration" and
proved the real damage is the per-frame CPU↔GPU **rendezvous collapsing pipelining**
(frame ≈ CPU+GPU instead of max). Structural inside nvngx_dlss's D3D11 layer; identical
signature on native D3D11 and on DXVK's D3D11 (measured both).
**Fix:** NGX Vulkan backend on DXVK with async submit (dxvk-vulkan.md §2-3): 5.8 → ~0.25 ms
flat.
**Verify:** evaluate cost flat regardless of scene; CPU-bound fps within a few % of SR-None.

🔴 **THE PARENTHETICAL THAT USED TO END THAT FIX LINE — *"(NGX D3D12 would equally avoid it —
evaluate is record-only there.)"* — IS FALSE, AND IT COST A WHOLE PROJECT.** It was a hypothesis
written as a fact, and `AC Origins DLSS + XeFG (DX12)` spent eleven builds discovering that:

- NGX **D3D12** evaluate **is** record-only. That part is true, and it changed nothing.
- Measured, native D3D11 game + our own D3D12 device, RTX 3090: **`ngx eval` 1.12 ms light →
  6.02 ms heavy on D3D11** (B11's published signature to two decimals) and the D3D12 seam
  **6.27 ms** in the same spot. Both arms, one scene, one session.
- The seam's own stage breakdown named the call: **`SIGNAL 5.77 ms`** on one
  `ID3D11DeviceContext4::Signal`, while a **second and third Signal in the same frame cost 0.01 ms
  each**.

**So the cost is not NGX's internal sync. It is being the render thread's FIRST SUBMISSION of the
frame**, where the driver's queued-frame limit blocks the call — and *something* has to be first.
Record-only is necessary and **not** sufficient. Moving the upscaler to D3D12 relocates the
rendezvous into a fence you own and prices it identically.

⭐ **And the DXVK fix is not "Vulkan is faster" either — read §2's own sub-timers.** The safe
Vulkan submission protocol costs **`flush 5380`** µs on the render thread: *the same 5.4 ms.* What
bought the 0.25 ms was the **async-submit bridge** — injecting NGX's command buffer into a
`vkQueueSubmit2` **DXVK's own thread was already making**. The win is **"never submit from the
render thread"**; the API is incidental to it.

**Which is why B11 is genuinely unfixable on native D3D11: its immediate context submits on the
calling thread, so there is no other thread's submission to join.** Before proposing any port as a
B11 fix, ask the only question that matters — *after the port, who calls submit, and on which
thread?* If the answer is still "the render thread", the port buys nothing.

**Four builds of elimination, all null, all published here so nobody repeats them:** removing
~5,200 ReShade events/frame; pipelining the return wait (600/600 live); deleting the forward fence
(image visibly tore, `SIGNAL` 5.39 → 0.85 ms); and finally deferring the *entire* D3D12 half to
`finish_present` so the mid-frame path was empty (`seam: mean 0.00 ms`, 600/600 pumped). **Frame
time moved 13.87 → 13.36 ms.** The block simply reappeared in the present window
(`present-block 0.14 → 5.64 ms`).

> **A block that can be moved anywhere in the frame without changing the frame was never the
> cost.** It is the render thread waiting for a GPU it is already ahead of, and relocating a wait
> is not removing work.

## B12 — The framework itself costs 15-20% fps when CPU-bound (even with DLSS off)

**Symptom:** mod loaded but SR=None still loses big vs no-mod, CPU-bound.
**Diagnosis narrative:** A/B ladder isolated it to the framework core (not DLSS, not sampler
hooks): full mod ≈ mod-with-DLSS-off ≪ no-mod. Perf counters ranked handlers: per-draw bodies
individually lean but death-by-volume. The decisive probe: draw hooks registered with EMPTY
handlers → fps stayed high → ReShade's event *emission* exonerated, core's handler bodies
convicted. (That probe design — subscribe with no-ops to split "emission vs body" — is broadly
reusable.)
**Fix:** compile core's draw handlers out (`LUMA_DISABLE_DRAW_HOOKS=1`); game registers its own
lean handlers (hash check + dispatch only; 0.01 ms/frame measured). Read the playbook §5
ordering trap before copying this design — game handlers on shared events fire BEFORE core's
and see stale derived state; only draw-time reads of bind-time-written state are safe.

## B13 — HDR blown out / crushed blacks; in-game HDR calibration sliders do nothing

**Symptom:** enabling the game's HDR = blinding highlights, crushed shadows; peak/paper-white
sliders barely respond.
**Diagnosis narrative (three nested causes, peeled in order):**
1. `dxvk.conf` lacked `dxgi.enableHDR` → DXVK can't accept HDR colorspaces. Added — still blown.
2. The game NEVER calls `SetColorSpace1` (native DXGI auto-negotiates HDR from FP16 swapchains;
   DXVK doesn't). Called it ourselves — DXGI layer reported SUCCESS — *still* blown.
3. The decisive evidence was DXVK's **"Presenter:" log block**: still
   `VK_FORMAT_R8G8B8A8_UNORM / SRGB_NONLINEAR` — the Vulkan swapchain feeding the display was
   8-bit SDR all along. NVIDIA's Vulkan driver only exposes HDR colorspaces under **exclusive
   fullscreen scanout**, which (on this driver) only auto-engages with DLSS actively evaluating
   at boot. The HDR test runs had DLSS DISABLED (trace mode) — **the test configuration itself
   was the one config that cannot display HDR.** Re-enabling DLSS ⇒ FSE ⇒ FP16 presenter ⇒
   correct HDR instantly.
**Fix:** the full ladder in dxvk-vulkan.md §6 (enableHDR + SetColorSpace1 + FSE via
DLSS-at-boot). Windows desktop HDR may stay off — exclusive scanout drives the display directly.
**Meta-lesson:** when a fix at layer N doesn't change the symptom, verify layer N+1 actually
consumed it before adding more fixes at layer N. The presenter block outranks every upstream
success message.
Related SDR variant: a framework display-composition pass that expects a linearized swapchain
darkens/crushes a plain UNORM SDR game (linear values displayed unencoded; worst on dark
loading screens) — disable composition for games where the engine owns final encoding.

## B14 — Crash at DLSS enable on DXVK (feature creation)

Five distinct causes with distinct log signatures — see the table in dxvk-vulkan.md §4. Summary:
1. Null `vkCmdPushDescriptorSetKHR` (missing push_descriptor) → shim injection.
2. Missing NVX extensions on DXVK 3.0 → shim injection.
3. Probe-device NGX churn → deferred NGX init (intermittent 2/5; `nvcuda64.dll+offset` AFTER
   successful creation; was serially misblamed on RTSS and on the shim).
4. Submission-queue lock held across NGX Init → loading-screen deadlock (hang, not crash).
5. DXVK 3.0.x NGX-interop heap corruption → parked with port work-item.
**Diagnosis discipline for this family:** never accept "same crash again" — compare module+offset
and the surrounding log lines every time. These five all presented as "game dies when I enable
DLSS".

## B15 — DLSS grayed out / unavailable on DXVK

**Symptom:** overlay shows DLSS unsupported; `SuperSampling_Available=0`.
**Diagnosis:** NGX's GPU-arch/LUID query answered by REAL NVAPI instead of dxvk-nvapi — the
app-dir nvapi64.dll lost the loader basename race. Signature: nvngx log stops right before
"Loading NGXCubin kernels". Proof of the race: `DXVK_NVAPI_LOG_LEVEL=info` produced NO dxvk-nvapi
log = the DLL never loaded at all (absence-as-evidence, with the env var's delivery verified).
**Fix:** static-import preload proxy + `dxgi.hideNvidiaGpu = False` (dxvk-vulkan.md §1).

## B16 — "The fix didn't work" (but it was never tested)

**Symptom:** user reports the identical failure after a deploy.
**Real causes seen, repeatedly:** game process was running when the file copied (old image stays
loaded); a user file paste silently didn't take (found: d3d11.dll byte size was still the OLD
version's — that check prevented a false "2.5.3 crashes too" conclusion); post-build copy step
failing silently; env vars set with `setx` not inherited by an already-running launcher.
**Fix/procedure:** BUILD MARKER log line greppable per run; byte-size table for every stack DLL;
check process list before deploying; treat "no new log lines at all" as "old binary" until
proven otherwise. Full checklist: methodology §3.

> 🔴 **AND THE SAME TRAP EXISTS ONE STEP DOWNSTREAM, WHERE IT COSTS A STRANGER INSTEAD OF A RUN.**
> "Deployed" is not one location. A shipped mod's binary lives in **three**: the build output, the
> **release package that users download**, and the folder the developer tests in. A fix was built,
> committed, deployed, regression-tested and announced — and a crash report arrived six hours later
> against the *previous* build, because the release package had never been refreshed. Worse, the
> test folder had been correct and was then **overwritten back to the old binary by copying the
> stale release package into it** during packaging, taking the `.ini` with it and silently reverting
> two settings.
>
> - The build-marker rule protects the **test loop**; it says nothing about the archive a stranger
>   downloads. Verify **all three** by reading the marker out of each binary
>   (`grep -aoE 'BUILD-[0-9]+' <file>`), never by timestamp — `cp -p` and `Copy-Item` both preserve
>   mtimes, which is exactly how a reverted file looks untouched.
> - **Never copy the release package into the test folder to "sync" it.** Both are downstream of the
>   build; neither is downstream of the other.
> - **A crash report is worthless until its build line is checked against the current build.** Read
>   that line *first*, before any analysis — otherwise you are debugging code that no longer exists.

## B17 — Shader-creation failure spam / asserts that mean nothing

**Symptom:** ~160 `CreateXxxShader` E_INVALIDARG failures and API-compat asserts per launch;
error toasts over gameplay.
**Diagnosis:** ReShade's short-lived **probe devices** (WARP/feature-level enumeration, D3D10
probes with null immediate context) — not the rendering device. A process-global overlay message
queue makes probe errors render over real gameplay, which is why they look live. Confirmed by
logging the device pointer and checking which device creation persists (gets a swapchain +
deferred contexts).
**Fix:** none needed — recognize and move on. But DO make expensive per-device init lazy so
probes can't trigger it (B14 cause #3 is what happens otherwise).

## B18 — Startup crashes / instability with overlay software

**Symptom:** intermittent crash at launch, or "infinite freeze" at boot, only some runs.
**Diagnosis:** RTSS's implicit Vulkan layer (VK_LAYER_RTSS) faults inside the NVIDIA ICD when
baked into DXVK's instance — an endless retried-AV storm in nvoglv64.dll that LOOKS like a
freeze (and once amplified an uncapped crash-logger into a 38 MB log — cap your loggers).
Whether the layer activates depends on RTSS running BEFORE game launch; started after, only its
runtime hooks engage (harmless).
**Fix:** shim DllMain sets `DISABLE_RTSS_LAYER=1` (the layer manifest's own kill switch;
overlay still works). Supported order regardless: game first, then overlays. MSI Afterburner =
same family. NVIDIA overlay: harmless (was present in all working runs). For benchmarks, record
which overlays were resident — they've confounded measurements more than once.

**VANILLA-DXVK ADDENDUM (2026-07-19) — this bites hardest when the shim is NOT deployed.**
Testing bare DXVK (no Luma, no shim) removes the very thing that sets `DISABLE_RTSS_LAYER=1`, so
the RTSS layer loads again and the symptom returns — presenting as an HDR-transition *hang*
rather than a boot crash. A hang dump showed `RTSSVkLayer64.dll` on the stack of **both** threads
in the swapchain/present path while 21 other DXVK worker threads sat idle.
- **"Vanilla" must mean no OVERLAYS, not just no game mods.** DXVK *is* a Vulkan app, so every
  registered implicit layer injects into it. Enumerate them before trusting any DXVK result:
  `HKLM\SOFTWARE\Khronos\Vulkan\ImplicitLayers` (value 0 = enabled). One machine had five:
  RTSS, ReShade, Steam Overlay, Steam Fossilize, EOS Overlay.
- **`VK_LOADER_LAYERS_DISABLE` may be silently ignored** — observed on loader 1.4.350, which
  logged `VK_LOADER_LAYERS_DISABLE will be ignored` (same for `_ENABLE`/`_ALLOW`) and still
  inserted `VK_LAYER_RTSS` even with `~all~`. Use the layer manifest's own
  `disable_environment` key instead (`DISABLE_RTSS_LAYER=1` for RTSS) — verified working with
  `vulkaninfo` + `VK_LOADER_DEBUG=layer`, which is also how you *prove* a layer is gone.
- **Killing RTSS.exe does NOT work:** MSI Afterburner respawns it within ~4s, and the layer DLL
  is loaded from the registry by the Vulkan loader regardless of whether the RTSS server runs.
- **The durable user-side fix** is RTSS's per-application profile: Application Detection Level =
  **None** for the game exe. Global "None" alone was NOT sufficient (it was already set while the
  hangs occurred); the per-app entry is the load-bearing one.

## B19 — Flicker + "random texture" garbage at <100% only, with all pairing telemetry healthy (native D3D11)

**Symptom:** DLAA (100%) is perfect; any reduced render resolution flickers — worst at high
modifiers (70–90%), sometimes with garbage that looks like random textures. Delivery/pairing
counters are flawless. Triggered/aggravated by Resolution Modifier changes; temporarily "cured"
by an SR toggle or a preset flip. (ACO, native D3D11, driver 595.97, DLSS 310.6.0, 2026-07.)
**Root cause (established after an 8-round hunt; the first diagnosis recorded here was WRONG):**
the upscale evaluate's **color input was the game's LIVE TAA output** — an engine texture rotated
through 3 objects, rewritten by the low-res post chain, reused every 3 frames — instead of a
private snapshot. That live read is provably safe for any in-queue reader (which is why it passed
review), but **NGX D3D11's CUDA-side network reads its inputs out-of-band** — whenever the
network actually runs, not where the evaluate sits in the command stream. A mistimed read of a
live, recycled engine texture returns another frame's content, so the corruption is **baked into
the evaluate output at generation time**. This is B1 in a new costume, hiding because the
snapshot rule WAS honored for depth/motion/mask — only color was exempted ("it's read at the
last moment anyway").
**Why every output-side theory failed (all user-tested, all DEAD):** copy vs draw delivery, a
one-frame-late double buffer, non-blocking completion certificates (event query + staging Map),
SetMaximumFrameLatency(1), fresh output identities per resolution change, CNN presets — none
touched it, because the delivered bytes were already wrong. A full post-evaluate CPU drain DID
cure it (by accident: it also collapsed the input-read race window) at a catastrophic fps cost —
a drain "fixing" it does NOT prove an output-ordering bug. Also disproven along the way: "driver
regression" (the driver never changed all project long) and "code regression" (the strip-down
diff was clean). The one real environmental delta: a mod-side CPU optimization deepened GPU
pipelining and widened the read window — the same architecture had been clean when the mod was
slow. **A timing-dependent NGX-D3D11 artifact appearing after a perf improvement is an
input-lifetime bug until proven otherwise.**
**Fix:** snapshot the finished frame into a private ring (≥3 deep, desc-keyed recreation,
create-before-release) on the immediate context right before the evaluate, and hand NGX the
snapshot. One CopyResource per frame; flicker gone in one build after seven failed ones.
**Still worthwhile alongside it:** deliver to prerecorded consumer lists through a stable private
delivery texture (immediate-context CopyResource after the evaluate) rather than the NGX output
texture itself — it decouples record-time SRV rebinds from NGX-facing recreations. (The
Vulkan/DXVK backend never has any of this: explicit barriers order the evaluate both ways.)

## B20 — DLSS never evaluates: `sr_type == SR::Type::None` (Luma SR never initialized)

**Symptom:** the addon builds, loads, captures every resource correctly, the hashes match and
the interception fires — but the DLSS evaluate block simply never runs. No error, no log line
from the evaluate path, no crash. Easy to misread as a hash/capture problem and re-debug the
interception that was already working.

**Cause:** `device_data.sr_type` is still `SR::Type::None` because Luma's SR system was never
initialized for the game module. The staging textures the evaluate needs (`sr_output_color`,
`mv_zero`) are created *inside* a `sr_type != None` guard, so they stay null, and the evaluate
block that depends on them is skipped silently.

**Fix:** initialize Luma's SR system for the game module so `sr_type` is set before first use,
and make sure staging-texture creation is not gated behind a condition that cannot be true yet.

**Related trap from the same session:** do **not** null the staging texture after use
(`device_data.sr_output_color = nullptr;` after the `CopyResource`). It must persist across
frames — the `need_new_output` dimension check in `OnDrawOrDispatch` already handles recreation.
Destroying and recreating it every frame is pure overhead and reintroduces lifetime races.

**Diagnostic that finds this fast:** log the evaluate counter periodically rather than only for
the first few frames (`counter <= 5 || counter % 500 == 0`), plus a one-shot
"DLSS confirmed running: 100 evaluates completed". Silence then tells you the difference between
"never started" and "started then stopped".

---

## B21 — Crash inside NGX at feature creation on the Vulkan backend: the WRONG PARAMETER BLOCK

**Symptom.** `NVSDK_NGX_VULKAN_Init` succeeds, the availability query reports DLSS supported, and
then the process dies inside nvngx at `NGX_VULKAN_CREATE_DLSS_EXT1`. No error return — a fault.
Cost two tester runs on the ACO port (2026-08-08), the second one after a confidently wrong
diagnosis blamed DXVK's submission queue.

**Cause. NGX has TWO KINDS OF PARAMETER BLOCK and they are not interchangeable:**

| call | what the block is for |
|---|---|
| `NVSDK_NGX_*_GetCapabilityParameters` | **the availability query, and nothing else.** Ask it whether DLSS exists, read the driver's minimum-version fields, then leave it alone. |
| `NVSDK_NGX_*_AllocateParameters` | **per feature.** This is what `CreateFeature` and `EvaluateFeature` require. Destroy it with the feature. |

The capability block is the one you already have in your hand after the availability check, so it
is the natural thing to pass onward — and NGX does not reject it. It faults.

**Fix.** Allocate a second block per feature and keep the two in separate variables with names that
cannot be confused:

```cpp
NVSDK_NGX_Parameter *capability_params = nullptr;  // availability query ONLY
NVSDK_NGX_Parameter *runtime_params    = nullptr;  // per-feature: Create + Evaluate
```

**Why this is worth a catalogue entry rather than a footnote:** the failure is a hard fault in a
closed-source DLL, on a code path that has just reported success twice, and the two blocks have the
same C type. Nothing in the signature, the return code, or the log distinguishes them. If you are
crashing at `CreateFeature` on either backend, **check which block you passed before investigating
anything else** — including anything about queues, layouts or synchronisation.

### B21a — the D3D11-only state read on a path where it is never populated

Same session, same subsystem, and it happened **three times in a row** in the routing added when a
second backend was introduced. Each was a null or default read of state that only the *original*
backend populates: a parameter-block pointer left null on the Vulkan path, then a feature handle
that is always null on the Vulkan path used as the "do we already have a feature?" test — which
silently rebuilt the feature every frame.

> **When you add a second backend behind an existing interface, every `if` that reads backend state
> is a candidate defect.** Grep for the old backend's state variables and confirm each read is
> either backend-agnostic or inside a branch that cannot execute on the new path. Order the branch
> so the new backend returns *before* any legacy state is touched, and put a loud guard on the
> legacy path rather than trusting the ordering to survive the next edit.

**And the diagnostic lesson that ended it, after two runs of reasoning had failed:** the log stopped
at a handler entry, so the next thing added was **a log line inside the next function** — not
another theory about the last one. It found the crash in a single run. *When a log ends at a
boundary, instrument across the boundary; do not theorise about the side you can already see.*

---

## B22 — Porting the mod off its framework silently DROPS the cross-process contracts it was part of

**Symptom.** Nothing. That is the entry. No crash, no artifact, no log line — for the entire life
of a rebuild. It surfaced only because a *different* investigation went looking at frame pacing
months later.

**The concrete case.** The mod must not let an external frame limiter stall the present thread
while NGX is creating a DLSS feature — a feature create on the DXVK stack is long, and blocking the
present thread across it is a documented way to take the game down. The two programs cooperate
through a **named shared flag** (`Local\LumaSuperResolutionBusy`): the mod publishes it around
`create_feature` / `release_feature`, and the limiter checks it and skips limiting while it is set.

The mod was then rebuilt without its original framework — and **the framework was what published
the flag.** Nothing in the new codebase referenced it, nothing in the limiter's codebase referenced
the mod, and no build, link or load step could have complained. The limiter fell through its
discovery grace period and blocked the present thread across every feature create for the whole
life of the rebuild. It never crashed, which is exactly why nobody looked.

**Why this class is invisible, and the rule that catches it:**

> A cross-process contract has **no compile-time, link-time or load-time representative**. Porting a
> mod to a new host moves everything the *compiler* knows about and nothing that lives in a named
> kernel object, a registry key, a file on disk, a window message or a shared-memory name.

**⇒ When you lift a mod off its framework, grep the framework — not your own code — for every
`CreateFileMapping`, `CreateMutex`, `CreateEvent`, `RegisterWindowMessage` and named pipe, and
write down which of them something ELSE depends on.** The port checklist that catches source
coupling (`no host references remain`) is precisely the check that cannot see these.

**The other half of the fix, and it is one log line.** Once the publisher was restored, the consumer
was given a one-shot warning for the case where the flag is *never found*:

```
[FrameLimiter] SR-busy signal NOT present - limiting unconditionally. Correct for a game with
no DLSS mod; on the DXVK/NGX stack it means the mod is not publishing the flag and the present
thread can be stalled across an NGX feature create.
```

The consumer already logged `Connected to …` on success. **The absence of a success line is not
something a reader notices; a warning is.** Any optional cooperative link needs *both* — and the
failure line must say what the missing half means, because the person reading it is debugging
something else entirely.

**Make the publisher nesting-safe.** `create_feature` can be re-entered (a rebuild inside a
rebuild, a fallback backend retrying), and a naive set/clear pair clears the flag on the inner
scope's exit while the outer one is still running. An RAII scope over a refcount, clearing only at
zero, is the whole fix.

---

## B23 — A port's STUBBED SEAM never gets filled, because the fallback made it safe

**B22's sibling, one process inward.** B22 is about contracts the compiler cannot see because they
live in the kernel. This is about one it *can* see and still says nothing about.

**Symptom.** None, for the entire life of a build. Found by being asked to justify a caveat.

**The concrete case.** Lifting the mod off its framework left exactly one value behind: the
framework's HDR scene-peak setting, read by a single line out of 2,914 — the one symbol the compiler
found and `grep` did not, because the grep was for the framework's namespaces and this matched
neither. The port replaced it with a host function returning "unknown", documented as safe because
the consumer falls back to a config value when the reading is implausible.

**It was never filled in.** The setter had **zero call sites** for the life of the rebuild. It
returned 0, failed the consumer's own plausibility floor, and fell back to the config value on every
frame — while the log printed `auto`, because that label was chosen from *whether the feature was
enabled* rather than from *which branch ran*.

**Why nothing ever surfaced:** the fallback was correct **on the machine it was tuned on**. On any
other display it would have handed the upscaler's HDR analysis a stranger's peak luminance —
silently, because the failure mode is a slightly wrong number, not an error.

### The two rules

> **A stub that is SAFE when empty is a stub nobody notices is empty.** A stub that crashes gets
> filled on day one. Give every port stub a liveness check, or at minimum grep your own `set_*` /
> `publish_*` / `register_*` functions for zero call sites at the end of the port. That grep takes a
> minute and it is the only thing that finds this.

> ⭐ **A magic constant that survives a port is a measurement of whoever wrote it.** The fallback
> here was `1405` nits — hand-computed once from the original author's own EDID
> (`nits = 50 × 2^(CV/32)`), then baked in as a default and shipped to everybody. **It looks like a
> tuned value because it is precise, and the precision is exactly what should have given it away.**
> Any non-round hardcoded number describing the physical world — nits, refresh rate, panel
> dimensions, core counts, VRAM — deserves "whose machine was this measured on?" before it reaches a
> second one. Query it at runtime; keep the constant only as the last-resort fallback, and say in a
> comment what it actually is.

**And the instrument lesson, for the third time in this catalog:** the log said `auto` for something
that had never once happened, because it reported the *setting* and not the *outcome*. When a value
has two possible sources, make the function that chooses also name its choice — one place decides,
one place reports.

## B24 — Flicker in cutscenes at NATIVE res only (DLAA), clean below 100% — the host skips its own resolve

**Read B6 first, then read this as its mirror.** B6 trains you to expect "flicker ⇒ reduced scale ⇒
pairing". Here the *same symptom* appears at **100% and nowhere else**, and pairing is provably
innocent. Measured and fixed on AC Origins (native D3D11, ReShade add-on), 2026-08.

**Symptom:** real-time cutscenes flicker intermittently at DLAA. Below 100%, where the upscale path
runs, they never do. Reported by several independent testers, so not one machine.

**The trap:** the two resolutions are *different code paths to the screen*, so the asymmetry looks
like a delivery bug and there are three excellent-sounding candidates. All three were instrumented
and **all three died in a single run**:

| | hypothesis | killed by |
|---|---|---|
| pairing | delivery picks the oldest ready entry while the game ping-pongs its TAA target | `pair MISS = 0`, every interval |
| no-flush | the flush only fires on a list carrying the *registered* composite shader | `no-flush = 0` — it ran every frame |
| same-execute | one list carries both draws; evaluate reads an unsubmitted snapshot | `same-execute = 0`, never once |

**The actual cause is upstream of the mod entirely.** The identity that gives it away, exact in
**every** interval:

```
frames-with-nothing-to-deliver  ==  (frames in interval) - (TAA draws captured)
```

with the composite still running on **every** frame. The engine issues **no temporal-AA resolve at
all on 15-25% of cutscene frames** — it re-presents the picture it already has. There was never a
frame to deliver on those, so better flush timing cannot invent one. The "robust flush + pairing
key" stance *measured worse* than the shipped one (12 bad frames per 120 against 7) and still
flickered — which is precisely what rules delivery timing out.

What actually reaches the screen on such a frame is decided by **which half of the engine's rotating
output pair the composite samples**, and only one of the two holds our last result. The other is two
frames old. Vanilla is self-consistent here because the engine skips the rotation along with the
resolve; a mod that only ever refreshes the half *this frame's captured draw* targeted is not.

**Fix:** stop delivering into the engine's rotating targets at native res. Run DLAA through the
**same shape the upscale path already uses** — passthrough at the draw, read the finished frame back
at evaluate time, redirect the composite to **one texture of your own**. At 1:1 this is free
(`ensure_feature` clamps output to render when they match; measured 11.9 ms mean frame time either
way on the same scene). A frame the engine chose to repeat then simply repeats.

### The rules

> ⭐ **WHEN A FIX WORKS, FIND THE COUNTER THAT DID *NOT* CHANGE — it names what the bug actually
> was.** Frames-with-no-delivery still occurred in the fixed mode **at the same rate**, and the
> fixed mode does not flicker. So "we missed a frame" was never the defect; *what got shown when we
> missed one* was. Without that counter the tidy wrong story ("we were dropping frames, now we
> aren't") survives, and the next symptom in the same area gets debugged from a false model.

> **The engine is not obliged to resolve every frame it presents.** Frame-rate-limited cutscenes,
> paused states, streaming hitches and letterboxed transitions all legitimately re-present. Any
> design that assumes "one present ⇒ one TAA draw ⇒ one delivery" has an unhandled case, and it
> will surface exactly where the engine's own pacing changes — which is where testers spend their
> time and you don't.

> **An interval total is structurally blind to a per-frame pairing fault.** 600 captures against 600
> deliveries says nothing about whether they were paired frame for frame. If the symptom is "a frame
> that is not the frame it should be", the instrument has to be per-frame, accumulated at Present.

> ⭐ **An exact arithmetic identity between two counters is worth more than either counter alone.**
> `nothing-ready == frames - captured`, holding in *every* interval with no drift, is not a
> correlation — it is a statement about mechanism, and it is what redirected the whole investigation
> from "our delivery" to "the host's frame pacing". Log counters that can be checked against each
> other, not just counters that look interesting on their own.

**Verify:** captures == frames in gameplay, and captures < frames in cutscenes by the same amount as
the no-delivery count; composite-known == frames throughout; the redirect engaged on every frame
once latched. **Do not** expect the no-delivery count to reach zero. It should not.

## B25 — Crash at startup or in the menu, gone if the mod is enabled later — a shared "current device" pointer

**Symptom:** access violation shortly after launch, or the instant DLSS is enabled from the overlay
*while in a menu*. Enabling the same setting **in-game works fine**, and disabling it before launch
avoids the crash entirely. Fault addresses look like garbage. Found across two games and four mods
sharing one file, 2026-08. **Confirmed from a reporter's log**, on a machine the developer could
never reproduce it on — how that confirmation was obtained is the most transferable part of this
entry, and it is at the bottom under *Verify*.

**The headline diagnostic, and it is half the entry:**

> ⭐ **CRASH REPORTS WITH *DIFFERENT* FAULT ADDRESSES ARE A LIFETIME BUG. ONE REPEATED OFFSET IS A
> NULL DEREFERENCE.** A null-plus-member always faults at the *same* offset, because it is a fixed
> field on a fixed struct. Arbitrary values mean you are reading through recycled memory: the freed
> block holds whatever the allocator put there next, so the "object" reads differently on every
> machine. That one distinction turns "somewhere in the add-on" into "a use-after-free" before you
> read a line of code.

Four reports landed on this bug, and decoding them individually says *which* kind of bad pointer:

| access | address | what it means |
|---|---|---|
| READ | `0xB8` | `this`'s **vtable pointer was NULL**; `call [rax+0xB8]` faults reading the slot |
| READ | `0x30` | same, a different vtable slot — so a different virtual method |
| READ | `0xFFFFFFFFFFFFFFFF` | a fill/poison pattern sitting in the pointer |
| EXECUTE | `0x0` | vtable was *readable*, but the **slot held 0** → jumped to address 0 |

> ⭐ **READ AT A SMALL OFFSET AND EXECUTE AT ZERO ARE THE SAME BUG SEEN AT TWO DIFFERENT INSTANTS.**
> Both are `mov rax,[rcx]` / `call [rax+N]` on a dead object; which one you get depends only on
> whether the freed page still reads as zeros. A small READ offset (< a few hundred bytes, not page
> aligned) is a strong tell for **a virtual call**, and virtual calls are a much smaller set of code
> than "anything that touches memory" — on this mod there was exactly one stored pointer that was
> ever used for one. Do not average four crash reports into "memory corruption somewhere"; decode
> each and let them narrow the *call shape*.

**The mechanism.** The mip-LOD-bias code (B9) kept **one file-static `device *`**, assigned from
whatever device had most recently created a sampler:

```cpp
s_device = dev;                             // no filter of any kind
...
s_device->create_sampler(biased, &clone);   // virtual call, much later
ctx->PSSetSamplers(binding, count, native); // into a DIFFERENT device's context
```

Three faults, compounding:

1. **No API filter.** ReShade raises `init_sampler` from its **d3d10, d3d11, d3d12 *and* vulkan**
   device implementations. `s_device` could be a **D3D12** device — whose `create_sampler` returns a
   *descriptor handle*, which then went to `PSSetSamplers` as an `ID3D11SamplerState *`. A
   fabricated pointer, dereferenced by the D3D11 runtime. ⚠ The mod *did* log "device N is D3D12,
   not D3D11 — this add-on targets native D3D11 only" and then **did nothing about it**: the check
   was in `init_device` and only printed. Event registration is global. **A filter that logs is not
   a filter; grep every "we only support X" message for the branch that enforces it.**
2. **No lifetime.** The add-on's `destroy_device` handler notified three subsystems and silently
   skipped this one, which learned about device death only at add-on unload — i.e. never, in a
   running game.
3. **Cross-device binds.** Even with every device alive, an object created on device A was bound
   into device B's context.

**Why it is environment-dependent and looks unreproducible.** The number of devices in the process
is not a property of your code. Measured, same game, same mod, same minute of gameplay:

| machine | device inits / destroys | what is loaded |
|---|---|---|
| developer, DRM-free | **35 / 36** in two minutes, none touching a sampler | Uplay loader, RTSS |
| reporter, Steam | **90 / 89 in nineteen seconds**, in a repeating ~90 ms cycle | `GameOverlayRenderer64.dll`, `NvCamera64.dll` |

*"I can't reproduce it" is not evidence of absence when the trigger is a race whose odds are set by
which overlays happen to be loaded.* Steam's overlay and NVIDIA's probe D3D10/11/12 devices in a
tight loop at startup; that loop is the entire difference between the two machines.

**Fix:** delete the ambient "current device". Record the owning device **per entry**; take the device
you act through from the **live object you are acting on** (`cmd_list->get_device()`); build clones
on that device; drop a device's entries in `destroy_device`, **without calling back through the
dying device** to tidy up. Unknown or foreign owner ⇒ leave the game's own object alone: slightly
softer textures, never a crash. (Fail toward vanilla, as always.)

### The rules

> **In a process where any module can create a device, never keep an ambient "current device".**
> Overlays, capture tools, launchers and the engine's own probe devices all create and destroy
> devices you did not ask for. A file-static "the device" is only correct when exactly one exists,
> and nothing in the API promises that.

> ⭐ **WHEN A SUBSYSTEM CACHES A DEVICE OR CONTEXT POINTER, GO AND READ THE `destroy_device`
> HANDLER.** This one told `dlss`, `capture` and `reflex` and skipped `samplers` for the entire life
> of the mod. Nothing complains: a missing notification has no compile-, link- or load-time
> representative (the same physics as **B22**). Grep every subsystem that holds a `device *` against
> the destroy handler's call list, and treat any that is missing as a live bug.

> **The workaround names the gate.** "It's fine if I leave DLSS off, and fine if I enable it once
> I'm in-game" localised this before any code was read: the faulting path can only run when the mip
> bias is non-zero, which happens only after a successful TAA capture — so the fault is downstream
> of that gate, and the dangerous window is the one where throwaway devices are still alive. **Ask
> what a user's workaround has to be *gating* for it to work; that set is usually small.**

> **A file shared BY COPY across projects has its bugs shared by copy too.** This was found because
> one of the reports came from a *different game's* mod whose copy of the file was byte-identical.
> When a symptom appears in two products that share lineage, the shared code is the prime suspect
> and the fix is a multi-repo job — record which repos, which build numbers, and any deliberate
> divergences, or the next session reads them as drift.

### Verify — and the two ways the instrument lied

**The census.** Count the **distinct devices that create the resources you clone** — not devices in
general. `> 1` means the hazard was armed on that machine. Make it monotonic (`fetch_add`, nothing
ever decrements it) and **ship it in the release build**: an instrument that only exists in a
diagnostic build cannot be read by the one person who can answer the question. Also emit a one-shot
`log::write` the first time a second device appears, so it survives a crash that happens before the
first periodic block.

That census is well posed *because* it counts the devices raising the event you key on — the
hazard's actual precondition. Both of the following went wrong anyway, and they are the reusable
part:

> 🔴 **Failure 1 — a true negative read as a refutation.** The first census run came back
> `devices=1`, on a machine showing 35 device creations. The earlier inference ("many devices exist,
> therefore the hazard is armed here") was wrong — **creating a device is not creating a sampler** —
> and that correction was right. But the conclusion drawn from it, *"the causal link is now
> UNPROVEN"*, over-read it. `devices=1` is a true statement about **that machine**, and the whole
> point of the entry is that the machine does not have the disease. **A negative from your own
> instrument on a box that was never reproducing the bug is not evidence against the bug.** State
> what it *is* evidence about — this machine — and go get the measurement from a machine that is.

> 🔴 **Failure 2 — a LIVE-SET counter cannot see CHURN, and it nearly killed a correct diagnosis.**
> The reporter's log showed `known=16 clones=0` in the interval block before the device storm and
> `known=16 clones=0` in the one after. Read straight, that says no other device ever created a
> sampler, so the pointer was never poisoned, so the fix fixes nothing. **Wrong**, and one function
> is why: `on_destroy_sampler` **erases the map entry**, so a transient device that creates samplers
> and dies takes every trace with it — and the periodic snapshot fired six seconds *after* the storm
> ended. `known` is the size of a live set; the hypothesis was about flow. Meanwhile the poisoned
> pointer was a **high-water mark with no erasure at all**, which is exactly why it was still
> dangling.
>
> **Before accepting any counter as a refutation, ask two questions: what erases it, and when is it
> sampled relative to the event?** If anything erases it, or the sample lands after the window, it
> can confirm a churn hypothesis but can never refute one. Gauges answer "how many now"; hypotheses
> about lifetime bugs are about "how many ever". Instrument flow with a monotonic counter, and do
> not let a flat gauge outrank one.

**What actually confirmed it: timing, from a single reporter log.** Ask *"what is the earliest
moment in a session that the suspect pointer can be dereferenced at all?"* Here the answer was
sharp: the substitution only runs once the mip bias is non-zero, the bias only becomes non-zero at
the first successful TAA capture, and that capture logs a line. So:

```
reporter (unfixed, crashed)             developer (fixed, healthy)
[41.940] samplers: mip LOD bias -> ...  [23.745] samplers: mip LOD bias -> ...
[41.941] TAA output #1 is a new target  [23.745] TAA output #1 is a new target
<END OF LOG — CRASH>                    [23.818] dlss: feature created   (+73 ms)
```

The log stops **one millisecond after the only event that arms the only code path that touches the
pointer**, inside a window that on a healthy machine is 73 ms wide and uneventful.

> ⭐ **A CRASH THAT LANDS IN THE ONE-MILLISECOND WINDOW YOUR THEORY PREDICTS IS WORTH MORE THAN A
> COUNTER.** Build the argument as: *this path can first execute only after event E; E is logged;
> the log ends at E+ε.* It needs no new build, no reproduction, and no debugger — only that you
> logged the arming event, which you should be doing anyway. **When a mechanism has a hard "not
> before" gate, log that gate**; it converts any future crash log into a localiser for free.

**Two things the reporter's log must be checked for before any of this reasoning is worth reading:**
its **build number** (this one crashed on a build that had been fixed six hours earlier — see the
release-hygiene note in **B16**), and whether the failure window contains anything *else* new. Here
it also contained the first upscaler feature creation, and that alternative had to be excluded
before the timing argument counted.

Finally, confirm the substitution still happens at all — an ownership check that is too tight
silently stops applying the bias, which looks like B9 coming back.

---

## B26 — `CopyResource` between mismatched formats: the mod runs perfectly and puts NOTHING on screen

**Symptom.** Every counter is healthy. `captured == evaluated == delivered`, once per frame, forever.
The log says the feature was created, the evaluate returned a result, the delivery copy ran. The
image on screen is the game's own, unchanged, and nothing anywhere says why.

**Cause.** `ID3D11DeviceContext::CopyResource` requires the source and destination to have the same
format, or formats from the same typeless family. **When they do not, it is not an error and it is
not a conversion — it is a no-op**, with a debug-layer message nobody in a shipping game ever sees.
Your delivery counter increments because the *call* happened.

**Where it comes from.** Almost always a constant carried across from another game. The Assassin's
Creed titles resolve TAA into `R8G8B8A8_UNORM`, so their integration hard-codes
`hdr ? FP16 : RGBA8` for the NGX output texture and the delivery always matched. Ghost Recon
Wildlands resolves into `R10G10B10A2_UNORM`. Same engine family, same author, same code — total
silence.

**Fix.** *Derive the upscaler's output format from the texture you are going to copy into*, never
from a constant and never from the colour mode. Pass it into feature creation, put it in the
feature's reuse key so a format change forces a rebuild, and **check it can be a typed UAV** first —
the upscaler writes its result through one, and only a short list of formats is guaranteed for typed
UAV store (`R10G10B10A2_UNORM` is in D3D11.3's *additional* set, not the required one; every RTX
card has it, and DLSS needs an RTX card).

**And make the mismatch LOUD.** Compare the result's format against the target's immediately before
the copy and log a `once` line naming both numbers if they differ. That converts the most silent
failure in this whole document into one line of a first-run log.

---

## B27 — `CopyResource` into a resource that is currently BOUND as a render target

**Symptom.** The delivery does nothing, intermittently or always. Same shape as B26, reached from a
different direction.

**Cause.** You are delivering *at the draw you replaced*, on the immediate context, and the textures
that draw was about to write are still bound to the output merger. Copying into a currently-bound
render target is a resource hazard: the runtime is entitled to drop the copy, and it will not tell
you.

**Who is exposed.** Only integrations that evaluate INLINE. If the upscaler's evaluate is displaced
to an `ExecuteCommandList` — which it must be when the replaced pass is recorded on a deferred
context — then nothing of that pass is still bound and the hazard cannot arise. Which is exactly why
an integration ported *from* such a game carries no guard for it.

**Fix.** Save the compute stage and the output-merger bindings, **unbind the render targets**, do the
evaluate and every delivery copy, then restore. Put the restore in a **destructor**: the delivery
path has several early returns, and one that skips the restore leaves the game drawing into nothing
at all — a far louder bug than the one you were fixing, and one you will attribute to the wrong
change.

The same applies to any passthrough copy you record at the draw position.

---

## B28 — The game's velocity buffer covers MOVING OBJECTS ONLY

⭐ **The most important entry in this file for a new integration, and it is invisible from a trace.**

**Symptom.** Everything the camera moves past smears — which is most of the screen, most of the
time. Movers look fine. It reads as a general "the motion vectors are wrong" and invites a hunt for
a sign or a scale error, both of which are cheap to try and neither of which is the problem.

**Cause.** A game's velocity render target is not obliged to be a motion-vector *buffer*. Ghost
Recon Wildlands writes it from the geometry pass for objects that move and leaves it cleared
everywhere else; static geometry and the sky get their previous position reconstructed **per pixel,
inside the TAA resolve**, from the depth buffer and a clip-to-previous-clip matrix. The TAA branches
on a flag — there, the alpha of the tonemapped colour, written from a full-resolution mask — to
decide which source a pixel uses.

Hand that texture to the upscaler raw and you are asserting "nothing static moved", which during any
camera motion is the worst thing you can say: a zero motion vector does not mean *unknown*, it means
*the previous frame's version of this pixel is directly underneath me* (methodology §16).

**A trace cannot see this.** It shows a full-resolution `R16G16_FLOAT` bound at a sensible slot,
which is exactly what a motion-vector buffer looks like. **Only the TAA's disassembly shows the
branch.**

**Fix.** Write a compose pass that transcribes the game's own branch — both halves, in the order it
takes them — and emit one complete motion-vector image. Dispatch it at the replaced draw's own
position, because the constant buffers the reprojection needs are bound on the *pixel* stage there
and nowhere else.

**Two things that come with it:**

- **Borrow the game's sampler, do not create your own.** A trace records which sampler *slot* a draw
  used and never the sampler's *state*, so whether those taps are point-filtered or bilinear is not
  something you can know. It matters at every silhouette: a linear tap makes the far-test run on a
  foreground/background average, rings every object with wrong reprojected positions, and turns a
  binary "this pixel has a velocity" flag fractional — so a one-pixel halo of static background
  reads a moving object's velocity. `PSGetSamplers` the slot the pass uses, bind it to your compute
  stage, keep your own as the fallback, and log which one you got. That makes the question moot
  rather than answered.
- **Decide what to do with the game's own guard.** Wildlands' discards any velocity longer than 5%
  of the screen in a frame. Transcribing it is the safe default; whether the upscaler prefers the
  lie or the truth for a fast mover is an empirical question, so make it a live switch rather than a
  decision.

---

## B29 — A TYPELESS depth resource cannot be handed to the upscaler

**Symptom.** Feature creation fails, or the depth input is silently wrong. Either way it appears the
moment you move to a game that feeds its TAA the real depth-stencil buffer instead of a linearised
copy.

**Cause.** `CreateShaderResourceView` with a null description on a typeless resource fails — and
creating views for the resources you hand it is exactly what the upscaler's D3D11 layer has to do.
Wildlands binds `R32G8X24_TYPELESS` (`D32_FLOAT_S8X24_UINT`), viewed by the game as
`R32_FLOAT_X8X24_TYPELESS`. Whether NGX maps that particular family correctly is not documented and
not worth finding out at the cost of a run.

**`CopyResource` cannot rescue it either** — it demands the same format or the same typeless family,
and `R32_FLOAT` is in neither with `R32G8X24_TYPELESS`.

**Fix.** Have a compute pass **write** the depth you hand over, as a plain typed format, rather than
copying it. If you already dispatch a motion-compose pass (B28) this is one extra `store` and one
extra UAV: `Load` at the pixel's own coordinate — that is the depth belonging to the colour sample
being reconstructed — while the pass's own maths keeps whatever tap the game uses.

It also *pays for itself*: a full-resolution depth `CopyResource` per frame disappears.

**⚠ It makes that pass load-bearing, so re-check every gate on it.** If the dispatch was behind a
"use motion vectors" ini key, that key now silently disables the whole mod — no depth, no capture,
nothing on screen, and an ini comment promising "stable but ghosty". Move the gate to the one thing
it should decide — whether the *motion* half of the result is handed over — and let the pass always
run. One code path, always exercised.

---

## B30 — A latch released only by DEFERRED-context events, on a pass that runs on the IMMEDIATE one

**Symptom.** The picture freezes on the first frame the mod delivers. The HUD, the menus and the
game's own logic carry on perfectly. It reads as a delivery bug, or as the mod having killed a
render thread.

**Cause.** Ported "capture once per recording" logic. A `bool` on the command list's private data,
set at the capture and cleared in `reset_command_list` and `execute_secondary_command_list`. Both of
those are deferred-context events. **The immediate context is never `Reset` and is never anybody's
secondary**, so on a game whose replaced pass runs there, neither release site ever fires: the latch
sticks true and every subsequent draw is skipped *without capturing*.

**Fix.** Make it a **frame stamp**, not a bool — store the frame number and compare. Still per
command list, so the worker threads an engine records on cannot race each other, and it expires by
itself on both context types.

**The general form, and it is the one worth carrying:** when porting, audit every piece of state
whose *lifetime* is expressed in terms of an event, and ask whether that event still fires on the
new game's context type. Ownership, latches, ready flags and identity chains are all in this class.
See methodology §21.

## B31 — The jitter shadow never fires: the game fills its cbuffer with `UpdateSubresource`, not `Map`

**Symptom.** None. That is the whole problem. Every counter is healthy, the image looks *good*, and
a tester reports success. Ghost Recon Wildlands ran an entire session this way and the report was
"DLAA works well, no artifacts".

**What is actually happening.** DLSS is receiving `InJitterOffsetX/Y = 0` every frame. A constant
zero tells it every sample sits at the pixel centre, so instead of reconstructing from a moving
sample pattern it averages a stack of slightly-offset frames: temporally stable, pleasant, and a
**blur where the point was detail**. It is indistinguishable from success by eye, and it is why this
belongs in a bug catalogue rather than in a checklist.

**Cause.** The inherited jitter shadow watches `map_buffer_region` / `unmap_buffer_region`, which is
correct for a `D3D11_USAGE_DYNAMIC` constant buffer written with `Map(WRITE_DISCARD)`. This engine's
is `D3D11_USAGE_DEFAULT`, written with **`ID3D11DeviceContext::UpdateSubresource`**, which reaches a
ReShade add-on as `update_buffer_region` (and `update_buffer_region_command` if the host routes
recorded updates separately) and **never** as `map_buffer_region`. Nothing errors.

**Why no shader could have told you.** The disassembly says `cb5[12].xy` is the jitter, correctly,
and is silent on how those bytes arrived. **Which CPU-side API filled a constant buffer is not a
property of any bytecode.** Disassembly settles what the GPU reads; only an instrumented run settles
how the CPU put it there. See methodology §21, class 6.

**The space is closed, which is what makes this tractable.** D3D11 offers exactly three ways to put
bytes into a constant buffer:

| route | event | note |
|---|---|---|
| `Map` / `Unmap` on a `DYNAMIC` buffer | `map_buffer_region` + `unmap_buffer_region` | the usual one, and the only one most ports watch |
| `UpdateSubresource` on a `DEFAULT` buffer | `update_buffer_region`, `update_buffer_region_command` | **this bug** |
| `CopySubresourceRegion` from an upload buffer | `copy_buffer_region` | no data pointer; rare for per-frame constants, but it is the remaining hypothesis if the other two read zero |

Watch all of them, funnel them into **one** absorb function so the fingerprint, the per-buffer
shadow and the generation counter cannot drift apart, and **count each route separately**.

**Diagnosis, and the field that makes it possible.** `jitter own=0 fallback=N unresolved=N` with
`map writes=0`. The load-bearing counter is **`unresolved`** — draws where the buffer was *found*
but its generation was still 0, i.e. *"found it, never saw it written"*. Without that liveness
field, `own=0` is indistinguishable from a wrong cbuffer slot, a wrong byte width, a wrong
fingerprint, or the mod not running at all. Methodology §17's rule, paying for itself.

**One trap when you add the counters.** Increment the per-route counter only *after* the fingerprint
passes and `update=0` means two opposite things — "the event never fires" and "the event fires and
our fingerprint is wrong". Add a `fingerprint-rejected` counter beside them and log the first
rejection's actual values. That is the same ambiguity that made `map writes=0` unreadable, one layer
down.

**The `update_*` path is simpler than the Map path, so do not carry the complexity across:** the
write is one atomic event rather than a map/unmap pair (no live-pointer bookkeeping, no
unmatched-unmap hazard), and `size` is the write's own length, so adoption needs no
`get_resource_desc` call and therefore no negative cache to make it affordable.

> 🔴 **B38 is what happened next on this exact path.** "`size` is the write's own length" above was
> true, and the code that shipped did not use it — for a buffer already tracked it copied the
> buffer's ByteWidth from the caller's pointer, and the engine writes those objects as smaller
> boxes. Note also that `size` is `UINT64_MAX` for a whole-buffer update (no box), so it can never
> be compared to a width, or used as a length, without checking for that first.


## B32 — The jitter's SIGN is inverted, and a symmetric pattern hides it completely

**Symptom.** A fine wobble or shimmer **in motion only**. Nothing at all when standing still. Fine
detail — foliage, wire fences, distant railings, text on signs — looks subtly unstable while the
camera moves and settles the moment it stops. Easy to attribute to the upscaler "just being like
that", and easy to miss entirely if you sweep settings quickly (see methodology §23).

**Cause.** The value handed to `InJitterOffsetX/Y` has the opposite sign to what NGX wants.

**Why it is so easy to inherit.** NVIDIA's Programming Guide §3.7.3 requirement 4, verbatim:

> *"Use the same co-ordinate and direction system as motion vectors (see 3.6.1 above)."*

**So the jitter's sign and the motion-vector's sign are one decision, not two.** If an engine's
screen-space direction convention is flipped relative to the game you ported from — the thing you
detect as "this TAA fetches history at `uv + mv` where the last one used `uv - mv`", and fix by
flipping `InMVScaleX/Y` — **then the jitter must be flipped with it.** Ghost Recon Wildlands caught
the motion-vector half (it is loud; it smears) and missed the jitter half, because the only thing
connecting them is that one sentence in a PDF. It survived four test runs.

**Why a still frame can never show it.** If the game's jitter pattern is *symmetric* — and a
two-phase `±(0.25, 0.25)` pattern, i.e. the D3D standard 2× MSAA sample pair, is perfectly
symmetric — then negating both components **maps the sample set onto itself**. The positions do not
move. Only the frame-to-frame *assignment* flips, so every frame is misregistered by half a pixel in
the opposite direction to its neighbour. There is no counter anywhere that can name it and no static
image in which it exists.

**Deriving the right sign from the game's own disassembly.** Find how the game's TAA un-jitters its
current-frame fetch. If it samples at `p - j` to get the content belonging to pixel centre `p`, then
the content belonging to `p` *sits* at `p - j`, so the jittered projection displaced the image by
`-j`. NGX asks for the displacement applied to the projection matrix (§3.7.3.3), so it wants `-j`
and the raw cbuffer value must be negated. If the game samples at `p + j`, pass it through.

**NVIDIA expect this and say so.** Guide §8.4: *"Different rendering engines implement sub-pixel
jitter in different ways. Some flip or scale the amount of the offset."* §8.4.1.6.c prescribes the
remedy — negate or scale the component before the call. **Negating is the documented fix, not a
hack.**

**How to settle it in one run rather than four builds.** Ship a live, history-resetting `[Debug]`
control with five positions — as-is, negate X, negate Y, negate both, force `(0,0)` — behind a
verbose log level. Force-zero is the control that answers *"is the jitter involved at all?"*, since
it reproduces the pre-jitter build exactly. Add halve and double if you also want to rule out a
scale error; those are NVIDIA's own debug configs 1 and 5.

⚠ **Reset the upscaler's history on every change** (`InReset`), or the first second after each switch
mixes two conventions and is exactly the interval a tester judges. And **give each position minutes,
not seconds** — methodology §23 exists because this bug was declared absent by a sweep that was too
fast, and that wrong conclusion reached three documents.

**Log both numbers.** The periodic report must print *what the game stored* and *what the upscaler
was handed*, separately. In normal operation they differ by a sign, and conflating them is precisely
how a sign bug survives a log review.

---

## B33 — The NVCP "layered on DXGI" present method DEADLOCKS the title, and there is no app-side fix

**Symptom.** With the NVIDIA driver profile for the game set to
**Vulkan/OpenGL present method = "Prefer layered on DXGI Swapchain"**, the game shows a black
fullscreen window and never presents. Not slow — **zero `vkQueuePresentKHR` calls, ever**. Alt-tab
is impossible, Task Manager may be unreachable, and the machine can need a sign-out.

**Why you will meet it.** Layering is the *only* route to DWM independent flip, and independent flip
is the only route to **VRR/G-Sync** on a DXVK title (`dxvk-vulkan.md` §10). So any tester who wants
G-Sync will set this, and it is also a common *global* setting left over from another title.

**How to tell it apart from your own bug — in one launch, for free.**

> **Reproduce it on VANILLA DXVK with your entire stack absent.** If the bare game plus upstream
> DXVK hangs the same way, you are done: it is not yours. This costs one launch and it is the single
> most valuable measurement in this entry. One project spent **four builds and five test runs**
> proving levers dead *after* this repro was already on record.

**The fingerprint**, from self-written minidumps (`methodology.md` §24 — the watchdog dumps itself,
because you cannot reach the desktop):

```
vkCreateSwapchainKHR <native res> -> VK_SUCCESS, 3 images
vkAcquireNextImageKHR             -> VK_SUCCESS, image 0
vkCreateDevice (caller d3d11.dll)        <- ~200 ms later, a SECOND VkDevice
...nothing. 0 presents.

137 threads, ~29 blocked on one ntdll SRW/condvar wait
  2-3 threads carry BOTH nvoglv64.dll AND DXVK's d3d11.dll, blocked at IDENTICAL addresses
  your shim: 0 threads    NGX/DLSS: 0 threads    NVIDIA overlay + RTSS: loaded, 0 threads
```

⚠ **Tag stacks by module PATH, not base name** — a DXVK process has two `d3d11.dll` and two
`dxgi.dll`, and a leaf-name survey will invent a mechanism for you (`methodology.md` §24a).

**Everything that does NOT fix it** (all measured, Ghost Recon Wildlands, NVIDIA 595.97, RTX 3090):

- present mode `IMMEDIATE` → `FIFO` (`dxgi.syncInterval`) — hang byte-identical, same offsets
- hiding `VK_KHR_present_wait` / `VK_KHR_present_id` / `VK_EXT_swapchain_maintenance1` from DXVK,
  **including** clearing their feature bits and unlinking their pNext structs — clean negative
- disabling the NVIDIA overlay / Ansel — it is on **zero** blocked stacks
- DXVK 2.5.3 vs 3.0.2 — both hang
- removing the mod entirely — **still hangs**

**What to do.** Ship on **Auto / Prefer native**, document the setting on the mod page as the one
thing outside the folder that breaks the game, and **tell users plainly that VRR is unavailable on
this title** rather than sending them to Profile Inspector for a G-Sync mode that is not the gate.
Report the dump upstream — `dxvk#5429` is an open Wildlands hang of this class.

**Related.** `dxvk-vulkan.md` §8 (every VRR route, all closed), §9 (the fps × alt-tab × HDR trade),
§10 (the VRR correction and this dead end), `methodology.md` §24 (self-dumping watchdogs and the
four instruments that lied while diagnosing this).

---

## B34 — ⭐ `InReset` IS NEVER SET: DLSS carries history straight across every loading screen and area change

**Symptom: none you would file a bug about.** A brief ghost or smear on the first frame or two after
a loading screen ends or the player crosses into a new area. It reads as "the upscaler is a bit
flaky at transitions" and gets attributed to the preset.

**Cause.** DLSS accumulates history and reprojects it with the motion vectors. At a cut there is no
meaningful previous frame, so the vectors point at content unrelated to what is now on screen.
NVIDIA's answer is `NVSDK_NGX_Parameter_Reset` / `InReset` — "discard the history this frame".

On AC Origins the mod's own `EvaluateParams` had carried the flag since the port:

```cpp
bool reset = false;   // history discard (resolution change, cut)
```

declared, documented, and wired through to `eval.InReset`. **Nothing in the codebase ever assigned
it.** `InReset` was true only on the first evaluate after a feature creation. Found 2026-09-03, by
accident, while chasing something else entirely.

**This is B23 wearing different clothes** — *a stub that is safe when empty is a stub nobody notices
is empty* — and it is worth a separate entry because the empty stub here is **NVIDIA's own API
surface**, not the port's. Grep for every NGX parameter your wrapper exposes and check each one has
a writer. `InReset` is the one most likely to have none, because nothing breaks without it.

### Finding the cut for free — do not build a detector, look at what you already shadow

Any DLSS integration already shadows the TAA constant buffer on the CPU, because that is where the
**jitter** comes from. That same shadow almost certainly contains per-scene constants, and a change
in one of those IS the cut — on the right frame, with no readback, no latency and no new GPU work.
**A cut detector that is even one frame late has missed the only frame it was for**, so this
property is the whole game.

On ACO it was `MaxViewDepthParams` (CB5 `f[28..31]`, the TAA's own far-depth threshold inputs).
Measured over a session: **2 detections per transition, 0 otherwise, zero false positives.**

⚠ **Latch the flag onto the CAPTURE, not into a global.** The evaluate can run frames after the
capture; the reset has to land on the evaluate for *that* frame.

### 🔴 TEST THE INPUTS, NOT THE DERIVED QUANTITY

The obvious comparison is the value the shader actually branches on — here the threshold
`(f28 - f29) / (f30 - f31)`. **That would have missed the loading screen entirely.** Its value read
`1200.19` on both sides of the transition while `f29` and `f31` both moved; the ratio landed back on
the same number.

> **A function of several variables can be unchanged while every variable in it moves.** The derived
> value is what the *program* cares about; the inputs are what the *state* is. When detecting a
> change of state, compare the state.

### Prove which floats are usable, do not guess

Ship a per-float "changed materially this frame" tally alongside the fix and read one session of it.
On ACO, of 32 floats:

| floats | over four 600-frame windows | verdict |
|---|---|---|
| two of them | **598-600 of 600** | per-frame values, useless |
| four of them | 17/26/24/**207** — the 207 window is the high-camera-motion one | **motion-correlated**, would fire constantly |
| two of them | never change | no signal |
| **`f29`, `f31`** | **2, 2, 0, 2** — 2 per transition, 0 in the window with none | ⭐ the only clean signal |

A "any float changed" detector would have fired on nearly every frame. One session of tallies
settles it; an argument does not.

### Safety, and why this is not the risky change it sounds like

`InReset` is a **per-evaluate flag on an existing feature**. It creates and destroys nothing. That
distinction matters on a DXVK stack where the enable/disable path — which *is* feature create/destroy
— has been unstable enough that the mod forces DLSS permanently on. Nothing here goes near it.

Worst case from a false positive is **one soft frame**. Put it behind an ini key anyway, default on,
and log every detection so the first session reports its own false-positive rate.

**Verify it ARRIVED.** Print `InReset` in the evaluate's own parameter dump and count the
occurrences — 7 in the ACO session, the 6 cuts plus the feature-creation reset. Setting a bool is
not evidence that NGX received it (§17, and F34 in the sibling skill).

---

## B35 — ⭐ BLOCKY transparents when upscaling: a HALF-SIZE MSAA BUFFER IS NOT A HALF-RES BUFFER. Count the samples before you diagnose.

**Symptom:** fire, smoke, god rays, volumetric fog look **blocky / chunky** — not ghosted, not
trailed — and it gets dramatically worse the further below 100% render scale you go. Sharpening and
preset changes do nothing.

🔴 **This is a DIFFERENT bug from B10 and the two get conflated constantly.** B10 is *ghosting* from
missing motion vectors. This one is *spatial*. If you diagnose blockiness with B10 you will conclude
"unfixable, transparents have no MVs" and stop — which is what happened on Assassin's Creed Origins
for several sessions.

🔴 **CORRECTED 2026-09-03, and the correction is the entry.** This section previously said the cause
was that "the transparents were never rendered at your render resolution", citing a `860x360` target
on a `1720x720` frame. **That was wrong, and it was wrong in the most seductive way: the number in
the resource list was right and the inference from it was not.** A D3D11 capture of the vanilla game
settled it in three reads. Everything below the divider replaces what stood here.

### Why "half the width and height" did not mean half resolution

The buffer was `860x360` **with 4x MSAA**, and the resolve was this, in full:

```
dcl_resource_texture2dms(4) MSAATransparentConvertFromMSAA_msaaColor (t86)
dcl_uav_typed_texture2d    MSAATransparentConvertFromMSAA_outputTexture (u0)
0: bfi r0.x, l(1), l(1), vThreadID.y, l(0)      // sample = (y&1)*2
1: bfi r0.x, l(1), l(0), vThreadID.x, r0.x      //        + (x&1)
2: ushr r1.xy, vThreadID.xyxx, l(1, 1, 0, 0)    // source texel = threadID >> 1
4: ld_ms r0.xyzw, r1.xyzw, msaaColor.xyzw, r0.x
5: store_uav outputTexture.xyzw, vThreadID.xyyy, r0.xyzw
```

**That is a de-interleave, not an upscale.** Output pixel `(x,y)` takes MSAA sample `(y&1)*2+(x&1)`
of source texel `(x>>1, y>>1)` — one sample per output pixel, nothing filtered, nothing duplicated.
`860 x 360 x 4 samples = 1,238,400 = 1720 x 720 exactly`. **The sample count is conserved.** The
half-size target is a *container* for a full-resolution image, and the game's own name for the pass
says so.

And the shading is not half-rate either. The particle pixel shaders declare

```
dcl_input_ps linear sample v1.xy
```

— the **`sample` interpolation modifier, which forces sample-frequency execution**. Those draws run
once per MSAA sample: 1,238,400 invocations, i.e. full render-resolution shading.

### What the defect actually is

Not every transparency draw asks for `sample`. The ones that do not shade **once per texel**, and the
de-interleave then scatters that one colour to four output pixels — a literal 2x2 block of identical
pixels inside an otherwise full-resolution layer. Those blocks are what you are looking at.

⭐ **Measure it, do not eyeball it — and the measurement needs its control.** Export the
de-interleaved output and compare neighbouring pixels *within* a 2x2 block against neighbours
*across* a block boundary:

| pairing | mean \|diff\| | exactly equal |
|---|---|---|
| horizontal **intra**-block | 57.7 | **14.6%** |
| horizontal **inter**-block | 88.0 | 0.23% |
| vertical **intra**-block | 64.4 | **14.9%** |
| vertical **inter**-block | 98.2 | 0.22% |

(ACO, night scene with fire, gated to pixels above ~12% intensity so the statistic is not dominated
by near-black texels.)

🔴 **The inter-block row is the whole measurement.** The first version of this test reported only
"65% of intra-block pairs are exactly equal" and that number was meaningless: it is an 8-bit PNG
export of an FP16 buffer, so dim neighbours quantise together no matter what the shading rate is.
The inter-block pairing runs the same content through the same quantiser and differs only in which
pixels are paired — and it comes back at **0.2%**. A 60x separation that survives every brightness
gate is a real population of pixel-frequency draws; the raw 65% was mostly quantisation.

### What this rules out, and what it opens

- 🔴 **The game's particle quality setting is NOT the lever.** ACO sits at `Particle=0` and has no
  in-game control for it, which made it look like the obvious cheap win. It is not: the resolve
  **declares no constant buffer at all** (`constant_blocks: []`, resources `t86` and `u0` only), and
  the halving is a hardcoded `ushr`. There is no scale factor for a setting to reach. Nothing about
  the geometry of this pass is configurable.
- **Raising render scale still works**, for the ordinary reason, and now you can say why.
- ⭐ **The resolve is a replacement target, and a small one.** Seven instructions, one SRV, one UAV,
  no constants — far easier to intercept than the TAA pass a DLSS mod already replaces. A resolve
  that *detected* the equal-sample case (all four samples identical → this texel was shaded per-pixel)
  and interpolated from neighbouring texels instead of replicating would smooth exactly the blocky
  population and leave the sample-frequency content untouched. Untried at time of writing.

### The rule

> **A render target's dimensions are not its resolution.** Multiply by the sample count before
> concluding anything, and read the resolve: `ld_ms` at `threadID>>1` scatters samples and conserves
> them, while a `sample`/`Load` at a scaled UV genuinely upscales. The two look identical in a
> resource list and differ completely in what they cost you.
>
> Then check the *shading rate* separately from the storage: `dcl_input_ps ... sample` in the
> disassembly is the difference between a full-resolution layer and 2x2 blocks, and it is per-draw,
> so the answer can be **both** in the same frame. That is why the artifact looked like a uniform
> resolution loss and was not.

---

## B36 — ⛔ The K/J pan smear is NOT history starvation, and the fix keyed on it repairs nothing

**Not a bug in your mod. A closed route, recorded so the next person does not spend four builds
re-opening it.** This entry supersedes the causal claim in §16's original title and the design in
§26; both now carry correction blocks pointing here.

### Symptom

Panning the camera smears a band at the frame border on DLSS presets **J and K**. Static shots are
clean. Presets **F and L** on the same scene, same camera, same motion vectors show **nothing**.

### The diagnosis that was wrong, and how it survived three builds

*"Content sliding in from off-screen has no previous-frame sample, so the temporal accumulator has
nothing to stack."* Plausible, matches the symptom's location, and **false**.

An instrument was built that painted the starved set per pixel (`prev_uv = uv − mv`, starved if it
left the frame). It was run beside the artifact, the shapes matched, and that was written up as
**CONFIRMED**. It was not — see §27a. **During a pan everything interesting is at the leading edge**,
so a set anchored there overlaps the artifact whatever the cause.

### The two things that actually settle it

**1. The free one, available before any build.** F and L see the **identical** starved set. Starvation
is a property of the camera and the scene, not of the network — so if it caused the artifact, every
preset would show it. One dropdown change, zero builds, and it refutes the hypothesis outright.

> When a suspected cause is a property of the SCENE and the artifact is a property of a
> CONFIGURATION, the configuration axis is the falsifier. It is usually already in the settings panel.

**2. The measurement.** AC Origins, 1720x720 → 3440x1440, preset K. Per frame, the starved set's
share of the frame against its share of where the output disagrees with the current frame:

| starved share of the FRAME | starved share of the DISAGREEMENT |
|---|---|
| 11.36% | 5.4% |
| 10.24% | 6.7% |
| 9.96% | 3.4% |
| 8.21% | 1.1% |

Consistently **two to eight times below** its area share. Starved pixels are **depleted** in the
artifact, not enriched.

**The mechanism, and it generalises to every temporal upscaler:** for a pixel with no history the
network falls back to reconstructing the CURRENT frame *spatially*. Its output there is close to the
current frame **by construction**, so starved pixels are among the *least* inventive in the frame.

### What was built on the wrong diagnosis, and what it measured

A post-pass on the DLSS output — the §26 route, editing the output rather than an NGX input, which
is still the right instinct — blended starved pixels toward the current frame's render-resolution
colour, ramped by starvation depth.

- It ran: **96–99% blend strength over up to 17.8% of the frame**, confirmed by counters *and* by the
  NGX debug overlay being erased inside the repaired region.
- It produced **no improvement**, plus a **visible quadrilateral seam** at the repaired region's
  boundary (the previous frame's frustum, reprojected) which sharpened as the feather narrowed.
- Why: it replaced DLSS's **trained** spatial fallback with a **bilinear** one. Strictly worse.

### Verify (on any title, in one run)

Compute `|output − current frame|` and split it by whether the pixel was starved. Print the set's
share of the **area** next to its share of the **signal**. Share-of-signal below share-of-area means
starvation is not your mechanism, whatever the shapes look like.

⚠ **Do not judge this from the picture of `|output − bilinear(input)|`.** That metric is dominated by
*detail reconstruction* — it comes back a clean edge-detect, hot on masonry and foliage, cold on flat
sky, and the ghosting is invisible underneath it. The tell that you are looking at the wrong term:
**it reads the same whether the camera is still or panning hard.** Compare at matched frequency
instead (box-filter the output down to the input's resolution and diff there); the Luma Graphics
Analyzer implements exactly this in `Source/Core/utils/recon_export.hpp`
(`docs/UPSCALER-RECONSTRUCTION.md`).

### The answer for a player

There is no fix on the mod's side. **K** (sharp, smears) versus **F** (clean, cheapest, older CNN —
and its softness is what the sharpness slider exists to put back) versus **L/M** (clean, ~50% of the
frame rate on a card with no FP8 path). A newer `nvngx_dlss.dll` ships newer J/K weights and is the
only remaining thing that reaches the network. Present the trade; it is not yours to make.

### ⚠ The one caveat on the split, and which leg the conclusion stands on

The starved set is computed by reprojecting each pixel with its own motion vector. **If the game's
velocity buffer SATURATES during a fast pan, that set is built from clamped vectors during exactly
the frames that matter** — measured on the same game's DXVK stack: 72–78% of the field pinned at the
ceiling during a hard pan (`fsr3-fg-modding` bug catalog, the F42 update). A clamped vector
under-states displacement, under-counts the starved set, and biases the split *downward* — the same
direction as the conclusion drawn from it.

**The conclusion survives because it does not rest on that leg.** The preset argument — identical
vectors, different behaviour — is independent of motion-vector accuracy entirely, which is why it is
listed first above.

> Two independent legs, and one of them free of the instrument's own weaknesses, is what "closed"
> should mean. **When you write up a measurement, say which leg the conclusion is standing on** — and
> if the answer is "only the one my instrument produced", characterise the instrument's inputs before
> you call anything closed. `mv_export.hpp` / `docs/MOTION-VECTORS.md` question 4 (*range*) is that
> check for a velocity buffer, and it takes one export.

---

## B37 — ⭐ B36 CONFIRMED FROM A THIRD DIRECTION, by an instrument built for a different subsystem (2026-09-05)

**Nothing new to fix. This exists because the confirmation arrived from somewhere B36 never looked,
and that is worth knowing about how these two subsystems sit together.**

While confirming an unrelated FSR frame-generation artifact, an overlay was added that paints the FG
blend decision onto the frame — magenta wherever a pixel shows one source frame verbatim instead of
interpolating (`fsr3-fg-modding` **F42**). It lit up, among other things, **a solid band around the
entire frame border**.

The obvious FG-side reading was FSR's `bPosOutside`/`bNegOutside` gates, which do fire there and had
already been measured at ~7.8% of pixels under motion. The tester read the same picture differently
and unprompted:

> *"the big ones at the edge of the screen are probably caused by lack of DLSS history in those
> parts, presets K and J produce visible smearing when camera is panned, presets F/L/M don't"*

That is **B36's conclusion, reached independently, from a different instrument, in a different
subsystem, by someone who was not looking for it.** It also matches this project's own separately
measured note on preset F — *"+17.7% frame rate and no screen-edge smear, but a softer image"*.

### The two things to take from it

🔴 **A frame-border artifact under FG has two independent causes, and they are co-located.** FSR's
outside-gates genuinely fire there (no source data exists in either frame — that region is
*outpainting*, not inpainting, and no FG-side fix reaches it). The upscaler's pan smear also lives
there, on K/J only. **Do not attribute a border artifact to one of them without checking the other**,
and note that only one has a lever: the preset.

⭐ **A cross-subsystem confirmation is the strongest kind available, and it is usually free.** B36's
own falsification of the starvation hypothesis was careful and internal to the DLSS stack. This
confirmation cost nothing — it fell out of an instrument built for FG — and it is independent in
every respect that matters: different code, different measurement, different observer.

> When you build any whole-frame visualisation, **show it to the tester without telling them what to
> look for.** The FG overlay was built to answer a question about the character; the border finding,
> the "these were worst-case screenshots, not gameplay" correction, and this confirmation all came
> from the free-text description that came back. See `fsr3-fg-modding` §44.1.


## B38 — ⭐ Crash after ~an hour, ACCESS_VIOLATION READ at a PAGE-ALIGNED address inside the add-on: the cbuffer shadow copied the BUFFER's width, not the WRITE's length (2026-09-09)

**Symptom.** Three reports on Ghost Recon Wildlands: `0xC0000005 ACCESS_VIOLATION READ` inside
`Wildlands-DLSS.addon64` at the same module offset within a build (`+0x3C981` on one build,
`+0x3C091` on the next), roughly an hour into play, DLSS engaged or not, once preceded by
stuttering. Fault addresses `0x…68890000`, `0x…73960000`, `0x…6D0E0000` — **page-aligned, every
time.** The crash report's "last handler" said `draw`; the fault was in `update_buffer_region`.

**Cause.** The B31 path. ReShade's `update_buffer_region` hands the add-on `size` = the D3D11 box
extent, or `UINT64_MAX` for a whole-buffer `UpdateSubresource` (read out of the v6.8.0 hook,
`source/d3d11/d3d11_device_context.cpp`). For a buffer already in the watch table the add-on
ignored it and copied the buffer's **ByteWidth** (320) from the game's pointer. The engine reuses
its 320-byte constant-buffer objects for unrelated constants and writes them as **boxes** — 160,
224, 288 and 304 bytes were seen — so every such write over-read up to 160 bytes past the game's
staging block. Harmless until that block is the last thing in its committed region, which at ~5
such writes a frame comes round about hourly. **The driver never faulted: it reads exactly the box.**

**How it was found.** A reporter pulled the registers out of a ScriptHook crash log: `vmovdqu ymm5,
[rdx+r8-0x20]` with `r8 = 0x140`, the source pointer `0xA0`–`0x130` bytes short of a page end in
five faults. The shipped PDB mapped their caller return address to the instruction after
`call memcpy` in `absorb_taa_cbuffer_write`, with the length register set from `min(avail, 0x140)`;
the previous build carried the identical code. Every claim in that report was correct. **And the
log had carried the evidence for a fortnight:** `fprint-rejected=600` per 600 frames — the unrelated
writes into tracked objects, one a frame, in bursts of thousands during streaming — each one an
over-read that had not yet reached a page end.

**The rule — methodology §20 gains a third row.** Same offset + page-aligned READ address +
fixed-size copy ⇒ **over-read off a smaller source**. A dead pointer faults at arbitrary addresses;
a null one at a small constant offset; this one at `xxxx000` with the same instruction. Two checks
settle the class: *does the driver read the same bytes without faulting?* (then you are reading
more than the write) and *which counter runs before the crash site at the hazard's frequency?*

**Fix (Wildlands `WL-019`).**
- bound the copy by the callback's `size` unless it is `UINT64_MAX` (whole buffer = ByteWidth);
- the one `memcpy` from game-owned memory runs under an SEH guard (`__try` in a function with no
  C++ objects): a fault is counted, logged once and skipped, and the driver — which reads the same
  bytes next — crashes exactly as it would without the add-on. **Fail toward vanilla: never be the
  first reader to fault on the game's pointer**;
- writes shorter than the bytes the fingerprint reads (208 here) are never copied (`short=`); TAA
  writes that pass the fingerprint and are shorter than their buffer count as `partial=`; guarded
  faults as `faults=` (expect 0). The first write of each distinct length into a tracked buffer
  prints once, so the next log carries the size profile that this crash had to be
  reverse-engineered out of register dumps;
- adoption through the update route still requires an exact-size box: a whole-buffer write has no
  length without a desc query per call, and guessing the width is precisely the overrun removed.

**Two side findings from the same reports.** The process-wide breadcrumb named the busiest handler,
not the guilty one — it is `thread_local` now (§20). And the size-rejection counter on that path ran
5–12 *thousand* times a frame on one atomic from several recorder threads, which the first reporter
had picked out as a hitch suspect straight from the interval line (`size-rejected=3138233` beside a
59 ms frame); it is striped by thread now. A crash report should carry the registers, the bytes at
`rip` and a module+offset stack walk (`RtlVirtualUnwind`, no dbghelp) — the reporter should never
have needed a third-party crash logger to hand you the instruction.
