id: OD-GSP-SKEPTIC-001-015
title: What does gsp build do when it cannot find the spec's own PR?
status: proposed
decided_by: drafter (delegated, ENS-WORKFLOW-001 FR-020)
date: 2026-11-21
scope: ENS-GSP-SKEPTIC-001 §7, §5.3, FR-005, FR-018
supersedes: none
enforced_by: tests/skeptic, FR-018's note-and-continue case
revisit_when: a build is found proceeding past an unanswered verdict
---
**revisit_when:** a build is found proceeding past an unanswered
verdict because the lookup failed, rather than because no verdict was
owed.

**The call taken: note loudly, write one incident row, continue.**
`gsp build <spec>` resolves the specification's own PR in three steps —
`$GSP_SOURCE_SPEC_PR` (which `gsp build-pr` exports), then the receipts
ledger, then the `Merge pull request #<n>` subject of the merge commit
that last touched the document on the base branch — and refuses at exit
7 on an unanswered record. When all three steps fail it emits one loud
note and one `skeptic-unresolved-spec-pr` detail row and continues.

**Why not refuse.** `gsp build <spec>` is reachable with no provenance
at all: a document merged by hand, a document on a base this checkout
fetched without its PR history, a fresh clone. Refusing every such
build would stop all building over a provenance gap rather than over a
missing decision, and the gap is not the thing this unit exists to
catch.

**Why `gsp build-pr` never takes this path.** It is handed the
specification PR number as its argument, so step 1 always succeeds
there. The lenient path is `gsp build`'s alone, and `build-pr` is the
documented bridge for a merged specification update.

**Why it is still visible.** The note names the three steps that were
tried, and the incident row makes the skip countable in §9's first
measure — the parity between PRs driven to READY and PRs with a record.

**The same function, a second caller.** §5.3/FR-005 calls this unit's
`resolve_source_spec_pr` too, to find a code-mode PR's governing
specification for the Skeptic's own prompt. That caller never refuses
and writes no incident row on failure; it states "no governing
specification was found" as a fact in the prompt instead. The lenient
behaviour this record names is `build`'s alone.

**What reversing it changes.** One branch in `build`'s check: the
fall-through becomes a `die7` rather than a note, and FR-018's
note-and-continue case inverts.
