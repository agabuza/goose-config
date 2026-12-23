id: OD-GSP-CORPUS-001-004
title: How does the post-merge state job land its commit on main?
status: proposed
decided_by: owner
date: 2026-12-23
scope: ENS-GSP-CORPUS-001 FR-007
supersedes: none
enforced_by: none
revisit_when: ENS-GSP-GATES-001 FR-024 changes
---
**The question.** FR-007 now has a job regenerate and commit
`specs/state/queue.md` and `specs/state/decisions.md` after a merge to
`main`, instead of every implementing PR carrying them. House rule
H-05 and ENS-WORKFLOW-001 §5 reserve every merge to `main` for the
owner. Does this job commit directly to `main`, or open a PR the
owner merges?

**Why it is not settled here.** Both answers run into
ENS-GSP-GATES-001 FR-024, already built: no job in any file under
`.github/workflows/` may push a ref or open a PR, and that
specification's top-level `permissions:` is `contents: read`
everywhere, with no job allowed to widen it. So neither a direct
commit nor a PR can come from a plain `.github/workflows/` job
without ENS-GSP-GATES-001 itself changing — a change to another
specification this amendment does not make (§5). Settling "direct
commit" or "a PR" here would answer a narrower question than the one
the owner actually faces: amend ENS-GSP-GATES-001, run the job
outside `.github/workflows/`, or accept that `specs/state/` stays
stale on `main` until someone runs `gsp state write` by hand.

**What waits on this.** The implementing PR for FR-007: it cannot
build the post-merge job before knowing where that job may run and
how it is allowed to write to `main`.
