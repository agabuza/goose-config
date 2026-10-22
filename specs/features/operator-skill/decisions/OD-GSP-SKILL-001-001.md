id: OD-GSP-SKILL-001-001
title: Where does the skill live, and what installs it?
status: accepted
decided_by: owner
date: 2026-10-22
scope: ENS-GSP-SKILL-001 FR-001, FR-016, FR-017, FR-018
supersedes: none
enforced_by: tests/skill (FR-016 mapping cases) and tests/install FR-008
revisit_when: a second machine or a second operator needs the skill …
---
**revisit_when:** a second machine or a second operator needs the skill
without having a goose-config checkout to install from

**Accepted: in `agabuza/goose-config`, installed by
`sync-goose-config`.** The skill directory is `skills/gsp-operator/` in
this repository, and `sync-goose-config --install` copies it the same
way it copies `bin/gsp` and the `libexec/` helpers — through
`install-manifest.txt`, with a mechanical destination mapping and a
mode rule (FR-016).

The reason is coupling. The skill's value is entirely in the accuracy
of its pointers, and the only place that accuracy can be gated is the
repository holding the code it points at: `tests/skill` fails the gate
when a PR renames a subcommand or drops the last read of a `GSP_*`
variable the skill names (FR-019). A skill kept anywhere else — a
gist, the user's `~/.claude/skills` as a hand-maintained copy, a
storefront directory — is a document nothing checks, which is the
failure mode §2 measured in the auto-memory.

Reusing `install-manifest.txt` rather than adding a second mechanism
also means the drift surface comes for free: `sync-goose-config
--check` already reports `missing` and `content-differs` for every
manifest line whose destination resolves, so a hand-edited installed
skill file is reported like any other drift (FR-018) with no new code.

The cost, stated plainly: `install-manifest.txt` gains one line per
skill file, so adding a reference file is a two-file change, and
ENS-GSP-INSTALL-001 FR-001 and FR-008 must be amended because their
text states the destination and mode rules as closed lists (FR-016's
second paragraph). That is a real coupling and it is accepted
deliberately — the alternative is a manifest that no longer describes
what `--install` does.
