id: OD-GSP-SKEPTIC-001-016
title: Are the two owed amendments edits here, or follow-up specprs?
status: accepted
decided_by: owner
date: 2026-11-21
scope: ENS-GSP-SKEPTIC-001 §0.2, §4, §5.11, FR-023, FR-031
supersedes: none
enforced_by: tests/skeptic, FR-031's "byte-identical to base" case
revisit_when: the owner would rather read one PR than three, and
---
**Owner decision, 2026-11-22: accepted as drafted** (the owner, in
the operator session), confirming the call taken below — two
separate, ordered follow-up specification PRs — as the governing
answer, with #190 as item 1 and #189 as item 2.

**revisit_when:** the owner would rather read one PR than three, and
accepts a specification PR that amends three documents at once.

**The call taken: two follow-up specification PRs, neither an edit
here nor an edit in the implementing PR.** They are:

1. **ENS-GSP-INDEP-001** — add `skeptic` to FR-008's closed
   checking-role list and a `skeptic → GSP_SKEPTIC_FALLBACK_` row to
   FR-020's table. Ordered **before** the Skeptic's implementing PR;
   FR-023 states the behaviour for the interval if it is not merged.
2. **ENS-GSP-SPECQ-001** — amend FR-012 so the existence question is no
   longer `spec-review`'s to raise even as an OWNER entry, and drop the
   corresponding sentences from `recipes/spec-review.yaml` check f.
   **Not** a precondition: check f's OWNER route cannot fire today
   (§2.2), so the two questions do not conflict in the interval.

**Why not edits in this PR.** The problem statement asks for the
boundary amendment to be named "as a follow-up specpr rather than
editing a second specification in this PR". One specification PR that
amends three documents is also three reviews bundled into one verdict,
which is what ENS-WORKFLOW-001 §2 step 5's two-push shape exists to
avoid.

**Why not edits in the implementing PR, the way
ENS-GSP-SPECQ-001 FR-019 let `spec-paraphrase`'s amendment ride.**
Because ENS-GSP-FREEZE-001 guard 1 now forbids it: an implementation PR
whose own commits amend a specification is refused at exit 6, and
neither `specs/features/reviewer-independence/` nor
`specs/features/spec-quality/` falls in guard 1's three allowed areas.
The route FR-019 used is closed, and this record is what replaces it.

**What reversing it changes.** FR-031's two items become sections of
this document and of the implementing PR, FR-031's "byte-identical to
base" assertion is deleted, and FR-023's conditional is deleted with
it.
