id: OD-GSP-METRICS-001-011
title: Does a threshold breach ever stop a command?
status: proposed
decided_by: owner
date: 2026-11-13
scope: ENS-GSP-METRICS-001 FR-007 and FR-025
supersedes: none
enforced_by: tests/metrics (the trigger leaves the parent's exit code)
revisit_when: a breach is seen in incidents.log for three weeks …
---
**scope:** ENS-GSP-METRICS-001 FR-007 and FR-025

**revisit_when:** a breach sits in `incidents.log` for three weeks
running and nothing is done about it

**Open, and owner-only. The default kept: it never halts.** FR-007
makes a breach non-zero only when `gsp metrics check` is the command
the operator typed; FR-025 makes the weekly run unable to change the
primary command's exit code at all. So today a breach is evidence and
nothing else.

Whether a breach should one day halt `build` — the way
ENS-GSP-QUOTA-001 FR-010 halts a lane when every rung is `hard` — is a
policy call about enforcement, not about measurement, and the owner
holds it. It is recorded here rather than settled because settling it
would be the drafter granting itself a gate over the owner's own
commands.

Nothing in §4, §5 or §8 waits on the answer. A `yes` adds one
condition to the dispatch block and changes no metric, no threshold
and no file format.
