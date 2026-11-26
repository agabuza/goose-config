id: OD-GSP-SKEPTIC-001-007
title: Does a PROCEED verdict need a separate owner action?
status: proposed
decided_by: drafter (delegated, ENS-WORKFLOW-001 FR-020)
date: 2026-11-21
scope: ENS-GSP-SKEPTIC-001 §5.7, FR-014, FR-017
supersedes: none
enforced_by: tests/skeptic, FR-014's four-case answered table
revisit_when: the owner flips it to "always explicit" - the problem
---
**revisit_when:** the owner flips it to "always explicit" — the problem
statement asked for this record precisely so that flip is one accepted
record away.

**The call taken: no.** A `PROCEED` verdict is satisfied without a
separate owner action. The owner's merge is the decision. `SLIMMER` and
`RECONSIDER` block until an explicit recorded owner decision exists.

**That third sentence is superseded** by `OD-GSP-SKEPTIC-001-019`
(owner, 2026-11-26): `SLIMMER` and `RECONSIDER` wait on no owner
command — `gsp` resolves them by its own rules (FR-033-FR-036). The
first two sentences stand, and -019 extends their principle from
`PROCEED` to every verdict.

**Why.** On the expected distribution most verdicts are `PROCEED`, so
requiring a recorded click there would add a step to the common case,
and a step taken on every PR is a step taken without reading. Under
constitution H-05 the merge is already an act only the owner can
perform, so a `PROCEED` that merges has been decided by the only party
that could decide it. Nothing is hidden: the comment's `Default taken:`
line says the merge is the decision, and the record carries
`answered: implicit` rather than `answered: yes`, so the two cases are
distinguishable in §9's counts.

**What it is not.** It is not a judgement that `PROCEED` is probably
right. The verdict is still posted in full, with its question block, on
the PR the owner reads before merging.

**What reversing it changes.** One function:
`libexec/gsp-skeptic record answered` stops treating a `PROCEED`
verdict as sufficient and requires a `decision.outcome`. FR-014's
four-case table reds in exactly one row, and every PR then needs
`gsp decide <pr> --skeptic proceed` before `gsp ready` passes. No other
clause of §5 moves.
