id: ENS-GSP-COCKPIT-001-ADOPT
title: Does the owner adopt ENS-GSP-COCKPIT-001 as drafted?
status: proposed
decided_by: owner
date: 2026-12-02
scope: ENS-GSP-COCKPIT-001 §0.4, and the whole document
supersedes: none
enforced_by: none
revisit_when: the three delivery PRs are open and the owner has read the
---
**revisit_when:** the three delivery PRs of §11 are open and the owner
has read the cockpit against a live lanes root.

**The question.** This document adds a new command surface, one Python
module, a new file inside every lane's run directory, and one action
that starts a process. Adoption is the owner's.

**What is already decided, and is not this.** The owner stated the
direction, the technology, the read-model-with-two-faces shape, the
command names, the no-network rule, the integration branch and the
design baseline in the 2026-12-02 problem statement. Those are
`OD-GSP-COCKPIT-001-001` to `-007`, `accepted`, and §5 to §7 are
written to them. This record is about the document as a whole.

**What accepting it costs.** One new `libexec/` helper and one new
manifest row, so `sync-goose-config --install` copies one more file. One
more file per lane run directory, mode 600, carrying the lane's `GSP_*`
environment. One new append-only log under `$GSP_CACHE`. One behaviour
change in `skills/gsp-operator/scripts/launch`, which needs
ENS-GSP-SKILL-001 FR-014 amended first (FR-040).

**What accepting it does not do.** It does not ratify the seven
delegated records `-008` to `-014`, which stay `proposed` calls at the
defaults §5 to §7 are drafted to (ENS-WORKFLOW-001 FR-020) and gate
nothing. It does not answer the five open questions in
`OD-GSP-COCKPIT-001-015`. It does not gate this document's own merge,
and it does not gate the implementing PRs: the `Status:` block states
what MAY begin without it.

`enforced_by` is `none` because an adoption is not a testable property
of the tree; the `revisit_when` above is the whole trigger.
