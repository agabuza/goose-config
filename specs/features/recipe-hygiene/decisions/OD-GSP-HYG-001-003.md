id: OD-GSP-HYG-001-003
title: What counts as "naming a model other than the pinned one"?
status: accepted
decided_by: owner
date: 2026-10-06
scope: ENS-GSP-HYG-001 FR-004
supersedes: none
enforced_by: none
revisit_when: the lint flags intentional text the rule does not cover
---
a second model name is allowed only when led by `escalate(s/ing)`,
`fallback`, or `override(s)` in the same sentence (the interim default),
so `docs.yaml`, `pr-fix.yaml`, `spec-write.yaml` and `spec-draft.yaml`
keep their escalation text

No longer blocks MERGE of the implementing PR (#76, merged 2026-10-06).

## Background (moved from ENS-GSP-HYG-001 §0.3)

Checked against every recipe's `description:` field against its pinned
`goose_model:`: `docs.yaml:3` (pins glm-5.2, names "gpt-5.6-sol"),
`pr-fix.yaml:3` (pins claude-sonnet-5[1m], names "Opus"),
`spec-write.yaml:3` (pins claude-sonnet-5[1m], names "Opus"), and
`spec-draft.yaml:3` (pins gpt-5.6-terra, names "Sonnet") all name a second
model today, deliberately — each is documenting its own escalation path
("escalates to Opus on demand"), not an error. A lint that flags any second
model name, unqualified, would fail all four on introduction for
intentional, correct text. **Interim default (FR-004): a second model name
is permitted only when one of** `escalate`, `escalates`, `escalating`,
`fallback`, `override`, `overrides` **precedes it anywhere earlier in the
same sentence (case-insensitive); unqualified otherwise.** This exempts the
four recipes above as currently written and still catches a stray or stale
mismatch with no such lead-in. This is OD-GSP-HYG-001-003, accepted by
the owner on 2026-10-06.
