# Env profile — agabuza/goose-config

One flat block. One assignment per variable, each variable exactly
once, no dated override stacked on an earlier value and no inline shell
function: the current reviewer must be readable by eye. Source it, or
copy it into the lane's own env file and change the pins there.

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
# DashScope rungs in: discounted off-peak capacity is worth having
export GSP_DASHSCOPE=1
# a rung at a hard limit parks instead of silently swapping vendor
export GSP_ON_LIMIT=wait
# pinned rungs only: a failure stops rather than changing vendor
export GSP_NO_FALLBACK=1
# writer pins - specification author
export GSP_SPEC_WRITE_PROVIDER=claude-acp
export GSP_SPEC_WRITE_MODEL='claude-opus-5[1m]'
# writer pins - implementation
export GSP_IMPL_PROVIDER=claude-acp
export GSP_IMPL_MODEL='claude-opus-5[1m]'
# writer pins - fixer
export GSP_FIX_PROVIDER=claude-acp
export GSP_FIX_MODEL='claude-opus-5[1m]'
# reviewer pins - code review, a different vendor from the writer
export GSP_REVIEW_PROVIDER=chatgpt_codex
export GSP_REVIEW_MODEL=gpt-5.6-terra
# reviewer pins - document review, same vendor as code review
export GSP_SPEC_REVIEW_PROVIDER=chatgpt_codex
export GSP_SPEC_REVIEW_MODEL=gpt-5.6-terra
# reviewer pins - post-READY amendment round
export GSP_AMEND_PROVIDER=chatgpt_codex
export GSP_AMEND_MODEL=gpt-5.6-terra
# the retro writes nothing in this repository (goose-config#23)
export GSP_RETRO=0
```

## Reviewer alternation

Two reviewer vendors alternate here: `chatgpt_codex` and `claude-acp`.
The rule is the operator's, not the profile's — the block above pins
one of them, and the operator switches the pin:

- Take the two vendors in turn, one per review lane.
- A vendor whose circuit is cooling, or whose quota verdict is `hard`,
  is skipped for the other.
- When neither alternative is better off, stay on the vendor already
  pinned rather than waiting (see `quota.md`).
- The writer vendor is never also the reviewer vendor in the same
  round; independence is the point of the pin.

Record each switch where the run is recorded, not by stacking another
assignment onto this file.
