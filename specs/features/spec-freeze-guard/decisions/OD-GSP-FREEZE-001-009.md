id: OD-GSP-FREEZE-001-009
title: Does evil-merge fire on a spec-only PR's merge-from-main?
status: accepted
decided_by: owner (2026-11-27, in session)
date: 2026-11-26
scope: ENS-GSP-FREEZE-001 §5.1, FR-002, FR-027
supersedes: OD-GSP-FREEZE-001-001
enforced_by: tests/freeze, the #192-shape and boundary-none fixtures
revisit_when: a spec-only PR's merge is shown to smuggle a real
---
**revisit_when:** a spec-only PR's merge is shown to smuggle a real
implementation change under a frozen path, not merely a conflict
resolution — at which point the boundary-`none` exemption needs a
second condition rather than removal; or a branch is refused whose
first commit touching a path outside `specs/` was not an
implementation push — a revert, a lockfile bump or a `.gitignore`
line (carried forward from `-001`, unaffected by the supersession).

**The call taken (accepted, owner, 2026-11-27, in session, verbatim
answer to "Should guard 1 stop reporting evil-merge when a PR has no
implementation commits?"):** "ok, makes sense. yes, and for future I'm
accepting this recommendation." The recommendation accepted has two
parts.

**(a) The boundary-gated `evil-merge` exemption.** This record now
carries `OD-GSP-FREEZE-001-001`'s whole call, narrowed on one clause,
and `-001` is superseded (its header status line only; its own body
stands as the record of what was decided on 2026-11-19 and why).

The range is **every non-merge commit reachable from head and not
reachable from origin/<base>** — `git rev-list --no-merges --reverse
origin/<base>..head`, in commit order — so a commit a
feature-to-feature merge brings in on its non-first parent is
classified exactly like any other commit the branch introduces, while
a `Merge origin/<base>` commit adds nothing, because every commit it
carries is already reachable from the base. Merge commits themselves
are never members of this range. Walking the range in commit order,
the **implementation boundary** is the first commit that touches at
least one path outside `specs/`; before it the branch is still doing
steps 1–2, at and after it the branch has pushed implementation. The
three violation classes are `mixed` (one commit touches a frozen and a
non-`specs/` path), `late` (a commit at or after the boundary touches a
frozen path) and `evil-merge` (a merge commit's own diff against its
first parent touches a frozen path neither parent independently
contributes).

**The narrowing.** `evil-merge` is reported only when the range has an
implementation boundary; where the boundary is `none` — no commit in
the range touches a path outside `specs/` — guard 1 reports no
`evil-merge` on any merge commit the range excludes. FR-002 exists to
stop a specification change travelling with its implementation; a
specification-only branch has no implementation for an amendment to
travel with, so the check does not run. `mixed` and `late` are
unaffected: both are computed over the non-merge commit range, which
does not depend on whether a later merge is judged `evil-merge`. A
branch with even one commit outside `specs/` still has a boundary, and
its merges are checked exactly as `-001` specified.

**Why #192 forced this.** `gsp specreview 192` refused at exit 6:
every one of #192's own commits is under `specs/`, so its boundary is
`none`, yet its merge of `origin/main` (`d0e9c187170c`) resolved a
version conflict with #193 by hand, under `specs/changes/`, and guard
1 read that resolution as an amendment "travelling with its
implementation" that does not exist. Every spec PR that merges main
with a hand resolution — which happens after each spec merge (#183) —
hit the same stop, blocked until an operator waived FR-002 for that
head.

**Why not keep the per-head waiver instead.**
*Rejected* — `GSP_SPEC_FREEZE_OVERRIDE` exists for a real guard-1
refusal (§5.6) and is single-use by design. Requiring one for every
spec PR's routine merge-from-main makes the owner a step in every spec
PR's merge, multiplying the cost §5.6's override is meant to bound,
not removing it.

**Residual risk, accepted.** A spec-only PR's merge could still carry
a smuggled specification change under a frozen path, indistinguishable
from a legitimate conflict resolution by this rule alone. Accepted
because the whole PR is specification text, read line by line in the
spec review rounds (`specreview`, `specloop`) regardless of which
commit introduced a given line — the review gap guard 1 exists to
close is an *implementation* PR that never opens such a round, and a
spec-only PR always does.

**(b) Closing the review gap the exemption leaves.** Part (a) relies
on every round of a spec-only PR's review reading the PR's actual
lines, including a merge's hand resolution. `recipes/spec-review.yaml`
step 3 narrows round ≥ 2 to `git diff <prev-sha>..HEAD`
(`recipes/spec-review.yaml:217-219`) — a resolution landing between
`<prev-sha>` and `HEAD` through a merge commit is read correctly by
that range *only when the merge carries no change from the base's own
history that the range would otherwise miss*. The accepted
recommendation closes this: when the commits since the last reviewed
head include a merge commit, the next spec review round reads the
PR's **net diff against its base** — `git diff
origin/<base>...HEAD` — instead of `git diff <prev-sha>..HEAD`, so a
merge resolution is reviewed without the base's own changes mixed into
the line set. See FR-027 (§8.8); the implementing site is
`recipes/spec-review.yaml` step 3, not this record.

**What this changes.** §5.1 (the "Evil merges" paragraph, the
violation-class table, and the "what the rule does to the real
branches" table — the #192 row's verdict becomes `clean`), FR-002 and
its acceptance, the §0.4 table and bullet list, and the `Status:` line
— all now state the boundary-gated exemption as settled rather than
proposed. A new FR-027 (§8.8) states requirement (b) and names
`recipes/spec-review.yaml` step 3 as its implementing site;
`GSP_SKEPTIC_LANE_SPECIFICATION.md:348` cites that same recipe step for
an unrelated reason (anchoring the Skeptic's denial of round context)
and is not touched by this change — FR-027's edit to that step is a
later, separate implementing PR's work, and is not bound by this
document's FR-026 (which restricts only the implementing PR for guards
1 and 2 themselves).
