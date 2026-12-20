id: OD-GSP-SKEPTIC-001-018
title: Which arms run the Skeptic automatically?
status: proposed
decided_by: drafter (delegated, ENS-WORKFLOW-001 FR-020)
date: 2026-11-21
scope: ENS-GSP-SKEPTIC-001 §2.5, §3.3, §5.9, FR-022
supersedes: none
enforced_by: tests/skeptic, FR-022's seven-arm case and its eighth case
revisit_when: the owner restricts the lane to the six arms the problem
---
**revisit_when:** the owner restricts the lane to the six arms the
problem statement names, leaving `specnew` and `feature` unguarded.

**The call taken: seven arms, not six.** The problem statement names
`define`, `specpr`, `specloop`, `build`, `build-pr` and `loop`. The
seven are `define`, `specloop`, `specnew`, `build`, `build-pr`, `loop`
and `feature`.

**Two additions.** `specnew` (`bin/gsp:retro_report`) and `feature`
(`bin/gsp:do_retro`) each reach a READY verdict on a PR through the
same `goose_run` calls a named arm makes, and each then hands the PR to
the owner. Guarding only the named six would leave the gate open for
whoever types the other two. The reasoning is `OD-GSP-FREEZE-001-004`'s
and is reused rather than re-argued.

**One subtraction, and why it is not a gap.** `gsp specpr` is named in
the problem statement but reaches no READY verdict: it amends the
document, opens the PR and stops (`bin/gsp:review_clone_sync`), handing off to
`gsp specreview`. `gsp impl` is its implementation-side twin
(`bin/gsp:retro_report`). Neither is a call site, because the lane runs when a
loop *reaches READY*. The specpr route is covered where it actually
ends: in `gsp specreview`'s own loop (`specloop`), and in the stops in
`gsp ready`, `gsp build` and `gsp build-pr` that a hand-driven operator
meets anyway (§3.3).

**What the arms do with an unanswered verdict.** Exit 7, printing the
verdict, the points, the two outcomes and the `gsp decide` command —
and **not** clearing the READY acknowledgement, because review did
reach READY and clearing it would make the next invocation pay for a
re-review of a tree that already passed.

**What reversing it changes.** Two call sites in `bin/gsp` and two rows
of FR-022's acceptance case.
