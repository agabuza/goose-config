id: OD-GSP-JUDGE-001-002
title: Two new registry fields in a new document, and which recipes are judges
status: accepted
decided_by: owner (by merge of PR #278)
date: 2026-12-17
scope: ENS-GSP-JUDGE-001 §0.3, §5.1, §5.3, FR-001, FR-007, FR-008
supersedes: none
enforced_by: tests for FR-001 and FR-007, and the FR-008 ladder walk
revisit_when: a third document needs a field on a registry entry
---
**enforced_by:** FR-001's lint cases over the widened field set,
FR-007's assertion that the five excluded local recipes keep their
pin byte-identically, and FR-008's extension of the
ENS-GSP-TELE-001 FR-003 ladder walk.

**revisit_when:** a third document adding a registry field, at which
point the schema is spread across three owners and FR-001's list
should be consolidated instead.

**Three delegated calls, accepted on merge of PR #278 (H-07).** Clause
3 narrows `OD-GSP-JUDGE-001-001` clause 5 ("the cheapest tier...
never a reviewer, fixer or Skeptic") from every cheapest-tier rung to
naming a cost ladder; the owner's acceptance of this record on merge
ratifies that narrowing the same way `OD-GSP-COCKPIT-001-016` ratifies
its own delegated call.

1. **A new document, not an amendment of ENS-GSP-TELE-001.** The
   owner offered either. TELE-001 is 1,015 lines in the pre-skeleton
   format; its FR-001 says a registry entry carries a list, not that
   the list is closed, so adding two fields contradicts nothing it
   states. The field list stays in FR-001 and this document defines
   only what the two fields mean (§0.3). Two code sites close the set
   and widen with it: `libexec/gsp-models` and the unknown-key
   check at `libexec/gsp-models`.

2. **The judging and summarising set is eight recipes.** The owner
   named `ready` and `retro` and "the other judging or summarising
   helpers". Thirteen recipes pin the local rung. Eight judge or
   summarise and move: `ready`, `retro`, `testdigest`, `specscan`,
   `wfcheck`, `crosscheck`, `validate`, `repl`. Five do not and stay:
   `prbody` (the storefront's own recipe, H-06 and
   ENS-GSP-PROSE-001 FR-010), `route` and `intake` (routing and
   triage), `comms` (drafting) and `ghwork` (it calls `gh`).

3. **The cheapest-tier ban is on the cost ladder, not on every
   provider's cheapest rung.** The owner's constraint is that a
   reviewer, fixer or Skeptic never gets the cheapest tier. Read as
   "no `cost_tier: LOW` rung anywhere", it would red the existing
   `chatgpt_codex gpt-5.6-luna` rungs under `pr-fix` and
   `spec-author` — the owner's own 2026-09-15 fit-based design, and
   re-reviewed work rather than judgement. FR-008 therefore
   bans naming a cost ladder, and bans `claude-acp/claude-sonnet-5`
   by key, and leaves every explicitly named model rung alone.

## Alternatives considered

Amending ENS-GSP-TELE-001 FR-001's field list in this same PR —
rejected: it duplicates the two fields' definition across two
documents for no new fact, and the prose rule puts each fact in one
place. If the owner prefers one owner for the schema, reversing this
record moves §5.1's two paragraphs into FR-001 and changes nothing
else.

Banning `cost_tier: LOW` outright for the thirteen checking and
writing roles — rejected: it would remove two rungs the owner placed
deliberately and that no evidence here faults.

## Risks and failure modes

A reader of ENS-GSP-TELE-001 FR-001 alone will not learn that two
more fields exist. Noticed by whoever next edits the registry.
Mitigated by FR-002's requirement that `libexec/gsp-models` and the
registry's own header document the fields — the file a registry
editor actually opens.
