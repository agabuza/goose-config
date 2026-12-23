id: ENS-GSP-JUDGE-001-ADOPT
title: Does the owner adopt ENS-GSP-JUDGE-001 as drafted?
status: proposed
decided_by: owner
date: 2026-12-17
scope: ENS-GSP-JUDGE-001 §0.4, and the whole document
supersedes: none
enforced_by: none
revisit_when: the owner has read a retrospective written by the new rung
---
**The question.** This document moves eight recipes off a free local
rung onto subscription quota, widens the model registry's schema and
changes what a retrospective is allowed to assert. Adoption is the
owner's.

**What is already decided, and is not this.** The owner stated the
direction, the ladder shape, the cheapest-tier constraint, the
per-repository retrospective, the measured-change rule, the
`GSP_RETRO` default and the M3 deferral in the 2026-12-16 problem
statement. That is `OD-GSP-JUDGE-001-001`, `accepted`, and §5 is
written to it. This record is about the document as a whole.

**What accepting it costs.** 236 Claude calls a week where
`GSP_RETRO=1`, 36 a week otherwise (§2.5) — quota the local rung did
not spend. Two more fields on every registry entry. One behaviour
change in `ladder_for` and one in `do_retro`. Eight recipes lose a
pin and bump a version.

**What accepting it does not do.** It does not gate this document's
merge, and it does not gate the implementing PRs: the `Status:` block
states what MAY begin. The four questions of §0.4 are separate
records and none of them gates a build either.

`enforced_by` is `none` because an adoption is not a testable
property of the tree; the `revisit_when` above is the whole trigger.
