id: OD-GSP-SKEPTIC-001-024
title: What happens to the EGM brainstorm hand-off now?
status: proposed
decided_by: drafter (delegated, ENS-WORKFLOW-001 FR-020)
date: 2026-11-25
scope: ENS-GSP-SKEPTIC-001 §0.2, §0.3, §2.7, §4, FR-034, FR-031
supersedes: none
enforced_by: tests/skill, FR-022's existing checks plus FR-034's
revisit_when: an operator reports the companion step is never run, or
---
**enforced_by:** `tests/skill`, ENS-GSP-SKILL-001 FR-022's existing
checks over `references/upstream-brainstorm.md` — the install lines,
the four owner headings, the exact
`Reviewer objections (not decisions)` heading — plus FR-034's new
assertion that no skill file calls the brainstorm mandatory or the only
upstream step.

**revisit_when:** an operator reports the companion step is never run
now that ask mode is mandatory, which would make the reference a file
nobody reads and a candidate for retirement by its own owner.

**The call taken: it stays, as an optional interactive companion, and
stops being called "the upstream step".** ENS-GSP-SKILL-001 §0.7 and
§4.14 FR-022 are reworded in **this** PR: the brainstorm is an
interactive challenge an operator may run before writing the brief, and
the mandatory upstream step is `gsp`'s ask mode. FR-022's brief hygiene
is kept in substance — the brief is never committed, and only the
owner's sections reach `gsp define`.

**Why it is not retired.** It does something ask mode cannot: it is
interactive, so it converses with the operator while the brief is still
being formed, and it runs in the operator's own Claude Code session
rather than in a bounded one-shot lane. Ask mode is one model call with
three points against a finished brief. The two are complements, and
retiring the one a human drives would be deleting a capability on the
strength of adding a different one.

**Why it cannot be the mandatory step.** It is a plugin the operator
installs, invoked by hand, in a session that may not exist: an
unattended `gsp define` at 02:00 cannot run it, and a mandatory step a
lane cannot execute is not a gate. That is the fact the owner's
2026-11-25 request turns into a requirement.

**Why the reconciliation rides in this PR rather than a follow-up.**
Two sentences of that document are *false the moment this one merges* —
that the brainstorm is the upstream step, and that "no lane calls it".
`OD-GSP-SKEPTIC-001-016` sends amendments to other documents to
follow-up specprs, and that holds for the three FR-031 names, where the
other document's requirements change. Here nothing of ENS-GSP-SKILL-001
changes except two statements this amendment falsifies, and a
specification PR may carry that: ENS-GSP-SKILL-001's own PR carried
amendments to ENS-GSP-INSTALL-001 and ENS-GSP-HYG-001 the same way.
Leaving a false sentence standing for the length of a follow-up is the
worse of the two options.

**H-06 and the storefront.** Nothing in `agabuza/ensans-storefront`
moves. Process wording there naming the ask step is the noted follow-up
§4 already carries, and MUST NOT be attempted from this repository.

**Alternatives considered.** Retire the reference and the Step 1 row —
rejected: deletes an interactive capability and would need the owner's
call, since §0.7 records their 2026-11-10 request for it. Leave
ENS-GSP-SKILL-001 untouched and let both documents claim an upstream
step — rejected: `gsp index check` cannot see a contradiction in prose,
so the next reader resolves it by guessing. Make the brainstorm a
precondition of ask mode — rejected: a mandatory plugin install for a
step that must run unattended.

**What reversing it changes.** Two paragraphs of ENS-GSP-SKILL-001
§0.7 and §4.14 revert, and FR-034's second acceptance clause drops;
ask mode is unaffected either way.
