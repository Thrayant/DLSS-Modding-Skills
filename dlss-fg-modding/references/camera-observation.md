# Camera constants for DLSS-G on a deferred-context D3D11 engine (ReShade + DXVK)

> **2026-12-11:** the AC Origins repos named below were deleted from the PC (`dlss-modding`
> `references/game-anvilnext.md`); `NATIVE-FG-STUDY.md` has a copy in the private GitHub `Thrayant/ACOdyssey-DLSS`, `docs/origins/`.

Distilled from Assassin's Creed Origins, builds S6-008 to S6-011 (2026-09-10/11). DLSS-G needs the
camera matrices as CPU values when its evaluate is RECORDED, so a GPU readback cannot supply them
without a frame of latency: they have to be observed on the CPU as the game writes them, and proven
against what the GPU actually read.

## Digest

- §1 and §2 decide the design; §4 is why the first working version was too expensive to ship.
- Newest: §8 (VERIFIED Stage B/D, 2026-09-11): converting the observed rows into DLSS-G's camera. The
  vertical FOV animates, so keep each frame's own projection.
- §7 (S6-029, VERIFIED 2026-09-14): the cost left after shadowing was lock CONTENTION, not work. Measure
  it with a threaded bench before redesigning; this corrects §5's "four mutexes" reading.
- §5 (shadow maps, VERIFIED 2026-09-11 by S6-011: exact, nothing read back, 8x cheaper).
- §6: the SR path's jitter equals the context-exact CB5 row 3 on every sampled frame; 310.1 ignores
  its units.

## §1. The write a draw reads belongs to its own context and command list — VERIFIED 2026-09-11

D3D11 gives every deferred context a private rename per `Map(WRITE_DISCARD)`; a draw reads the
rename its OWN context recorded last in its CURRENT list. On Origins the TAA pass's CB1/CB3/CB5 come
from rotating pools shared by several worker contexts: in S6-010 each bound buffer's last eight
writes named two to four different contexts, and only the TAA context's own write in the TAA's list
matched the GPU copy. Key observations by (context, list generation), never by buffer or thread,
and reject anything else with a reason (`OtherContext`, `StaleList`) rather than substitute. The
TAA itself moved between two deferred contexts across four frames, so no fixed context works either.

## §2. ReShade's map callback has no context: patch the native context vtable — VERIFIED 2026-09-11

`map_buffer_region` / `unmap_buffer_region` pass only the device. Patch `Map`/`Unmap` (COM vtable
slots 14/15) in the NATIVE context vtable: ReShade's proxy calls `_orig->Map`, so every game map
arrives with `self` equal to what the draw's `cmd_list->get_native()` returns. On DXVK 2.5.3 this is
two class vtables inside `d3d11.dll` (immediate, deferred), patched once through the immediate context
and a throwaway deferred one: S6-010 logged `HOOKS 2 ... vtable in d3d11.dll` and saw ~2,700 maps per
frame. The Microsoft runtime (WARP, measured) gives every context its own HEAP vtable, freed with the
object - patch only vtables inside a module image, and in a WARP test keep every patched context
alive past uninstall. List boundaries: `close_command_list` (before `FinishCommandList`) and
`execute_secondary_command_list` whose primary is the immediate context (before `ExecuteCommandList`;
after `FinishCommandList` its primary is the list object - match it by value, never call into it).

## §3. Admit-all tracking fails on capacity - VERIFIED 2026-09-10, cause CONSISTENT 2026-09-11

S6-008 admitted every mapped constant buffer into a 2,048-entry table and every camera sample came
back Missing. Origins keeps ~8,700 live dynamic constant buffers (S6-010 census, peak 8,715), and the
three camera widths alone needed 2,923 entries. Admit only the byte widths the TAA draw actually binds,
learned at the draw; the first frame misses and every later write is seen.

## §4. The CPU reads DXVK's dynamic constant buffers uncached - VERIFIED 2026-09-11

Copying only 13 camera rows at every admitted Unmap cost 12.1-13.7 ms of CPU per world frame in S6-010:
~1,900 admitted maps per frame, ≈6.9 µs per copy, ≈2.5 µs per 64-byte line (derived from the measured
totals). DXVK's mapping of a dynamic constant buffer is GPU memory. Frame time did NOT move at the
60 fps cap (16.7-17.5 ms, the same as without observation) because the cost landed on worker threads
with slack - measure the instrument's own cost; fps will not show it until the CPU is the limit. The
earlier S6-008 build copied whole buffers and its world frames did slow, to 22-27 ms.

## §5. Shadow the admitted maps so nothing is read back - VERIFIED 2026-09-11 (S6-011)

Hand the caller a cached 4 KiB shadow block for each admitted `WRITE_DISCARD` map; in the Unmap hook
copy it into the real mapping before the real Unmap (write-combined stores are cheap) and take the
rows from the shadow. D3D11 leaves DISCARD contents undefined and forbids using the pointer after
Unmap, and a ReShade add-on reading at `unmap_buffer_region` still reads the same bytes, so a conforming
caller cannot tell. A redirected map must complete even after observation stops.

In game every admitted map was redirected (`redirected` = `discard`, `fallback 0`, `gpu-read 0.00`),
12/12 camera rows and 4/4 deliveries MATCH, nothing changed on screen, and the observer fell from
12.1-13.7 to 1.5-1.7 ms of CPU per world frame. The remainder was lock contention, not work (§7).

## §6. The SR path's jitter is the camera's jitter - VERIFIED 2026-09-11 on eight frames

CB5 row 3 xy, observed context-exact and equal to the GPU's bytes, was bit-identical to the jitter
the SR path resolves for the same TAA entry (S6-010 and S6-011, four frames each). Its units do not
matter on 310.1: clip, pixel and zero jitter gave bit-identical output (Stage D6c). The NGX header says
clip and the Streamline guide says pixels; re-test on any other runtime.

## §7. What is left after shadowing is contention: bench it threaded, then keep state per context — VERIFIED 2026-09-14

**Rule.** Before optimising a per-map hook, time the REAL hook code offline at the game's logged rates
on one thread AND on as many threads as the game has worker contexts. If the threaded cost is many times
the single-thread cost, the cost is waiting: remove shared state from the path, don't micro-optimise the
work. Time the whole unmap, not just the copy.

**What was believed.** S6-011 left ~0.9-1.4 µs per admitted map (up to ~1,950 maps per frame on
Origins, 10 contexts) and read it as "four mutexes and a heap node" of bookkeeping.

**What was measured** (the worked example's `tools/dlssg-camera-bench.cpp`). It runs the real
`observe_map`/`observe_unmap` and tracker with fake `ID3D11Buffer`s, releasing all threads together each
frame, and checks every flush. The S6-011 code cost 335 ns/map on 1 thread, 6,565 on 10 and 17,345 on 16:
19x of queueing on process-wide state. That state was an open-map table under a mutex with a heap node,
a shadow pool mutex, a tracker mutex taken twice, and nine shared counters written per map.

**The fix.**
- Keep open maps, a small shadow-block cache and the counters in a SLOT PER CONTEXT, under an SRW lock.
  D3D11 already serialises calls on one context, so the lock only covers destroy events from other
  threads and a multithread-protected immediate context. Keep the process-wide table as the fallback for
  contexts beyond the slots.
- Shard the tracker by buffer, and make each context's list generation a lock-free cell.
- A snapshot that reads several buffers must lock their shards together in ascending order. Otherwise
  its samples can come from different versions: the core test's concurrent reader caught exactly that
  requirement.

Result: 482 ns/map at 10 threads, 285 at 1.

**In game (S6-029, SDR world).** F8 parity 4/4 frames CB1/CB3/CB5 and delivery MATCH, `complete == discard`,
0 refused, frame time unchanged. The flush-and-copy timer, which both builds had, fell 600-680 → 179 µs per
frame at the same rate. The now-inclusive `observe` read 568 ns/map, flat from 1,000 to 1,950 maps per frame,
so the remainder is not contention. QPC measured 21.8 ns there, so it is not the timer either: it is
per-map tracker work on caches the game keeps cold (~190 ns in the bench's hot loop).

**It cost** one bench and one run, and it stopped short of a 500 µs/frame target. That was a deliberate
call: the remaining ~1.1 ms of worker CPU does not move frame time at the cap, and the next 2x needs a
cache-oriented tracker layout that fps cannot show.

**VERIFIED 2026-11-09 (ACO S6-046 → S6-047): real work, but not what cost the fps.** At Thrayant's CPU-limited
city spot (~71 fps): ~2,800 maps/frame on 10 contexts, `observe 1144 us/frame copy 190 us/frame`, 1.8 MB/frame
shadow writes, running with the player's FG switch OFF because only the build gated it. S6-047 compiled FG out
(no hooks) and the session, with DLSS switched off too (`evaluate 0 calls`), still ran 12.9-13.9 ms = 72-77 fps
against 100-110 for the vanilla game on native D3D11 - and DXVK 2.5.3 ALONE ran 120+ there. So the loss is in
the mod stack, not DXVK: the ladder found RenoDX (ReShade alone 120s, + RenoDX 75-80; `dlss-modding`
B12, the worked example's DECISIONS §37). A first reading blamed DXVK because the DXVK-alone rung was skipped. Two rules stand: gate observation on FG actually being on, so a player who
turns FG off pays nothing; and price a CPU-bound fps loss with a full ladder in one spot - DXVK alone, then
one layer at a time - never by comparing the stack against the native game: DXVK alone can be FASTER than
native D3D11 on a deferred-context engine (here 120+ vs 100-110). On native D3D11 the
cheaper route is to copy the camera rows on the GPU at the TAA draw, from the draw's own deferred context, and
read them back on the presenter thread. That is HYPOTHESIS: `C:\Claude\AC Origins DLSS\docs\NATIVE-FG-STUDY.md`.

## §8. Converting the observed rows into DLSS-G's camera — VERIFIED 2026-09-11 (Stage B, Stage D5)

**Rule.** Convert in one FP64 component shared by the harness and the game, checked value by value
against an independent reference. Reject rather than guess, and build temporal transforms only from the
backend's own previous submitted frame.

| observed rows (§1) | use |
|---|---|
| CB1 rows 4-7, view-to-world | position, up, right, forward; history for the next frame |
| CB1 rows 57-60, clip-to-view | the projection is its inverse, normalised: near, far, FOV, aspect. Rejected unless symmetric (no jitter), reversed and perspective |
| CB3 rows 12-15, the game's previous world-to-clip | an independent check against the converter's own history, never used as history |
| CB5 row 3 | jitter (§6) |

- **Output** in the harness's replay order: `cameraViewToClip`, `clipToCameraView`, `clipToPrevClip`,
  `prevClipToClip` (row-vector storage, left-handed +Z), jitter, position, up, right, forward, near, far,
  vertical FOV, aspect: 82 values.
- **Reference check:** all 82 equal the Python reference within 4 float ulps on eight captured frames.
  Matrix structural zeros are held to 1e-12 of the matrix's largest element (Python gives -2.1e-25 where
  C++ gives 0).
- **The vertical FOV animates frame to frame** (52.0795° → 52.0817° over four sprinting frames), so the
  temporal transforms need the previous frame's OWN projection. A cached projection is wrong.
- **History comes from the previous SUBMITTED frame, N−1.** Any gap resets to identity rather than
  bridging with CB3.
- **CB3 agrees** with the converter's history to 0.6-1.4 float ulps of its largest element. The bound is
  64 ulps, relative to the matrix, never an absolute constant carried over from another scene.
- **Explicit rejections:** `NonFinite`, `SingularView`, `SingularProjection`, `NotReversedPerspective`,
  `InvalidPlanes`, `Asymmetric`, `SingularTemporal`, `BadRenderSize`.
- **Depth:** the game's projection is finite (world far plane ~59,919), while the MV decode's depth is
  infinite `0.1/viewZ`. The live path feeds that depth unconverted, with an infinite projection
  (`p22 = 0`, `p23 = near`); `live-integration.md` §1 has the offline comparison.
- **Measured values are observations, never constants:** world near 0.1, far 59,918.7, vertical FOV ~52°,
  aspect 2.3889; loading room far 1,200.2, FOV 40.25°.

## The acceptance test that settles each build

F8 in the world captures four TAA entries. For each, the GPU copies CB1/CB3/CB5 in the same deferred
list at the TAA draw; the CPU snapshot's selected rows must equal those bytes, and the snapshot that
arrives at the FG hook must hash to what left the TAA draw. S6-010: 12/12 rows and 4/4 deliveries
MATCH. A delivery hash alone proves transport, not camera correctness.
