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
**The question.** FR-007 now has a job regenerate and commit the two
state files it names (ENS-GSP-CORPUS-001 FR-007) after a merge to
`main`, instead of every implementing PR carrying them. House rule
H-05 and ENS-WORKFLOW-001 §5 reserve every merge to `main` for the
owner. Does this job commit directly to `main`, or open a PR the
owner merges?

**The proposed answer.** A direct commit to `main`, by one dedicated
workflow that runs only on a push to `main` — that is, only
immediately after a pull request the owner merged — and that may
write nothing but the two files ENS-GSP-CORPUS-001 FR-007 names.

**Reasons.** This is the shape the owner asked for: a job regenerates
after a merge. A pull request per regeneration would hand the owner
one more merge for every merge, and would itself conflict with any
other pull request open at the time. A commit that changes only two
generated files is not a merge of anyone's work, so house rule H-05's
purpose — only the owner decides what ships — is kept.

**What this needs.** This answer needs ENS-GSP-GATES-001 FR-024
amended to let that one workflow write, where FR-024 today bans any
`.github/workflows/` job from pushing a ref or opening a PR and pins
`permissions: contents: read` everywhere, with no job allowed to
widen it. That amendment is in this pull request, not a separate
one: ENS-GSP-GATES-001 v1.0.9, OD-GSP-GATES-001-005, naming the one
workflow by the two files ENS-GSP-CORPUS-001 FR-007 names.

**What waits on this.** The implementing PR for FR-007: it cannot
build the post-merge job before this answer is in place, and before
ENS-GSP-GATES-001 FR-024 is amended to allow it.

**Acceptance.** This record stays `proposed`, not accepted: the owner
has not decided this; the drafter has proposed it in answer to the
owner's 2026-12-23 request to unblock FR-007. The owner's merge of
the pull request that carries this record is the act that accepts it.
Until that merge, this is shown in the pull request body's Decisions
line as "accepted on merge".
