id: OD-GSP-COCKPIT-001-026
title: May the cockpit itself compose a TL;DR, and if so, when and
  where is it stored?
status: accepted
decided_by: owner (by merge of this PR)
date: 2026-12-04
scope: ENS-GSP-COCKPIT-001 §5.10, §7.4, FR-046, FR-059 (new)
supersedes: OD-GSP-COCKPIT-001-019, narrowly (see below)
enforced_by: tests/cockpit FR-059
revisit_when: an owner-specified model-written TL;DR is drafted
---
**The call taken (delegated; accepted on merge, H-07).** The owner's
2026-12-04 measurement found every one of 525 runs reading
`No TL;DR recorded`, because FR-046's write only lands from the four
step-boundary call sites of the `bin/gsp` that was running the lane
(`bin/gsp:7842`, `:8261`, `:10762`, `:10849`) — a lane started before
those writes existed, or by a `gsp` binary that predates them, never
gets the file at all, however much progress it has recorded elsewhere.
Settled: when no stored TL;DR line exists for a run, the cockpit
composes the **same deterministic line** from the facts it already
has on hand for that run — the recipe and provider/model of its newest
agent call, the round or phase number, and the open-findings count by
severity (§5.10's own composition, unchanged in shape) — graded
`inferred`, and **`gsp cockpit sync`** best-effort stores that composed
line into the same `pr<N>-cockpit-tldr.txt` (or spec-id-keyed) path the
moment it runs for that run, so a later refresh finds a stored line
and stops recomposing. A stored line, from `bin/gsp` or from a prior
`sync`, always wins over a freshly composed one. The refresh path
(`snapshot`, `inspect`, `events`) still composes nothing to disk — it
computes the fallback line in memory for that one response, as it
already computes every other derived field — and still makes no model
call.

**Why this narrows `OD-GSP-COCKPIT-001-019` rather than reversing
it.** That record settled that the TL;DR is a deterministic
composition from recorded facts, never a model call, and that
`bin/gsp` writes it. Both hold. What
changes is *only* who may compute the same composition when nothing
has been written yet: the cockpit MAY, read-only, in the response it
is already building, and `sync` — already a write-permitted, explicit,
operator-triggered action outside the refresh path (§5.9, FR-056) —
MAY persist the result it already has. No new write path is added to
the refresh path FR-018 forbids one in.
