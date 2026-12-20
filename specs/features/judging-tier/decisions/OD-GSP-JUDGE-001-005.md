id: OD-GSP-JUDGE-001-005
title: Does claude-acp serve a rung below claude-sonnet-5?
status: proposed
decided_by: owner
date: 2026-12-17
scope: ENS-GSP-JUDGE-001 §2.3, §5.1, §5.2, FR-004
supersedes: none
enforced_by: FR-001's lint, which rejects an unregistered cost tier
revisit_when: gsp probe reports a claude-acp model the registry lacks
---
**enforced_by:** a new rung cannot be reached until it has a registry
entry, and FR-001's lint is what refuses an incomplete one.

**revisit_when:** `gsp probe` naming a `claude-acp` model with no
`libexec/models.json` entry — the signal that the plan serves
something the registry has not heard of.

**The question.** The owner asked for "the smallest Claude model of
the existing subscription". The registry holds three `claude-acp`
entries and the smallest is `claude-sonnet-5`
(`libexec/models.json:52-60`), which is what §5.2 makes rung 1. If
the plan also serves a smaller rung, `LOW` is one tier too high and
the judging ladder is one rung short at the bottom.

**What is known.** `README.md:168-171` records both
`claude-sonnet-5` and `claude-sonnet-5[1m]` resolving against the
live provider on 2026-08-31. Nothing in this repository names a
smaller `claude-acp` model, and `claude-sonnet-5` itself has zero
rows in either repository's run ledger (§2.3) — it is registered and
has never been called from this stack.

**Why it is not answered here.** Probing a live provider is a
command, not a document. `gsp probe` answers it in one run, and the
implementing PR is where that run belongs.

**What a `yes` costs.** One registry entry at `LOW`/`1.0`, the
existing `claude-sonnet-5` re-based to `MID`, and
`claude-sonnet-5[1m]` to `HIGH` — at which point FR-005 would stop
the judging ladder from reaching it, which is the correct outcome
and needs no requirement change.
