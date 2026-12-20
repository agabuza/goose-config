# gsp

`gsp` is a bash orchestrator over the Goose CLI. It takes a problem
statement to a reviewed specification PR, and then to a reviewed
implementation PR. Nothing merges without the owner.

## What this is

This repository is the shareable half of `~/.config/goose` — the
configuration, the recipes, and the `gsp` orchestrator built on them —
together with the specification corpus that governs all three. Every
change here, and in the storefront repository `gsp` also drives, is
written as a specification first and implemented against it second.

## The workflow in one line

Problem statement → Skeptic ask → specification PR → spec review
loop → owner merges → receipt → implementation PR → code review
loop → READY → owner merges.

In steps, each one a surface that exists:

1. A problem statement, as prose or a brief file.
2. The Skeptic ask runs before any drafting, and may answer that the
   thing should not be built at all.
3. `gsp specpr` opens the specification PR.
4. `gsp specreview` drives the spec review loop to READY.
5. The owner merges the specification PR — the first of the two
   merges, and the owner's act alone.
6. `gsp build-pr` writes a receipt recording the implementation state
   the chain reached, then opens the implementation PR.
7. `gsp review` and `gsp fix` drive the code review loop; `gsp loop`
   chains the two.
8. `gsp ready` reports READY, and the Skeptic gate screens that arm.
9. The owner merges the implementation PR.

## How it works

- An operator session, with the `gsp-operator` skill carrying the
  procedure.
- `bin/gsp`: bash, no daemon. Each run is a detached lane, with a
  supervisor beside it that outlives a kill of the lane's group.
- Deterministic Python helpers in `libexec/`, none of which makes a
  model call.
- Recipes in `recipes/`, one role prompt each, pinning a provider and
  a model or naming a cost tier.
- The Goose CLI as the agent runtime.
- State in GitHub PRs, the `specs/` corpus, and `$GSP_CACHE`.

## Providers ("clouds")

Four are configured in `config.yaml`: `chatgpt_codex`
(`gpt-5.6-sol`), `claude-acp` (`claude-opus-5[1m]`), `dashscope`
(`qwen3.8-max`) and `ollama` (`granite-agent`).

Nine recipes carry no provider/model pin. `recipes/probe.yaml` is
handed the rung it is testing, and the eight judging and summarising
recipes name the cost tier `claude-acp:LOW` and let the ladder pick the
rung from `libexec/models.json` (ENS-GSP-JUDGE-001 FR-007). Every other
recipe pins a provider and a model. The local `ollama`/`granite-agent`
tier carries the mechanical roles that are left - routing, triage,
comms and `gh` churn - and `config.yaml` routes every delegated
subagent there. Seven recipes pin
`chatgpt_codex` at rung 0; the two env profiles under
`skills/gsp-operator/references/` override all of them but
`spec-verify` and `spec-paraphrase` onto `claude-acp`. `dashscope` is
still enabled in `config.yaml` and still pinned by
`recipes/pr-review.yaml`, but both profiles set `GSP_DASHSCOPE=0`, so
it is gone from every lane rather than from the committed pins.

A recipe pin is only rung 0. A role walks its own rung ladder from
there, and the pre-flight quota check runs before each rung.

## Key points and wins

- Writer and checker are never the same model: the reviewer may not be
  the model that wrote what is under review.
- The guards run before any model call — the two spec-freeze stops,
  the pre-flight quota check, and the reviewer-independence filter.
- The Skeptic asks whether to build the thing at all, not how, and one
  blocking push-back stands against every PR.
- One specification and one receipt per change, both in the tree.
- `gsp metrics` and `gsp usage` report what the orchestrator costs on
  the machine it ran on. This page quotes no number from either.

## Set it up yourself

Prerequisites: `bash`, `git`, `python3` 3.9 or newer, the Goose CLI,
and an authenticated `gh`.

```bash
git clone https://github.com/agabuza/goose-config.git
cd goose-config
./sync-goose-config --install   # bin/gsp and libexec/ into ~/.local
# Copy the shell block of the env profile for this repository,
#   skills/gsp-operator/references/env-goose-config.md
# into ~/.gsp-env, then source it so every lane targets this repo:
source ~/.gsp-env
gsp help
gsp status
gsp define @notes.md
```

`sync-goose-config --install` is also the step after a goose-config PR
merges: cloning the repository does not install the orchestrator, and
a merged PR does not reach this host until that command has run.
[`INSTALL.md`](INSTALL.md) lists every file it copies, with the mode
and the destination of each.

## Where to read more

- [`docs/REFERENCE.md`](docs/REFERENCE.md) — the operational manual:
  the routing rules, every command, the gotchas and the measurements.
- [`INSTALL.md`](INSTALL.md) — what is installed, where, and with
  which mode.
- [`specs/README.md`](specs/README.md) — the specification corpus, its
  house rules and the open-decisions register.
- [`specs/constitution.md`](specs/constitution.md) — the hard rules
  every PR in either repository is held to.
