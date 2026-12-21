id: OD-GSP-CONT-001-002
title: Can a reviewer-agent's acceptance alone close a disputed BLOCKER/MAJOR …
status: accepted
decided_by: owner
date: 2026-10-05
scope: ENS-GSP-CONT-001 FR-004
supersedes: none
enforced_by: none
revisit_when: issue #26's owner-state flow exists
---
**title:** Can a reviewer-agent's acceptance alone close a disputed
BLOCKER/MAJOR as `wontfix`?

yes — the reviewer-agent's acceptance of a fixer's refusal is
sufficient, alone, to set a BLOCKER/MAJOR finding to the terminal
`wontfix` (the interim default, today's practice)

No longer blocks MERGE of the implementing PR (ENS-GSP-CONT-001 §7 item
10).

## Background (moved from ENS-GSP-CONT-001 §0.2)

Today a fixer may `refuse` a BLOCKER/MAJOR finding with evidence, and "the
reviewer has accepted them before" (`recipes/pr-fix.yaml:instructions`) —
already
shipped behaviour this unit only has to name, not invent (FR-004). The
question FR-004 must settle is narrower: once `wontfix` becomes a tracked,
terminal, machine-readable status that FR-010's round-cap and this
specification's success metric both read, is the reviewer-agent's acceptance
alone still sufficient to set it on a BLOCKER/MAJOR finding — the severity
class defined as "ships a wrong result to a user" — with no human owner ever
confirming that specific disposition? **Interim default (FR-004): yes,
unchanged from today's practice** — the reviewer-agent's acceptance in the
following round's output is sufficient, exactly as it is today; this unit
adds no new human checkpoint beyond the ones ENS-WORKFLOW-001 §5 already
requires at merge. A stricter answer (route BLOCKER/MAJOR `wontfix` through
issue #26's not-yet-built owner-state flow instead) is deferred to that
issue, per this specification's non-goals (§5). This is
OD-GSP-CONT-001-002, accepted by the owner on 2026-10-05.
