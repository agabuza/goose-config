id: OD-GSP-SKEPTIC-001-026
title: What does an ask verdict do, and how does the owner answer it?
status: proposed
decided_by: drafter (delegated, ENS-WORKFLOW-001 FR-020)
date: 2026-11-25
scope: ENS-GSP-SKEPTIC-001 §5.5, §5.7, §5.13, FR-040
supersedes: none
enforced_by: tests/skeptic, FR-040's no-wait-before-drafting case
revisit_when: an owner answers `proceed` on every ask over a window
---
**enforced_by:** `tests/skeptic`, FR-040's case asserting that a
`SLIMMER` ask leaves exactly one `goose` call in the shim log — the ask
itself — no branch, no commit and no PR, and that
`gsp decide --ask <id> --skeptic proceed` then lets a later re-run of
the same brief continue.

**revisit_when:** §9's answered-outcome mix shows `proceed` on every
ask over a window, which would mean the question is being cleared
rather than read.

**The call taken: §5.5's vocabulary, and a stop before any drafting
that never waits.** `PROCEED`, `SLIMMER`, `RECONSIDER`, at most three
points, each naming one of the five areas and a concrete alternative.
`PROCEED` continues the lane with no owner action and the record says
the answer was implicit. `SLIMMER` and `RECONSIDER` stop the arm
before any drafting call, print the points, and then **exit 0** and
move on — the same no-wait rule `OD-GSP-SKEPTIC-001-019` states for a
PR head. Two things can happen next, neither of them required: a
revised brief is re-run as a new ask, or the owner records
`gsp decide --ask <ask-id> --skeptic proceed` so a later re-run of the
*same* brief continues with no second model call.

**Why the same three verdicts and not a new vocabulary.** The question
is the same question one level earlier, the owner reads both, and a
second enum would mean a second mapping in `record answered`, a second
set of §9 counts and two ways to say "go slimmer". One vocabulary, one
stop, one answered rule.

**Why exit 0 and not an exit-7 wait.** `OD-GSP-SKEPTIC-001-019` is the
owner's 2026-11-26 request that no step in this lane waits on a typed
command: the arm that already made no `goose_run` call beyond the ask
itself has nothing left to block on, so it reports the verdict and its
points and moves on to other work, exactly as a PR-head `RECONSIDER`
parks its PR and exits 0 rather than stopping. The arms that run ask
mode run unattended overnight, and an arm that waited at exit 7 for a
human to type a command would be exactly the pattern `-019` reverses.

**Why two paths forward and not one.** A `SLIMMER` the owner agrees
with needs a revised brief, and a `SLIMMER` the owner disagrees with
needs to be overruled on the record. Removing either would make the
other compulsory: one path would either force a rewrite the owner
rejects or leave an objection with no route to overrule it. Neither
path is a wait, because the arm has already exited by the time either
is taken.

**Why an agent may never take the override path.** It is the owner's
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
independence that made it worth running (§6). Keeping the exit-7 wait
and the owner's override as the only way past it, as first drafted —
superseded by `OD-GSP-SKEPTIC-001-019`'s 2026-11-26 request before this
record was accepted.

**What reversing it changes.** One branch in the arm: `SLIMMER` and
`RECONSIDER` stop printing and exiting 0, and instead stop at exit 7
until an owner command clears them. FR-040's no-wait case reds, and
the gate returns to the shape `OD-GSP-SKEPTIC-001-019` reversed.
