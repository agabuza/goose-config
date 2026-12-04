id: OD-GSP-COCKPIT-001-029
title: What does a PR group's tree row show, in what order, and how
  does a project row name itself?
status: accepted
decided_by: owner (by merge of this PR)
date: 2026-12-04
scope: ENS-GSP-COCKPIT-001 §6.3, FR-023, FR-062 (new)
supersedes: none
enforced_by: tests/cockpit FR-062
revisit_when: an id format other than `owner/repo` is adopted for
  `GSP_REPO`
---
**The call taken (delegated; accepted on merge, H-07).** The owner's
2026-12-04 measurement found a PR group's tree row showing
`pr252  open  2026-12-04T00…` with no title, against the mock's own
group row, which is a name. Verified against the code: `group_name()`
(`libexec/gsp-cockpit:4108-4123`) builds `[id, state, finished[:16],
title]` in that order, and `truncate()` (line 4237) cuts from the
**end** of the joined string — so once id, state and finish time
already fill the available width, the title, appended last, is the
first and only thing dropped. Settled: a PR group's row reads
`#<N> <title, truncated> <state> <finish time>` — the title moves
immediately after the number, ahead of state and time, so a width
budget drops the end of the *title* (truncated in place, per §6.3's
existing truncation rule) rather than the whole title; a spec-only
group keeps its existing `<spec id> <state> <finish time>` shape,
having no title to place.

**The project row.** The same measurement found the project row
reading the raw id `agabuza_goose-config+gsp-goose-config`
(`tree_nodes()`, `libexec/gsp-cockpit:4202`, `"name": project["id"]`).
Settled: a project row's displayed name is `<repo>` reformatted
`owner/repo` (the `GSP_REPO` value verbatim, which is already in that
shape) where a repo is known, or the project's own id string where it
is not (`unattributed`, or an id whose repo half could not be
backfilled per `OD-GSP-COCKPIT-001-022`); the id itself is kept as
the row's own address for `<id>` addressing (FR-017), unchanged —
only the **label** a human reads changes.

**Why reorder rather than widen the row.** Widening the row competes
with the 32-38% tree-width budget (FR-022) that every other row shape
already respects; reordering costs nothing and fixes exactly the
complaint, which was about what gets cut, not about the row's total
width.
