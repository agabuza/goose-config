id: OD-GSP-PROSE-001-002
title: Which line ceilings does the recipe lint enforce?
status: accepted
decided_by: owner
date: 2026-11-30
scope: ENS-GSP-PROSE-001 FR-011
supersedes: none
enforced_by: tests/prose, FR-011's three ceilings and its warn-not-fail case
revisit_when: a ceiling blocks a change the specification requires
---
**revisit_when:** a required rule cannot be added to a recipe without
breaching its ceiling, which would mean the ceiling, not the prose,
is the thing to move.

**Three ceilings only:** `pr-review.yaml` under 300 lines (the
owner's named target, from 409), `spec-review.yaml` under 300 (from
359) and `spec-author.yaml` under 300 (from 306). The other seven
writing recipes get the prose rule and no ceiling: they are already
smaller than the three the owner measured, and a ceiling on a file
nobody has trimmed is a number with no evidence behind it.

**Owner, 2026-11-30, "go ahead with your recommended proposal":**
`spec-author.yaml`'s ceiling rises from 260 to 300 because the 260
figure predated PR #213 (ask mode), whose instructions landed in that
recipe after the figure was measured; the other two ceilings are
unchanged.

**Warn, not fail (owner, 2026-11-29):** a ceiling over count never
fails a PR; `gsp-recipe-lint` names the file and count and exits 0.
This record's own numbers are unchanged; only FR-011's enforcement
moved, answering the Skeptic's SLIMMER that a hard LOC gate was
brittle.

Reversing it is one table in `gsp-recipe-lint`.
