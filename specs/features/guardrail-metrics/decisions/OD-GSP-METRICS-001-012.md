id: OD-GSP-METRICS-001-012
title: Do the round findings files get a retention policy, and whose?
status: proposed
decided_by: owner
date: 2026-11-13
scope: ENS-GSP-METRICS-001 §5.4 families A3 and C; FR-017, FR-027
supersedes: none
enforced_by: tests/metrics (an empty cache yields null, never zero)
revisit_when: family C's coverage falls below 50% in two consecutive …
---
**scope:** ENS-GSP-METRICS-001 §5.4 (`A3` and the whole of family C);
FR-017 and FR-027

**revisit_when:** family C's coverage falls below 50% in two
consecutive snapshots

**Open, and owner-only. None of §4 waits on it.** Every family C
metric, and the independence mix `A3`, is computed from
`$GSP_CACHE/pr<N>-round<R>.md` (`bin/gsp:skeptic_fix_round`, `5444`). No rule in
this repository prunes those files, and no rule protects them:
`gsp clean` (ENS-GSP-PROV-001 FR-012) sweeps locks, states, ledgers,
gate temporaries and attempt logs, and reaches none of them.

So the history those metrics depend on exists by accident rather than
by policy. The owner asked this unit to bound its *own* snapshots, and
FR-027 does. Reaching across and bounding — or guaranteeing — four
other documents' records would be this unit writing where §0.2 says it
only reads.

The failure is safe either way: if those files go, every affected
metric is `null` with a stated reason and family C's coverage falls,
which breaches on its own at zero (FR-018). What the owner settles is
whether a `gsp clean --rounds` arm is worth a later unit and what
window it would use — the same question the 2026-11-13 assessment
raises as a P0 retention item in its §4.1.3.
