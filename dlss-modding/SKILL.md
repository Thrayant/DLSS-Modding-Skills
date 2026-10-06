---
name: dlss-modding
description: Retrofitting NVIDIA DLSS Super Resolution (DLSS/DLAA + upscaling) into games that don't support it, via the Luma Framework (ReShade addon, DirectX 11) — optionally on top of DXVK with an NGX Vulkan backend. Use when adding DLSS to a new game, debugging DLSS image quality (ghosting, flicker, black screen, wobble, blur), fixing DLSS performance/CPU overhead, or making DLSS work with DXVK, exclusive fullscreen, G-Sync, or HDR. Battle-tested on Assassin's Creed Origins; distilled from that project's full history including every failed approach.
---

# DLSS Modding (Luma Framework / DX11 / DXVK)

This skill encodes how to inject DLSS into a game that never shipped it — and, more importantly,
**how to think while doing it**. It was distilled from a complete, shipped integration
(Assassin's Creed Origins: DLAA + true upscaling, SDR + HDR, on DXVK with a custom NGX Vulkan
backend, at near-native CPU cost). Everything in here was either verified in-game or is an
explicitly-marked hypothesis. The worked example lives in the Luma Framework repo
(`C:\Claude\dev\Luma-Framework` — 🔴 **deleted 2026-08-10 after the Luma-free rebuild shipped.** Its
live descendant is `C:\Claude\AC Origins DLSS (DXVK)`; the original branch survives as a git bundle at
that project's `reference/luma-aco-branch.bundle`, restorable with
`git clone -b aco-dlss-fsr-fg reference/luma-aco-branch.bundle luma-aco`. Every Luma path quoted in
these references is a path into that bundle now, not into a working tree).

**⚠ Luma is the HOST of the worked example, not a requirement of the technique.** A second project
at `C:\Claude\dev\DLSS-DX11` does the same job **standalone** — a `version.dll` proxy plus MinHook,
NGX's **D3D11** backend, no Luma, no ReShade, no DXVK — because it is published as original work.
When you are in that folder, read its `CLAUDE.md` and `docs/ARCHITECTURE.md` first: **the phases,
the DLSS input contract, the failure-mode-names-the-input rule and the whole of
`methodology.md` transfer unchanged.** What does not transfer is anything naming Luma's own
machinery (`DrawStateStack`, `native_shaders_definitions`, the trace dump, the Vulkan interop) —
translate those to that project's host rather than assuming they exist. Note also that its
D3D11 evaluate pays the internal NGX sync (B11) *by design*; that is the price of not requiring
DXVK, not a bug to fix. 🔴 **CORRECTED 2026-10-07: that "sync" was NVIDIA's on-screen DLSS
indicator (`ShowDlssIndicator`); with it off the native D3D11 evaluate costs 0.06-0.10 ms (B11).**

**Scope: DLSS Super Resolution only.** Frame generation, HDR grading mods (RenoDX), and frame
limiters are separate concerns. Do not blend them into this workflow even if they coexist in the
same game folder.

**Latency / NVIDIA Reflex is its own skill: `reflex-injection`.** Read it before adding Reflex to a
DLSS mod, and the moment anyone reports that *enabling Reflex costs frame rate* — that was a real
shipped bug (the sleep landed at the end of a frame instead of at the start, and cost 21% at preset
L), and the diagnosis lives there rather than here. One fact from it belongs in your head while
working in *this* skill: **NGX's D3D11 evaluate already drains the render queue every frame (B11),
which is precisely the job Reflex exists to do — so on a native-D3D11 stack Reflex will measure as
doing almost nothing, and that is the expected result rather than a broken integration.**
🔴 **CORRECTED 2026-10-07: that drain was the DLSS on-screen indicator's cost (B11). With the
indicator off the evaluate does not wait on the GPU, so Reflex may have real work on these stacks;
unmeasured.**

## File map (read on demand — do not preload everything)

| File | Read it when |
|---|---|
| `references/methodology.md` | **Always, early.** The debugging doctrine: how to design test runs (decision tables), read logs, kill hypotheses, and when to stop — the transferable core of this skill. Its digest (the accreted corrections, newest first) is at the top of the file. The sections that most often save a run: §20 (crash reports as a set — three address signatures, three bugs), §21 (porting to "the same engine": seven silent classes), §16 (the pan smear is a preset behaviour, not starvation), §17 (readback probes fail silently five ways), §29 (ask who calls submit before proposing any port as a performance fix). |
| `references/dx11-luma-integration.md` | Doing the actual integration work: TAA replacement, inputs, upscaling, perf, HDR. Contains code patterns. |
| `references/dxvk-vulkan.md` | The game runs (or should run) on DXVK: the Vulkan backend, the shims, FSE / G-Sync / HDR presentation. Digest at the top of the file. Read §10 before promising VRR on a DXVK title (DXGI layering is the only route, and it deadlocks some titles — B33), §9 for the three-way fps × alt-tab × HDR trade, §11 for the own-flip-model-swapchain route that §8 and §10 both missed. |
| `references/bug-catalog.md` | **First stop when debugging any symptom.** B1–B38 with diagnosis narratives, not just fixes; the quick triage index below maps symptoms to entries. Digest at the top of the file. Read B11's correction before proposing any port as a performance fix, B31/B32 for the two bugs whose symptom is "the mod works", B25 and B38 for crash reports, B33 for the one that is not in your mod at all. |
| `references/tools-reference.md` | You need a concrete command: shader dumping, DLL forensics, crash/hang dumps, build/deploy. ⭐ **Its FIRST entry is the one to read before any recon at all: check whether the game ships its shaders as plain DXBC in a container DLL.** Ghost Recon Wildlands does — 1932 blobs in `shadercontainer_engine_win64_f.dll`, each addressable by exactly the CRC-32 the trace reports — and that closed its entire Phase 0 **offline, in about a second, before a line of game-specific code existed**, including two facts (B28, B29) no trace could ever have shown. Ten minutes to find out; it can save the whole recon phase. |

## Session-start protocol

How to open a session depends on which of three situations you're in. Identify it first.

**A. Continuing an existing integration.** Read the project's memory/log completely before
touching anything. Past sessions recorded which hypotheses are DEAD — re-trying them wastes a
user test cycle. Check the deployed build is what the log says it is (file sizes, build-marker
log line) before trusting any symptom report. The single most expensive mistake in this class of
work is debugging a stale binary.

**B. Starting a new game integration.** Do recon before writing code:
1. What renderer/API? Luma requires DX11. DX12 → see the DX12 section at the bottom.
2. Does the game have TAA? DLSS *replaces* TAA — a game with no TAA has no jitter, no motion
   vectors, and no insertion point; that's a much bigger project (you'd have to add jitter to the
   projection matrix yourself). Verify TAA exists and find its pass first.
3. Does the game render at reduced resolution natively (a "resolution scale" slider)? This
   determines whether "upscaling" means taking over an existing composite pass (easier — ACO
   path) or injecting resolution reduction yourself (harder, not covered here).
4. Look at existing Luma game modules for the closest analog before designing anything.
   Dishonored 2 = clean minimal deferred-context TAA replacement. ACO = the hardened
   everything-went-wrong-and-got-fixed version. FFXV = has an MV-decode compute shader.
   Copying a proven shape and adapting beats designing from scratch.
5. Ask the user up front: SDR or HDR as the real play config? DXVK or native D3D11? Which GPU?
   These change design decisions (color flags, backend choice, preset defaults) that are
   expensive to retrofit.
6. **Can you get the game's shader bytecode without a run?** Check for a shader container DLL or a
   loose `.cso` folder before building anything (`tools-reference.md`, first entry). Where it
   works it collapses the whole of Phase 0 into a script.

> **B′. Starting a PORT of an existing integration to another game.** This looks like the cheapest
> mode and it is the one that fails most quietly. **Read `methodology.md` §21 first.** Five classes
> of inherited fact are commonly wrong on the new title and four of them produce no error at all;
> the operative rule is *port the METHOD that produced the constant, not the constant.* Then do B's
> recon anyway, in full, as though there were no previous game — because the previous game's answers
> are exactly what will read as already-established.

**C. Debugging a reported symptom.** Go to `bug-catalog.md` FIRST. Most "new" DLSS bugs are one
of the 30 recorded ones wearing a different costume — the physics (resource reuse, pipelined
recording, jitter corruption, colorspace chains) are engine-independent. Only after the catalog
misses do you start fresh diagnosis, using `methodology.md`.

⚠ **And check the symptom is the mod's at all.** Two of the 30 are not, in the way they first look:
B24 (the engine skips its own resolve on some frames) and B25 (another module's device, not yours).
Both were chased for a while as delivery bugs before the counters said otherwise. Before designing a
fix, ask what the *host* is allowed to do that your design assumes it will not — see
`methodology.md` §7 and §20.

## The DLSS contract — what the game must supply

DLSS replaces the game's TAA resolve. Everything TAA consumes, DLSS consumes:

| Input | Requirement | Failure mode if wrong |
|---|---|---|
| **Color** | Pre-TAA, **jittered**, current-frame scene color | Fed post-TAA color → double temporal filtering, smear |
| **Motion vectors** | Per-pixel screen-space; DLSS convention: *previous − current*, in pixels (see below). ⚠ **Confirm the game's velocity buffer actually covers the WHOLE frame — B28.** It may carry movers only, with everything static reprojected from depth inside the TAA. A trace cannot tell you; the TAA's disassembly can | Ghosting on movers; inverted = everything smears backwards; **movers fine but the whole world smears = B28** |
| **Depth** | The TAA pass's own depth input; `inverted_depth` flag must match its ordering | Patchy dragging around moving silhouettes (depth drives motion dilation) |
| **Jitter** | The EXACT sub-pixel offset this frame was rendered with, in pixels, **with the same sign convention as the motion vectors** (guide §3.7.3.4 — they are one decision, not two: B32). ⚠ **Confirm it is arriving at all**: a `Map`/`Unmap` shadow is silently dead against a `DEFAULT` cbuffer written with `UpdateSubresource` (B31) | Wobble, sizzle, "parts of the image trying to move"; **wobble in motion ONLY, nothing when still = the sign (B32)**; **no artifact at all, just soft = never arrived, DLSS got (0,0) (B31)** |
| **Exposure** | 1×1 texture; constant 1.0 is correct for post-tonemap LDR input | Flickering brightness (rare with constant input) |
| **Bias mask** (optional) | Game's "responsive AA" mask for particles/water | Flat/wrong-colored water, particle trails |

Semantics that are routinely gotten wrong:
- `hdr` flag = **"input color is linear"**, NOT "output is HDR". Post-tonemap gamma 8-bit ⇒
  false. FP16 scRGB ⇒ true. Decide from the *actual texture format and a trace*, never from
  whether the game "is in HDR mode".
- MV scale: if the game's TAA samples history at `uv - motion` (check the disassembly), then
  `mvs_x_scale = -render_width`, `mvs_y_scale = -render_height` converts UV-space MVs to DLSS's
  expected convention unchanged. Every Luma game uses this; `-1/-1` is almost always a bug.
- Jitter units: some engines store it in pixels, some in UV. Applying a UV→pixel conversion to
  an already-pixel value was a real ACO bug. The reflection dump + magnitude sanity check
  (|jitter| ≤ ~0.5 px per axis) tells you which you have. Read the game's own un-jitter
  expression: `pixel = uv * size - jitter` means pixels, full stop.
- 🔴 **Jitter SIGN is the same decision as MV sign.** Guide §3.7.3.4: *"Use the same co-ordinate and
  direction system as motion vectors."* So if you flipped `InMVScaleX/Y` because this engine fetches
  history at `uv + mv` instead of `uv - mv`, **you must flip the jitter too**. Missing half of that
  pair cost the Wildlands port four runs — see B32, including how to derive the sign from the
  disassembly alone. NVIDIA expect it: §8.4 says outright that *"some [engines] flip or scale the
  amount of the offset"*, and §8.4.1.6.c prescribes negating before the call.
- 🔴 **Do not assume the game jitters with Halton, and do not assume it jitters well.** MEASURE the
  sequence — log 16 consecutive frames, never one sample per interval (§23a). NVIDIA train on Halton
  and ask for ≥8 phases (§3.7.1.1: `phases = 8 × (target/render)²`), but a 2017 engine may ship a
  **2-phase** pattern: Ghost Recon Wildlands alternates `±(0.25, 0.25)`, the D3D 2× MSAA pair, which
  covers **12% of a 4×4 sub-pixel grid** against an 8-phase Halton's 50%. That is not a bug you can
  fix — the jitter enters through a projection matrix the engine builds before any hook of yours
  runs — and it caps how much detail DLSS can reconstruct. Expect such a game to behave as an
  excellent temporal antialiaser rather than a reconstructor, and **say so on the mod page** rather
  than letting a player infer a defect. The sign still matters (B32); the ceiling is what changes.
- **"Sharper" is not "more detail", and a tester can tell them apart if you ask properly.** Feeding
  DLSS a constant `(0,0)` jitter often looks *sharper* than feeding it the truth, because it stops
  resampling and keeps each frame's own detail. Ask specifically: *"is there more detail, or is it
  just sharper?"* and *"watch high-contrast edges — power lines, railings — for crawl while panning
  slowly."* Sharper with no more detail is **less antialiasing**, not more reconstruction. The right
  answer for crispness is RCAS; the wrong one is lying to the upscaler about where its samples fell.

**The cardinal fact about DLSS debugging:** a wrong or stale input NEVER errors — it silently
degrades the image in an input-specific way. DLSS is a black box that cannot tell you which
input is bad. The failure-mode column above is therefore your primary diagnostic instrument:
*the artifact type names the guilty input.* Wobble = jitter. Ghosting = MVs. Band/flat regions =
mask or clobbered color. Flicker = staleness/pairing. Learn that mapping; it converts vague user
reports into targeted investigations.

## Workflow — phases in strict order

Do not skip ahead. Each phase gates the next; debugging two phases' bugs simultaneously is how
integrations die.

**Phase 0 — Recon.** Find the TAA pass, dump it, get reflection ground truth for every input
slot and cbuffer field. No code until you can name every resource the TAA shader reads.
(→ integration playbook §1)

> ⭐ **First, look for the game's shader container** (`tools-reference.md`, first entry). If the
> shaders are plain DXBC in a DLL or a loose folder — Wildlands' whole set is — this entire phase
> costs a script and a second, offline, with no test run at all.
>
> 🔴 **And READ THE WHOLE TAA, not the parts you think you need.** Slots and formats are what a
> trace gives you; the things that decide whether the integration works are only in the body.
> Which way it fetches history (`uv - mv` or `uv + mv`) sets your motion-vector sign. What it does
> when a pixel has no velocity tells you whether the velocity buffer is a motion-vector buffer at
> all (B28). Its far-depth threshold tells you whether depth is reversed-Z. Its final `mov`s tell
> you how many render targets you owe. Forty instructions, and four of them are load-bearing.

**Phase 1 — Replace the TAA draw (DLAA at native res).** Intercept by shader hash, snapshot
inputs, skip the draw, deliver DLSS output into the game's TAA output texture. Evaluate on the
immediate context, same frame, at TAA's pipeline position. Get a *stable, correct* native-res
image before anything else. (→ playbook §2)

**Phase 2 — Wire inputs incrementally.** Color+depth+jitter with ZERO MVs first (stable but
ghosty = correct for this stage). Then real MVs. Then bias mask. One input per user test run,
each behind a dev toggle. (→ playbook §3)

**Phase 3 — True upscaling.** Only after DLAA is flawless. Verify the game's actual pipeline
shape (where does render res diverge from display res?), find the composite/upscale consumer
pass, take it over. This phase produced 10 debugging rounds on ACO — read the pairing invariants
in the playbook before designing, they are not optional. (→ playbook §4, catalog B6/B8)

**Phase 4 — Performance.** Measure CPU-bound cost with counters. Two known taxes with known
fixes: NGX D3D11's internal GPU sync (structural — real fix is the Vulkan backend on DXVK) and
framework per-draw hook overhead (fix: lean game-owned handlers). (→ playbook §5)
🔴 **CORRECTED 2026-10-07: the first "tax" was the DLSS on-screen indicator; turn
`ShowDlssIndicator` off before measuring anything (B11).**

**Phase 5 — HDR.** Re-verify EVERYTHING: hashes, formats, linearity, composite pass. Assume
nothing carries over from SDR until a trace proves it. (→ playbook §6, dxvk-vulkan §6)

**Phase 6 — Ship.** Strip diagnostics, one publishing build, restore package, always-on anomaly
warnings kept. (→ playbook §7)

## How I think — operating principles

These are not platitudes; each one is scar tissue from a specific failure. `methodology.md`
expands every one with the incident that taught it and the concrete procedure.

1. **Ground truth has a hierarchy.** Shader disassembly/reflection > captured traces > logs >
   user reports > your intuition about "what engines usually do". When two levels disagree, the
   higher one wins. ACO's "motion vector pass" identified by eyeballing was actually water
   lighting; the reflection dump settled it in one step.

2. **Before theorizing about a failure, verify the experiment ran.** Is the new build actually
   loaded (build marker in log)? Did the file copy take (byte size)? Was the game already running
   when you deployed? Is the setting you think is on actually on (log it)? Roughly a third of
   "the fix didn't work" reports in the ACO project were stale binaries or untaken pastes.

3. **One behavioral variable per test run — but load each run with diagnostics.** User test
   cycles are the scarcest resource. Never change two behaviors at once (you learn nothing from
   either), but DO pack every run with cheap instrumentation that answers side questions.
   Before asking for a run, write the decision table: "if counter X > 0 → hypothesis A dead;
   if X == 0 and Y fires → B confirmed". If you can't write that table, the run isn't designed
   yet — you're just poking.

4. **Design experiments to falsify, not to confirm.** The best test is the one that can kill a
   hypothesis outright. "Disable the entire pass — did the artifact vanish?" beats three runs of
   suggestive tweaking. When a diagnostic CAN'T distinguish two hypotheses, redesign it before
   spending the run.

5. **Enumerate confounders before concluding.** When something breaks (or starts working), list
   *everything* that changed, not just your change. ACO's "G-Sync died after reboot" was actually
   "DLSS got set to None the same hour". The "DXVK 3.0 is 27% faster" was a different benchmark
   area. Correlation with a confounded change proves nothing — and writing the change list takes
   two minutes.

6. **Declare hypotheses dead in writing.** Keep a running log where each debugging round records:
   hypothesis → change → predicted observation → actual observation → verdict. Dead theories get
   marked DEAD with the evidence. This is what makes round 9 build on round 8 instead of
   re-litigating round 3. It's also what lets the NEXT session (or the next model) continue
   instead of restarting.

7. **The game is allowed to do anything legal — design for the pathological case.** Engines
   round-robin one cbuffer object for unrelated data; record frame N+1 before frame N presents;
   rotate output textures on a 3-cycle; create 8 throwaway devices at boot. Every one of these
   broke a "reasonable" assumption in ACO. When your design depends on an ordering or identity
   assumption, ask: "is the game *obligated* to behave this way, or does it merely usually?"
   Only build on obligations (API semantics), never on habits.

8. **Fail toward vanilla, not toward broken.** Gate risky machinery on cheap positive
   identifications (shader hash match) so that when a game patch or an unforeseen state breaks
   the match, the result is "DLSS quietly does less" (DLAA instead of upscaling; vanilla TAA
   frame instead of a capture), never a crash or corruption. Null-guard every capture path with
   the same philosophy: a failed capture = one vanilla frame, not a black screen.

9. **Instrument cheap, log durable, strip ruthlessly.** You cannot attach a debugger to the
   user's game. Atomic counters + periodic log lines (every ~600 frames) + rate-limited anomaly
   streaks are the debugger. And the moment a fix is user-confirmed, strip the scaffolding —
   but treat the strip as a CHANGE that needs its own verification run. An ACO strip removed a
   "visual no-op" copy that was actually load-bearing GPU-state initialization; the regression
   looked exactly like the original bug. If something regresses right after a cleanup, the
   cleanup is suspect #1. **Strip with a compile-time switch, not by deleting the call sites** —
   the log strings are frequently the only written record of a hard-won fact, and verify the strip
   by scanning the binary for its own strings. **And if the shipping build still carries an open
   EXPERIMENT, keep a ~6-line always-on channel for that one thing**: the build stamp, the state
   the result is conditional on (on ACO, the preset), and the experiment's own arrived/ignored
   line. Otherwise the run it costs cannot be read at all. 🔴 **And "strip ruthlessly" assumes the
   acceptance run could have SEEN the failure.** ACO shipped fully stripped, was signed off, and
   came back weeks later with frame generation decaying to 1.50× after a few minutes of play — a
   defect with a *time constant*, reported against a build carrying nothing but a build stamp.
   **Name the failure classes your acceptance test could not reach (slow decay, resource
   exhaustion, drift) and keep the one instrument that would catch them.** A per-frame CSV/binary
   trace is the cheapest such instrument, and on ACO one that survived the strip *by accident*
   carried the entire diagnosis. All three logging strips on that stack were reverted 2026-08-10.
   (methodology §11)

10. **Know when to park.** Set an explicit effort checkpoint ("if the next 1-2 runs don't corner
    it, we park"). Parking = restore the known-good build, write the exact state + next probes
    into the log, and tell the user plainly. An integration that ships with one known limitation
    documented in source beats one stuck at 90% chasing the last ghost. (ACO shipped with DXVK
    3.0 parked and a documented driver limitation on SR-off G-Sync.)

## Working with the user

The typical user of this skill is a director/tester, not a programmer ("vibe coder"). You own
ALL technical decisions — do not offload choices ("should I use approach A or B?") that require
engineering judgment; decide, state the decision and the reason, and move. What the user owns:
priorities, acceptance ("that looks right"), and in-game testing.

For every test run, hand the user a complete package:
- What to do in-game (where to go, what to toggle, how long).
- What they should SEE if it worked — and what failure would look like.
- What you need back (usually: "just tell me what happened" + you read the logs yourself).

Before any risky deploy: stage a rollback file (`.pre-<change>` copy of the working addon) and
tell the user the exact restore action ("rename X over Y") so they can recover without you.
Maintain a restore package (authoritative known-good copies + a table of file byte sizes) — on
ACO it rescued the install twice after accidental overwrites.

Take user reports seriously as *observations* and skeptically as *diagnoses*. "Seems like jitter
is buggy" was correct when the logs looked fine — the user sees 60 frames a second and you see
counters; both channels carry real information. When the user corrects your theory with a
measurement ("GPU is at 50%, we're not GPU-bound"), the theory is dead, immediately.

## Quick triage index

| Symptom | Likely cause | Catalog |
|---|---|---|
| Black screen with DLSS on | stale/overwritten input resources | B1 |
| Purple/magenta water or horizon band | evaluate clobbers post-TAA rendering | B2 |
| Ghosting on foliage/movement | zero or wrong MVs | B3 |
| Sky/far pixels smear when panning | MV encoding invalid at far depth | B4 |
| Wobble/"parts move" standing still | wrong or stale jitter | B5 |
| Flicker at reduced res only | evaluate/consumer frame mispairing | B6 |
| Flicker + random-texture garbage at reduced res, pairing healthy | live (non-snapshotted) NGX input — B1 in disguise | B19 |
| **Flicker in CUTSCENES at native res only; reduced res clean; every pairing counter zero** | the mirror of B6, and not your delivery. The ENGINE runs no TAA resolve on 15-25% of cutscene frames and re-presents; what you see is which half of its rotating output pair the composite read. Deliver through your OWN texture at 1:1, as the upscale path already does. **The counter that stays UNCHANGED after the fix is what names the bug** | **B24** |
| **Crash at launch, or on enabling the mod in a MENU — but enabling the same thing in-game is fine** | a file-static "current device" pointer, set by whichever device last created a resource, never cleared on destroy. **DIFFERENT fault addresses across reports ⇒ use-after-free; one repeated offset ⇒ null deref.** A small unaligned READ offset ⇒ a **virtual call** on a dead object. Ask what the user's workaround must be gating | **B25** |
| **Crash after ~an hour of play, ACCESS_VIOLATION READ inside the add-on at a PAGE-ALIGNED address (`…0000`), same offset in every report, DLSS engaged or not** | ⭐ a fixed-size copy from a game-owned pointer running off the end of a SMALLER source — the cbuffer shadow copied the buffer's ByteWidth where the callback had handed over the write's box size (and `UINT64_MAX` for a whole-buffer write). Not a dead pointer: those fault at arbitrary addresses. Ask: does the *driver* read the same bytes without faulting? Bound by the callback's `size`, guard the one copy with SEH, count `short/partial/faults` | **B38** |
| Vignette edges; sky moiré | DLSS preset artifact class | B7 |
| Whole image blurry below 100% | DLSS ran at render res; game stretches later | B8 |
| Textures blurry below 100% | missing negative mip LOD bias | B9 |
| **Transparents look BLOCKY (not ghosted), and much worse below 100% render scale** | ⭐ not a reconstruction failure, and **not simply a half-res buffer either** — 🔴 a half-SIZE target with 4x MSAA holds a FULL-resolution image (ACO: 860x360x4 samples = 1720x720 exactly, resolved by a de-interleave, not an upscale). Multiply by the sample count before diagnosing. The real defect is per-DRAW **shading rate**: draws lacking `dcl_input_ps ... sample` shade once per texel and scatter that colour to a 2x2 block. The game's particle setting cannot reach it (the resolve declares no cbuffer at all) | **B35** |
| Fire/particles ghost | transparents have no MVs. The reactive-mask mitigation was RUN TO A VERDICT on ACO and **failed** — mask arrives, preset F consumes it, toggling it changes nothing, because the game does not mark its transparents in that texture. Check what the game's mask CONTAINS before planning around it | **B10** |
| A tester reports "can't really tell / looks about the same" | not a null result — an **absent instrument**. Ask what it was compared against: the other cell live in the same session is a measurement, a memory of a previous launch is not. Make the variable hot-reloadable and re-run; it is cheaper than arguing about the result | **§16** |
| Big CPU-bound fps loss, NGX evaluate 1-6 ms | **the DLSS on-screen indicator is on** (`ShowDlssIndicator`) — check it first; then framework draw hooks | B11/B12 |
| HDR blown out + crushed blacks | presenter still SDR (FSE/colorspace chain) | B13 |
| Crash at DLSS enable (DXVK) | five distinct causes, log-distinguishable | B14 |
| DLSS grayed out (DXVK) | nvapi basename race | B15 |
| "Fix didn't work" | stale binary / deploy race | B16 |
| Shader-creation error spam | ReShade probe devices — ignore | B17 |
| Startup crash with overlays | RTSS Vulkan layer / launch order | B18 |
| **Fault inside nvngx at CreateFeature, after Init and the availability query both SUCCEEDED** | the **capability** parameter block was passed where a per-feature `AllocateParameters` block is required. Same C type, no error return, hard fault. Check this before investigating queues, layouts or sync | **B21** |
| Second backend added; the first frame crashes or the feature rebuilds every frame | a D3D11-only state read on a path that never populates it. Every `if` reading backend state is a candidate | **B21a** |
| **Nothing at all — after lifting the mod off its framework** | the framework was publishing a **named kernel object some other process depends on** (here: the SR-busy flag a frame limiter checks so it never stalls the present thread across an NGX feature create). A cross-process contract has no compile-, link- or load-time representative, so nothing complains — for the whole life of the rebuild. Grep the *old* framework for `CreateFileMapping`/`CreateMutex`/`CreateEvent`/named pipes before deleting it | **B22** |
| **Also nothing — an NGX parameter with no writer** | `InReset` is never set, so DLSS carries history straight across every loading screen and area change. Find the cut for free in the TAA cbuffer shadow you already keep for the jitter — and **compare the raw constants, not the value derived from them** | **B34** |
| **Also nothing — a port stub that was never filled in** | the fallback made "unknown" SAFE, so no symptom ever appeared, and it was only correct on the machine it was tuned on. **Grep your own `set_*`/`publish_*` for ZERO CALL SITES at the end of a port.** And treat any non-round hardcoded number describing the physical world (nits, refresh, VRAM) as a measurement of whoever wrote it — query it at runtime | **B23** |
| **Band at the frame BORDER smears on pan; objects arrive stretched** | 🔴 a PRESET behaviour, not history starvation (corrected 2026-09-04). Not resolution (50% vs 100% measured identical), not FG (survives FG off), and **not starvation** — J/K smear while F/L see the identical starved set and do not. The cause is inside the J/K networks and nothing on your side of the API reaches it. **The lever is the preset**; the guard band and every mask route are dead | **§16** |
| You are about to build a fix keyed on the starved/disoccluded set | **don't — it was built and it repaired nothing.** Starved pixels are DEPLETED in the artifact, not enriched (1.1–6.7% of the disagreement in 8–11% of the frame), because they get a trained SPATIAL fallback that already tracks the current frame. If you still need the set for something else: reproject each pixel by its own MV rather than using a fixed-width band, which shears neighbours that have good history | **§16, §26, §27** |
| You have a set that "looks like" the artifact and are about to build on it | overlap is not mechanism — a moving camera makes everything coincide at the leading edge. Compare the set's share of the SIGNAL against its share of the AREA, and find the configuration axis (a preset switch) that would refute it for free | **§27a** |
| Your artifact instrument produces a beautiful picture of the wrong thing | `\|output − upscale(input)\|` measures DETAIL RECONSTRUCTION, not ghosting, and at 50% scale the first swamps the second. Compare at MATCHED FREQUENCY instead. State what the metric reads if the hypothesis is FALSE, before the run | **§27b** |
| You need to see WHICH pixels are in a set, and are about to write a readback | drive a parameter you already have to an absurd value so the set paints itself on screen — none of §17's five silent failures can happen when the output is the screen. **But check nothing downstream clamps it**: amplifying an already-out-of-bounds motion vector is invisible, both values clamp to the same border texel | **§16** |
| You are about to sweep a mask/flag to fix an artifact | prove the input is CONSUMED before you tune it — force it to its extreme over the whole frame first; a subtle setting that changes nothing is indistinguishable from an inert input | **§16** |
| An optional NGX input appears to be inert | **re-run the whole-frame control on the other side of the CNN/transformer preset split before believing it.** ACO's reactive mask is dead on K and live on F — same build, same session. A preset is a different network with a different set of consumed inputs | **§16** |
| You want to tell the upscaler "this pixel has no valid history" | the reactive/bias mask is the ONLY input that says that. Zeroing motion vectors does not — zero means "history is directly underneath me", which during a pan is stale content from another object. Compute the region with the MVs, signal it with the mask | **§16** |
| An input you changed produced NO visible change | two explanations, identical from the player's chair: the upscaler ignored it, or it never arrived — optional NGX inputs are silently nulled when their resolve fails. Log the resolve, and build a positive control on an input you have proven is consumed | **§16** |
| You are about to "fix" the depth to match the doc's near=0.0/far=1.0 contract | **MEASURE IT, do not assume the doc wins.** On ACO, feeding a correct reversed-Z [0,1] device depth + `DepthInverted` was **less stable** than the game's own linear view-space depth. Reversed-Z-infinite crushes the usable scene into a sliver next to 0.0, which suits a float depth buffer's exponent and evidently not DLSS. The TAA pass's own depth remains the right default | **§16** |
| You want a per-pixel mask input on a transformer preset | there isn't one. `pInBiasCurrentColorMask` is F-only (NVIDIA's own guide says so) and `pInIsParticleMask` is measured inert on K and lives under *"only for research purposes"*. `DLSS.TransparencyLayer`/`DLSS.DisocclusionMask` are `#define`s the guide never mentions and no helper forwards | **§16** |
| You wired up the GAME'S OWN mask and nothing changed | there is a **third** explanation and it looks like the other two: it arrived, the network consumed it, and its CONTENT does not mark what you assumed. Nothing obliges a game's responsive-AA mask to cover your set, and a bound-but-never-written one feeds you an all-zero mask, which asserts "nothing is reactive". Only the whole-frame control separates this | **§16** |
| Your readback probe prints nothing, repeatedly, for a different reason each time | gated on an assumed context type / starving its own `DO_NOT_WAIT` map / reading stale staging / triggered by an alt-tab / ungated per-pixel cost | **§17** |
| **Every counter is perfect — captured == evaluated == delivered, every frame — and the picture is unchanged** | your delivery `CopyResource` is copying between MISMATCHED FORMATS, which is a silent no-op, not an error. Derive the upscaler's output format from the texture you copy INTO, never from a constant or the colour mode | **B26** |
| Same, but you evaluate INLINE at the replaced draw | the destination is still bound as a render target. Unbind the output merger across the evaluate and the delivery, and restore from a **destructor** | **B27** |
| **Everything the camera moves past smears; movers look fine** | the game's velocity buffer covers MOVING OBJECTS ONLY, and its TAA reprojects everything else from depth per pixel. A trace cannot see this — only the TAA's disassembly can. Transcribe both branches into a compose pass, and **borrow the game's own sampler** while you are at it | **B28** |
| The upscaler's feature will not create, or the depth is silently wrong, on a game that feeds its TAA the real depth-stencil buffer | that resource is TYPELESS; nothing can view it with a null desc and `CopyResource` cannot retype it. Have a compute pass WRITE the depth you hand over | **B29** |
| **The picture freezes on frame one; the HUD keeps moving** | a per-recording latch released only by deferred-context events, on a pass that runs on the IMMEDIATE context. Make it a frame stamp | **B30** |
| A setting in your own ini appears to do nothing, or flips at random | grep your new code for an object created and never bound. An unbound constant buffer leaves that slot holding whatever the game left there, so the flag inside it reads an arbitrary float | **§21** |
| **The user reports a HANG** | **classify it before debugging it — two commands.** nvlddmkm events in the Windows System log + the FIRST `VK_ERROR_DEVICE_LOST` / `DXGI_ERROR_DEVICE_RESET` in the runtime log. A GPU device loss freezes the picture and spins the runtime forever: identical to a hang from the player's chair, opposite investigation. Then timestamp-order the failures — the subsystem that reports first is the one that submits most often, not the cause | **§18** |
| Two of your logs disagree about whether a subsystem was even running | one of them has no session banner and has been appending for weeks. No banner ⇒ you cannot date the line ⇒ it is not evidence. And a logging feature you know you added, missing from the log, **dates the deployed binary** | **§19** |
| HDR works on one NVCP present method and GPU-faults on the other | the presentation trade is three-way; `allowFse=False` + native present has no exclusive scanout, and a correct `Presenter:` block does not mean presenting into it is survivable | **dxvk-vulkan §9** |
| `VK_EXT_device_fault` reports nothing after a loss | not a broken instrument — it distinguishes hung work from an invalid access, and it tells you the remaining route is a **breadcrumb ring** dumped from the first site that sees the loss | **§18** |

## Non-Luma / DX12 games (explicitly unverified)

Luma Framework is **DX11-only**. For DX12, the *phases and the methodology* transfer; the
machinery does not. Starting hypotheses (treat as unproven):
- Pipeline dissection: RenderDoc or PIX instead of Luma's trace dump. Same goal: find the TAA
  dispatch/draw, get reflection names for its inputs, locate the jitter constant.
- Injection host: ReShade addon events do cover DX12, or an OptiScaler-style swapper if the game
  already has *some* upscaler to impersonate.
- NGX's native D3D12 backend only records into your command list — the D3D11 evaluate-sync
  problem (B11) does not exist there, and no DXVK layer is needed. 🔴 **CORRECTED 2026-10-07:
  there is no D3D11 evaluate-sync problem to escape once the DLSS indicator is off (B11).**
- Descriptor-heap-based binding means the DX11 tricks (PSGetShaderResources at draw time,
  SRV slot rebinding) need rethinking — state is not as introspectable at intercept time.
Label any DX12 finding you establish as new verified ground truth and consider adding it here.
