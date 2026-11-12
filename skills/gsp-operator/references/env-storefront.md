# Env profile — agabuza/ensans-storefront

One flat block, read the same way as the goose-config profile: one
assignment per variable, each variable exactly once, no stacked dated
override and no inline shell function.

These are the orchestrator's own defaults made explicit. Writing them
down is the point: a lane that relies on a default cannot be read back
from its env file, and the storefront checkout lives on a Windows
drive whose path is easy to get wrong by hand.

Two subscriptions are live as of 2026-11-09: Claude (`claude-acp`) and
Codex (`chatgpt_codex`). The DashScope platform is gone, so every rung
and every reviewer pin that rested on it has left this profile.

This repository is **never** merged through this skill
(OD-GSP-SKILL-001-003). Its gate list is the pnpm default
`bin/gsp` holds, not this repository's `bash tests/run`. No credential
value appears here; `DASHSCOPE_API_KEY` is read from the environment or
Goose's keychain.

```bash
# which repository every lane targets
export GSP_REPO=agabuza/ensans-storefront
# the checkout lanes take their worktrees from
export GSP_MAIN=/mnt/c/Users/gabuz/projects/ensans-storefront
# review worktrees, parked beside the main checkout and not inside it
export GSP_REVIEWS=/mnt/c/Users/gabuz/projects/ensans-prs
# the default cache, kept separate from the goose-config one
export GSP_CACHE=$HOME/.cache/gsp
# the storefront integrates on dev, not main
export GSP_SPEC_BASE=dev
# the ref a gate baseline is compared against
export GSP_BASELINE_REF=origin/dev
# the platform is gone: force its rungs out instead of probing a key
export GSP_DASHSCOPE=0
# a rung at a hard limit swaps vendor rather than parking the lane
export GSP_ON_LIMIT=swap
# the ladder stays on: a product lane should not stop on one vendor
export GSP_NO_FALLBACK=0
# writer pins - frontier evidence research, vendor only (see below)
export GSP_SPEC_RESEARCH_PROVIDER=claude-acp
# writer pins - new-spec drafting, vendor only (see below)
export GSP_SPEC_DRAFT_PROVIDER=claude-acp
# writer pins - bounded refinement, vendor only (see below)
export GSP_SPEC_AUTHOR_PROVIDER=claude-acp
# writer pins - specification writer, this lane's Sonnet tier
export GSP_SPEC_WRITE_PROVIDER=claude-acp
export GSP_SPEC_WRITE_MODEL='claude-sonnet-5[1m]'
# writer pins - implementation, the tier a product lane can afford
export GSP_IMPL_PROVIDER=claude-acp
export GSP_IMPL_MODEL='claude-sonnet-5[1m]'
# writer pins - fixer, same tier as the implementer it follows
export GSP_FIX_PROVIDER=claude-acp
export GSP_FIX_MODEL='claude-sonnet-5[1m]'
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
# the retro is wanted here, unlike in goose-config
export GSP_RETRO=1
```

Pinning every checker to `gpt-5.6-terra` moves this lane's code review
off the frontier seat it was designed for onto the standard tier. That
is the owner's decision, not a defect to report.

Four roles carry a provider pin and no model pin: research, drafting,
refinement and as-built verification. Their model override is the one
`bin/gsp` builds from the role name at run time rather than naming in
full, so the drift guard that keeps this profile honest cannot credit
it as read, and a pin written here would fail the gate. Those four take
their model from the recipe, which is already this lane's own tier.

## Reviewer selection

Claude writes, Codex reviews. The rule is the operator's, not the
profile's — the block above pins its steady state, and the operator
edits the *lane's* copy when a round has to deviate:

1. The reviewer is the vendor the writer is not: writers on
   `claude-acp`, checkers on `chatgpt_codex`/`gpt-5.6-terra`.
2. If the Codex circuit is cooling or its quota verdict is `hard`
   (see `quota.md`), the reviewer becomes the other model of the
   writer's own vendor — Sonnet-written work reviewed by Opus —
   rather than waiting, and the round is labelled a same-vendor
   fallback where the run is recorded.
3. The reviewer is never the writer's identical model.

Rules 2 and 3 are OD-GSP-SKILL-001-007: the owner answered "fall back
to Claude rather than wait"; which Claude model, and the label, are the
delegated refinement. The guard that enforces rule 3 in code is
ENS-GSP-INDEP-001, a separate unit — here it is a rule a human follows.

Record each deviation where the run is recorded, not by stacking
another assignment onto this file. A profile committed in its
same-vendor fallback state fails the gate: rule 1 is the steady state.
