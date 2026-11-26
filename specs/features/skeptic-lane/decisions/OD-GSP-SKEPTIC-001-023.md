id: OD-GSP-SKEPTIC-001-023
title: How does a RECONSIDER verdict resolve without an owner command?
status: proposed
decided_by: drafter (delegated, ENS-WORKFLOW-001 FR-020)
date: 2026-11-26
scope: ENS-GSP-SKEPTIC-001 §5.7, §8.3 FR-036
supersedes: none
enforced_by: tests/skeptic (FR-036's fixtures)
revisit_when: a parked PR is found to sit unnoticed in the operator's
---
**revisit_when:** a parked PR is found to sit unnoticed in the
operator's report often enough that parking alone is not sufficient
visibility.

**The call taken.** `RECONSIDER` parks the PR — a GitHub draft, a
`gsp:reconsider` label, one comment carrying the Skeptic's points —
and the lane exits 0 and moves to other work. The owner's merge (of
the un-drafted PR) or close is the decision; no `gsp decide` step is
required to keep other work moving.

**Why park rather than stop the lane.** `RECONSIDER` means the change
itself does not make sense as scoped (§5.4) — there is no alternative
to take automatically, unlike `SLIMMER`. Stopping the whole lane on a
PR nothing can move automatically would waste every other PR the lane
could otherwise work on overnight, which is the exact failure the
owner's 2026-11-26 request names.

**Why a draft and not merely a comment.** A plain comment is what the
problem statement's rejected "advisory only" alternative already is
(§6); drafting the PR is a mechanical fact a reader of the PR list
sees immediately, without having to read every comment on every PR to
find the one the Skeptic parked.

## Alternatives considered

Leave the PR open and merely comment — rejected; see "advisory only"
in §6, and the draft is what makes the park visible without a read.
Close the PR outright — rejected: closing is the owner's act (merge
or close, per the call above), and a drafter-delegated record closing
a PR on the owner's behalf would be the write a checking role must
never make (§6, "Let the Skeptic open the slimmer PR itself").

## Risks and failure modes

A parked PR is forgotten because the operator's report is long.
*Mitigation, partial:* the `gsp:reconsider` label makes it findable by
`gh pr list --label gsp:reconsider` independent of any one report
(§9).
