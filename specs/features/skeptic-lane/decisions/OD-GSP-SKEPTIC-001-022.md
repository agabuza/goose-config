id: OD-GSP-SKEPTIC-001-022
title: How does a spec-mode SLIMMER resolve without an owner command?
status: proposed
decided_by: drafter (delegated, ENS-WORKFLOW-001 FR-020)
date: 2026-11-26
scope: ENS-GSP-SKEPTIC-001 §5.7, §5.10, §8.3 FR-018, FR-035
supersedes: none
enforced_by: tests/skeptic (FR-035's fixtures)
revisit_when: a spec-mode SLIMMER is found to merge unnoticed often
---
**revisit_when:** a spec-mode `SLIMMER` is found to merge unnoticed
often enough that posting the verdict before the merge is not
sufficient visibility.

**The call taken.** A specification PR's `SLIMMER` is resolved by the
owner's own merge of that PR, because the verdict is always posted
before the merge can happen (§5.9's table: the Skeptic runs at READY,
before the hand-off). The merge is therefore never a decision made in
ignorance of the push-back; it is the owner choosing to merge a PR
whose push-back is already visible on it. While the PR is still open,
the lane may apply the alternative with one `gsp specpr` round, but
only when it does not contradict a requirement the owner's own brief
stated — the same caution FR-005 already applies when resolving a
code-mode PR's governing specification.

**Why the merge, and not a separate record.**
`OD-GSP-SKEPTIC-001-019`'s own reasoning (§2.7) is that the owner's
only act should be the merge; inventing a second recorded step for a
specification PR specifically would reopen exactly the thing that
record closes. Requiring a decision record under `specs/**/decisions/`
was already rejected in §6 for the unreachability reason —
ENS-GSP-FREEZE-001 guard 1 refuses an implementation PR writing under
`specs/`, and a specification PR cannot record a decision about its
own unmerged self either, since the record would need to be merged by
the same act it is meant to gate.

**Why the one-`specpr`-round branch is conditional on the brief.** A
specification PR drafted from a stated owner requirement should not
be narrowed by an automatic round that contradicts that requirement;
checking against the brief is the same discipline FR-005's optional
governing-specification resolution already uses, reused rather than
invented twice.

## Alternatives considered

Never apply the alternative automatically in spec mode, always leave
it to the merge — rejected only as *the default for every case*: it
is what happens whenever the brief is unavailable or is contradicted,
so it is not a wasted alternative, but applying it when safe is a
cheaper posted record than refusing the open PR's own obvious fix
(§7, "Round churn").
Require the owner to close the slimmer scope by hand before merging —
rejected: this is exactly `OD-GSP-SKEPTIC-001-019`'s target.

## Risks and failure modes

See ENS-GSP-SKEPTIC-001 §7, "An automatic slimmer trims something the
owner wanted".
