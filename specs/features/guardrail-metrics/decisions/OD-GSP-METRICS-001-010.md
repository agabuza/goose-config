id: OD-GSP-METRICS-001-010
title: The weekly run takes the snapshot and then checks it
status: proposed
decided_by: drafter (delegated, ENS-WORKFLOW-001 FR-020)
date: 2026-11-13
scope: ENS-GSP-METRICS-001 FR-023; reads against FR-007 and FR-025
supersedes: none
enforced_by: tests/metrics (the trigger writes a breach incident)
revisit_when: incidents.log fills with metrics rows nobody reads, …
---
**scope:** ENS-GSP-METRICS-001 FR-023; reads against FR-007 and
FR-025

**revisit_when:** `incidents.log` fills with `metrics` rows nobody
reads, which would mean the thresholds, not the cadence, are wrong

**Proposed: snapshot, then check.** The owner asked for an automatic
weekly run and, separately, for a `check` that exits non-zero and
writes one incident per breach. They did not say whether the weekly
run also checks. Taking the snapshot and stopping would mean a breach
is only ever noticed by somebody who remembers to type `gsp metrics
check` — which is the habit this unit exists to replace. The
assessment's own sentence points the same way: "Breaches go to
`incidents.log` and `gsp incidents improve`".

Nothing about FR-025 bends to accommodate it. The detached process's
exit code dies with the process, so a breach never turns a green `gsp
build` red; what survives is the incident row, which is where `gsp
incidents` already looks. That separation is also why
OD-GSP-METRICS-001-011 — should a breach ever halt a command? — is a
question left to the owner rather than answered here.

If the owner answers the other way, FR-023 loses one sentence, the
weekly run writes only the snapshot, and `check` becomes operator-only.
