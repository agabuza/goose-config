id: OD-GSP-SKEPTIC-001-021
title: What does an ask verdict do, and how does the owner answer it?
status: proposed
decided_by: drafter (delegated, ENS-WORKFLOW-001 FR-020)
date: 2026-11-25
scope: ENS-GSP-SKEPTIC-001 §5.5, §5.7, §5.13, FR-036
supersedes: none
enforced_by: tests/skeptic, FR-036's exit-7-before-drafting case
revisit_when: an owner answers `proceed` on every ask over a window
---
**enforced_by:** `tests/skeptic`, FR-036's case asserting that a
`SLIMMER` ask leaves exactly one `goose` call in the shim log — the ask
itself — no branch, no commit and no PR, and that
`gsp decide --ask <id> --skeptic proceed` then lets the arm continue.

**revisit_when:** §9's answered-outcome mix shows `proceed` on every
ask over a window, which would mean the question is being cleared
rather than read.

**The call taken: §5.5's vocabulary, and a stop before any drafting.**
`PROCEED`, `SLIMMER`, `RECONSIDER`, at most three points, each naming
one of the five areas and a concrete alternative. `PROCEED` continues
the lane with no owner action and the record says the answer was
implicit. `SLIMMER` and `RECONSIDER` stop the arm at **exit 7** before
any drafting call, print the points, and name two ways out: re-run with
a revised brief, or record
`gsp decide --ask <ask-id> --skeptic proceed` and continue as asked.

**Why the same three verdicts and not a new vocabulary.** The question
is the same question one level earlier, the owner reads both, and a
second enum would mean a second mapping in `record answered`, a second
set of §9 counts and two ways to say "go slimmer". One vocabulary, one
`exit 7`, one answered rule.

**Why exit 7 and not a prompt.** The arms that run ask mode run
unattended overnight. A lane that waits on a terminal answer has
parked without saying so; a lane that exits 7 with the command printed
has left a decision on the floor for a human to pick up, which is what
`OD-GSP-SKEPTIC-001-001` and `-013` already settled for a PR head.

**Why two ways out and not one.** A `SLIMMER` the owner agrees with
needs a revised brief, and a `SLIMMER` the owner disagrees with needs
to be overruled on the record. Removing either would make the other
compulsory: one way out would either force a rewrite the owner rejects
or leave an objection with no route to overrule it.

**Why an agent may never take the second way out.** It is the owner's
decision surface, so `gsp decide --skeptic` in either form is the
owner's alone (§5.7). No recipe in this repository names `--skeptic` or
`--ask`, and `tests/skeptic` asserts that, which is an enforced
boundary on this corpus's own roles and an honest limit elsewhere — the
`gh` token's trust model, which is the merge button's too.

**Alternatives considered.** Advisory ask mode — rejected by the owner
on "mandatory", and `OD-GSP-SKEPTIC-001-001`'s own argument. A fourth
verdict for "the brief is too vague to judge" — rejected: that is a
`RECONSIDER` whose point names the user-experience or architecture area
and whose alternative is "state the goal", and a fourth value would
need its own stop, count and answer rule. Letting the Skeptic rewrite
the brief — rejected: a checking role that writes has destroyed the
independence that made it worth running (§6).

**What reversing it changes.** One branch in the arm: `SLIMMER` stops
printing exit 7 and returns 0. FR-036's first case reds, and the gate
becomes advisory — which is the owner's call to make, not a drafter's.
