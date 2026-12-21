id: ENS-GSP-PUB-001-ADOPT
title: Does the owner adopt ENS-GSP-PUB-001 as drafted?
status: accepted
decided_by: owner (2026-12-21, instruction to start implementation)
date: 2026-12-20
scope: ENS-GSP-PUB-001 §0.4, and the whole document
supersedes: none
enforced_by: none
revisit_when: the tracked tree is clean and the check has run for a week
---
**Owner decision, 2026-12-21: accepted as proposed**, on the basis of
the owner's merge of PR #302 (2026-12-20) and the owner's instruction
of 2026-12-21 to start the implementation. Logged on the owner's
behalf and confirmed by the owner's merge of this amendment. This
status supersedes the drafting text below: where it calls adoption
open or unresolved, it records how the record was drafted, not its
standing now.

**The question.** This document removes every built-in target from
`bin/gsp` and from nine recipes, moves one committed profile out of the
tree, deletes one recipe, renames one fixture, edits 134 lines that
name a downstream repository and 363 that name the product it is named
after, and adds a check that fails the gate on a denied term. Adoption
is the owner's.

**What is already decided, and is not this.** The owner stated the
instruction, the five asks, the four questions and a recommended
default for each on 2026-12-20. That is `OD-GSP-PUB-001-001`,
`accepted`, and §5 is written to it. This record is about the document
as a whole.

**What accepting it costs.** Every lane must source a profile; none
may rely on a default. One manual `mv` on the owner's host (FR-009).
Roughly 500 edited lines across 55 files, 258 of them in live
specifications. One new helper under `libexec/`, one new suite, no new
dependency and no change to `.github/workflows/gate.yml`.

**What accepting it does not do.** It does not rewrite git history
(`OD-GSP-PUB-001-003`), rename any specification id
(`OD-GSP-PUB-001-002`), or change what any lane produces. It does not
gate this document's merge; the `Status:` block states what may begin.

`enforced_by` is `none` because an adoption is not a testable property
of the tree; the `revisit_when` above is the whole trigger.
