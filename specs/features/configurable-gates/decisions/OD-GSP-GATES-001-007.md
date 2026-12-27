id: OD-GSP-GATES-001-007
title: What should FR-036's CI-pending wait budget default to?
status: proposed
decided_by: owner
date: 2026-12-26
scope: ENS-GSP-GATES-001 FR-036
supersedes: none
enforced_by: tests/gates (FR-036 budget resolution)
revisit_when: GitHub Actions queueing on this account is measured
---
**The question.** FR-036 waits for a pending CI run before the review
call site falls back to a local one. How long?

**The proposed answer.** `GSP_CI_GATE_WAIT`, default 1800 s (30
minutes) for every repository FR-003's table governs, winning over
that default the same way `GSP_GATE_TIMEOUT` already wins over FR-009's
table for any repository.

**Reasons.** The gate job itself cannot run past `timeout-minutes: 30`
(FR-025) before GitHub ends it one way or another, so 30 minutes
already bounds the run phase of any CI answer once the job starts.
This corpus's own evidence (§2, issue #375) has nothing to say about
GitHub Actions' own queueing delay on this account — no run described
there waited to be picked up — so this default assumes none and
leaves any that turns up to `GSP_CI_GATE_WAIT`'s own override, rather
than padding the number with a margin nothing here measures.

**What this still needs.** `tests/gates`'s FR-036 case, asserting the
resolved budget is 1800 by default and whatever `GSP_CI_GATE_WAIT` is
set to otherwise.

**Acceptance.** This record stays `proposed`, not accepted: the
drafter proposes it to answer FR-036's own open number; the owner's
merge of the pull request that carries this record is the act that
accepts it. Until that merge, this is shown in the pull request body's
Decisions line as "accepted on merge".
