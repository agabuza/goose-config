id: OD-GSP-COCKPIT-001-006
title: Which branch does every PR of this work target?
status: accepted
decided_by: owner (2026-12-02, in session)
date: 2026-12-02
scope: ENS-GSP-COCKPIT-001 §11, FR-042
supersedes: none
enforced_by: FR-042; each PR's base is read from the PR itself
revisit_when: the owner merges feat/gsp-cockpit into main
---
**revisit_when:** the owner merges `feat/gsp-cockpit` into `main`, after
which there is no integration branch left to target.

**The call, the owner's own.** In the owner's words: "use a feature
branch for this work instead of main as a target". Every PR of this
work targets `feat/gsp-cockpit`, never `main`.

**What that fixes in mechanism.** The three delivery PRs of §11 stack
on one branch, so the owner reads and merges a working cockpit once
rather than merging a partial read model into `main`. Nothing here
changes H-05: only the owner merges, on either branch.
