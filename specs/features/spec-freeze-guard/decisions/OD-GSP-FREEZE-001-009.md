id: OD-GSP-FREEZE-001-009
title: How does the corpus-regression case stay index-derived?
status: accepted
decided_by: owner (2026-11-30, written instruction to PR #223)
date: 2026-11-30
scope: ENS-GSP-FREEZE-001 §8.3, FR-015
supersedes: none
enforced_by: tests/freeze, FR-015's known-agreed/known-not-agreed case
revisit_when: a known-agreed or known-not-agreed anchor document's own
---
**revisit_when:** a known-agreed or known-not-agreed anchor document's
own `Status:` line changes, which would need a different anchor
chosen so the case keeps testing both branches of the verdict.

**The call taken (accepted, owner, 2026-11-30, written instruction to
PR #223).** FR-015's original form pinned a literal twenty-two-row
table and an exact count, so a spec PR that added a governing document
(ENS-GSP-PROSE-001, goose-config#212) turned main red until a later
implementation PR added the row — issue #182's exact evidence,
repeating the shape issue #45 first reported. The amendment replaces
the literal list with `libexec/gsp-spec-index`'s own corpus index as
the row source, and narrows what the case still asserts to two anchor
documents' classification rather than every document's.

**Why two anchors, not zero.** FR-015 existed to catch a classifier
regression, not only a corpus-size regression. Dropping every
per-document assertion would let a bug in `gsp-freeze agreed` pass
silently as long as the row count still matched. One known-agreed and
one known-not-agreed anchor keep both branches of the verdict under
test without re-encoding the whole corpus.

**Why not re-derive the full expected table from the index too.** The
index can enumerate documents; it does not independently know which
are agreed, because that is exactly the fact `gsp-freeze agreed`
computes. A table built from the index's own data would compare the
gate against itself and could not catch a regression in the gate's
own logic — the defect FR-004's fixed fixture bank (§8.1) already
exists to catch instead, over text that never changes with the corpus.

**What this changes.** FR-015's requirement and acceptance text (§8.3)
and §10 item 2. No code changes here: `tests/freeze` and
`libexec/gsp-freeze` are amended by the implementing PR that follows
this one, per ENS-WORKFLOW-001 FR-002 (H-06 is unaffected).

**Alternatives considered.** Keep the full table and bump the count by
hand on every spec PR — rejected: this is the status quo issue #182
reports broken, since a spec PR's own writer may not edit `tests/`.
Delete the corpus regression case outright — rejected: it would drop
coverage for every document, not narrow it, and nothing would catch a
classifier regression until `gsp build` hit a real document in
production use.
