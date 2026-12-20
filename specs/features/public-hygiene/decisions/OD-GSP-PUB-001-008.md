id: OD-GSP-PUB-001-008
title: merge-gate refuses by allowlist, not by naming the repository
status: accepted
decided_by: owner (by merge of PR #302)
date: 2026-12-20
scope: ENS-GSP-PUB-001 §0.3, FR-016; ENS-GSP-SKILL-001 FR-013
supersedes: OD-GSP-SKILL-001-003 (the "by name" clause only)
enforced_by: tests/skill (FR-016's exit-3 and no-other-slug cases)
revisit_when: a second repository is ever merged through this skill
---
**The call taken (delegated; accepted on merge, H-07).** Taken at the
drafter's value under the owner's standing delegation and confirmed by
the owner's merge of this PR.

**The call.** `scripts/merge-gate` stops refusing the downstream
repository by name at line 41 and instead gates `agabuza/goose-config`
and refuses every other slug, before any network call, with exit 3.

**What is unchanged.** The policy of `OD-GSP-SKILL-001-003` in full:
no merge by default; the downstream repository never merged through
this skill under any instruction routed through it; an
`agabuza/goose-config` PR merged only under per-run authority and only
through the command line this script prints; and the script still
gates and prints and never merges. An allowlist refuses the downstream
repository exactly as the denylist did, and refuses every other
repository too, which the denylist did not.

**What is narrowed.** One clause of that record — "`scripts/merge-gate`
refuses that repository by name, before any network call" — and the
sentence of ENS-GSP-SKILL-001 FR-013 that carries it. The mechanism
moves; the guarantee does not.

**Why this is a narrowing and not a weakening.** `gate_for`
(`skills/gsp-operator/scripts/merge-gate:gate_for`) already returns empty for
every slug but this repository, and line 58 already dies for a slug it
has no gate for. The allowlist is the function that is there; only the
named refusal above it is removed, and FR-016 moves its exit code onto
the fall-through so the refusal stays distinguishable from a usage
error.

**What the owner may reverse.** Restoring the named refusal would
restore the name to the public tree, which is what
`OD-GSP-PUB-001-001` forbids; there is no third option that keeps both.
