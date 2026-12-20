id: OD-GSP-VERD-001-001
title: Does `spec-verify`'s shared `verdict` field reuse READY/NOT READY, or …
status: accepted
decided_by: owner (delegated to Claude, overnight run 2026-10-18; revocable …
date: 2026-10-19
scope: ENS-GSP-VERD-001 FR-007
supersedes: none
enforced_by: none
revisit_when: the owner revokes the delegation, or reopens whether …
---
**title:** Does `spec-verify`'s shared `verdict` field reuse READY/NOT
READY, or keep its own CLEAN/DRIFT vocabulary?

**decided_by:** owner (delegated to Claude, overnight run 2026-10-18;
revocable by reverting this PR)

**revisit_when:** the owner revokes the delegation, or reopens whether
`spec-verify` should keep its own enum at the shared `verdict` field
(the original revisit_when — "the owner confirms, changes, or rejects
mapping …" — is spent, this acceptance being that confirmation)

Accepted at the interim default this record's own Background already
states: the shared enum applies; `spec-verify`'s `CLEAN` maps to `READY`,
any `DRIFTED` or `UNSUPPORTED` claim maps to `NOT READY`, and the per-claim
`CLEAN`/`DRIFTED`/`UNSUPPORTED`/`UNCHECKABLE` vocabulary survives unchanged
inside `coverage[]`. The default is unchanged; it is now binding, and
ENS-GSP-VERD-001 FR-007 already carries it, so no requirement text moves.

**Background:** the owner delegated this overnight run's business
decisions to Claude on 2026-10-18 ("make necessary business decisions
… to unblock yourself"; config and permission overrides excluded).

No longer blocks MERGE of the implementing PR (#86, open) — ENS-GSP-VERD-001
§7 item 11 is met. Merge itself stays with the owner under constitution
H-05.

## Background (moved from ENS-GSP-VERD-001 §0.1)

`spec-verify` (`recipes/spec-verify.yaml:response`) has never used the
READY/`ISSUES: <n>` vocabulary `pr-review` and `spec-review` share
(`recipes/pr-review.yaml:instructions`, `recipes/spec-review.yaml:parameters`); its own
verdict is `CLEAN` or `DRIFT: <n>`, and its output today is advisory-only —
`specnew)`'s one consumer (`bin/gsp:goose_run`) only prints a warning, nothing halts
or loops on it. FR-007 must decide whether the shared schema's top-level
`verdict` field forces `spec-verify` onto the same READY/NOT READY/
`READY - DECIDE`/`NOT READY - DECIDE`/`NEEDS_FRONTIER` enum pr-review
and spec-review use, or whether `spec-verify` keeps its own enum at
that field (with the shared
schema's *structure* — findings/decisions/coverage — common, but not every
field's *value space*). Forcing the shared enum is simpler and is what "a
shared JSON schema... used by pr-review, spec-review, spec-verify and ready"
reads as literally; it also means a future unit could point the same
round-cap/decide machinery at `spec-verify` without a second translation
layer. It also means, for the first time, an advisory-only check emits a
value ("NOT READY") that looks exactly like the gating signal the other
three recipes use — nothing in this unit wires that up (§5), but the
vocabulary now invites it. **Interim default (FR-007): the shared enum
applies; `CLEAN` maps to `READY`, any `DRIFTED` or `UNSUPPORTED` claim maps
to `NOT READY`; the original `CLEAN`/`DRIFTED`/`UNSUPPORTED`/`UNCHECKABLE`
vocabulary survives unchanged inside each `coverage[]` item, so no
information is lost, only summarised at the top level.** This is
OD-GSP-VERD-001-001.
