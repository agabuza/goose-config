id: OD-GSP-QUOTA-001-004
title: What until does a hard verdict with no stated reset write?
status: accepted
decided_by: owner
date: 2026-10-21
scope: ENS-GSP-QUOTA-001 FR-011
supersedes: none
enforced_by: tests/quota (FR-011 no-reset case)
revisit_when: a platform starts answering hard with no reset field
---
**Accepted by the owner on 2026-10-21** at the default recorded below.

**Proposed: fall back to the circuit's existing cooldown ladder.** When
a platform's answer is `hard` (OD-GSP-QUOTA-001-001) but states no
usable reset — the field is absent or null, or the parser refuses it as
past or more than 366 days out — the record is written with no reset
text, so `libexec/gsp-circuit` writes `source: "cooldown"` and escalates
15 m / 1 h / 4 h on consecutive refusals, exactly as it does for a
refusal whose words it could not parse.

This is a drafting call, not an owner instruction, and it is recorded
because the problem statement does not cover the case: it says the
record's `until` is "the platform's reset time (source "reset", so it
never escalates)", which presumes a reset is always stated. Both
response shapes carry per-window reset fields, and both are undocumented
and may be null (§2). A `soft` verdict never reaches this record: it
writes no circuit entry at all (FR-011).

The alternatives were to invent a deadline (a fixed 15 minutes written
as `source: "reset"`, which would park the rung on a promise no platform
made, and which the circuit's own parser refuses to do for exactly that
reason) or to treat a reset-less hard verdict as `unknown` and run
(which spends the call the platform has already said it will refuse).
The cooldown is the honest answer: it is a guess, it is labelled a
guess, and it escalates only while the rung keeps refusing.

What the owner is being asked to confirm is that an escalating cooldown
is acceptable in this one case, against the problem statement's "so it
never escalates". Changing it is one branch in the record call.
