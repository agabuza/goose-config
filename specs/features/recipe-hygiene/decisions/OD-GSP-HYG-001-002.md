id: OD-GSP-HYG-001-002
title: How much of the "no `{{ }}` before the final section" lint applies today?
status: accepted
decided_by: owner
date: 2026-10-06
scope: ENS-GSP-HYG-001 FR-006
supersedes: none
enforced_by: none
revisit_when: a listed recipe is rewritten
---
the fixed exception list (`impl.yaml`, `pr-fix.yaml`, `retro.yaml`,
`spec-author.yaml`, `ui-check-code-aware.yaml`) stands; a recipe leaves
it only by being rewritten, and no recipe is added to it (the interim
default)

No longer blocks MERGE of the implementing PR (#76, merged 2026-10-06).

## Background (moved from ENS-GSP-HYG-001 §0.2)

Checked against every non-dashscope recipe (`instructions:` block only,
before any `prompt:`/`activities:` boundary): `impl.yaml:94`,
`pr-fix.yaml:55,84,160`, `retro.yaml:40,43,48`, `spec-author.yaml:185`, and
`ui-check-code-aware.yaml:84,86` all interpolate a parameter inside static
instruction prose today, same as `pr-review.yaml` and `spec-review.yaml`
before this unit's reorder. A lint that fails on first introduction would
force an unplanned rewrite of five recipes this unit was never asked to
touch (0.1), on top of the two it was. **Interim default (FR-006): the lint
carries a fixed, named exception list** — `impl.yaml`, `pr-fix.yaml`,
`retro.yaml`, `spec-author.yaml`, `ui-check-code-aware.yaml` — exempted from
this one rule only, until a future unit migrates each and removes it from
the list one at a time. `pr-review.yaml` and `spec-review.yaml` are NOT on
the list; this unit must bring them to zero violations (§4.3). This is
OD-GSP-HYG-001-002, accepted by the owner on 2026-10-06.
