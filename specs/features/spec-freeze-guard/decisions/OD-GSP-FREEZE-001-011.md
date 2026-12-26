id: OD-GSP-FREEZE-001-011
title: Does a labelled blocker naming a different unit contradict?
status: proposed
decided_by: drafter (delegated, ENS-WORKFLOW-001 FR-020)
date: 2026-12-26
scope: ENS-GSP-FREEZE-001 §5.4 step 2, §5.4 step 4, FR-029
supersedes: none
enforced_by: tests/freeze, FR-029's two generic fixtures
revisit_when: the owner rules that an unlabelled block should also be
---
**revisit_when:** the owner rules that an unlabelled block should also
be read for per-unit scope, or that a label match should tolerate
something looser than an exact, markup-stripped, case-insensitive
string.

**The call taken: no, not when the labels differ.** A blocker clause
that opens with its own bold or backtick-quoted label, and whose label
names a unit other than every labelled authorisation clause's in the
same Status block, is read as a non-authorising row about that other
unit — not as a blocker beside the authorisation, and so it no longer
trips §5.4 step 4's `contradictory` row. A labelled blocker whose label
matches a labelled authorisation's still blocks it exactly as before.

**Why a label, and not a looser notion of "the same unit."** The
corpus already strips `**…**` and backtick markup to read the Status
word (`plain()`, §5.4 step 1) and already matches a bare record id by
pattern (`RECORD_ID`). A label is the same kind of mechanical anchor:
a clause either opens with one or it does not, and two labels either
match as strings or they do not. Reading free prose for a shared noun
phrase instead would turn guard 2 into exactly the subject-matter
judgement §0.2 already declines to make ("the word is read, the scope
is not") — here extended to deciding which unit a sentence is about,
which is a reading, not a mechanism.

**Why the exclusion only fires when an authorisation in the block is
itself labelled.** Not one of FR-004's twenty-one fixtures, nor the
five storefront shapes, opens a clause with a bold or backtick label.
Gating the exclusion on a labelled authorisation being present keeps
every one of those twenty-six blocks on its existing path through
§5.4 step 2 — this call changes nothing it was not asked to, which is
the one thing the problem statement needs: a shape that does not exist
in the corpus yet must stop reading as a contradiction, while every
shape that does exist must keep its verdict.

**Why an unlabelled blocker is never excluded by this call.** A bullet
with no label of its own makes no claim about which unit it is
scoped to, so there is nothing to compare; reading silence as "a
different unit" would be a second judgement call, and one the problem
statement's shape does not ask for — its blocked bullet is explicit
that it is "about those units," never bare.

**What this does not do.** It does not let guard 2 decide which named
scope a unit falls inside — that stays with the router and the
reviewer (§0.2). It does not change §5.4 step 1's status word, step
3's record resolution, or the `blocked` / `unresolvable` / `bare`
rows: a labelled blocker that matches a labelled authorisation's label
is resolved exactly as any other blocker is, by step 3.

**What reversing it changes.** One exclusion in §5.4 step 2 (FR-029)
and its two fixtures; nothing else in §5 is touched, and no existing
fixture's asserted verdict changes either way.

**Alternatives considered.** Matching on a shared run of words between
clauses, rather than an opening label, was rejected: common words
would overlap by accident, and the corpus has no example of this
shape to calibrate a window against. Reading the lead paragraph's own
free-text description of "every other unit" was rejected for the same
reason §0.2 already gives for declining scope judgements — it is a
reading, and this unit does not pick one.
