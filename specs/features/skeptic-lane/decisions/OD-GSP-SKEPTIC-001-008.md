id: OD-GSP-SKEPTIC-001-008
title: How many Skeptic runs may one PR have?
status: proposed
decided_by: drafter (delegated, ENS-WORKFLOW-001 FR-020)
date: 2026-11-21
scope: ENS-GSP-SKEPTIC-001 §5.8, §7, FR-019
supersedes: none
enforced_by: tests/skeptic, FR-019's run-cap case
revisit_when: a PR legitimately needs a fourth Skeptic read, or a PR is
---
**revisit_when:** a PR legitimately needs a fourth Skeptic read, or a
PR is found reaching READY four times to get past the cap.

**The call taken: three, `GSP_SKEPTIC_MAX_RUNS` default 3.** Reaching
the cap writes one `skeptic-run-cap` detail row, makes no further model
call, and leaves the last verdict and its decision governing.

**Why the cap exists at all.** A *go slimmer* answer is expected to
move the head, and the new head gets a new question (§5.8 case 2). Left
unbounded that is an exchange with no end, which is the "round churn"
risk §7 names. Three is the same budget ENS-WORKFLOW-001 §2.3 gives a
review loop, for the same reason: it is enough for one real
reconsideration and one correction.

**Why the cap does not unblock the PR.** The obvious alternative —
"after three runs the verdict becomes advisory" — would make the cap an
evasion: three pushes and the gate is off. So the cap stops the *model
calls* and leaves the *gate* exactly where run 3 left it. If run 3's
verdict was an unanswered `SLIMMER`, the PR is still not ready, and the
only way forward is an explicit recorded owner decision.

**The residual, named.** A determined evader gets three
`PROCEED`-then-change cycles. §7 accepts it: the owner's merge still
sees the result, and the cap's use is countable.

**What reversing it changes.** One default in `bin/gsp` and one row of
FR-019's acceptance case; or, for the other direction, one line of
`record answered` if the owner wants the cap to unblock instead.
