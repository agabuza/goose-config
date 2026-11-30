id: OD-GSP-FREEZE-001-009
title: How does the corpus-regression case stay index-derived?
status: accepted
decided_by: owner (by merge of PR #223)
date: 2026-11-30
scope: ENS-GSP-FREEZE-001 §8.3, FR-015
supersedes: none
enforced_by: tests/freeze, FR-015's index-enumeration case
revisit_when: libexec/gsp-spec-index's own index stops being able to
---
**revisit_when:** `libexec/gsp-spec-index`'s own index stops being
able to enumerate every governing document, which is what the case
now derives its rows from.

**The call taken (delegated; accepted on merge, H-07).** FR-015's
original form pinned a literal twenty-two-row table and an exact
count, so a spec PR that added a governing document
(ENS-GSP-PROSE-001, goose-config#212) turned main red until a later
implementation PR added the row — issue #182's exact evidence,
repeating the shape issue #45 first reported. The amendment replaces
the literal list with `libexec/gsp-spec-index`'s own corpus index as
the row source, and requires only that every indexed document
classifies without error — not which verdict or class it gets.

**Why this drops no coverage.** FR-015 existed to catch a classifier
regression, not only a corpus-size regression. The case's first draft
answered that with two named anchors, one known-agreed and one
known-not-agreed. FR-004's fixed fixture bank (§8.1) already asserts
every verdict and class, by id, over a text that never changes with
the corpus — the two anchors only re-asserted a corner of what FR-004
already covers for the whole corpus. Taking the Skeptic's SLIMMER at
PR #223's head (operator decision under the owner's standing
delegation), this record drops the anchor assertion rather than keep
a duplicate: agreed/not-agreed branch coverage stays with FR-004
alone, and the corpus case keeps only the enumerate-and-classify
check nothing else provides.

**Why not re-derive the full expected table from the index too.** The
index can enumerate documents; it does not independently know which
are agreed, because that is exactly the fact `gsp-freeze agreed`
computes. A table built from the index's own data would compare the
gate against itself and could not catch a regression in the gate's
own logic — the defect FR-004's fixed fixture bank (§8.1) already
exists to catch instead, over text that never changes with the corpus.

**What this changes.** FR-015's requirement and acceptance text (§8.3)
and §10 item 2, dropping the known-agreed/known-not-agreed anchor
assertion. No code changes here: `tests/freeze` and `libexec/gsp-freeze`
are amended by the implementing PR that follows this one, per
ENS-WORKFLOW-001 FR-002 (H-06 is unaffected).

**Alternatives considered.** Keep the full table and bump the count by
hand on every spec PR — rejected: this is the status quo issue #182
reports broken, since a spec PR's own writer may not edit `tests/`.
Delete the corpus regression case outright — rejected: it would drop
the enumerate-and-classify check for every document, not narrow it,
and nothing would catch a classifier regression until `gsp build` hit
a real document in production use. Pin two named anchor documents as
FR-015's own verdict assertions — rejected, 2026-11-30 (Skeptic
SLIMMER on PR #223's head): it duplicates FR-004's existing by-id
assertion of every verdict and class, and answers round 4's "Not
verified" F1 directly — no anchors are named because none are needed.
