id: OD-GSP-GATES-001-002
title: Does `GATE FAILED:` carry the full label or the bare script name?
status: accepted
decided_by: owner (delegated to Claude, overnight run 2026-10-18; …
date: 2026-10-19
scope: ENS-GSP-GATES-001 FR-002
supersedes: none
enforced_by: tests/gates (FR-002 log format)
revisit_when: the owner wants `gsp incidents` gate history continuous …
---
**revisit_when:** the owner wants `gsp incidents` gate history
continuous across this change

**decided_by:** owner (delegated to Claude, overnight run 2026-10-18;
revocable by reverting this PR)

Accepted at the interim default §0.4 already records:
"**OD-GSP-GATES-001-002** — `GATE FAILED:` carries the full label, which
breaks `gsp incidents` offender grouping once." The default is
unchanged; it is now binding.

**Background:** the owner delegated this overnight run's business
decisions to Claude on 2026-10-18 ("make necessary business decisions
… to unblock yourself"; config and permission overrides excluded).

The full label. Once a gate's label is its command text, the failure
line reads `GATE FAILED: pnpm install`, where today it reads
`GATE FAILED: install` (`bin/gsp:classify_out`). One format for every gate beats
a special rule that strips a leading `pnpm ` from the storefront's five
and nothing else.

The problem statement asks for the log format to be "unchanged for the
storefront" while also defining the label as the command text; those two
cannot both hold, because today's header and failure labels already
disagree (`--- pnpm install ---` against `GATE FAILED: install`,
`bin/gsp:classify_out`). The header stays byte-identical; the failure line
is what moves.

The consequence, stated so it is not discovered later: `incident gate`
takes its subject from this label (`bin/gsp`), so the worst-
offenders and digest groupings (`bin/gsp:lane_config_dir`, `bin/gsp:lane_config_dir`) will see
`pnpm test` as a subject distinct from the 234 `test` rows already in
the action log. Gate history before and after the change groups
separately, once. No failing set, no delta and no verdict changes.

Reversing this is a one-line strip in `run_gates` and a test edit.
