id: OD-GSP-SKILL-001-004
title: May agents iterate on goose-config to keep the skill current?
status: accepted
decided_by: owner
date: 2026-10-22
scope: ENS-GSP-SKILL-001 FR-010 fourth bullet, FR-019, §6
supersedes: none
enforced_by: tests/skill (FR-019: a stale pointer fails the gate)
revisit_when: skill-maintenance PRs start outnumbering the gsp changes …
---
**revisit_when:** skill-maintenance PRs start outnumbering the `gsp`
changes that caused them, which would mean the guard is too coarse
rather than the skill too stale

**Accepted: yes, through the ordinary two-PR path.** An agent may open
a specification PR against this corpus and then an implementation PR,
in `agabuza/goose-config`, for the purpose of keeping this skill
current. It merges only as OD-GSP-SKILL-001-003 allows: never by
default, goose-config only with per-run owner authority.

This grant is what makes the drift guard survivable. `tests/skill`
fails the gate when a PR renames a subcommand or drops the last read of
a `GSP_*` variable the skill names (FR-019), which means the skill must
be updated *in the same PR* as the change that falsified it. Without a
standing grant to edit the skill, that gate would turn every
orchestrator change into a blocked PR waiting on a separate
authorisation — and the first such block would end with someone adding
the suppression list §4.11 forbids.

The grant is scoped to this repository and to keeping the skill
current. It is not a grant to change `gsp`'s behaviour, which needs its
own specification like any other unit, and it is not a grant to merge.
