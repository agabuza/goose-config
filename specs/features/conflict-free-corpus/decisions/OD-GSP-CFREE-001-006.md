id: OD-GSP-CFREE-001-006
title: Does guard 1's range exclude the integration branch?
status: proposed
decided_by: owner
date: 2026-12-20
scope: ENS-GSP-CFREE-001 §2.6, §5.6, FR-018, FR-019
supersedes: none
enforced_by: ENS-GSP-CFREE-001 FR-018
revisit_when: a specification edit reaches an implementation PR unnoticed
---
**The question.** The brief asked whether cause 5 - the fixed merge
stack - "can be relaxed once the state files are no longer committed".

**The brief's hypothesis does not hold.** It supposed that "a code PR
that merges main no longer carries foreign spec changes it did not
write". It still carries them: main's merged specification commits are
foreign whether or not `specs/state/` is tracked. §2.6 measures why.
An implementation PR's base is its specification branch (PR #285's
`baseRefName` is `spec/cont-review-run-states`), and guard 1's range is
`origin/<base>..<head>` (`libexec/gsp-freeze:guard1`). Every commit on
the integration branch that the specification branch has not taken is
therefore inside the range, lands at or after the implementation
boundary, and classifies as `late`.

**The relaxation, and it is real.** Both ranges gain one term:
`rev-list ... <head> --not <base> $BASELINE_REF`. A commit already
reachable from the integration branch was reviewed and merged by the
owner under H-05, so it cannot be an amendment smuggled into this
implementation PR - the only thing guard 1 exists to catch.

**What it does not weaken.** Every row of ENS-GSP-FREEZE-001 §5.1's
outcome table keeps its verdict, because every commit those rows name
is on the branch and not on the integration branch: storefront #71
still reports six `late`, goose-config #152 two, #158 and #122 one
each, #163 and #154 stay clean, the §2 step 5 shape stays clean, and a
feature-to-feature merge carrying a `specs/` edit on its non-first
parent stays `late` unless that parent is already merged. FR-018's
acceptance keeps the whole table as a test.

**What a `no` would mean.** The merge stack stays. Removing the state
conflicts reduces how often a code branch must merge main at all, so
the cost falls either way - but the branch that does merge main still
has to wait for its specification branch, for a reason that has nothing
to do with what it wrote.
