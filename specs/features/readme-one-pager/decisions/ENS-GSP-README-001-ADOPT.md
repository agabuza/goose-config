id: ENS-GSP-README-001-ADOPT
title: Does the owner adopt ENS-GSP-README-001 as drafted?
status: accepted
decided_by: owner (by merge of PR #284)
date: 2026-12-17
scope: ENS-GSP-README-001 §0.4, and the whole document
supersedes: none
enforced_by: none
revisit_when: a new reader has the entry page and still cannot set gsp up
---
**The call taken (delegated; accepted on merge, H-07).** Logged on the
owner's behalf under their 2026-12-17 delegation ("make necessary
decisions on my behalf which I will review in the morning report")
and confirmed by the owner's merge of this PR, #284. This status
supersedes the drafting text below: where it calls this record
`proposed` or awaiting the owner, it records how the record was
drafted, not its standing now.

**The question.** This document replaces the repository's front door
and moves a 2,235-line manual that nine specifications and
twenty-five gate assertions cite. Adoption is the owner's.

**What is already decided, and is not this.** The owner stated the
direction, the seven sections, the roughly-100-to-150-line size, the
`git mv`, the no-assertion-weakened rule and the out-of-scope list in
the 2026-12-17 brief. §5 is written to those. This record is about
the drafting of them, not the asking.

**What accepting it costs.** Three pull requests rather than one,
because ENS-GSP-FREEZE-001 Guard 1 refuses an implementation PR that
amends a specification (§0.3). Nine agreed specifications each take a
path amendment and a version bump. Two standing heading guards are
re-aimed at a new path, which is the only part of this unit where a
wrong implementation makes a gate quiet rather than red (§7).

**What accepting it does not do.** It does not gate this document's
own merge; the `Status:` block states what it gates, which is the
opening of an implementing PR. It does not settle the reference's
name — that is `OD-GSP-README-001-001`, the owner's and open — and it
does not reopen any of the nine specifications for anything but the
path.

`enforced_by` is `none` because an adoption is not a testable
property of the tree; the `revisit_when` above is the whole trigger.
