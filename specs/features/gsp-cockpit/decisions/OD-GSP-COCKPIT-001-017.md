id: OD-GSP-COCKPIT-001-017
title: How does "no automatic reordering while live" reconcile with a
  default view ordered by state and recency?
status: accepted
decided_by: owner (by merge of this PR)
date: 2026-12-03
scope: ENS-GSP-COCKPIT-001 §5.15, §6.3, FR-024, FR-051
supersedes: none
enforced_by: tests/cockpit FR-024, FR-051
revisit_when: the owner asks for a frozen row order again
---
**The call taken (delegated; accepted on merge, H-07).** The owner's
2026-12-03 instruction to rework the cockpit so it "focus[es] on
currently running runs by default" delegates how v1.0's "nothing
reorders while live" (§6.3) is reconciled with that ask. Ordering is
recomputed every refresh from each group's own current class and
recency; only **selection and expansion** are guaranteed to survive a
refresh and a reorder, exactly as FR-024 already required for a
refresh alone.

**Why.** v1.0's promise was written for a default view that showed
every stream, where only keeping the cursor in place mattered. A
default view whose entire point is "running first, most recent next"
cannot also freeze row order — the two are the same requirement read
two ways. Narrowing the promise to what it was actually protecting
(the cursor, not the row) keeps both halves of the owner's intent
true at once.

**The smallest rule, not the most general one.** Ordering responds
only to a group's own class and recency, not to every field that
might change on refresh (a TL;DR line updating does not move a row).
A later record may still ask for finer-grained reordering control.
