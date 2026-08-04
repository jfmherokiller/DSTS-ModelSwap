# Digimon Ride crash guard — IDA RE findings

Goal: find the actual root cause of the crash `AllowDigimonRide=false` guards against (starting a
Digimon ride while the player is rendered as a swapped Digimon), the way `ANALYZE-GATE.md` and
`LOOKAT-RE.md` pinned down their respective gates/crashes — so the blanket block could potentially be
narrowed to only the Digimon that actually need it, or removed if it turns out to be unnecessary.

RE done against `Digimon Story Time Stranger.exe` (imagebase `0x140000000`) via `ida-pro-mcp`,
decompiler output only (no debugger session this pass).

## Update from the mod author: the crash premise itself is now doubted

After this pass's static investigation (below) turned up nothing rig-dependent in the ride-start code,
the author clarified: **the original "breaks the mount rig and crashes" report was never actually
retested, and the author now believes it does not crash at all — the real symptom is the Digimon
T-posing while mounted**, not a native crash. That reframes this entire investigation: if accurate,
`AllowDigimonRide=false`'s crash guard was solving a problem that doesn't exist, and the real
Digimon-riding-Digimon gap is the **same category of problem as the ladder T-pose** (a missing/
incompatible animation, not a native fault) — which this project already has a working solution
pattern for. See "Revised recommendation" at the bottom; the rest of this document is the original
static investigation, kept for the record since it's still accurate as far as it goes (no crash-causing
code was found), it just was answering a question whose premise turned out to be wrong.

## Status: root cause not found this pass — the guard is currently evidence-light

Unlike the look-at crash (which has an exact faulting instruction, `0x140222589`, cited in the mod's
own code comments) and the Analyze gate (fully traced in `ANALYZE-GATE.md` via a live debugger
session), **the ride crash has no recorded address or repro anywhere in this project's history.** The
guard was added in commit `a9ba9ba` ("Add digimon-ride crash guard", v1.1.1) with the commit message:

> Starting a digimon ride while the player is rendered as a Digimon breaks the mount rig and crashes.
> ... Preventive (blocks a path that would crash), applied automatically.

No stack trace, faulting address, or specific Digimon is recorded — this reads as an anecdotal
in-game observation by the mod author, converted directly into a blanket `AllowDigimonRide` config
toggle without a matching static trace. That toggle (default: allow) is still the entire mitigation
today; this pass did not find evidence changing that recommendation.

## What was checked

**The ride-start function itself is not the crash site.** `sub_1401D5090` (hooked via `RideStartSig`
in `Mod.cs`, the function the mod's `AllowDigimonRide` guard intercepts) is pure ride-state-machine
bookkeeping: it resolves the field-player's grasp/ride-target Digimon, looks it up in the field
Digimon roster (a bounded 6-slot scan), and calls into a ride-controller object
(`sub_140B23600`/`sub_140B234E0`/`sub_140B24830`, all in the `0x140B2xxxx` cluster) to transition a
ride-state enum and defer a completion callback. None of the decompiled code in this function or its
immediate callees (`sub_140B23600`, `sub_140B232F0`, `sub_140B24830`) touches bone data, skeleton
layout, or anything else that plausibly depends on the rig of the character starting the ride. If a
crash is real, it happens **later**, once the ride is actually active and per-frame mount-pose
application runs — a different, larger subsystem this pass did not trace.

**No obviously-missing null check was found**, unlike the look-at case where a specific unguarded
caller (`sub_140C29470`) was identified by comparing it against a sibling function that *does* guard
the same field. No sibling comparison was available here because no second call site with a
suspiciously different guard pattern was found feeding into the ride subsystem.

**Considered and set aside:** the possibility that the ride crash and the look-at crash are the same
underlying bug (ride-mount transitions plausibly trigger a camera/character aim blend). Ruled unlikely
by commit history — the look-at null guard (`BlendSig`/`LookAtBlendHook`) has been present since the
mod's very first commit (`62e3b03`), predating the ride crash guard (`a9ba9ba`) by two releases. If
the ride crash were downstream of the same unguarded look-at call site, the existing guard should
already have prevented it by the time the ride guard was added — so if the original crash report was
accurate, it is most likely a distinct bug in the ride/mount subsystem itself, not a rediscovery of the
look-at one.

## Why this needs a different method than the look-at investigation

`RIDE-STATE.md` (in `AnimationFixes/`) establishes that Digimon-riding-Digimon poses are pure
independently-baked `.anim` playback with **no runtime bone-attach/socket system** ("NO model has a
ride/seat bone (checked all 533 nlst)"). A missing or wrong-shape ride animation for an unsupported
rider model should therefore misalign visually (float, clip through the mount) via the same graceful
missing-motion fallback path documented in `AnimationFixes/docs/RE-NOTES.md` — not null-deref. That
leaves the actual crash mechanism, if real, somewhere the static call graph did not lead this pass:
possibly a fixed-size array indexed by a "mount category"/rider-type enum that has no entry for an
arbitrary Digimon model, a physics/collision capsule sized from rig data, or something in the large
unanalyzed `0x140B2xxxx` ride-controller cluster (dozens of functions, comparable in scope to the
generic animation-blend-tree evaluator `sub_140C32630` that was set aside during the look-at
investigation for the same reason: too large to trace exhaustively from decompiler output alone).

## Revised recommendation: treat this as a T-pose gap, not a crash

Given the author's correction, the productive next step is **not** a debugger repro chasing a crash
that may not exist — it's confirming and then closing an animation gap the same way the ladder T-pose
was closed:

1. **Confirm no crash occurs** across a small range of Digimon with `AllowDigimonRide=true` — cheap,
   no IDA needed, just play-testing. If true for everything tried, the guard's default (already
   `true` since v1.2.1) is correct and the `AllowDigimonRide=false` fallback exists only for a
   hypothetical that may never materialize; that's fine to leave as a config escape hatch regardless.
2. **The T-pose itself is exactly the ride/mount animation gap `RIDE-STATE.md` and `RIDE-MOTIONS.md`
   (both in `AnimationFixes/`) already document and partially solve.** Those describe the same root
   cause from the animation side: the game ships `chr<self>_r<mount>_fn01`/`_fw01` ride poses only for
   `pc001a`/`pc002a` (the human players); a swapped Digimon lacks its own, so the request misses and
   (per this project's general missing-motion behavior) the model T-poses rather than falling back.
   `timestranger.noah.guilmonladder` v1.6.2 already retargets real ride poses for **Renamon (all 168
   mounts) and Guilmon (on WereGarurumon)** — riding as either of those two should already look
   correct, not T-pose. WarGreymon's *own* ride pose (as a mount, not a rider) is handled differently,
   via `AnimationFixes`' profile-based fallback forcing its `r027_fn01`/`r027_fw01` clips.
3. **For any other Digimon** (no retargeted ride pose and no fallback profile), the T-pose while
   riding is the expected, already-understood failure mode — same bucket as an un-retargeted ladder
   climb. The fix is the same recipe `LADDER-RETARGET.md` established: retarget `pc001a_r<mount>_*`
   onto that Digimon's rig via the Blender workflow, or (cheaper, lower-fidelity) add an
   `AnimationFixes` fallback profile routing its ride-role requests to a native locomotion clip so it
   at least doesn't bind-pose.
4. **`AllowDigimonRide`'s crash-guard framing in the docs/config description should be softened** —
   it's still a reasonable escape hatch to keep, but should not claim a confirmed crash. (Not changed
   in this pass; flagging for whoever next touches `Config.cs`/the README wording.)

## Addresses referenced (imagebase `0x140000000`)

| Address | Role |
|---|---|
| `0x1401D5090` | Ride-start (`sub_1401D5090`), hooked by `AllowDigimonRide`; pure state-machine bookkeeping, not the crash site |
| `0x140B23600` | Ride-state-machine transition helper called from ride-start |
| `0x140B234E0` | Sets up a deferred completion callback (`std::_Binder<...>`) for the ride transition |
| `0x140B24830` | Single virtual dispatch (vtable `+280`) into an unresolved ride-controller/camera object |
| `0x140B232F0` | Trivial flag setter (`*(a1+473) = 1`), no rig dependency |
| `0x140C32630` | (Cross-reference from the look-at investigation) large generic animation-blend-tree evaluator; not confirmed related to ride, but the same class of "too large to trace from decompiler output alone" subsystem |

## Bottom line

No native crash was confirmed or ruled out this pass — and per the author's own correction, one
probably never occurred; the real-world symptom is a T-pose while riding, not a fault. Treat the
Digimon-riding-Digimon gap as an animation/retargeting problem in the same family as the ladder
T-pose (already solved for Guilmon/WarGreymon/Renamon, see `AnimationFixes/docs/RIDE-STATE.md` and
`RIDE-MOTIONS.md`), not as a native-crash problem needing a guard. `AllowDigimonRide` can stay as a
config option, but its documentation should stop asserting a confirmed crash.
