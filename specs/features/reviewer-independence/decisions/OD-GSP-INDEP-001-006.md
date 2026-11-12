id: OD-GSP-INDEP-001-006
title: Does the author ledger get swept, and with what retention?
status: accepted
decided_by: owner (2026-11-10, in session)
date: 2026-11-10
scope: ENS-GSP-INDEP-001 FR-003, FR-006, §5
supersedes: none
enforced_by: none
revisit_when: $GSP_CACHE/authors/ is large enough to notice, or a branch …
---
**Owner decision, 2026-11-10: accepted as proposed** (the owner, in
session, ratifying the overnight run's decisions log). This status
supersedes the drafting text below: where it calls this record
`proposed`, a delegated call or awaiting the owner, it records how the
record was drafted, not its standing now.

**revisit_when:** `$GSP_CACHE/authors/` is large enough to notice, or a
branch slug collision is observed to have dropped a reviewer that need
not have been dropped

**Open. This is the owner's call and nothing in §4 waits on it.**

`gsp clean` (ENS-GSP-PROV-001) sweeps locks, states, ledgers, gate
temporaries and attempt logs on stated rules, all of them files sitting
directly under `$GSP_CACHE` and matched by name. This unit's ledger is
a *subdirectory* — `$GSP_CACHE/authors/<branch-slug>.tsv`, one
append-only file per branch — so no existing rule reaches it, and
FR-003 adds none.

What that means, stated rather than hidden: the ledger grows without
bound. One row is on the order of 60 bytes and one row is written per
*successful* author round, so the growth is slow — a busy fortnight of
the kind ENS-GSP-SKILL-001 §2 measures is a few hundred rows across a
few dozen files, tens of kilobytes. It is not a problem now; it is a
thing that was decided rather than overlooked.

The question the owner settles is whether a `gsp clean --authors` arm
is worth a later unit, and what retention it would use. The two
candidate rules, both cheap:

- **by PR state**, the rule `--locks` and `--states` already use: sweep
  a branch's file once its PR is merged or closed. Correct, and needs
  the one batched `gh pr list` call `gsp clean` already makes.
- **by age**, the rule `--ledgers` uses. Simpler, offline, and wrong in
  one direction: a long-lived branch's early author rows would age out
  while the branch is still under review, degrading later rounds from
  `verified` to `unverified`.

Deleting the directory by hand is safe at any time and needs no
command: every affected branch degrades to `unverified` (FR-015), which
labels the round honestly. It can never produce a false `verified`,
because a `verified` reading requires a positive record.

Until this is settled, nothing in §4 is conditional on it and §5 lists
the sweep as a non-goal.
