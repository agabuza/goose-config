id: OD-GSP-QUOTA-001-002
title: Does an unanswerable quota question stop the loop or let it run?
status: accepted
decided_by: owner
date: 2026-10-21
scope: ENS-GSP-QUOTA-001 FR-015, FR-016
supersedes: none
enforced_by: tests/quota (FR-015 fail-open cases)
revisit_when: a run proceeds on unknown and burns a lane that a working …
---
**Accepted by the owner on 2026-10-21** at the default recorded below.

**revisit_when:** a run proceeds on unknown and burns a lane that a
working endpoint would have saved

**Proposed: fail OPEN.** An `unknown` verdict — endpoint unreachable,
non-200, unparsable body, credentials missing or expired, no adapter for
the provider — changes nothing: the attempt runs, the lane builds its
setup, the park probes, and the circuit plus `classify_out` remain the
safety net they are today.

The reason is the shape of the dependency. Both endpoints are
undocumented (OD-GSP-QUOTA-001-003). Fail-closed would mean that the day
`chatgpt.com/backend-api/wham/usage` moves, every Codex rung reads
exhausted and the orchestrator stops working — a new, self-inflicted
outage caused by a check that exists only to save tokens. A monitoring
signal that can halt the thing it monitors is worse than no signal.

What it costs: on an outage the loop goes back to exactly today's
behaviour, including today's wasted setup. That is the floor this unit
can never fall below, and it is the floor we are on now.

FR-016 is what keeps fail-open from being silent: one `note` per process
per rung naming the reason, so an endpoint that has quietly moved shows
up in the logs of the next run rather than in a surprise about spend.

Reversing it is a comparison in one place — treat rc 4 as rc 3 at the
`goose_run` and lane call sites — plus the `tests/quota` cases that pin
fail-open. The owner should expect that choice to make an endpoint
change a full outage.
