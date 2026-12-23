id: OD-GSP-GATES-001-005
title: What lets the state-regeneration workflow commit to main?
status: proposed
decided_by: owner
date: 2026-12-23
scope: ENS-GSP-GATES-001 FR-024
supersedes: none
enforced_by: none
revisit_when: a second workflow needs a write exception of its own
---
**The question.** ENS-GSP-CORPUS-001 FR-007's post-merge job must
commit `specs/state/queue.md` and `specs/state/decisions.md` to `main`
after every merge, landing the answer OD-GSP-CORPUS-001-004 proposes:
a direct commit, from one dedicated workflow, on a push to `main`.
FR-024 of this document bans any `.github/workflows/` job from pushing
a ref or opening a PR, and pins `permissions: contents: read`
everywhere, with no job allowed to widen it. Does FR-024 carve out an
exception, and if so, how narrow?

**The proposed answer.** Exactly one workflow — the state-regeneration
workflow ENS-GSP-CORPUS-001 FR-007 names — MAY hold
`contents: write`, and only in the one job that commits. That job runs
only on a push to `main`: never on a `pull_request`, never on
`pull_request_target`, never on a fork's code. It may commit to `main`
only when the commit changes no path outside `specs/state/queue.md`
and `specs/state/decisions.md`, named literally in its commit step, not
computed at run time. It uses that job's own default `GITHUB_TOKEN`
and no other secret. Every other workflow, and every other job in this
one, stays exactly as FR-024 and FR-025 already have it. The weekly
drift job FR-007 also names needs no exception: it is read-only and
reports a mismatch by failing its own run, never by opening an issue or
a PR.

**Reasons.** ENS-WORKFLOW-001 §5 and the constitution's H-05 still
reserve every merge to `main` for the owner; this job commits two
generated files after a merge the owner already made, which is not a
merge of anyone's work — the same reasoning OD-GSP-CORPUS-001-004
already gives for choosing a direct commit over a second PR. Scoping
the exception to one job, one trigger and two literal paths keeps
FR-024's actual protection intact everywhere else: no other job in this
repository can widen its own permissions, reach a secret beyond its
default token, or push a ref or open a PR on its own authority, and a
job added later to the state-regeneration workflow's file does not
inherit the exception merely by sitting beside it.

**What this still needs.** The implementing PR for ENS-GSP-CORPUS-001
FR-007 adds the workflow file itself; FR-024's `tests/ci` cases (this
document) assert the exception is bounded exactly as stated — one job,
one trigger, two literal paths — against that file once it exists.

**What waits on this.** The implementing PR for ENS-GSP-CORPUS-001
FR-007's post-merge job: it cannot be built with write permission
anywhere before this record is accepted (OD-GSP-CORPUS-001-004's own
"what this still needs").

**Acceptance.** This record stays `proposed`, not accepted: the owner
has not decided this; the drafter has proposed it to answer the
dependency OD-GSP-CORPUS-001-004 names. The owner's merge of the pull
request that carries this record is the act that accepts it. Until
that merge, this is shown in the pull request body's Decisions line as
"accepted on merge".
