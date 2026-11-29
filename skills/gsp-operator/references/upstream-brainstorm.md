# The upstream brainstorm — hand-off into `gsp define`

Optional, and upstream of every entry point. It answers one situation:
the problem is not yet clear enough to state. An adversarial,
interactive challenge runs first, and `define` is handed what that
challenge settled. No entry point requires this, and a session that
skips it is still operating this skill correctly
(ENS-GSP-SKILL-001 §0.7).

It is a companion and not a gate: `gsp` runs its own adversarial step
either way - ask mode (`gsp skeptic --ask`, ENS-GSP-SKEPTIC-001 §5.13)
is the mandatory pre-drafting question and the lane asks it from
`define`, `specnew`, `specpr`, `feature` and a brief-only `impl`. So
this is for FORMING the brief, never for passing a check.

The challenge is google/elephant-goldfish-model's `egm-brainstorm`
skill, a Claude Code plugin. Its rules, its lenses and the structure of
the brief it writes are its own and are not restated here — read them
in `google/elephant-goldfish-model/skills/egm-brainstorm/SKILL.md`.
What follows is only the hand-off: four steps, and no fifth.

## 1. Install it once, in Claude Code

    claude plugin marketplace add google/elephant-goldfish-model
    claude plugin install egm@egm

The operator runs these. `sync-goose-config` does not install EGM and
no `install-manifest.txt` line names it: it is a plugin of the harness,
not a file of this repository (hard rule 5).

## 2. Brainstorm in the target repository

    /egm:egm-brainstorm <idea>

Run it from the checkout the feature lands in, so the challenge has
that code in front of it. The `/egm:` prefix is EGM's own.

## 3. Keep the brief out of every commit

EGM writes its brief, concepts_brief.md, to the working directory or
the harness's artifact directory. Run inside a checkout, that leaves an
untracked file at that checkout's root — one `git add -A` away from
being committed into a specification PR.

So before step 4 the brief is written, or moved, to a scratch path
outside `GSP_MAIN` and outside every worktree a lane reads — for
example `~/.cache/gsp-brainstorm/<feature>.md`. It is never staged and
never committed. No `.gitignore` entry is added, because the file is
not inside the repository at all.

## 4. Build the `define` input from the owner's sections only

Four of the brief's sections are the owner's own voice, and they are
what `define` is handed:

- `## Overview`
- `## Goals vs. Non-Goals`
- `## Alternatives Weighed`
- `## Key Decisions & Staging for Next Steps`

The brief's `## Analysis` section is not. It is the reviewer lenses'
objections — written in the same voice as the decisions, and placed
before them. Either leave it out of the input, or carry it in the input
under a heading reading exactly:

    Reviewer objections (not decisions)

Then hand that file over:

    gsp define @~/.cache/gsp-brainstorm/<feature>.md

## Why step 4 is the operator's and not the tool's

A writer role obeys its recipe. `define` runs `spec-write`, whose
narrative rule says a preference the owner stated *is* an answer, to be
recorded as an accepted owner decision (`recipes/spec-write.yaml`,
lines 61-65). Handed the brief entire, it records every objection under
`## Analysis` as an owner decision, and the failure is silent: the
document is well-formed, and nothing in it shows which voice a record
came from.

`gsp` gains no flag for this split. The writer has no way to tell the
two voices apart, and a flag that parsed another project's headings
would make EGM's artifact an input format `gsp` must keep working
(ENS-GSP-SKILL-001 §5). The brief is scratch either way: what the
corpus carries is the document `define` writes.

Read upstream 2026-11-10 — the two install lines and the `/egm:`
prefix from EGM's own README, the brief's headings and its
working-directory destination from the `egm-brainstorm` skill file
above. An upstream file can move; re-read it rather than trusting this
paragraph.
