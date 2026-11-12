id: ENS-GSP-INDEP-001-ADOPT
title: Does the owner adopt ENS-GSP-INDEP-001 as drafted?
status: accepted
decided_by: owner (2026-11-10, in session)
date: 2026-11-10
scope: ENS-GSP-INDEP-001 (the whole document)
supersedes: none
enforced_by: tests/independence (the ten cases of §7 item 1)
revisit_when: the balanced-pair parity drift FR-019 accepts is observed …
---
**Owner decision, 2026-11-10: accepted as proposed** (the owner, in
session, ratifying the overnight run's decisions log). This status
supersedes the drafting text below: where it calls this record
`proposed`, a delegated call or awaiting the owner, it records how the
record was drafted, not its standing now.

**revisit_when:** the balanced-pair parity drift FR-019 accepts is
observed to matter — a reviewer-usage report that misleads because
filtered seats were counted — or a third vendor goes live and makes the
same-vendor tail of FR-010 unreachable in practice

**Proposed.** The owner asked for the unit on 2026-11-09, naming the
no-op check in `goose_run`, the two live paths that break independence
(the default `specnew` chain and the fallback ladder) and the technique
borrowed from `google/elephant-goldfish-model`. What is put for
adoption is the shape, not just the goal:

- the check runs **in code at rung selection**, not as a configuration
  convention, so neither a caller pin nor a fallback can collapse it;
- the granularity is the **weight vendor** (OD-GSP-INDEP-001-001), with
  an unregistered model failing closed to itself;
- a round with nothing independent left **refuses loudly**
  (FR-011) rather than running and being counted;
- a round with no known author **runs and is labelled** `unverified`
  (FR-015), because every human PR is one;
- there is **no env override** (OD-GSP-INDEP-001-003, FR-016).

What this adoption costs, stated plainly. Rounds that run today will
refuse tomorrow: on the default `specnew` path with only Codex and
Claude live, a Terra-drafted document's `spec-verify` and `spec-review`
both lose their leader and land on Claude, and if Claude is also spent
the round does not run at all. That is the behaviour `README.md:413`
already asks for — "skip the round rather than let one model review its
own branch" — made real, and it will be felt as lost throughput before
it is felt as correctness.

The two questions the owner must still settle are recorded separately
and `proposed`: OD-GSP-INDEP-001-006 (does the author ledger get swept)
and -007 (does `unverified` ever become a halt). This adoption does not
pre-empt either; §4 is drafted so that nothing waits on them.

Three delegated calls restate the owner's own 2026-11-09 wording
(-001, -002, -003) and two are this document's reading of it where the
code did not admit the wording as written (-004, -005). Each names what
changes if the answer changes.

No gate attaches beyond the acceptance it grants: building the
implementing PR may begin, and §7 and H-05 govern the rest.
