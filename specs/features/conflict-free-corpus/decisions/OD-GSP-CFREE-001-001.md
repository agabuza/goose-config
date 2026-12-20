id: OD-GSP-CFREE-001-001
title: The owner's stated direction for a conflict-free corpus
status: accepted
decided_by: owner
date: 2026-12-20
scope: ENS-GSP-CFREE-001 §1, §4, §5.1 to §5.6, FR-001 to FR-021
supersedes: none
enforced_by: ENS-GSP-CFREE-001 FR-001, FR-007, FR-011, FR-015, FR-021
revisit_when: never - this is a record of what the owner said
---
**The instruction, verbatim** (2026-12-20): "start the proposed fix to
remove the unnecessary structure overhead which is leading to numerous
conflicts blocking independant PRs, use gsp flow to implement this
chanage".

**What the brief then fixed, and this document is written to.**

- Generated state is not a tracked source of conflict. "Preferred:
  `specs/state/` is no longer committed; it is produced on demand". If
  something must stay committed, it is made conflict-free by
  construction, "not by procedure". FR-001 to FR-004.
- A verdict survives a no-change refresh, where the PR's own change is
  "its diff against the merge base, generated files excluded", and the
  carry is "recorded with both heads"; "anything else still needs a
  round". FR-007 to FR-010.
- Code citations are stable anchors, "a function or section name
  (`bin/gsp:run_gates`), not a line number", with a resolution check
  and a migration that "replaces the planned line-number sweep".
  FR-011 to FR-014.
- Shared lists are "generated from one file per entry, or removed
  where the directory already is the list". FR-015 to FR-017.
- Cause 5 is checked and either relaxed or refused with a reason.
  FR-018, FR-019, and §2.6 for the reason the brief's own hypothesis
  did not hold.
- No loss of information the owner reads today, including on GitHub;
  the freeze guard, `gsp index check` and the Skeptic keep working;
  migration is one PR pair; the metric is the number of files two
  independent spec PRs both modify, target zero. §5.2, FR-020, FR-021.
- Out of scope: what a specification must contain, the review recipes'
  content, issues #294 to #298. §4.

**Why `accepted` rather than `proposed`.** It records words the owner
has already written. A delegated reading of them is a separate record.
