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

**The proposed answer.** `GSP_CI_GATE_WAIT`, default 3360 s (56
minutes) for every repository FR-003's table governs, winning over
that default the same way `GSP_GATE_TIMEOUT` already wins over FR-009's
table for any repository. Revised from this record's first draft,
1800 s (30 minutes): issue #403 and OD-GSP-GATES-001-008 moved the
figure this default follows, FR-025's own `timeout-minutes`, from 30
to 56; this record's own answer is restated to keep following it
rather than left behind at the number FR-025 no longer carries.

**Reasons.** The gate job itself cannot run past
`timeout-minutes: 56` (FR-025, OD-GSP-GATES-001-008) before GitHub
ends it one way or another, so 56 minutes already bounds the run
phase of any CI answer once the job starts. This corpus's own
evidence (§2, issue #375, issue #403) still has nothing to say about
GitHub Actions' own queueing delay on this account separately from
the run phase — issue #403's own 57.6-minute longest run includes
queueing but does not break it out — so this default still assumes
none and leaves any that turns up to `GSP_CI_GATE_WAIT`'s own
override, rather than padding the number with a margin nothing here
measures.

**What this still needs.** `tests/gates`'s FR-036 case, asserting the
resolved budget is 3360 by default and whatever `GSP_CI_GATE_WAIT` is
set to otherwise.

**Acceptance.** This record stays `proposed`, not accepted: the
drafter proposes it to answer FR-036's own open number; the owner's
merge of the pull request that carries this record is the act that
accepts it. Until that merge, this is shown in the pull request body's
Decisions line as "accepted on merge".
