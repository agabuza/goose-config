id: OD-GSP-SKEPTIC-001-020
title: How does an unavailable Skeptic resolve without blocking?
status: proposed
decided_by: drafter (delegated, ENS-WORKFLOW-001 FR-020)
date: 2026-11-26
scope: ENS-GSP-SKEPTIC-001 §5.7, §8.3 FR-021, FR-033
supersedes: none
enforced_by: tests/skeptic (FR-033's fixtures)
revisit_when: the one retry is found to make the Skeptic materially
---
**revisit_when:** the one retry is found to make the Skeptic
materially less effective than a second named rung would — the
fallback ladder is then the thing to extend, not this record.

**The call taken.** One retry, on the Skeptic's named fallback rung
(rung 0 plus ENS-GSP-INDEP-001 FR-020's one fallback), and no more. If
the retry also fails to produce a valid envelope, the record is
written `answered: implicit-unavailable`, the posted comment says so
and that the owner's merge decides, and the PR is ready.

**Why one retry, not zero and not more.** Zero would make
`unavailable` indistinguishable from a verdict nobody tried to get;
the fallback rung already exists for every other path through this
lane (FR-024) and spending it once before giving up costs nothing new.
More than one would need a second named fallback, which
ENS-GSP-INDEP-001 FR-020's own §5 names a non-goal for a checking role
(§5.11); inventing a ladder for this one case alone would couple this
unit to a decision that document has not made.

**What reversing it changes.** One line in FR-033: the retry count.
Zero retries would make FR-033 degenerate to "unavailable is always
`implicit-unavailable`"; two or more would need
ENS-GSP-INDEP-001's own ladder extended first.

## Alternatives considered

Zero retries (treat the first failure as final) — rejected because
the fallback rung is free to try and already paid for by FR-024.
An unbounded ladder — rejected; see above.

## Risks and failure modes

A Skeptic that is unavailable on both rungs posts no push-back at all
on that PR. *Mitigation:* the incident row and the comment both say
so, so the gap is visible, not silent (§7).
