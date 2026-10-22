# Env profile — agabuza/ensans-storefront

One flat block, read the same way as the goose-config profile: one
assignment per variable, each variable exactly once, no stacked dated
override and no inline shell function.

These are the orchestrator's own defaults made explicit. Writing them
down is the point: a lane that relies on a default cannot be read back
from its env file, and the storefront checkout lives on a Windows
drive whose path is easy to get wrong by hand.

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
# DashScope rungs in: the discounted off-peak rungs are the cheap ones
export GSP_DASHSCOPE=1
# a rung at a hard limit swaps vendor rather than parking the lane
export GSP_ON_LIMIT=swap
# the ladder stays on: a product lane should not stop on one vendor
export GSP_NO_FALLBACK=0
# writer pins - specification author
export GSP_SPEC_WRITE_PROVIDER=claude-acp
export GSP_SPEC_WRITE_MODEL='claude-sonnet-5[1m]'
# writer pins - implementation
export GSP_IMPL_PROVIDER=claude-acp
export GSP_IMPL_MODEL='claude-sonnet-5[1m]'
# writer pins - fixer
export GSP_FIX_PROVIDER=claude-acp
export GSP_FIX_MODEL='claude-sonnet-5[1m]'
# reviewer pins - code review, a different vendor from the writer
export GSP_REVIEW_PROVIDER=dashscope
export GSP_REVIEW_MODEL=deepseek-v4-pro-0813
# reviewer pins - document review, same vendor as code review
export GSP_SPEC_REVIEW_PROVIDER=dashscope
export GSP_SPEC_REVIEW_MODEL=deepseek-v4-pro-0813
# reviewer pins - post-READY amendment round
export GSP_AMEND_PROVIDER=dashscope
export GSP_AMEND_MODEL=deepseek-v4-pro-0813
# the retro is wanted here, unlike in goose-config
export GSP_RETRO=1
```

## Reviewer alternation

Two reviewer vendors alternate here: `dashscope` and `chatgpt_codex`.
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
