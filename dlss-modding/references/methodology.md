# Debugging methodology — the doctrine, with the incidents that taught it

## Digest — moved here from SKILL.md's file map on 2026-09-09

Verbatim. These are the accreted one-paragraph summaries and corrections that used to sit in the skill's file-map table; the newest entries are usually the most important, and several correct older sections of this file. Read them before the section they name.

- 🔴 **CORRECTED 2026-10-07: the cost §27-§29 were built around was, on native D3D11, NVIDIA's on-screen DLSS indicator (`bug-catalog.md` B11's top block). §27's frame budget, §27a and §28 are still sound method; §29's "who calls submit" table is a fit to indicator-on numbers and no longer prices anything. The new rule: when a known cost vanishes or appears between sessions, snapshot the machine (debug overlays, registry toggles, boot) before explaining it with code.**
- 🔴 **§27–§30 ARE THE NEWEST AND THEY CORRECT B11's OWN FIX LINE — read §29 before proposing ANY port as a performance fix: ask WHO CALLS SUBMIT AND ON WHICH THREAD, because native D3D11, a separate D3D12 device, and DXVK's *safe* submit path all answer "the render thread" and all pay 5.4–6.3 ms identically; only DXVK's async-submit bridge changes the answer, and it wins by JOINING a submission DXVK's own thread was already making rather than by being Vulkan. §27: a duration measured around a call CANNOT NAME A LIMIT — three different states produce the same reading, so build a frame BUDGET (frame = cpu busy + blocked-in-upscaler + blocked-in-present) before optimising anything. §27a: a block that RELOCATES without changing the frame was never the cost, and "I removed the wait and nothing moved, so it must be the GPU" is the trap — a null result only eliminates what the instrument could SEE. §28: an instrument whose output is FIXED BY CONSTRUCTION agrees with itself, not the world (a first-command-to-present GPU span is the frame PERIOD, prints ~100% at any utilisation, and announced GPU-BOUND at 70% GPU load — ask what reading would FALSIFY it, and believe the tester's crude external number over your own precise internal one). §30: a patch script that exits before writing DISCARDS edits it already reported "ok".**
- **Always, early.** The debugging doctrine: how to design test runs, read logs, kill hypotheses, and when to stop. The transferable core of this skill.
- 🔴 **§21 BEFORE PORTING AN INTEGRATION TO ANOTHER GAME ON "THE SAME ENGINE": seven classes of inherited fact that are wrong on the new title, and SIX OF THEM FAIL IN COMPLETE SILENCE — which context the replaced pass runs on (B30), the delivery format (B26), the motion-vector sign, what the velocity buffer actually contains (B28), the depth's type and ordering (B29), and — the two that are NOT IN ANY BYTECODE and each cost a test run — which CPU-side API writes the pass's constants (B31) and the upscaler's own linked conventions (B32). Classes 1–5 are free to close from the disassembly; knowing where the disassembly STOPS is worth as much as reading it. Same author, same codebase, two AnvilNext titles: Origins→Odyssey moved a handful of constants; Odyssey→Wildlands moved every single one. "Same engine" is a claim about lineage, not about layout. §21a is how to get the disassembly that settles all of it for free, and §21b is why a control the new game cannot need should be DELETED rather than defaulted off.**
- **§15 before pricing DLSS's GPU cost: read what the upscaler is ACTUALLY running out of its own log, never the settings file — DLAA + a transformer preset on a card with no FP8 path is three multipliers at maximum, and nobody chose it.**
- **§16: SCREEN-EDGE SMEAR ON PAN IS A PRESET BEHAVIOUR, NOT HISTORY STARVATION (CORRECTED 2026-09-04, the second correction to that section) — DLAA does not fix it (missing *history*, not missing *detail*), and 50% vs 100% render scale was MEASURED identical. The guard band is NOT the fix. MEASURED: starved pixels carry 1.1-6.7% of the output-vs-current-frame disagreement while covering 8-11% of the frame - DEPLETED, not enriched, because a starved pixel gets a trained SPATIAL fallback that tracks the current frame closely. And F and L see the IDENTICAL starved set without smearing, which refutes starvation in one dropdown change and zero builds. The cause is inside the J/K networks; the lever is the preset. 🔴 The preset axis is MODEL GENERATION, not CNN vs transformer — CORRECTED 2026-08-06, after the earlier claim ("E == F, so don't sweep J/L/M") sent two sessions past the answer. Measured: J and K smear, F and **L** do not — and L is a TRANSFORMER preset. Sweep the newer presets before calling the artifact unavoidable, but **PRICE the clean one before recommending it**: L costs ~50% of the frame rate at DLAA, so the trade that actually reaches a player is K (sharp, smears) vs F (clean, cheaper, older CNN). The SDK's per-preset text says which quality level NVIDIA PAIRS a preset with, not how it behaves or what it costs at DLAA.
- ⭐ **`pInBiasCurrentColorMask` IS A CNN INPUT: the identical whole-frame control SHIMMERS on preset F and does NOTHING on preset K. A preset is a different network with a different set of inputs it actually consumes — never record "input X is inert" without naming the preset, and always re-run the control across preset GENERATIONS before declaring a route closed. Re-confirmed on native D3D11 NGX in 2026-08: same DLL, same preset, same null — the backend does not enter into it, so spend a new stack's run confirming the instrument, not re-deriving the fact.** §16 also carries the sweep protocol (whole-frame control FIRST, then a routing null, only then real widths) and four rules: **"no visible change" always has two explanations — ignored, or never arrived — so log optional inputs' resolve and build a positive control on an input you have PROVEN is consumed**; **a control reports things it was not built to answer, and the SHAPE of a change can invalidate the design it stood in for** — a ramped fixed-width band shears the neighbours that have good history, because "no history" is a per-pixel TEST (reproject and ask if it left the frame), not a fixed-width place, and that set is empty when the camera is still; **NO MOTION-VECTOR VALUE MEANS "no history exists"** — zero means "history is directly underneath me", so compute the region with the MVs but signal it with the mask; and **drive an existing parameter to an absurd value to VISUALISE a set before writing a readback probe — but check nothing downstream CLAMPS it, or you paint nothing** (amplifying an already-out-of-bounds vector cost a run). Turn FG off before blaming FG.**
- ⭐ **§22 PRINT THE MEASUREMENT NEXT TO THE VERDICT: a probe's verdict encodes what you believed when you wrote it and is the most likely part to be wrong; its numbers are what you actually measured. One probe printed `NO MATCH` 184 times against a relationship that did not exist, and the numbers on the same line identified the one that did — killing an expensive false hypothesis in one reading. Log both sides of any transform (value as read, value as sent), because conflating them is how a sign bug survives a log review.**
- 🔴 **§23 A SWEEP NEEDS DWELL TIME PROPORTIONAL TO WHAT IT MEASURES — a live control that resets a temporal accumulator cannot be judged in the seconds after it moves, and a flat result from a fast sweep measures the transient, not the settings. Forty switches in three minutes said 'no difference'; two minutes per setting found a real defect (B32) immediately. Write the dwell requirement into the test package and check it from the log's own timestamps before quoting any comparison. §23a: a diagnostic's SAMPLING PERIOD is part of the diagnostic — report intervals are round numbers and jitter phase counts are small powers of two, so they WILL be commensurate; log N consecutive frames, never one sample per interval.**
- 🔴 **§17 BEFORE WRITING ANY GPU→CPU READBACK PROBE: five ways it fails silently, all indistinguishable from "not reached" — it cost four tester runs. A diagnostic must carry its own proof (generation stamp, liveness field, integrity count) and must fail LOUDLY.**
- ⭐ **§20 WHEN USERS SEND CRASH REPORTS YOU CANNOT REPRODUCE: read them as a SET — the same small offset every time is a null deref, DIFFERENT arbitrary addresses is a use-after-free, and that costs nothing to check. Decode the ACCESS TYPE too: a small unaligned READ offset and an EXECUTE at 0x0 are the same virtual call on a dead object seen at two instants, and "virtual call" is a far smaller search space than "corruption". Also: the user's workaround NAMES THE GATE (ask what it must be gating; the set behind it is usually small); "I can't reproduce it" is not absence when the trigger is a race whose odds are set by which overlays are installed — MEASURED, same mod: 35 devices in two minutes on the dev box, 90 in nineteen seconds on a reporter's Steam box. 🔴 But measure the MECHANISM's precondition, not a proxy: this section previously claimed the hazard was armed locally, citing device counts, and it was WRONG — creating a device is not creating a sampler. §20 also carries how the bug was finally confirmed from ONE log with no new build (log the hard "not before" gate, then show the log ends at gate+ε, then enumerate what ELSE was new in that window), the two ways the census lied first, and why a breadcrumb written by every thread names the most FREQUENT handler rather than the guilty one.**
- ⭐ **§24 WHEN THE HANG IS UNREACHABLE, MAKE THE PROCESS DUMP ITSELF - a black-screen exclusive-fullscreen hang has no desktop to reach, and "leave it frozen" costs the tester a Windows sign-out. A watchdog + MiniDumpWriteDump (dbghelp resolved at point of use, thread stacks only, ~1.2 MB) plus an arm-before-launch watcher script that kills the process when a dump appears turns an unreachable hang into a clean artefact every time. §24 also carries four instruments that lied while diagnosing one: §24a WHEN TWO LOADED MODULES SHARE A BASE NAME A TOOL THAT PRINTS BASE NAMES IS NOT AN INSTRUMENT (every DXVK/ReShade process has TWO d3d11.dll and TWO dxgi.dll; tag by PATH, and remember a return-address scan shows neither direction nor truth); §24b A REPORT BUDGET SPENT BY STARTUP NOISE IS A REPORT YOU DO NOT HAVE (anti-tamper threw 10694 first-chance exceptions in 78 ms and the 20-write cap was gone before frame one - re-arm at first present, and note the report under-reported the session total by 250x because it stopped counting when it stopped writing); §24c AN A/B MUST NEVER BE ABLE TO EAT ITS OWN CONTROL (CREATE_ALWAYS logging let the second arm truncate the first arm log - keep one .prev); §24d STRIPPING AN EXTENSION NAME IS NOT STRIPPING THE EXTENSION (feature structs stay chained and the run measures nothing); §24e A DEFAULT THAT NAMES THE VERSION YOU NO LONGER SHIP IS A STALE INHERITED CONSTANT LIVING IN A BUILD SCRIPT.**
- ⭐ **§26 REOPENS THE EDGE-SMEAR ROUTE §16 CLOSED: every lever tried there was an NGX INPUT and the transformer presets consume none of them, so edit the OUTPUT instead - a texture you own, at display resolution, that no preset can decline. BUILT AND RUN 2026-09-04, AND ITS TARGET WAS WRONG: owning the output is still right, but the STARVED SET is not where the artifact is, so blending toward the current frame there repaired nothing (96-99% strength over 17.8% of the frame, no improvement, plus a seam at the boundary). Keep the technique, drop the target where §16 warns it is a shear in a motion field.**
- ⭐ **§25 IS THREE RULES ABOUT CONSTANTS, and each cost a build or a run: a SCALE-FREE CONSTANT CANNOT BOUND A QUANTITY THAT CARRIES UNITS (a 1e-5 epsilon on a clip-space w rejected 0.0000% across three sessions while the defect produced 122 MILLION pixels of motion - guard with the predicate that has physical meaning, and read the guard you already have, because one sibling shader's `abs(pw) < 1e-8` sat under a comment claiming it caught negative w); TEST THE INPUTS, NOT THE DERIVED QUANTITY (a threshold read identically on both sides of a loading screen while every constant feeding it moved - comparing the derived value would have made the transition invisible); and PROVE WHICH CONSTANTS ARE USABLE WITH A TALLY, not an argument - two fields out of thirty-two were clean, and the tally is what makes the fix portable to the next game where the indices differ.**

This file is the "way of thinking" behind the ACO integration. Read it once early, then return
to specific sections when stuck. Each principle is paired with the real incident that forged it,
because the incident is what makes the rule stick — and what tells you when it applies.

## 1. The economics of this work

You are debugging a real-time system you cannot attach a debugger to, running on someone else's
machine, observed through a human who plays for 30 seconds and reports impressions. The scarce
resource is **user test cycles** — typically a handful per day. All doctrine below optimizes one
quantity: *information gained per test run*.

Corollaries:
- Never spend a run on a question you could answer statically (reading code, disassembling a
  shader, checking a file size, reading DXVK source).
- Never spend a run testing a fix you haven't verified will even load (compile it, check the
  deploy landed, grep your own diagnostic strings in the binary if unsure).
- Pack runs: one behavioral change maximum, unlimited cheap diagnostics.
- Write the decision table BEFORE the run (see §4). If the run's possible outcomes don't
  discriminate between your hypotheses, redesign before asking the user to boot the game.

## 2. Ground truth hierarchy

When sources disagree, trust in this order:

1. **Disassembly / compiler reflection** (`fxc /dumpbin` on a dumped .cso). The shader's own
   resource names and arithmetic are written by the game's developers and cannot lie.
2. **Captured traces** (frame dumps, resource formats/sizes at a specific draw).
3. **Logs from the actual run** (your instrumentation, DXVK logs, NGX logs).
4. **Vendor/source code** you can read (DXVK is open source — read it instead of guessing what
   it does; ACO's async-submit design was verified against DXVK 2.5.3 source before writing).
5. **User reports** — real observations, unreliable diagnoses.
6. **Your priors** about what engines usually do.

Incident: a shader was believed for weeks to be "the motion vectors pass" (it got captured,
code was built on it). One reflection dump showed its input was
`WaterGBufferNormalSampler` — it was water deferred lighting. The real MVs were an input of the
TAA shader itself. **Cost of guessing: weeks. Cost of the dump: minutes.** When you catch
yourself writing "probably" about a resource's identity, stop and dump it.

## 3. Verify the experiment before the theory

When a fix "didn't work" or a symptom "came back", the first suspects are, in order:

1. **The binary is stale.** The game was running when you deployed (Windows happily lets the
   copy succeed; the process keeps the old image). Fix: check the process isn't running before
   deploying; log a BUILD MARKER line (timestamp/rev) at addon load and grep it before
   interpreting anything.

   ⭐ **BUILD THE MARKER ON DAY ONE, AND MAKE IT SELF-DESCRIBING. IT IS ~40 LINES.** This advice
   sat in this file unimplemented for the whole ACO project and cost two full investigations: a
   `vulkan-1.dll` two weeks behind HEAD was appending to a log it should have truncated, so its
   head showed an *old* session's "FG routing live" while that session's other log said FG was
   dead — reading the two together said the feature was running when it was not, and the entire
   evidence base for one hypothesis had to be withdrawn. The working version (ACO
   `build_stamp.h`, 2026-08-08) is a shared header both binaries include, emitting one line per
   log as the **second line of the file, from the truncation branch** so it appears exactly once
   per launch and cannot be missed:

   ```
   build: compiled Aug  8 2026 05:32:42 | module "-Assassins Creed Origins.addon" 927232 B, written 2026-08-08 05:33:25
   ```

   Three deliberate choices, each of which is the point:
   - **`__DATE__`/`__TIME__`, not a git hash.** The compiler bakes those into the translation
     unit, so they physically cannot go stale. A hash needs a generation step, and in a
     multi-binary stack at least one binary is usually built by a hand-typed compiler line that
     would never run it — leaving a stamp that confidently reports the *previous* commit. That is
     the same lie the stale binary told, in a costume that looks authoritative. **A marker that
     can be wrong is worse than no marker**, because it converts a check into a false negative.
   - **Size and write time read from disk at runtime**, so the line describes the file that
     actually loaded rather than the one you think you deployed — and it folds in the byte-size
     check of suspect 2 automatically, including "did I ship the wrong *configuration*" (ACO's
     Publishing-Release is ~920 KB, Development-Release ~1.8 MB from identical source).
   - **Every binary stamps itself**, resolved via `GetModuleHandleEx(FROM_ADDRESS, &thisFn)` so
     one shared header names whichever module it was compiled into. **The value is in the
     stamps DIFFERING**: addon 05:32:42 beside shim 05:33:04 is a matched pair; addon today
     beside shim from two weeks ago is the bug, visible at a glance instead of never.
2. **The file operation didn't take.** A user paste that silently failed left DXVK 3.0.1's
   d3d11.dll in place during a "2.5.3 still crashes!" run — the conclusion would have been
   catastrophically wrong. Fix: keep a table of known-good file byte sizes; checking
   `(Get-Item x).Length` takes seconds and has falsified multiple panics.
3. **The setting isn't what you think.** Persisted config, a dev toggle, an env var that needs a
   launcher restart to inherit (setx does NOT affect already-running launchers — a whole
   diagnostic run produced no log because the env never reached the game). Log effective
   settings at boot; never assume.
4. **Your diagnostic gated itself out.** An ACO instrumentation run produced zero output because
   the log lines were gated on a condition that was itself part of the bug. If a diagnostic can
   possibly be silenced by the thing it's diagnosing, un-gate it.

Only after these four are cleared do you get to have theories about the code.

## 4. Designing a test run: the decision table

Before every user run, write down (in the project log, not just your head):

```
RUN N: <one-line purpose>
Changed: <the single behavioral change, or "nothing — diagnostic only">
Added diagnostics: <counters/log lines and where they print>
Predictions:
  - if <observable A> → <hypothesis H1> confirmed/dead, next step <X>
  - if <observable B> → <H2> ...
  - if <neither> → the model is wrong somewhere earlier; fall back to <broader probe>
User instructions: <where to go in-game, what to do, how long, what they'd see on success>
Rollback: <exact file to rename back if this bricks something>
```

Real example (the redesign mystery): pixel-shader hashes matched at draw time in the old build
but never at bind time in the new one. The run added three *exact-match atomic counters* — the
same hash compared at three different observation points. Decision table: "hash present at draw
but not bind ⇒ state is mutated between events; present at neither ⇒ the pipeline never passes
through the tracked member — check creation path; present at both ⇒ my Contains() call is
buggy." One run, three hypotheses discriminated. That is the standard to hit.

Anti-pattern this kills: "let me tweak X and see if it helps" — a run that produces a vague
observation you can't attribute. If a run's failure outcome is "hmm, still broken", it was not
an experiment; it was a coin flip.

## 5. Falsification and decisive experiments

Prefer the test that can KILL a hypothesis in one shot:

- Suspected a post-process pass caused SDR darkening → **disabled the entire pass** for one run.
  Darkening vanished → cause proven, in one cycle. (Then reason about the *why* offline.)
- Suspected NGX feature creation crashed DXVK 3.0.1 → ran a build with **SR forced off entirely**.
  Stable → the entire base stack (ReShade, Luma, shims, interop) exonerated in one run, search
  space cut by 90%.
- Suspected the drawn-event subscription itself cost 15-20% fps → built a probe with draw hooks
  **registered but empty**. Fps stayed high → emission exonerated, handler bodies convicted, and
  the (expensive, invasive) redesign got green-lit on evidence instead of vibes.

The pattern: find the variable that splits the hypothesis space in half (or better) and test
THAT, even when it means building a special probe binary that can't ship. A probe build that
answers a binary question is cheaper than three "realistic" runs that each answer 20% of it.

Also: **falsify your own fixes.** After deploying a fix, the prediction must be specific
("the NGX-call average in the log should drop to ~0.5 ms AND fps should rise"). ACO's early-Flush
fix hit the first prediction and missed the second — which is exactly what exposed that the
original diagnosis (wait duration) was wrong and the real problem was pipelining collapse. A
half-confirmed fix is a diagnostic gift; don't round it up to "fixed".

## 6. Confounders — the two-minute discipline

Before concluding "X caused Y", write the full list of what changed between the last-good and
first-bad states. All of it: code, config, files, driver settings, system reboots, overlay
software, WHERE in the game world the measurement happened, what the user toggled.

Hall of shame from one project:
- "G-Sync broke after the reboot" → DLSS had been set to None the same hour. The reboot was
  innocent; every historical "working" run simply had DLSS on. Cost: a day of chasing system
  state, NVCP settings, monitor OSD.
- "DXVK 3.0.1 is 27% faster" → benchmarked a different area of the game world. Cost: an entire
  integration phase (shim port, crash bisection) justified by a number that was never real.
- "The full-export shim crashed feature creation" → the actual cause was probe-device NGX churn,
  present all along, intermittent (2/5 runs). The shim was reverted, exonerated, and re-deployed
  later. Intermittent bugs + a recent change = the change gets falsely convicted. For
  intermittents, demand multiple runs per configuration before assigning blame — 2-of-5
  reproduction means a single clean run proves nothing.

When the user says "same thing again", ask yourself first: is it *actually* the same signature
(same log lines, same crash module+offset), or a second bug wearing the same symptom? ACO's
crash family had five distinct causes that all presented as "crash when enabling DLSS".

### 6b. ⭐ When an A/B comes out BACKWARDS, decompose the frame before believing it

Added 2026-08-21. An A/B on Ghost Recon Wildlands removed **4 424 ReShade events a frame** and the
arm with *fewer* events came out **0.220 ms SLOWER** (9.654 vs 9.433 ms). Taken at face value that
says the optimisation costs 2.3%, which is not a thing an unsubscription can do.

**Subtract the terms the variable cannot touch, and look at what is left.**

| | frame | − reflex sleep | − NGX evaluate | = **rest** |
|---|---|---|---|---|
| A (215 events/f) | 9.654 | 1.970 | 2.844 | **4.839** |
| B (4 638 events/f) | 9.433 | 1.834 | 2.782 | **4.817** |

The **rest** is the only place a CPU-side event dispatch can land, and it moves by **0.022 ms** —
a third of one arm's own interval-to-interval spread. The whole 0.220 ms is in two terms an event
subscription has no access to: a *driver sleep* (idle by design) and a *GPU rendezvous*. The slower
arm simply ran second, on a warmer card.

Three transferable pieces:

1. **Pick your subtraction terms BEFORE the run**, from the mechanism. "Frame time went the wrong
   way" is not a result until you know which of its components the variable could even reach.
2. **A within-arm standard deviation is the noise floor.** 0.022 ms against a 0.071 ms spread is
   not a small effect; it is no effect. Quote both or neither.
3. **The residual gives an UPPER BOUND even when the answer is null** — here <5 ns per event, which
   is a more useful statement than "no difference measured".

⚠ And say what the run could *not* reach. This one stood still in a GPU-bound scene with the CPU a
fifth idle, so a CPU-side saving had nowhere to show. That is a limit of the test, not a property
of the change — and the mod page has to say so rather than claim a benefit or a null.

⚠ **A column you did not watch must not print as `0`.** When one arm has fewer instruments than the
other, report *"not subscribed"* rather than a zero: "we did not look" and "we looked and found
none" are different claims, and a zero silently becomes evidence in the next session.

## 7. The hypothesis ledger

Maintain, in the project log, a living list:

- **CONFIRMED** facts with the evidence pointer ("t87 is packed MVs — reflection dump 07-01").
- **DEAD** hypotheses with what killed them ("ping-pong double-buffer theory — DEAD, adjacent
  queue entries share one texture, round-7 log").
- **OPEN** hypotheses ranked by (probability × cost-to-test), each with its designed test.

Two rules make this ledger worth its upkeep:
1. Once DEAD, never re-tried without NEW evidence. Half the value is preventing your future self
   (or the next session's model, or a colleague) from re-running round 3 in round 9.
2. When ALL hypotheses die, say so explicitly and widen: "no record-time information can pair
   consumer with frame" (round 6's conclusion) is a *result*, and it forced the correct
   execute-time redesign. A fully-falsified hypothesis space is progress, not failure.

## 8. Reading logs like an instrument

- **Rates, not instances.** "Stale evaluate dropped ×251 over 3 minutes at ~60 fps" means
  every-other-frame — structural, not a glitch. The same line ×3 over a session is noise. Always
  compute the per-frame/per-second rate before deciding a log line matters.
- **Ratios between counters.** captures : consumer-marks : executes should be 1:1:1 per frame in
  a healthy pipeline; which one diverges names the broken stage. Design counters in
  numerator/denominator pairs so the log carries its own baseline.
- **Fingerprint values, not just counts.** Logging the captured jitter VALUE per frame is what
  revealed it repeating 4-8 frames straight (stale-shadow bug) — a counter alone ("captures: 60/s
  ✓") looked perfectly healthy. When staleness is on the suspect list, log the payload.
- **Absence is evidence, but only if presence was guaranteed.** No dxvk-nvapi log despite
  `DXVK_NVAPI_LOG_LEVEL=info` proved the DLL never loaded — but only because the env var was
  verified to reach the process. Establish the guarantee before leaning on the silence.
- **Rate-limit anomaly logging or it becomes the incident.** An unbounded exception logger amplified
  a retried-AV storm into a 38 MB log and near-froze the game. Every always-on warning path gets
  a LogStreak-style limiter: log first occurrence + every Nth, with a running count.

## 9. Crash and hang protocol (no debugger available)

**Crashes:**
1. In-process: a vectored exception handler (severe codes only) + SetUnhandledExceptionFilter,
   logging `code, module+offset, thread id` to a dedicated file. HARD-CAP total entries (see §8).
   Module+offset alone (no symbols) usually names the guilty component: `nvcuda64.dll+0xBE248`
   pointed straight at CUDA state churn.
2. Out-of-process backup: WER LocalDumps registry key → full minidumps without any code. Delete
   the key at phase end.
3. Correlate the crash timestamp against ALL logs (ReShade, NGX, DXVK, shim) — "all logs stop the
   same second, no device-lost first" distinguishes CPU access violations from GPU TDRs.

**Hangs (the more valuable skill):**
1. Tell the user: *leave it frozen*. A frozen process is a full core dump waiting to be taken;
   killing it destroys the evidence.
2. Take a minidump of the live process (`Take-Dump.ps1` — MiniDumpWriteDump P/Invoke, see
   tools-reference).
3. Scan every thread's stack for return addresses into known modules
   (`Parse-HangDump.ps1` — no symbols needed). The picture that emerges — "DXVK submit thread
   blocked in nvoglv64, game thread queued behind it in Present, all worker threads parked" —
   is usually diagnosis-grade: it told us the device teardown deadlock and the FSR-era freezes.
4. Beware stale stack garbage: string constants from your own logging appearing on a scanned
   stack are leftovers, not live frames. Return-address scanning over-reports; read it as "these
   modules are *involved*", not as a precise backtrace.

**GPU device-loss (TDR):** symptom is a freeze/black with the process alive and logs showing
DXGI_ERROR_DEVICE_RESET or Vulkan VK_ERROR_DEVICE_LOST later. Think "what did the GPU read that
was never initialized/synchronized", not "what did the CPU do wrong" — CPU-side logs will look
innocent right up to the loss.

## 10. Threading and lifetime checklists (read before designing any hook)

Before writing a hook or a delayed operation, answer in writing:

- **Which thread runs this?** Game render thread, engine worker (deferred context recording),
  DXVK CS thread, DXVK submit thread, present thread? A lock that's fine on one is a deadlock on
  another (holding DXVK's submission-queue lock across a 0.5 s NGX init deadlocked a loading
  screen that was trying to present).
- **What is the lifetime of every handle I capture?** Device? Swapchain? The boot-time device
  ACO created got destroyed seconds later; machinery latched onto it froze the game. Register
  per-device state, tear it down in the destroy callback, and never assume "the device" is
  singular — ReShade probes create and destroy several.
- **When does my delayed work run relative to the state it captured?** The whole B1/B2 bug class
  is this question unasked. Snapshot at capture time; assume everything else has been reused.
- **What happens if my callback fires with garbage state?** (Reset contexts, null bindings,
  stale armed-flags.) Every path must degrade to "do nothing this frame".
- **Is my registration order what I think?** Incident: game-module callbacks registered in
  OnLoad run BEFORE the framework core's on shared events (core registers later), so they read
  the PREVIOUS event's derived state. An entire redesign was built on the opposite assumption,
  shipped broken, and needed three diagnostic rounds to unwind. Verify hook ordering empirically
  (log sequence numbers from both) before building on it.

## 11. Cleanup discipline

- Diagnostics are debt with interest: every counter, toggle, and log line makes the next
  session's reading harder and can itself perturb behavior. Strip the moment the question is
  answered — as a dedicated, verified change ("built, deployed, user re-confirmed"), never
  bundled with a behavioral fix.
- **The strip is a change.** ACO lore: a diagnostic-era `CopyResource` that looked like pure
  scaffolding was actually initializing a texture the GPU read through a side channel; stripping
  it resurrected a device-reset crash whose original fix had been confirmed weeks earlier. If a
  symptom returns immediately after cleanup, diff the cleanup FIRST, and when you restore such a
  line, comment it `load-bearing, do-not-strip` with the reason.
- Keep, permanently: `#define`-gated tooling that costs zero when off (perf counters, crash
  logger, a trace-mode toggle that disables DLSS for vanilla frame captures), and rate-limited
  always-on anomaly warnings (jitter fallback / starved consumer / stale drop) — those are how
  you'll notice a game patch broke a hash three months from now.
- **⭐ Prefer a compile-time switch to deleting the call sites.** Added 2026-08-08 after the ACO
  port's shipping strip. The log strings are frequently *the only place a hard-won fact is written
  down* — which resolution the decode ran at, which NGX parameter block the feature got, what the
  game's blend state actually was. Deleting them deletes the record; compiling them out does not,
  and the cost is genuinely zero (the calls inline away, the literals go unreferenced, the linker
  drops them). It also shrinks the blast radius of the strip itself from N hand-edits to one define.
  **Verify by scanning the built binary for its own strings, not by assuming** — that is how the
  survivor was caught: an `snprintf` into a local keeps its format string alive even when both of
  that message's sinks have become no-ops, so guard the message's *construction*, not just its
  emission. And check what else lived only in a log line: on ACO the strip silently removed the
  build number from the binary and broke the deploy script's own stale-file check.
- **🔴 "The strip is a change" APPLIES TO CONFIG FILES, and there it is worse.** Added 2026-08-09
  after a tidy-up broke a shipped build. Trimming a 79 KB ini to 5.5 KB silently dropped
  `fg_v2=1` — whose **code default is 0** — which switched the whole frame-generation architecture
  off and put the build back on the fallback path that hangs on exit. Two rules, both cheap:
  1. **Enumerate the keys with a regex that can actually match them.** The list was built with
     `^[a-z_]*=`, which cannot match a key containing a digit, so the entire `fg_v2_*` family was
     invisible. Everything downstream was reasoning about a key list that was quietly incomplete.
     Prefer `^[A-Za-z_][A-Za-z0-9_]*=`, and sanity-check the count against the file.
  2. **Removing a key is only safe if its CODE DEFAULT equals the value you removed.** Read the
     default at the `GetPrivateProfileInt` / `ReadIniInt` call site for every key you delete and
     diff it against the old file. "It was 0 so it must be the default" is a guess; a `grep` of the
     read site is a fact. A deleted key that differs from its default is an invisible behaviour
     change with no diff to point at, because the evidence you would need is the file you replaced.
- **⭐ The strip is not all-or-nothing, and a shipping build that carries a LIVE EXPERIMENT must
  not be.** Added 2026-08-09. If you ship a build with an open question in it — an input newly
  wired, a route being evaluated — it needs a way to report *that one thing's* fate, or the tester
  run it costs cannot be read at all. The shape that worked: a second, tiny channel (`note`,
  `note_once`, `note_on_change`) that survives the strip while everything else is compiled out, a
  written budget of roughly six lines a session, and a hard rule that nothing on it may write per
  frame. What earns a place on it: **the build stamp** (without it no symptom can be attributed to
  a binary), **the state the result is conditional on** (on ACO, the DLSS preset — a mask result
  that does not name the preset is worse than no record), and **the experiment's own
  arrived/ignored line**. Everything else waits for the diagnostic build.
- **🔴 STUBBING THE LOG DOES NOT JUST SILENCE IT — IT DELETES THE CODE THAT FED IT.** Added
  2026-08-21, cost one build and nearly shipped a probe that could not report. The usual shipping
  switch turns every `log::write` / `log::warn` into an empty inline template. That makes the
  *arguments* dead, so the compiler removes everything computed only to be printed — and a probe is
  usually exactly that. On the Wildlands DXVK stack a Reflex environment scan vanished whole from
  the Release binary: the watch-list string literals, the `GetModuleHandleW` calls, all of it. The
  module's claim to "state its own null" was true only in the build nobody runs.
  1. **Anything that must survive the strip cannot go through your own logging wrapper.** Call the
     host's log directly (`reshade::log::message`), and compute its values *outside* the log call.
  2. **Verify it in the built artefact, not the source.** `grep` the shipped binary for the string
     that must survive AND for one that must not. Two greps, and it is the only check that can tell
     "compiled in" from "compiled in and then optimised away".
  3. This is the mechanism behind the `note`-channel carve-out below; that item says *what* to keep
     on a surviving channel, this one says why a channel is needed at all rather than just leaving
     the call in.
- **🔴🔴 "STRIP THE MOMENT THE QUESTION IS ANSWERED" ASSUMES THE ACCEPTANCE RUN COULD HAVE SEEN THE
  FAILURE. REVERSED IN PRACTICE 2026-08-10.** The ACO mod shipped fully stripped, was signed off,
  and came back weeks later with frame generation decaying from 2× to 1.50× after a few minutes of
  play — a defect with a *time constant*, which a minutes-long acceptance test cannot reach. The
  shipping build had no log at all, so the report was un-diagnosable from the artefact; the only
  reason it was solved in one run is that a **per-present CSV trace happened not to go through
  `Log()`** and survived the strip *by accident*.
  1. **Before stripping, name the failure classes the acceptance run could not have covered** —
     slow decay, resource exhaustion, drift, leaks, anything that needs sustained play — and keep
     the one instrument that would catch them. This is the same "live experiment" carve-out as the
     bullet above, applied to a question nobody has asked yet.
  2. **Audit what survives the strip deliberately.** A compile-time switch keyed on your logging
     macro does not cover instruments that write their own files, and that cuts both ways: here it
     saved the session, and in the general case it means the "silent build" you think you shipped
     is still writing something. Know which.
  3. A **per-frame binary/CSV trace** is the best value in this category: no string table, no
     formatting cost, and it reconstructs cadence, ratios and call costs offline. On this project
     42,431 rows over 390 s carried the entire diagnosis.

  All three logging strips on this stack were reverted on 2026-08-10 for the reopened
  investigation. **The rule the original strip served still stands and was proved by this same
  episode** — *do not debug a symptom against a silent build* — the episode only added which
  direction the mistake is cheaper in.
- Phase-end sweep checklist: registry keys (WER), env vars (setx leftovers), launcher scripts,
  stale log files, `.addon.variant` files from A/B tests, diagnostic builds in the game folder.
  Leave the game folder as if the debugging never happened.

## 12. When to park

Set the checkpoint BEFORE you're in the hole: "if the next two runs don't corner this, we park."
Parking done right:
1. Restore the known-good build as the active one (user can play tonight).
2. Write the full state into the log: what's confirmed, what's dead, the exact next probes with
   their decision tables, where the parked WIP build lives.
3. Tell the user what was tried, what it ruled out, and what shipping without it costs them.
4. If the limitation is permanent (driver behavior, missing MVs on transparents), document it in
   SOURCE at the exact code site a future attempt would touch, with the retry plan — that
   comment is the difference between "known broken, here's the map" and re-mining the whole
   cave next year.

Parking is not failure. ACO shipped with DXVK 3.0 parked (work item written), SR-off G-Sync
documented as a driver limitation, and transparent-particle ghosting documented as unfixable —
and it is a *finished, stable* mod because of those calls, not despite them.

## 13. Working on a FINISHED build (the hardest mode, and the easiest to get wrong)

A build the user calls done is a different problem from one under construction. The default is
**not** "improve it" — it is **"do not break it"**. One night on a finished AC Origins build
produced three regressions from three confidently-argued, source-backed fixes. What separated
the one fix that worked from the three that didn't was not reasoning quality. It was whether a
**measurement had isolated the variable first**.

**Get a discriminator before touching code.** "SDR is stable, HDR crashes within minutes"
narrowed the search further than any amount of source reading, because exactly one code path
differed between the two. Ask the user for the condition that separates working from broken —
mode, resolution, scene, time-to-failure. A user report is data collection, not an interruption.

**Check the reasoning in BOTH directions.** Before removing or changing something, ask: *what
does the existing code's choice protect against?* The worst regression of that night was
removing an `InterlockedIncrement` that looked like it caused a ring-buffer collision. It was
**preventing** one. That single question would have caught it. A mechanism you can explain is
not evidence; it is a hypothesis that happens to be articulate.

**One variable per run, and read the mode back from the log.** Never infer which configuration a
run used — have the build state it. Bundling two untested changes means a result attributable to
neither.

**Prefer a diagnostic that cannot crash over a claimed fix**, and prefer a runtime toggle over
both (FG skill, methodology-fg extension 9). When the user is the only person who can run the
software, every wasted launch is their time, and a GPU fault can cost them a reboot.

**When a fix is refuted, say so plainly and record it.** A satisfying root cause will try to
absorb evidence it does not explain — the "unsmooth HDR" symptom was blamed on a setting, then
persisted with that setting both on and off, which retired the theory. Write the refutation
down; the next session will otherwise retry it.

**Keep the known-good deployed by default.** Restore it the moment an experiment fails, before
diagnosing. The user should never be left holding a broken build while you think.

## 14. Commit before you experiment

**Every project should be in git, with the work committed as it goes** — this is a user-stated
requirement, and it is also what makes section 13 practical. A known-good commit turns "revert
everything" from hand-editing source under pressure into one command.

- At the start of any session, run `git status`. If the work is uncommitted, **commit it to a
  branch before changing anything.** Uncommitted work is one bad `clean` from gone.
- Commit each self-contained change, especially before an experiment.
- **Watch for nested git repos** (vendored SDKs). `git add` records them as an empty gitlink and
  silently commits *nothing* — a backup that looks complete and is hollow. Always dry-run
  (`git add -An`) first, and commit inside the nested repo on its own branch. Check for a
  detached HEAD there too: commits made on one are dangling.
- Keep it local unless asked, and check what `origin` actually points at — on a fork-by-copy it
  is often the UPSTREAM author's repo. Never push unprompted.
- A folder copy still has a place for bulky vendor binaries that don't belong in git, but it
  complements commits rather than replacing them.

---

## 15. Read back what the upscaler is ACTUALLY running before you price it — the answer is in its own log, and it is often the most expensive configuration available

DLSS's cost is not one number. It is the product of three choices, and on an integration you did not fully control **you may be running the worst combination of all three without anyone having chosen it.**

On the project behind this skill, after frame generation was finished and attention turned to GPU cost, two log lines settled in seconds what would otherwise have been a session of guessing:

```
ReShade.log            [ACO] DLSS resolution: render 3440x1440 -> output 3440x1440 (~100% scale)
nvngx_dlss_310_6_0.log NgxDltss::FillCreationParams  (DLAA) Using App hint Preset K
```

That is: **DLAA (input resolution == output resolution, so no upscale saving at all) running Preset K (the transformer model) on Ampere (no FP8 tensor path, so transformer weights are dequantised to FP16).** Three independent multipliers, all set to maximum.

### The three axes, and what each costs

1. **Quality mode / render scale.** DLAA is *not* a quality preset — it is the decision to do no upscaling. It is the single largest cost, because it also means the *game* renders at full resolution. Dropping to Quality typically removes far more frame time than any other knob, on both sides of the upscaler.
2. **Render preset.** CNN presets (A–F) versus transformer presets (J, K and later). The transformer is roughly 2× the CNN cost, and **the penalty is architecture-dependent**: minimal on the newest hardware, noticeably worse on generations lacking FP8/FP4 tensor paths, where press measurements put later transformer models at 20–30% slower on those cards versus ~9% on current ones.
3. **Output resolution.** Fixed by the display, and the term most people assume dominates. It usually does not, once (1) is set to DLAA.

### Two practical rules

**Get the configuration from the runtime's own log, never from the config file.** On this project the game's ini recorded a 50% resolution modifier while the run logged 100% scale. The authoritative source was the integration code itself — it reads the render resolution from the **actual upscaler input texture** (`src_desc.Width`), which cannot disagree with reality the way a persisted setting can. **A settings file records an intention; the log records an event.**

**Then price it with the cheapest possible experiment.** Render preset and quality mode almost always live in a config the runtime re-reads or exposes in an overlay, so a full quality/performance matrix is **one run and no rebuild**. Measure GPU time per frame, not framerate — framerate answers "did anything change", GPU time answers "how much, and is it worth the quality".

### And say plainly whether it is worth anything at all

Before proposing this work, check GPU utilisation **at the settings the user actually plays at**. On this project the shipping configuration was a 30 fps render cap with frame generation presenting 60, where the GPU sat at **~35%**. Every millisecond saved would have gone into idle. The finding was still worth recording — it is exactly what the user needs in order to *raise* the cap — but presenting it as "an optimisation" without that context would have been misleading.


---

## §16. SCREEN-EDGE SMEAR ON PAN IS A PRESET BEHAVIOUR, NOT HISTORY STARVATION

> 🔴 **CORRECTED 2026-09-04 — the second correction to this section.** It was titled *"…IS HISTORY
> STARVATION, NOT AN UPSCALING BUG"*, and the starvation half is now **falsified by measurement**.
> The symptom description below is accurate and unchanged; the *cause* it named was not. If you are
> here to fix an edge smear, read this block before anything else in §16 — three builds were spent
> on the old diagnosis.
>
> **The argument that kills it costs nothing and was available all along.** F and L see the
> **identical** starved set — same camera, same motion vectors, same reprojection, same pixels with
> no history — and they do not smear. Starvation is a property of the camera and the scene, not of
> the network, so if the absence of history caused the artifact *every preset would show it.* The
> preset table further down this section says they do not, and that table PREDATES the wrong
> diagnosis. The refutation was sitting inside the same section as the claim.
>
> **And the direct measurement** — AC Origins, 1720x720 → 3440x1440, preset K. Per frame, the set of
> pixels whose history left the frame, against where the output actually disagrees with the current
> frame:
>
> | starved share of the FRAME | starved share of the DISAGREEMENT |
> |---|---|
> | 11.36% | **5.4%** |
> | 10.24% | **6.7%** |
> | 9.96% | **3.4%** |
> | 8.21% | **1.1%** |
>
> If the artifact lived in starved pixels the right column would sit *above* the left. It is
> consistently **two to eight times below**. Starved pixels do not merely fail to explain the
> artifact — **they disagree with the current frame LESS than an average pixel does.**
>
> **The mechanism, and it generalises to every temporal upscaler:** for a pixel with no history the
> network falls back to reconstructing the CURRENT frame *spatially*, so its output there is close to
> the current frame by construction. **Starved pixels are among the least inventive in the frame.**
> Any instrument or fix built on the opposite intuition reads backwards.
>
> **What that makes dead, on evidence rather than argument:**
>
> | route | why |
> |---|---|
> | replacing starved pixels with the current frame's colour in your own post pass | measured: applied at 96–99% strength over up to 17.8% of the frame, **no improvement**, plus a visible seam at the repaired region's boundary. It swapped DLSS's *trained* spatial fallback for a bilinear one |
> | the guard band | it would give those pixels history — but history is not what they are missing. Native integrations render one and the artifact is still preset-specific there |
> | any NGX per-pixel mask | the sub-section below: transformer presets consume none of them |
>
> **The cause is what the J/K networks do with low-confidence history, inside NVIDIA's model. Nothing
> on your side of the API reaches it. The lever is the preset, and it always was.**
>
> 🔧 **The instrument that produced this, and the one to reach for next time, is in the Luma Graphics
> Analyzer: `Source/Core/utils/recon_export.hpp` + `docs/UPSCALER-RECONSTRUCTION.md`.** It separates
> what an upscaler RECONSTRUCTED from what it INVENTED by comparing at matched frequency, and splits
> both by whether the pixel had history — which is the exact test above, on any game, in one export.

**Symptom:** panning the camera smears a band at the frame border. Geometry entering from off-screen
arrives stretched, often with a visible vertical seam a few dozen pixels in. Static shots are clean,
so it never shows up in screenshots taken while standing still.

**It is NOT a resolution problem, and DLAA does not fix it.** Render == output removes missing
*detail*, and this is not a missing-detail problem. ⚠ The original text continued *"this is missing
history… a native integration can render a guard band, and the game owns the viewport, so that route
is closed to a mod"* — **read that as a description of why retrofits feel more exposed, not as a
diagnosis.** The guard band is not the fix, because missing history is not the defect. See the
correction above.

**Frame generation exaggerates it without causing it.** FG interpolates between two frames whose
invented edge bands disagree, so the band shimmers as well as smears. Turn FG off before blaming FG:
if the smear survives, it is the upscaler's and no amount of FG work will touch it.

**CONFIRMED BY MEASUREMENT 2026-08-05, not just argued from theory:** the same scene was compared at
~50% render scale (1720x720 -> 3440x1440) and at 100%. **The artifact is identical at both, only
less pixelated at 100%.** If a tester asks whether raising the render scale will help, the answer is
a measured no - do not let them spend performance on it.

### The preset changes the artifact — but the axis is MODEL GENERATION, not CNN vs transformer

> ⚠ **CORRECTED 2026-08-06.** The previous version of this section claimed the axis was CNN vs
> transformer and told you not to sweep J, L or M. **That was wrong**, and the presets it told you
> to skip are where the answer was. The correction is below; the mistake is kept at the bottom
> because *how* it was reached generalises.

Measured on AC Origins at DLAA 3440x1440, DLSS 310.6.0, RTX 3090, native D3D11 — every preset
switch confirmed in the log to have recreated the NGX feature, so each observation is a genuinely
different network and not a stale one:

| preset | edge smear on pan | cost |
|---|---|---|
| **K** (transformer) | **yes** | baseline |
| **J** (transformer) | **yes**, same as K | ~baseline |
| **L** (transformer) | **none at all** | 🔴 **~50% frame-rate loss at DLAA** |
| **F** (CNN, deprecated) | **none at all** | cheaper than K |
| **E**, **M** | not characterised | — |

🔴 **L is a transformer preset and it is clean, so the axis is not CNN vs transformer.** J and K
behave alike; L does not. Read that as *model generation*, and **sweep the newer presets before
concluding the edge artifact is unavoidable.**

🔴 **But price the clean preset before recommending it.** L removes the artifact completely and
costs about half the frame rate at DLAA — NVIDIA pairs L with Ultra Performance, and that pairing
is a hint about where its cost is meant to be absorbed. A preset that fixes the artifact and halves
the frame rate has not fixed anything a player will accept. **The SDK's per-preset descriptions are
statements about which quality level NVIDIA pairs a preset with, not about how it behaves or what
it costs at DLAA** — do not repeat them to the user as if they were either.

**So the trade that actually reaches the user is narrower than the table:**

- **K** — sharpest, normal cost, edge smear on pan. The sane default.
- **F** — no edge smear, cheaper, older CNN image quality, and deprecated in the SDK. The real
  alternative for someone who cannot stand the artifact.
- **L** — no edge smear, unaffordable. Worth knowing, not worth shipping.

"Fixed" is still not on the menu without a guard band. **This is a preference decision - present
the trade and let them choose; it is not yours to make.**

#### 🔬 How the wrong axis survived, and the rule that would have caught it

Two CNN presets (E, F) were tested, found identical, and that symmetry was generalised into "there
is no better preset waiting to be found" — across a boundary the data never crossed. The evidence
supported *"E and F behave the same"*; the claim shipped was *"the CNN/transformer split is the
whole story"*, which is a statement about J, L and M, none of which had been run.

**A negative result covers exactly the cells you measured.** When a table has empty cells and you
are about to write a rule that spans them, either fill one cell or write the rule to stop at the
data's edge. Here the untested cells were three dropdown positions and no rebuild — the cheapest
possible test — and skipping them cost the project the answer for two sessions.

### The reactive/bias-mask border band — tried, and DEAD on a transformer preset

If the game supplies a reactive or "responsive AA" mask (ACO has `TemporalAA_ResponsiveAA`, fed to
NGX as `bias_mask`), it tells DLSS to favour current-frame colour over history. **Border pixels have
no valid history by definition** - which is precisely the condition the mask exists to signal. A
small shader change forcing the mask high in an N-pixel border band would tell DLSS to stop
reprojecting exactly where reprojection is the problem.

It trades smear for aliasing/noise in that band, which may well be the better artifact. Make the
band width an ini key so it sweeps without a rebuild.

**RAMP THE BAND, DO NOT STEP IT.** A hard discontinuity in the mask trades the border smear for a
*seam of its own* a fixed number of pixels in - a new artifact in exactly the region you were trying
to repair. Full strength at the outermost pixel, falling linearly to zero at the band's inner edge.

**Build your own mask; never write into the game's.** Read the game's mask as an SRV and write your
own single-channel R8_UNORM copy at render resolution with `max(game_mask, band)`. That preserves
whatever the game already marked reactive (water, particles), keeps the band additive rather than
destructive, and lets the "off" setting hand DLSS the game's resource untouched - so the shipping
path stays byte-identical and allocates nothing.

#### 🔴 The sweep order is a protocol, not a preference — two CONTROLS before any real width

Implemented on ACO 2026-08-05 (commit `aab49dc`); **built and deployed, not yet swept.** The design
is the transferable part:

1. **WHOLE FRAME FIRST** (ACO encodes this as the sentinel `9999`). Force the mask to 1.0 over the
   entire frame, ignoring the game's mask. This *must* look obviously wrong - aliasing and shimmer
   everywhere, essentially no temporal accumulation. **If it does not, NGX is not consuming
   `pInBiasCurrentColorMask` on this preset/DLL, and every band result collected afterwards is a
   misreading of an inert input.** Falsify that the lever exists before you tune it.
2. **A 1-2 px band second**, as the *routing* null. It swaps the game's mask for your copy while
   changing essentially no content, so it should look like "off". If it doesn't, the difference
   belongs to the copy or the format change, not to the band, and nothing after it reads cleanly.
3. Only then real widths (32 / 64 / 128 render pixels).

Skipping to step 3 is the failure mode: you get an ambiguous result and cannot tell whether the mask
is inert, the copy is the confound, or the band genuinely did nothing.

**⚠ RESULT ON ACO, 2026-08-05: THE REACTIVE MASK IS INERT.** DLSS 310.6.0, preset K (transformer),
NGX Vulkan on DXVK. The whole-frame control changed *nothing visible*, with a demonstrably healthy
instrument - mask swapped, dispatches climbing 1 → 602 → 870 → 1083, fallbacks 0 - and no format or
channel confound, because the game's own mask was `R8_UNORM` exactly like our copy. Step 1 earned
its place immediately: without it, the 128px band's null result would have been read as "the border
band idea doesn't work" instead of "this input does nothing at all here".

**Do not read that as a general fact about `pInBiasCurrentColorMask`** - it is one DLL version, one
preset, one backend. Read it as: run the whole-frame control, on your own stack, first.

**✅ CONFIRMED IGNORED, NOT LOST, later the same day.** The null survived both separating tests
below: `DLSS.cpp` logged `bias mask supplied -> RESOLVED, passed to NGX`, and the MV positive
control at the same border visibly changed the image. So the mask reached NGX and NGX did nothing
with it.

#### ⭐ …AND THEN THE PRESET CHANGED THE ANSWER. `pInBiasCurrentColorMask` IS A CNN INPUT.

The **identical** whole-frame control, same build, same session, only the preset dropdown moved:

| preset | whole frame forced to 1.0 |
|---|---|
| **K** (transformer) | **nothing. At all.** |
| **F** (CNN) | **shimmers** - temporal accumulation visibly disabled |

The transformer presets dropped the input; the CNN presets still honour it. **So "the reactive mask
is inert" is not a property of a DLL version or a backend — it is a property of the PRESET, and any
record of that result that does not name the preset is worse than no record.**

**✅ CONFIRMED ON A SECOND BACKEND, 2026-08-06.** The same whole-frame control was re-run on a
completely separate integration of the same game — **native D3D11 NGX**, not Vulkan-on-DXVK, same
DLSS 310.6.0 — and preset K ignored it there too. That run also closed the "never arrived" branch
by construction rather than by argument: the log recorded the mask created at render resolution as
`R8_UNORM`, resolved, passed to NGX, and listed beside colour/depth/motion at matching dimensions
in a subrect line. **Backend does not enter into it. The preset is the network, and the network
decides which inputs exist.**

That is worth one run on any new stack and no more: if the preset matches a recorded result, expect
the recorded answer, and spend the run confirming the instrument rather than re-deriving the fact.

**✅ CONFIRMED ON A THIRD INTEGRATION, 2026-08-09** — the Luma-free ACO port, NGX Vulkan on
DXVK 2.5.3, DLSS 310.7, with the mask logged as resolved, `R8_UNORM`, at render resolution:
**F shimmers, K unchanged.** Three integrations, two backends, one answer. Stop re-deriving this;
it is a property of the network, not of anything you built.

**And it took ONE run for both cells, because the conditioning variable was HOT-SWAPPABLE.** The
preset is a live overlay control, so F→K→F was two dropdown moves inside a single session — no
relaunch, no second deploy, and no rebuild sitting between the two observations to confound them.
Generalise past presets: **when a result is conditional on something, making that something
hot-swappable is worth more than any amount of logging about it.** A conditional result is
meaningless without the other cell, and a control the tester can move without leaving the game is
the cheapest way there is to get one.

Generalise it past this one input: **a preset is not a quality dial, it is a different network with
a different set of inputs it actually consumes.** Before concluding any optional NGX input is dead,
re-run the whole-frame control on the other side of the CNN/transformer split. It costs a dropdown
and an ini key - no rebuild - and here it turned a closed route back into the live one.

It also lands on an existing trade rather than beside it: on ACO the CNN presets were *already*
being weighed for this artifact (F gives one smear block where K gives several, at some cost to
image quality elsewhere and ~2-3% GPU). A fix that only works on CNN is worth much more when CNN was
already a candidate - check whether that is true before dismissing a preset-conditional lever.

#### 🔴 "No visible change" always has TWO explanations — build the control that separates them

Ignored-by-the-upscaler and never-reached-the-upscaler look **identical** from the player's chair,
and the second is easy to arrange by accident. In Luma's `DLSS.cpp` the Vulkan resource table marks
`bias_mask` and `exposure` as `required = false`, so a failed `GetNgxResource` leaves the entry
invalid and the eval param is set to **nullptr with no error logged anywhere** - DLSS runs on
happily without it. Any optional input in any integration can have this shape. Two defences:

- **Log the optional inputs' fate** where they are resolved: "supplied → RESOLVED, passed" vs
  "resolve FAILED, passed as NULL". One comparison per frame, logged on change.
- **Build a positive control on an input you have already PROVEN is consumed.** Edit that input in
  the same place, by the same mechanism (your own texture, swapped in at the evaluate). On ACO that
  is the motion vectors - scaling them to 0% and 200% both visibly break the image, so they are
  known-live. If the border visibly changes when you zero the MVs there, per-pixel edits *do* reach
  the upscaler at the border and the silent input is genuinely being ignored. If it does *not*
  change, your delivery path is broken and **every "no change" result you have ever collected on
  that integration is uninterpretable** - which is the more important finding.

The control is not supposed to look good. Zeroed MVs mean "this pixel did not move", so the
upscaler fetches history from the same screen position and you get ghosting. Ghosting is the
informative outcome; an unchanged image is the alarming one.

**RESULT ON ACO: the border visibly changed** ⇒ per-pixel edits reach DLSS at the border, the mask
is genuinely ignored, and — worth as much as the mask answer itself — **every future "no change" on
that integration is a real null rather than a plumbing failure.** That is a permanent asset. Build
the control once and you stop paying the ambiguity tax on every negative result afterwards.

#### ⭐ …and when you feed the GAME'S OWN mask, there is a THIRD explanation. Added 2026-08-09.

The two above — *ignored* and *never arrived* — are complete only while the thing you feed is
something you generated. The moment you wire up a resource the **game** produces (`t89`,
`TemporalAA_ResponsiveAA`, "the engine's own reactive mask"), a third possibility appears, and it
looks exactly like the other two:

> **It arrived, the network consumed it, and its CONTENT does not mark what you assumed.**

Nothing obliges a game's responsive-AA mask to cover the set you care about. It may flag water and
not particles; it may be written by a pass this game's settings never run; it may be bound and never
written at all — in which case you are feeding a texture of zeros, and an all-zero reactive mask is
not a neutral input. It is the positive assertion that *nothing in the frame is reactive*.

**The whole-frame control separates this one too, and it is the only thing that does.** Force the
mask to 1.0 everywhere (step 1 of the sweep protocol above) and you test the *plumbing and the
network* with content you control. Then swap in the game's mask:

| step 1 (forced 1.0) | step 2 (game's mask) | conclusion |
|---|---|---|
| visible change | visible change | it works — done |
| visible change | **nothing** | plumbing and network are fine; **the game's mask is not what you assumed** |
| nothing | nothing | inert input — nothing below step 1 is interpretable |

Without step 1 the middle row is indistinguishable from the bottom one, and the natural reading is
the wrong one: "the reactive mask doesn't help with smoke" — a conclusion about the *technique*
drawn from a fact about *one game's texture*. This is a stronger argument for the control than the
original one, because it applies even on a stack where you already know the input is consumed: the
control is what prices the game's own data.

**⭐ `pInIsParticleMask` IS ALSO INERT — measured on preset K, 2026-08-09.** It is the last NGX
input with the right semantics (*"to identify which pixels contains particles, essentially that are
not drawn as part of base pass"*), and the same whole-frame 1.0 control that shimmers the frame on
the bias mask does **nothing**, logged as `RESOLVED and passed`, toggled live. **Read the header
before spending the run**: the SDK files this field under `/*** OPTIONAL - only for research
purposes ***/`, and the 84-page programming guide mentions it exactly once, inside a struct
listing, with no prose. That block — `GBufferSurface`, `InToneMapperType`, `pInMotionVectors3D`,
`pInIsParticleMask`, `pInAnimatedTextureMask`, `pInDepthHighRes`, `pInPositionViewSpace`,
`pInRayTracingHitDistance`, `pInMotionVectorsReflections` — should be treated as inert until proven
otherwise. **NGX has no working per-pixel mask input on the transformer presets.** `defs.h` also
carries `DLSS.TransparencyLayer` and `DLSS.DisocclusionMask`, which appear zero times in the guide
and are forwarded by no helper; do not read a `#define` as evidence a feature exists.

**⚠ THE MIDDLE ROW IS THE ONE THAT HAPPENED. ACO, 2026-08-09, three runs.** Mask logged as arriving
at render resolution, preset F proven to consume it, toggled live under a still camera → **no
difference.** ACO computes `TemporalAA_ResponsiveAA` and does not mark its braziers with it. Note
the same texture on the same game *did* fix a flat wrong-coloured sea band years earlier: **the
mitigation is per-EFFECT, not per-game**, so "this engine has a responsive-AA mask" tells you
nothing about whether it marks the thing in front of you. Full write-up in `bug-catalog.md` B10.

#### 🔴 "Can't really tell" is not a null result — it is an absent instrument

Run B of that sequence came back *"can't really tell if it looks better, looks about the same"*,
with a log proving every mechanical step had worked. It is tempting to bank that as a null. **Do
not.** The tester was comparing the scene in front of them against their memory of a previous
launch, and a subtle change does not survive that trip.

What made it a real result was making the setting **hot-reloadable** and re-running it — same
scene, same camera, toggle, watch. One 30-second run turned a shrug into a verdict.

The general form, and it is worth applying before you accept *any* weak negative:

> **Ask what the observation was compared AGAINST.** Against the other cell, live, in the same
> session? That is a measurement. Against a previous launch, a screenshot, or a memory? That is a
> stronger claim about the tester's recall than about your code — and the fix is nearly always to
> make the variable switchable without a relaunch, which is cheaper than the run you are about to
> spend arguing over the result.

#### 🔬 A control will sometimes report something it was not built to answer. Listen to that.

The ACO tester's exact words were *"it's not a block of smear anymore but instead a smear that is
warping inside."* The control only had to answer changed/unchanged. The **shape** of the change was
free information, and it invalidated the design of the thing the control was standing in for:

**A ramped fixed-width band edits two populations at once.** It neutralises the pixels you meant to
neutralise *and* scales the motion of neighbours that have perfectly good history. A spatial
gradient in a motion field **is a shear** — so the "warp" was the instrument, not the artifact. The
ramp was added for a good reason (a hard step in a *mask* is a visible seam) and carried over to
motion vectors, where the physics is completely different. **A rule that is right for one input is
not automatically right for another.**

#### The starved region is not a constant width — compute it per pixel

This generalises past screen-edge work. "No history" is not a place, it is a **test**: reproject the
pixel by its own motion vector and ask whether the previous-frame position left the frame. That set

- **scales with pan speed** (a fixed band is far too wide when slow, too narrow when fast), and
- **is empty when the camera is still** — so the fix costs nothing when nothing is wrong,

neither of which any constant band can be. A margin parameter then dilates it, to also catch history
landing just *inside* the border, which is itself edge-contaminated and so no better than absent.

**Get the sign from the code, not from memory — it decides which edge you edit.** Chain it through:
if the decode writes `uv_cur - uv_prev` and the integration sets `mvs_x/y_scale = -width/-height`,
then the upscaler's pixel vector is `mv * (-w, -h)` and `prev = p + mv * (-w, -h)`. Invert that by
accident and the edit lands on the edge you are panning **away** from, where there is no artifact to
change — and the run reads as a clean null.

#### 🔴 There is no motion-vector value that means "no history exists" — stop looking for one

Zeroing the starved pixels' vectors was measured on ACO and **did not help**, and the reason
generalises. A motion vector is a *question* ("where was this pixel last frame?"), never a
*statement about validity*. Zero does not mean "no history" — it means "history is directly
underneath me", which during a pan is stale content from a different object. You have swapped one
wrong answer for another while the source of contamination keeps producing.

The **only** input that can say "this pixel has no usable history" is the reactive/bias mask. So the
MV route was never a fix route: it was a delivery control, it did that job, and the fix belongs
back on the mask — targeted with the per-pixel starved-set test above, on a preset that consumes it.
**Compute the region with the motion vectors; signal it with the mask.**

Do not, from an MV null, conclude "the input side is closed". The correct reading is much narrower:
*that particular input cannot express the thing you need to say.*

**One caveat to hold while reading any of these results.** The visible artifact is wider than the
starved set, because the upscaler's output becomes its own next history: bad edge pixels travel
inward and decay over many frames. So an edit that genuinely fixes the *source* still needs several
frames to clear the block, and a fix that only changes the *flavour* of the bad source will look
like nothing changed at all. Judge these runs while panning continuously, not on a single frame.

#### Turn a parameter you already have into a visualiser before you write a readback probe

The same knob that neutralises (`scale = 0`) can also **paint**: drive the suspect pixels to an
absurd value and they announce themselves, showing you exactly which pixels are in the set and how
wide the region is. No staging buffer, no map, no generation stamp — **none of §17's five silent
failure modes can happen**, because the instrument's output is the screen. Before writing a
GPU→CPU probe, always ask whether an existing input can be driven to an absurd value instead.

**🔴 But check the quantity is not already SATURATED, or you will paint nothing.** The ACO version
of this scaled motion vectors 4× on pixels *whose reprojection already left the frame*. A vector
pointing out of bounds still points out of bounds when you multiply it by four, and **both clamp to
the same border texel** — so the "X-ray" was a near no-op, came back as a vague "a bit less
visible", and measured nothing about the set it was built to reveal. One wasted run.

The fix is to move the value somewhere it can be *seen* rather than further in the direction it was
already pinned — negate the vector so the fetch lands deep inside the frame. Generally: **before
using amplification as a visualiser, ask what clamps downstream of it.** Amplifying past a clamp,
a saturate, a `[0,1]` mask, or an out-of-bounds test is invisible by construction. Prefer pushing
the value somewhere *qualitatively different* over pushing it *further*.

**Give it proof of life.** "The band did nothing" and "the dispatch never ran" are the same
observation from the player's chair - the §17 failure wearing a different costume. Log the band
width, the strength, *whether the resource swap actually happened*, and a dispatch/fallback counter,
on every setting change and then on a heartbeat. Every failure path inside the builder should return
"use the game's mask" and log, so a broken instrument degrades to shipping behaviour, never to a
broken image.

**Also cheap and never checked:** verify the render subrect you pass NGX matches the real viewport
exactly. If those disagree by even a pixel, the frame edge is precisely where it would show. Log the
four inputs' real dimensions and formats beside the subrect you declare - passively, once per
resolution change. (On ACO the subrect *base* is zero on every input and the dimensions come from
the source colour texture, so there is probably nothing to find; the point is that it is one log
line and it had been assumed for the entire life of the integration.)

#### Two exonerations you can often get for free, from data you already have

Before instrumenting anything, check whether existing measurements already eliminate suspects:

- **Is the artifact in the upscaler's own output, or in your delivery path?** If the integration has
  a native-resolution (DLAA) mode that bypasses the upscale redirect entirely, and the artifact is
  present there too, every downstream pass you own - composite redirect, sharpen, copy-back - is
  exonerated in one step, with no new run. That was already true on ACO and nobody had said it.
- **Does your MV decode have a border edge case?** Re-read it rather than probing it. A decode that
  is a straight per-pixel transform of the game's own buffer has no edge-specific branch to get
  wrong. Two minutes of reading against an hour-long run.

## §17. A GPU→CPU READBACK PROBE WILL FAIL SILENTLY — five ways, all indistinguishable from "not reached"

Retrofit work runs on numbers you can only get by reading a GPU resource back to the CPU: what is
really in the depth buffer, what the game's projection constants actually are, whether a texture is
the one you think. On AC Origins (2026-08-05) one such probe was built and produced **nothing, three
runs in a row, for three different reasons**, then produced **confidently wrong data twice more**.
Four tester runs lost. Every failure looked identical from outside: an absent log line.

Walk this list before writing one.

**1. Gated on a condition you ASSUMED rather than checked.** The readback was gated on "the
recording context is immediate". In a Luma/ReShade DX11 retrofit the interesting dispatches are
recorded on whichever context captured the source draw, and that is routinely a **deferred** one -
which cannot `Map` at all. The branch was dead the moment it shipped. **Log the condition before you
make behaviour depend on it.**

**2. The instrument starved itself.** The staging copy was recorded *every frame*, so a copy was
always in flight and `D3D11_MAP_FLAG_DO_NOT_WAIT` returned `WAS_STILL_DRAWING` forever. **Bound the
copies; let the queue drain.**

**3. It read stale data and reported it as fresh.** A second capture printed values identical to the
first *to six digits, in the same millisecond it was armed* - it had mapped the previous capture
still sitting in staging. **Stamp a generation counter into the payload from the CPU side and have
the reader REJECT anything carrying the wrong one.** A readback with no identity is not a
measurement.

**4. The trigger and the observation were mutually exclusive.** The probe fired on an ini change -
and changing an ini means **alt-tabbing out of the game**, so every "aimed" capture measured the
pause menu. Twice. Both reported a flat depth buffer that was briefly mistaken for a major finding.
**If your trigger requires leaving the scene, delay the capture (~600 frames) and log "armed" when
it actually fires.**

**5. It cost real GPU time every frame.** A whole-frame reduction ran one atomic per pixel over 1.2M
pixels, ungated, on a project with a measured GPU wall - to serve a capture that happens twice a
session. **Gate per-pixel diagnostic work on a "capturing" flag pushed through your own cbuffer.**

### The two rules that catch all five

- **A diagnostic must carry its own proof:** identity (a generation stamp), liveness (a field that
  cannot be zero if the write happened - render size works well), and integrity (how many dispatches
  contributed; several threads may share one device-scoped resource). A bad capture then *announces
  itself* instead of reading as data.
- **A diagnostic must fail LOUDLY:** after N attempts, log the hresult and name which half broke -
  "map OK, payload zeros ⇒ the shader never wrote it" vs "map never succeeded ⇒ the copy is not
  landing". **Never let absence be the only signal.**

### What was reliable in that session, and what was not

Six consecutive *hypotheses* about the artifact's cause were wrong. What was consistently right was
**reading the SDK/shader source**: every fact derived from it held up under test. **Calibrate
accordingly - in retrofit work, source reading is reliable and causal intuition is not.** When you
have a compelling story about why an artifact happens, the next action is a measurement of that
specific claim, never a fix built on it and never a second story.

---

## §18. CLASSIFY THE FAILURE BEFORE YOU DEBUG IT — a GPU device loss looks exactly like a hang

**Cost of skipping this: a whole session aimed at the wrong layer, because the user's word for what
they saw was "hang".** The report was *"the game hangs when I turn HDR on"*. It never hung. The GPU
faulted; the picture froze; the runtime then spun forever on submissions that could no longer
succeed. To the player those are the same thing. To you they are opposite investigations — one is a
lock or a wait on your side of the boundary, the other is invalid or hung work already on the GPU,
and **nothing you can learn about your own threads will find the second one.**

### The classification takes two commands, and you run them first

1. **The Windows System log.** On NVIDIA:
   ```powershell
   Get-WinEvent -FilterHashtable @{LogName='System'; ProviderName='nvlddmkm'; StartTime=(Get-Date).AddHours(-2)}
   ```
   Events at the timestamp of the freeze ⇒ **GPU fault, not a hang.** The messages usually render
   empty (no message DLL registered), so read `([xml]$_.ToXml()).Event.EventData.Binary` — and note
   the *combination*: a bare **153** (engine reset, nothing else) is hung work; **13 alongside 153**
   is a different signature and should not be filed with your old bare-153 incidents.
2. **The graphics runtime's own log** for the loss result — on DXVK,
   `DxvkSubmissionQueue: Command submission failed: VK_ERROR_DEVICE_LOST`, and DXGI-side
   `DXGI_ERROR_DEVICE_RESET`/`_REMOVED`. Hundreds of repeats of it are the *frozen picture*; the
   **first** one is the event.

If both are silent, *then* it is a CPU hang and the dump-the-process protocol applies.

### Read the ORDER of the first failures, not the loudest line

In the incident above, the addon's own `DLSS evaluate: command buffer submission failed` landed
**70 ms after** the first device-lost line. It is the most incriminating-looking line in the log and
it is a **victim**. On a lost device *every* GPU-touching subsystem starts failing within
milliseconds, so **the subsystem that reports first is the one that submits most often, not the one
that caused it.** Timestamp-order the failures across all logs before assigning blame.

### When the device-fault extension has nothing to say, that is itself a result

`VK_EXT_device_fault` exists precisely to outlive the loss, and it is worth enabling permanently.
But it can answer `VK_ERROR_UNKNOWN`, or report zero addresses and zero vendor codes. **Do not read
that as "the instrument is broken."** It distinguishes *hung work* from *an invalid access*, which
halves the hypothesis space — and it tells you the remaining route is a **breadcrumb ring**: record
every submit/present/acquire into a fixed lock-free ring and dump it from the first site that sees
the loss. That is the only remaining answer to "what was in flight".

### The corollary for HDR on DXVK: a correct `Presenter:` block is necessary, NOT sufficient

`dxvk-vulkan.md §6.4` says to trust DXVK's presenter block over everything upstream. That is still
right about *whether HDR was reached* — and it says nothing about whether presenting into it is
**survivable**. The failing configuration reported
`R16G16B16A16_SFLOAT / VK_COLOR_SPACE_EXTENDED_SRGB_LINEAR_EXT` and then killed the GPU 690 ms
later. **Creating an HDR swapchain and scanning one out are two different claims.**

---

## §19. A LOG WITHOUT A SESSION MARKER IS NOT THIS SESSION

Two of this stack's logs disagreed about whether a whole subsystem was running. One said
"unavailable", three times, for the entire session. The other showed the subsystem installing itself
and going live. The second one was **appending across every session since July** — its per-launch
truncation had been added in a commit whose binary was never deployed — and the "it went live" lines
at its head were weeks old.

Three rules fall out, and the third is the one that generalises furthest:

1. **Every log gets a session banner and per-launch truncation**, decided from state that survives a
   module reload (the log's own last-write time vs `GetProcessTimes`' process creation time), *never*
   from a `static bool truncated` — hosts like ReShade load and unload an addon several times per
   launch, and the flag resets each time.
2. **Before quoting a log, find the banner above the line you are quoting.** No banner ⇒ you cannot
   date it ⇒ it is not evidence.
3. **A logging feature you know you added, missing from the log, DATES THE BINARY.** Missing
   timestamps were what proved the deployed shim was two weeks behind HEAD — nothing else in the
   system noticed, because a stale shim behaves correctly right up until you need to read it. This
   is the cheapest deployed-vs-source drift check there is, and it is free: **put a build stamp
   (date + commit) in every log's first line and compare it against the source you are reading.**

---

## §20. READ THE CRASH REPORTS AS A SET — the spread of the fault addresses is the diagnosis

§18 says classify a *hang* before debugging it. This is its sibling for *crashes*, and it comes from
a defect that took four reports across two different games to place and confirm (bug-catalog
**B25**).

**One report is an anecdote. Three reports are a measurement.** Line the fault addresses up before
you read any code:

| what you see across reports | what it means |
|---|---|
| the **same** small offset every time (`0x30`, `0x30`, `0x30`) | **null pointer plus a member.** A fixed field on a fixed struct. Find the pointer that is null and the guard that is missing |
| **different, arbitrary** values (`0xB8`, `0x30`, `0xFFFFFFFFFFFFFFFF`) | **use-after-free.** The freed block holds whatever the allocator put there next, so the "object" reads differently on every machine. No null check will ever catch it — the pointer is not null, the *object* is gone |
| the **same instruction** every time and a **page-aligned** address (`…60000`, `…70000`, `…E0000`) under a READ | **an over-read off the end of a SMALLER source.** A fixed-size copy whose length came from the wrong object — a resource's nominal size instead of the write the callback handed over — and it faults only when the source happens to be the last thing in its region. Rare (~hourly), and the address ends in `000` every time. **B38** |
| addresses in **different modules** for the same bug | you are seeing one bad pointer from either side of a virtual dispatch. Do not conclude the module that faulted is the module at fault |

Then decode the **access type** as well as the address, because together they name the *call shape*:

| access | address | what it means |
|---|---|---|
| READ | small, unaligned offset (`0x30`, `0xB8`) | **a virtual call on an object whose vtable pointer read as NULL** — `mov rax,[rcx]` gave 0, `call [rax+N]` faults reading the slot. The offset is a vtable index |
| EXECUTE | `0x0` | **the same virtual call, one instant later**: the vtable was readable but the slot held 0, so control jumped to address 0 |
| READ | **page-aligned** (`xxxx000`), same instruction every report | **a fixed-size copy running off the end of a smaller allocation** — B38. Look for a `memcpy`/scan whose length is a *nominal* size (a resource desc, a struct) rather than the callback's own `size` |
| READ/WRITE | large, not page-aligned | a data access, not dispatch. Different search space entirely |

> ⭐ **A SMALL, UNALIGNED READ OFFSET MEANS *VIRTUAL CALL*, AND THAT IS A MUCH SMALLER SEARCH SPACE
> THAN "MEMORY CORRUPTION".** Most code touches memory; comparatively little of it dispatches
> through a stored polymorphic pointer. On B25 there was exactly one such pointer in the whole mod.
> Do not average your reports into "corruption somewhere" — decode each one and let the spread
> narrow *what kind of instruction* faulted.

> ⭐ **A PAGE-ALIGNED READ ADDRESS WITH THE SAME INSTRUCTION EVERY TIME IS AN OVER-READ, NOT A DEAD
> POINTER (B38, 2026-09-09).** Three Wildlands reports: `ACCESS_VIOLATION READ` at one offset in the
> add-on, about an hour in, fault address ending `000` every time. A reporter's register dump named
> the instruction — the tail load of a 0x140-byte `memcpy` whose source sat `0xA0`–`0x130` bytes
> before a page end: five faults, five different remaining spans, all multiples of 16, all under
> 320. The copy length was the *buffer's* ByteWidth; the callback had handed over the *write's*
> length (a box of 160–304 bytes) and it was ignored. **Two checks settle this class in minutes:**
> (1) *does the driver read the same bytes without faulting?* — it did, because it reads exactly the
> box, so the mod was reading more than the write; (2) *which counter runs BEFORE the crash site at
> the hazard's frequency?* — `fprint-rejected=600` per 600 frames had been showing the over-reading
> writes for a fortnight. Bound every copy from game-owned memory by the callback's own size, put
> the one such `memcpy` under an SEH guard so the mod is never the *first* reader to fault on the
> game's pointer, and print the first write of each distinct length so the next log carries the
> size profile instead of a register dump having to.

That distinction converted "somewhere in the add-on" into "a lifetime bug in one of two functions"
before a line of source was opened, and it is free — the information is already in reports you have.

### Rules for reading a crash you cannot reproduce

> ⭐ **THE WORKAROUND NAMES THE GATE.** When a user says "it's fine if I leave it off, and fine if I
> turn it on *later*", they have handed you a bisection you did not have to design. Ask what that
> workaround must be *gating* for it to work, and enumerate the paths behind that gate — the set is
> usually small. On B25 it was one atomic (a mip bias) that is set from exactly one call site, which
> localised the fault to one file before any code was read. **Take reports seriously as
> observations and skeptically as diagnoses (§ "Working with the user") — but a workaround is an
> observation, and it is the strongest kind.**

> **"I cannot reproduce it" is not evidence of absence when the trigger is a race.** The odds are
> set by the user's environment, not by your code: which overlays are loaded, which storefront,
> which driver. Measured on B25, same game and same mod: the developer's DRM-free machine created
> **35 devices in two minutes**; a reporter's Steam machine created **90 and destroyed 89 in
> nineteen seconds**, in a repeating ~90 ms probe cycle driven by the Steam and NVIDIA overlays.
> That loop *is* the bug's precondition, and no amount of local testing was going to produce it.

> 🔴 **BUT DO NOT DECLARE THE PRECONDITION PRESENT LOCALLY WITHOUT MEASURING THE PRECONDITION
> ITSELF.** An earlier version of this section claimed the hazard was armed on the developer's
> machine too, citing "31 device creations and 32 destructions in forty seconds". **That was wrong.**
> The pointer could only be poisoned by a device that *created a sampler*, and when the census
> finally counted that, it read **1**: those throwaway devices create devices and nothing else.
> **Creating a device is not creating a sampler.** Measure the precondition of the *mechanism*, not
> a proxy that merely correlates with it — and if you have not measured it, say "unknown", not
> "armed".

> **A breadcrumb written by every thread names the most FREQUENT handler, not the guilty one.** A
> single process-wide "last handler" global is invaluable for a crash on a known thread and
> near-worthless for one on a busy multi-threaded recorder: with a per-draw handler firing hundreds
> of thousands of times, it will be the last writer almost regardless of where the fault occurred.
> Reports agreeing on it is an artefact, not corroboration. Make the breadcrumb **thread-local** if
> you want it to localise, and until then weight it accordingly. **Confirmed on B38:** the global
> crumb said `draw` for a fault that happened in `update_buffer_region` on a recorder thread — and
> the same global word, hammered from several cores 10–20 thousand times a frame, was also a
> contended cache line on the game's hottest path. `thread_local` fixes both at once, and the crash
> report should also write the registers, the bytes at `rip` and a module+offset stack walk
> (`RtlVirtualUnwind`, no dbghelp) — the B38 reporter should never have needed a third-party crash
> logger to hand you the instruction.

### The census, and the two ways it lied

The instrument for an environment-dependent bug is a count of the environmental thing: how many
devices, how many contexts, how many modules. One number on a periodic line, reading `>1`, answers
"was this possible here" for every future user who sends a log — and costs nothing. Make it
**monotonic**, emit a **one-shot warning** the first time the count exceeds 1 so it survives a crash
before the first periodic block, and **ship it in the release build**: an instrument that only
exists in a diagnostic build cannot be read by the one person who can answer the question.

Both of the following happened on B25, and both are the general failure rather than the specific one:

> 🔴 **A TRUE NEGATIVE FROM A MACHINE THAT WAS NEVER REPRODUCING THE BUG IS NOT EVIDENCE AGAINST THE
> BUG.** The census read `devices=1` locally and that was correctly taken as "the earlier inference
> was wrong" — but then over-read into "the causal link is unproven". `devices=1` is a true statement
> about *that machine*, and the entire premise was that the machine does not have the disease. Say
> what a negative is evidence *about*. The correction to make is to your **inference**, not
> necessarily to your **confidence in the defect**; keep those two separate.

> 🔴 **A LIVE-SET COUNTER CANNOT SEE CHURN, AND IT WILL LOOK LIKE A REFUTATION.** The decisive
> reporter log showed a resource count of `known=16` in the interval before the device storm and
> `known=16` in the one after — read straight, "no other device ever created one, theory dead".
> Wrong, and one function is why: the destroy handler **erases the map entry**, so a transient device
> that creates resources and dies takes every trace with it, and the periodic snapshot fired six
> seconds *after* the storm ended. `known` is the size of a live set; the hypothesis was about flow.
>
> **Before accepting any counter as a refutation, ask: what erases it, and when is it sampled
> relative to the event?** If anything erases it, or the sample lands outside the window, it can
> confirm a churn hypothesis but can never refute one. Gauges answer "how many now"; lifetime bugs
> are about "how many ever". Instrument flow with a `fetch_add` that nothing decrements, and never
> let a flat gauge outrank one.

### What finally confirmed it: TIMING, from one log, with no new build

Ask: **"what is the earliest moment in a session that the suspect pointer can be dereferenced at
all?"** If the answer is a specific gated event, and you log that event, then any crash log is a
localiser. On B25 the substitution ran only once a mip bias was non-zero, the bias became non-zero
only at the first successful capture, and that capture logged a line:

```
reporter (unfixed, crashed)             developer (fixed, healthy)
[41.940] samplers: mip LOD bias -> ...  [23.745] samplers: mip LOD bias -> ...
[41.941] TAA output #1 is a new target  [23.745] TAA output #1 is a new target
<END OF LOG — CRASH>                    [23.818] dlss: feature created   (+73 ms)
```

The log stopped **one millisecond after the only event that arms the only code path that touches the
pointer**, inside a window that is 73 ms wide and uneventful on a healthy machine.

> ⭐ **WHEN A MECHANISM HAS A HARD "NOT BEFORE" GATE, LOG THAT GATE.** It converts every future crash
> log into a free localiser — no reproduction, no new build, no debugger. Then state the argument
> explicitly: *this path can first execute only after event E; E is logged; the log ends at E+ε.*
> **And before it counts, enumerate what else is new in that same window** — here it also contained
> the first upscaler feature creation, and that alternative had to be excluded rather than ignored.

> ⚠ **Check the report's BUILD NUMBER before any of this.** The decisive report crashed on a build
> that had been fixed six hours earlier; everything in it described code that no longer existed —
> which was luck, since it was also the code still shipping. See **B16**.

### And the structural lesson underneath both B24 and B25

Both were chased as "our delivery is wrong" and neither was. They are the same mistake in two
places: **a design that assumes the host will do something it is merely in the habit of doing.**
B24 assumed one present ⇒ one resolve. B25 assumed one process ⇒ one device.

## §21. PORTING TO ANOTHER GAME ON "THE SAME ENGINE" — the seven silent classes, and why the same author's own code betrayed him

Two ports, same author, same codebase, same engine family (AnvilNext):

| | Origins → Odyssey | Odyssey → **Wildlands** |
|---|---|---|
| what changed | shader hashes, SRV slots shifted by one, cbuffer slots shifted by one, one cbuffer field layout | shader hashes, **every slot**, **the context the pass runs on**, **the motion-vector sign**, **the depth type AND ordering**, **the delivery format**, **what the velocity buffer even contains** |
| bugs that reached a run | one (a cbuffer offset carried across without re-deriving it) | **two, and neither was in the bytecode** — the CPU API that writes the constants (B31, cost run 1) and the jitter's SIGN (B32, cost runs 2–4). Every one of the six facts that *is* in the bytecode was caught offline before a line of code existed |

**"Same engine" is a claim about lineage, not about layout.** Two titles a studio ships two years
apart on the same branded engine can differ in every one of the facts an upscaler integration
depends on. The Origins→Odyssey port made "it is the same engine, so this transfers" a reasonable
heuristic; the Odyssey→Wildlands port is the counter-example, and it is the one to remember.

### The seven classes, ordered by how quietly they fail

Every one of these is a fact the *previous* game established. Six produce no error of any kind.

**Classes 1–5 are in the replaced pass's disassembly and cost nothing to close. Classes 6 and 7 are
not in any bytecode, and on the Wildlands port they cost one test run each.** Knowing where the
disassembly stops is as valuable as reading it.

| # | class | how it fails | catalog |
|---|---|---|---|
| 1 | **Which CONTEXT the replaced pass runs on** | loud, and misattributed. Deferred→immediate breaks every piece of state whose lifetime is written in terms of a deferred-context event: latches, ready flags, identity chains, ownership. The picture freezes on frame one while the HUD keeps moving, and it reads as a delivery bug | **B30** |
| 2 | **The DELIVERY FORMAT** | totally silent. `CopyResource` across mismatched formats is a no-op. Perfect counters, nothing on screen | **B26** |
| 3 | **The MOTION-VECTOR CONVENTION** | silent, and looks like every other motion bug. Does the game's TAA fetch history at `uv - mv` or `uv + mv`? One needs a negated scale and the other must not have one. Nothing distinguishes a sign error from a scale error by eye — both smear | B3 |
| 4 | **What the VELOCITY BUFFER CONTAINS** | silent, and the worst of the five, because it is invisible from a trace. It may cover movers only | **B28** |
| 5 | **The DEPTH: type, ordering and whether it is TYPELESS** | silent or fatal. A linearised view-space `R32_FLOAT` and a reversed-Z depth-stencil buffer are the same shape in a trace and want opposite `DepthInverted` flags; a typeless one cannot be handed over at all | **B29** |
| 6 | 🔴 **Which CPU-SIDE API writes the pass's constants** | totally silent, and it looks like *success*. A `Map`/`Unmap` shadow never fires against a `DEFAULT` buffer filled with `UpdateSubresource`, so the jitter stays at `(0,0)` — which makes DLSS average a stack of offset frames instead of reconstructing from them. Stable, pleasant, and a blur where the point was detail. **Not a property of any shader:** disassembly settles what the GPU reads, never how the CPU put it there. The space is closed to three routes — watch all three | **B31** |
| 7 | 🔴 **The UPSCALER'S OWN CONVENTIONS, and the fact that they are LINKED** | silent, and it hides behind a symmetric pattern. NVIDIA require the jitter to *"use the same co-ordinate and direction system as motion vectors"* (guide §3.7.3.4), so an engine whose screen-space direction is flipped needs **both** flipped. Flip the motion vectors alone — the half you notice, because it smears — and the jitter is left inverted: a fine wobble in motion, nothing when still, no counter that can name it | **B32** |

Add to that anything else whose only evidence was "the last game did it this way": the draw *kind*
(a plain `Draw` reaches a ReShade add-on through `draw`, a `DrawInstancedIndirect` **only** through
`draw_or_dispatch_indirect` — subscribe to the wrong one and the frame's most important draw is
invisible, which reads exactly like a wrong hash), how many render targets the pass writes, and how
many times per frame a shared helper shader runs.

### The procedure that costs nothing and closes all of it

> **PORT THE METHOD THAT PRODUCED THE CONSTANT, NOT THE CONSTANT.**

Concretely, before writing any game-specific code:

1. **Get the replaced pass's disassembly and read it end to end.** Not the parts you think you need
   — the whole thing. Everything in the table above is in there, in about forty instructions, and
   nothing else can tell you any of it. §21a is about how cheap this can be.
2. **Re-derive every number.** Slots, cbuffer float offsets, the jitter's units and sign, the
   motion-vector convention, the depth threshold constants. Write each one down with the
   instruction it came from, in a comment beside it.
3. **Diff the two games' facts explicitly**, in a table, in the docs. The table *is* the port's
   review: an entry you cannot fill in is an assumption you have not checked.
4. **Audit every gate and every latch for the events that release them.** Class 1 is the one that
   compiles, links and runs, and it does not survive a context change.
5. **Grep your own new code for objects created and never bound.** A constant buffer that is
   allocated, filled and never passed to a `Set*` call leaves that slot holding whatever the game
   left there — so the setting it carries reads a plausible-looking arbitrary float and flips frame
   to frame. This is B23's shape (a stub with zero call sites) wearing new clothes, and it is a
   two-minute grep.

### §21a. Look for the game's shader container before paying for a dump run

Getting to disassembly normally costs a build and a user test run: match the shader by hash at
pipeline creation, write its bytecode to disk, have someone launch the game and reach the pass.

**Check first whether the game just hands it to you.** Ghost Recon Wildlands ships its entire shader
set — 1932 blobs — as **plain, uncompressed DXBC** inside `shadercontainer_engine_win64_f.dll` in
the game folder, and the CRC-32 of each blob is exactly the identity a ReShade add-on computes over
the same buffer (`utils/crc32_hash.hpp`, polynomial `0xEDB88320`, i.e. zlib's `crc32`). So:

1. one trace names the pass;
2. scan the container for `DXBC`, read the total size at byte +24 of each header, CRC-32 the exact
   blob, match;
3. `fxc /nologo /dumpbin <blob>.cso /Fc <blob>.asm`.

**That closed the whole of Phase 0 offline, in about a second, before a line of game-specific code
existed** — including two facts (B28, B29) that no trace could have shown and that would each have
cost at least one run to find by symptom.

The exact-size step is what makes it work: a byte too many or too few and every hash is wrong, with
nothing to say so. `tools/extract-shaders.py` in the Wildlands project is ~120 lines and portable.

Worth trying wherever shaders are not in an encrypted archive: a loose `.cso` folder, a container
DLL, a plainly-packed `.pak`. It costs ten minutes to find out and it can save the entire recon
phase.

### §21b. Delete what the new game cannot have, do not default it off

A control whose defect cannot occur on the new game is not a harmless inheritance. Wildlands has no
rotating output pair (the evaluate is inline, into the targets the draw had bound), so the AC
family's cutscene-flicker escape hatch has nothing to fix — and its other route would have rebound
the source of a full-screen copy that the engine *also* uses for the final blit of the finished,
UI-composited image into the swapchain. Left in and defaulted off, that is a live landmine with a
plausible-sounding name, one ini edit away from replacing the whole picture, HUD and all.

Removing it is the smaller diff *and* the safer one. Say in the docs which mods still carry the key
and why, so the next reader does not restore it as an omission.

---

## §22. PRINT THE MEASUREMENT NEXT TO THE VERDICT — a probe's verdict is a hypothesis, only its number is evidence

A probe was built to test one relationship and printed **`NO MATCH` in 184 of 185 intervals**. The
relationship it tested did not exist. The relationship that *did* was sitting in the same log line,
because the line printed the numbers as well as the conclusion:

```
jitter prevBias: -0.250 / -0.250 px vs jitter delta -0.500 / -0.500 px   <-- NO MATCH: ...
```

Exactly half. For a two-phase jitter that is the current frame's value, not a delta — and the same
field read `-0.250 px` at **two different render resolutions**, which proved the underlying quantity
scaled with the render size and was therefore the jitter expressed in UV. A whole hypothesis (that
the engine's velocity buffer carried an uncancelled jitter term, which would have been a real and
expensive bug) died in one reading, from a probe whose stated conclusion was wrong every single time
it fired.

> ### 🔴 **Had that line printed only `NO MATCH`, it would have sent the next session hunting a
> motion-vector bug that does not exist — with a confident-sounding sentence to justify it.**

**The rule.** Every derived verdict in a log must carry the raw numbers it was derived from.

- The **verdict** encodes what you believed when you wrote the probe. It is the most likely part to
  be wrong, because it is the part you reasoned your way to.
- The **numbers** are what you actually measured. They stay true when your reasoning does not.
- A verdict that is wrong *in the same way every time* reads as a confirmed defect, which is worse
  than no probe at all. It is §17's "a diagnostic that can report a value it never measured" one
  level up: a diagnostic that reports a *conclusion* it cannot support.

**Corollary — retarget the probe, do not delete it.** Once the real relationship is known, point the
same probe at *that* and let it report normal operation as normal. A field that has stopped tracking
what it should is exactly how a future game patch announces that a cbuffer layout moved.

**Corollary — print both sides of any transform.** If the code negates, scales or remaps a value
between reading it and using it, log **both** the value as read and the value as sent, on the same
line. In normal operation they differ, and conflating them is precisely how a sign bug survives a
log review (B32).

---

## §23. A SWEEP NEEDS DWELL TIME PROPORTIONAL TO WHAT IT MEASURES — a flat result from a fast sweep is a measurement of the transient

§5 and the reflex skill both say to settle binary questions with live controls, and that is right:
five positions in a dropdown answered in one session what four builds would have cost. **But a live
control has a settling time, and if you sweep faster than that you measure the settling, not the
setting.**

**The incident.** A five-position jitter-convention control, swept 40 times in about three minutes —
seconds per position. Every position looked identical. That flatness was written up as a finding:
*"the sign does not measurably matter, because the pattern gives the network almost nothing to work
with"*, and it propagated into three documents as an argument that a real defect was not worth
chasing. The next run held each position for **two to three minutes** and separated them
immediately: one convention wobbled visibly in motion, the other was stable. **The defect was real,
and B32 is it.**

**Why the fast sweep could not have worked.** Changing the control resets the upscaler's history *by
design* — it has to, or the frames already accumulated under the old convention contaminate the
judgement. So the seconds immediately after every switch are a temporal accumulator refilling from
nothing. That is the same picture for every setting, which is exactly why they all looked the same.

> ### 🔴 **Before sweeping a control, ask what its time constant is, and dwell for several multiples
> of it. For anything that resets a temporal accumulator that is tens of frames minimum, and in
> practice a minute or two of real play.**

**And say the quiet part in the run instructions.** A tester cycling a dropdown will naturally move
at the speed of the dropdown. Write "give each one at least a minute of normal play, and compare
only two at a time" into the test package, and log the dwell time so the analysis can check it:
`grep` the transform-change timestamps, difference them, and print seconds-per-setting before
quoting any comparison. Run 4's log showed 180 s, 172 s and 91 s on the three settings that mattered
against 2.3 s on the two that were dismissed — which is *itself* the evidence that the dismissal was
worthless.

### §23a. A diagnostic's SAMPLING PERIOD is part of the diagnostic

The same failure in its other form, and it has now happened on two separate projects in this family:

| project | report interval | signal period | what it looked like |
|---|---|---|---|
| Assassin's Creed Origins | every **600** frames | 8-phase jitter | frozen — 600 is a multiple of 8, so it sampled the same phase every time |
| Ghost Recon Wildlands | every **120** frames | 2-phase jitter | a clean 2-phase diagonal — which happened to be right, but a 4-phase rotated grid would have produced byte-identical output |

**The lesson recurred despite being recorded on the first project**, because the numbers differ
(600-vs-8, 120-vs-2) even though the failure is identical. That is what makes it worth a rule rather
than an anecdote:

> **Sampling a periodic signal at a commensurate rate reports a stable value it has no right to, and
> it is indistinguishable from a signal that is genuinely constant.** Any per-interval summary of a
> value that *cycles* must instead log **N consecutive frames** — a ring buffer of the last 16–24,
> dumped once per interval, costs one relaxed store per frame and cannot alias.

Log intervals are almost always round numbers (120, 600), and jitter phase counts are almost always
powers of two or small integers (2, 8, 16, 32). **They will be commensurate by default.** Assume the
collision rather than checking for it.

---

## §24. WHEN THE HANG IS UNREACHABLE, MAKE THE PROCESS DUMP ITSELF — and four ways an instrument lied on the way (2026-08-26)

The freeze protocol — *"if it hangs, LEAVE IT FROZEN and report; a live hang dump is
diagnosis-grade, a killed process is nothing"* — assumes you can reach a desktop. **On a
black-screen exclusive-fullscreen hang you cannot.** On one project the tester force-killed twice
and once had to **sign out of Windows**, losing the only diagnosis-grade artefact each time.

### The fix is ~60 lines and it changed the investigation completely

A watchdog thread already existed to notice *"swapchain created, never presented"*. Give it a
`MiniDumpWriteDump` call:

- **Resolve `dbghelp` at the moment of use, never import it.** A static import puts it on the
  loader's critical path, and a presentation shim loads before almost everything else.
- **Thread stacks only** — `MiniDumpNormal | WithThreadInfo | WithHandleData`. Full memory was ~2 GB
  and answers nothing extra; the useful dumps were **1.2 MB** and written in under a second.
- **Name the file with a timestamp and the swapchain generation**, beside the exe.
- **Log every failure path by name** (`dbghelp would not load`, `MiniDumpWriteDump FAILED (err N)`) —
  a dump that silently did not happen is indistinguishable from a hang that did not fire.

⭐ **Pair it with an arm-before-launch watcher script** on the tester's desktop: poll for a *new*
dump file, wait a few seconds for it to finish writing, then `taskkill /F /IM game.exe`. The hang
then resolves itself with the artefact preserved, and the tester never touches a wedged desktop.
This turned "sign out of Windows and lose everything" into four clean dumps in one evening.

### ⭐ 24a. WHEN TWO LOADED MODULES SHARE A BASE NAME, A TOOL THAT PRINTS BASE NAMES IS NOT AN INSTRUMENT

A process running DXVK has **two modules called `d3d11.dll`** — DXVK's in the game folder and
Microsoft's in `System32` — and often two called `dxgi.dll`. Both are genuinely loaded.

A thread-stack survey that printed leaf names produced this, and it was reported as confirmation of
a specific mechanism:

```
chain d3d11.dll < dxgi.dll < NvCamera64.dll < nvwgf2umx.dll < d3d11.dll < nvoglv64.dll
```

**It says nothing.** Neither `d3d11.dll` is identified, neither `dxgi.dll` is, and the story built
on it survived a whole turn before the module list — which carries **full paths** — showed both
copies resident. Tag every module by its **path** (`[GAME]` / `[SYS]` / `[NVDRV]` / `[RTSS]`) and the
same dump answers cleanly: overlay on 0 threads, RTSS on 0 threads, our own code on 0 threads.

This is §22 again — the verdict was mine, the measurement was ambiguous — with a new trigger to
watch for: **any process that proxies a system DLL by name.** That is every DXVK, ReShade, or
`version.dll`/`winmm.dll` stack, i.e. all of them.

⚠ A return-address **scan** also cannot show call **direction**, and can surface spurious frames. One
such frame (`NvCamera64.dll`, the NVIDIA overlay) was promoted to prime suspect and the tester was
told to disable their overlay. It was on **zero** blocked stacks.

### ⭐ 24b. A REPORT BUDGET SPENT BY STARTUP NOISE IS A REPORT YOU DO NOT HAVE

A crash reporter capped writes at 20 so a faulting loop could not spin in `CreateFile`. Reasonable —
until the game's anti-tamper layer threw **10 694 first-chance exceptions, 8 086 of them hard, in the
first 78 ms**. The budget was gone before the first frame, so the report on disk was stamped at
process start and could never be rewritten. A real fault later would have entered the ring and
**never reached disk**, and `DLL_PROCESS_DETACH` cannot save you from a force-kill.

**Re-arm the budget once the process is actually doing its job** (first present / first frame). And
note the second lesson, which cost a turn on its own:

> ⭐ **A number printed by an instrument that stopped counting is not a measurement.** That same
> report said *"42 first-chance, 20 hard"* — the count **at the moment the 20th write exhausted the
> budget**, not the session total. It under-reported by **250×** and read as a precise figure.

### ⭐ 24c. AN A/B MUST NEVER BE ABLE TO EAT ITS OWN CONTROL

Logs opened `CREATE_ALWAYS` — deliberately, so "is this line from the build I just deployed?" always
has an answer. Then the tester ran the good arm, ran a second arm immediately after, and **the second
launch truncated the first arm's log.** The arm that *worked* left no record.

Rename the previous log to `.prev` before truncating. One generation, nothing accumulates, and the
control survives.

### ⭐ 24d. STRIPPING AN EXTENSION'S NAME IS NOT STRIPPING THE EXTENSION

`dxvk-vulkan.md` §9 names this hazard; here is the worked example. A shim removed three extension
names from `VkDeviceCreateInfo` and the run was read as a negative result. Its **own** warnings, in
the same log, said otherwise:

```
*** vkCreateDevice: the STRIPPED extensions' feature structs are still chained ***
*** vkCreateSwapchainKHR pNext carries a structure from an extension FG mode STRIPPED ***
```

Names gone, `VkPhysicalDevice*FeaturesKHR` still chained with their bits set, and
`VkSwapchainPresentModesCreateInfoEXT` still chained into every swapchain create. **The run measured
nothing.** Three sites need three different treatments:

| site | treatment | why |
|---|---|---|
| `vkCreateDevice` | **neutralise** the feature `VkBool32`, leave the struct linked | the caller reads its own feature block back after the call; unlinking hands it a device whose features it cannot find |
| `vkCreateSwapchainKHR` | **unlink** | carries a present-mode array the driver acts on |
| `vkQueuePresentKHR` | **unlink** | carries a present fence and a present ID |

Log what each site actually did (`cleared N feature bit(s)`, `removed N struct(s)`) so the *next*
run can be checked for a fully armed lever **before** its result is read at all.

### ⭐ 24e. A DEFAULT THAT NAMES THE VERSION YOU NO LONGER SHIP IS A STALE INHERITED CONSTANT

`-DxvkVersion` defaulted to `3.0.2` in three build scripts. The project had moved back to `2.5.3`
months earlier because 3.0.2 access-violates on every NGX evaluate. A routine deploy silently
installed the broken version and **only the post-deploy verification block caught it**.

§21 lists seven classes of inherited constant that go wrong on a new title, all of them in `src/`.
**Build scripts hold them too, and a parameter default is the easiest one to miss** — it looks like
configuration, not like a decision. Grep your build scripts' defaults whenever you change what you
ship, and keep the verification block that reads the *deployed* binary: it is the only thing that
catches this.

---

## §25. THREE RULES ABOUT CONSTANTS AND DERIVED VALUES — each one cost a build or a run

All three came out of one arc (`bug-catalog.md` B34 and the FG sibling's F41), and all three are
about the same underlying mistake: **comparing or bounding the wrong quantity.**

### 25.1 🔴 A SCALE-FREE CONSTANT CANNOT BOUND A QUANTITY THAT CARRIES UNITS

A guard was written against a perspective divide as `abs(prev_w) < 1e-5`. It rejected **exactly
0.0000% of every window, across three sessions**, while the defect it was written for was still
producing motion vectors of **122,139,932 pixels**.

`prev_w` is a clip-space w, which for a standard projection **is the previous frame's view depth in
world units** — and the game's world coordinates are large. Reproducing the observed pole needs
`prev_x / prev_w ≈ 1e5`; with `prev_x ≈ 1e3` that is `prev_w ≈ 1e-2`, a **thousand times** above the
epsilon. The number `1e-5` was chosen because it "looks small", which is not a property of anything.

> **Guard with the test that has physical meaning, not with a small number.** Below the near plane
> the point was at or behind the previous camera and there IS no previous position — that is the
> real predicate, and it needs no tuning. Where no near-plane constant is available, `w <= 0` is
> still exact and still constant-free.

⚠ **And read the guard you already have before writing a new one.** A sibling project's shader
carried `if (abs(pw) < 1e-8)` under a comment reading *"a zero or negative w is behind the previous
camera"* — the comment describes the right predicate and the code does not implement it: `abs()`
lets **every negative w through**. A guard whose comment and test disagree is worse than none,
because it stops anyone looking.

### 25.2 🔴 TEST THE INPUTS, NOT THE QUANTITY DERIVED FROM THEM

A scene-cut detector compares the TAA cbuffer's `MaxViewDepthParams` — four raw constants — rather
than the far-depth threshold `(f28 - f29) / (f30 - f31)` the shader actually branches on.

The derived threshold read **1200.19 on both sides of a loading screen**. `f29` and `f31` both moved
and the ratio landed back on the same number. **Comparing the derived value — the obvious choice,
and the one the program itself cares about — would have made the loading screen invisible.**

> **A function of several variables can be unchanged while every variable in it moves.** The derived
> value is what the *program* cares about; the inputs are what the *state* is. When detecting a
> change of state, compare the state.

### 25.3 PROVE WHICH CONSTANTS ARE USABLE WITH A TALLY, NOT AN ARGUMENT

Before trusting any "this constant identifies X" claim, ship a per-field **"changed materially this
frame" counter** over the whole buffer and read one session. On a 32-float TAA cbuffer:

| fields | over four 600-frame windows | verdict |
|---|---|---|
| two | **598–600 of 600** | per-frame values |
| four | 17 / 26 / 24 / **207** — the 207 window is the high-camera-motion one | **motion-correlated**, would fire constantly |
| two | never change | no signal at all |
| **two** | **2, 2, 0, 2** — 2 per transition, 0 in the window with none | the only clean pair |

A "any field changed" detector would have fired on nearly every frame; the correct one uses two
fields out of thirty-two. **The tally costs a few atomics and settles in one session what an
argument cannot settle at all** — and it is the thing that makes the same fix portable to the next
game, where the indices will be different (§21).

---

## §26. THE EDGE SMEAR, RECONSIDERED — every attempt so far edited an INPUT. The output is the surface nothing can render inert.

> 🔴 **BUILT, RUN, AND THE PREMISE FAILED — 2026-09-04.** The half of this section that is still
> true: *the output is a surface no preset can render inert*, and everything below about how to
> instrument it worked exactly as described. The half that is dead: **the starved set is not where
> the artifact is**, so a repair keyed on it repairs the wrong pixels. Measured — 96–99% blend
> strength over up to 17.8% of the frame, **no improvement**, plus a seam where the repaired region
> ended. See §16's correction block for the numbers and §27 for why the confirmation step below was
> not the confirmation it looked like.
>
> **Keep reading this section for the technique, not for the target.** Owning the output is still
> the right instinct; "starved" was the wrong set to spend it on.

§16 is a complete record of a closed route, and re-reading it that way is what suggests the opening.
Every lever tried was an **NGX input**: the bias mask, the particle mask, the motion vectors. Each
depends on the network choosing to consume it, and the transformer presets (J, K) consume none of
them — which is why the results read as nulls no matter how well instrumented.

> **When an artifact survives every input, stop editing inputs.** The upscaler's *output* is a
> texture you own, at display resolution, and no preset can decide to ignore an edit you make to it.

### The shape of it

Most integrations already run a post-DLSS pass (an RCAS sharpen with a scratch target and copy-back
is the common one), so the plumbing usually exists. Extend it, or add a second dispatch beside it:

1. **Compute the starved set per pixel**, using §16's own test — reproject by the pixel's own motion
   vector and ask whether the previous position left the frame. That set scales with pan speed and
   is empty when the camera is still, so the pass costs nothing when nothing is wrong. Dilate it by
   a margin to catch history that landed *just* inside the border, which is edge-contaminated and no
   better than absent.
2. **In that set, blend the upscaler's output toward a spatial-only upscale of the current frame** —
   the game's own render-res colour, which the integration already holds. There is no history to
   lose there, so a plain Catmull-Rom of the current frame is strictly more truthful than a
   reprojection of content that was never sampled.
3. **Ramp the blend**, and note that here a ramp is *correct*. §16 warns that ramping a **motion**
   field is a shear, because a spatial gradient in a motion field has physical meaning. A ramp in a
   **colour blend** has none — it is just a cross-fade. *A rule that is right for one input is not
   automatically right for another*, and that cuts both ways.

**Expected result: aliasing instead of smearing.** That is a trade, not a cure, and it is the same
trade the mask was going to make — except this one cannot be declined by the network.

### Price the two honest caveats before building it

- **The upscaler's internal history stays polluted.** You are overwriting the displayed pixels, not
  correcting what NGX accumulates, so the contamination still travels inward and emerges wherever
  your mask stops. The margin in step 1 is what covers that; if the wake is still visible, widen it
  and accept a wider aliased band rather than concluding the idea failed.
- **You are painting over the network's work**, so the band will differ in *texture* from its
  surroundings, not just in sharpness. Judge it while panning continuously — a still frame cannot
  show either the artifact or the repair.

### Build the visualiser first, and note it cannot fail silently here

Drive the blend to a flat colour and the starved set paints itself on screen. Unlike §16's motion-
vector X-ray — which was defeated by a clamp, because amplifying an already-out-of-bounds vector
lands on the same border texel — **there is nothing downstream of the output to clamp it.** The
instrument's output *is* the screen. Confirm the set looks like the artifact before trusting any
repair built on it.

---

## §27. A SET THAT OVERLAPS THE ARTIFACT IS NOT A SET THAT EXPLAINS IT — and the question that catches it before the build

Two rules, both paid for in the same four-build investigation (§16, §26), and both about the step
*between* having an instrument and believing what it says.

### §27a. Coincidence is not mechanism, and a moving camera manufactures coincidence

A visualiser painted the set of pixels with no history. It was run beside the artifact, the shapes
matched, and that was written up as **CONFIRMED**. It was not confirmation. During a pan, *everything
interesting happens at the leading edge* — the artifact, the starved set, the newly-disoccluded
geometry, the highest motion-vector magnitudes, the freshest LOD pops. A set anchored to that edge
overlaps the artifact whatever the artifact's cause, so the overlap carries **almost no information**.

The measurement that settled it was not a bigger picture; it was a **ratio**. Split the artifact
signal by membership in the set, and compare the set's share of the signal against its share of the
**area**:

- share of signal **above** share of area → the set is enriched for the artifact. Now you have
  something.
- share of signal **at or below** share of area → the overlap you saw was area, not mechanism.

On the case that produced this rule the answer was 1.1–6.7% of the signal in a set covering 8–11% of
the frame — the set was *depleted*, and three builds had been spent on it.

> **Before believing a set explains an artifact, find the case where the two would DISAGREE and go
> look at it.** If you cannot construct that case, you do not have a hypothesis, you have a
> correlation with the camera.

⭐ **The cheapest version of this test is often a control you already have.** Here it was a *preset
switch*: F and L see an identical starved set and do not show the artifact, which refutes the
hypothesis in one dropdown change and zero builds. When a suspected cause is a property of the SCENE
and the artifact is a property of some CONFIGURATION, the configuration axis is the falsifier — and
it is usually already in the settings panel.

### §27b. State what the metric reads if the hypothesis is FALSE, before the run

Both instruments in that investigation were confounded, and the same question would have caught both:

| instrument | what it was believed to measure | what it actually measured |
|---|---|---|
| the starved-set visualiser | where the artifact is | where the leading edge is |
| `\|output − bilinear(input)\|` heat map | temporal bleed | **detail reconstruction** — it came back a clean edge-detect, hot on all masonry and foliage, cold on flat sky |

The second is the more instructive: at 50% render scale the *legitimate* difference between an
upscaled output and a naive upsample of its input dwarfs any ghosting, so the picture was entirely
about the upscaler working correctly. The tell was numeric and took one glance — **the metric read
the same whether the camera was still or panning hard.** A motion artifact cannot be what a
motion-invariant number is measuring.

> Write the falsifying appearance into the instrument's own comment header *before* you build it:
> "if the hypothesis is wrong, this reads ___". An instrument with no such sentence is a picture
> generator, not a measurement.

**The fix for that particular confound generalises, and it is now a tool.** Compare at **matched
frequency**: box-filter the output back down to the input's resolution and diff *there*. At that
frequency the two images carry the same information by construction, so reconstruction contributes
nothing and only content disagreement survives — the low-frequency term is the invention, the
high-frequency remainder is the product. Implemented API-neutrally in the Luma Graphics Analyzer as
`Source/Core/utils/recon_export.hpp`, documented in `docs/UPSCALER-RECONSTRUCTION.md`, and it emits
§27a's ratio as well.

## §27. A DURATION MEASURED AROUND A CALL CANNOT NAME A LIMIT — build a frame BUDGET first (2026-09-04)

Eleven builds of a DLSS-on-D3D12 project were spent arguing over one number: a wall-clock timer
wrapped around the upscaler's evaluate, which read 1.1 ms in light scenes and 6.0 ms in heavy ones.

**Three completely different states produce that identical reading:** the GPU is the limit, the CPU
is the limit, or the two have stopped overlapping. A timer around one call cannot tell them apart,
and every optimisation aimed at it came back null because it was aimed at a symptom.

**What settles it is a budget — the frame decomposed into parts that must SUM to the frame:**

```
frame  =  cpu busy  +  blocked-in-upscaler  +  blocked-in-present
```

Measure the blocked terms directly (QPC around the call; `present` → `finish_present` for the frame
boundary) and derive `cpu busy` as the remainder. Then a null result tells you *which* term the
change moved. **Build this before optimising anything**, and never believe a single number that
scales with scene weight — scaling with scene weight is what a queue depth does.

### §27a. A block that RELOCATES without changing the frame was never the cost

The same project removed the mid-frame stall three separate ways — killing ~5,200 events/frame,
pipelining the wait, and finally deferring the *entire* cross-device path to after `Present` so the
mid-frame path measured **0.00 ms**. Frame time moved 13.87 → 13.36 ms, and `present-block` rose
**0.14 → 5.64 ms**. The wait had simply moved to the frame boundary.

> A wait is not work. Moving one changes where the thread sleeps, never how long the frame takes.
> **The discriminator is whether the frame changed — nothing else on the line is evidence.**

⚠ It also falsifies the tempting inverse reading: *"I removed the wait and the frame didn't move,
therefore the GPU is the limit."* On a flip-model swap chain the CPU may only run a bounded number
of frames ahead, so a removed wait REAPPEARS at the next throttle point. **A null result only
eliminates what the instrument could have seen** — and an instrument that watches the middle of the
frame is silent about its edge.

## §28. AN INSTRUMENT WHOSE OUTPUT IS FIXED BY CONSTRUCTION AGREES WITH ITSELF, NOT THE WORLD

To answer "is this frame GPU-bound?", that project bracketed a GPU timestamp span from the frame's
first command-list execution to its present, and printed it as a percentage of frame time.

**It read 100% of frame time in a scene the tester's own overlay showed at ~70% GPU load, and duly
printed `VERDICT: GPU-BOUND`.** The span is the frame *period*: presents pace it, so it returns
≈frame time at **any** utilisation. It could never have printed anything else.

> **Before trusting a reading that confirms your hypothesis, ask what reading would have falsified
> it.** If no possible input produces a different answer, the instrument is a mirror. Here the
> question "what would this print on an idle GPU?" costs ten seconds and kills the design.

⭐ **And when a tester's crude external measurement contradicts your precise internal one, the
tester is usually right** — they are sampling the real system, while you are sampling your own
assumptions compiled into a query. Reconcile before you report.

## §29. WHEN A PORT IS PROPOSED AS A PERFORMANCE FIX, ASK WHO CALLS SUBMIT

> 🔴 **CORRECTED 2026-10-07.** The rows below were measured with NVIDIA's on-screen DLSS indicator
> very likely on; with it off, native D3D11 NGX costs 0.06-0.10 ms (`bug-catalog.md` B11). Only the
> DXVK row is independent of it (its cost is DXVK's own CS-thread drain). Keep the question for
> ports; do not use the table as a price list.

"Move it to D3D12", "move it to Vulkan", "translate the whole game" — these are proposed as fixes
for CPU-bound upscaler stalls, and the catalogue's own B11 entry recommended one of them as a fact
for three sessions before it was measured.

**The question that prices any of them in one sentence: after the port, WHO calls submit, and on
WHICH THREAD?**

| stack | who submits | B11 paid? |
|---|---|---|
| native D3D11 | the game's render thread, synchronously | **yes** |
| native D3D11 + our own D3D12 device | still the render thread (our fence) | **yes — measured identical** |
| DXVK, safe protocol | the render thread drains DXVK's CS thread | **yes — `flush 5380` µs** |
| DXVK + async-submit bridge | **DXVK's own submit thread** | **no — 0.22–0.88 ms** |

Only the last row changes the answer, and what distinguishes it is not the API — it is that the
upscaler's work **joins a submission somebody else was already making**. If the port leaves the
render thread calling submit, it buys nothing, however modern the API.

## §30. A PATCH SCRIPT THAT EXITS BEFORE WRITING DISCARDS THE EDITS IT REPORTED "OK"

Mechanical, and it cost a full test cycle. A helper applied a list of edits to an in-memory buffer,
printed `ok:` per edit, and wrote the file *after* the loop. One edit's anchor failed, the helper
called `sys.exit(1)` — and the successful edits, already reported as applied, were never written.

The build then shipped a feature whose *state* existed (a flag set every frame) and whose *reader*
did not, so the instrument printed `0.00` for a whole run and could not distinguish "measured zero"
from "measured nothing".

**Two rules:** write the file per successful edit, or accumulate failures and write what succeeded;
and after any scripted edit, **grep the file for the thing you just added** rather than trusting
the script's own report. Related: §17 on diagnostics that fail silently, and F34's demand for a
positive liveness line — `samples=0` must never look like `samples=600` of zeroes.
