id: OD-GSP-COCKPIT-001-030
title: Does the step strip duplicate onto Overview, or move there?
status: accepted
decided_by: owner (by merge of this PR)
date: 2026-12-04
scope: ENS-GSP-COCKPIT-001 §6.3, §6.7, FR-025, FR-063 (new)
supersedes: none
enforced_by: tests/cockpit FR-063
revisit_when: Overview's own field list outgrows one screen with the
  strip above it
---
**The call taken (delegated; accepted on merge, H-07).** The owner's
2026-12-04 instruction was in terms: "show the workflow steps as
connected boxes," read beside the measurement that the strip renders
only on the Plan tab (`node_rows()`, `libexec/gsp-cockpit:5110-5112`:
`tab == TABS[3]` is the only call site of `plan_pane`/`strip_rows`;
`run_overview()`, called for `TABS[0]`, never calls either). Two
shapes were available: move the strip onto Overview and demote Plan to
a secondary tab, or render it on both. Settled: the strip renders on
**both** — Overview opens with the same strip, above the TL;DR and
the rest of Overview's fields (FR-025, FR-054), and Plan keeps it,
unchanged, as its own first content. `[`/`]` move the step selection
from Overview exactly as they already do from Plan, since the
selection they drive is one piece of UI state (the selected step
index) a run node carries regardless of which tab is open.

**Why both rather than a move.** Plan is where §6.7's own
per-step detail (a selected box's start/finish/duration/agents/events)
already lives, and nothing in the owner's wording asks to remove that.
Duplicating the strip costs one `render` call already proven pure and
reusable (§6.2) — `strip_rows` is called from a second tab's row
builder, not reimplemented — and it is what makes the strip "the first
thing the operator sees," which a tab the operator must additionally
switch to would not.
