# Tools & commands reference

Concrete invocations for every tool this workflow uses. Paths reflect the original machine
(`C:\Claude\dev\Luma-Framework`, game at `E:\Games\...`) — adapt, but the shapes are stable.

## Shader forensics

### ⭐ Before any of that: check whether the game just hands you its shaders

Everything above costs a build and a user test run — the add-on has to match a shader by hash at
pipeline creation, write its bytecode out, and somebody has to reach the pass in game. **Some games
make all of that unnecessary.**

Ghost Recon Wildlands ships its entire shader set — 1932 blobs — as **plain, uncompressed DXBC**
inside `shadercontainer_engine_win64_f.dll` in the game folder. Each blob's CRC-32 is exactly the
identity a ReShade add-on computes over the same buffer (`utils/crc32_hash.hpp`, polynomial
`0xEDB88320` — zlib's `crc32`), which is also what the Luma analyzer's trace reports. So a trace
names the pass, and a 120-line script hands you its bytecode, offline, in about a second.

```python
# The DXBC container header: 'DXBC' | 16-byte digest | u32 version | u32 TOTAL SIZE | u32 chunks
for m in re.finditer(b"DXBC", data):
    off   = m.start()
    total = struct.unpack_from("<I", data, off + 24)[0]
    if 32 <= total <= 4_000_000 and off + total <= len(data):
        crc = zlib.crc32(data[off:off + total]) & 0xFFFFFFFF
```

**The exact-size read at +24 is what makes it work.** A byte too many or too few and every hash is
wrong, with nothing to say so. Sanity-check the chunk count at +28 as well, so a stray occurrence of
those four bytes inside unrelated data cannot produce a multi-megabyte "shader".

Then the usual `fxc /nologo /dumpbin blob.cso /Fc blob.asm`.

The full script is `tools/extract-shaders.py` in `C:\Claude\dev\Wildlands DLSS`. On that project it
closed the entire reconnaissance phase before a line of game-specific code existed — including two
facts (bug catalog **B28**, **B29**) that no trace could have revealed and that would each have cost
at least one test run to find by symptom.

Worth ten minutes on any new game: a loose `.cso` folder, a container DLL, a plainly-packed archive.
The failure mode is simply "no matches", which is itself information.

⚠ **The bytecode is the publisher's.** Read it locally for interoperability recon — the same
category as the hashes and the slot map — and never redistribute it or its disassembly. Gitignore
the output folder before the first extraction, not after.


**Dump a frame trace (Luma):** DEVELOPMENT build → overlay (Home) → Captured Commands tab →
"Dump Trace to File" → `Luma/<Game>/TraceDump.txt` in the game folder. Line format:
`type=Shader | PS=0xHASH | ... | SRVn(hash,fmt,WxH) | RTVn(...)`. For an unmodified-pipeline
capture, use a trace-mode `#define` in the game module that forces SR off for the run (the
addon usually can't just be removed — it hosts the dump tool).

**Reflection + disassembly of a dumped shader:**
```
fxc /dumpbin /Fc out.asm shader.cso
```
The header's resource-binding table (names like `TemporalAA_Color t86`) is ground truth for
every slot. The body carries the MV decode arithmetic and branch logic. `Luma-Debug-Cache` in
the game folder holds dumped `.cso` files.

## DLL forensics

```
dumpbin /imports  some.dll   # who does it load, by what name (basename-race analysis)
dumpbin /exports  some.dll   # e.g. generate the vulkan-1 forwarder list
```
- Verify a DLL's identity by **byte size** against the project's known-good table (keep one!
  ACO's, for flavor: Luma dxgi.dll=5521408, DXVK 2.5.3 d3d11.dll=4218894,
  dxgi(_dxvk).dll=2760718, shim vulkan-1.dll v2=175104, nvapi64=2093070, dinput8=103424).
- Grep a binary for its real config keys (DXVK accepts unknown keys silently):
  `grep -aoE "dxvk\.[a-zA-Z]+" d3d11.dll | sort -u` (also `dxgi\.`, `d3d11\.`).
- Grep your own diagnostic strings in a built addon to confirm which build a file is:
  `grep -c "BUILD MARKER" file.addon` (works because literals land in .rdata).

## Build & deploy (Luma game addon)

```
"/c/Program Files/Microsoft Visual Studio/2022/Community/MSBuild/Current/Bin/amd64/MSBuild.exe" \
  "Source/Games/<Game>/<Game>.vcxproj" /p:Configuration=Publishing-Release /p:Platform=x64
```
- Configurations: `Publishing-Release` (ship) and DEVELOPMENT (overlay dev tools, trace dump).
  Plain "Release" may not exist — check the vcxproj.
- Output lands in `Binaries\x64-Publishing-Release\`; TargetName may surprise you (ACO's file
  really is `-Assassins Creed Origins.addon`, leading dash). ReShade globs `*.addon` — exact
  extension matters; `.addon.bak` variants are inert.
- **Post-build copy steps fail silently** — deploy manually (`cp`), then verify the destination
  timestamp AND that the game process wasn't already running (or it keeps the old image — B16).
- Deploy convention: ONE publishing addon in the game folder; `.pre-<phase>` rollback copy until
  the next phase settles; dev build only when its tools are needed.

**Shim builds** (x64 Native Tools Command Prompt; sources in `Source/Games/<Game>/shims/`):
```
lib /def:nvapi64.def /machine:x64
cl /O2 /W4 /LD dinput8_proxy.cpp /link /DEF:dinput8.def nvapi64.lib /OUT:dinput8.dll
cl /O2 /W4 /LD /DVK_SHIM_FULL_EXPORTS vulkan1_shim.cpp /I "..\..\..\External\NGX" /link /OUT:vulkan-1.dll
```
`.def` forwarders silently fail in MSVC — forwarding uses
`#pragma comment(linker, "/export:vkX=vulkan_real.vkX")` (see vulkan1_shim_forwards.h).

## In-code instrumentation patterns (write these, don't reinvent)

**Rate-limited anomaly streak** (always-on safe): log first hit + every Nth with running count;
`Clear()` logs the total when the condition ends. ACO's `LogStreak` struct (main.cpp ~:84) is
copyable as-is. Any warning that can fire per-frame MUST use this (38 MB log incident).

**Perf counters** (`LUMA_PERF_COUNTERS` pattern, core.hpp): rdtsc RAII scope → atomic
cycles+calls per named counter; a reporter in OnPresent prints per-600-frame averages with tsc
calibrated against QPC between reports (discard the first interval). Cycles are summed ACROSS
threads — overstates wall-clock; the *ranking* between counters is the signal. Keep the define
0 in shipping; it's free when off.

**Flow fingerprints:** when debugging staleness/pairing, log per-event lines carrying
*identity + payload*: `cap out=%p WxH j=(x,y) ctx=%p` / `exe scene=%p flushed=%d dropped=%d`.
The jitter VALUE doubles as a frame fingerprint (B5/B6 were both cracked this way). Cap the
rate (every frame is fine for a 30 s diagnostic run; never ship it).

**Decision-table counters:** the cheapest decisive probe is an exact-match atomic counter at
each candidate observation point for the SAME predicate (e.g. `ps_hash==0x067B4D18` at bind
vs push vs draw). Three lines of code; one run; discriminates event-ordering hypotheses that
static analysis can't settle.

## Crash & hang capture (no debugger)

**In-process crash logger** (DLSS.cpp had this gated behind `ACO_CRASH_DIAG`): vectored
exception handler for severe codes + SetUnhandledExceptionFilter (chain to previous), writing
`code, module+offset, tid` to a file next to the exe. HARD-CAP total entries (~16).
Module+offset without symbols is usually diagnosis-grade (`nvcuda64.dll+0xBE248` → CUDA churn).

**WER LocalDumps** (out-of-process, zero code):
```
HKLM\SOFTWARE\Microsoft\Windows\Windows Error Reporting\LocalDumps\<Game>.exe
  DumpFolder (REG_EXPAND_SZ), DumpType=2 (full)
```
Delete the key at phase end (cleanup checklist).

**Hang protocol:** user LEAVES the game frozen →
```
powershell Take-Dump.ps1 -ProcId <pid> -Path hang.dmp     # MiniDumpWriteDump P/Invoke, flags 0x1140
powershell Parse-HangDump.ps1 -Path hang.dmp [-Tids ...]  # per-thread RIP + stack return-address scan
```
Both scripts live in `Source/Games/Assassins Creed Origins/tools/` (with `Parse-Minidump.ps1`
for crash dumps and `vkprobe.cpp` for driver-offset matching). Output reads like:
"tid 15072 RIP nvoglv64+0x... ← d3d11.dll+... ← ..." — enough to see who blocks whom.
Caveats: return-address scanning over-reports (stale constants from your own logging appear);
read as "modules involved", not a precise backtrace. Also `rundll32 comsvcs.dll,MiniDump <pid>
<path> full` works when nothing else is available.

**GPU TDR vs CPU crash:** all logs stop the same second with no device-lost message first = CPU
access violation. DXGI_ERROR_DEVICE_RESET / VK_ERROR_DEVICE_LOST appearing after a freeze = GPU
fault — think "what did the GPU read uninitialized/unsynchronized", CPU-side logs will look
innocent.

## Environment / process gotchas

- `setx` does NOT affect running processes — the game launcher must be fully restarted to
  inherit env vars (`DXVK_NVAPI_LOG_LEVEL`, etc.). A launcher `.cmd` that sets vars then starts
  the game is deterministic; remember to delete it at cleanup.
- Diagnostic env knobs: `DXVK_NVAPI_LOG_LEVEL=info` + `DXVK_NVAPI_LOG_PATH=<dir>` (dxvk-nvapi),
  `DISABLE_RTSS_LAYER=1` (RTSS Vulkan layer kill switch), NGX's own logs land next to the exe
  (`nvsdk_ngx*.log`, `nvngx_dlss_*.log`) — NGX logging callback in DLSS.cpp forwards NGX
  diagnostics into ReShade.log at `NVSDK_NGX_LOGGING_LEVEL_ON` (bump to VERBOSE only while
  digging).
- Log inventory per run (read ALL of them before concluding anything): `ReShade.log`,
  `ACOrigins_d3d11.log`/`_dxgi.log` (DXVK; disable in shipping via `dxvk.logPath=none` —
  logLevel alone does not stop the files), `vulkan1_shim.log`, nvngx logs, your crash/diag files.
- Frozen game holds file locks — kill the process before redeploying the addon.

## Cleanup sweep (phase end — leave no trace)

WER regkeys; setx env vars; launcher scripts; stale `*.log`/dump files; `.addon.<variant>` A/B
files; diagnostic builds; `#define` diag flags back to 0 (rebuild + redeploy + verify);
restore-package sync; memory/project-log update with final state + parked items.

## The DLSS SDK's own documentation — read it before guessing at a convention

The SDK ships the authoritative answers to the questions that cost the most runs, and they are text
files and PDFs sitting in the folder you already have. **Nothing in this skill outranks them.**

```bash
# The PDFs are not searchable as shipped. Convert once, then grep.
pdftotext -layout "<sdk>/doc/DLSS_Programming_Guide_Release.pdf" guide.txt
grep -n -i "jitter" guide.txt
```

| where | what it settles |
|---|---|
| `doc/DLSS_Programming_Guide_Release.pdf` **§3.6.1** | the motion-vector format and direction convention |
| **§3.7.1.1** | how many jitter phases a game needs: `phases = 8 × (target/render)²` — 8 at DLAA, 32 at Performance. NVIDIA train on **Halton**; other patterns "should still function" but are untested |
| 🔴 **§3.7.3** | what `InJitterOffsetX/Y` means. In render-resolution pixels, within ±0.5, *"represent the jitter applied to the projection matrix"*, and requirement 4 — **"use the same co-ordinate and direction system as motion vectors"**, which is the sentence that makes jitter sign and MV sign one decision (B32) |
| 🔴 **§8.4** | jitter troubleshooting. Opens by saying engines differ and *"some flip or scale the amount of the offset"*; §8.4.1.6.c prescribes negating or scaling the component **before** the call. Negating is the documented remedy, not a workaround |
| `utils/DLSS_Debug_Jitter_Configs.txt` | the 20 transforms **CTRL+ALT+F9** cycles inside the DLSS library, and **CTRL+ALT+F10** to swap X and Y. Eight of the twenty are ×0.5 and ×2 — NVIDIA clearly expect scale errors as often as sign errors |

⚠ **The F9/F10/F12 hotkeys only work in the DEVELOPMENT DLL** (`lib/Windows_x86_64/dev/nvngx_dlss.dll`,
noticeably larger than the `rel/` one). If the game folder has a release DLL, those keys are inert and
you must build the sweep yourself — see B32. Swapping in the dev DLL works, but it is usually a
*different DLSS version* too, which is a second behavioural variable in a run designed to isolate one.

Note also that the on-screen DLSS indicator overlay is a **registry** setting
(`HKLM\SOFTWARE\NVIDIA Corporation\Global\NGXCore\ShowDlssIndicator`) and works on release DLLs —
so "the user can see the DLSS overlay" is *not* evidence that they have the dev DLL.

🔴 **And it is not free: on native D3D11 it costs 1-6 ms of CPU per evaluate** (VERIFIED 2026-10-07,
`bug-catalog.md` B11). Read the value before any performance measurement and log it; the key's
last-write time (`RegQueryInfoKey`) says when it was toggled.
