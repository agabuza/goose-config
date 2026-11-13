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

**The rejected alternatives, and why.**

1. **Make `GSP_NO_FALLBACK=1` mean "pinned only, except checking
   roles, which still get their ladder".** One variable would then
   mean two different things depending on the role, which is exactly
   the kind of implicit behaviour a profile cannot be read back from
   — the property `env-goose-config.md`'s own preamble exists to
   protect ("the current reviewer must be readable by eye"). It also
   hands the reviewer every ladder rung rather than the one rung an
   operator chose, which is more fallback than OD-E00-1 asked for.
2. **Drop `GSP_NO_FALLBACK=1` from the profile.** This restores the
   ladder for the writers too, and a writer that swaps vendor silently
   is the defect `README.md:421-425` records. Writers must keep
   parking.
3. **Keep the hand-written night env.** It works and it is not in the
   repository, so nothing tests it, nothing reviews it, and a lane
   started without it parks. A profile whose stated rule needs an
   out-of-repo workaround is not stating the rule.

**What it does not settle, and cannot.** It is a *rung*, not an
exemption. FR-021 puts it through FR-009's partition unchanged: a
fallback naming the branch's own author model is identical, is dropped
with a `skip-independence` row, and leaves FR-011's refusal standing.
No value of these ten variables permits self-review, which
OD-GSP-INDEP-001-003 forbids and FR-016 names them in to say so.

**The cost.** Ten more variables in each profile and one more place a
lane can be misconfigured. FR-025 buys that back by making the drift
guard assert their presence and assert that no fallback model equals a
writer pin in the same profile — so the misconfiguration fails the gate
rather than a 02:00 round.
