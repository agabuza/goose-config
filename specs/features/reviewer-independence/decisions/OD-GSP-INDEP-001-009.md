id: OD-GSP-INDEP-001-009
title: How does a pinned-only lane give its reviewer a fallback rung?
status: proposed
decided_by: delegated (drafted to the problem statement, 2026-11-13)
date: 2026-11-13
scope: ENS-GSP-INDEP-001 FR-020, FR-021, FR-022, FR-023
supersedes: none
enforced_by: tests/independence (§7 item 1 cases 12, 13 and 14)
revisit_when: a third vendor is live, which gives the ladder an …
---
**revisit_when:** a third vendor is live, which gives the ladder an
independent rung to offer even with one vendor spent, and so makes a
per-role fallback pair a convenience rather than the only route to
OD-E00-1's outcome

**Proposed: a per-role environment pair that names one rung, which
`GSP_NO_FALLBACK` does not cut.** The checking roles of FR-008 read
`GSP_<ROLE>_FALLBACK_PROVIDER` and `GSP_<ROLE>_FALLBACK_MODEL` from a
closed role-to-prefix table in `bin/gsp`; when both halves are set the
resolved rung is appended last to `rungs`, whether or not
`GSP_NO_FALLBACK=1`. The author roles of FR-007 read neither variable
and keep that flag's meaning exactly.

This is delegated rather than owner-called because the problem
statement named the shape — "a `GSP_<ROLE>_FALLBACK_PROVIDER/_MODEL`
pair, or an equivalent the spec justifies" — and §4.10 is written to
it, so a change of answer is an amendment to ENS-GSP-INDEP-001 and not
a redraft.

**What it settles.** OD-E00-1 decided that a spent reviewer vendor
degrades rather than waits. FR-010 implemented that as an ordered tail
of the *ladder's* same-family rungs. In this repository's committed
lane the ladder supplies none: `env-goose-config.md` exports
`GSP_NO_FALLBACK=1`, `bin/gsp:1842-1847` then skips `ladder_for`, and a
checking role's whole rung list is the pinned Codex reviewer. The tail
is empty by construction and `GSP_ON_LIMIT=wait` parks the round — the
outcome OD-E00-1 rejected, reached by configuration rather than by any
rule in §4. This record settles how the rung gets there.

**What it does not settle, and cannot.** It is a *rung*, not an
exemption. FR-021 puts it through FR-009's partition unchanged: a
fallback naming the branch's own author model is identical, is dropped
with a `skip-independence` row, and leaves FR-011's refusal standing.
No value of these ten variables permits self-review, which
OD-GSP-INDEP-001-003 forbids and FR-016 names them in to say so.

## Alternatives considered

Three options, each rejected by the drafter as a delegated call the
owner may reverse (ENS-WORKFLOW-001 FR-020).

1. **Make `GSP_NO_FALLBACK=1` mean "pinned only, except checking
   roles, which still get their ladder".** One variable would then
   mean two different things depending on the role, which is exactly
   the kind of implicit behaviour a profile cannot be read back from
   — the property `env-goose-config.md`'s own preamble exists to
   protect ("the current reviewer must be readable by eye"). It also
   hands the reviewer every ladder rung rather than the one rung an
   operator chose, which is more fallback than OD-E00-1 asked for.
   *Rejected by drafter (proposed).*
2. **Drop `GSP_NO_FALLBACK=1` from the profile.** This restores the
   ladder for the writers too, and a writer that swaps vendor silently
   is the defect `README.md:421-425` records. Writers must keep
   parking. *Rejected by drafter (proposed).*
3. **Keep the hand-written night env.** It works and it is not in the
   repository, so nothing tests it, nothing reviews it, and a lane
   started without it parks. A profile whose stated rule needs an
   out-of-repo workaround is not stating the rule.
   *Rejected by drafter (proposed).*

## Risks and failure modes

- **An operator names the branch's own author model as the fallback,
  so the rung the lane configured is dropped and the round refuses
  instead of reviewing.** Noticed by: the operator, on a non-zero exit
  carrying one `skip-independence` row that names the fallback rung
  (FR-021, FR-012). **Accepted, and the point of FR-021** — a refusal
  is what OD-GSP-INDEP-001-003 requires; the only other outcome is the
  self-review that record forbids.
- **Ten more variables in each profile, so one more place a lane can
  be misconfigured.** Noticed by: `tests/skill`'s drift guard, at gate
  time rather than in a 02:00 round. Mitigated: FR-025 asserts all ten
  names are present in both profiles and that no `_FALLBACK_MODEL`
  equals a writer `_MODEL` in the same profile.
- **A pair with one half set, so a lane believes it has a fallback and
  has none.** Noticed by: the round's `note` naming the variable that
  is missing. Mitigated: FR-020's "both halves, or nothing" clause —
  never a half-resolved rung and never a silent drop.
- **A lane that sets no pair at all still parks when its pinned
  reviewer is spent.** Noticed by: the operator, on a parked round —
  the behaviour this record starts from. **Accepted** — FR-020 reads
  the pair only where it is set, so a lane that wants today's
  behaviour keeps it byte for byte; FR-024 is what stops this
  repository's own two profiles being such a lane.
- **The rung that serves is a sibling of the authoring model, so the
  round carries the author's blind spots.** Noticed by: FR-014's
  provenance line, which reads `same-vendor fallback` rather than
  `verified` on every such round. **Accepted by OD-E00-1** — degrade
  with the degradation named, rather than wait.
