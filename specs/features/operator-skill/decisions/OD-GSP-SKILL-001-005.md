id: OD-GSP-SKILL-001-005
title: What is the skill's name?
status: proposed
decided_by: owner (pending)
date: none
scope: ENS-GSP-SKILL-001 FR-001, FR-002, FR-016
supersedes: none
enforced_by: tests/skill (FR-002: name equals the directory name)
revisit_when: a second gsp-related skill exists and the two names collide
---
**Proposed: `gsp-operator`.** The directory is
`skills/gsp-operator/`, `SKILL.md`'s frontmatter `name` reads
`gsp-operator`, and the installed path is
`~/.claude/skills/gsp-operator/` (OD-GSP-SKILL-001-006).

The name says what the skill is for — the *operator* side of `gsp`, as
distinct from the writer and reviewer roles, which see recipes and not
Claude skills (§0.3). A bare `gsp` would claim the whole tool and would
read as a wrapper for the CLI rather than a procedure for driving it.

This is drafted, not decided. It gates nothing: §4 names the path in
§4.1, §4.6 and §4.8, and a different name substitutes mechanically in
all three — a directory rename, one frontmatter line and the
`install-manifest.txt` lines FR-016 adds. No requirement's meaning
depends on the string.
