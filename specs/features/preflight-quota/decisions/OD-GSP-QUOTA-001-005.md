id: OD-GSP-QUOTA-001-005
title: Adopt the concurrency governor (M2) and its lane cap default
status: accepted
decided_by: owner
date: 2026-12-16
scope: ENS-GSP-QUOTA-001 §4.11 (FR-023, FR-024, FR-025, FR-026)
supersedes: none
enforced_by: tests/quota (FR-023..FR-026 cases)
revisit_when: the lane cap default (2) proves too small or too large …
---
**revisit_when:** the lane cap default (2) proves too small — capped
lanes park often enough that review throughput visibly drops — or too
large — a provider still reaches its hard limit with every lane at or
under the cap — against the 7 days after the implementing merge.

**Accepted: build the concurrency governor, at a lane cap of 2.** On
the orchestrator landscape review of 2026-12-16, the owner adopted M2 —
a cap on concurrent lanes per provider, an explicit `parked` lane state
visible in `gsp status`, and asked for — not granted — in `gsp cockpit`
pending ENS-GSP-COCKPIT-001 FR-008's own amendment, that resumes itself,
and a `GSP_MAIN` worktree lock enforcing in code the stagger rule
ENS-GSP-SKILL-001 FR-008 states as the operator's own job today. §4.11
is written to this record.

- **The cap's default is `GSP_QUOTA_LANE_CAP=2`, not a measured
  ceiling.** The problem this answers rests on two observations —
  Codex windows at 97-100 % in November 2026, and one Claude 5-hour
  stop on 2026-12-16 — not the sixty-eight refusals FR-001..FR-022 were
  sized against. A default of 2 is small enough to visibly change
  behaviour (today there is no cap at all) without claiming evidence
  this unit does not have. It is an env default, not a redraft, to
  raise or lower (§0.4).
- **A parked lane holds no lock another lane needs.** FR-024 writes its
  `parked` entry, and FR-025 waits, before any per-PR lock or
  `git clone`/`git worktree add` — the same ordering FR-010 already
  uses for a hard-limited lane. This is what keeps a capped lane from
  becoming the next bottleneck it was meant to prevent.
- **Waiting on the cap spends no tokens and runs no daemon.** FR-025's
  poll is a directory read and an `flock`, never a model call and never
  a background process; the lane that is parked is the lane that waits,
  exactly as `wait_for_provider` already does for a hard quota verdict.
- **An `unknown` quota verdict is unaffected.** FR-023 counts lanes, not
  verdicts; FR-015's fail-open for the rung check beside it is
  untouched.
- **A work queue is deferred (landscape-review alternative A3), and
  cross-machine use is out of scope.** FR-024 reads and reports a
  `parked` state; it does not schedule, prioritise or retry on a lane's
  behalf, and the cap and the `GSP_MAIN` lock are both per-machine
  state, like the quota cache they sit beside.

What it costs, stated plainly: a cap of 2 will park a third concurrent
lane against a provider that, before this unit, would simply have run
and drawn on the same shared window — so some work that used to start
immediately now waits on a filesystem check instead. That is the whole
trade this record accepts: slower starts for lanes that would otherwise
race each other down to the same limit with no visibility into why.

Retuning is one number, `GSP_QUOTA_LANE_CAP`, read fresh by FR-023 on
every lane start; nothing else in §4.11 depends on its value. Removing
the governor entirely is a bigger change than a number — FR-024's
`parked` state, FR-025's wait and FR-026's lock all exist because a cap
exists to park against.

The alternative considered and rejected: a work queue that orders and
retries parked lanes centrally. Deferred by the owner on the same
landscape review (A3) as a disproportionate answer to two observations;
FR-024's `parked` state is readable precisely so that if the queue is
ever needed, the evidence for it will already be on disk.
