id: OD-GSP-METRICS-001-013
title: What the real thresholds are, after two weekly snapshots
status: proposed
decided_by: owner
date: 2026-11-13
scope: ENS-GSP-METRICS-001 §5.6, FR-019, FR-022
supersedes: none
enforced_by: tests/metrics (check marks every unratified line)
revisit_when: the second weekly snapshot is written - the owner's own …
---
**scope:** ENS-GSP-METRICS-001 §5.6, FR-019 and FR-022

**revisit_when:** the second weekly snapshot is written — the owner's
own stated condition

**Open, and owner-only, by the owner's own instruction.** The problem
statement of 2026-11-13 says the initial thresholds are proposals "for
the owner to ratify after two weekly snapshots". This row is where
that ratification is tracked; the values themselves are
OD-GSP-METRICS-001-003.

Nothing waits on it. Until it closes, every threshold carries
`ratified: false`, FR-022 makes `check` say so on each line it prints,
and a breach still exits non-zero and still writes its incident —
because two weeks of a proposal that enforced nothing would produce no
evidence to ratify from.

It closes when the owner edits `libexec/metrics-thresholds.yaml` in a
reviewed PR, which is the mechanism OD-GSP-METRICS-001-002 records.
