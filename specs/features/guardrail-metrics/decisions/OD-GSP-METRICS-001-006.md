id: OD-GSP-METRICS-001-006
title: A metric with no data is null with a reason; coverage is a metric
status: accepted
decided_by: owner (2026-11-13, problem statement)
date: 2026-11-13
scope: ENS-GSP-METRICS-001 FR-004, FR-017, FR-018
supersedes: none
enforced_by: tests/metrics (the empty-cache and zero-coverage cases)
revisit_when: a null_reason string is ever read by a program rather …
---
**scope:** ENS-GSP-METRICS-001 FR-004, FR-017, FR-018

**revisit_when:** a `null_reason` string is ever read by a program
rather than a person, at which point it needs a code as well as prose

**Accepted, the owner's own words.** Each metric names its source and
is `null` with a reason when its data is missing; coverage of the
snapshot is itself reported.

FR-018 adds the one consequence the owner's sentence implies but does
not spell out: a family at zero coverage breaches on its own. Without
it, a source that moves takes every metric over it to `null` and the
snapshot still prints a table that looks healthy — which is exactly
the silent blind spot the `null`-with-a-reason rule exists to prevent.
That addition is the drafter's, and it is the only part of this record
an owner reversal would have to touch.
