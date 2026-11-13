id: OD-GSP-ASBUILT-001-003
title: When the selection exceeds `--max`, what runs first?
status: proposed
decided_by: owner
date: 2026-11-09
scope: ENS-GSP-ASBUILT-001 FR-003 (the per-document marker), FR-005 …
supersedes: none
enforced_by: tests/asbuilt (FR-005's two-run case)
revisit_when: a report shows a document reached last by the order was …
---
**scope:** ENS-GSP-ASBUILT-001 FR-003 (the per-document marker),
FR-005 (the order)

**revisit_when:** a report shows a document reached last by the order
was the one that had drifted all along

**Proposed: least-recently-swept first, and the state file remembers
per document.** The order is: never swept, oldest marker first; then
the larger count of changed cited paths; then index path order, so it
is total and deterministic. `$GSP_CACHE/asbuilt.state` therefore
carries one `doc` line per document as well as the single `sweep` line
the problem statement dictated.

This is an addition to what was dictated, and it is not cosmetic. The
dictated rule — the swept sha advances only when the whole selection
completed — is right, but on its own it starves: measured 2026-11-09,
every merge in this repository selects 6–16 of 16 candidates, so with
`--max 5` the selection always truncates, the sha never advances, the
next run re-selects the same set, and documents 6–16 are verified
never. The per-document marker is the smallest thing that fixes it:
the full-sweep sha keeps exactly the meaning it was given, and
progress inside a truncated run is still recorded, so eight bounded
sweeps reach all 39 storefront documents.

The alternative orders were considered and rejected: most-changed-first
(a document whose `package.json` citation moved outranks one whose
`bin/gsp` claim rotted, and it can starve a document for ever just as
badly), and index order (deterministic, and starves the tail of the
corpus permanently). Most-changed survives here as the tie-break,
where it costs nothing.

If the owner prefers a different first key, FR-005's sort changes and
FR-003's `doc` line stays: the report needs it to say what was swept
under any order.
