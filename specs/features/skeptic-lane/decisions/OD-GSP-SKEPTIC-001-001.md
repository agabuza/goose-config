id: OD-GSP-SKEPTIC-001-001
title: Is the Skeptic's verdict blocking, or advisory?
status: accepted
decided_by: owner (2026-11-20, issue #171 and the problem statement)
date: 2026-11-20
scope: ENS-GSP-SKEPTIC-001 §5.7, §5.10, FR-014, FR-017, FR-018, FR-022
supersedes: none
enforced_by: tests/skeptic, the exit-7 cases of FR-017, FR-018, FR-022
revisit_when: an unanswered verdict is found to have stalled a lane the
---
**revisit_when:** an unanswered verdict is found to have stalled a lane
the owner wanted to finish, often enough that the stop costs more than
the push-back is worth.

**The call, the owner's own.** Blocking. In the owner's words: "The
Skeptic's verdict is blocking: the PR waits for the owner's final
recorded decision before it can proceed. A PR whose current head has no
Skeptic verdict, or has a verdict the owner has not answered, is not
READY (gsp ready fails it; build/build-pr refuse a specification PR in
that state once this ships)."

**What that fixes in mechanism.** Three refusals at exit 7 — in
`gsp ready` (FR-017), in `gsp build` and `gsp build-pr` (FR-018) — and
a stop in each of the seven lanes that reach READY (FR-022). All of
them run before any model call in their arm.

**What it does not make blocking.** A `PROCEED` verdict needs no
separate owner action; the owner's merge is the decision
(`OD-GSP-SKEPTIC-001-007`, which is the drafter's call under this one
and which the owner may flip). The stops refuse `gsp` commands only —
nothing here gates the merge button (H-05, M-01).

**Narrowed, not reopened, by `OD-GSP-SKEPTIC-001-019`** (owner,
2026-11-26, ENS-GSP-SKEPTIC-001 §2.7, §5.7). The verdict stays
blocking and this record's call is not reversed. What narrows is what
the quoted "final recorded decision" counts as: `gsp` now produces
that resolution itself (FR-033-FR-036), and `gsp decide <pr>
--skeptic` is an optional override (FR-015) rather than the only way
through. A reader of this record alone should read `-019` beside it.

**Not reopened here.** §5 is written to this record. The advisory
alternative is listed in §6 as *Rejected by owner*.
