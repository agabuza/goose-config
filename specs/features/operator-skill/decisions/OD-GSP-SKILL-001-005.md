id: OD-GSP-SKILL-001-005
title: What is the skill's name?
status: accepted
decided_by: owner
date: 2026-10-22
scope: ENS-GSP-SKILL-001 FR-001, FR-002, FR-016
supersedes: none
enforced_by: tests/skill (FR-002: name equals the directory name)
revisit_when: a second gsp-related skill exists and the two names collide
---
**Accepted: `gsp-operator`.** The directory is
`skills/gsp-operator/`, `SKILL.md`'s frontmatter `name` reads
`gsp-operator`, and the installed path is
`~/.claude/skills/gsp-operator/` (OD-GSP-SKILL-001-006).

The name says what the skill is for — the *operator* side of `gsp`, as
distinct from the writer and reviewer roles, which see recipes and not
Claude skills (§0.3). A bare `gsp` would claim the whole tool and would
read as a wrapper for the CLI rather than a procedure for driving it.

Accepted at the drafted default, so nothing in §4 moves: §4.1, §4.6
and §4.8 already name this path. Had another name been chosen it would
have substituted mechanically in all three — a directory rename, one
frontmatter line and the `install-manifest.txt` lines FR-016 adds. No
requirement's meaning depends on the string.
