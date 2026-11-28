id: OD-GSP-SKEPTIC-001-028
title: Does ask mode replace either of the two PR-point Skeptics?
status: proposed
decided_by: drafter (delegated, ENS-WORKFLOW-001 FR-020)
date: 2026-11-25
scope: ENS-GSP-SKEPTIC-001 §1, §5.9, §5.13, FR-022, FR-042
supersedes: none
enforced_by: tests/skeptic, FR-042's three-record lineage case
revisit_when: a window shows every spec-PR verdict agreeing with the
---
**enforced_by:** `tests/skeptic`, FR-042's cases: an answered ask does
not make `gsp ready` pass for a PR with no per-head record, a
`PROCEED` per-head record does not answer an open ask, and a full
fixture lineage produces three records and three verdicts — the two
PR points each pose one owner question on a non-`PROCEED` verdict,
and the ask poses one only on `RECONSIDER`.

**revisit_when:** a window shows every spec-PR verdict repeating its
ask verdict, which would be evidence the second point is paying for
information the first already bought.

**The call taken: no. Three points, in a fixed order, none replacing
another.** Ask first, on the request; then the specification PR at
READY; then the implementation PR at READY. FR-022's seven PR-point
call sites are unchanged by v1.1.0 — not their position, not their
arms, not their stop, not their message.

**Why they do not collapse into one.** They ask different questions
about different artefacts. "Should this be built, and is there a
slimmer way" is answerable from a brief and a map; "is this document
the right change for this repository" needs the document; "was this
built the way this repository builds things" needs the diff. A
`PROCEED` on a brief says nothing about the document the brief
produced, which is §5.8's own argument one level up: a verdict is bound
to the thing it judged.

**Why the order is fixed and cheapest-first.** Ask mode is one model
call against a map; the PR points are one call each against a tree and
a diff. Putting the cheapest refusal first is `ENS-GSP-FREEZE-001`
§0.3's rule, which §5.10 already applies to the two stops in a build
arm, and it means the expensive reads are only ever paid for work an
ask licensed.

**What this costs, stated.** Up to three Skeptic calls across the life
of one piece of work, and up to three owner questions. §7 carries the
latency of the third one — the new one — and §9 counts all three so the
cost is a number rather than an impression.

**Alternatives considered.** Ask mode replaces the spec-PR point —
rejected: the document is the artefact the owner merges, and the point
that reads it is the owner's `-003`, an accepted record this drafter
may not reverse. Ask mode replaces both PR points — rejected for the
same reason twice over, and it would make the whole gate depend on a
brief rather than on what was built. One record covering all three —
rejected: `-014` already settled that a verdict is bound to one
artefact, and a shared record would license the change it objected to.

**What reversing it changes.** Nothing in §5.9 — a reversal here is a
reversal of `-003` or `-004`, which are the owner's accepted records,
not this one. What this record can be reversed to is a narrower order:
dropping the ask point, which is `-024`'s table emptied.
