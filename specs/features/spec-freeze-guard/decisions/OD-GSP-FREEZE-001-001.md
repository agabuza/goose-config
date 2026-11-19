id: OD-GSP-FREEZE-001-001
title: Where is the implementation boundary on a branch?
status: proposed
decided_by: drafter (delegated, ENS-WORKFLOW-001 FR-020)
date: 2026-11-19
scope: ENS-GSP-FREEZE-001 §5.1, FR-002, FR-003
supersedes: none
enforced_by: tests/freeze, the seven branch-shape fixtures of FR-025
revisit_when: a branch is refused whose first non-specs commit was not
---
**revisit_when:** a branch is refused whose first commit touching a
path outside `specs/` was not an implementation push — a revert, a
lockfile bump or a `.gitignore` line.

**The call taken.** The boundary is the **first non-merge commit on
the branch, in commit order, that touches at least one path outside
`specs/`**. The range is
`git log --first-parent --no-merges --reverse` over
`merge-base(origin/<base>, head)..head`.

**Why not the pull request's net file list.** It cannot tell
ENS-WORKFLOW-001 §2 step 5's legal shape — "the amendment and the code
are two reviewed pushes, never one" — from FR-002's illegal one, since
both show `specs/` in the list. It also understates volume:
agabuza/ensans-storefront#71 shows one changed specification at
+22/−16 that was six separate commits.

**Why not commit message prefixes.** `spec(` against `feat(` is a
convention, not a fact about the tree. #71's
`8e9c7dd2a00c refine reviews rail visual experience` amended a
specification under no prefix at all.

**Why `--no-merges`.** A `Merge origin/dev` commit brings in work that
was reviewed and merged on the base. Counting it would refuse every
branch that has taken a base merge, which #71 and
agabuza/goose-config#152 both did.

**What reversing it changes.** One function in `libexec/gsp-freeze`
and the fixture set of FR-025. No other requirement, no other test and
no recipe moves.
