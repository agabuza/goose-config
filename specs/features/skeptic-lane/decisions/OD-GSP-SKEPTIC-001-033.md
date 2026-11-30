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
**enforced_by:** `tests/skeptic`, FR-033's case that a `claude-acp`
rung in `skeptic`'s ladder posts a valid envelope with the schema
stripped; and FR-043's cases that the ask-mode call's notes name no
`$pr` and that every brief arm computes one ask id per brief.

**revisit_when:** goose's `claude-acp` provider gains a way to honour
`response.json_schema` without demanding `final_output`, at which
point the named strip becomes dead code rather than the only path.

**The call taken: yes to all four.** Issue #215 (owner, 2026-11-29),
evidenced by #212, #213 and #214: every Skeptic run on a `claude-acp`
rung ended `unavailable`, because `goose_run` strips
`response.json_schema` only for
`_verdict_schema_recipe`'s four recipes, which exclude `skeptic`
(OD-GSP-SKEPTIC-001-017); with the schema gone the prompt named no
shape; the ask-mode retry read `$pr` under `set -u`; and
`skeptic_ask_gate` hashed a literal `@file` argument while `gsp
skeptic --ask` hashed the file's content, filing one ask under two
ids.

1. **FR-033 names `skeptic` at the strip, explicitly.** Every
   `claude-acp` rung the role ever runs — its pin, any rung the shared
   checking-role ladder's case reaches, its named fallback — runs
   `recipes/skeptic.yaml` with `response.json_schema` stripped, named
   beside `_verdict_schema_recipe`'s list rather than folded into it.
2. **One home for the shape: the recipe's own prompt.** A fenced
   `json` block naming FR-008's keys, read by `extract_candidate`'s
   existing fenced-block branch — not text `bin/gsp` appends.
3. **The ask-mode call never reads `$pr`.** Its notes name the ask id
   in `$pr`'s place, in both FR-033's `goose_run skeptic` call and
   FR-043's ask-mode use of it, so `set -u` raises nothing.
4. **One ask id per brief.** `skeptic_ask_gate` hashes the brief
   argument after `@file` expansion, the same content `gsp skeptic
   --ask` hashes, in each of `define`, `specnew`, `specpr`, `feature`
   and `impl`.
5. **`implicit-unavailable` is terminal for the head.** Unaffected by
   this record's own call: it does not charge FR-019's cap (#216,
   unchanged), but it does end that head's resolution — only
   `GSP_FORCE=1` or a new READY head runs the arm against it again
   (FR-021, FR-033).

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

A head recorded `implicit-unavailable` stays that way even once a
spent rung recovers, until `GSP_FORCE=1` or a new READY head —
accepted, since the alternative is a plain re-run quietly repeating
the same ladder on every invocation of a head already judged (§5.1).
