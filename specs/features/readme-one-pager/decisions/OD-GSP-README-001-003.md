id: OD-GSP-README-001-003
title: The reference does not join sync-goose-config's copied set
status: accepted
decided_by: owner (by merge of PR #284)
date: 2026-12-17
scope: ENS-GSP-README-001 §4 and §5.6; sync-goose-config's five copied paths
supersedes: none
enforced_by: tests/install FR-009's both-directions assertion
revisit_when: an operator needs the manual on a machine with no checkout
---
**The call taken (delegated; accepted on merge, H-07).** Kept at the
drafter's value, under the owner's 2026-12-17 delegation and
confirmed by the owner's merge of this PR, #284.

**The call.** `sync-goose-config` copies five top-level paths in both
directions, `README.md` among them, and ENS-GSP-INSTALL-001 FR-009
requires the two sets to stay identical. The reference is not added
to that set.

**Why.** The installed copy exists for a machine that has `gsp` but
no repository beside it. A 131 KB manual serves that machine no
better than the link the entry page carries, and adding it is a
two-direction change to a script this unit otherwise does not touch
(§4, no behaviour change).

**What happens to the installed copy.** It becomes the entry page, on
the next `sync-goose-config --install`, because the path it is keyed
on is unchanged. That is the better of the two files to install, and
§5.6 is where that is argued.

**Reversing it.** One line in `sync-goose-config`'s
`goose_config_paths` and one in the export direction's case, plus
FR-009's fixture gaining a sixth path. No requirement here blocks it.
