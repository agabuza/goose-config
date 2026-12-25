id: OD-GSP-GATES-001-006
title: What should FR-009's default per-gate budget be now?
status: proposed
decided_by: owner
date: 2026-12-25
scope: ENS-GSP-GATES-001 FR-009
supersedes: none
enforced_by: tests/gates (FR-009 budget resolution)
revisit_when: issue #298 changes how long `bash tests/run` takes
---
**The question.** FR-009 bounds each gate at 900 s by default
(`gate_budget`, `GSP_GATE_TIMEOUT`). `bash tests/run` now takes about
16 minutes on GitHub Actions (two recent `gate` runs: 15m54s and
16m42s), so on a loaded local machine the gate ends in
`GATE TIMEOUT: bash tests/run` while Actions passes the same commit.
Combined with FR-030's reuse rule, that timed-out log was handed to
every later review or fix call at the same head, so the suite was
never run again and a fixer was once left with nothing to change. What
should the default be?

**The proposed answer.** 2400 s, as an interim default in the same
form §0.4 already uses for the problem statement's own numbers: a
number the drafter proposes and the owner either accepts by merging
this PR or withholds. The variable itself, its validation (a
non-negative integer, `die` otherwise) and the meaning of `0` (no
bound) are unchanged by this decision — only the number that applies
when `GSP_GATE_TIMEOUT` is unset moves.

**Reasons.** 2400 s gives the measured ~16-minute run roughly 23
minutes of margin, which is the kind of headroom the 900 s figure was
supposed to give a shorter suite and no longer does.
`GSP_GATE_TIMEOUT` bounds one gate subprocess and is counted against
no model's wall clock (FR-030); it does not nest inside
ENS-GSP-CALIB-001's `--max-turns` ceiling, which bounds model turn
counts, not a gate subprocess's seconds, so raising this default has
no effect on that ceiling's own headroom. §4.9's separate 30-minute
`timeout-minutes` job budget (FR-025) governs a different process —
the CI workflow that runs `bash tests/run` directly in Actions — and
already has margin over the same ~16-minute figure; this decision
does not touch it.

**What this still needs.** `tests/gates`'s FR-009 case, asserting the
resolved budget is 2400 when `GSP_GATE_TIMEOUT` is unset.

**Acceptance.** This record stays `proposed`, not accepted: the owner
has not decided this; the drafter has proposed it to answer the
problem issue #338 states. The owner's merge of the pull request that
carries this record is the act that accepts it. Until that merge, this
is shown in the pull request body's Decisions line as "accepted on
merge".
