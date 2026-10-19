id: OD-GSP-OWNER-001-001
title: The owner-state table, label names, wait clock and failure policy
status: proposed
decided_by: owner
date: 2026-10-09
scope: ENS-GSP-OWNER-001 §0.4, §5, §6, §9
supersedes: none
enforced_by: ENS-GSP-OWNER-001 FR-001, FR-006, FR-009
revisit_when: the owner answers, amends or rejects any of the six questions
---
Issue #26 gives examples ("e.g. running / waiting-on-owner /
ready-to-merge"), not a settled policy. Six choices belong to the owner and
are deliberately unanswered in ENS-GSP-OWNER-001. Implementation is blocked
on all six.

1. **The predicate table.** Which conditions put an open PR in active
   work, in owner-waiting work, and in ready-for-owner-merge. State
   specifically whether each of a trailing ` - DECIDE` verdict
   (`bin/gsp:1493`), `NEEDS_FRONTIER`, an unresolved OWNER finding, an
   open case-file `decisions[]` entry, and an open named `OD-*`/`DEC-*`
   id makes a PR wait on the owner — and whether any of them alone is
   enough.
2. **The label names.** The exact GitHub label string per state. Only
   `gsp` sets or clears this set; labels outside it stay untouched
   (FR-005).
3. **The wait clock.** Which observable GitHub or case-file event starts
   the current wait, and what happens to a PR that leaves the
   owner-waiting state and later re-enters it. ENS-GSP-OWNER-001 FR-009
   assumes a new interval begins; confirm or change that.
4. **The failure policy.** When GitHub or the case file cannot be read,
   does the operation fail loudly, or does it leave existing managed
   labels unchanged and report the gap? FR-006 forbids guessing either
   way until this is settled.
5. **The eight-hour target.** Should issue #26's "median READY-to-merge
   under eight hours by week four" become a normative success measure? If
   so, fix its cohort, its start and end timestamps, and the source the
   measurement is read from. ENS-GSP-OWNER-001 §9 declines to invent them.
6. **CORPUS-001's counted acceptance.** Registering any new
   specification moves ENS-GSP-CORPUS-001's record count (15 → 17 here)
   and the corpus sha its `specs/state/*.md` carries. Should CORPUS-001
   FR-004/FR-008 keep stating `15` literally, with every new document
   editing `tests/corpus`, or be amended to a derived count? See
   ENS-GSP-OWNER-001 §8.

Answering these in the specification instead would turn review prose into
a workflow rule the owner never approved — the outcome ENS-GSP-CONT-001 §5
and ENS-GSP-AMEND-001 §0.4 both avoided by deferring to issue #26.
