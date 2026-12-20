id: OD-GSP-JUDGE-001-003
title: Is 236 judging calls a week acceptable subscription spend?
status: proposed
decided_by: owner
date: 2026-12-17
scope: ENS-GSP-JUDGE-001 §2.5, §5.3, FR-007
supersedes: none
enforced_by: none
revisit_when: a lane parks on Claude quota in a week the judging set ran
---
**The question.** The eight recipes of §5.3 ran 909 times across both
repositories in the 27 days to 2026-12-17 — 236 a week. Every one of
those calls was free. On the cheapest Claude rung they are not. Is
that spend acceptable?

**The figure, broken down.** `retro` 773, `testdigest` 55, `specscan`
39, `wfcheck` 23, `ready` 19; `crosscheck`, `validate` and `repl`
none. 200 of the 236 are the retrospective, and the retrospective
fires only where `GSP_RETRO=1`, which is the storefront profile and
not goose-config. **At the ENS-GSP-HARD-001 FR-021 default of `0`
the figure is 36 calls a week.**

**What it is measured against.** 923 `claude-acp` calls were made in
the 21 days to 2026-12-17 (§2.4), so 236 a week is roughly a 54%
increase in Claude calls on this host — on the cheapest rung, under
the §5.4 input budget, and with no frontier escalation (FR-005).

**What a `no` would mean.** Not a return to the local rung: §2.1
shows that rung produced nothing in 773 attempts. A `no` narrows
§5.3's set — `retro` alone is 200 of the 236, so excluding it leaves
36 a week and keeps `ready` and the six other helpers on Claude.

`enforced_by` is `none`: a spend ceiling is not a property of the
tree. `gsp quota` and `gsp usage` are where the answer shows up.
