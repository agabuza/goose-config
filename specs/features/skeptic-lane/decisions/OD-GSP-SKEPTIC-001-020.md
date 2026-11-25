id: OD-GSP-SKEPTIC-001-020
title: What is ask mode given, and what is it denied?
status: proposed
decided_by: drafter (delegated, ENS-WORKFLOW-001 FR-020)
date: 2026-11-25
scope: ENS-GSP-SKEPTIC-001 §5.3, §5.13, FR-033, FR-035
supersedes: none
enforced_by: tests/skeptic, FR-035's map cases and FR-006's parameter
revisit_when: a point is dropped as evidence-not-in-the-map often
---
**enforced_by:** `tests/skeptic`, FR-035's drop cases over a fixture
map — a path the map does not list, a line-level citation — together
with FR-006's existing assertion over the recipe's declared parameters,
which ask mode adds none of the denied seven to.

**revisit_when:** points are dropped as `evidence not found in the map`
often enough to suggest the map is too thin to answer the five areas,
rather than the points being unsupported.

**The call taken: the brief plus a high-level map, and nothing else.**
The inputs are the owner's brief text (the `<change>`/brief argument),
the target repository's top-level tree, the spec index's ids and titles
(`gsp index`'s own output), the README's headings — the headings, not
the bodies — and `constitution_text()`. No source file in full, no test
file, no diff, no review history, no case file, no round file, no
`$GSP_CACHE` path of any kind.

**Why that map and not more.** The five areas the owner fixed are
architecture, components, interactions, user experience and overlap
with existing functionality. A tree answers components; a tree plus the
spec index answers architecture and overlap; headings answer
interactions and the user-facing surface. Nothing in the five needs a
function body, and a role given function bodies will review them —
which is the depth the same sentence of the owner's request excludes.

**Why the review history is denied in particular.** §2.3's argument
applies harder here than at a PR head: a model shown the rounds that
argued an earlier version of this work into existence has been argued
into the new brief before it reads it. Fresh context is the property
the whole unit exists to create.

**What this buys besides depth discipline.** Cost. The map is a few
hundred lines, so ask mode is the cheapest of the three Skeptic points
even though it runs most often — which is what makes a mandatory gate
affordable at all (§7).

**The residual, stated.** A map cannot see that two components with
unrelated names do the same thing inside. Ask mode will therefore miss
some overlaps that a full read would catch, and §7 carries that as the
price of the depth the owner set rather than as a defect to repair by
widening the input.

**Alternatives considered.** The whole tree, read-only, as the PR
points get — rejected: buys excluded depth at review cost on every
piece of new work. The brief alone, with no map — rejected: four of the
five areas are unanswerable without one, and a point with no citation
is dropped by FR-010 anyway, so the verdict would be `PROCEED` by
construction. A per-repository map file — rejected:
`OD-GSP-SKEPTIC-001-005` forbids per-repository code, and a checked-in
map is the first thing to go stale.

**What reversing it changes.** One input list in the arm and one row in
§5.13's input table; the five-area filter and the question set do not
move.
