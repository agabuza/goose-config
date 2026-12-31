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
should the default be, and for which repositories?

**The proposed answer.** A per-repository default-budget table, kept
beside the per-repository gate-list table FR-003 already defines:
`agabuza/goose-config` defaults to 2400 s; every other repository
keeps 900 s, the problem statement's own number, unchanged. This
record's first draft raised the global default to 2400 s for every
repository; #342's round-2 review named the reason that was wrong —
the measurement behind 2400 s is this repository's own suite, so
raising every other repository's default alongside it was ungrounded.
`GSP_GATE_TIMEOUT`, its validation (a non-negative integer, `die`
otherwise) and the meaning of `0` (no bound) are unchanged by this
decision; it still wins over the table for any repository.

**Reasons.** 2400 s gives the measured 27.7-minute run roughly 12
minutes of margin, which is the kind of headroom the 900 s figure was
supposed to give a shorter suite and no longer does, for the one
repository that measurement is about. `GSP_GATE_TIMEOUT` bounds one
gate subprocess and is counted against no model's wall clock
(FR-030); it does not nest inside ENS-GSP-CALIB-001's `--max-turns`
ceiling, which bounds model turn counts, not a gate subprocess's
seconds, so raising this default has no effect on that ceiling's own
headroom. §4.9's separate 56-minute `timeout-minutes` job budget
(FR-025) governs a different process — the CI workflow that runs
`bash tests/run` directly in Actions — and already has margin over the
27.7-minute figure §2 now measures; this decision does not touch it.

**What this still needs.** `tests/gates`'s FR-009 case, asserting the
resolved budget is 2400 under `GSP_REPO=agabuza/goose-config` and 900
under any other repo, each with `GSP_GATE_TIMEOUT` unset.

**Acceptance.** This record stays `proposed`, not accepted: the owner
has not decided this; the drafter has proposed it to answer the
problem issue #338 states, narrowed to this repository alone by
#342's round-2 ask. The owner's merge of the pull request that
carries this record is the act that accepts it. Until that merge,
this is shown in the pull request body's Decisions line as "accepted
on merge".
