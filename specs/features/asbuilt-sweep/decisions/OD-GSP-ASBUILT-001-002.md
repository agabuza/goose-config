id: OD-GSP-ASBUILT-001-002
title: Does a `soft` quota verdict stop a sweep, or only a `hard` one?
status: proposed
decided_by: owner
date: 2026-11-09
scope: ENS-GSP-ASBUILT-001 FR-008; reads against ENS-GSP-QUOTA-001 …
supersedes: none
enforced_by: tests/asbuilt (FR-008's all-soft and mid-sweep-flip cases)
revisit_when: a sweep stops for `soft` twice in a week while the …
---
**scope:** ENS-GSP-ASBUILT-001 FR-008; reads against
ENS-GSP-QUOTA-001 FR-010 and OD-GSP-QUOTA-001-001

**revisit_when:** a sweep stops for `soft` twice in a week while the
review loop that the stop protected never ran

**Proposed: `soft` stops a sweep.** The sweep proceeds only while some
rung of the `spec-verify` lane answers `ok` or `unknown`; when every
rung is `soft`, `hard` or circuit-parked it stops before the next
document, names each rung and its reset in the report, leaves the
swept sha where it was, and exits 3.

This is deliberately stricter than the lane gate. ENS-GSP-QUOTA-001
FR-010 halts a lane only when every rung is `hard`, and
OD-GSP-QUOTA-001-001 settled that a `soft` rung is deferred behind
rungs that still have quota and then runs anyway when nothing better
is free. That rule is right for a lane: an operator started it, and
something has to run. It is wrong for a sweep, because the whole
argument for this unit is that a background pass must never be the
reason a live review round meets a spent window. A `soft` verdict is
precisely the state in which one more cloud call is the difference.

The cost, stated plainly: on a busy day the sweep may make no progress
at all, and a document can stay unchecked for as long as the windows
stay near the cap. That is the intended trade — the sweep is the
deferrable work in the system — and the report makes the cost visible
rather than silent (FR-006's `Not swept` list).

If the owner answers the other way, FR-008's rule becomes FR-010's
word for word, the two acceptance cases invert, and nothing else in §4
moves. `GSP_QUOTA=off` and the fail-open `unknown` verdict behave
identically under either answer.
