id: OD-GSP-SPECQ-001-003
title: Does the merged skeleton keep its Version history row?
status: proposed
decided_by: drafter (delegated by the owner, 2026-11-09)
date: 2026-11-09
scope: ENS-GSP-SPECQ-001 §0.4, FR-002, §5, §7
supersedes: none
enforced_by: none
revisit_when: the owner directs the row be replaced by the …
---
**revisit_when:** the owner directs the row be replaced by the
`**History:**` pointer, which is a one-line change to
`recipes/templates/spec-skeleton.md` and nothing else

**The call taken: yes, it is carried through unchanged.** The merged
skeleton keeps `### 0.5 Version history (a 1.0.0 row)` exactly as both
embedded copies carry it today. FR-002 holds the rule and additionally
forbids the implementing PR from correcting the row unasked.

Why the conservative call. The owner asked for a merge of two copies
plus two new sections, and named the three resolutions they wanted
(§3's heading and the two headings). Re-dating a line they did not name
would be the drafter answering a question the owner did not put, which
`recipes/spec-write.yaml`'s own instructions forbid.

Why it is nevertheless recorded rather than ignored. The row is stale in
both corpora this one skeleton serves. In `agabuza/goose-config`,
ENS-GSP-CORPUS-001 FR-003 deleted every `## N. Version history` table
and replaced it with a one-line `**History:** see specs/changes/, newest
v<version>` plus a file under `specs/changes/`. The storefront corpus
has made the same move in fact: measured 2026-11-09, its documents
carry `**History:**` pointers and a `specs/changes/` directory. So a
drafter following the merged skeleton is told to write a table its own
corpus will delete, and the spec reviewer's record check will say so on
every new document — the cost ENS-GSP-SPECQ-001 §5 states.

What accepting the alternative would change: one line of
`recipes/templates/spec-skeleton.md`, from the `### 0.5` row to the
`**History:**` pointer, and one line of ENS-GSP-SPECQ-001 FR-002. No
other requirement, no test and no recipe moves, which is why this
record gates nothing.

`enforced_by` is `none` deliberately: the call is to change nothing, so
there is nothing for a test to hold. The `revisit_when` above is the
whole trigger.
