id: OD-GSP-OBS-001-001
title: Is the observer a new document or a COCKPIT-001 amendment?
status: proposed
decided_by: drafter (delegated, ENS-WORKFLOW-001 FR-020)
date: 2026-12-17
scope: ENS-GSP-OBS-001 §0.2, §0.3, §6
supersedes: none
enforced_by: ENS-GSP-OBS-001 FR-011
revisit_when: PR #257 merges and the cockpit stack is quiet
---
**The call taken.** A new document, ENS-GSP-OBS-001, reusing
ENS-GSP-COCKPIT-001's lifecycle words and evidence grades rather than
amending it.

**Why.** The brief asks for the slimmer of the two, and the amendment
is not slimmer. Three settled things there would have to move: the
refresh path may make no network call and no write
(ENS-GSP-COCKPIT-001 §5.9, `OD-GSP-COCKPIT-001-005`); `sync` requires
a confirmation naming the repo before its one `gh` call (§7.4 there);
and that document's unit is a lane, never a PR (§2.5 there, which
ENS-GSP-OWNER-001 §0.3 already relies on). This unit is an unattended,
network-touching write at a fixed instant, which is none of those.

**The mechanical half.** `GSP_COCKPIT_SPECIFICATION.md` is at v1.2.0
on `main` and v1.4.1 on the open PR #257, a difference of some 700
lines in the one file. An amendment branched off `main` would conflict
with that PR wholesale, so it would cost more than a new document, not
less.

**What the owner may take instead.** Folding this unit into
ENS-GSP-COCKPIT-001 once #257 has merged and the stack is quiet. The
reuse is written so that costs a move, not a rewrite: no vocabulary,
grade or table here is this document's own invention.
