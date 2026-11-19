id: OD-GSP-FREEZE-001-008
title: Is a blocker conditioned on this document's own merge resolved?
status: proposed
decided_by: drafter (delegated, ENS-WORKFLOW-001 FR-020)
date: 2026-11-19
scope: ENS-GSP-FREEZE-001 §5.4 step 3, §5.5, FR-004
supersedes: none
enforced_by: tests/freeze, FR-004's twenty-one status-block fixtures
revisit_when: the owner rules that reaching Ready and merging are not
---
**revisit_when:** the owner rules that reaching Ready and merging are
not interchangeable for this purpose, or that a merge-conditioned
status line still needs a separate authorisation.

**The call taken: yes, resolved.** A blocker clause whose condition is
this document's own merge ("implementation may begin once this
specification merges") or its reaching Ready ("MAY begin once this
specification reaches Ready") is **resolved** by step 0 — the guard
only ever reads the document from `origin/<base>`, so its presence
there is the condition.

**Why "reaches Ready" is treated the same as "merges".** A document on
the base branch got there through a merge, and under constitution H-05
only the owner can have merged it. A merge therefore implies the spec
round completed, which is what "reaches Ready" names. The two
phrasings differ in strictness, and the stricter of them is satisfied.

**Why this is the load-bearing row.** Without it the guard refuses
seven of this corpus's eighteen agreed documents, including
`ENS-GSP-HARD-001`, which the problem statement names as one that
"was just built from via #162 -> #163" and which must keep passing.
The problem statement's own instruction — "must NOT break the current
corpus … most goose-config specifications are merged with a Status of
`Proposed — … implementation may begin once this specification
merges`" — is what this record implements.

**What it does not do.** It resolves nothing else. A blocker naming a
decision record is resolved only by that record reading `accepted`
(§5.4 step 3, row 2), and a blocker naming a section, an open-question
id or a person is `unresolvable` and refuses (row 3) — which is how
the storefront's `ENS-PDP-001` fails, and it is the conservative
direction ENS-WORKFLOW-001 §0.3 demands: "you do not pick a reading".

**What reversing it changes.** One row of FR-005's declared marker
table, the expected verdicts of seven fixtures in FR-004, and seven
rows of §5.5's first table.
