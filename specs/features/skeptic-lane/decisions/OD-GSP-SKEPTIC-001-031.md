id: OD-GSP-SKEPTIC-001-031
title: How is ask mode proved, and which of its risks is accepted?
status: proposed
decided_by: drafter (delegated, ENS-WORKFLOW-001 FR-020)
date: 2026-11-25
scope: ENS-GSP-SKEPTIC-001 §7, §9, FR-039, FR-044
supersedes: none
enforced_by: tests/skeptic, FR-044's three named cases
revisit_when: §9's ask mix is all PROCEED-by-drop over a window
---
**enforced_by:** `tests/skeptic`, FR-044's three named cases — the
`SLIMMER` fixture whose shim log holds exactly one `goose` call, the
`PROCEED` fixture that continues to the arm's drafting call, and the
recipe-content check over the ask question set.

**revisit_when:** §9's ask mix is all `PROCEED` with every point
dropped over a window, which is the evidence an exemption from the
mandatory gate would need — and the one thing that would reopen
`OD-GSP-SKEPTIC-001-024`'s table or `-002`'s refusal of thresholds.

**The call taken: three fixtures carry the owner's requirement, and
one risk block carries its cost.** The requirement "mandatory first
step before any implementation starts" is provable in exactly one way
— by showing that nothing was drafted — so the cases are named in
FR-044 rather than left to the implementer's judgement:

1. a `SLIMMER` ask fixture under which the arm makes **no** `goose`
   call after the ask, and creates no branch, commit or PR;
2. a `PROCEED` ask fixture under which the arm continues to its
   drafting call;
3. a recipe-content check that the ask question set names exactly the
   five areas and carries the no-deeper sentence, failing when a sixth
   area or a line-level instruction appears.

**Why a shim log and not a prose assertion.** §3.2's lesson is this
unit's own: a denial that lives in a prompt is a request. "Stops before
drafting" is only a fact if a `goose` shim that records its argv shows
one call, so that is what the case asserts — the same shape FR-003's
"shimmed to fail if it is called" already uses.

**Why the recipe-content check names a count and a negative.** Five
areas is the owner's number, and a sixth area is the failure mode that
would arrive quietly — one more bullet in a prompt, added in good
faith by a later change. A check that counts and that rejects a
line-level instruction fails that change at the H-01 gate rather than
in a review a year later.

**The risk this record accepts, in one block (§7).** A mandatory gate
adds latency to every piece of new work, including an ask that is only
a wording tweak. Both halves are accepted and neither is mitigated by
an exemption: the owner made the step mandatory in terms, and
`OD-GSP-SKEPTIC-001-002` already refused size thresholds for the PR
points on the ground that a threshold is the easiest thing in the
world to sit just under. What the wording tweak does get is the
cheapest possible `PROCEED`: the five areas have nothing to say about
it, every point is dropped as `outside the five areas`, and the
corrected-down verdict needs no owner action at all.

**Alternatives considered.** A fourth fixture asserting the five areas
in the *model's output* — rejected: that asserts a model's compliance,
which §7's "a Skeptic that always says PROCEED" block already records
as unmitigable by code. A `GSP_SKEPTIC_ASK_MIN_WORDS` threshold to
skip tiny briefs — rejected: it is a size threshold under another name,
and the first thing a brief under time pressure would be trimmed to sit
under. A separate `tests/ask` suite — rejected: one lane, one suite
(FR-030), and a second file would need its own fixtures of the same
two repositories.

**What reversing it changes.** The three cases become implementer's
choice and §7 loses one block; nothing in §5.13 moves, which is why
this record gates nothing.
