# The NvAPI Reflex ABI, as a mod actually needs it

Everything here is verified against NVIDIA's own public headers
(`github.com/NVIDIA/nvapi`) or measured in a shipped integration. The worked example is
`C:\Claude\AC Origins DLSS\src\reflex.cpp` (deleted from the PC 2026-12-11; the same file is `src/reflex.cpp` in GitHub
`Thrayant/ACOrigins-DLSS`).

**You do not need the NvAPI SDK.** Reflex is five functions and two structs. Vendoring a header
adds a dependency and a licence obligation to save about eighty lines.

---

## §1 Resolving the entry points

`nvapi64.dll` exports exactly one useful symbol: `nvapi_QueryInterface`, which maps a 32-bit
function ID to a pointer.

```cpp
HMODULE nvapi = LoadLibraryW(L"nvapi64.dll");
auto query = reinterpret_cast<void *(*)(unsigned)>(
    reinterpret_cast<void *>(GetProcAddress(nvapi, "nvapi_QueryInterface")));
```

**Load the driver's own copy by bare name**, not an `nvapi64.dll` sitting next to the game exe. An
app-local one wins the loader race and may be older or a reimplementation; the driver's is the one
whose Reflex entry points match the driver you are talking to.

### The interface IDs

Checked line for line against NVIDIA's `nvapi_interface.h`, 2026-08-17:

| function | id |
|---|---|
| `NvAPI_Initialize` | `0x0150E828` |
| `NvAPI_Unload` | `0xD22BDD7E` |
| `NvAPI_D3D_SetSleepMode` | `0xAC1CA9E0` |
| `NvAPI_D3D_Sleep` | `0x852CD1D2` |
| `NvAPI_D3D_GetLatency` | `0x1A587F9C` |
| `NvAPI_D3D_SetLatencyMarker` | `0xD9984C05` (deliberately unused — SKILL.md R6) |

> ⚠ **A wrong ID does not fail loudly.** `nvapi_QueryInterface` hands back *some other function*,
> which you then call with the wrong signature. This is one of the few places where "it works" is
> not evidence — verify the table against the published header rather than copying it from a forum
> post, and re-verify if you add an entry point.

Null-check each one **by name** and say which one missed. *"Reflex did not work"* is useless;
*"SetSleepMode did not resolve"* is a driver-version question with an answer.

`NvAPI_Initialize` is refcounted inside NvAPI, and NGX or the game may already have called it.
Calling it again is correct and required — you cannot assume somebody else did it. Pair it with
`NvAPI_Unload` at shutdown.

---

## §2 `NV_SET_SLEEP_MODE_PARAMS` — 44 bytes, and the size is the version

```cpp
using NvU32 = unsigned int;
using NvU8  = unsigned char;
using NvBool = NvU8;                 // ← 8 bits. NOT a 32-bit BOOL.

struct NV_SET_SLEEP_MODE_PARAMS
{
    NvU32  version;                  // sizeof(struct) | (1 << 16)
    NvBool bLowLatencyMode;
    NvBool bLowLatencyBoost;
    NvU32  minimumIntervalUs;        // frame cap. 0 = none.
    NvBool bUseMarkersToOptimize;
    NvU8   rsvd[31];
};
static_assert(sizeof(NV_SET_SLEEP_MODE_PARAMS) == 44,
    "NV_SET_SLEEP_MODE_PARAMS must be 44 bytes or NvAPI rejects the version word");

#define NV_MAKE_VERSION(t, v) static_cast<NvU32>(sizeof(t) | ((v) << 16))
```

Getting `NvBool` wrong yields 52 bytes and therefore a wrong `version`, and every call returns
**`-9` (`NVAPI_INCOMPATIBLE_STRUCT_VERSION`)**. The `static_assert` catches at compile time what the
driver would otherwise catch at runtime, on someone else's machine.

**Field notes:**

- `bLowLatencyMode` — this is what turns Reflex on. On its own, with no `Sleep` call from you, the
  driver places its wait inside `Present()`.
- `bLowLatencyBoost` — a **clock policy**, not a pacing change. Expect it to be indistinguishable
  from plain On in a frame-time measurement; it holds GPU clocks up and uses more power.
- `minimumIntervalUs` — **a frame limiter.** `1000000 / target_fps`. Leave at `0` unless you mean
  to cap; see SKILL.md R7 for the conflict it creates with other tools' limiters.
- `bUseMarkersToOptimize` — **`0` from an injector.** SKILL.md R6.

### Applying it

Only call when the mode actually changed — the overlay can then call `apply_mode()` freely, once a
frame, for the price of an integer compare. And **record the attempt before checking the result**,
or a permanent failure retries every frame forever (SKILL.md R3):

```cpp
s_applied_mode = mode;               // BEFORE the call, deliberately
const int rc = set_sleep_mode(device, &params);
if (rc != 0) { s_failed = true; log_once(...); return; }
```

---

## §3 `NvAPI_D3D_Sleep`

```cpp
using PFN_Sleep = int (*)(IUnknown *device);
```

Takes the **presenting `ID3D11Device`**. It blocks — that is the whole mechanism.

- **Once per frame, at the same point every frame**, or the pacing is noise.
- **After `Present` returns.** SKILL.md's headline rule, and the difference between −2.5% and −21%.
- Skip it entirely when your mode is Off, or when `SetSleepMode` was rejected.

On ReShade, `device->get_native()` returns the real `ID3D11Device` (`api_object_impl::get_native()`
returns `_orig`), which is what NvAPI needs. Hold it **raw** — `AddRef` would keep the game's device
alive past its own teardown — and therefore clear it on `destroy_device` (SKILL.md R8).

Wrap the call in a QPC pair and publish mean/worst/count. It is one timer pair per frame around a
call that already blocks for milliseconds, so the instrument cannot perturb what it measures, and it
is the single number that diagnoses the placement bug.

---

## §4 `NV_LATENCY_RESULT_PARAMS` — the driver's own breakdown

```cpp
struct NV_LATENCY_RESULT_PARAMS
{
    NvU32 version;                   // sizeof(struct) | (1 << 16)
    struct FrameReport
    {
        NvU64 frameID;
        NvU64 inputSampleTime;
        NvU64 simStartTime,           simEndTime;
        NvU64 renderSubmitStartTime,  renderSubmitEndTime;
        NvU64 presentStartTime,       presentEndTime;
        NvU64 driverStartTime,        driverEndTime;
        NvU64 osRenderQueueStartTime, osRenderQueueEndTime;
        NvU64 gpuRenderStartTime,     gpuRenderEndTime;
        NvU32 gpuActiveRenderTimeUs;
        NvU32 gpuFrameTimeUs;
        NvU8  rsvd[120];
    } frameReport[64];
    NvU8 rsvd[32];
};
```

Timestamps are in **microseconds**. `sizeof` is 15 400.

**Reading it:**

- **Query it whether Reflex is on or off.** The driver fills the ring regardless of sleep mode, and
  that is what makes an A/B possible at all. Gating the query on "Reflex is active" produces a
  treatment number with no baseline — a latency figure with nothing to compare it to.
- **Skip unfilled reports.** A slot the driver never wrote is all zeroes; averaging those drags the
  real numbers toward a latency nobody measured. Filter on
  `presentEndTime != 0 && simStartTime != 0 && presentEndTime > simStartTime`.
- **Clamp each stage span at zero rather than trusting it.** Without markers the driver synthesises
  some of these, and a stage that reads backwards must not be subtracted out of the ones that are
  real.
- **The ring is ~64 frames ≈ 1 second**, and it is not yours to reset, so it **lags a live setting
  change**. Your own per-interval counters do not. Never compare the two across a switch.
- **Total latency** is `presentEndTime − simStartTime`. Against `gpuActiveRenderTimeUs`, the
  difference is CPU-side latency — the quantity Reflex exists to remove. If it reads in the tens of
  microseconds, the queue is already drained and Reflex has nothing to reclaim (SKILL.md R11) — but
  check NVIDIA's DLSS indicator was off for the reading (`dlss-modding` B11).
- It can return **nothing at all**. Say so in the log; see SKILL.md R10.

---

## §5 Shape of a working integration

```
init_swapchain (first, real device only)
    └─ LoadLibraryW("nvapi64.dll") → nvapi_QueryInterface → resolve 5 ids
       NvAPI_Initialize()
       log prologue bytes + loaded-module scan          ← SKILL.md R9
       apply_mode()

present   (ReShade addon_event::present — INSIDE a D3D11 device lock, R4)
    └─ apply_mode()                                     ← cheap, mode-change-gated
       [placement 1 only: sleep() — the old, wrong behaviour]
       ...your other per-frame work...
       stamp QPC                                        ← starts the present-window stopwatch

finish_present  (after _orig->Present, NO lock held)
    └─ if no matching present, return                   ← SKILL.md R5
       stop the present-window stopwatch
       sleep()                                          ← ★ placement 2, the default

destroy_device
    └─ drop the raw device pointer, stop claiming available   ← SKILL.md R8

process detach
    └─ NvAPI_Unload(), FreeLibrary()
```

**Why `apply_mode` lives in `present` and `sleep` in `finish_present`:** the mode push is a cheap,
mode-change-gated call that is fine under the lock, and it must land before the frame's sleep. The
sleep must not be under the lock and must be at the frame start. They are two different calls with
two different placement requirements; do not merge them.

---

## §6 Verifying the integration, in order

1. `SetSleepMode` returns 0. If `-9`, §2.
2. **`sleep calls/frame` reads exactly 1.00.** Nothing else means anything until it does.
3. `NvAPI_D3D_Sleep`'s prologue is undetoured and lives in `nvapi64.dll` (SKILL.md R9).
4. Time inside the sleep is measured, and the frame-rate cost against Reflex-off is **inside 4%**.
5. Pipeline depth measured (SKILL.md R11) — so you know whether Reflex has anything to reclaim
   before you spend runs tuning it.
