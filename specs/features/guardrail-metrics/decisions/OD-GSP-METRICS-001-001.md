id: OD-GSP-METRICS-001-001
title: The command surface, the snapshot file, and the weekly cadence
status: accepted
decided_by: owner (2026-11-13, problem statement)
date: 2026-11-13
scope: ENS-GSP-METRICS-001 FR-002, FR-005, FR-006, FR-007
supersedes: none
enforced_by: tests/metrics (the subcommand and snapshot-path cases)
revisit_when: a second consumer needs a window that is not a week
---
**scope:** ENS-GSP-METRICS-001 FR-002, FR-005, FR-006, FR-007

**revisit_when:** a second consumer needs a window that is not a week,
so the ISO-week filename stops being the natural key

**Accepted, the owner's own words.** `gsp metrics [--days N]` computes
a snapshot and writes `$GSP_CACHE/metrics/<iso-week>.json`, printing a
compact table. `gsp metrics diff [<a> <b>]` compares two snapshots,
defaulting to latest against previous *and* latest against a stored
baseline. `gsp metrics baseline` sets that baseline. `gsp metrics
check` exits non-zero when any threshold is breached and writes one
incident per breach.

This is recorded rather than placed in §0.4 because it is a decision
the owner has already taken, not a question they left open. The
drafter's contribution is the file shape (§5.1) and the subcommand
spelling, neither of which changes what was decided.
