id: OD-GSP-README-001-006
title: The freshness check lives in tests/run and shares one command set
status: accepted
decided_by: owner (by merge of PR #284)
date: 2026-12-17
scope: ENS-GSP-README-001 §5.7, FR-014 and FR-015; tests/skill's §4 block
supersedes: none
enforced_by: FR-015, which asserts the extraction appears once under tests/
revisit_when: a third surface needs the command-name set and wants its own copy
---
**The call taken (delegated; accepted on merge, H-07).** Kept at the
drafter's value, under the owner's 2026-12-17 delegation and
confirmed by the owner's merge of this PR, #284.

**The call.** The brief asks for "a small check" of three properties.
It goes into `tests/run`, beside the case whose header comment
already claims this property, and the command-name set it needs is
lifted into one function there that `tests/skill`'s §4 block then
calls instead of building its own.

**Why not a new suite.** The root `README.md` belongs to no feature
suite, and a new file would have to re-derive the command-name set
from `bin/gsp help` under `env -i` with a fixture `HOME` — a second
implementation of a rule `tests/skill` already implements once.

**Why not re-aim the existing assertion instead.** The Skeptic's ask
(`83cfca31a285`, point 1) proposed exactly that, on the strength of
the brief's own bullet. There is nothing to re-aim:
`tests/run:821-824` greps `bin/gsp`'s own usage text for ten literal
strings and never opens `README.md` (§2.1). The point's intent — one
checker, not two — is taken by sharing the extraction.

**What the shared set excludes.** `gsp specnew` and `gsp feature`,
which `bin/gsp` dispatches but prints no command row for. The entry
page names neither (§5.7); if a later page must, the fix is a help
row, not a second set.
