id: OD-GSP-FREEZE-001-004
title: Does guard 2 also run in gsp impl and gsp feature?
status: proposed
decided_by: drafter (delegated, ENS-WORKFLOW-001 FR-020)
date: 2026-11-19
scope: ENS-GSP-FREEZE-001 §5.4, FR-013
supersedes: none
enforced_by: tests/freeze, FR-013's four-arm case
revisit_when: the owner restricts guard 2 to the two arms the problem
---
**revisit_when:** the owner restricts guard 2 to the two arms the
problem statement names, leaving `impl` and `feature` unguarded.

**The call taken: yes, four arms, not two.** The problem statement
names `gsp build` and `gsp build-pr`. `gsp impl` and `gsp feature`
make the same `goose_run impl` call against the same document, so
guarding only the first two leaves the hole open for anyone who types
the other two.

**Why it is not a widening of the ask.** The ask is "a build against a
non-agreed specification stops before any model call". `gsp impl` is a
build against a specification and it makes the model call; its own
default entry point is the string "step 5 (section 4.1) - asserted by
the caller, not routed" (`bin/gsp:retro_report`), which is the assertion the
problem statement complains about, stated outright. `gsp feature`
routes first, and the router is a model judging ENS-WORKFLOW-001 §0.3
in prose (`recipes/route.yaml:instructions`) — the mechanical check costs
nothing and runs before it.

**The one asymmetry.** `gsp impl` accepts an explicit entry point as
its fourth argument, and an operator who supplies one is asserting a
route deliberately. That still does not waive guard 2: the recorded
override of §5.6 is the only waiver, because an argument on a command
line is not a record.

**What reversing it changes.** Two call sites in `bin/gsp` and two
rows of FR-013's acceptance case.
