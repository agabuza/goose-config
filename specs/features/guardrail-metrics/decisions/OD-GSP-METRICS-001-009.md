id: OD-GSP-METRICS-001-009
title: Retention is the newest 26 snapshots, plus the baseline
status: proposed
decided_by: drafter (delegated, ENS-WORKFLOW-001 FR-020)
date: 2026-11-13
scope: ENS-GSP-METRICS-001 FR-027, §5.8
supersedes: none
enforced_by: tests/metrics (the prune case, including the old baseline)
revisit_when: a diff is ever wanted against a snapshot older than …
---
**scope:** ENS-GSP-METRICS-001 FR-027 and §5.8

**revisit_when:** a diff is ever wanted against a snapshot older than
half a year that is not the baseline

**Proposed: 26, plus the baseline whatever its age.** The owner asked
for "retention of snapshots (bounded count)" and gave no number. 26
weekly snapshots is half a year — long enough that a seasonal or
quarterly argument has data behind it, short enough that the directory
stays a few hundred kilobytes. At roughly one file a week it is also a
bound nobody has to think about.

The exemption matters more than the number. A baseline is the thing
every `diff` compares against, so pruning it by age would silently
turn the second half of `gsp metrics diff` into "no baseline set".
FR-027 keeps the file the baseline names however old it is, and prunes
only after a successful write, so a `diff` can never delete the
snapshot it is reading.

What this record deliberately does not do is bound anything this unit
did not write. The round findings files, the run ledgers and the
command logs that families A, C and D read have no retention policy in
this repository, and giving them one here would be this unit reaching
across four other documents' records. That question is
OD-GSP-METRICS-001-012, open to the owner.

A different number is one constant.
