id: OD-GSP-METRICS-001-014
title: Lead time ships as three intervals; the four-way split is deferred
status: proposed
decided_by: drafter (delegated, ENS-WORKFLOW-001 FR-020)
date: 2026-12-17
scope: ENS-GSP-METRICS-001 §4, §5.4 family E; FR-032
supersedes: none
enforced_by: tests/metrics (family E holds exactly E1..E3, no fourth record)
revisit_when: a real review-loop regression needs the time-share broken …
---
**scope:** ENS-GSP-METRICS-001 §4 (non-goals), §5.4 family E; FR-032

**revisit_when:** a real review-loop regression needs the first
interval broken down by cause — the condition the Skeptic's own
alternative names

**Taken: the Skeptic's ask-mode point 1 (ask `5e3173148a4c`), SLIMMER.**
The 2026-12-16 brief asked for four figures: two headline intervals
(first-lane-to-READY, READY-to-merge), a spec/implementation-pair
interval, and a four-way time-share split of the first interval (model
calls, gate, parked at a limit, idle between lanes). The Skeptic's
point named the fourth as the one that "joins three other features'
own record formats on a wall-clock interval they were never designed
to share" — citing ENS-GSP-TELE-001 and ENS-GSP-QUOTA-001, whose own
per-attempt and per-park records this unit would otherwise have had to
reconcile into one wall-clock partition, duplicating classification
logic those documents already own.

Its alternative — ship the two headline intervals first, park the
split until a real regression needs explaining — is adopted. `E1` and
`E2` are those two intervals; `E3` is the pair interval the brief also
asked for and the point did not address, so it ships too (§5.4). No
fourth metric id is reserved for the split: a future amendment that
wants it opens its own FR under this same family, against whatever
regression motivated it, rather than against a number nobody needed
yet.

Reversing this record costs one new metric id and the arithmetic over
`fallback.log`'s class column, `incidents.log`'s park rows and the
ledger's own gate timing — a new FR, not an edit to this one.
