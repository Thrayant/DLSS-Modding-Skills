# Methodology — how to think when retrofitting DLSS-G

Distilled from the Assassin's Creed Origins DXVK integration, builds S6-001 to S6-032 (2026-09-09 to
2026-09-18). Each section gives the rule, then the incident that taught it. §1-§3 were the skill's
original index text, moved here verbatim on 2026-09-14 when `SKILL.md` became an index.

## Digest

- **Newest:** §13 (pruning an experiment store: by file, never by folder — 327 trace files sat inside
  the 90 folders a flat rule would have deleted, VERIFIED 2026-09-18), §12 (deleting a retired
  integration: the renames are the risk, not the deletion — and a rename retires the CHECKS written
  against the old name, VERIFIED 2026-09-18), §9 (a file can be a switch), §10 (check a premise in the
  game's own logs), §11 (a content control splits a model artifact from a presentation one). §12
  extends §9 one level up.
- Earlier beliefs these sections replaced are in `superseded.md`.
- **§4-§7** are the working method that took DLSS-G from a faulting create to 2X on screen, HDR, and
  FSR retired, in six days.

## §1. The three facts that decide the whole design — VERIFIED 2026-09-09, from the SDK itself

1. **DLSS-G has an official direct-NGX interface; Streamline is not required.** The DLSS SDK
   310.6 at `C:\Claude\dlss-sdk` (deleted 2026-12-11; `github.com/NVIDIA/DLSS`) ships `nvsdk_ngx_defs_dlssg.h`, `nvsdk_ngx_params_dlssg.h`,
   `nvsdk_ngx_helpers_dlssg.h`, **`nvsdk_ngx_helpers_dlssg_vk.h`**, `nvngx_dlssg.dll` (310.6.0) and a
   128-page *DLSS-FG Programming Guide* (310.5.0). `NGX_VK_CREATE_DLSSG` /
   `NGX_VK_EVALUATE_DLSSG` are ordinary NGX calls on the same `VkDevice` the DLSS Super Resolution
   feature already runs on. `references/ngx-dlssg-contract.md` is the contract distilled from those.
2. **DLSS-G is interpolation only. Presentation and pacing are the application's job**, in
   NVIDIA's own words: *"The DLSS-FG feature itself does not handle timing or presentation."* That
   is exactly architecture B of `fsr3-fg-modding` — own present doubling, own pacer, private
   backbuffer copy, MRT hudless — so the shipped FSR FG present path carries over and only the
   dispatch changes. **The generated frame is presented BEFORE the retained real frame**, same as FSR.
3. **NVIDIA gates it to RTX 40-series** (`AdapterUnsupported` below Ada). The way onto Ampere is
   `sdli1995/dlssg_for_sm86`: a closed-source `version.dll` / `winmm.dll` proxy that redirects the
   `nvngx_dlssg.dll` load to a bundled 310.1 runtime plus an SM 8.6 kernel backend. Windows Defender
   flags it (`Trojan:Win32/Posilod.CA!cl`), and it was validated on D3D12 only. **On Vulkan
   (VERIFIED 2026-09-10, S6-005)** the proxy reaches the capability path, but its snippet's first
   `vkCreateCuModuleNVX` fails (its modules carry PTX for sm_120/sm_89 only) and the cleanup faults;
   the worked example's Vulkan kernel bridge substitutes the installed SM86 cubins and the feature
   creates in three formats (`ampere-sm86.md`, `bug-catalog.md` B1). **More than one generated frame
   is not a question of runtime version:** 310.1 refuses `multiFrameCount > 1` (B5); executing the
   model's dispatch graph yourself delivers it (`graph-executor.md`).

## §2. Four things the proxy runs taught — VERIFIED 2026-09-09 (runs 2–3, `run-ledger.md`)

- **Guard the create with SEH from the first proxy run, and log a line BEFORE the call.** An
  unguarded fault in the snippet took the process down with no crash report, because the game's
  own top-level exception filter displaces the mod's `crashguard`. `__try/__except` in a
  C++-object-free function, recording code, address, module+offset and the access kind/address,
  turned run 3's crash into one log line and a session that kept playing on FSR.
- **A snippet that faulted in create DEADLOCKS `NVSDK_NGX_VULKAN_Shutdown1`.** Its `Shutdown1`
  sat forever in `SleepConditionVariableSRW` waiting on a worker the half-built create never
  started, and "Quit to desktop" hung the process. "Continue after the fault" is only half a
  guard: the other half is `if (faulted) skip NGX shutdown` in the device-destroy path. The
  process is exiting anyway; the leak is the driver's.
- **Do not guess a missing Vulkan feature from an extension name — log what the driver actually
  enabled.** Run 2's prime suspect was "extension injected without its feature bit"; the shim's
  own log then showed `bufferDeviceAddress` already ON in DXVK's `Vulkan12Features`. One line of
  logging killed the hypothesis that a build had been spent on.
- **Dump a hung game rather than kill it.** `tools/Take-Dump.ps1 <pid> <path>` (MiniDumpWriteDump,
  threads + stacks, ~2 MB) then `stackdump.exe <pid> -all` from the Luma-Graphics-Analyzer tools
  gives a symbolised walk of every thread; the hang above was named in one reading. The artefacts
  live in the project's `docs/hang-dumps/` and are committed.

## §3. How to think here

- **Prove the feature exists before wiring an input.** Run 1 is capability + requirements +
  create/release, no evaluate: `FrameGeneration.Available`, `GetFeatureRequirements` (the
  `FeatureSupported` bits name the reason), `GetFeatureDeviceExtensionRequirements` (the shim
  must inject exactly these), then `NGX_VK_CREATE_DLSSG` in three backbuffer formats so the
  HDR-format question is answered by the DLL, not the doc. Cheap, and it answers the only question
  that can end the project (Ampere + Vulkan through the sm86 backend).
- **Then get an image before presenting one** — `fsr3-fg-modding` phase 2: evaluate into the ring
  slot and blit it over the real frame. A sane picture proves the interpolation; a bad one names
  the input by its artifact, exactly as for DLSS SR.
- **Price it with the timestamps you already own** (arch B dividend). Measured on the RTX 3090: 310.1
  at 3440x1440 costs 3.03-3.13 ms per generated frame (NVIDIA quotes 1.78 ms at 1440p on a 4090); the
  FSR path cost 1.8 ms. A generated frame that costs more than the GPU headroom behind the real-frame
  cap turns 2× into less than 1× real. **At a limiter's cap, saved GPU time never shows in fps or frame
  time;** it shows in the present calls and the pacing residual (§7).
- **Every run, prove FG was RUNNING** (`fsr3-fg-modding` F34) — `dispatches > 0`,
  `generated_presents > 0`. The release 310.1 snippet draws a version banner on every generated frame
  and on `OutputReal` (B13): a liveness sign and a blemish at once.

## §4. Qualify the feature offline, then prove the live wiring against a replay of the very bytes — VERIFIED 2026-09-11/12

**Rule.** First build a standalone harness that creates and evaluates the feature on captured game
inputs, and settle every format, flag and lifetime question there, one per test. Then, in game, export
exactly what the live feature was given, and replay those bytes offline. Bit-identical outputs prove
the wiring. A success code only proves the call returned.

**Incident (Stage D, harness, `live-integration.md` §1).**
- Evaluates are deterministic: a repeat run is bit-identical, so any difference is real.
- The game's R8G8B8A8 swapchain format gives output bit-identical to B8G8R8A8.
- Raw R16G16 UV motion with `mvecScale -1` is bit-identical to pixel motion with `1/size`.
- `jitterOffset` in clip units, in pixels, or zero: bit-identical, so 310.1 ignores it on these frames.
- `OutputDisableInterpolation` is never written, and the feature's memory is not returned on release (B3).

**Stage E1 (S6-015):** 3,187 live evaluates, 0 failed. The replay of the four F8 exports reproduced the
live outputs **100.0000% bit-equal**, three non-reset frames included. `OutputReal` equalled the
presented image on 100.00% of pixels (control: neighbouring frames 2.5-3.2%).

**What it cost:** nothing at run time. Every E1 and E2 design question was answered before the tester's
first live run.

## §5. An "identical" verdict needs a poison arm — VERIFIED 2026-09-12/14

**Rule.** A comparison that reports IDENTICAL proves nothing until the same comparison, fed a deliberately
wrong input, reports DIFFERENT. Build the poison run with every identity test.

**Incident (Native 0.2.4 kernel sweep).** Four kernel substitutions reported IDENTICAL on the world
replay. Each slot was then poisoned with a different legacy kernel. Three (slots 58, 64, 65) still
reported IDENTICAL: the compared frames never read their output. Only slot 66 hung the GPU when
poisoned, so only it was real (`ampere-sm86.md`).

**Also:** the graph executor's parity and the HDR parity were each paired with `time = 0.25`, which
gave 1/4 frames identical. The one match is the reset frame, which reads no `time`, so the oracle can
see a wrong frame.

**What it cost:** without the arm, three unverified kernels would have shipped on a test that could not see them.

## §6. Replace a working interpolator one variable at a time, each step with a no-rebuild rollback — VERIFIED 2026-09-12 to 2026-09-14

**Rule.** The order that worked, one run each (`live-integration.md` §2-§8):
1. **Evaluate privately beside the old interpolator**, in the SAME command buffer, so the present's
   semaphores keep one waiter (E1).
2. **Put the new frame on screen**, with the old dispatch skipped behind a key (`DlssgPresent`, E2).
3. **Stop the old interpolator's remaining work**, latched at the present, with a guarded hand-back (E2b).
4. **Stop loading its runtime** (H6a).
5. **Remove its files** (H6b).

A frame the new path declines is presented as a duplicate, never handed back to the old interpolator.
FSR resets its interpolation whenever a frame id is skipped, and mixing two interpolators frame to frame
is a second thing to debug.

**Incidents.**
- **E2b's trap.** An early return in FSR's prepare would also have skipped the frame-id publish that
  DLSS-G's packet is selected by: it would have switched DLSS-G off instead of speeding it up. Skip only
  the dispatch.
- **The hand-back.** FSR looks its prepare up by `frameID % N`, so its first dispatch after a gap reads
  a stale entry. The present that sees the latch go 1 → 0 shows one duplicate instead.
- **H6b.** The old interpolator's DLL was also the switch for the Vulkan shim's FG mode (§9, B15).
- **Then delete it** (§12, `live-integration.md` §9): once nothing loads the old runtime, the cost of
  a dormant integration is reading it. The worked example kept it dormant for three days, then removed
  it at S6-031.

**What it cost:** no step was ever rolled back, and every rollback was one ini line or a receipt folder.
`FgBackend` (S6-015) made the switch a runtime key until DLSS-G became the default; FSR 3.1 FG left the
stack at S6-027/S6-028 and the source at S6-031.

## §7. Compare GPU costs only alternated in one loop; a capped game shows savings in call costs, not fps — VERIFIED 2026-09-12/13

**Rule.** Two pieces of GPU work are comparable only when timed alternately, repeat by repeat, in one
process on the same inputs. Separate runs and separate timing contexts disagree by more than a
sub-millisecond effect. At a frame limiter's cap, read the present call costs and the pacer residual,
not the frame rate.

**Incident (graph executor cost).**
- **The "gap".** The executor, timed standalone, read 4.53 ms against 3.61 ms for the snippet's own
  timing loop: an apparent 25% gap.
- **Four suspects died.**
  - Barrier shape: identical cost either way.
  - Function objects: 3.426 vs 4.541 ms across separate runs, but 4.527 vs 4.535 interleaved.
  - Resources and blobs: 4.404 vs 4.411 ms.
  - A closing barrier on the snippet: no change.
- **The settling measurement.** The snippet's own evaluate, timed inside the executor's loop: executor
  4.561 ms, snippet 4.737 ms. The executor was 0.17 ms FASTER, because it skips the snippet's 22 banner
  launches and its `OutputReal` copy.
- **In game** the executor reads 2.90-3.37 ms against the snippet's 3.45-3.52 ms. About 0.25 ms of that
  difference is unexplained.

**Incident (FSR prepare skip, S6-017).** Frame time was unchanged at the 60 fps cap. The real present
call went from 0.844 to 0.630 ms, and `|pace_err|` fell in lockstep, because it equals that call's cost
by construction.

## §8. A recorder that reports a clean zero, and a table fitted from one kind of sample, both render plausible wrong pictures — VERIFIED 2026-09-12/13

**Rule.**
- Cross-check every recorder against an independent size or count.
- Fit tables on at least one sample where the quantities you could confuse differ (render size ≠ display
  size), and validate on held-out cases across every regime switch.
- Check identity in both directions: each slot names the right object, AND each object lands on one
  resource.

**Incidents** (the detail is in `graph-executor.md`):
- **Zero bytes.** A launch recorder read 0 parameter bytes, because `extraCount` counts the CUDA extra
  descriptor, not its slots (B19). The blob-size cross-check turned the empty column into a finding.
- **Render vs display.** The symbol `w` is the display width at some sites and the render width at
  others. Only the world replay (1720x720 into 3440x1440) separated them.
- **A regime switch.** The network's downscale changes below 1080 lines of display height. A fit at
  1440p is right at 1080p and wrong at 720p.
- **A split resource.** A fitted binding table split one physical image into several resources. A
  per-slot format/extent check passed it (right extent, right format), and the output was black (B6).

**What it cost:** every one of these produced a picture or a pass, not an error.

## §9. Before removing a file from the stack, find who checks for it — VERIFIED 2026-09-14 (S6-028)

**Rule.** Before dropping a file, grep every component's source (add-on, shims, scripts) for its exact
name. A presence probe elsewhere turns the file into a switch that no config shows. A deploy that
rewrites the user's ini must carry every installed value onto the new template, and refuse to drop any
key it was not told to retire.

**Incident.** FSR's `amd_fidelityfx_vk.dll` was no longer loaded (S6-027). But the Vulkan shim switched
FG mode on only when that file sat beside it, and FG mode is what hides the present-wait extensions DXVK
would otherwise deadlock on (B15). It was found by grep before the deploy, not by a run. The S6-028
deploy merged the installed ini onto the template: the tester's `Preset=6` survived, exactly seven FSR
keys were dropped, and any other drop would have stopped the deploy.

## §10. Check a premise about the game in its own logs before a run depends on it — VERIFIED 2026-09-14 (S6-025)

**Rule.** A test instruction that assumes game behaviour ("start the game in HDR") must first be checked
against a log that shows the behaviour.

**Incident.** S6-025 created DLSS-G's feature in the first format served and told the tester to start in
HDR. Origins' swapchain always starts SDR (fmt 37) and enters HDR (fmt 97) about 8 s later, whatever the
setting. The feature was SDR, every HDR present went to FSR, and the tester saw FSR's overlay warping
(B14). The shim's swapchain log already contradicted the premise, and the run was spent on it.

## §11. When the tester reports an artifact, build the one control that splits content from presentation — VERIFIED 2026-09-13 (S6-022)

**Rule.** Keep delivery, GPU work and pacing identical, and change only which frame content fills the
slots. If the artifact goes, it is the content; if it stays, it is presentation.

**Incident.**
- **Report.** Executor 3X delivered exactly (`RATIO 3.00x`, even spacing), but the tester saw
  "bubbling ... frames merging into each other".
- **Direction.** A reversed `time` was killed offline first.
- **Control.** Both generated slots rendered at 0.5: the bubbling was gone.
- **Confirmation.** The in-game 1/3 frame equalled the offline executor's 1/3 frame, 0 px different on
  all four F8 exports.
- **Cause.** The 310.1 model away from its trained 0.5 phase, faithfully executed (B11). The tester then
  preferred 2X, and multi-frame stays off by default.

**Also:** the tester's eye found the first DLSS-G quality gain before any counter did. The DLSS overlay
no longer warps, because DLSS-G takes the hudless as an input where FSR subtracts it.

## §12. A rename crosses every ABI the binaries share, and a config SECTION is one of them — VERIFIED 2026-09-17 (S6-031)

**Rule.** When you delete a retired integration, the risk is not the deletion — the retired code was
already inert, and you can prove that from the run before it. The risk is the RENAMES that come with it.
List every name two separately-deployed binaries agree on, and for each one decide: rename it and
migrate, or leave it alone. §9's lesson was that a FILE can be a switch; this is the same lesson one
level up — a **config section** is a switch, and so is a log file name, an export name and a struct
layout.

The four kinds, and what each needs:

| shared name | who else agrees on it | what it needs |
|---|---|---|
| ini section (`[fsrfg]` → `[Present]`) | the second binary reads its own keys out of it | a migration that carries installed VALUES over, plus a hard failure if the old section survives |
| exported functions (`luma_vk_shim_*`) | resolved by `GetProcAddress` across a version boundary | **leave alone.** Renaming buys tidiness and creates a way for a stale deployed binary to silently stop matching |
| struct passed across the boundary (`LumaFgQueues`) | both sides declare it independently | trim both sides in the same commit, and make the deploy verify a string only the new one carries |
| log file (`aco_fsrfg.log` → `aco_present.log`) | tooling, scripts and habits | rename, and have the deploy clear BOTH leaf names for one release |

**Incident.** The ini section rename was the only real hazard in the whole removal, and it was not in
the code being deleted. The Vulkan shim reads `fse_hint` and `present_mode_override` out of that
section; the template had shipped `fse_hint=-1` for months while the shim's compiled-in fallback was
`0`. An unmigrated game folder would therefore have started rewriting `VkSurfaceFullScreenExclusiveInfoEXT`
— a change to fullscreen behaviour, from a commit about deleting dead code, with nothing in any log
saying a setting had moved. Three things, all cheap, all before the run: the deploy aliases the old
section onto the new one and refuses to drop an unlisted key; the deploy hard-fails if a `[fsrfg]`
section survives; and the shim's fallback was changed to `-1` so the code agrees with the template it
ships beside.

**Then prove the deletion by the binary, not by the diff.** `git diff` says what you edited; a byte scan
of the DEPLOYED file says what the player runs. The acceptance here was: both binaries contain the new
build marker and the new log name, and zero occurrences of the old integration's name, its DLL's name or
its log's name. It costs one script and it is the only check that cannot be fooled by a stale deploy.

**The reverse also bites: a REUSED name inherits the retired one's cleanup.** VERIFIED 2026-11-17 (S6-075/076).
S6-069 retired ANR FG's `[FrameGeneration] Generator` key with a delete line in `save()`; S6-075 brought back a
`Generator` key for its own frame generator, written two lines ABOVE that delete. The overlay switch worked live
and every save erased it, so the game always restarted on DLSS-G - silent, because the default is a valid value.
Before reusing any retired key, section or file name, grep for every line that still names it (cleanups,
migrations, deploy refusals), and test the round trip: change it in the overlay, restart, read it back.

**Keep the surviving grep hits deliberate.** A repo-wide search after the removal still returned 18
lines, and every one earns its place: the retired vendor's attribution for an algorithm reimplemented in
your own code, a sibling project's real folder name, and the migration code that must NAME the old
artefact in order to retire it. Enumerate them in the run doc, or the next session cannot tell a
leftover from a decision.

**A rename also retires every CHECK written against the old name, and a check can narrow without
failing.** VERIFIED 2026-09-18, staging the release candidate after the run passed. The release
packager proves the shipping binary contains no log file name by first proving an INSTRUMENTED
control binary does contain them — a sound design, because a check that cannot see the string in the
instrumented build proves nothing about the silent one. Its weakness is that it can only test the
names the control happens to carry. The control was two builds old: it carried `aco_fsrfg.log`, the
name this very cleanup had renamed to `aco_present.log`, so the one name at risk was compared against
nothing and the check still printed a pass. Nothing failed, nothing warned, and the pass was narrower
than it read. **Refresh the control in the same commit that renames or adds a log file**, and prefer a
check that asserts the expected NAME LIST rather than one derived from whatever the control has.

**Verdict on the removal itself: it PASSED in game on 2026-09-18** (run 28) — RATIO 2.00x with zero
duplicates and zero declines in both SDR and HDR, both shim lines present, clean exit. Deleting
already-inert code was behaviour-neutral, as predicted; every hazard in the job was in the renames,
which is the whole of this section.

## §13. Prune an experiment store by file, never by folder — VERIFIED 2026-09-18 (the 41 GB harness)

**The readable half of an experiment is a few hundred KB inside a folder that is mostly frame dumps.
Delete by FILE SIZE and extension inside each folder; deleting the folder takes the evidence with the
payload.** A DLSS-G harness writes a directory per run — traces, a JSON summary, and 500 MB of
`.bgra`/`.ppm`. After ~140 runs the store was **41 GB**, and every byte of it was reproducible by
re-running the harness, so it was pruned rather than kept.

The first rule written down was *"keep anything under 1 MB, delete the rest"* applied to the
top-level entries. Measuring before applying it showed what that would cost: inside the 90 doomed
directories sat **327 files under 1 MB, 59 MB of `.log`, `.json` and `.txt`** — the sweep tables and
per-kernel timings the project's own docs quote by number. The rule that shipped keeps every trace
file under 1 MB *inside* the folders and deletes every file ≥ 1 MB plus raw pixel dumps at any size:
41 GB → 97 MB with the numbers still on disk.

Three things that generalise:

- **Make the policy a script, not a paragraph** (`tools/dlssg-harness/prune-store.py`, dry run by
  default). A prose rule is re-interpreted every time; this one was re-interpreted once, in the right
  direction, only because it was measured first.
- **Run it after every session.** The verification run that proved the pruned harness still worked
  wrote 209 MB of `.bgra`/`.ppm` itself. A store this shape refills from one replay.
- **Re-run the acceptance checks after deleting, not before.** Here: rebuild the harness, replay the
  kept clip, and read the same three lines as always (`kernel 66 … launched 3 times`, `clean exit`,
  `Harness exit 0`). The replay input is the one clip kept whole on purpose — know which input that
  is before pruning, or the harness loses the ability to prove itself.

## §14. Build the stress clip that names the defect before tuning the algorithm — VERIFIED 2026-11-18 (S6-077)

**Rule.** A ground-truth harness only finds what its clips contain.
- **Find the defect.** Add the case (a moving character, thin poles under parallax, an accelerating camera,
  uneven frame times), score every variant on all clips, then crop the worst 64x64 blocks (`fgworst.py`,
  `fgdiff.py` in `D:\Claude-data\fg-gt\tools`). Look before theorising.
- **Score a fix against the harm it can do.** A fix that wins on one clip needs a clip built to hurt it:
  the quadratic camera halved the accelerating pan and then lost 3x on the frame-time-jitter clip.
- **Time it.** Per-pixel searches at display resolution cost ms: time each flag separately (`fgtime.ps1`).

**Incident.**
- **Silhouette error.** The crop showed it was a seam of anti-aliased edge colour, not a wrong surface. The fix
  was a visibility test, not a better search.
- **Thin-pole error.** The crop showed sky through a pillar. Uncovered regions are wider than any neighbour
  window, so the fix searches the previous frame instead.
