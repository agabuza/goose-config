id: OD-GSP-CONT-001-001
title: Does a new-scope finding count toward the round cap, or earn a grace …
status: accepted
decided_by: owner
date: 2026-10-05
scope: ENS-GSP-CONT-001 FR-012
supersedes: none
enforced_by: none
revisit_when: the cap repeatedly stops PRs on late new-scope findings
---
**title:** Does a new-scope finding count toward the round cap, or earn
a grace round?

a `new_scope: true` finding counts toward FR-010's round-cap total like
any other open item (the interim default)

No longer blocks MERGE of the implementing PR (ENS-GSP-CONT-001 §7 item
10).

## Background (moved from ENS-GSP-CONT-001 §0.1)

A finding first raised after round 2 is tagged `new-scope` (FR-005) because
the reviewer found it late, through no fault of the PR's original scope.
FR-012 must decide whether such a finding still counts toward FR-010's
round-cap total, or earns the PR a grace round exempt from the count.
Counting it is simpler and keeps the cap a hard ceiling on elapsed cost
regardless of fault; exempting it is fairer to an author who did everything
asked in the original rounds. **Interim default (FR-012): it counts.** This
is OD-GSP-CONT-001-001, accepted by the owner on 2026-10-05.
