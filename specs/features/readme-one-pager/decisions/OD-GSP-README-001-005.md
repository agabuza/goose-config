id: OD-GSP-README-001-005
title: ENS-GSP-INSTALL-001's two README legs stay on the entry page
status: accepted
decided_by: owner (by merge of PR #284)
date: 2026-12-17
scope: ENS-GSP-README-001 §5.6 and FR-009; ENS-GSP-INSTALL-001 FR-008, FR-009
supersedes: none
enforced_by: tests/install's merge-step proximity case and FR-009's fixture
revisit_when: the install step moves off the entry page for any other reason
---
**The call taken (delegated; accepted on merge, H-07).** Kept at the
drafter's value, under the owner's 2026-12-17 delegation and
confirmed by the owner's merge of this PR, #284.

**The call.** Two legs of ENS-GSP-INSTALL-001 name the root file and
neither follows the manual. `tests/install:519-529` requires
`sync-goose-config --install` within five lines of a word matching
`merg`, in `README.md` as well as `INSTALL.md`; it is the one of the
twenty-five that stays (§3). FR-009's sync list is the second leg:
`sync-goose-config:36` lists `README.md` among the copied paths, and
`tests/install:179-208` fixtures it at a path of its own, outside the
twenty-five. Both keep naming the root file.

**Why.** FR-008 exists so that the operator who has just merged a
goose-config PR reads the post-merge install step where they are
already looking. After this unit, where they are looking is the entry
page's sixth section, which carries `sync-goose-config --install`
anyway (FR-007). Moving the assertion to the reference would park the
sentence 2,000 lines into a file that reader is not in.

**What this obliges the page to do.** The sixth section has to put
`sync-goose-config --install` within five lines of the word "merge",
or `tests/install` reds. That is a shape constraint on the page, and
FR-007's acceptance is where it is checked.

**What is not decided here.** Whether the reference also carries an
install paragraph. It does, because it moves unchanged, and nothing
asserts that copy.
