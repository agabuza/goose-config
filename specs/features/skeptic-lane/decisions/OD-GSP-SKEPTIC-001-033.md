id: OD-GSP-SKEPTIC-001-033
title: Can a claude-acp rung answer, and does one ask id survive an @file brief?
status: accepted
decided_by: owner (by merge of PR #217)
date: 2026-11-29
scope: ENS-GSP-SKEPTIC-001 FR-033, FR-043, §5.11, OD-GSP-SKEPTIC-001-017
supersedes: none
enforced_by: tests/skeptic, FR-033's and FR-043's new cases
revisit_when: a claude-acp rung gains a schema-respecting final_output path
---
**enforced_by:** `tests/skeptic`, FR-033's cases that a `claude-acp`
rung in the walk posts a valid envelope with the schema stripped and
that an `implicit-unavailable` head answers again on a later call with
no `GSP_FORCE`; and FR-043's cases that the ask-mode walk's notes name
no `$pr` and that every brief arm computes one ask id per brief.

**revisit_when:** goose's `claude-acp` provider gains a way to honour
`response.json_schema` without demanding `final_output`, at which
point the named strip becomes dead code rather than the only path.

**The call taken: yes to all four, plus the fifth as #216 already
answers.** Issue #215 (owner, 2026-11-29), evidenced by #212, #213 and
#214: every Skeptic run on a `claude-acp` rung ended `unavailable`,
because `goose_run` strips `response.json_schema` only for
`_verdict_schema_recipe`'s four recipes, which exclude `skeptic`
(OD-GSP-SKEPTIC-001-017); with the schema gone the prompt named no
shape; the ask-mode retry read `$pr` under `set -u`; and
`skeptic_ask_gate` hashed a literal `@file` argument while `gsp
skeptic --ask` hashed the file's content, filing one ask under two
ids.

1. **FR-033 names `skeptic` at the strip, explicitly.** Every
   `claude-acp` rung the role ever runs — its pin, its named fallback,
   any rung the `unavailable` walk reaches — runs
   `recipes/skeptic.yaml` with `response.json_schema` stripped, named
   beside `_verdict_schema_recipe`'s list rather than folded into it.
2. **One home for the shape: the recipe's own prompt.** A fenced
   `json` block naming FR-008's keys, read by `extract_candidate`'s
   existing fenced-block branch — not text `bin/gsp` appends.
3. **The ask-mode walk never reads `$pr`.** Its retry notes name the
   ask id in `$pr`'s place, in both FR-033's walk and FR-043's ask-mode
   use of it, so `set -u` raises nothing.
4. **One ask id per brief.** `skeptic_ask_gate` hashes the brief
   argument after `@file` expansion, the same content `gsp skeptic
   --ask` hashes, in each of `define`, `specnew`, `specpr`, `feature`
   and `impl`.
5. **`implicit-unavailable` does not consume the one-verdict-per-head
   record.** Consistent with issue #216's FR-019 change: a later `gsp
   skeptic <pr>` re-enters FR-033's walk and may return a real verdict
   once a rung is available, with no `GSP_FORCE` required.

**Out of scope, named by issue number.** `gsp-freeze`'s `status_block`
reading only the first paragraph after `**Status:**` (issue #215's
related note) belongs to `ENS-GSP-FREEZE-001`, not this record.

## Alternatives considered

Folding `skeptic` into `_verdict_schema_recipe`'s own list, rather than
naming it beside that list — rejected: that list is also what the four
`render` kinds branch on, and the Skeptic is deliberately not a fifth
one (OD-GSP-SKEPTIC-001-017).

Appending the shape text from `bin/gsp` after the strip, as the
patch in issue #215 did — rejected: two homes for one fact, and H-03
already binds every change to the recipe's own `version:`, which a
`bin/gsp`-appended block does not exercise.

## Risks and failure modes

Re-entering FR-033's walk on every `gsp skeptic <pr>` call against an
`implicit-unavailable` head costs one more walk's worth of calls per
re-run while every rung stays down — accepted, since each call still
makes at most one attempt per rung and FR-022 bounds how often the
walk runs per READY branch.
