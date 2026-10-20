id: OD-GSP-HARD-001-001
title: Confirm FR-005 timeout defaults
status: accepted
decided_by: owner
date: 2026-10-20
scope: ENS-GSP-HARD-001 FR-005
supersedes: none
enforced_by: none
revisit_when: a role is killed at its FR-005 default while still working
---
Accepted with one change. Every FR-005 default stays as proposed —
spec-author 1200; spec-review, spec-verify and spec-draft 1500;
pr-review 1500; impl 5400; every other recipe 600 — except pr-fix,
which becomes 2400 (was 1800).

Reason: on 2026-10-19 two Opus pr-fix runs were killed at 1800 s while
still working, and the night run used `GSP_TIMEOUT_PR_FIX=2400` without
a timeout.

This record no longer blocks implementation under FR-027. The previous
`revisit_when` — "the owner confirms, changes, or rejects the proposed
timeout defaults" — is spent by this decision and is replaced above.

`bin/gsp` and `tests/` still encode pr-fix 1800; bringing them to 2400
is the implementing change's work, not this record's.
