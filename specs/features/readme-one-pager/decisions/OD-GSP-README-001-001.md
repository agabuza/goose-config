id: OD-GSP-README-001-001
title: What is the reference file called, and where does it live?
status: accepted
decided_by: owner (by merge of PR #284)
date: 2026-12-17
scope: ENS-GSP-README-001 §5.1 and FR-001; every re-point's path
supersedes: none
enforced_by: tests/run's link check (FR-014) once the unit is built
revisit_when: a second root document moves out and both want one home
---
**The call taken (delegated; accepted on merge, H-07).** Accepted at
the brief's own default, `docs/REFERENCE.md`, on the same basis as
`ENS-GSP-README-001-ADOPT`: logged under the owner's 2026-12-17
delegation and confirmed by the owner's merge of this PR, #284. The
owner may still rename it at merge. This status supersedes the
drafting text below: where it calls the name open or the owner's to
settle, it records how the record was drafted, not its standing now.

**The question, and the brief's own answer.** The owner's brief
proposes `docs/REFERENCE.md` and says in the same sentence that the
name is theirs to settle. This record carries that default and waits.

**Why it is not the drafter's.** The path is what a reader types, what
the entry page links, what nine specifications cite and what the two
heading guards resolve. Every one of those is mechanical and cheap to
change while the record is open, and awkward afterwards; none of them
prefers one name over another on technical grounds.

**What the default costs, if it stands.** One new directory holding
one file. ENS-GSP-README-001 §4 keeps it that way: nothing else moves
under `docs/`, so the choice does not commit the repository to a docs
tree.

**What is settled either way.** That the manual moves rather than
being pruned or deleted, and that it moves with `git mv` so
`git log --follow` reaches its history. Those are the brief's, not
this record's.

**Answering it.** `gsp decide` on this record's id, or a merge of the
specification PR with a name written into §5.1. PR 1 and PR 2 of §9
do not wait on it; PR 3 does.
