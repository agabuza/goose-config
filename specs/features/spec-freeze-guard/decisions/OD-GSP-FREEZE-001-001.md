id: OD-GSP-FREEZE-001-001
title: Where is the implementation boundary on a branch?
status: superseded
decided_by: owner (2026-11-19, in session)
date: 2026-11-19
scope: ENS-GSP-FREEZE-001 §5.1, FR-002, FR-003, FR-025
supersedes: none
enforced_by: tests/freeze, the eight branch-shape fixtures of FR-025
revisit_when: a branch is refused whose first non-specs commit was not
---
**revisit_when:** a branch is refused whose first commit touching a
path outside `specs/` was not an implementation push — a revert, a
lockfile bump or a `.gitignore` line. Unaffected by this round's
reversal; still open.

**The call taken (accepted, reversed, owner, 2026-11-19, in session,
answering round 1 F1 of PR #164).** The range is **every non-merge
commit reachable from head and not reachable from origin/<base>** —
`git rev-list --no-merges --reverse origin/<base>..head`, in commit
order — so a commit a feature-to-feature merge brings in on its
non-first parent is classified exactly like any other commit the
branch introduces, while a `Merge origin/<base>` commit adds nothing,
because every commit it carries is already reachable from the base.
Merge commits themselves are never members of this range; a merge
commit's own tree diff against its first parent is checked separately,
and refused as an **evil merge** where it touches a frozen path that
neither parent's side independently introduced.

**What was reversed, and why.** The drafted call walked
`git log --first-parent --no-merges --reverse` over
`merge-base(origin/<base>, head)..head` — the branch's own line of
development, dropping anything reachable only through a side branch's
merge. That missed exactly the shape it should have caught: a
specification edit landing on `head` through a feature-to-feature
merge's non-first parent, never itself appearing on the branch's own
first-parent line. The owner's round-1 answer replaces `--first-parent`
with the plain two-dot range, which is both simpler — it needs no
separate `merge-base` call, since `origin/<base>..head` already
excludes everything reachable from the base — and catches the missed
case. The evil-merge check is new: it is what refuses a merge commit
that itself, rather than either parent, introduces a frozen-path
change.

**Why not the pull request's net file list.** It cannot tell
ENS-WORKFLOW-001 §2 step 5's legal shape — "the amendment and the code
are two reviewed pushes, never one" — from FR-002's illegal one, since
both show `specs/` in the list. It also understates volume:
agabuza/ensans-storefront#71 shows one changed specification at
+22/−16 that was six separate commits. Unaffected by this reversal.

**Why not commit message prefixes.** `spec(` against `feat(` is a
convention, not a fact about the tree. #71's
`8e9c7dd2a00c refine reviews rail visual experience` amended a
specification under no prefix at all. Unaffected by this reversal.

**Why `--no-merges` is kept.** A merge commit is still never itself
classified `mixed` or `late` — what it carries on each side is judged
by that side's own commits, already in the range, and what the merge
commit itself adds is now the evil-merge check rather than silence.

**What this reversal changed.** §5.1 of the specification (the diff
range and a new "Evil merges" subsection), FR-002 (the command and a
third violation class), FR-025 (an eighth fixture: a feature-to-feature
merge carrying a `specs/` edit, refused; an evil-merge fixture), and
the §0.4 table and `Status:` line recording this record as `accepted`.
No recipe moves (H-06 is unaffected; this is still code inside
`bin/gsp` and `libexec/`).
