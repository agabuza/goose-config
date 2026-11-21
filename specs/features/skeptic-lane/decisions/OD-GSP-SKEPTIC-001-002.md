id: OD-GSP-SKEPTIC-001-002
title: Which PRs get the Skeptic step?
status: accepted
decided_by: owner (2026-11-20, issue #171 and the problem statement)
date: 2026-11-20
scope: ENS-GSP-SKEPTIC-001 §4, §5.9, FR-022
supersedes: none
enforced_by: tests/skeptic, FR-022's seven-arm case
revisit_when: the per-PR cost is measured and the owner asks for a
---
**revisit_when:** the per-PR cost is measured over a real window
(§9) and the owner asks for a threshold after all.

**The call, the owner's own.** Every one. In the owner's words: "EVERY
PR gsp drives gets the step: specification PRs and implementation PRs,
small ones and bug fixes included. No size threshold skips it."

**What that fixes in mechanism.** The lane is wired into all seven arms
that take a PR to READY (FR-022), and there is no per-PR,
per-repository or per-label exemption (FR-032). The only skip is the
`GSP_SKEPTIC=off` seam, which is visible in `incidents.log` on every
use (`OD-GSP-SKEPTIC-001-012`).

**Why a threshold would have been the wrong economy.** A small PR is
exactly where a slimmer alternative is most likely to exist and
cheapest to take, and any numeric threshold is a number a hurried
change can fall under. The cost is instead bounded by frequency rather
than by size: once per READY head, at most three runs per PR
(`OD-GSP-SKEPTIC-001-008`), and free on a re-run or a rebase (§5.8).

**Not reopened here.** §5 is written to this record. The threshold
alternative is listed in §6 as *Rejected by owner*.
