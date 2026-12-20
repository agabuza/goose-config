id: OD-GSP-GATES-001-004
title: Does a gate failure with an empty vitest delta read `fail`?
status: accepted
decided_by: owner (delegated to Claude, overnight run 2026-10-18; …
date: 2026-10-19
scope: ENS-GSP-GATES-001 FR-012
supersedes: none
enforced_by: tests/gates (FR-012 gate-failure set)
revisit_when: the owner prefers the storefront's verdicts byte-identical …
---
**revisit_when:** the owner prefers the storefront's verdicts
byte-identical to today's, gate failures included

**decided_by:** owner (delegated to Claude, overnight run 2026-10-18;
revocable by reverting this PR)

Accepted at the interim default §0.4 already records:
"**OD-GSP-GATES-001-004** — a gate failure with an empty vitest delta
reads `fail`, not `baseline`." The default is unchanged; it is now
binding.

**Background:** the owner delegated this overnight run's business
decisions to Claude on 2026-10-18 ("make necessary business decisions
… to unblock yourself"; config and permission overrides excluded).

Yes. `failing_set` reads vitest marker lines only (`bin/gsp:failing_set`),
so a gate whose output has none — `bash tests/run` is exactly such a
gate — contributes nothing to the failing set. A red `tests/run` on a
branch would then produce an empty delta against the baseline and record
`baseline`, "failing set equals the cached baseline" (`bin/gsp:provider_ready`).
The unit would deliver a gate log nobody can act on, which is the
opposite of its purpose.

FR-012 therefore adds a second, parallel set — the `GATE FAILED:` labels
in the log, in `$CACHE/gatefail-<label>.txt` — and lets a new entry in it
turn `baseline` into `fail`. The vitest sets, `new-<label>.txt`, the
incident detail string and `gsp delta`'s output are untouched, so the
storefront's numbers do not move.

This is an addition beyond the problem statement's dictated list, and it
does change one storefront verdict case: a `pnpm build` that fails while
no vitest test does reads `fail` after the change where it read
`baseline` before. That case is a broken build, so `fail` is the honest
answer and ENS-GSP-HARD-001 FR-018's reasoning (do not let a baseline
row speak for a real regression) runs the same way here. It is recorded
rather than buried because "unchanged for the storefront" was dictated.
