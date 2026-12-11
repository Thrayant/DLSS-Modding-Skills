---
name: reflex-injection
description: Injecting NVIDIA Reflex low-latency mode into games that never shipped it, through NvAPI (NvAPI_D3D_SetSleepMode / NvAPI_D3D_Sleep) from a ReShade add-on, DLL proxy or overlay. Use when adding Reflex to a mod, when enabling Reflex costs frame rate instead of latency, when SetSleepMode returns -9 (INCOMPATIBLE_STRUCT_VERSION), when deciding where in the frame the sleep belongs, when Reflex must coexist with RTSS, Special K, OptiScaler or the NVIDIA App, or when deciding whether Reflex is worth integrating at all. Measured and shipped on Assassin's Creed Origins (native D3D11).
---

# Reflex injection

Reflex is five NvAPI functions and two structs, and a small number of ways to get the pacing wrong.
Worked example: `C:\Claude\AC Origins DLSS\src\reflex.cpp` / `reflex.h` (ReShade add-on, native
D3D11); its `docs/ROADMAP.md` run 25 produced the numbers below. (2026-12-11: that repo was deleted from the PC; the
files are `src/reflex.*` in GitHub `Thrayant/ACOrigins-DLSS`, its ROADMAP in the native bundle of the private
`Thrayant/ACOrigins-DLSS-DXVK`; `dlss-modding` `references/game-anvilnext.md`.) Scope: Reflex for super-resolution
mods; frame generation's latency is in `fsr3-fg-modding` (`inputs-hud-hdr.md` §4) and
`dlss-fg-modding`. Note: the Luma ACO port ships without Reflex by Thrayant's choice.

## The rule that matters: sleep at the START of a frame — from an injector, AFTER Present

`NvAPI_D3D_Sleep` marks where the game begins a frame: the driver holds you there, then you sample
input, simulate, render, present. Placed immediately **before** `Present` it lands at the frame's
**end**, the driver's model is a phase off, and it idles through an extra slice of work every frame.

ACO, DLSS preset L at DLAA 3440x1440, frame shape held constant (147 draws, ~1 222 maps per frame):

| stance | frame | fps | time inside `NvAPI_D3D_Sleep` |
|---|---|---|---|
| Reflex off | 18.87 ms | ~53 | — |
| sleep before `Present` | 23.75 ms | 42 | 18.47 ms |
| sleep after `Present` | 19.21 ms | 52 | 13.16 ms |

The over-sleep (5.31 ms) equals the game's CPU work per frame (5.13 ms): one work phase. NVIDIA's
Streamline checklist allows ≤ 4% fps cost for Reflex On; quote that budget early, so a 21% loss reads
as a bug rather than a trade.

## The three placements (RTSS exposes exactly these)

| | placement | RTSS | verdict |
|---|---|---|---|
| 0 | never call `Sleep`; the driver waits inside `Present` | `ReflexSleep=0` (its default) | works; cannot conflict with anything |
| 1 | immediately before `Present` | `ReflexSleep=1` | wrong for engines whose CPU work follows Present |
| 2 | immediately after `Present` returns | `ReflexSleep=2` | **ship this** |

Ship 2 as the default and keep 0 as an ini escape hatch. `SetSleepMode` alone enables Reflex;
`Sleep` only moves where the wait happens. Call `Sleep` **exactly once per frame**: a second one (another
injector, the game's own) degrades performance.

## Bug catalogue

- **R1 — sleep at the wrong end of the frame.** Reflex costs fps, more the more GPU-bound you are.
  Log time inside the sleep and compare placements; move it after Present.
- **R2 — `NvBool` is 8 bits.** `NV_SET_SLEEP_MODE_PARAMS` is 44 bytes; a 32-bit bool makes 52, the
  version word is `sizeof | (1<<16)`, and every call returns −9. `static_assert(sizeof == 44)`.
- **R3 — a failed call retried every frame floods the log.** Record the attempt before checking the
  result; a call that cannot succeed is made once.
- **R4 — blocking inside ReShade's `present` handler holds a device-wide D3D11 lock**
  (`SetMultithreadProtected(TRUE)` + `Enter()`); `finish_present` runs after `Present` and holds
  nothing. Measured harmless on AnvilNext (no D3D11 work during Present) but a global stall on engines
  that record across Present: never block in `present`.
- **R5 — `finish_present` fires for presents `present` skipped** (`DXGI_PRESENT_TEST`). Pair them: stamp
  in `present`, require the stamp in `finish_present`, or you sleep twice.
- **R6 — faking latency markers.** An add-on cannot place `SIMULATION_START` or `INPUT_SAMPLE`
  honestly. `bUseMarkersToOptimize = 0`, no markers; the core sleep works without them.
- **R7 — `minimumIntervalUs` is a frame limiter.** 0 unless you mean to cap; calling `SetSleepMode` can
  overwrite another tool's cap.
- **R8 — hold the device raw and clear it on `destroy_device`** (`AddRef` keeps the game's device
  alive past teardown). `get_native()` is the real `ID3D11Device`.
- **R9 — another injector already drives Reflex.** At startup read the first 8 bytes of the resolved
  `Sleep` and `SetSleepMode` (`E9`/`E8`, `FF 25`, `48 B8`, `68` = hooks; `33 D2 E9` is NVIDIA's own
  tail-call thunk, not a hook; log the bytes beside the verdict), check they live in `nvapi64.dll`, and
  scan for `RTSSHooks64.dll`, `SpecialK64.dll`, `OptiScaler.asi`, `fakenvapi.dll`, `NvCamera64.dll`,
  `GameOverlayRenderer64.dll` — logging "none of the ones we watch for" when clean.
- **R10 — the latency ring comes back empty.** `NvAPI_D3D_GetLatency` often fills none of its 64
  reports (Wildlands: every interval, Reflex on or off). Always print the line, naming which case
  happened; never gate a decision on it.
- **R11 — Reflex may have nothing to reclaim.** Reflex drains the render queue; if nothing is queued
  it has no work. Measure the frame's age at present (QPC at hand-off on the game thread, subtracted
  at present) in frames: ~1 frame = shallow queue, a frame-start sleep can only cost fps (the DXVK FG
  stack read 0.91 frames, which closed its Reflex/Anti-Lag/LatencyFleX work for one log line).
  ⚠ The earlier claim that **NGX's D3D11 evaluate drains the queue on DLSS stacks** came from
  measurements with NVIDIA's on-screen DLSS indicator on (`dlss-modding` B11); with it off the
  evaluate is 0.06-0.10 ms and the queue depth on a native D3D11 + NGX stack is **unmeasured**.
  Re-measure before concluding Reflex has nothing to do there. Ship default Off with an honest tooltip
  either way.

## The sleep is a free CPU-slack meter

With placement 2, `sleep calls 1.00/frame` and no frame cap, the mean time inside `NvAPI_D3D_Sleep` is
how long the driver idled to keep the CPU from running ahead: sleep ≈ 0 ⇒ CPU-bound (CPU savings show
in fps); large and stable ⇒ GPU-bound (a CPU saving is invisible in that scene — say so rather than
report a null). Wildlands read 1.87-1.97 ms in both arms of a 4 424-events/frame A/B: the test could
not have shown the change either way.

## Instrument before the first run (behind a verbose level)

| line | catches |
|---|---|
| `sleep calls/frame` = 1.00 | double sleeping; nothing else counts until it reads 1.00 |
| time inside the sleep, mean and worst | R1 |
| game events during the sleep vs per frame | R4 (lock holding) |
| present window (`present` exit → `finish_present`) | where a driver-placed wait lands (placement 0) |
| frame time and the upscaler's evaluate | Reflex lengthening other calls |
| latency ring by stage | corroboration only (R10) |
| entry-point prologues + module scan, once | R9 |
| the placement, on every change and periodically | which configuration produced the numbers |

**Method:** a fix that works does not confirm the reason you gave for it. Run 25's build was written
to prove the R4 lock theory; moving the sleep fixed the fps, but `events during sleep` read 0/frame at
both placements, so the lock theory was false — the confound was built into the A/B. Instrument the
mechanism, not only the outcome. Hold each placement for a full logging interval; the driver's
latency ring lags a switch by ~1 s.

## Shipping shape

Default Off, truthful tooltip (latency, not fps). Placement is an ini key, not a panel control
(`ReflexSleepPlacement=0` is the escape hatch for RTSS/Special K users). No NvAPI SDK needed: resolve
everything through `nvapi_QueryInterface` from the driver's `nvapi64.dll`, declare the structs
yourself, null-check every entry point by name — `references/nvapi-reflex-abi.md`.
