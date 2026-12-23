id: OD-GSP-JUDGE-001-004
title: Are the three claude-acp cost multipliers right?
status: proposed
decided_by: owner
date: 2026-12-17
scope: ENS-GSP-JUDGE-001 §5.1, FR-002, FR-003
supersedes: none
enforced_by: FR-003's ordering lint over the populated registry
revisit_when: the vendor publishes a plan weighting for these rungs
---
**enforced_by:** FR-003 asserts the order these three numbers induce,
within `claude-acp`, and nothing about their magnitude.

**revisit_when:** a published plan weighting would replace a proposed
number with a citable one; until then the order is the whole content.

**The question.** §5.1 proposes `claude-sonnet-5` `LOW`/`1.0`,
`claude-sonnet-5[1m]` `MID`/`2.0` and `claude-opus-5[1m]`
`HIGH`/`10.0`.

**Why these and not others.** The registry carries no dollar signal
for them to be derived from: all three entries price at `0` under
`cost_source: "subscription"` (§2.3), which is the Skeptic's own ask
point. The `[1m]` step is a window premium on the same weights, not a
capability step, so it is the smaller of the two; Opus is the
frontier rung §5.2 forbids a judging ladder from reaching, so it
sits furthest away. The numbers are ordinal.

**What rests on them.** Only the order in which `claude-acp:LOW`
expands (FR-004) and FR-003's lint. No cost arithmetic reads a
multiplier; `gsp usage` does not consult it at all (§4).

**What a different answer costs.** Three numbers in
`libexec/models.json` and nothing else, as long as the order within
`claude-acp` is preserved. Reordering the two Sonnet entries would
also reverse `ladder_for`'s two judging rungs, which is the one
consequence worth stating.
