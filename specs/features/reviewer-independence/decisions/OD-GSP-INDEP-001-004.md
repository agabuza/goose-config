id: OD-GSP-INDEP-001-004
title: Where is "cooling or quota-hard" evaluated, given the filter runs first?
status: proposed
decided_by: owner (delegated; drafted here for ratification)
date: none
scope: ENS-GSP-INDEP-001 FR-010, FR-011, FR-012
supersedes: none
enforced_by: tests/independence (§7 item 1 case 3, Codex cooling)
revisit_when: a pre-flight check for cooling and quota moves ahead of rung …
---
**revisit_when:** a pre-flight check for cooling and quota moves ahead
of rung selection for some other reason, at which point the predicate
form becomes free and this substitution becomes unnecessary

**Proposed: as an ordered tail, evaluated by the existing attempt
loop — not as a predicate at selection time.**

The problem statement asks the filter to apply
OD-GSP-INDEP-001-002's same-vendor fallback when "none remain or all
remaining are cooling or
quota-hard". Taken literally that cannot be done where the filter runs.
The filter is `bin/gsp:quota_parked_line`, in rung *selection*. The circuit check is
`bin/gsp:quota_lane_gate` and the pre-flight quota check is `bin/gsp:quota_sweep_gate`, both
inside the per-rung attempt loop, both after selection, and the quota
one costs one HTTP call per rung (ENS-GSP-QUOTA-001 FR-009, which
placed it there deliberately so that a parked rung costs nothing and a
same-rung retry re-reads the cache).

Predicting them at selection would mean reading the circuit a second
time for every rung and spending a quota probe on rungs the loop may
never reach — the exact cost ENS-GSP-QUOTA-001 exists to avoid.

**What is substituted, and what is preserved.** FR-010 keeps the
dictated outcome and moves the mechanism: selection appends the
same-family non-identical rungs behind the independent ones as a marked
tail, and `goose_run`'s existing loop steps into that tail only after
every independent rung ahead of it was skipped as cooling, skipped or
deferred by the quota check, or attempted and failed. That is
OD-GSP-INDEP-001-002's condition, evaluated once, by the code that
already evaluates it. The
observable outcome is identical: an author-family rung serves a review
only when nothing independent could.

What is given up: the decision is no longer *legible at selection
time*. A log reader cannot tell from the `skip-independence` rows alone
whether the tail will be reached; they have to read the
`skip-cooldown` and `skip-quota` rows that follow, which is the same
reading any other ladder walk already requires. FR-014's provenance
line closes the gap where it matters, on the round itself: it states
`same-vendor fallback` when the served rung came from the tail.

The rejected alternative is a `--dry-run` style pre-pass over the
circuit and the quota cache at selection. It is implementable — the
circuit read is local and cheap — but the quota half is not cacheable
without either a stale answer or a probe per rung, and a predicate that
is right about cooling and guessing about quota is worse than a tail
that is right about both.
