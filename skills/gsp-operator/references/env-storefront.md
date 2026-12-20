# Env profile — agabuza/ensans-storefront

One flat block, read the same way as the goose-config profile: one
assignment per variable, each variable exactly once, no stacked dated
override and no inline shell function.

These are the orchestrator's own defaults made explicit. Writing them
down is the point: a lane that relies on a default cannot be read back
from its env file. All three paths are on the Linux filesystem on
purpose: a checkout on the Windows drive (`/mnt/c`, 9p) made `pnpm test`
time out in review worktrees (measured 2026-12-13: 111 s there against
9 s here).

Two subscriptions are live as of 2026-11-09: Claude (`claude-acp`) and
Codex (`chatgpt_codex`). The DashScope platform is gone, so every rung
and every checker pin that rested on it has left this profile. Since
2026-11-25 Claude checks first for every checking role here too
(`OD-GSP-SKILL-001-008`, extended to this lane on the same date).

This repository is **never** merged through this skill
(OD-GSP-SKILL-001-003). Its gate list is the pnpm default
`bin/gsp` holds, not this repository's `bash tests/run`. No credential
value appears here; `DASHSCOPE_API_KEY` is read from the environment or
Goose's keychain.

```bash
# which repository every lane targets
export GSP_REPO=agabuza/ensans-storefront
# the checkout lanes take their worktrees from
export GSP_MAIN=$HOME/work/repos/ensans-storefront
# where lanes park their worktrees, the dirname of GSP_MAIN made explicit
export GSP_WORKTREES=$HOME/work/repos
# review clones, one per PR, outside the checkout and its worktrees
export GSP_REVIEWS=$HOME/work/ensans-prs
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
# checker pins - code review, the other Claude model from the writers
export GSP_REVIEW_PROVIDER=claude-acp
export GSP_REVIEW_MODEL='claude-opus-5[1m]'
# checker pins - document review, the same rule as code review
export GSP_SPEC_REVIEW_PROVIDER=claude-acp
export GSP_SPEC_REVIEW_MODEL='claude-opus-5[1m]'
# checker pins - as-built verification, the one named exception: its
# recipe pins Codex, and a provider override that disagrees with the
# recipe's own model asks goose run for a pair models.json lacks
export GSP_SPEC_VERIFY_PROVIDER=chatgpt_codex
# checker pins - post-READY amendment round, both -amendment recipes
export GSP_AMEND_PROVIDER=claude-acp
export GSP_AMEND_MODEL='claude-opus-5[1m]'
# checker pins - the Skeptic's one push-back round, named here for the
# first time by OD-GSP-SKILL-001-008
export GSP_SKEPTIC_PROVIDER=claude-acp
export GSP_SKEPTIC_MODEL='claude-opus-5[1m]'
# checker fallback - code review, the writers' own model (see below)
export GSP_REVIEW_FALLBACK_PROVIDER=claude-acp
export GSP_REVIEW_FALLBACK_MODEL='claude-sonnet-5[1m]'
# checker fallback - document review, the writers' own model
export GSP_SPEC_REVIEW_FALLBACK_PROVIDER=claude-acp
export GSP_SPEC_REVIEW_FALLBACK_MODEL='claude-sonnet-5[1m]'
# checker fallback - as-built verification, unchanged by the 2026-11-25
# amendment because its rung 0 is still Codex
export GSP_SPEC_VERIFY_FALLBACK_PROVIDER=claude-acp
export GSP_SPEC_VERIFY_FALLBACK_MODEL='claude-opus-5[1m]'
# checker fallback - post-READY amendment round, the writers' own model
export GSP_AMEND_FALLBACK_PROVIDER=claude-acp
export GSP_AMEND_FALLBACK_MODEL='claude-sonnet-5[1m]'
# checker fallback - the owner-facing paraphrase check, which keeps its
# pre-amendment swapped tier (see below)
export GSP_PARAPHRASE_FALLBACK_PROVIDER=claude-acp
export GSP_PARAPHRASE_FALLBACK_MODEL='claude-opus-5[1m]'
# checker fallback - the Skeptic, the writers' own model
export GSP_SKEPTIC_FALLBACK_PROVIDER=claude-acp
export GSP_SKEPTIC_FALLBACK_MODEL='claude-sonnet-5[1m]'
# the retro is wanted here, unlike in goose-config
export GSP_RETRO=1
```

Pinning `pr-review` to Opus rather than to the Codex frontier seat
`reviewer_pair` was designed for is the 2026-11-25 decision's cost on
this lane, not a defect to report. The seat it used to hold is reached
now only by a rule-3 re-pin.

Four roles carry a provider pin and no model pin: research, drafting,
refinement and as-built verification. Their model override is the one
`bin/gsp` builds from the role name at run time rather than naming in
full, so the drift guard that keeps this profile honest cannot credit
it as read, and a pin written here would fail the gate. Those four take
their model from the recipe, which is already this lane's own tier for
the three Claude writers and Terra for the Codex `spec-verify` rung.
The Skeptic is not one of them: `GSP_SKEPTIC_PROVIDER` and
`GSP_SKEPTIC_MODEL` are both named in full by the code, so both halves
are pinned above.

The six `_FALLBACK_` pairs carry **both** halves each —
`GSP_SPEC_VERIFY_FALLBACK_MODEL` included, where the steady-state pin
above is provider-only. A fallback rung has to be an exact
`provider/model` because the guard's identical test is on that exact
string, and `bin/gsp` names all twelve literally
(`indep_fallback_vars`), so the drift guard does credit them as read.
`GSP_SKEPTIC_FALLBACK_*` is the sixth, added with the Skeptic's row in
ENS-GSP-INDEP-001 FR-020/FR-024 v1.0.8: the Skeptic is a checking role,
so a lane that parks it is the same defect the other five close.

## Reviewer selection

Claude checks first, for every checking role
(`OD-GSP-SKILL-001-008`, which folds in `OD-GSP-SKILL-001-007`'s
earlier answer on *which* Claude model). The rule is the operator's,
not the profile's — the block above pins its steady state, and the
operator edits the *lane's* copy when one run has to deviate:

1. The checker is the other Claude model from the writer. Here the
   writers are Sonnet, so every checking role is pinned Opus. Every
   checking round is therefore same-vendor by construction, and
   ENS-GSP-INDEP-001 FR-014 labels it a same-vendor fallback whether
   the rung that served was the committed checker pin or its named
   fallback.
2. The fallback is the writer's own model — Sonnet here — and it
   serves only a PR a different model wrote. Against this lane's own
   Sonnet branches it is the identical model, which
   ENS-GSP-INDEP-001 FR-016 drops as an identical rung, leaving the
   pinned Opus checker as the only rung; the pair is written down
   anyway because a branch another model wrote is the case it exists
   for. The six `GSP_*_FALLBACK_PROVIDER`/`_MODEL` pairs in the block
   above are what implement it (ENS-GSP-INDEP-001 FR-020/FR-024):
   each names one extra rung, appended last to that checking role's
   rung list. This lane keeps `GSP_NO_FALLBACK=0` and
   `GSP_ON_LIMIT=swap`, so the ladder already runs and the named rung
   is the one an operator can read back (FR-022).
3. Codex is never the default. An operator MAY re-pin one checking
   role's `_PROVIDER`/`_MODEL` pair to `chatgpt_codex` for one run,
   but only after `gsp quota` shows that exact rung `ok`, and only in
   the lane's own copy of this block — the procedure is `quota.md`'s.

Two roles cannot follow rule 1 and are named rather than left as a gap.
`spec-verify` keeps its provider-only Codex pin, matching its own
recipe's pin, because moving rung 0 means moving the recipe's own model
too; only its fallback pair is Claude. `spec-paraphrase` has no
env-settable pin of either kind — `gsp paraphrase` calls it with no
override — so rung 0 is always its recipe's Codex pin, and
`GSP_PARAPHRASE_FALLBACK_*` keeps its pre-amendment swapped tier
rather than rule 2's writer's-own-model value, because the branch it
checks is normally the writer's own and a writer's-own-model fallback
there would be the identical rung FR-016 drops.

Rule 1 is never the writer's identical model, and rule 3 is the only
way a Codex rung enters a committed round. Enforcing "never the
identical model" in code remains ENS-GSP-INDEP-001 FR-016's, and it
reaches every checking role FR-008's closed list covers — the Skeptic
included, because `INDEP_CHECKING_ROLES` in `bin/gsp` names `skeptic`
(`bin/gsp:1826`; the implementing PR that document's §4.4 deferred
landed on 2026-11-26). No checking role's rule 2 is followed by hand.

Record each deviation where the run is recorded, not by stacking
another assignment onto this file. A profile committed with a checking
role pinned to `chatgpt_codex` other than `spec-verify` fails the
gate: rule 1 is the steady state.
