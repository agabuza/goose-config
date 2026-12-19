id: OD-GSP-README-001-004
title: The nine path amendments are edited into the nine documents
status: accepted
decided_by: owner (by merge of PR #284)
date: 2026-12-17
scope: ENS-GSP-README-001 §5.3, FR-011 and FR-012; §9's second PR
supersedes: none
enforced_by: gsp asbuilt, which reports a citation whose path is gone
revisit_when: a later unit moves a second cited file and the cost repeats
---
**The call taken (delegated; accepted on merge, H-07).** Kept at the
drafter's value — the nine documents are edited, not tabled — under
the owner's 2026-12-17 delegation and confirmed by the owner's merge
of this PR, #284.

**The call.** The brief says to re-point every requirement that
asserts root-README content "changing only the path". That is done by
editing the nine documents, not by tabling the nine amendments once
in this document and leaving their own text as it was.

**The case against, which is real.** ENS-GSP-PROSE-001's prose rule
says each fact lives in one place, and ENS-GSP-PROSE-001 FR-010 is
itself an amendment-by-reference to another document's acceptance
text, so the pattern exists in the house.

**Why the edits win anyway.** A citation is read by `gsp asbuilt`,
which selects documents whose cited code moved. Nine documents citing
a path that no longer resolves is nine drift rows on every sweep for
as long as the table stands, and the sweep cannot know a table
elsewhere answers them. The path is also not a fact this document
owns more naturally than they do: it is their own evidence.

**What it costs.** One specification PR of its own (§9 step 2), nine
version bumps and nine change files, and an ordering obligation:
that PR merges before the implementation PR, or nine agreed
documents name a file the tree no longer has (FR-016).

**Reversing it.** The owner may take the table instead, in which case
§5.3's list becomes the amendment and §9 drops to two PRs.
