id: OD-GSP-FREEZE-001-002
title: Which paths under specs/ may an implementation PR still write?
status: proposed
decided_by: drafter (delegated, ENS-WORKFLOW-001 FR-020)
date: 2026-11-19
scope: ENS-GSP-FREEZE-001 §5.1, §5.2, FR-003
supersedes: none
enforced_by: tests/freeze, the path-classifier agreement case of FR-003
revisit_when: a new directory appears under specs/ that an
---
**revisit_when:** a new directory appears under `specs/` that an
implementation PR must legitimately write, or one of the three allowed
areas is used to smuggle a contract change.

**The call taken: three allowed areas, and no fourth.**

1. `specs/state/**`, the files `gsp state write` generates, on the one
   condition that a changed `specs/state/*.md` path still carries its
   generator header after the change. `specs/state/queue.columns` is
   hand-written and stays frozen.
2. An **added** decision record under `specs/**/decisions/` — git
   status `A`. An `M` or a `D` is frozen.
3. `specs/**/qa/**`, the screenshot evidence directories.

**Why state is exempt.** Three of the eight most recent merged
`feat/*` PRs in this repository touched nothing else under `specs/`
(#154, #131, #118). Without this exception the guard hard-stops
correct work, and a guard that refuses correct work is a guard that
gets switched off.

**Why addition but not modification of a record.** ENS-WORKFLOW-001
§2.6 asks a delegate to *record* a call as `proposed`, and §3.2 asks
the PR body to name the records it relies on, so an implementer filing
a new record is doing what the workflow wants. §2.6 also says "an
`accepted` record is immutable", and agabuza/goose-config#152 flipped
its own `ENS-GSP-METRICS-001-ADOPT` from `proposed` to `accepted`
inside the implementation PR. The rule is by git status letter rather
than by the record's own `status:` field precisely because that field
is what the offending commit rewrites.

**Why `qa/` and not `mocks/`.** Both exist in the storefront corpus
and they have different authors. `4869aceed540` is an implementation
commit whose message records "`specs/.../qa/2026-10-05/`: FR-028's
screenshot exit evidence" — a governing specification requires the
implementation to commit them. The mocks were written by specification
commits (`4150ff20c60c`, `6a21f05ac9ae`), so an implementation PR
writing one is the defect, not an exception.

**Unknown paths are unfrozen.** A path under `specs/` that is neither
frozen nor exempt is allowed. Freezing paths the corpus has not got is
how a guard acquires a false positive nobody predicted, and the
exposure is bounded: a normative document is a `.md` file that
`governing_specs()` already matches.

**What reversing it changes.** One declared table in
`libexec/gsp-freeze` (FR-003) and its fixtures.
