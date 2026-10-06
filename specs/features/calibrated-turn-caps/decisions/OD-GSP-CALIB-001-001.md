id: OD-GSP-CALIB-001-001
title: Confirm the success-metric target capped-rate
status: accepted
decided_by: owner
date: 2026-10-05
scope: ENS-GSP-CALIB-001 §6
supersedes: none
enforced_by: none
revisit_when: the first post-install measurement misses the target
---
the target is <=10% combined Spec Reviewer + PR Reviewer capped-rate
over a comparable 7-day window after install, down from the 32.4%
baseline measured 2026-09-28..10-05

No longer blocks MERGE of the implementing PR (ENS-GSP-CALIB-001 §7 item
9).

## Background (moved from ENS-GSP-CALIB-001 §0.4)

Unlike ENS-GSP-TELE-001's
">=90%" (issue #27's own "Done when" line), issue #66 states no numeric
target for how low the capped-round rate should fall after this change
installs — only that it should fall. §6 proposed <=10%, carried as
**OD-GSP-CALIB-001-001**; the owner accepted it
on 2026-10-05, so it no longer blocks merging the implementing PR.
