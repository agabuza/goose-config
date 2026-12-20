id: OD-GSP-SKEPTIC-001-012
title: Is there an off switch, and what does using it leave behind?
status: proposed
decided_by: drafter (delegated, ENS-WORKFLOW-001 FR-020)
date: 2026-11-21
scope: ENS-GSP-SKEPTIC-001 §7, FR-032
supersedes: none
enforced_by: tests/skeptic, FR-032's three value classes and its
revisit_when: a skeptic-skipped row is found on a real lane rather than
---
**enforced_by:** `tests/skeptic`, FR-032's three value classes and its
one-incident-row-per-skip case.

**revisit_when:** a `skeptic-skipped` row is found on a real lane
rather than only in the gate, which would mean the seam is being used
as a knob.

**The call taken: yes, `GSP_SKEPTIC=on|off`, with `GSP_QUOTA`'s exact
semantics** — `on` by default including unset and empty, `off`
disabling the lane outright, any other value reading as `on` with one
warning so a typo cannot quietly disable it. Every skip writes one
`skeptic-skipped` incident row naming the arm and the PR.

**Why a seam exists at all.** `tests/run` drives `gsp define`,
`gsp build` and `gsp build-pr` over fixtures, and without a seam each
of those would reach a real model call from the H-01 gate.
`GSP_QUOTA=off`, `GSP_ASBUILT_AUTO=0` and `GSP_METRICS_AUTO=0`
(`tests/run`, `tests/run`, `tests/run`) are three existing seams of exactly this
shape, each for exactly this reason.

**Why ENS-GSP-INDEP-001 FR-016's "nothing turns it off" was not copied.**
That guard needs no seam because it is a filter inside rung selection,
not a lane: a test can drive it directly. This lane is a `goose run`,
and a gate that cannot run it offline cannot test it at all.

**The honest residual.** An operator who exports `GSP_SKEPTIC=off` in a
shell profile disables the lane for every PR on that host and nobody
reading the terminal notices. §7 carries that risk with "nobody
notices" as the answer and the incident row as the partial mitigation:
§9's count finds it afterwards even when no human saw it.

**What reversing it changes.** The seam is deleted, and `tests/run`
needs a different way to keep its other suites offline — most likely a
`goose` shim at the gate's own level, which is a larger change than
this record.
