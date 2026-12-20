id: OD-GSP-CFREE-001-003
title: Does anything stay committed under specs/state/?
status: proposed
decided_by: owner
date: 2026-12-20
scope: ENS-GSP-CFREE-001 §5.1, §5.2, FR-001 to FR-006
supersedes: none
enforced_by: ENS-GSP-CFREE-001 FR-001
revisit_when: the owner wants either file readable in the default branch
---
**The question.** The brief preferred an uncommitted `specs/state/` and
allowed an exception: "If something must stay committed, say what and
why, and make it conflict-free by construction". Does anything qualify?

**The answer: nothing.** All three tracked files go -
`decisions.md`, `queue.md` and `queue.columns`.

**Why `decisions.md` does not need to stay.** Its entire input is
`specs/**/decisions/*.md`, one file per record, already in the tree.
Any reader at any commit can regenerate it, and the gate run's summary
regenerates it on every push to main (FR-005). The committed copy adds
no fact; it adds 107 shared-file pairs (§2.1).

**Why `queue.md` does not need to stay.** Its three stable columns are
the Pulls page's own columns, and that page is live. §2.3 measures the
committed copy going 10 rows stale in 54 minutes. Its three live
columns were already removed from the committed render by
ENS-GSP-CORPUS-001 FR-010 because they are one machine's cache.

**Why `queue.columns` goes with them.** `queue.columns` reads
`stable` here, so today's render is three columns (FR-007); removing
it with no replacement marker at `$GSP_CACHE/state/` flips the
relocated `queue.md` to FR-011's unmarked six-column default. FR-002
closes that gap: `gsp state write` MUST carry this repository's
current column choice into the `$GSP_CACHE/state/` render, so the
relocation does not change the shape the owner reads.

**What a `no` would mean.** Keeping `decisions.md` committed is the
only defensible half - its input is in the tree - and it would then
need a `.gitattributes` merge driver plus a regenerate step, which §6
rejects as resolving a conflict rather than preventing it.
