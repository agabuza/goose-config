id: OD-GSP-INDEP-001-003
title: Is there any override that permits identical-model self-review?
status: accepted
decided_by: owner (2026-11-10, in session)
date: 2026-11-10
scope: ENS-GSP-INDEP-001 FR-009, FR-011, FR-016
supersedes: none
enforced_by: tests/independence (§7 item 1 case 5, GSP_FORCE and …
revisit_when: never, by construction — reversing this is an amendment to …
---
**Owner decision, 2026-11-10: accepted as proposed** (the owner, in
session, ratifying the overnight run's decisions log). This status
supersedes the drafting text below: where it calls this record
`proposed`, a delegated call or awaiting the owner, it records how the
record was drafted, not its standing now.

**enforced_by:** tests/independence (§7 item 1 case 5, `GSP_FORCE=1` and
`GSP_NO_FALLBACK=1` each still refusing an identical-only ladder)

**revisit_when:** never, by construction — reversing this is an
amendment to FR-016 and to this record, which is the asymmetry the
record exists to create

**Proposed: no override. None.** The owner's words, 2026-11-09: "no env
override that permits identical-model self-review."

Named explicitly, because an unnamed variable is how an override gets
added by accident: `GSP_NO_FALLBACK`, `GSP_FORCE`,
`GSP_REVIEW_PROVIDER`/`_MODEL`, `GSP_SPEC_REVIEW_PROVIDER`/`_MODEL`,
`GSP_AMEND_PROVIDER`/`_MODEL`, `GSP_REVIEW_AUTOTIER`,
`GSP_REVIEW_RECIPE` and an explicit `--provider/--model` are all
subject to FR-009's partition, and none restores an identical rung.
`GSP_REVIEW_BRANCH` is a subject selector rather than an override: it
says which branch is under review and can only add author families,
never remove them.

`GSP_NO_FALLBACK=1` deserves its own sentence because it is the one
that looks like an exemption and is not. With it set, the rung list is
rung 0 alone; if that rung is the identical model, the whole ladder is
the identical model and the round refuses. That is not an edge case to
soften — it is the one-rung version of the same rule, and it is the
behaviour `README.md:413` already asks for.

What this costs: an operator who is certain, at 02:00, that this one
round is fine has no way to say so. That is the intent. The guard's
whole value is that it cannot be switched off in a hurry, and the
history in ENS-GSP-SKILL-001 §2 — eleven stacked reviewer overrides in
one env file, the eleventh unreadable without executing it — is what an
escape hatch on this rule would become.

The reversal, if the owner ever wants one, is to edit FR-016 and this
record in a reviewed PR. Deliberately more expensive than setting a
variable.
