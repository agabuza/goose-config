id: OD-GSP-PUB-001-004
title: Where does the downstream profile live, and does it migrate itself?
status: accepted
decided_by: owner (by merge of PR #302)
date: 2026-12-20
scope: ENS-GSP-PUB-001 §5.3, FR-007, FR-008, FR-009
supersedes: none
enforced_by: ENS-GSP-PUB-001 FR-007 and FR-008
revisit_when: a second machine needs the same profile
---
**Accepted: `references/local/`, no automatic migration.** On
2026-12-20 the owner was told, before merging, that merging PR #302
accepts the recommended default of each open question, and merged it;
logged on the owner's behalf and confirmed by the owner's merge of
this PR, which the owner may still withhold. The `Recommended:` below
is that decision, not drafting advice. No default changes.

**The question.** The committed profile for the downstream repository
leaves the tracked tree (FR-006). The owner asked where it goes, and
whether the installed copy moves itself.

**Recommended: `~/.claude/skills/gsp-operator/references/local/`, and
no automatic migration.**

**Why beside the installed skill.** That is where the operator skill
already reads its references from, so a profile there is found by the
same relative lookup with no new configuration. It is outside every
checkout, so it cannot be committed by accident. It is not in
`install-manifest.txt`, so `--install` neither writes it nor considers
it, and the provenance stamp — which enumerates manifest paths — never
names it. `$GSP_PROFILE_DIR` overrides the directory for an operator
who keeps profiles elsewhere.

**Why `local/` and not a dotfile beside the profiles.** A directory is
one `.gitignore` rule and one sentence in `SKILL.md`; a naming
convention over sibling files is a rule every future reference file has
to remember.

**Why no automatic migration.** `sync-goose-config --install` is
additive by contract: it copies, it backs up what it overwrites, and it
deletes nothing (§3). A move is a delete, and the first delete in that
script would be the one that touches a file the manifest does not list
— the exact class the operator keeps there precisely because the
script does not touch it. The migration is one `mv`, documented in
`INSTALL.md` (FR-009), run once.

**What this costs the owner.** One command, after the implementing PR
merges and before the next downstream lane. That is the one documented
manual step the brief's constraint allows.
