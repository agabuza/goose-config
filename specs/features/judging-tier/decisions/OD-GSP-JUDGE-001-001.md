id: OD-GSP-JUDGE-001-001
title: Judging and summarising leave the local rung for the cheapest Claude tier
status: accepted
decided_by: owner (2026-12-16, the problem statement)
date: 2026-12-16
scope: ENS-GSP-JUDGE-001 §1, §4, §5.2, §5.3, §5.4, §5.5
supersedes: none
enforced_by: tests for FR-005, FR-007, FR-008, FR-009, FR-010, FR-012
revisit_when: a judging rung answers no better than the local one did
---
**enforced_by:** FR-005's case that a cost ladder yields no `HIGH`
rung, FR-007's that the eight recipes carry no `ollama` pin, FR-008's
extension of the ladder walk, FR-009's two-repository fixture,
FR-010's budget assertion and FR-012's `not measured` case.

**revisit_when:** a retrospective on the new rung that is as empty as
the 305 `empty` rows of §2.1 — the move would then have bought
nothing and the spend has to be reconsidered, not tuned.

**The call taken, in the owner's own words (2026-12-16, ADOPT on the
orchestrator landscape review of the same date).**

1. `ready`, `retro` and the other judging or summarising helpers run
   on the smallest Claude model of the existing subscription, with
   the next Claude tier as fallback; granite is no longer a rung for
   them.
2. `models.json` gains a cost-multiplier column and named cost
   tiers; a role names a tier, not a model.
3. The retrospective runs per repository, over the deterministic
   report and the session transcripts, within a stated input budget.
4. Every improvement the retrospective claims carries a before and an
   after figure from the per-call token ledger. With no ledger data
   it says "not measured" and claims nothing.
5. The cheapest tier is for judges and summaries only, never a
   reviewer, fixer or Skeptic.
6. The spend is stated as expected calls per week.
7. `GSP_RETRO` stays opt-in (ENS-GSP-HARD-001 FR-021).
8. The measured-change part is ordered after the token ledger, and
   the document says what ships before it.
9. Batch pricing and any pay-per-token lane are deferred to M3.

**What this record does not decide.** Which recipes beyond `ready`
and `retro` are judging or summarising (`OD-GSP-JUDGE-001-002`),
whether the resulting weekly figure is acceptable
(`OD-GSP-JUDGE-001-003`), the multiplier values
(`OD-GSP-JUDGE-001-004`) and whether a rung below
`claude-sonnet-5` exists (`OD-GSP-JUDGE-001-005`).

## Alternatives considered

Carrying the nine clauses as prose in §1 alone — rejected: §2.6 and
this register are where a reader checks whether a requirement is the
owner's or the drafter's, and five of this document's thirteen
requirements rest on these clauses.

## Risks and failure modes

A clause paraphrased here could drift from the brief it was taken
from. Noticed by the owner on reading this record. The nine clauses
are reproduced in the owner's own terms and the source is named in
the header; the brief itself is the PR body's provenance line.
