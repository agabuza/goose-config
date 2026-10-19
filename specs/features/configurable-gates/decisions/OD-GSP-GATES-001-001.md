id: OD-GSP-GATES-001-001
title: Where does the per-repo gate list come from?
status: proposed
decided_by: spec-author (requester instruction, 2026-10-18 retrospective)
date: 2026-10-19
scope: ENS-GSP-GATES-001 FR-003
supersedes: none
enforced_by: tests/gates (FR-003 list resolution)
revisit_when: a third repository needs a gate list, or the constitution …
---
**revisit_when:** a third repository needs a gate list, or the
constitution gains a machine-readable gates line

`GSP_GATES` first, then a per-repo table keyed on `$REPO` inside
`bin/gsp` — one entry today, `agabuza/goose-config` to `bash tests/run`.
The problem statement names both options and says "Decide in the spec;
prefer the explicit env default plus the goose-config env file", so this
is a delegate's call under that instruction, not an open question.

The constitution was rejected as the source for two reasons that are
facts about the code, not preferences. `constitution_text()`
(`bin/gsp:1574`) reads `$GSP_MAIN/specs/constitution.md`, which is the
storefront checkout unless the operator repoints it, so the list would
come from the wrong repository exactly when `GSP_REPO` says otherwise.
And H-01 states the gate as prose — "The gate is `bash tests/run`." — so
reading it means parsing a sentence into a command line, which is a
parser against prose that no test can pin.

No "goose-config env file" is introduced: `bin/gsp` has no env-file
mechanism today, and adding a second configuration surface with one
reader would be a place for the list to go stale. The per-repo table
sits beside the per-repo knob that already exists for this repository,
`GSP_GOOSE_CONFIG_REPO` (`bin/gsp:2375`).
