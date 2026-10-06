# Frame association for a present-time DLSS-G evaluate (ReShade + DXVK, architecture B)

Distilled from Assassin's Creed Origins, S6-012 (2026-09-11). FSR's prepare consumes depth and motion
at the SR evaluate; DLSS-G consumes everything at present time, so camera, depth, motion, hudless and
back buffer have to be proven to come from ONE game frame before an evaluate may trust them.

## Digest

- §1: on the worked example the present-time join is clean on 99.97% of presents, measured, not assumed.
- §2: in SDR the composite copies scene pixels bit-exactly, so hudless == SR output there.
- §3: how to measure a join: counters by failure kind per present, and pixels with a control arm.
- §4: the packet ring - lifetime proved by the consumer's fence (VERIFIED S6-013); keyed by frame id (corrected by §5).
- §5: at a Vulkan present, the dispatch's "newest" frame id can run ahead of the queue; key by queue order (VERIFIED S6-014).
- §6 (newest): DXVK's SDR present blit is bit-exact, so the v2 private copy of the swapchain image is the back buffer.
- §1 carries a 🔴 correction from S6-013; §2 and §6 carry 🔴 HDR corrections from 2026-09-14 (`hdr.md`).

## §1. One evaluate, one publish, one present — VERIFIED 2026-09-11 (S6-012)

Order on the worked example, read from the code and then measured: at the composite list's
`ExecuteCommandList` the SR evaluate of the oldest ready TAA entry runs (FSR's prepare increments
`fg_frame_id`), then the hudless producer publishes the slot the composite filled; then the ReShade
present; then the Vulkan present, where the v2 dispatch takes the newest evaluate's id and the newest
published slot. Over 3001 presents, 3000 carried exactly one evaluate and one publish stamped with
that evaluate's id, no evaluated TAA entry had survived a present, and the dispatch consumed a slot
stamped with the id it dispatched 2960 times out of 2960 counted. The exception was one menu present
with neither. This is an ORDER fact about one engine and one pacing mode: key the DLSS-G packet by
frame id and refuse a mismatch, never take "newest".
🔴 CORRECTED 2026-09-11 (S6-013): the dispatch-side match does not prove the Vulkan present showed
that frame. The dispatch's frame id (the newest published evaluate) and the hudless queue (which
drains to its newest slot) are both "newest" values, so they run ahead together, and the match
cannot see it. On 0.25% of world presents the dispatch asked for a frame whose SR command buffer
was not yet on the queue (§5).

## §2. The SDR composite passes scene pixels through bit-exactly — VERIFIED 2026-09-11 (S6-012)

The MRT hudless equals the SR output of its own entry on every sampled pixel (maximum difference 0),
and the presented back buffer, captured independently at present, equals the SR output on 99.22% of
pixels; a difference mask shows only HUD elements. So in SDR, hudless, back buffer and SR output
share one colour stage, and DLSS-G's rule "hudless equals the back buffer outside the UI" holds
exactly. HDR is not measured (HYPOTHESIS: the composite converts to scRGB there, and DLSS-G does not
accept scRGB anyway; see the input table in SKILL.md).
🔴 CORRECTED 2026-09-14 (S6-026): in HDR the hudless is FP16 scRGB, like the back buffer, and DLSS-G takes
both through an HDR10 encode. The executor's `OutputReal`, decoded, matched the presented frame at mean
luminance ratio 1.0002, and the hudless read 0.991 of it: the scene minus its UI (`hdr.md` §4). The input
table now lives in `ngx-dlssg-contract.md`.

## §3. Measure a join with counters by kind and with pixels against a control arm

A single "ok" counter cannot say which way a join fails. Count per present: evaluates, publishes,
the evaluated entry's age in presents, and whether the newest publish carries the evaluate's id.
Count at the consumer whether the slot it took was stamped with the id it used, with the signed
delta. Then confirm on pixels: the share of the back buffer equal to its hudless (only the UI may
differ), the same share against the NEIGHBOURING entry's hudless as the control (1.2–2.9% on the
worked example, against 99.22%), and a spatial mask of where they differ. A counter placed inside a
feature's enable condition is blind while that feature is off: the worked example's dispatch
counter skipped FSR's 30-frame hudless warmup, which is why `match` read 2960 against 2990 dispatches.

## §4. The packet: key by frame id, prove lifetime with the consumer's fence — HYPOTHESIS (S6-013, built 2026-09-11)

A present-time evaluate reads depth and motion the game will overwrite, so each SR evaluate copies
them into one of a few private image pairs inside its own command buffer, beside its camera and frame
id. The worked example's rules (`src/dlssg_packet.h`): the present path takes the packet whose frame
id equals its dispatch's, and only once the SR buffer's shim marker has left the pending list, which
puts the producer before the consumer on the one queue. Every present-time submission is a record;
its fence, when signalled, retires every earlier record and every packet that was on the queue before
it was created. The producer takes only slots proven idle and declines rather than waits;
transitions bump a generation so older packets are never consumed. A CPU model of the queue
(300,000 random steps, plus named cases) checks the two invariants: no slot handed out while the GPU
may still use it, and no packet consumed before its producer is on the queue. Whether the counters
stay clean in game, and whether the present-time readback equals each entry's own capture, is the
S6-013 run.
VERIFIED 2026-09-11 (S6-013, 2400 world frames). The lifetime rules hold in game:
- 0 busy declines; every lease retired by its own fence one present later; 3 of 4 slots at most.
- The four F8 packets' private depth and motion, read back at present time, were bit-equal to their
  own TAA captures. They matched the neighbours' on 0-4% of texels, and the camera equalled the
  reference.
The frame-id key is corrected by §5.

## §5. At a Vulkan present, "the newest frame id" can run ahead of the queue — VERIFIED 2026-09-11 (S6-013)

On the worked example the consumer runs on DXVK's submission thread, the same thread that injects
the SR command buffers. DXVK processes each frame's Signal+Flush, then its Present, in order. A packet
whose shim marker is still pending at a present therefore belongs to a frame whose batch has not
reached the queue yet: the present being processed is an earlier frame's.

S6-013 counted this on 6 of 2397 world presents (0.25%; 18 of 590 while booting and in menus). The
dispatch's frame id was the newest the render thread had published, one frame ahead of the image
being presented. Refusing is safe but costs a generated frame.

The key that follows queue order instead: at a present, the newest packet whose SR buffer is
already on the queue is the frame that present shows. Selecting by it, and proving it against the
image the Vulkan present actually shows, is the S6-014 run (HYPOTHESIS until then).
VERIFIED 2026-09-11 (S6-014).
- **Run-ahead presents:** FSR's id ran one frame ahead on 22 presents, and all 22 were served with the
  frame on the queue: 2390 of 2391 packets matched, with 0 not-injected, 0 behind and 0 "none".
- **F8 frames:** on four frames the image the Vulkan present showed was bit-identical to the D3D11
  back buffer of the packet's own frame; the neighbours' matched on 1-2% of pixels.
- **Limit:** those four frames had no run-ahead; the run-ahead presents were counted, not image-checked.

## §6. DXVK's SDR present blit is an identity — VERIFIED 2026-09-11 (S6-014)

The v2 present path's private copy of the Vulkan swapchain image (`src_image`), read back at the
dispatch, equalled the D3D11 back buffer captured at ReShade's present on 100.00% of sampled pixels
(mean difference 0) on four frames. Both are R8G8B8A8_UNORM. So in SDR, DLSS-G's back-buffer input
can be that private copy with no conversion. HDR (scRGB FP16) is not measured.
🔴 CORRECTED 2026-09-14 (S6-026): in HDR the private copy is FP16 scRGB, and it is encoded to HDR10 before
the evaluate. The real frame on screen stays that FP16 copy (`hdr.md` §2).
