id: OD-GSP-SKEPTIC-001-013
title: Which exit code means "a Skeptic decision is missing"?
status: proposed
decided_by: drafter (delegated, ENS-WORKFLOW-001 FR-020)
date: 2026-11-21
scope: ENS-GSP-SKEPTIC-001 §3.2, FR-017, FR-018, FR-022
supersedes: none
enforced_by: tests/skeptic, the exit-7 cases of FR-017, FR-018, FR-022
revisit_when: ENS-GSP-FREEZE-001 is implemented and takes a code other
---
**revisit_when:** ENS-GSP-FREEZE-001 is implemented and takes a code
other than 6, which would free 6 and leave 7 oddly placed.

**The call taken: 7, with 6 reserved.** `bin/gsp` uses 1 (`die`), 2 (a
lane halt), 3 (a DECIDE escalation), 4 (the round cap) and 5 (`die5`, a
counted failure). ENS-GSP-FREEZE-001 §1 claims 6 for both of its
guards and is `Accepted` but not yet implemented — there is no
`libexec/gsp-freeze` and no `tests/freeze` in the tree at this
document's date. So this unit takes 7 and does not touch 6.

**Why a code of its own rather than reusing 2 or 5.** An exit-7 refusal
is not a failure: nothing broke, and re-running will not help. It means
"a human has to answer something". An operator script, or the operator
skill, has to be able to tell that apart from a lane that died — which
is the same reason 3 and 4 exist.

**Why `die5` is still used for the run's own failures.** A Skeptic that
cannot produce a verdict (FR-021) *is* a counted failure, so it takes
5, exactly as `ready)`'s invalid-verdict path already does
(`bin/gsp:7896`). Exit 7 is only ever the *stop*, never the failure.

**What reversing it changes.** One constant and the exit assertions of
three acceptance cases.
