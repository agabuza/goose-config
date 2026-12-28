id: OD-GSP-CONT-001-008
title: Size GSP_NOTRUN_BACKOFF_BASE at 60s and GSP_NOTRUN_BACKOFF_BUDGET at
  1800s; both provisional, no incident-backed sizing yet
status: proposed
decided_by: drafter (interim default, not yet put to the owner)
date: 2026-12-27
scope: ENS-GSP-CONT-001 FR-039
supersedes: none
enforced_by: ENS-GSP-CONT-001 FR-039
revisit_when: a sample of real delayed re-runs exists after §4.9 ships —
  how often the first delay clears the outage versus how often the
  budget is spent before it does, over the first 20 PRs that take at
  least one delayed re-run
---

**The call taken.** §4.9 (FR-035..FR-039) needs two magnitudes neither
the brief nor this document's own evidence sizes: how long the first
delayed re-run waits, and how much total wait a chain gets before it
gives up and exits exactly as it does today. Issue #382's own evidence
(§2) establishes that the problem is real — 17 `timeout` rows and 10
`not-run` rounds in one working day — but says nothing about how long a
typical transient outage actually lasts, which is the one fact that
would size either number correctly. This record carries two interim
defaults so §4.9's drafting was not blocked on a baseline that does not
exist yet, the same role OD-GSP-CONT-001-005 and OD-GSP-CONT-001-007
already play for `GSP_NOTRUN_RETRIES`, `GSP_CASE_CHURN_CAP` and
`GSP_CASE_SCOPED_DIFF_LIMIT`.

`GSP_NOTRUN_BACKOFF_BASE` defaults to **60 seconds**: a provider outage
short enough to matter at all is unlikely to clear in under a minute,
and 60s is small enough that three doublings (60/120/240) still land
well inside a half-hour budget. `GSP_NOTRUN_BACKOFF_BUDGET` defaults to
**1800 seconds** — not a fresh guess, but `GSP_WAIT_MAX`'s own existing
default (§2), reused on the reasoning that an operator who already
accepted a 30-minute park for a known quota reset is accepting the same
order of magnitude for an unknown-length transient one.

**Why provisional.** Neither figure has the kind of baseline FR-010's
round cap (OD-GSP-CONT-001-003, the 2026-10-18 retro's 58-of-222 late
rounds) or `GSP_NOTRUN_RETRIES` (OD-GSP-CONT-001-005) does. Issue
#382's own count is a rate (rows per day), not a duration (how long one
outage lasts), and a rate cannot size a backoff schedule on its own.

**The measurement that must exist first.** Once §4.9 ships and
`GSP_NOTRUN_BACKOFF_RETRIES` is set to a non-zero value by at least one
operator, FR-038's own `notrun-delay` incident rows are the record: how
many of the first 20 PRs that take at least one delayed re-run clear on
attempt 1 (60s) versus need the budget's later doublings, and how often
the 1800s budget is spent with the class still eligible when it runs
out. A high early-clear rate says 60s is well-chosen; a high
budget-exhaustion rate says either number is too small for the outages
this unit actually meets.

**Alternatives considered and rejected.** Borrowing `GSP_WAIT_MAX`'s
own 1800s for the budget only, with no base-delay default at all
(requiring an operator to set one explicitly) — rejected because a
required variable with no suggested value is indistinguishable, in
`gsp --help`'s env block, from one nobody has thought about; a stated
default that is openly provisional is more honest than a mandatory
field with no guidance. A linear schedule (a fixed delay repeated,
rather than doubling) — rejected because a fixed interval is not the
growing delay the brief itself asks for ("growing delays"), and this
corpus sets no precedent either way for the shape a retry's own
backoff takes.

**What reversing it changes.** Raising or lowering either default once
the measurement above exists is a one-line edit to FR-039 and its test
fixture's expected delay sequence; it reopens neither FR-035..FR-038
nor `GSP_NOTRUN_RETRIES`'s own sizing (OD-GSP-CONT-001-005), which
stays exactly as provisional as it was until its own measurement is
read in turn.
