id: OD-GSP-FREEZE-001-003
title: Does this unit create an as-built notes area under specs/?
status: proposed
decided_by: drafter (delegated, ENS-WORKFLOW-001 FR-020)
date: 2026-11-19
scope: ENS-GSP-FREEZE-001 §0.3, §5.2
supersedes: none
enforced_by: none
revisit_when: the owner directs an as-built notes area, or
---
**revisit_when:** the owner directs an as-built notes area under
`specs/`, or ENS-GSP-ASBUILT-001 is amended to write one.

**The call taken: no.** The problem statement left this conditional —
the specification must name the allowed exceptions precisely,
"generated state, as-built notes **if** ENS-GSP-ASBUILT-001 defines
such an area". It does not define one.

**The evidence.** ENS-GSP-ASBUILT-001 §0.1 is titled "This unit
reports; it never edits, opens or posts" and states the sweep "does
not edit a specification, does not commit, does not open or push a PR,
does not post a comment, and writes nothing outside `$GSP_CACHE`".
FR-009 repeats it as a requirement over the whole sweep, with an
acceptance case that compares the fixture `specs/` tree byte for byte
before and after a run. The report lands at
`$GSP_CACHE/asbuilt/<YYYY-MM-DD>.md`, outside any repository.

**So the allowed as-built area is empty by construction**, and
ENS-GSP-FREEZE-001 does not invent one. ASBUILT §0.1 already names the
two routes a drifted claim takes — ENS-WORKFLOW-001 §4.3 where the
code disagrees with a document that needs no amendment, or a
`gsp specpr` amendment where the document's claim is the stale side —
and §5.3's refusal message prints exactly those two and no third.

**Why not create one anyway.** It would be a new corpus surface in
both repositories, and in `agabuza/ensans-storefront` that is an
ENS-WORKFLOW-001-visible change, which constitution H-06 puts out of
scope for a specification in this repository.

**What reversing it changes.** One row of
`OD-GSP-FREEZE-001-002`'s allowed-area table, plus whatever amendment
to ENS-GSP-ASBUILT-001 defines the area. `enforced_by` is `none`
because the call is to add nothing.
