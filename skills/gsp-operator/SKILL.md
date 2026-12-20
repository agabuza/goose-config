---
name: gsp-operator
description: >-
  Use when operating the gsp orchestrator on agabuza/goose-config or
  agabuza/ensans-storefront: choosing an entry point, sourcing a gsp env
  profile, launching and waiting on a lane, driving a spec PR or a code
  review loop to READY, rendering the decisions register, or merge-gating
  an agabuza/goose-config PR — never merging agabuza/ensans-storefront.
---

# gsp operator

This file is the procedure. It is not a copy of the documents: every
fact the code owns is named here and read from the code, never restated
(ENS-GSP-SKILL-001 FR-003). Longer detail sits beside this file and is
read on demand:

- `references/pointers.md` — which command or file owns which fact.
- `references/env-goose-config.md` — the `agabuza/goose-config` profile.
- `references/env-storefront.md` — the `agabuza/ensans-storefront` one.
- `references/quota.md` — what a quota verdict means for the operator.
- `references/launch-and-wait.md` — one bounded wait, never a poll.
- `references/gotchas.md` — the measured recurring mistakes.
- `references/upstream-brainstorm.md` — the optional adversarial
  brainstorm that runs before `define`.
- `scripts/launch`, `scripts/merge-gate`.

## Step 0 — establish which gsp is in play

Before any entry point is chosen, read the drift banner the
orchestrator prints at command start (`libexec/gsp-drift`, emitted
from `bin/gsp` unless `GSP_NO_DRIFT_CHECK` is set). When it reads
`installed … is behind origin/main …; run <repo>/sync-goose-config
--install` (ENS-GSP-INSTALL-001 FR-006 names that path absolutely,
because the bare command is not on `PATH`),
run that install yourself rather than reporting the drift and waiting
for the owner (hard rule 5, `OD-GSP-SKILL-001-009`). Until it
completes, two things follow:

- a behaviour named here may not exist in the installed copy; and
- a lane must then be run from a checkout's own `bin/gsp` by absolute
  path, not from the installed one.

The install has one precondition of its own: it runs from a **clean
checkout of `origin/main`**. A worktree already in hand that is not
one is not used for it — take a fresh checkout. The lane in front of
you still proceeds from that other checkout's own `bin/gsp` while the
install runs, so no work waits on the install finishing first.

## Step 1 — the entry point, found from the situation

Source the env profile named in the row before the command. Each row
names its command only; the arguments are in `gsp help`.

Each bullet is one entry point: the situation it answers, the
situation it is the wrong answer to, and the profile to source first.

- **The problem is not yet clear enough to state** → the upstream
  brainstorm, then `define` (either profile). This row names no `gsp`
  command and no entry point requires it; the procedure is
  `references/upstream-brainstorm.md`. Wrong when a problem statement
  is already in hand: that is `define` directly.
- **A problem statement is in hand and no document exists yet** →
  `define` (either profile). Wrong when a document already exists:
  amend that one with `specpr` rather than opening a second.
- **An existing specification needs a change on a new branch** →
  `specpr` (the document's own profile). Wrong when nothing is written
  yet: that is `define`.
- **A spec PR is open and its review loop stopped mid-way** →
  `specloop` (its profile). Wrong for a code PR: that is `loop`.
- **One document review round is wanted and nothing else** →
  `specreview` (its profile). Wrong when the loop should run to clean:
  that is `specloop`.
- **A specification PR is merged and needs building** → `build-pr`
  (its profile). Wrong when the spec was never merged — building an
  unmerged document is the mistake this row exists to stop.
- **The merged specification is in hand by name, id or path, not as a
  PR number** → `build` (its profile). Wrong when a merged spec PR
  number exists: `build-pr` links the receipt for you.
- **A branch and a first push are what is missing** → `impl` (its
  profile). Wrong when another `impl` is already running against the
  same `GSP_MAIN`: stagger them (hard rule 6).
- **A code PR is open and needs review → fix → repeat to READY** →
  `loop` (its profile). Wrong when only findings are wanted and no
  push: that is `review`.
- **One read-only code review round is wanted** → `review` (its
  profile). Wrong when the findings must also be resolved and pushed:
  that is `fix`, or `loop` for the whole cycle.
- **Findings are posted and need resolving, gating and pushing** →
  `fix` (its profile). Wrong when no findings exist yet: `review`
  first.
- **Whether a PR satisfies the §3.3 conditions is the question** →
  `ready` (its profile). Wrong when the loop should continue: `ready`
  reports, it does not drive.

Repository state that decides between rows is read, never guessed:
`gsp status` for the open PRs, `gsp case <pr>` for what a loop has
already decided, `gsp decide <pr>` for the open owner findings.

## Step 2 — the env profile

One profile per target repository, each flat: one assignment per
variable, no dated override stacked on an earlier value, no inline
shell function. Read the current reviewer by eye.

- `agabuza/goose-config` → `references/env-goose-config.md`
- `agabuza/ensans-storefront` → `references/env-storefront.md`

Reviewer selection is a procedure the operator performs, not code
inside the profile: Claude checks first for every checking role, the
checker being the other Claude model from the writer, and each profile
states that rule, its same-vendor fallback and the one-run Codex
re-pin `references/quota.md` gates on `gsp quota`.

## Step 3 — launch, then wait once

Start every lane through `scripts/launch`. A lane started any other
way — a foreground call, a bare `&`, a tool-backgrounded command with
no status file — is a defect, because the tool call that started it
outlives neither the lane nor the session.

Wait exactly once per lane, on the status file `scripts/launch`
writes: a single bounded wait, or one backgrounded command that
notifies on exit. Never a loop over `sleep`, `tail`, `pgrep` or
`until` that spends a turn per iteration. That rule was bought at
1,398 poll turns and 371M context tokens in the fortnight to
2026-10-18 (ENS-GSP-SKILL-001 §2, retro row C7); it is not a style
preference. Details: `references/launch-and-wait.md`.

`gsp cockpit` reads what the lanes already wrote - lifecycle, health
and last progress per lane - and pings or wakes one. Details there too.

## Hard rules

1. **The round cap is not raised by an agent.** The default is the
   code's — `bin/gsp`'s `CASE_ROUND_CAP_DEFAULT`, owned by
   ENS-GSP-CONT-001 — and it is raised only through
   `GSP_CASE_ROUND_CAP` or the equivalent `--round-cap <n>` /
   `--round-cap-reason "<why>"` pair. Read the current value from
   `gsp help`. At the cap the owner decides; a round past it is an
   owner instruction, recorded as one. Reaching the cap with a
   `BLOCKER` or `MAJOR` still open is not a wait: record it in the
   report and move on to other work.
2. **A PR is merged only on an explicit READY at the current head.** A
   READY acknowledged against an earlier head is not a READY — the
   loop runs again when the head moves past the acknowledgement.
3. **A BLOCKER or MAJOR finding is never overruled by an operator.**
   It is fixed, or it becomes an owner finding.
4. **A writer writes only inside its own worktree.** No lane edits the
   checkout another lane reads `bin/gsp` from, and no lane runs
   `git checkout` there.
5. **The live install is never written except by
   `sync-goose-config --install`, run from a clean checkout of
   `origin/main`.** That covers `~/.local`, `~/.config/goose` and
   `~/.claude/skills`. The operator agent runs that command itself
   whenever the drift banner says the installed copy is behind: the
   owner's merge to `main` is the approval of what gets installed, and
   no second approval is withheld here. No lane writes the live
   install any other way.
6. **Another session's lanes, logs, status files and worktrees are
   never touched** — not killed, not cleaned, not read-and-acted-on.
   Two lanes that both run `impl` against one `GSP_MAIN` are
   staggered: the second starts only after the first worktree exists.
7. **A verdict or a gate is resolved by `gsp`'s own rules; the
   operator reports, it does not wait.** That covers every gate this
   skill names, the Skeptic's verdict foremost
   (ENS-GSP-SKEPTIC-001 §5.7, `OD-GSP-SKEPTIC-001-019`) — the gate an
   operating session meets most often — and generalises rules 1 and 5.

## Merge policy — this skill's own binding text

This section is binding here rather than by reference, because it is
the one rule an agent must not have to resolve a pointer to obey
(OD-GSP-SKILL-001-003).

- The default is **no merge**: open or push the PR, report it ready,
  stop.
- `agabuza/ensans-storefront` is **never** merged through this skill,
  under any instruction routed through it.
- An `agabuza/goose-config` PR may be merged only when the owner has
  granted **merge authority** for the current run, and then only
  through `scripts/merge-gate` and the command line it prints.
  `scripts/merge-gate` gates and prints; it never merges.
- Agents may iterate on `agabuza/goose-config` — spec PR, then
  implementation PR — to keep this skill current
  (OD-GSP-SKILL-001-004).

## Where the facts live

`references/pointers.md` holds the full list. The short form: flags and
variables are `gsp help`; open PRs are `gsp status`; remaining rung
budget is `gsp quota`; a loop's decisions are `gsp case <pr>`; open
owner findings are `gsp decide <pr>`; the queue is the Pulls page and
`gsp state live`; the register is `gsp decision index`; the house rules
are `specs/constitution.md`.

Neither is committed here (ENS-GSP-CFREE-001 FR-001): `gsp state write`
renders both under `$GSP_CACHE/state/`, and the gate run on a push to
main carries the register and `gsp spec map` in its job summary. Resolve
a document with `gsp spec path <id>`; check it with `gsp index check`.
