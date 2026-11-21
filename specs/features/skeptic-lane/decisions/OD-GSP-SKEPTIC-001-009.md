id: OD-GSP-SKEPTIC-001-009
title: What is the Skeptic's fixed budget of points and words?
status: proposed
decided_by: drafter (delegated, ENS-WORKFLOW-001 FR-020)
date: 2026-11-21
scope: ENS-GSP-SKEPTIC-001 §5.5, FR-009
supersedes: none
enforced_by: tests/skeptic, FR-009's budget cases
revisit_when: a real verdict is found to have lost its best point to
---
**revisit_when:** a real verdict is found to have lost its best point
to the three-point cap, or the 400-word comment cap truncates a
legitimately dense verdict.

**The call taken: at most 3 points; at most 60 words in a point's
`what` and 60 in its `alternative`; at most 400 words in the rendered
comment excluding the marker and the owner block.** The problem
statement asked for "a small fixed budget of points and words" and left
the numbers to the author.

**Why three.** A fourth point on one head is almost always a
restatement, and the owner has to read every one of them before
merging. Three is also what makes "exactly one owner question per head"
answerable: a list of eight objections is not a decision, it is a
review round.

**Why a point over budget is dropped whole, never truncated.** Half a
cited argument is a misquotation, and a truncated `alternative` can
read as naming a thing it does not name. A dropped point is listed with
its reason (`over the word budget`), so the owner sees that something
was dropped and why.

**Why every drop is printed.** A silent filter is indistinguishable
from a model that had nothing to say. Printing the drop list makes the
filter auditable from the PR alone, which is also what makes §7's
"always objects" risk measurable.

**What reversing it changes.** Three constants in
`libexec/gsp-skeptic` and the matching rows of FR-009's acceptance
case. No other clause moves.
