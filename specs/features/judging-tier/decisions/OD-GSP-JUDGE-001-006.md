id: OD-GSP-JUDGE-001-006
title: Are the three chatgpt_codex cost tiers and multipliers right?
status: proposed
decided_by: owner
date: 2026-12-20
scope: ENS-GSP-JUDGE-001 §5.1, FR-001, FR-002
supersedes: none
enforced_by: FR-001's lint over the populated registry
revisit_when: the vendor publishes a plan weighting for these rungs
---
**enforced_by:** FR-001's lint rejects any of the three entries left
without a `cost_tier` or a `cost_multiplier`; it asserts nothing
about their magnitude, the same scope `OD-GSP-JUDGE-001-004` carries
for `claude-acp`.

**revisit_when:** a published plan weighting would replace a proposed
number with a citable one; until then the order is the whole content.

**The question.** §5.1 proposes `gpt-5.6-luna` `LOW`/`1.0`,
`gpt-5.6-terra` `MID`/`2.0` and `gpt-5.6-sol` `HIGH`/`10.0`.

**Why these and not others.** The registry carries no dollar signal
for them to be derived from either: all three entries price at `0`
under `cost_source: "subscription"`, `rate_known: true` — the same
zero-price shape as the three `claude-acp` entries
`OD-GSP-JUDGE-001-004` already answers (§2.3, §2.4). The three
numbers mirror `OD-GSP-JUDGE-001-004`'s own LOW/MID/HIGH values, and
the order matches the registry's own `tier` field for these three —
`ECONOMY`, `STANDARD`, `FRONTIER` — so no new ordering judgement is
made, only a restatement in the cost-tier vocabulary.

**What rests on them.** Nothing a role of this document reads: no
recipe names a `chatgpt_codex` ladder, and FR-004 never expands one.
The sole consumer is FR-001's lint, which requires every registry
entry to carry both fields, these three included.

**What a different answer costs.** Three numbers in
`libexec/models.json` and nothing else. No `ladder_for` rung changes,
because none is expressed in terms of these three today.
