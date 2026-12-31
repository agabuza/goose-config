id: OD-GSP-GATES-001-008
title: What should FR-025's gate job timeout-minutes default to?
status: proposed
decided_by: owner
date: 2026-12-30
scope: ENS-GSP-GATES-001 FR-025
supersedes: none
enforced_by: tests/ci (FR-025 gate-job value)
revisit_when: the suite's median moves again, or issue #298 resolves
---
**The question.** FR-025 bounds the `gate` job at
`timeout-minutes: 30`, set when the suite measured about ten minutes
on the owner's host — OD-GSP-GATES-001-006's own reasoning called that
bound margin "over the same ~16-minute figure". The suite has grown to
about 5,450 checks; successful runner runs now measure a 27.7-minute
median (n=49, since 27 Dec), up from 16.9 minutes before that (n=99),
and a run crossing 30 minutes is cancelled and read as a red gate
rather than as a slow green one (issue #403). What should the bound be
now?

**The proposed answer.** `56` minutes — twice the 27.7-minute median,
rounded up to the next whole minute, which `timeout-minutes` requires.
`GSP_CI_GATE_WAIT`'s own default (FR-036, OD-GSP-GATES-001-007) is
restated as this figure's own seconds, `3360`, rather than a number
fixed independently of it, so the two cannot drift apart again the way
`30` and `1800` just did once the suite grew past the margin both were
set against. FR-046's own 70 percent warning line is read against
this same figure, not a constant chosen on its own: 70 percent of 56
minutes is 39.2 minutes.

**Reasons.** Twice the median leaves the same kind of headroom
OD-GSP-GATES-001-006 already gave the per-gate budget for a shorter
figure, and clears the 57.6-minute longest run §2 records. The
queueing share of that run is measured now, not assumed: across the
four longest successful gate runs — 57.7, 56.3, 54.2 and 50.6 minutes
from creation to completion — the gate job itself ran 29.0, 27.3, 28.4
and 25.1 minutes, the rest being queueing, which happens before the
job's clock starts and so is not bounded by `timeout-minutes` at all.
`56` minutes clears every one of those four job durations, and the
longest of them, 29.0 minutes, already ran within one minute of the
30-minute limit this requirement replaces. This corpus's own evidence
still does not separate how much of a job's own run is the suite and
how much is runner start-up inside it (§2, issue #403, "not
verified") — a different question from queueing, which precedes the
job and is not what that line left unmeasured. Doubling the median is
therefore a stated, round-number margin over the suite's own run
time, not a fit to the one long outlier, which `revisit_when` leaves
open to move again if queueing on this account turns out to need its
own margin.

`GSP_CI_GATE_WAIT` counts queueing as well as run time, being a wait
measured from outside the job: a wait of 3360 s would still have
expired before completion on the two longest of the four runs above,
57.7 and 56.3 minutes, both past 56. When the wait expires on a head
still pending, FR-038's existing fallback applies — the review call
site runs the local gate, exactly as it does when CI cannot answer at
all — so a run slow only from queueing is never read as a failure, it
is only read more slowly. This is left as the figure's own proposed
value, for the owner to accept or revise on merge.

**What this still needs.** `tests/ci`'s FR-025 case, asserting the
`gate` job's own `timeout-minutes` is exactly `56`; `tests/gates`'s
FR-036 case (unchanged test, new expected figure) asserting the
resolved `GSP_CI_GATE_WAIT` default is `3360`.

**Acceptance.** This record stays `proposed`, not accepted: the
drafter proposes it to answer issue #403's own open number. The
owner's merge of the pull request that carries this record is the act
that accepts it. Until that merge, this is shown in the pull request
body's Decisions line as "accepted on merge".
