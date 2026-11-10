id: OD-GSP-INDEP-001-007
title: Does an `unverified` round ever become a halt rather than a label?
status: accepted
decided_by: owner (2026-11-10, in session)
date: 2026-11-10
scope: ENS-GSP-INDEP-001 FR-014, FR-015, §6
supersedes: none
enforced_by: none
revisit_when: §6's reported unverified share has fallen and stabilised, …
---
**Owner decision, 2026-11-10: accepted as proposed** (the owner, in
session, ratifying the overnight run's decisions log). This status
supersedes the drafting text below: where it calls this record
`proposed`, a delegated call or awaiting the owner, it records how the
record was drafted, not its standing now.

**revisit_when:** §6's reported `unverified` share has fallen and
stabilised, which is the evidence that the ledger is populated enough
for a halt to be safe

**Open. This is the owner's call and nothing in §4 waits on it.**

FR-015 runs a round whose author families are `unknown` and labels it
`unverified`. The alternative — refuse to review a branch with no
recorded author and no recognised trailer — would refuse every
human-authored PR, which is the normal case and not a defect, so it is
not the drafted behaviour.

What is deferred is the *later* question. Once FR-003's ledger has been
recording for long enough that a `gsp`-authored branch reading
`unverified` is itself a signal — a ledger that was wiped, a lane that
ran with `GSP_REVIEW_BRANCH` unset, a slug collision — should that
reading halt instead of running with a label?

A halt cannot be specified now for a plain reason: the data to set its
condition does not exist yet. The condition would have to distinguish
"no author because a human wrote it" from "no author because the record
is missing", and today there is no per-branch record at all (§2), so
nothing can be measured. §6 therefore reports the `unverified` share as
a figure rather than targeting it, and its trend is the input this
decision needs.

What is settled meanwhile, and is not open: the label itself is
mandatory (FR-014). A reader can tell a round that was checked from one
that merely was not contradicted, which is the whole of what EGM's
"Reviewer Status" table buys and is available immediately.

The middle option, if the owner wants one before the data arrives: halt
only when `GSP_REVIEW_BRANCH` is non-empty and the ledger holds no row
for it *and* the branch's head carries a `gsp` round comment — a
positive sign that `gsp` wrote the branch. That is specifiable but
needs a second lookup per round, and it is not drafted here.
