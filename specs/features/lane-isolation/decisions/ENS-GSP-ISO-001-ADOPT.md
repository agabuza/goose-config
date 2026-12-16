id: ENS-GSP-ISO-001-ADOPT
title: Does the owner adopt ENS-GSP-ISO-001 as drafted?
status: proposed
decided_by: owner
date: 2026-12-17
scope: ENS-GSP-ISO-001 §0.4, and the whole document
supersedes: none
enforced_by: none
revisit_when: the owner has read the document against the §2 measurements
---
**The question.** This document changes what every `claude-acp` lane can
read and write on the owner's own machine. Adoption is theirs, and the
`Status:` block makes implementation wait for it.

**What is already decided, and is not this.** The owner stated the two
phases, the deferral of scoped tokens, the one opt-out variable and the
refusal-rather-than-run rule in the 2026-12-16 brief. Those are
`OD-GSP-ISO-001-001` to `-004`, `accepted`. This record is the document
as a whole.

**What accepting it costs.** One environment export and one wrapper in
`goose_run`, one gsp-written directory per run under `$GSP_CACHE`, one
`GSP_*` name, one `sandbox` incident kind, and — for FR-009 — one new
host package the owner must choose (§0.4).

`enforced_by` is `none` because an adoption is not a testable property
of the tree; the `revisit_when` above is the whole trigger.
