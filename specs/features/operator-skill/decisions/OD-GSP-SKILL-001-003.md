id: OD-GSP-SKILL-001-003
title: May an agent merge anything through this skill?
status: accepted
decided_by: owner
date: 2026-10-22
scope: ENS-GSP-SKILL-001 §0.5, FR-009, FR-010, FR-013
supersedes: none
enforced_by: tests/skill (FR-010 text cases, FR-013 never-merges grep)
revisit_when: the owner wants a standing grant rather than a per-run one
---
**Accepted: no merge by default; never the storefront; goose-config
only with per-run authority.** The policy is four sentences and the
skill carries them as its own binding text rather than as a pointer
(FR-010), because it is the one rule an agent must not have to resolve
a reference to obey:

- The default is **no merge**. Open or push the PR, report it ready,
  stop. This matches the owner's standing global rule.
- `agabuza/ensans-storefront` — the main project — is **never** merged
  under any instruction routed through this skill.
  `scripts/merge-gate` refuses that repository by name, before any
  network call (FR-013).
- An `agabuza/goose-config` PR **may** be merged only when the owner
  has granted merge authority for the current run, and then only
  through `scripts/merge-gate` and the command line it prints.
- Agents **may** iterate on `agabuza/goose-config` — spec PR, then
  implementation PR — to keep this skill current
  (OD-GSP-SKILL-001-004).

The asymmetry is deliberate and is not a judgement about risk appetite.
A bad goose-config merge breaks the orchestrator for the owner, who is
the only user and can revert it from one PR body's ROLLBACK row. A bad
storefront merge reaches a live project with its own specification
corpus and its own reviewers, and ENS-WORKFLOW-001 §5 governs it, not
this skill. Constitution H-05 already says nothing merges without the
owner; this record states what "with the owner" means operationally
for the one repository where it can mean anything at all.

`scripts/merge-gate` is therefore a gate and a printed command line,
never a merge (FR-013), and §0.5 forbids the implementing PR from
growing it into one. The grant is per-run because a standing grant
would make the gate's refusal advisory.
