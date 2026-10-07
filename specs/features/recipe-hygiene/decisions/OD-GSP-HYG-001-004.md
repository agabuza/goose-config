id: OD-GSP-HYG-001-004
title: Does `ui-check-code-aware.yaml` belong in this unit's deletion list?
status: accepted
decided_by: owner
date: 2026-10-06
scope: ENS-GSP-HYG-001 FR-001
supersedes: none
enforced_by: none
revisit_when: a future unit audits recipes unreachable from `bin/gsp`
---
no — it stays (the interim default), though unreachable from `bin/gsp`,
because it does not match the `*-dashscope` pattern issue #31 names

No longer blocks MERGE of the implementing PR (#76, merged 2026-10-06).

## Background (moved from ENS-GSP-HYG-001 §0.4)

`ui-check-code-aware.yaml` has zero references anywhere in `bin/gsp`
(`grep -c ui-check-code-aware bin/gsp` = 0) — unreachable from gsp exactly
like the six named recipes, confirmed by the same test issue #31 applied to
them. It is not named in the problem statement or issue #31, because its
name does not match the `*-dashscope` pattern both cite, even though it IS
a DashScope recipe (`goose_provider: dashscope`, `goose_model:
qwen3.8-flash`) and is, on the "Done when: No recipe is unreachable from
gsp" bar, exactly the same kind of dead file. Deleting it now would satisfy
that bar fully; leaving it keeps the literal six-item list the requester
gave. **Interim default: leave it.** It is new scope this unit was not
asked for, and issue #31's own title and "Proposed fix" list both stop at
six names. This is OD-GSP-HYG-001-004, accepted by the owner on
2026-10-06.
