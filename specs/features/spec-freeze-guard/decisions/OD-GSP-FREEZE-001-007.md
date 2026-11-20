id: OD-GSP-FREEZE-001-007
title: Does this document's Status gate on its ADOPT record or on merge?
status: proposed
decided_by: drafter (delegated, ENS-WORKFLOW-001 FR-020)
date: 2026-11-19
scope: ENS-GSP-FREEZE-001 Status line, §0.4, §5.5
supersedes: none
enforced_by: tests/freeze, FR-015's corpus regression case
revisit_when: the owner directs the house default wording, which is a
---
**revisit_when:** the owner directs the house default wording, which
is a one-line change to this document's `Status:` line and one row of
§5.5's first table.

**The call taken: on the ADOPT record.** This document's `Status:`
line reads "`Proposed` — `ENS-GSP-FREEZE-001-ADOPT` is `proposed`, so
building the implementing PR MUST NOT begin until the owner accepts
that record", which makes this document score `not-agreed / blocked`
under its own §5.4 until the owner acts.

**The alternative not taken.** The house default in this corpus is
"implementation may begin once this specification merges", carried by
`ENS-GSP-HARD-001`, `ENS-GSP-GATES-001` and `ENS-GSP-LADR-001`. Under
§5.4 step 3 that is resolved by the merge, so taking it would make
this document buildable the moment it merged.

**Why the conservative wording.** This unit puts two hard stops into
seven arms of `bin/gsp`, each able to halt an unattended lane, and it
makes two of this repository's own specifications unbuildable (§5.5).
`ENS-GSP-CHECK-001` is the standing precedent for exactly this
wording, and it is the document in this corpus whose scope is closest
to this one — a change to how recipes and `gsp` divide deterministic
work from model judgement.

**The symmetry is deliberate.** A guard that refuses builds against
unadopted specifications, shipped under a status line that authorises
its own build on merge alone, would be arguing against itself in its
own header. §5.5 therefore lists this document as the third refusal in
its own table rather than quietly omitting it.

**What reversing it changes.** This document's `Status:` line and one
row of §5.5. No requirement, no test fixture other than FR-015's
expected verdict for this id, and no code.
