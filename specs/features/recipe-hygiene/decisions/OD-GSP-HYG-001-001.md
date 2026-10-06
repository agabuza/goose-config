id: OD-GSP-HYG-001-001
title: Does "review/author recipes" reach beyond pr-review and spec-review?
status: accepted
decided_by: owner
date: 2026-10-06
scope: ENS-GSP-HYG-001 §3
supersedes: none
enforced_by: none
revisit_when: a cache-read baseline shows either recipe below the 85% target
---
no — the cache-friendly reorder is scoped to `recipes/pr-review.yaml`
and `recipes/spec-review.yaml` (the interim default), leaving
`spec-author.yaml` and `pr-fix.yaml` for a future unit

No longer blocks MERGE of the implementing PR (#76, merged 2026-10-06).

## Background (moved from ENS-GSP-HYG-001 §0.1)

The problem statement asks to "reorder review/author recipes." The only
baseline evidence naming specific roles is the #48 snapshot (comment
5920608121): PR Reviewer 72%, Spec Reviewer 78%, Spec Author 91%. Spec
Author already clears the 85% bar issue #29 sets, and no cache-read figure
exists for PR Fixer in that snapshot at all. Reordering spec-author.yaml or
pr-fix.yaml now would touch recipes this unit has no baseline number to
judge against. **Interim default (§3, FR-009/FR-010): scope the reorder to
`recipes/pr-review.yaml` and `recipes/spec-review.yaml` only** — the two
recipes the baseline table and the success metric (§6) actually name.
spec-author.yaml and pr-fix.yaml are left for a future unit if their own
profiling later shows the same problem. This is OD-GSP-HYG-001-001,
accepted by the owner on 2026-10-06.
