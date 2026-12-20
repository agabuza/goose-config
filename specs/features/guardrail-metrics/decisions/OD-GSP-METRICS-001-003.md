id: OD-GSP-METRICS-001-003
title: The initial threshold values, every one a proposal
status: proposed
decided_by: drafter (delegated, ENS-WORKFLOW-001 FR-020)
date: 2026-11-13
scope: ENS-GSP-METRICS-001 §5.6's table; FR-019, FR-022, FR-031
supersedes: none
enforced_by: tests/metrics (a breach at each op, against fixtures)
revisit_when: two weekly snapshots exist, which is the owner's own …
---
**scope:** ENS-GSP-METRICS-001 §5.6's table of initial limits;
FR-019, FR-022 and FR-031 (the address each row carries)

**revisit_when:** two weekly snapshots exist — the owner's own stated
condition for setting the real values

**Proposed: the assessment's suggested limits, narrowed to metrics
this unit computes.** The owner said the initial thresholds are
proposals recorded as a delegated decision, to be ratified after two
weekly snapshots. This is that record. The seventeen rows in §5.6 are
the 2026-11-13 assessment's §4.2 suggestions minus every row whose
metric §3.3 shows is not computable today — there is no threshold on
parked duration, on fix-failure rate, or on per-PR cost, because
there is no number to breach.

Each row addresses exactly one scalar, by `id`, `scope` and `select`
(FR-031), so what the owner ratifies is seventeen limits against
seventeen named addresses and not a limit against a metric that holds
several numbers. The zero-coverage rule is **not** one of these rows:
it is FR-018, it carries no limit to tune, and it is not subject to
this ratification.

Two rows are not the assessment's and are called out so a reviewer
does not have to find them. `A3 unverified share, max 0.00` follows
the assessment's "unverified >0" literally. `C1 rounds to READY, p50,
max 2` is the assessment's "p50 >2" with the cap-equals-p90 clause
dropped, because the round cap is per-PR and overridable, so a
threshold against it would move under its own subject.

**v1.0.5 adds three more, under the same terms.** `E1`, `E2` and `E3`
(§5.4 family E, FR-032) carry no assessment line at all — lead time was
not among the 2026-11-13 assessment's metrics — so their limits are
first proposals with no prior measurement behind them, not a narrowing
of an existing suggestion. The table is now twenty rows, not seventeen,
and this record's `ratified: false` and two-snapshot condition cover
all twenty identically.

Every row carries `ratified: false` until the owner edits the file, and
FR-022 prints that on every `check` line. An unratified limit still
breaches and still writes its incident — a proposal that did nothing
for two weeks would produce no evidence to ratify from, which would
defeat the owner's own condition.

Reversing this record costs one edit to one checked-in file and
nothing in §4, §5.7 or §8.
