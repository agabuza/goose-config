id: OD-GSP-TELE-001-001
title: Confirm "known cost" excludes a registry-computed estimate
status: accepted
decided_by: owner
date: 2026-10-01
scope: ENS-GSP-TELE-001 FR-014
supersedes: none
enforced_by: none
revisit_when: `gsp usage` ever derives a cost from a registry rate instead of …
---
**revisit_when:** `gsp usage` ever derives a cost from a registry rate
instead of `usage_ledger.cost`

`usage_ledger.cost IS NOT NULL` is the sole definition of "known cost";
a `libexec/models.json` rate may be displayed, labelled as an estimate,
but is never counted toward cost coverage

No longer blocks MERGE of the implementing PR (ENS-GSP-TELE-001 §7 item
9).
