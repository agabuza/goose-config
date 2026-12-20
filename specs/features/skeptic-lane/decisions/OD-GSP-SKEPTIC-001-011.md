id: OD-GSP-SKEPTIC-001-011
title: Does the Skeptic get a balanced-pair seat?
status: proposed
decided_by: drafter (delegated, ENS-WORKFLOW-001 FR-020)
date: 2026-11-21
scope: ENS-GSP-SKEPTIC-001 §5.11, FR-024
supersedes: none
enforced_by: tests/skeptic, FR-024's "rr-skeptic.count is never created"
revisit_when: scheduled-turn parity across vendors is wanted for the
---
**revisit_when:** scheduled-turn parity across vendors is wanted for
the Skeptic role as it is for the two reviewer roles.

**The call taken: no seat.** `reviewer_pair` (`bin/gsp:reviewer_pair`) names
`pr-review`, `spec-review` and `spec-verify` and nothing else. The
Skeptic takes `spec-paraphrase`'s shape instead: a checking role with
its own pin, the ladder, and the one named fallback rung FR-020 gives
it — and no round-robin counter.

**Why.** Parity is a reporting property of the review rota
(ENS-GSP-INDEP-001 FR-019): it exists so that measured review traffic
is split evenly across eligible vendors. The Skeptic wants something
different — a second opinion of a *different shape* from the review
that just passed — and a rota that sometimes hands it the same vendor
that just reviewed works against that. Worse, FR-019 already records
that the counter is incremented before the independence filter runs, so
a seat would also add one more source of parity drift for no benefit.

**Why `spec-paraphrase` is the right precedent and not an accident.**
It is the other checking role added after ENS-GSP-INDEP-001 shipped, it
has a fallback prefix and no seat, and `tests/specq` already asserts no
`rr-spec-paraphrase.count` is created. The Skeptic's test is the same
assertion under a different name.

**What reversing it changes.** One arm in `reviewer_pair` and one
inverted assertion in FR-024's acceptance case.
