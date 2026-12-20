id: OD-GSP-SKILL-001-007
title: Which Claude model reviews when the Codex reviewer is spent?
status: accepted
decided_by: owner (2026-11-10, in session)
date: 2026-11-10
scope: ENS-GSP-SKILL-001 §0.6 point 3, FR-005 rules 2 and 3
supersedes: none
enforced_by: tests/skill (FR-005: writer and checker pins differ)
revisit_when: a third vendor is live, or ENS-GSP-INDEP-001 lands
---
**Owner decision, 2026-11-10: accepted as proposed** (the owner, in
session, ratifying the overnight run's decisions log). This status
supersedes the drafting text below: where it calls this record
`proposed`, a delegated call or awaiting the owner, it records how the
record was drafted, not its standing now.

**The owner's part is answered.** On 2026-11-09 the owner settled that
a spent Codex reviewer falls back to Claude rather than waiting (their
own register's `E00-1` entry; §0.6 point 3 says why that id is not
reproduced with its prefix). Two subscriptions are live, and a review
that waits for a cooling circuit blocks the round for as long as the
circuit stays cool — on the goose-config lane, whose `GSP_ON_LIMIT` is
`wait`, that means parking the PR.

**Proposed refinement, delegated.** The owner's answer does not say
*which* Claude model reviews. Proposed:

1. The fallback reviewer is a different Claude model from the writer —
   Opus-written work is reviewed by Sonnet, Sonnet-written work by
   Opus.
2. It is never the writer's identical model.
3. The round is labelled a same-vendor fallback where the run is
   recorded, so a later reader can tell it from a cross-vendor round.

**Why not the identical model.** Rung 1 of the `spec-review` ladder is
`claude-acp claude-sonnet-5[1m]` (`bin/gsp:outbox_held`) and the storefront
profile's writers are `claude-sonnet-5[1m]`, so the *unattended*
fallback is already the identical model: the same model reviewing its
own output. That is not a review, it is a second draft. A different
tier at least differs in cost, context and temperament, which is the
weakest independence worth having and the most two vendors can give.

**Why the label and not silence.** A same-vendor round is weaker
evidence than a cross-vendor one, and a round's strength has to stay
readable after the run. It is the same reason ENS-GSP-SKILL-001 FR-005
forbids stacking an override onto the profile instead of recording the
switch with the run (§2, `gc.env`'s `D32`).

**What is not decided here.** Enforcement. The guard that would refuse
an identical-model review inside `gsp` is ENS-GSP-INDEP-001, a unit
that is neither written nor registered in this corpus. Until it lands,
rules 1-3 are operator prose in the two FR-005 profiles, followed by a
human — which is what ENS-GSP-SKILL-001 §0.1 says this unit is for.

**If the owner rejects it.** The alternatives are to park the lane
(rejected by the owner's own answer), to let the ladder choose (which
violates rule 2 by construction, as above), or to review on the
identical model and say so. Any of the three substitutes mechanically
into FR-005's rules 2 and 3 and into the two profiles' prose; no other
requirement moves.
