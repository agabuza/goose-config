# Env profile — agabuza/goose-config

One flat block. One assignment per variable, each variable exactly
once, no dated override stacked on an earlier value and no inline shell
function: the current reviewer must be readable by eye. Source it, or
copy it into the lane's own env file and change the pins there.

Two subscriptions are live as of 2026-11-09: Claude (`claude-acp`) and
Codex (`chatgpt_codex`). The DashScope platform is gone, so the rungs
built on it are forced out here rather than left to a key probe.

The orchestrator's gate for this repository is `bash tests/run`
(`bin/gsp`'s gate table). No credential value appears here or anywhere
under `skills/` — `DASHSCOPE_API_KEY` is read from the environment or
Goose's keychain, and Claude and Codex use their own logins.

```bash
# which repository every lane targets
export GSP_REPO=agabuza/goose-config
# the checkout lanes take their worktrees from
export GSP_MAIN=$HOME/work/goose-config
# where review worktrees are parked, away from GSP_MAIN
export GSP_REVIEWS=$HOME/work/gsp-reviews-goose-config
# a cache of its own, so a storefront run cannot read this one's rows
export GSP_CACHE=$HOME/.cache/gsp-goose-config
# this repository's default branch is main, not dev
export GSP_SPEC_BASE=main
# the ref a gate baseline is compared against
export GSP_BASELINE_REF=origin/main
# the platform is gone: force its rungs out instead of probing a key
export GSP_DASHSCOPE=0
# a rung at a hard limit parks instead of silently swapping vendor
export GSP_ON_LIMIT=wait
# pinned rungs only: a failure stops rather than changing vendor
export GSP_NO_FALLBACK=1
# writer pins - frontier evidence research, vendor only (see below)
export GSP_SPEC_RESEARCH_PROVIDER=claude-acp
# writer pins - new-spec drafting, vendor only (see below)
export GSP_SPEC_DRAFT_PROVIDER=claude-acp
# writer pins - bounded refinement, vendor only (see below)
export GSP_SPEC_AUTHOR_PROVIDER=claude-acp
# writer pins - specification writer, this lane's Opus tier
export GSP_SPEC_WRITE_PROVIDER=claude-acp
export GSP_SPEC_WRITE_MODEL='claude-opus-5[1m]'
# writer pins - implementation, the role the 1M window is for
export GSP_IMPL_PROVIDER=claude-acp
export GSP_IMPL_MODEL='claude-opus-5[1m]'
# writer pins - fixer, same tier as the implementer it follows
export GSP_FIX_PROVIDER=claude-acp
export GSP_FIX_MODEL='claude-opus-5[1m]'
# reviewer pins - code review, the vendor the writer is not
export GSP_REVIEW_PROVIDER=chatgpt_codex
export GSP_REVIEW_MODEL=gpt-5.6-terra
# reviewer pins - document review, same vendor as code review
export GSP_SPEC_REVIEW_PROVIDER=chatgpt_codex
export GSP_SPEC_REVIEW_MODEL=gpt-5.6-terra
# reviewer pins - as-built verification, vendor only (see below)
export GSP_SPEC_VERIFY_PROVIDER=chatgpt_codex
# reviewer pins - post-READY amendment round
export GSP_AMEND_PROVIDER=chatgpt_codex
export GSP_AMEND_MODEL=gpt-5.6-terra
# the retro writes nothing in this repository (goose-config#23)
export GSP_RETRO=0
```

Four roles carry a provider pin and no model pin: research, drafting,
refinement and as-built verification. Their model override is the one
`bin/gsp` builds from the role name at run time rather than naming in
full, so the drift guard that keeps this profile honest cannot credit
it as read, and a pin written here would fail the gate. Those four take
their model from the recipe, which is Sonnet for the Claude writers and
Terra for the Codex checker — the vendor rule still holds for all four,
and it is the vendor rule that buys the independence.

## Reviewer selection

Claude writes, Codex reviews. The rule is the operator's, not the
profile's — the block above pins its steady state, and the operator
edits the *lane's* copy when a round has to deviate:

1. The reviewer is the vendor the writer is not: writers on
   `claude-acp`, checkers on `chatgpt_codex`/`gpt-5.6-terra`.
2. If the Codex circuit is cooling or its quota verdict is `hard`
   (see `quota.md`), the reviewer becomes the other model of the
   writer's own vendor — Opus-written work reviewed by Sonnet,
   Sonnet-written work by Opus — rather than waiting, and the round
   is labelled a same-vendor fallback where the run is recorded.
3. The reviewer is never the writer's identical model.

Rules 2 and 3 are OD-GSP-SKILL-001-007: the owner answered "fall back
to Claude rather than wait"; which Claude model, and the label, are the
delegated refinement. The guard that enforces rule 3 in code is
ENS-GSP-INDEP-001, a separate unit — here it is a rule a human follows.

Record each deviation where the run is recorded, not by stacking
another assignment onto this file. A profile committed in its
same-vendor fallback state fails the gate: rule 1 is the steady state.
