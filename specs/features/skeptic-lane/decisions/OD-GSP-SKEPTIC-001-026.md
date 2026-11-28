id: OD-GSP-SKEPTIC-001-026
title: What does an ask verdict do, and how does the owner answer it?
status: accepted
decided_by: owner (2026-11-28, written instruction to PR #192)
date: 2026-11-28
scope: ENS-GSP-SKEPTIC-001 §5.13, FR-040, FR-041
supersedes: none
enforced_by: tests/skeptic, FR-040's SLIMMER-continues case
revisit_when: a writer's dispositions rubber-stamp every point, or an
---
**enforced_by:** `tests/skeptic`, FR-040's cases asserting that a
`RECONSIDER` ask leaves exactly one `goose` call in the shim log — the
ask itself — no branch, no commit and no PR; that a `SLIMMER` ask
leaves two calls, the second the arm's own drafting call, with
`ask_points` reaching it; that `gsp decide --ask <id> --skeptic
proceed` then lets a later re-run of a `RECONSIDER`'d brief continue,
and refuses against a `PROCEED` or `SLIMMER` record; and FR-041's case
that a point the drafting call's output never disposes of renders `no
disposition recorded` in the PR's ask block.

**revisit_when:** a writer's point dispositions are found to
rubber-stamp every point as `not taken` over a window, which would
mean the advisory input is being discarded rather than read, or the
`RECONSIDER` override fires on every such ask over a window, which
would mean the stop is being treated as the real default rather than
the exception it is meant to be.

**The call taken, narrowed 2026-11-28: one stop, not two.** The owner,
in a written instruction to this PR, in the owner's words:

> If the proposal is slimmer, the implementation agent should adjust
> and take that into account … at the point where drafting begins.
> Instead of fully blocking the process, only "reconsider" should stop
> and wait for a decision or override from the owner. A slimmer
> proposal should be treated as an additional input to the drafting,
> so the drafter agent accounts for it.

The owner then agreed four rules stated against that instruction,
which this record and ENS-GSP-SKEPTIC-001 §5.13/FR-040/FR-041 now
state exactly:

1. **R1 — `SLIMMER` does not stop.** The arm continues to its drafting
   call, and the surviving points (area, alternative) are handed to
   the writer as additional, advisory input. The owner's stated
   preferences in the brief stay binding and win over any point. For
   each point the writer decides: taken, or not taken with a
   one-sentence reason. A writer never overrides something the owner
   stated in order to take a point.
2. **R2 — the outcome is visible.** The ask block in the PR body
   (FR-041) lists each surviving point with its disposition (`taken`
   / `not taken: <reason>`), with a named producer (the arm's drafting
   call) and consumer (the owner, via the ask block), the way FR-041's
   hand-off table names every other row. A point with no disposition
   is rendered `no disposition recorded` by code; that is not a new
   gate. The owner's merge of the PR accepts those calls (constitution
   H-07).
3. **R3 — all five ask-mode arms.** `define`, `specnew`, `specpr`,
   `feature` and `impl` with a bare brief all pass the surviving
   points to their writer recipe as one additional recipe input
   (`ask_points`), and that recipe's text states R1's binding/advisory
   rule. No recipe names `--skeptic` or `--ask` (unchanged, §5.7).
4. **R4 — `RECONSIDER` is unchanged.** Nothing is drafted, the arm
   exits 0 and the question stands parked, and the two ways on are a
   revised brief (a new ask) or the owner's `gsp decide --ask
   <ask-id> --skeptic proceed`. That override now exists for
   `RECONSIDER` only: it refuses, naming the verdict, against a
   `PROCEED` or `SLIMMER` record, because neither one stopped and so
   neither has anything to override.

**Why the same three verdicts and not a new vocabulary.** Unchanged
from this record's first draft: the question is the same question one
level earlier, the owner reads both, and a second enum would mean a
second mapping in `record answered`, a second set of §9 counts and two
ways to say "go slimmer." One vocabulary; now two routes through it
instead of one.

**Why `RECONSIDER` keeps the exit-0 wait-free stop and `SLIMMER` loses
it.** The two verdicts used to get the same treatment because both
name a problem the owner might want to see before anything is spent.
The owner's 2026-11-28 instruction draws the line differently: a
`RECONSIDER` says the request itself does not make sense, which a
writer cannot correct by writing more carefully, so the arm still
stops; a `SLIMMER` says a cheaper path exists for a request that
otherwise makes sense, which is exactly the kind of judgment a writer
can be hand given and asked to apply — binding owner preferences aside
— while it drafts. Folding it in costs nothing further: the arm was
already about to spend its one drafting call.

**Why an agent may still never take the override path.** Unchanged:
`gsp decide --skeptic` is the owner's decision surface in both its
forms (§5.7). No recipe in this repository names `--skeptic` or
`--ask`, and `tests/skeptic` asserts that.

**Alternatives considered.** Keeping both verdicts at the exit-0 stop,
as first drafted — superseded by this 2026-11-28 instruction: the
owner judged that a `SLIMMER` is cheap enough, and the alternative
concrete enough, to be handed to the same call that is about to run
rather than spent on a second pass. A new fourth verdict for
"slimmer, taken automatically" — rejected: the record already carries
`dispositions`, so a verdict split would duplicate that field as a
second enum for no new fact. Letting the writer silently apply every
`SLIMMER` point with no disposition recorded — rejected: R2 exists
precisely because an unrecorded decision is not reviewable, and the
owner's merge has to be able to see what was taken and what was not.
Letting a point override an owner-stated preference when the point and
the preference conflict — rejected by the owner's own instruction,
which frames the points as an input to drafting, never as a
correction to what the owner already said.

**What reversing it changes.** One branch in the arm's `SLIMMER`
handling reverts to a stop, and `ask_points` and the `dispositions`
object are removed from the record and the recipe inputs. FR-040's
SLIMMER-continues case reds, and the gate returns to the shape this
record's first draft had, before the owner's 2026-11-28 instruction.
