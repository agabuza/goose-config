id: ENS-GSP-CFREE-001-ADOPT
title: Does the owner adopt ENS-GSP-CFREE-001 as drafted?
status: proposed
decided_by: owner
date: 2026-12-20
scope: ENS-GSP-CFREE-001 §0.4, and the whole document
supersedes: none
enforced_by: none
revisit_when: two independent spec PRs have been opened and merged
---
**The question.** This document stops tracking two generated files,
replaces `specs/README.md` §2, rewrites 1,208 code citations, adds a
field to the READY acknowledgement and narrows another document's
guard. Adoption is the owner's.

**What is already decided, and is not this.** The owner stated the
direction, the preference for an uncommitted `specs/state/`, the
own-change definition, the anchor form, the shared-list rule, the
cause-5 question, the no-loss constraint, the one-PR-pair constraint
and the metric in the 2026-12-20 brief. That is
`OD-GSP-CFREE-001-001`, `accepted`, and §5 is written to it. This
record is about the document as a whole.

**What accepting it costs.** The decisions register and the queue stop
being readable by opening a file in the default branch; they are read
by command, in a gate run's summary, and on the Pulls page (§5.2). One
implementation PR touches every document in the corpus once, to
rewrite its citations and add its `**Map:**` line.

**What accepting it does not do.** It does not gate this document's
merge or the implementing PR: the `Status:` block states what MAY
begin. The six delegated records of §0.4 are separate and none of them
gates a build. It changes nothing in `agabuza/ensans-storefront`
(H-06).

`enforced_by` is `none` because an adoption is not a testable property
of the tree; the `revisit_when` above is the whole trigger.
