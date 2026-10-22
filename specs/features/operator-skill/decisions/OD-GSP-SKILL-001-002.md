id: OD-GSP-SKILL-001-002
title: Does the skill restate gsp's documentation or point at it?
status: accepted
decided_by: owner
date: 2026-10-22
scope: ENS-GSP-SKILL-001 FR-003, FR-004, FR-006, FR-011, FR-019
supersedes: none
enforced_by: tests/skill (FR-003 pointer cases, FR-019 checks 1 and 2)
revisit_when: a pointer the skill names stops being printable by gsp …
---
**revisit_when:** a pointer the skill names stops being printable by
`gsp` at all, so the fact has no source of truth left to point at

**Accepted: pointers, never copies.** The skill carries operator
procedure — what to do, in what order, what to do when it fails — and
for every fact `gsp` can print it names the command and stops.
`gsp help` owns the flags and the variables; `gsp status` owns the open
PRs; `gsp quota` owns what each rung has left; `gsp case` and
`gsp decide` own what a review loop has settled and what the owner
still must; `specs/state/queue.md` and `specs/state/decisions.md` own
the queue and the register; `specs/constitution.md` owns the house
rules (FR-003).

The reason is the one §2 measured. The auto-memory went stale because
it held copies: its "`gsp review` cannot review the goose-config repo"
sentence was true when written and was falsified by a later commit,
and nothing in the memory could know. A pointer cannot go stale in that
way — it either resolves or it fails the gate (FR-019). A copy of a
flag list is a second source of truth that drifts silently; a pointer
to `gsp help` is the first one.

Two bounded exceptions are accepted with it, because procedure cannot
be written without them: the env profiles of FR-005 are files whose
content *is* variable assignments, and the gotchas reference may quote
a one-line fix (FR-011). Both are inside the drift guard's reach —
every `GSP_*` name a profile assigns must be read somewhere in
`bin/gsp` or `libexec/` (FR-005's acceptance), and every gotcha names
its evidence.

What this costs: the skill is not self-contained, so an operator with
no working `gsp` cannot read the procedure and act. That is accepted;
an operator with no working `gsp` has a different problem, and the
first step of every use is to establish which `gsp` is in play anyway
(FR-012).
