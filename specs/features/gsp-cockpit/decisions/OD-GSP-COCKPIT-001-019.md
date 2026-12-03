id: OD-GSP-COCKPIT-001-019
title: Where is the TL;DR composed, and what grade does it carry?
status: accepted
decided_by: owner (by merge of this PR)
date: 2026-12-03
scope: ENS-GSP-COCKPIT-001 §5.10, FR-046
supersedes: none
enforced_by: tests/cockpit FR-046
revisit_when: an owner-specified model-written alternative is drafted
---
**The call taken (delegated; accepted on merge, H-07).** The owner's
brief recommended "deterministic composition from recorded facts at
launch/step boundaries... because the refresh path may not call a
model," and asked this amendment to settle it and state the grade
shown. Settled as recommended: `bin/gsp` composes the 150-character
line from already-recorded facts at a step-boundary call site it
already reaches, and best-effort overwrites one small per-run file;
the cockpit only ever reads it. Grade: `inferred`.

**Why not in the refresh path.** The refresh path makes no model call
and no write (§5.9, FR-018); a TL;DR has to read correctly on the
refresh immediately after a crash, which neither a model call nor a
refresh-path write can guarantee. Composing it at a write `bin/gsp`
was already going to make, at a point it already holds every fact the
line needs, adds no new invariant to protect.

**No model-written alternative is specified here.** The owner's own
wording allows one later, "produced outside the refresh path by an
existing `gsp` role, optional, falling back to this one." This record
does not specify it; a later amendment may.
