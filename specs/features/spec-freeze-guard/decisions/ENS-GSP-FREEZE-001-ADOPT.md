id: ENS-GSP-FREEZE-001-ADOPT
title: Does the owner adopt ENS-GSP-FREEZE-001 as drafted?
status: accepted
decided_by: owner (2026-11-19, in session)
date: 2026-11-19
scope: ENS-GSP-FREEZE-001 §0.4, and the whole document
supersedes: none
enforced_by: none
revisit_when: a future amendment changes what §5 specifies
---
**The question.** This document puts two hard stops into `bin/gsp`:
one refusing to drive an implementation PR whose own commits amend a
specification, one refusing to build against a specification that is
not agreed. Both halt an unattended lane. Adoption is the owner's.

**The answer.** Accepted (owner, 2026-11-19, in session), answering
round 1 F1 of PR #164. Adoption does not ratify the eight delegated
records, `-002` to `-008`: they stay `proposed`, at the defaults §5 is
drafted to. (`-001` was reversed in the same round and is `accepted`
separately — see its own record.)

**What it gates.** Implementation. This document's `Status:` line said
building the implementing PR MUST NOT begin until this record was
`accepted` — so a build against the drafted document would have been
refused by the very guard it specifies (§5.5 scored it that way in its
own table). Now that this record is `accepted`, the `Status:` line
reads `Accepted` and the same guard agrees the implementing PR may
begin. `OD-GSP-FREEZE-001-007` records why that gating wording was
chosen over the house default "implementation may begin once this
specification merges".

**What it does not gate.** Drafting, spec review and the merge of this
specification PR, which is the owner's act alone under constitution
H-05 whatever this record says.

**What accepting it costs.** Seven `bin/gsp` arms gain a refusal that
can stop an overnight lane at exit 6, and two of this repository's own
twenty governing specifications become unbuildable until their own
gates are discharged — `ENS-GSP-CHECK-001` and `ENS-GSP-OWNER-001`
(§5.5). Three of the eight most recent merged `feat/*` PRs here would
have been refused as drafted (§2.2). That is the intended effect, not
a side effect.

`enforced_by` is `none` because an adoption is not a testable
property of the tree; the `revisit_when` above is the whole trigger.
