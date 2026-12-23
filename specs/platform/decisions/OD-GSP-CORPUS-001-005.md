id: OD-GSP-CORPUS-001-005
title: What does the gate do about staleness before the job lands?
status: proposed
decided_by: owner
date: 2026-12-23
scope: ENS-GSP-CORPUS-001 FR-007
supersedes: none
enforced_by: none
revisit_when: the post-merge job of OD-GSP-CORPUS-001-004 exists
---
**The question.** ENS-GSP-GATES-001 FR-022 already runs
`bash tests/run` on every push to `main`, not only on a pull request.
This amendment drops `tests/corpus`'s check that a committed
`specs/state/*` header's sha matches the sha under test, so that run
no longer fails for that reason either — but the two files are then
briefly behind `main` on every merge, until the post-merge job of
OD-GSP-CORPUS-001-004 lands its own commit. Does the mandatory gate
assert anything about that window, or is the lag left to the
post-merge job and the weekly drift check alone?

**Why it is not settled here.** FR-007 already removes the one
assertion that would otherwise fail in this window. Adding a narrower
one back — tolerating a bounded lag but not an unbounded one, say — is
a design the owner may want to weigh against doing nothing in
`tests/corpus` and trusting the weekly job instead, and nothing here
should preempt that choice.

**What waits on this.** The implementing PR for FR-007, and whatever
`tests/corpus` case demonstrates its answer.
