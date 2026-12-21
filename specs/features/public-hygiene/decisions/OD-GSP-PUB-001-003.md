id: OD-GSP-PUB-001-003
title: Is git history rewritten, or is the tree cleaned only?
status: accepted
decided_by: owner (by merge of PR #302)
date: 2026-12-20
scope: ENS-GSP-PUB-001 §4, §6
supersedes: none
enforced_by: none
revisit_when: the owner needs the history itself to be clean
---
**Accepted: the tree is cleaned, history is not rewritten.** On
2026-12-20 the owner was told, before merging, that merging PR #302
accepts the recommended default of each open question, and merged it;
logged on the owner's behalf and confirmed by the owner's merge of
this PR, which the owner may still withhold. The `Recommended:` below
is that decision, not drafting advice. No default changes.

**The question.** The history of this public repository already carries
the downstream repository's name and the personal paths, and has done
since the first commit. The owner asked whether it is rewritten or left
alone.

**Recommended: clean the tree only.** A rewrite is destructive and buys
nothing that is not already copied. Concretely:

- every clone and every worktree of this repository breaks, including
  the review clones `gsp` creates per PR;
- every open pull request is invalidated, PR #257, #259, #292 and #300
  among them;
- every commit sha cited in a specification, a decision record, a
  change file, a PR body or a GitHub comment stops resolving — this
  corpus cites shas in its own generated state header;
- and the content is already public. Anyone who fetched it has it, and
  GitHub's own pull-request refs keep unrewritten copies.

**What tree-only leaves.** A reader who runs `git log -S` on the
history finds the name. That is accepted: the goal §1 states is a clean
*tracked tree*, which is what a clone checks out, what the GitHub web
view shows and what every reader of this repository actually reads.

**What this does not decide.** Whether a future commit may reintroduce
a term. FR-014 and FR-019 decide that, and they govern the tree from
the merge of the implementing PR onward.
