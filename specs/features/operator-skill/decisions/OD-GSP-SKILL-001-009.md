id: OD-GSP-SKILL-001-009
title: Does the skill ever tell the operator to wait on an owner command?
status: accepted
decided_by: owner (2026-11-26, overnight incident report)
date: 2026-11-26
scope: ENS-GSP-SKILL-001 §0.8, §4.7 FR-009, §4.9 FR-012
supersedes: none
enforced_by: tests/skill (FR-009's seven-rule text, FR-012's wording)
revisit_when: a self-run install is found to install something the
---
**revisit_when:** a self-run install is found to install something
the owner had not actually approved by merging it, often enough that
running it on drift detection alone is not a safe default.

**The call taken: no.** Overnight 2026-11-26, the live install was
stale until the owner ran `sync-goose-config --install` by hand
(#191). The owner, verbatim (the same request `OD-GSP-SKEPTIC-001-019`
quotes in full):

> Regarding the commands, I should not have to be involved in the
> workflow at all. It should be fully organized and orchestrated by
> the agent running it (you) or within the GSP functionalities
> themselves.

**What this changes.** Hard rule 5 (FR-009) stops reserving
`sync-goose-config --install` to the owner's own hands: the operator
agent runs it itself, from a clean checkout of `origin/main`, whenever
the drift banner (FR-012) reports the installed copy is behind. Hard
rule 1 (the round cap) keeps its substance — the cap is still the
owner's to raise — but gains what happens at it: a cap reached with a
`BLOCKER`/`MAJOR` open is recorded in the report and the operator
moves to other work, not a wait. A seventh hard rule generalises both:
"a verdict or gate is resolved by `gsp`'s own rules; the operator
reports, it does not wait."

**Why running the install is safe for an agent to do.** The owner's
merge to `main` is already the approval of *what* is on `main`;
running `sync-goose-config --install` only copies files `main` already
carries, through the one mapping ENS-GSP-INSTALL-001 FR-001 defines.
Nothing about *what* gets installed is left to the agent's judgment —
only *when* the already-approved copy is brought current, which is
exactly the banner's own nudge (ENS-GSP-INSTALL-001 §4.5), now acted
on rather than only printed.

**What it does not do.** It does not let the operator merge on its own
authority (H-05, FR-010, unchanged). It does not change
ENS-GSP-INSTALL-001's own text, which still names "a human actually
runs `install`" as the gap its own §0.4 leaves open for a later unit
if the banner proves insufficient — an *agent* session reading that
same banner and acting on it is that gap being closed by this skill,
not by a CI hook, and is not a change to that document.

## Alternatives considered

Keep hard rule 5 as written and only widen who counts as "the owner"
— rejected: the owner's request is general ("I should not have to be
involved... at all"), not a request to redefine who holds the role.
Add a flag the owner must pass before an agent may self-install —
rejected: that is exactly the extra step the owner's request removes.

## Risks and failure modes

An agent self-installs an `origin/main` whose own gate (`tests/run`)
later turns out to have been green by accident. *Mitigation:* this is
no different from the risk any merge already carries — H-01's gate is
what decides mergeability, not who runs the install afterward — and
the install step performs no gate of its own.
