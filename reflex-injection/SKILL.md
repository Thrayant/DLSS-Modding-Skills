---
name: reflex-injection
description: Injecting NVIDIA Reflex low-latency mode into games that never shipped it, through NvAPI (NvAPI_D3D_SetSleepMode / NvAPI_D3D_Sleep) from a ReShade add-on, DLL proxy or overlay. Use when adding Reflex to a mod, when enabling Reflex COSTS frame rate instead of latency, when SetSleepMode returns -9 INCOMPATIBLE_STRUCT_VERSION, when deciding where in the frame the sleep belongs, when Reflex must coexist with RTSS / Special K / OptiScaler / the NVIDIA App, or when deciding whether Reflex is worth integrating at all. Measured and shipped on Assassin's Creed Origins (native D3D11).
---

# Reflex injection

Reflex is a small API and a large number of ways to get it subtly wrong. This skill is the record
of one integration that shipped, one bug that reached real users, and the measurements that closed
it — plus the parts of NVIDIA's and RTSS's published guidance that turned out to be load-bearing.

**Worked example:** `C:\Claude\dev\AC Origins DLSS` — `src/reflex.cpp` / `src/reflex.h`, a
ReShade add-on on native D3D11. Its `docs/ROADMAP.md` carries run 25, the run that produced every
number below.

**Scope: Reflex Super Resolution latency only.** Frame generation's latency story is different and
lives in `fsr3-fg-modding` (`references/inputs-hud-hdr.md` §4/§4b). DLSS itself is `dlss-modding`.

---

## The one thing to get right

> ### 🔴 **THE SLEEP GOES AT THE START OF A FRAME. From an injector that means AFTER Present.**
>
> Reflex's entire model is that `NvAPI_D3D_Sleep` marks the moment the game begins a frame — the
> driver holds you there, and you then sample input, simulate, render and present. Put the call
> immediately **before** `Present` and it lands at the **end** of a frame instead. The driver's
> pacing model is then out by one phase and it **idles through an extra slice of work every
> frame**.

Measured, Assassin's Creed Origins, DLSS preset L at DLAA 3440×1440, one spot, with the frame's own
shape held constant across all three readings (147 draws and ~1 222 buffer maps per frame — quote
that alongside any comparison or it is not a comparison):

| stance | frame | fps | **time inside `NvAPI_D3D_Sleep`** |
|---|---|---|---|
| Reflex off | 18.87 ms | ~53 | — |
| On, sleep **before** `Present` | **23.75 ms** | **42** | **18.47 ms** |
| On, sleep **after** `Present` | **19.21 ms** | **52** | **13.16 ms** |

**The cost is the sleep's own duration.** 5.31 ms more sleep for identical work — and the game's
CPU work per frame, from the same log, is **5.13 ms** (`23.75 frame − 18.47 sleep − 0.15 present`).
The over-sleep *is* one work phase. That arithmetic closing to within 0.2 ms is what turns this from
a plausible story into a diagnosis.

### The yardstick that makes it a bug rather than a trade-off

NVIDIA's Streamline integration checklist:

> *"Reflex does not significantly impact FPS (more than 4%) when Reflex is On (On + Boost is
> expected to have some FPS hit for lowest latency)."*

**Quote this number early.** Without it, "Reflex costs 21%" is arguable and gets filed as "well,
Reflex has a cost". With it, anything past ~4% is out of spec and worth a run.

---

## The three placements, and there are only three

An injector cannot reach the game's real frame start, so there are exactly three options. RTSS —
the tool that has injected Reflex into non-Reflex games at the largest scale — exposes precisely
these, which is good evidence the list is complete.

| | what it is | RTSS name | verdict |
|---|---|---|---|
| **0** | never call `Sleep`; **the driver places the wait inside `Present()` itself** | `ReflexSleep=0`, **their default** | Works. "Less efficient latency reduction." **Cannot conflict with anything.** |
| **1** | call it immediately **before** `Present` | `ReflexSleep=1` | ✗ The bug above. Legal, and wrong for any engine whose CPU work follows Present — i.e. most |
| **2** | call it immediately **after** `Present` returns | `ReflexSleep=2` | ✅ **Ship this.** Closest reachable point to a real frame start |

**Ship 2 as the default and keep 0 as a documented escape hatch**, because 0 is the only
configuration that cannot double-sleep against another tool. Never hard-code the choice.

### Two published rules that shape everything

1. **`NvAPI_D3D_Sleep` must be called strictly ONCE PER FRAME.** Injecting a second one — into a
   game that already calls it, or alongside another injector — degrades performance.
2. **`SetSleepMode` alone is what enables Reflex.** The `Sleep` call only moves *where* the wait
   happens. This is why placement 0 works at all, and why "we call SetSleepMode but not Sleep" is a
   coherent shipping configuration rather than a half-integration.

---

## Bug catalog

### R1 — 🔴 The sleep is at the wrong end of the frame

Covered above. Symptom: enabling Reflex costs frame rate, **and the loss scales with how GPU-bound
you are** — near-nothing when CPU-bound, large when the GPU is the limit. Diagnosis: log the time
spent inside `NvAPI_D3D_Sleep` and compare placements. Fix: sleep after Present.

### R2 — `NvBool` is 8 bits, and a layout mistake IS a version mistake

`NV_SET_SLEEP_MODE_PARAMS` is **44 bytes**. Assuming `NvBool` is a 32-bit `BOOL` produces 52, and
because the `version` field is `sizeof(struct) | (version << 16)`, every call then returns
**`-9` = `NVAPI_INCOMPATIBLE_STRUCT_VERSION`**. The driver rejecting it cleanly rather than reading
past your buffer is exactly what that field is for. `static_assert(sizeof(...) == 44)`.

### R3 — A failed call retried every frame floods the log

Record the attempt **before** checking the result. A failure that leaves `applied_mode` unchanged is
retried on the very next frame; one integration logged the same warning several hundred times a
session. A call that cannot succeed should be made once.

### R4 — 🔴 Blocking inside a ReShade `present` handler holds a device-wide D3D11 lock

ReShade invokes `addon_event::present` from `DXGISwapChain::on_present()` while holding
`unique_direct3d_device_lock`, which calls `ID3D11Multithread::SetMultithreadProtected(TRUE)` then
`Enter()` on the game's immediate context. **`addon_event::finish_present` fires after
`_orig->Present()` returns and holds nothing.**

Cheap handlers are free there. A Reflex sleep blocks for milliseconds *by design*.

> ⚠ **On the worked example this was MEASURED as a null** — see the methodology section. AnvilNext
> does no D3D11 work at all while the render thread is in `Present`, so the lock had nobody to
> block. **It is still a real hazard and still the wrong place to block**, and on an engine that
> records on worker threads across Present it would be a global stall. Do not put blocking work in
> a `present` handler; the fact that one engine got away with it is not a licence.

### R5 — `finish_present` fires for presents `present` skipped

ReShade skips its `present` event for `DXGI_PRESENT_TEST` and still emits `finish_present`
afterwards. That is not a frame boundary. Sleeping on it is a second sleep in the frame — R-rule 1
above, the documented degradation.

**Pair them.** Stamp something in your `present` handler and require it in `finish_present`:

```cpp
void on_present(...) { /* ... */ reflex::note_present_handler_exit(); }   // stamps QPC
void on_finish_present(...) {
    if (!reflex::note_finish_present())   // false when there was no matching present
        return;
    reflex::sleep(SleepSite::after_present);
}
```

### R6 — Faking latency markers

`NvAPI_D3D_SetLatencyMarker` (`0xD9984C05`) exists and it is tempting. **From an add-on you cannot
place `SIMULATION_START` or `INPUT_SAMPLE` honestly** — you can see `Present`, not the moment the
game samples input. Feeding the optimiser markers that really mean "some point near the frame
boundary" can make latency worse while looking like a feature.

Set **`bUseMarkersToOptimize = 0`** and place no markers. Reflex's core sleep works without them;
only the optimiser and the Latency Analyzer overlay need them.

### R7 — Clobbering another tool's frame cap through `minimumIntervalUs`

`minimumIntervalUs` in `NV_SET_SLEEP_MODE_PARAMS` **is a frame limiter** — it is how RTSS's
"NVIDIA Reflex" limiting mode caps frame rate. Set it to `0` unless you genuinely mean to cap, and
be aware that calling `SetSleepMode` at all can overwrite a cap another tool set. If a user reports
their limiter stopped working after installing your mod, this is why.

### R8 — Holding the device as a raw pointer with no teardown

NvAPI wants the `ID3D11Device`, and `AddRef`ing it would keep the game's device alive past its own
teardown — so hold it raw, and then you **must** clear it on `destroy_device` or every later call
runs on a dead pointer. Grep your own teardown functions for zero call sites: a purpose-written
`shutdown()` that nobody calls is a recurring shape.

On ReShade specifically: `device->get_native()` returns the **real** `ID3D11Device`, not ReShade's
wrapper (`api_object_impl::get_native()` returns `_orig`). That is what NvAPI needs. Verified.

### R9 — Another injector is already driving Reflex

RTSS, Special K, OptiScaler, fakenvapi and the NVIDIA App overlay can all touch Reflex. Two Sleep
calls per frame is the documented degradation, and you cannot see another module's calls — but you
can see the two things that make them likely, both for free at startup:

- **Detour detection.** Read the first 8 bytes of the resolved `NvAPI_D3D_Sleep` and
  `SetSleepMode`. `E9`/`E8` (jmp/call rel32), `FF 25` (jmp [rip+disp32]), `48 B8` (mov rax, imm64),
  `68` (push/ret) are hooks. **`33 D2 E9 …` is NOT** — that is `xor edx,edx; jmp`, a legitimate
  compiler tail-call thunk, and NVIDIA's real `NvAPI_D3D_Sleep` looks exactly like that. Log the
  raw bytes next to your verdict so a false positive is visible.
- **Module scan.** `GetModuleHandleW` on a short watch list (`RTSSHooks64.dll`, `SpecialK64.dll`,
  `OptiScaler.asi`, `fakenvapi.dll`, `NvCamera64.dll`, `GameOverlayRenderer64.dll`). Log
  *"none of the ones we watch for"* when there are none — a probe that prints nothing when it found
  nothing is indistinguishable from a probe that never ran.

Also confirm the resolved pointers live in `nvapi64.dll` and not in some shim.

### R10 — The latency ring comes back empty and the report says nothing

`NvAPI_D3D_GetLatency` fills up to 64 frame reports and any of them may be all-zero. Filtering them
out is correct; guarding the whole log line on `frames != 0` is not — one session printed the
latency line **zero times** and left "the driver gave us nothing" indistinguishable from "the report
never ran". Always print, naming which happened: entry point missing / not on a device / call failed
/ zero usable reports.

⚠ Open on this stack: the ring returned usable reports in one session and none in a later one on the
same machine, markers absent in both. Cause unknown. It is a readout, not a mechanism — do not block
on it, but do not trust it as your only instrument either.

**Third data point, 2026-08 (Ghost Recon Wildlands, native D3D11, RTX 3090, RTSS and NvCamera64
loaded):** `reflex latency: unavailable - the driver filled none of its 64 frame reports`, every
interval of every session, with Reflex both off and on. Entry points resolved cleanly from
`nvapi64.dll` and `SetSleepMode` succeeded. **So an empty ring is now the common case rather than the
exception on this class of stack, and the guidance stands: report it by name, never gate the log line
on it, and never make it the instrument a decision rests on.** What it does confirm is R10's original
point — the line printed *every* interval, which is the only reason "the driver gave us nothing" is
distinguishable from "the report never ran".

### ⭐ The sleep duration is a FREE CPU-SLACK METER — use it on questions that are not about Reflex

Added 2026-08-21. Once Reflex is integrated at placement 2 with `sleep calls 1.00/frame`, **the mean
time inside `NvAPI_D3D_Sleep` is how much the driver had to idle to stop the CPU running ahead of
the GPU.** That is a direct read of CPU headroom, and it costs a log line you already have.

It answers, before you spend a run on it: **can a CPU-side change possibly show up here?**

On Ghost Recon Wildlands the sleep read **1.87–1.97 ms a frame in both arms** of an A/B that added
4 424 ReShade event dispatches per frame (~470 000 a second). The scene was GPU-bound with the CPU
roughly a fifth idle, so those events landed in slack and never reached the frame time — and the
frame-time comparison could not have shown the effect whichever way it came out.

- **Sleep ≈ 0** ⇒ the CPU is the limit. CPU-side work costs frame rate and is worth optimising, and
  Reflex itself has real work to do.
- **Sleep large and stable** ⇒ the GPU is the limit. A CPU-side saving is invisible *at this scene*,
  which is a statement about the test, not about the change. Say so rather than reporting a null.
- **Sleep shrinking between arms** is the first place a CPU cost shows, before frame time moves —
  but it is also noisy, so treat it as a hint and quote its spread.

⚠ Two conditions or the number means nothing: `sleep calls 1.00/frame` (double-sleeping poisons it)
and no frame cap (`minimumIntervalUs = 0`), because a cap makes the driver idle for a reason that
has nothing to do with headroom.

### R11 — Reflex has nothing to reclaim, and you shipped it anyway

Reflex drains the render queue. If nothing is queued, it has no work. **Measure the pipeline depth
before building or debugging any frame-start sleep**, because it decides whether there is anything
to win:

> Stamp QPC on the game thread when it hands off the frame's render work, subtract it on the present
> thread when that frame presents. That is the frame's **age at present**. **Report it in frames as
> well as milliseconds — ~1 frame means the queue is already shallow and a frame-start sleep can
> only cost frame rate.**

That measurement closed the entire Reflex/Anti-Lag/LatencyFleX line of work on a sibling project for
the cost of one log line rather than one build (`fsr3-fg-modding`, `inputs-hud-hdr.md` §4b: `0.91
frames`).

**On a D3D11 + NGX stack it will be shallow.** NGX's D3D11 evaluate rendezvouses with the GPU every
frame — that is what costs ~40% of the frame rate in CPU-bound scenes, and it is *also* what keeps
the queue drained. **The tax is already buying the benefit; Reflex arrives to find its work done.**
Measured on ACO: total latency ≈ GPU busy time, **27–41 µs of CPU-side latency**, and Off / On /
On+Boost within ~300 µs of one another.

> 🔴 **CORRECTED 2026-10-07: that rendezvous was NVIDIA's on-screen DLSS indicator**
> (`ShowDlssIndicator`, `dlss-modding` B11). With it off, the native D3D11 evaluate costs 0.06-0.10
> ms and does not drain the queue, so the 27-41 µs reading (indicator very likely on) says nothing
> about a normal player's machine. **Re-measure the pipeline depth with the indicator off before
> concluding Reflex has nothing to do on a D3D11 + NGX stack.** The method above still stands.

**Ship it anyway, default Off, and say so honestly** on the mod page — on a machine or scene where
the balance differs it will do its job. What it must not do is claim a benefit the game cannot show,
or cost frame rate.

---

## What to instrument, before the first run

Every one of these earned its place in run 25. Keep them behind a verbose log level.

| line | kills |
|---|---|
| **`sleep calls/frame`** — must read **1.00** | double-sleeping. If it is not 1.00, nothing else in the log matters |
| **time inside `NvAPI_D3D_Sleep`**, mean *and* worst | R1. This is the number that names the bug |
| **events during the sleep** — how many of the game's own draw/map events arrive while blocked, against the per-frame total | R4. Separates "the sleep is long" from "the sleep is holding the engine" |
| **present window** — your `present` handler's exit to `finish_present` | where a *driver*-placed wait lands, so placement 0 is measured not assumed |
| frame time, and your upscaler's own evaluate time | catches Reflex lengthening the evaluate instead (frames-in-flight capped at 1 → less queued work to wait behind) |
| the driver's latency ring, **broken out by stage** | corroboration only; see R10 |
| entry-point prologues + loaded-module scan, once at startup | R9, and it is the only thing that answers "which overlays were running" for a bug report from someone else's machine |

**Log the placement on every change and in the periodic block.** A log that does not say which
configuration produced its numbers cannot be read afterwards.

---

## Methodology, and the lesson that cost the least and mattered most

> ### ⭐ A fix that works does not confirm the reason you gave for trying it
>
> Run 25's build was written to prove a specific theory: that the cost came from blocking inside
> ReShade's `ID3D11Multithread` lock (R4). Moving the sleep fixed the frame rate. **The theory was
> false** — the `events during sleep` counter read **0/frame at both placements**, against ~2 593
> events a frame outside the sleep.
>
> **The A/B could never have separated them.** The placement that avoids the lock is also the
> placement that fixes the pacing, so "it got faster" was consistent with both stories. Without a
> counter aimed at the *mechanism* rather than the outcome, the right fix would have shipped with a
> false explanation nailed to it, and the next session would have inherited it as fact.
>
> **When a proposed fix and its stated mechanism are confounded by construction, instrument the
> mechanism — before the run.** Then say plainly which theory died.

The rest of the doctrine is `dlss-modding/references/methodology.md` and transfers unchanged. Three
pieces of it that this bug exercised directly:

- **Settle binary questions with live controls.** Three placements in a dropdown, switchable
  in-game, answered in one session what would otherwise have been one build per guess.
- **Hold each stance for a full logging interval.** Several of run 25's intervals were unreadable
  because a control moved inside them. Only intervals with `sleep calls 1.00/frame` and no control
  change were quoted; **the confounded ones happened to be the ones that looked best.**
- **A probe must state its own result, including zero** (R10).

### Reading the numbers

Reflex's driver-side latency ring covers roughly the last 64 frames, so it **lags a live setting
change by about a second** while your own per-interval counters reset immediately. Do not compare
them across a switch.

---

## Shipping shape

- **Default Off**, with a truthful tooltip. Reflex is a latency feature; do not let a panel imply
  frame rate.
- **Placement is an ini key, not a panel control.** A control a player cannot evaluate does not
  belong in front of one; an escape hatch for a conflicting stack does belong in a text file.
- Document the escape hatch on the mod page: *"if Reflex costs you frame rate, set
  `ReflexSleepPlacement=0`"* — most likely alongside RTSS or Special K.
- **No NvAPI SDK needed.** Resolve everything through `nvapi_QueryInterface` out of the driver's own
  `nvapi64.dll`, declare the two structs yourself, null-check every entry point by name, and disable
  cleanly when one is missing. See `references/nvapi-reflex-abi.md`.

## File map

| File | Read it when |
|---|---|
| `references/nvapi-reflex-abi.md` | Writing the code. Interface IDs (verified against NVIDIA's own header), struct layouts, entry-point resolution, mode/teardown handling. |
