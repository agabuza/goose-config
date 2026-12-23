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

**The proposed answer.** Nothing: the mandatory gate asserts nothing
about staleness in that window. `tests/corpus` checks the generated
header's format only, the post-merge job closes the window within
minutes of a merge, and the weekly drift job catches a post-merge job
that failed to land.

**Reasons.** Any tolerance rule — bounding the lag instead of saying
nothing about it — would be a second mechanism guarding the same two
generated files that the post-merge job and the weekly job already
guard.

**What waits on this.** The implementing PR for FR-007, and whatever
`tests/corpus` case demonstrates its answer.

**Acceptance.** This record stays `proposed`, not accepted: the owner
has not decided this; the drafter has proposed it in answer to the
owner's 2026-12-23 request to unblock FR-007. The owner's merge of
the pull request that carries this record is the act that accepts it.
Until that merge, this is shown in the pull request body's Decisions
line as "accepted on merge".
