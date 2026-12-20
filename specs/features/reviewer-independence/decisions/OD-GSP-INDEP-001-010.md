id: OD-GSP-INDEP-001-010
title: Which model does each profile name as its reviewer fallback?
status: proposed
decided_by: delegated (drafted to the problem statement, 2026-11-13)
date: 2026-11-13
scope: ENS-GSP-INDEP-001 FR-024, FR-025; ENS-GSP-SKILL-001 FR-005
supersedes: none
enforced_by: tests/skill (FR-005's drift guard, amended by FR-025)
revisit_when: a lane pins a writer model whose vendor offers no …
---
**revisit_when:** a lane pins a writer model whose vendor offers no
second tier at the same context window, which would leave the rule
below with nothing to name and force the choice back to the owner

**Proposed: the writers' own vendor, the other tier of it, at the same
context window.** Concretely, for the two profiles under
`skills/gsp-operator/references/`:

| Profile | Writer `_MODEL` | Every `_FALLBACK_MODEL` |
|---|---|---|
| `env-goose-config` | `claude-opus-5[1m]` | `claude-sonnet-5[1m]` |
| `env-storefront` | `claude-sonnet-5[1m]` | `claude-opus-5[1m]` |

Every `_FALLBACK_PROVIDER` is `claude-acp`. Five pairs per profile,
one per checking role of FR-008, all set to the one value in the
right-hand column.

The problem statement dictated the rule in outline — "Claude Opus for
reviewer roles when the writer pins are Sonnet, or Sonnet when Opus
writes" — and asked the specification to pick it given the
goose-config profile's Opus writers, and to consider the storefront.
This record is the picked rule; FR-024 is written to it.

**Why the writers' vendor at all.** There is no third one. Both
profiles force `GSP_DASHSCOPE=0`, and `ollama` never serves a checking
role, so when Codex is spent Claude is the only place left. That makes
every round this configures a `same-vendor fallback` under FR-014
rather than an independent one, and the cost is the one OD-E00-1 took
knowingly: a sibling of the authoring model shares its blind spots.
OD-GSP-INDEP-001-002 bounds how far that may go — a non-identical rung
of the author family, never the identical model — and this record
names the rung inside that bound.

## Alternatives considered

Four options, each rejected by the drafter as a delegated call the
owner may reverse (ENS-WORKFLOW-001 FR-020).

1. **A vendor other than the writers'.** There is none. Both profiles
   force `GSP_DASHSCOPE=0` and `ollama` never serves a checking role,
   so a rule naming a third vendor would name nothing this lane can
   resolve. *Rejected by drafter (proposed) — not available.*
2. **The other context window of the same tier —
   `claude-acp/claude-sonnet-5` for the storefront.** It is a
   different `provider/model` string from `claude-sonnet-5[1m]` and
   would pass FR-009 as non-identical, so it is admissible. It is
   rejected anyway: the same weights with a smaller window is a
   reviewer carrying the writer's blind spots *and* holding less of
   the branch — strictly worse than Opus at no saving that lane
   needs, because the fallback serves only while Codex is spent. The
   same reasoning picks `claude-sonnet-5[1m]` over `claude-sonnet-5`
   for goose-config. *Rejected by drafter (proposed).*
3. **A cheaper fallback for the storefront, matching the budget logic
   of its writer pins.** That lane's writer tier is a budget decision
   for work that runs constantly; its reviewer fallback runs only in a
   spent-vendor window. Buying the weaker gate there would save
   little and would spend the one thing the fallback exists to
   preserve. *Rejected by drafter (proposed).*
4. **Leave the profiles alone and let the rule stay one a human
   follows.** That is the state this record ends. Both profiles
   already say in prose that the reviewer falls back to the other
   Claude model rather than waiting, `README.md:#gsp` says it a third
   time, and no committed setting produces it. Three statements and no
   mechanism is worse than none, because a reader trusts the prose.
   *Rejected by drafter (proposed).*

**Why this is a recorded touch on ENS-GSP-SKILL-001.** Those two
profiles and their drift guard are that document's (its FR-005). This
unit changes ten assignments in each and three clauses in the guard,
and records the touch here rather than noting it in prose — the same
treatment §4.1 gives ENS-GSP-TELE-001's registry under
OD-GSP-INDEP-001-005. Nothing else in either profile moves:
`GSP_NO_FALLBACK` and `GSP_ON_LIMIT` keep their committed values,
because the writers' behaviour is not what this changes.

## Risks and failure modes

- **Every pair this record names is same-vendor, so a round the
  fallback serves is reviewed by a sibling of the model that wrote the
  branch.** Noticed by: FR-014's provenance line, which reads
  `same-vendor fallback` rather than `verified` on each such round.
  **Accepted** — OD-E00-1 took this cost knowingly and
  OD-GSP-INDEP-001-002 bounds it to a non-identical rung of an author
  family.
- **A later edit moves a writer pin to the model named as that
  profile's fallback, so the pair becomes identical and the lane
  loses its fallback without anyone noticing.** Noticed by:
  `tests/skill`, through FR-025's new within-profile assertion.
  Mitigated: that assertion is the clause that would have caught this
  drift sooner.
- **`profile_vendors`' "a writer and a checker share a vendor" fault
  fires on a fallback pair, which shares the writers' vendor by
  design.** Noticed by: `bash tests/skill` going red on a correct
  profile. Mitigated: FR-025 makes that exclusion explicit, where
  today it holds only by accident of the regex.
- **A lane pins a writer whose vendor offers no second tier at the
  same context window, so the rule above names nothing.** Noticed by:
  whoever writes that profile, at the moment there is no value to
  fill in. **Not mitigated here** — this record's `revisit_when`
  returns the choice to the owner.
