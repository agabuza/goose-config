id: OD-GSP-FREEZE-001-009
title: Does evil-merge fire on a spec-only PR's merge-from-main?
status: proposed
decided_by: drafter (delegated, ENS-WORKFLOW-001 FR-020)
date: 2026-11-26
scope: ENS-GSP-FREEZE-001 §5.1, FR-002
supersedes: none
enforced_by: tests/freeze, the #192-shape and boundary-none fixtures
revisit_when: a spec-only PR's merge is shown to smuggle a real
---
**revisit_when:** a spec-only PR's merge is shown to smuggle a real
implementation change under a frozen path, not merely a conflict
resolution — at which point the boundary-`none` exemption needs a
second condition rather than removal.

**The call taken (proposed, drafter, 2026-11-26, answering issue
#197).** `evil-merge` is reported only when the range has an
implementation boundary; when the boundary is `none` — no commit in
the range touches a path outside `specs/` — guard 1 reports no
`evil-merge`, on any merge commit the range excludes. FR-002 exists to
stop a specification change travelling with its implementation; a
specification-only branch has no implementation for an amendment to
travel with, so the check does not run.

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

**What stays unchanged.** `mixed` and `late` are unaffected: both are
computed over the non-merge commit range, which does not depend on
whether a later merge is judged `evil-merge`. A branch with even one
commit outside `specs/` still has a boundary, and its merges are
checked exactly as before this round.

**Residual risk, accepted.** A spec-only PR's merge could still carry
a smuggled specification change under a frozen path, indistinguishable
from a legitimate conflict resolution by this rule alone. Accepted
because the whole PR is specification text, read line by line in the
spec review rounds (`specreview`, `specloop`) regardless of which
commit introduced a given line — the review gap guard 1 exists to
close is an *implementation* PR that never opens such a round, and a
spec-only PR always does.

**Blocked on owner ratification (round 1 F1, 2026-11-26).** This call
narrows `OD-GSP-FREEZE-001-001`, which is `accepted` — a `proposed`
delegated record does not silently override an `accepted` one
(ENS-WORKFLOW-001 FR-018). The specification body does not apply this
narrowing: `-001`'s unconditional `evil-merge` rule stands in §5.1 and
FR-002, and a spec-only PR's merge-from-main under the #192 shape is
still refused `evil-merge`, routed through §5.6's per-head override.
This record stays open for the owner to either ratify it — recording
it `decided_by: owner` and setting `supersedes: OD-GSP-FREEZE-001-001`
— or close it in favour of keeping the per-head override for this
shape too.

**What this changes.** Nothing in the specification body yet. The
edits originally made against §5.1 (the "Evil merges" paragraph and
the violation-class table), the "what the rule does to the real
branches" table (a #192 row), FR-002 (the command and its acceptance),
and the §0.4 table and `Status:` line counts were reverted in this
record's round-1 amendment (2026-11-26) because they applied this
call's narrowing as if it were already decided, contradicting `-001`.
They apply only once the owner ratifies this record.
