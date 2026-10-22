id: OD-GSP-SKILL-001-006
title: Is the skill installed user-level or per repository?
status: accepted
decided_by: owner
date: 2026-10-22
scope: ENS-GSP-SKILL-001 §0.2, FR-016, FR-017, FR-018
supersedes: none
enforced_by: tests/skill (FR-016 destination-mapping cases)
revisit_when: two checkouts need different versions of the procedure …
---
**revisit_when:** two checkouts need materially different versions of
the procedure at the same time, which a single user-level copy cannot
express

**Accepted: user-level, `~/.claude/skills/gsp-operator/`.**
`manifest_dest` maps `skills/<name>/<rest>` to
`$install_home/.claude/skills/<name>/<rest>` (FR-016), so one
`sync-goose-config --install` places the skill once for every session
on the machine.

The alternative is a per-repository `.claude/skills/` directory in each
target checkout. It is rejected for the reason §0.2 gives: that is
exactly the directory-scoping that made the auto-memory useless here.
The notes written while operating `gsp` from a storefront checkout live
under `~/.claude/projects/-mnt-c-...-storefront-gsp/memory/`, and no
such directory exists for `-home-agabuza-work-goose-config` — so a
session started in the checkout this corpus's own PRs are worked from
sees none of them. A per-repo skill reproduces that, and needs one copy
per checkout kept in step by hand.

What user-level costs: the skill is one copy for every session on the
machine, so it cannot differ per checkout, and a machine with no
goose-config checkout has nothing to install from
(OD-GSP-SKILL-001-001's own `revisit_when`). Both are accepted as the
price of a single current copy.

Accepted at the drafted default, so nothing in §4 moves. A per-repo
answer would have changed `manifest_dest`'s one new rule and FR-016's
fixture destinations; no other requirement's meaning was at stake.
