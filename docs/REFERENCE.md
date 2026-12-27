# Model routing — Codex tiers replace Muse (2026-09-23)

**Two vendors, since 2026-11-09 — and Claude checks first for every
checking role, since 2026-11-25.** Two subscriptions are live: Claude
(`claude-acp`) and Codex (`chatgpt_codex`); the DashScope platform is
gone. Writers and checkers both run on Claude, the checker being the
other Claude model from the writer, so a checking round is same-vendor
by construction and is recorded as a same-vendor fallback either way
(`OD-GSP-SKILL-001-008` — Codex session capacity was the repeated
bottleneck). `chatgpt_codex` stays reachable two ways and neither is a
default: `spec-verify`'s rung 0, pinned in that recipe, and an
operator's one-run re-pin of one checking role, gated on `gsp quota`
showing that exact rung `ok`. The fallback mechanism is one named rung
per checking role, `GSP_<ROLE>_FALLBACK_PROVIDER`/`_MODEL`, set in the
two env profiles below (ENS-GSP-INDEP-001 FR-020/FR-024), so the claim
is traceable to a committed setting rather than to an operator's hand-
written night env. The current pins live in the two env profiles,
not in this file: `skills/gsp-operator/references/env-goose-config.md`
(Opus writers, Sonnet checkers) and
`skills/gsp-operator/references/env-storefront.md` (Sonnet writers,
Opus checkers). The committed recipe defaults for `spec-author`,
`spec-draft` and `docs` follow the same rule. Everything below this
note is a dated record of earlier routing — including the two-seat
round-robin rotation and the Peer tier it names, both now history.

Muse was removed on 2026-09-23 (subscription ended): no Muse provider, rung,
review seat, credential loader or provenance bookkeeping remains in `gsp`, the
recipes or `config.yaml`. Codex fills the positions Muse held, by tier:

| Codex model | Tier | Where it now sits |
|---|---|---|
| `gpt-5.6-sol` | frontier | `pr-review` rung 0 in the review rotation; first fallback for `impl`, `research`, `spec-research` (before DashScope `qwen3.8-max`) |
| `gpt-5.6-terra` | standard | `spec-review`/`spec-verify` rotation seat; autotier for small round-2+ reviews; second rung for `pr-fix`, `spec-write`, `spec-author`, `docs` |
| `gpt-5.6-luna` | economy | third rung for `pr-fix`, `spec-write`, `spec-author`, `docs` (cheaper than a frontier rung for bounded, re-reviewed work); first fallback for local roles |

Review rotation (`balanced_rungs`) is now two seats, Codex and DashScope
DeepSeek, alternating round-robin per recipe; the reviewer-independence rule
is unchanged (a reviewer is never the author's model family).

---

# Goose setup - four-tier, token-optimised

Configured 2026-08-27. Goose 1.47.0.

**2026-08-29:** the Claude tier moved from `claude-fable-5[1m]` to
**`claude-opus-5[1m]`**, the latest Opus. The `[1m]` suffix is kept
deliberately — the whole reason Claude sits on the implementer roles rather
than the reviewer ones is the 1M context window (see "Why this way round"), so
dropping the suffix would quietly invert the design. Verified live: the session
banner reads `claude-acp claude-opus-5[1m]` and the model identifies as Claude
Opus 5.

## The routing rule

| Tier      | Runs on                        | Cost        | Used for |
|-----------|--------------------------------|-------------|----------|
| **Heavy** | Codex ACP (`gpt-5.6-sol`) - default | cloud tokens | writing code, deep research, documentation |
| **Heavy+**| Claude ACP (`claude-opus-5[1m]`) | cloud tokens | 1M-context research, planning, first-push implementation |
| **Standard** | Claude ACP (`claude-sonnet-5[1m]`) | cloud tokens | fixing and spec-writing — roles an independent reviewer checks |
| **Peer** | DashScope (`deepseek-v4-pro`, `qwen3.8-max`, `glm-5.2`) | pay-per-token | PR review; 1M-context implementation; spec authoring and fixing |
| **Judge** | Claude `claude-acp:LOW` | plan quota | judging, summarising |
| **Cheap** | Ollama `granite-agent` | free | routing, triage, comms |

**The Peer tier is assigned by fit, not by what is left (2026-09-15).** It used
to sit at the bottom of every ladder as a floor — see "Why the DashScope floor
exists" below, which is still true about *why the rung survives a spent
subscription*, and no longer true about *where it sits*. Three roles now lead
with it:

| Role | Rung 1 | Why this model, not a cheaper seat |
|---|---|---|
| `pr-review` | `deepseek-v4-pro` | Review here is audit-against-a-checklist over a bounded diff, and this is a **third vendor** — so the reviewer is cross-vendor from both implementer tiers by construction rather than by luck |
| `spec-author`, `docs` | `glm-5.2` | Finding-by-finding refinement against supplied findings, 202k ctx. Puts the author on a different vendor from the Codex-led reviewer |
| `impl`, `research` | `qwen3.8-max` at rung 2 | "Why this way round" says the implementer needs the window; at 1M ctx this is an **equal on that axis**, ranked behind Opus rather than beneath it |

`glm-5.2` was served by the provider but named in **no** ladder at all before
this, and `gsp probe` never tested it. Both fixed.

### Reviewers alternate vendors 50/50 (2026-09-15)

"Leads the ladder" and "actually gets used" are different things. Rung 0 comes
from the recipe's pin, so a reviewer role pinned to one vendor used that vendor
on **every** round and the other only once the first was spent — a fallback
relationship wearing a peer's label. The two checking roles now alternate per
invocation via a counter in `$GSP_CACHE/rr-<recipe>.count`:

| Role | odd invocation | even invocation |
|---|---|---|
| `pr-review` | `chatgpt_codex/gpt-5.6-sol` | `dashscope/deepseek-v4-pro` |
| `spec-review`, `spec-verify` | `chatgpt_codex/gpt-5.6-terra` | `dashscope/deepseek-v4-pro` |

Measured over 10 invocations each: 5/5 both ways. Round-robin rather than a
coin flip — over the handful of rounds a PR actually gets, a random streak is
indistinguishable from the old fixed behaviour, and the point is measurable
parity, not expected parity. The vendor **not** picked sits immediately behind
the leader, so a spent window still finishes the round. An explicit
`GSP_*_PROVIDER`/`_MODEL` still wins outright, which is what keeps the
independence pins working. With no key, Codex leads and DashScope is not
offered at all.

### Redirection to Alibaba when Codex or Claude hit quota

`gsp`'s ladder is the repository's **only** routing authority. Goose's
provider-level `fallback_provider`/`fallback_model` keys were removed from
`config.yaml` because they were never the layer actually redirecting a run:
`goose_run` passes the ladder's chosen rung as an explicit `--provider`/
`--model` CLI flag on every `goose run` call (`bin/gsp:1138-1139`,
`bin/gsp:1144-1145`), and an explicit flag always wins (the
`GSP_*_PROVIDER`/`_MODEL` rule above). A second, independent layer could only
disagree with the ladder (issue #34), and it was never the one actually
redirecting a run. `classify_out` maps a spent window to `quota`, and
`GSP_ON_LIMIT` defaults to `swap`, so the ladder steps to the next rung
immediately; the 30-minute `GSP_WAIT_MAX` that `build`/`loop`/`specloop` set
applies **only** when `$n -eq ${#rungs[@]}` — the last rung — so waiting is
what happens after the whole ladder is spent, never instead of swapping.

Every role reaches a DashScope rung by **rung 2** at the latest. `pr-fix` and
`spec-write` were moved ahead of both remaining subscription tiers for this
reason: quota failures **cluster** rather than arrive singly — on 2026-09-07
`impl` lost opus, sol and sonnet inside twenty seconds, and on 2026-09-14
Luna, Sonnet and Terra all refused a `spec-author` round that
`dashscope/qwen3.8-flash` then completed. Walking two spent tiers to reach the
one rung that is never capped is latency bought for nothing.

**Duplicate rungs are now collapsed.** Rung 0 is the literal `"|"` placeholder
when the caller passes no pin, so it resolves to the recipe's own model — which
was frequently the same model the ladder listed next, invisibly: `impl` ran
opus then opus, `spec-author` and `docs` ran glm-5.2 then glm-5.2. A quota
refusal therefore spent the next rung re-asking the model that had just
refused, delaying the redirect by a whole rung.

**A missing key is now decided once, not per role.** `dashscope_configured()`
drops every DashScope rung when `DASHSCOPE_API_KEY` is absent, so an
unconfigured plan costs zero failed calls and the promotion above activates by
itself the day the key exists. This matters more now that these models lead
ladders: a missing key classifies as `fail` (step down) only by accident of
wording, and the day anyone maps `missing required key` to `auth` — which is
what it is — a rung-1 DashScope would **abort the whole ladder**, because
`auth` deliberately returns rather than swaps. Override with `GSP_DASHSCOPE=1`
when the key lives in Goose's keychain rather than the environment, or
`GSP_DASHSCOPE=0` to force the rungs out.

> **Caveat worth knowing before you set the key.** With DashScope at rung 1, a
> *wrong* key is not a soft failure: `invalid_api_key` classifies as `auth`,
> and `auth` returns rather than swapping, so `pr-review` and `spec-author`
> would hard-fail instead of falling back. That is the existing design's
> deliberate choice — "swapping would just hide it" — and it is the right one,
> but it is louder at rung 1 than it was at rung 3. Run `gsp probe` once after
> setting the key.

### Specification model ladder (2026-08-29)

After evidence search, specification work no longer defaults to frontier
models. The shell and Granite prepare bounded evidence; Luna performs
finding-by-finding refinement; Terra drafts, verifies and reviews the delta.
Opus/Sol are reserved for research, milestone review and an explicit
`NEEDS_FRONTIER` packet: scope, precedence, adoption, missing evidence,
unsatisfiability, owner decisions, or architectural ambiguity.

| Spec role | Default | Override |
|---|---|---|
| Research | Claude Opus 1M | `GSP_SPEC_RESEARCH_PROVIDER` / `_MODEL` |
| New draft | Codex Terra | `GSP_SPEC_DRAFT_PROVIDER` / `_MODEL` |
| Iteration author | Codex Luna | `GSP_SPEC_AUTHOR_PROVIDER` / `_MODEL` |
| As-built verification | Codex Terra | `GSP_SPEC_VERIFY_PROVIDER` / `_MODEL` |
| Independent delta review | Codex Terra | `GSP_SPEC_REVIEW_PROVIDER` / `_MODEL` |

For cross-provider independence, set either author or reviewer to
`claude-sonnet-5[1m]` — the Sonnet identifier exposed by `claude-acp`, verified
against the live provider on 2026-08-31 (both `claude-sonnet-5` and the `[1m]`
variant resolve; the `[1m]` form is the one this configuration uses). The reviewer must not be the model that authored the
change. Frontier models are explicit overrides, not iteration defaults:

    GSP_SPEC_AUTHOR_PROVIDER=chatgpt_codex GSP_SPEC_AUTHOR_MODEL=gpt-5.6-terra gsp specloop 52

`gsp specloop` takes only the PR number. It persists a per-PR checkpoint at
`~/.cache/gsp/specloop-pr<PR>.state`, including the current author/review phase,
review round and pushed SHA. Re-running `gsp specloop 52` therefore skips an
author call when the preceding run already pushed its work but died during
review. By default it continues until `READY` or an actionable failure; set
`GSP_SPECLOOP_MAX=<n>` only when an unattended invocation needs a spending cap.

The complete live transcript is both printed in the invoking terminal and
appended to `~/.cache/gsp/specloop-pr<PR>.log`. `RDR` lines expose the wrapper's
resume evidence, phase transitions and spend decisions; findings and agent
output, including Goose's normally suppressed startup/prompt/tool preamble, are
streamed in full. These are operational decision records, not hidden model
chain-of-thought.
    GSP_SPEC_REVIEW_PROVIDER=chatgpt_codex GSP_SPEC_REVIEW_MODEL=gpt-5.6-sol gsp specreview 52

Everything delegated through the `delegate` tool runs on the **local** model
(`GOOSE_SUBAGENT_PROVIDER: ollama`), so grunt work inside a cloud session is free.

## Commands

Local tier (free) - via the `gsl` wrapper, which reads the content for you:

    gsl validate   <file> <criteria>            pass/fail per criterion
    gsl crosscheck <claims-file> <truth-file>   drift between a doc and the source
    gsl repl       <file> [focus]               analyse a log / output file
    gsl repl -c    <command> [focus]            run a command, analyse its output
    gsl comms      <file> [audience] [format]   draft a status update / summary
    gsl gh         <gh-command> <task>          run a gh query, digest the result

Heavy tier (cloud):

    goose run --recipe research --params question="..." --params scope=.
    goose run --recipe docs     --params target="src/foo.py" --params outfile=DOC.md

Interactive session (defaults to Codex, smart_approve):

    goose session

## The local model: how `granite-agent` was chosen

`granite-agent` is `granite4.1:8b` with `num_ctx 16384` baked in (see below).
It replaced `qwen2.5-coder:14b`, which faked tool calls by printing JSON into
message content.

Two candidates were pulled and tested head-to-head:

| Test | ornith:9b | granite4.1:8b |
|---|---|---|
| Native `tool_calls` (raw API, 3 tools) | PASS all 4 | PASS all 4 |
| Correct tool among distractors | PASS | PASS |
| Multi-turn (tool result fed back) | PASS | PASS |
| Restraint (no tool needed) | PASS | PASS |
| **Real Goose session (14 tools)** | **FAILED** - invented tool names (`execute`, `read`), 120s stream stall, hallucinated an unrelated "personal finance manager" task | **PASSED** - used real tools, no hallucination |
| gh task / fs task time | 215s / 151s | 90s / 32s |
| Cross-check digest (same input) | - | 67s vs qwen's 262s, identical verdicts |

Lesson: a clean 3-tool probe proves nothing. `ornith` passed every isolated
tool test and then collapsed under Goose's real 14-tool payload. Always test
inside the actual harness.

`ornith:9b` was tested and removed.

### granite4.2:8b - tested and rejected (2026-08-27)

4.2 is newer than 4.1 and was evaluated after the fact. It passes tool calling
(all 4 probe tests native, both thinking modes) but FAILS structured output,
which is the whole job of this tier: asked for a 4-row verdict table it rambled
for 5150 tokens about one criterion with `think=0`, and produced a bracketed
run-on with `think=1`. Granite 4.1 returns the correct 4-row table every run in
185 tokens. Newer version, worse fit - 4.1 stays.

Incidental: for thinking-capable models, `think=1` is *cleaner* than `think=0`,
because reasoning goes to a separate field instead of bleeding into content.

## Why the local recipes are still tool-free

Even `granite4.1:8b` is unreliable at *autonomous multi-step* tool loops: when a
`gh` command failed on a bad flag it stopped and asked for help rather than
retrying, and when pushed to self-correct it dropped to printing suggested
commands instead of running them.

So the division of labour is: **the shell fetches, the model digests.** `gsl`
runs the `gh`/file/command work itself - deterministic, exact, free - and the
local recipes declare `extensions: []` to strip the tool surface entirely. The
model only does what an 8B is reliably good at: reading text and reporting.

Delegation *does* now work for single, explicit steps - a `delegate` call
telling the subagent to run one named command executes locally and returns
correct data (verified against live GitHub). Keep delegated tasks to one
well-specified step; don't expect it to figure out a CLI on its own.

## Context: the silent-truncation trap

Ollama's default context is ~4K regardless of what the model supports. Sending
40,672 chars produced a `prompt_eval_count` of only 2050 - the input was
silently truncated and the model saw only the **tail**. Nothing errors; you just
get a confident answer based on part of the data.

Fix: `granite-agent` is a custom model with `num_ctx 16384` baked in via a
Modelfile, so it applies no matter which client connects (Goose does not send
`num_ctx`). Verified: the same 40k input now evaluates all 9086 tokens and the
model sees both the first and last line.

Sizing on the 8GB RTX 4060: 32768 ctx -> 11GB, 44% on CPU. 16384 -> 8.2GB,
76% GPU. 12288 -> 7.5GB, 83% GPU. 16384 was chosen for headroom. To change it:

    printf 'FROM granite4.1:8b\nPARAMETER num_ctx 12288\n' > Modelfile
    ollama create granite-agent -f Modelfile

`gsl` caps injected content at 40000 chars (`GSL_MAXCHARS`, ~10k tokens) to stay
inside that window, and warns on stderr when it truncates.

## Token controls in config.yaml

- `GOOSE_AUTO_COMPACT_THRESHOLD: 0.6` - compact at 60% of context, not the default.
- `GOOSE_TOOL_PAIR_SUMMARIZATION: true` - old tool call/response pairs become summaries.
- `GOOSE_MAX_TOOL_RESPONSE_SIZE: 20000` - bigger tool output spills to a temp file
  the agent reads on demand instead of landing in context. (Verified: output over
  the cap is "written to" a file.)
- `GOOSE_CLI_MIN_PRIORITY: 0.2` - terminal noise only, not tokens.
- Extensions kept deliberately small - every enabled extension costs tool-schema
  tokens on every turn. `code_execution`, `orchestrator` and `apps` are off.
  `summarize` and `analyze` are on: they are the cheap way to read a codebase.

## Gotchas found during setup

- **Headless runs need `GOOSE_MODE=auto`.** The global mode is `smart_approve`,
  which is right for interactive use but hard-fails in `goose run`. `gsl` sets
  `auto` itself. For your own headless runs, prefix `GOOSE_MODE=auto`.
- **Do not set `GOOSE_TOOLSHIM` globally.** It fires on the cloud path too and
  burns an extra local call per turn. Not needed - local subagents call tools
  fine without it - `granite-agent` emits native `tool_calls`, so the shim is
  now redundant (it existed only for qwen2.5-coder, which faked them and has
  been removed). If you ever need it: `GOOSE_TOOLSHIM=true
  GOOSE_TOOLSHIM_OLLAMA_MODEL=granite-agent goose ...` (its default shim model
  is `mistral-nemo`, which is not installed).
- **Recipe params are substituted into the YAML before parsing**, so a multi-line
  value breaks the recipe. Every free-text param uses `{{ x | indent(2) }}` to
  survive this.
- **The 14B model miscounts.** The validator asks for a list of problems, not a
  "N passed / N failed" tally, because it got the tally wrong.
- `goose doctor` in 1.47 launches an agent session rather than doing static
  checks; it is not a config test.

## Files

- `~/.config/goose/config.yaml` - the config (backup: `config.yaml.bak.*`)
- `~/.config/goose/recipes/` - research, docs (cloud) + validate, crosscheck, repl, comms (local).
  The ENS-WORKFLOW-001 set - route, spec-author, spec-review, pr-fix, pr-review,
  prbody, ready, wfcheck, specscan, testdigest - is listed under `gsp` below.
- `~/.local/bin/gsl` - local-tier wrapper

## Known limits of the local tier

- **It miscounts.** Asked which author had the most PRs in a 6-row table it
  answered "Tommaso Moro (2)" when Dependabot also had 2. Verify any count or
  tally it produces; that is why the validator asks for a list of problems
  rather than a numeric summary.
- **It will not debug a CLI for you.** Give it the exact command via `gsl gh`.
- **It does not fit fully in 8GB VRAM at 16K context** (76% GPU). Acceptable,
  but a 12288 context is the fully-resident option if latency matters more.

## Speed (measured, same task)

- Cold (model not resident): ~35s, 5.3 tok/s
- Warm: ~12s, 15.5 tok/s

Quote the warm number. An earlier note claimed 2.7 tok/s; that was a cold-start
measurement dominated by load time and understated throughput ~6x.

## Installed models

Only two, sharing the same blobs:
- `granite-agent:latest` - what everything points at (granite4.1:8b + num_ctx 16384)
- `granite4.1:8b` - the base layer granite-agent is built FROM; keep it

Removed 2026-08-27: `granite4.2:8b`, `ornith:9b`, `qwen:latest`,
`qwen2.5-coder:14b` (~20GB reclaimed).

## Upgrade path

The real ceiling is 8GB of VRAM. The models that would handle autonomous
agentic loops well (`granite4.1:30b` at 17GB, `nemotron-3.5-lightning`,
`qwen3.6:27b`) all need considerably more. On this machine, "shell fetches,
model digests" is the architecture that works.

---

# PR orchestration: reviewer + fixer (`gsp`)

Added 2026-08-28. Built for `agabuza/ensans-storefront`, whose delivery process
is specified in `specs/DELIVERY_WORKFLOW_SPECIFICATION.md` (ENS-WORKFLOW-001).
Point it elsewhere with `GSP_REPO` / `GSP_MAIN`.

## The two roles, and why they are separate processes

ENS-WORKFLOW-001 §2 is a loop: implement → reviewer → iterate until clear →
report ready. `gsp` runs each half as its own Goose session, on a different
model, in a different working tree.

| Step | Role | Recipe | Model | Working tree | May write? |
|---|---|---|---|---|---|
| — | **Spec researcher** | `spec-research` | Claude ACP `claude-opus-5[1m]` | the repo, read-only | Writes one brief |
| — | **Spec drafter** | `spec-draft` | Codex ACP `gpt-5.6-terra` | a worktree on the spec branch | Yes — the new spec + `specs/README.md` |
| — | **As-built cross-check** | `spec-verify` | Codex ACP `gpt-5.6-terra` | the repo, read-only | **No** |
| 0 | **Entry router** | `route` | local `granite-agent` | none (tool-free) | No |
| 1–2 | **Spec author/refiner** | `spec-author` | Codex ACP `gpt-5.6-luna` | a worktree on the spec branch | Yes — the spec file only |
| 3 | **Spec reviewer** | `spec-review` | Codex ACP `gpt-5.6-terra` | `ensans-prs/review-pr<N>`, detached | **No** |
| 5 | **Implementer (first push)** | `impl` | Claude ACP `claude-opus-5[1m]` | a worktree on the feature branch | Yes — code + push, never `specs/` |
| 5 | **Implementer / fixer** | `pr-fix` | Claude ACP `claude-opus-5[1m]` | the worktree holding the PR branch | Yes — commit + push only |
| 5 | **PR body composer** | `prbody` | local `granite-agent` | none (tool-free) | No |
| 6 | **Reviewer / auditor** | `pr-review` | Codex ACP `gpt-5.6-sol` | `ensans-prs/review-pr<N>`, detached at the PR head | **No** |
| 7 | **Ready check** | `ready` | `claude-acp:LOW` | none (tool-free) | No |
| — | **Spec obligations** | `specscan` | `claude-acp:LOW` | none | No |
| — | **Workflow check** | `wfcheck` | `claude-acp:LOW` | none | No |
| — | **Claims cross-check** | `crosscheck` | `claude-acp:LOW` | none | No |
| — | **Test digest** | `testdigest` | `claude-acp:LOW` | none | No |

### The front half was missing until 2026-08-28

`gsp` began as the back half of ENS-WORKFLOW-001 §2 — implement, review,
iterate, report ready — because that is the half that was already happening.
Steps 1–4 existed only in the document. A unit could be routed by nothing but
the operator's judgement, which is what §4.4 forbids, and the spec round the
whole sequence exists for (§1) had no command.

`route`, `spec-author` and `spec-review` are that half. They are separate
recipes rather than flags on the existing ones for one reason: **FR-002 and
FR-003.** A spec change and its implementation must not reach the reviewer in
the same push, and implementation must not begin — *including locally* — before
the spec round is clear. A single agent holding both jobs discharges that rule
on its own honour. Two recipes, one of which is told in its instructions that it
may not write code at all, does not depend on honour.

**`spec-author` is the only recipe here allowed to touch `specs/` and forbidden
to touch anything else.** `pr-fix` is the mirror: it implements, and a finding it
can only resolve by amending a spec is a STOP and a return to step 1, not a
diff it is permitted to write.

### Why this way round (revised 2026-08-28)

The first cut had Claude reviewing and Codex fixing. That was wrong for this
repository, and the reasoning is worth keeping because it is not obvious:

- **The implementer needs the bigger window, not the reviewer.** The reviewer's
  input is bounded — a diff, plus the spec sections the PR body names. The
  implementer's is unbounded: it must hold §9 of the governing spec, the
  surrounding components, eleven i18n keys across three locale maps, and the
  test surface, and navigate to all of it. So the 1M-context model belongs on
  `pr-fix`.
- **Reviewing here is audit work.** Did the body name the version; did a spec
  amendment travel with its implementation; was there an explicit no-issues
  round. That is reading against a checklist. Implementing is synthesis.
- **Cost follows turns.** Review is one pass; implementation is many turns of
  tool loops. Putting the expensive model on the many-turn role is what drained
  the ACP credits on 2026-08-28.
- **The live evidence agrees.** The one real review round run to completion was
  on Codex, and it produced nine correctly-cited findings including two process
  violations.

What is NOT a preference: **the reviewer must never be the model that wrote the
code in that PR.** Direction is taste; sameness is the defect. If one tier is
unavailable, skip the round rather than let one model review its own branch.

> **The guard, ENS-GSP-INDEP-001: this is enforced at rung selection, by
> model family.** Until 2026-11 it was a *configuration* convention —
> different default providers per role — and the fallback ladder could
> collapse it silently. It did come close: authoring PR #98, `spec-author`
> hit three transient errors on `chatgpt_codex/gpt-5.6-luna` and fell to
> `claude-acp/claude-sonnet-5[1m]`. Had the reviewer's ladder fallen the
> same way, Sonnet would have reviewed its own text and the round would
> have been posted as independent, with nothing in the log or the PR
> saying so.
>
> Now `gsp` checks it. Every successful author round (`impl`, `pr-fix`,
> `spec-draft`, `spec-write`, `spec-author`, `docs`) records the rung that
> actually served against the branch it wrote, in
> `$GSP_CACHE/authors/<branch>.tsv` — every arm that runs one names that
> branch on the invocation, which is what fills the ledger the check then
> reads;
> `Co-Authored-By:` trailers are a second, partial source for the PRs a
> human authored by hand. When a **checking role** (`spec-review`,
> `spec-verify`, `pr-review`, the two `-amendment` recipes,
> `spec-paraphrase` and `skeptic`) picks its
> rungs, each candidate's **weight vendor** — `libexec/models.json`'s
> `family` field, who trained the weights rather than who serves them — is
> compared against that branch's author families:
>
> - rungs outside the author families go first, in ladder order;
> - rungs of an author family but a *different* model follow as a
>   last-resort tail. The tail is composed from the ladder's own
>   same-family rungs **and** from the role's explicit fallback rung
>   (below), and the attempt loop steps into it only after every
>   independent rung ahead of it was cooling, out of quota or failed;
> - the **identical** model is dropped outright, and one
>   `skip-independence` row per dropped rung lands in
>   `$GSP_CACHE/fallback.log`. Dropping a rung never writes the circuit —
>   an independence drop is not a provider failure.
>
> **A caller pin is filtered too.** An explicit `--provider/--model`,
> `GSP_REVIEW_PROVIDER`/`_MODEL`, `GSP_SPEC_REVIEW_PROVIDER`/`_MODEL` and
> the pin `gsp` synthesises for an amendment round are all rung 0 and all
> partitioned by the same rule. `GSP_NO_FALLBACK=1` and `GSP_FORCE=1` are
> not escape hatches either. There is no variable that permits a model to
> review its own work; the reversal is an edit to the specification.
>
> **A round with nothing independent left refuses** rather than running:
> non-zero exit, zero model calls, one `independence` incident, no
> findings file, nothing posted, and the loop halts exactly as it halts on
> a reviewer failure. That is this section's own "skip the round" rule,
> now in code.
>
> **A round with no known author runs, and says so.** A human-authored PR
> has no ledger row and may have no recognised trailer; refusing it would
> refuse the normal case. Every findings file and every posted review body
> therefore carries one provenance line:
>
>     Reviewer: <provider/model> (<family>) · author families: <set> ·
>     independence: verified|same-vendor fallback|unverified
>
> — one line, wrapped here only to fit this page.
>
> The status word is `verified`, `same-vendor fallback` or `unverified`, so
> independence is a readable fact about a round rather than an assumption
> about a configuration — `grep -c 'independence: '` over the posted
> bodies, and `grep -c skip-independence $GSP_CACHE/fallback.log` over the
> ladder.
>
> - **A checking role has one named fallback rung, and
>   `GSP_NO_FALLBACK=1` does not cut it.** Each of `pr-review`,
>   `spec-review`, `spec-verify`, the two `-amendment` recipes,
>   `spec-paraphrase` and `skeptic` reads a
>   `GSP_<ROLE>_FALLBACK_PROVIDER`/`_MODEL`
>   pair and appends that one rung **last**. `GSP_NO_FALLBACK=1` still
>   means "the ladder does not run" — but this is not a ladder rung, it
>   is one rung an operator wrote down — so a pinned-only lane still
>   degrades rather than parking. The lane gate counts it too, so
>   `GSP_ON_LIMIT=wait` parks a checking round only when the pinned
>   reviewer *and* its named fallback are both spent. The two env
>   profiles set all six pairs; the author roles read none of them and
>   a writer still parks rather than swapping vendor silently.
> - **The named rung is not an escape hatch, and it is counted.** It is
>   partitioned by the family rule above like any other candidate: an
>   operator who names the branch's own author model gets the
>   `skip-independence` row and the refusal, not a self-review. When it
>   is the rung that served, one `used-fallback-rung` row lands in
>   `$GSP_CACHE/fallback.log`, so `grep -c used-fallback-rung` counts
>   exactly the rounds the explicit fallback carried.

Separation is not decoration. The reviewer runs in a **different clone**, on a
**detached HEAD**, with `remote.origin.pushurl` set to `DISABLED-BY-GSP`, so it
has no branch to commit onto and no remote to push to. A reviewer that can
silently rewrite the branch it is judging is not a reviewer.

The 1M-context model reads; the coding model writes. Both are told, in the
recipe rather than in the prompt, that merging belongs to the user
(ENS-WORKFLOW-001 §5).

## Commands

    gsp specnew <ID> <path> "<subject>"       a NEW spec, end to end
    gsp research "<subject>" [scope]         the evidence base -> a brief
    gsp verify   <spec> [sections]           factual claims vs the code
    gsp paraphrase <pr|spec>                 the document in plain language ->
                                             $GSP_CACHE/paraphrase-<id>.md;
                                             nothing is posted to the PR
    gsp skeptic <pr>                         one blocking push-back at READY
    gsp skeptic --ask "<brief>"               the same question, of your brief,
                                             before anything is drafted
                                             -> one comment per head; gsp
                                             resolves every verdict itself and
                                             your only act is the merge (exit
                                             7 = a resolution to resume)
    gsp asbuilt [--all] [--max N]            the as-built sweep, bounded
    gsp metrics [--days N]                   the weekly guardrail snapshot
    gsp metrics diff|baseline|check          compare it, pin it, check it
    gsp feature <spec> "<what>" [br] [rounds]  the whole sequence, unattended
    gsp route <spec|none> "<unit>"   step 0: where does this enter? (local, free)
    gsp specpr <spec> <br> "<change>" steps 1-2: amend spec, open spec-only PR
    gsp specreview <pr> [focus]      step 3: review the DOCUMENT (cloud)
    gsp body <spec> "<what>" <spec-pr> [label] [entry]
                                               step 5: compose the §3.2 PR body
    gsp ready    <pr> [gate-label]   step 7: the §3.3 conditions (local, free)

    gsp status                    open PRs: branch, rounds answered, worktree
    gsp review   <pr> [focus]     read-only reviewer -> findings file (cloud)
    gsp wfcheck  <pr>             PR body vs ENS-WORKFLOW-001 §3.2 (local, free)
    gsp spec     <file|id> [sec]  spec section -> obligations checklist (local, free)
    gsp spec get <doc> <ref>      one clause (id, §x.y, FR-nnn, OD-…) from the index
    gsp spec search "<query>"     ranked rows, headings, decisions (local, free)
    gsp reading pack <ref>...     a bounded reading pack for any set of ids (local, free)
    gsp spec path <doc-id|file>   the document's current path, resolved by id (local, free)
    gsp crosscheck <pr> [label]   PR body claims vs the diff or a gate log (local)
    gsp integrate  <pr>           ahead/behind dev, conflicts, dirty (no model)
    gsp fix      <pr> [file]      resolve, gate, push, comment (cloud)
    gsp loop     <pr> [rounds]    review -> fix -> repeat until READY (default 3)

    gsp gates    [dir] [label]    the gates, via the Linux-copy workaround
    gsp baseline                  cache the origin/dev failing set
    gsp delta    <label>          regressions against that baseline
    gsp worktree <pr>             which worktree holds the PR branch
    gsp rounds   <pr>             rounds answered so far
    gsp state    write [dir]      render specs/state/{queue,decisions}.md (local, free)
    gsp state    check [dir]      fail if a committed state file drifted (local, free)

Findings and gate logs land in `~/.cache/gsp/`, one file per round
(`pr51-round5.md`), so a round is re-readable and re-runnable without paying
for the review twice.

## The Skeptic lane: `gsp skeptic` (one blocking push-back, every PR)

Every role in `gsp` checks whether a change was built *correctly*. None of
them is allowed to say the change was not worth making. `gsp skeptic` is that
one role (ENS-GSP-SKEPTIC-001): it runs once per PR head, after review reaches
READY and before the PR is handed to its owner, on fresh context — it is
given the diff, the tree, the governing specification and the house rules, and
is denied the review thread, every round's findings, the case file and the
ready report, because a second opinion that has read the first is not one.

**The verdict vocabulary is three values.** `PROCEED` — the change makes sense
as scoped, and no push-back survived. `SLIMMER` — a concrete slimmer
alternative exists, and it is named. `RECONSIDER` — the change itself does not
make sense here. A verdict is corrected *down* by code and never up: a
`SLIMMER` whose every point was dropped by the budget or the evidence rule is
posted as `PROCEED`, because code cannot invent a point.

**No step waits on a command from you.** `gsp` resolves every verdict by its
own rules (`OD-GSP-SKEPTIC-001-019`), and the owner's only remaining act is the
merge. A `PROCEED` needs nothing — the merge *is* the decision. An
`unavailable` Skeptic is one whose single run found no rung that could
answer — its own pin, the shared checking-role ladder it joins, then
its named fallback, all walked inside that one call — and it then
proceeds on `implicit-unavailable`, which is terminal for that head. A
code-mode `SLIMMER` runs **one** automatic `gsp fix` round briefed from
every one of the Skeptic's surviving points, one finding per point, or
records `auto-proceed` when the fix writer finds that taking any one
point's alternative would break an acceptance criterion of the governing
specification, in which case it takes none of them. A spec-mode
`SLIMMER` is settled by the owner's merge of that specification PR with the
verdict already visible on it (`merge`). A `RECONSIDER` **parks** the PR — a
draft, a `gsp:reconsider` label, one comment with the points — and the lane
exits 0, reports the parked PR and moves on to other work. The record reads
`parked` only once all three have landed on GitHub; if one of them fails the
park is left pending, nothing is claimed, and the next run retries it.

**An exit 7 means one thing: a resolution did not finish in this run.** It is
transient, it is not a wait on a human, and the next run of the same lane
clears it — `gsp skeptic <pr>` resumes it. It never retracts the READY
acknowledgement.

    gsp decide <pr>                          lists the verdict and how it was
                                             resolved
    gsp decide <pr> --skeptic proceed        optional: proceed as specified
    gsp decide <pr> --skeptic slimmer        optional: go slimmer (prints the
                                             route)

`gsp decide --skeptic` is an **optional override** — it lets the owner skip
ahead of a resolution the lane would otherwise perform itself, and it is never
a required step. An agent must never run it. No recipe in this repository names
the flag, and the gate asserts that stays true.

**Ask mode: the same question, asked before anything is drafted.**
`gsp skeptic --ask "<brief>"` is the lane's earliest and cheapest point,
and it is the **mandatory first step** of every entry point that starts
new work from an owner brief - `gsp define`, `gsp specnew`,
`gsp specpr`, `gsp feature`, and `gsp impl` where it is handed a brief
with no governing document. It is given the brief and a *map* of the
repository - the top-level names, the specification index and the
README's headings - and nothing else: no source file, no test, no diff,
no review. It asks two questions, the owner's own: does this request
make sense, and is there a slimmer, easier or lower-effort way to the
same goal?

**It goes exactly five areas deep and no deeper:** overall architecture,
components, interactions, user experience, and
general overlaps with other existing functionality. There is no
line-level, code-level, test-level or wording review in this mode; a
point outside the five is dropped by code with its reason, and so is a
point that cites a line number or a path the map does not list.

**The two ways out of an ask, and neither is a wait.** A `PROCEED`
continues with no action from you. A `SLIMMER` does **not** stop: its
surviving points ride into the drafting call that was already going to
run, as advisory input your own stated preferences outrank, and the
writer records a disposition per point which the PR body then shows you.
A `RECONSIDER` **stops before any drafting** - nothing written, nothing
pushed, no PR, no round - and the arm exits 0 and moves on. From there
you may revise the brief and re-run it, which is a new ask because the
ask id is a digest of the brief; or record
`gsp decide --ask <ask-id> --skeptic proceed`, the one ask override
there is, which a later re-run of the *same* brief then honours with no
second model call. `GSP_MAX_TURNS_SKEPTIC_ASK` is ask mode's own turn
cap (default 12) and the only name it adds; `GSP_SKEPTIC=off` disables
ask mode and the two PR points together.

**It never grades and it never merges.** No severity, no `findings[]`, no round
— it is not counted by `posted_round` or `next_round` and spends no round of
the review budget. Every push-back is at most three points, 60 words each, and
every point must name a concrete alternative and cite a `path:line` that exists
or a specification id; a point that cannot is dropped, named by its reason, and
never reported as a weaker point. `GSP_SKEPTIC=off` disables the lane
outright, and every skip leaves one incident row.

## The as-built sweep: `gsp asbuilt` (documents, not the install)

`gsp verify` cross-checks one document's factual claims against the code, on
demand, and nothing remembers that it ran — so the corpus gets checked where
someone happens to look. `gsp asbuilt` is that check made incremental and
bounded (ENS-GSP-ASBUILT-001).

**What it selects.** Every specification the index lists, less `specs/README.md`
and `specs/constitution.md` and anything superseded or deprecated, whose
*cited* code moved since the last completed sweep. A cited path is a
single-backtick token in the document that resolves to an existing file —
`bin/gsp:1574` anchors the document to `bin/gsp`. The window is
`<last swept sha>..HEAD` of `$GSP_MAIN`; `--all` ignores the marker.

**`--max` is the cost bound, not the selection.** A 7-day window selects four
fifths of a 39-document corpus, so the selection is not what makes a sweep
cheap. One run spends at most `--max` cloud calls (default 5, `GSP_ASBUILT_MAX`
sets that default) whatever the window says. Documents are taken
oldest-swept-first, and a truncated run does not advance the swept marker, so
successive bounded sweeps reach the whole corpus instead of re-checking the
same first five for ever.

**It reports; it never edits, opens or posts.** No document is amended, no
commit is made, no PR or comment is created, and nothing is written outside
`$GSP_CACHE`. A cross-checker that repairs the document it is checking has
destroyed the independence that made it worth running. What a drifted claim
becomes — an ENS-WORKFLOW-001 §4.3 unit or a `gsp specpr` amendment — is a
judgement about which side is stale, and the report deliberately does not
make it.

**Where the report lands.** `$GSP_CACHE/asbuilt/<YYYY-MM-DD>.md`, one `## Sweep
<HH:MM:SSZ>` block appended per run, never truncated. Each block carries the
header counts, then **only the differences** — the `DRIFTED`, `UNSUPPORTED` and
`UNCHECKABLE` claims, with their evidence, read from the verdict JSON rather
than from the model's prose. A document with no drift reads `No drift
detected.`; one that did not run at all is listed under `Not swept` with its
reason, so the report can never imply a check that did not happen. Documents
citing no resolvable path are listed too, because a sweep cannot select what a
document never links to.

This is **not** install drift. `sync-goose-config --check` and the command-start
banner use that word for the gap between an installed `~/.local/bin/gsp` and
`origin/main`; see "Install drift: the post-merge step" below.

Before each document the `spec-verify` lane must still have quota, and the rule
here is stricter than elsewhere on purpose: a sweep stops when every rung is
`soft`, `hard` or parked, because nobody is holding for it and the review loop
that someone *is* holding for should get the window at the cap.

**It starts itself when it is due.** `gsp define`, `gsp build` and `gsp
build-pr` each ask once, at command start, whether the last completed sweep for
`$GSP_MAIN` is older than `GSP_ASBUILT_EVERY_DAYS` (default 14; no state file
at all counts as due) and, when one is, detach `gsp asbuilt --auto` with its
own log under `$GSP_CACHE/asbuilt/`. The command you ran is unaffected: the
same exit code, the same output but for one line naming that log, and no step
that holds for the sweep. One sweep runs at a time, manual or automatic, behind
`$GSP_CACHE/asbuilt.lock`; a run that cannot take the lock sweeps nothing and
says so. `GSP_ASBUILT_AUTO=0` is the single off switch.

There is still no scheduler — no cron entry and no timer. The only clock is
that one question at the start of a command you were running anyway
(OD-GSP-ASBUILT-001-001; ENS-GSP-ASBUILT-001 FR-016 to FR-019).

## The weekly guardrail snapshot: `gsp metrics`

Every other report here is one window. `gsp metrics` is the one that keeps a
*second* one: it writes one JSON object per ISO week to
`$GSP_CACHE/metrics/<iso-week>.json`, prints a compact table, and can compare
that snapshot with last week's and with a baseline you pinned
(ENS-GSP-METRICS-001).

    gsp metrics                    this week's snapshot (last 7 days)
    gsp metrics --days 30          the same, over a longer window
    gsp metrics diff               latest vs previous AND vs the baseline
    gsp metrics baseline 2026-W46  pin the snapshot every diff compares to
    gsp metrics check              the thresholds, one line each

Twenty-eight metrics in five families — model switching, token and turn
efficiency, review efficiency, abuse, lead time — each naming the source it
was read from and the unit it is in. A metric with no data is `null` with a
reason that names *which* source was missing and why; it is never a `0`,
because a zero is indistinguishable from a measurement. Coverage of the
snapshot is itself reported, and a family at 0% is a breach in its own
right — the one failure a metrics system otherwise fails silently at.

The limits live in `libexec/metrics-thresholds.yaml`, checked in and
installed, so loosening a guardrail costs a reviewed PR. `gsp metrics check`
prints one line per threshold, appends one `incidents.log` row per breach
under the kind `metrics`, and exits non-zero when anything breached. A
missing or unparseable thresholds file halts it rather than passing: a check
that passes because its rules could not be read is worse than no check.
Every shipped limit is a proposal until the owner ratifies it, and `check`
says `[UNRATIFIED]` on every line until then.

**It starts itself when it is due.** `gsp define`, `gsp build` and `gsp
build-pr` each ask once, at command start, whether the newest file under
`$GSP_CACHE/metrics/` is older than `GSP_METRICS_EVERY_DAYS` (default 7; an
empty directory counts as due) and, when one is, detach a snapshot and then a
check with their own log under `$GSP_CACHE/metrics/`. The command you ran is
unaffected: the same exit code, the same output but for one line naming that
log, and no step that holds for it. A breach reaches `incidents.log` and
never the exit code. One run at a time, behind `$GSP_CACHE/metrics.lock`;
`GSP_METRICS_AUTO=0` is the single off switch.

It is local and free: no model call, no network call, no `gh`, and no cost
figure manufactured from a registry rate. The directory keeps the newest 26
snapshots plus whatever the baseline names, however old.

## Mission control over the lanes: `gsp cockpit`

Every other report here answers a question about the past. `gsp cockpit`
answers the one the owner kept asking about the present: *what is each
lane doing right now, and is it stuck?* It is a read model over the files
the lanes already write - `$LAUNCH_DIR/<tag>/{log,status,pid}`, the
`launch.json` record each lane carries, and the `$GSP_CACHE` that record
names - with two faces over one builder (ENS-GSP-COCKPIT-001).

    gsp cockpit                  the terminal UI
    gsp cockpit snapshot --json  the same data as one document
    gsp cockpit inspect <id>     one node's overview
    gsp cockpit events <id>      that stream's progress events
    gsp cockpit ping <id>        pid, liveness, process group, ages
    gsp cockpit wake <id>        re-launch it, after a confirmation

A directory under the lanes root is a lane only when it holds one of
the files the launcher writes, so a tree parked beside the lanes is not
read and is never a reason the view reads stale; a directory named
`<tag>.old.<digits>` - what the drivers rename a finished run to before
reusing its tag - is an earlier attempt of `<tag>`, shown under it
rather than beside it.

A stream's evidence is read from its own record's cache and never from
the shell you ran it in, so a cockpit started in one project cannot
quietly report another's. Every value states its grade - `reported`
where a file says it, `inferred` where this derives it, `unknown` where
nothing on disk holds it - and a PR title or state is `unknown` rather
than synthesised, because no local file carries either. Progress is a
timestamped *event*, never a file mtime: an mtime moves when a reviewer
prints a spinner frame, and the question is whether anything was
achieved. An expected wait is its own state with its reason beside it,
so a lane waiting on a quota budget never reads as a stall.

The refresh path makes no model call, no `gh` call, no network call and
no write of any kind. Staleness is scoped to the source that could not
be read. One stream's own unreadable source stales that stream, names
it in one reason and turns off that stream's two actions, while every
other stream stays live with its own; only a lanes root that cannot be
listed stales the whole snapshot and turns every action off. Either way
no lifecycle or health value moves and no failure is inferred for any
stream - the mass-failure mistake a dashboard makes once and is never
trusted again after. The header carries the count of stale streams
beside the attention count.

**The two actions, and what they will not do.** `ping` is a local
liveness probe: the pid and whether it is really live, the process group
and its members, and the age of each progress source. It starts nothing
and writes nothing but its audit row. `wake` re-launches one stream, and
is offered only when all four hold - the lifecycle is terminal, the
command is one of `loop`, `specloop` and `build continue`, the launch
record exists, and no wake at the same evidence was already accepted. It
names the first that failed otherwise. It requires a confirmation naming
the project, run, stream tag and command, revalidates at the moment of
execution, and goes through `skills/gsp-operator/scripts/launch`, which
refuses a tag that is still running - so no second worker can exist for
one tag and a request is never sent to a replacement lane that happens
to hold the same tag. Like every lane-starting arm it refuses outright
when `GSP_LANE` is set: a lane never wakes a lane. It never merges,
never raises a round cap, and strips `GSP_SPEC_FREEZE_OVERRIDE`,
`GSP_SPEC_AGREED_OVERRIDE` and `GSP_FORCE` from the environment it
hands the launcher.

Every ping and wake appends one row to `$GSP_CACHE/cockpit-audit.log`,
append-only, and a row that cannot be written refuses the action rather
than performing it unlogged - an unlogged wake is the one failure that
file exists to prevent. `accepted` (the launcher exited 0 and printed
its paths) is reported apart from `observed running` (a later refresh
finding a live pid), because the two are different facts.

**Agent Deck is the visual reference**, and the credit belongs to it:
the two-pane tree, the four-tab preview, and the state symbols
(running, waiting, idle, error, stopped) with the chevrons are its
conventions, taken as conventions. None of its code is used and it is
not forked - its tree and preview are methods on one model bound to its
own session type, all of it under a Go `internal/` this machine has no
toolchain for, and it owns the lifecycle of every session it shows,
which would make it a second scheduler. Every state here is carried by
a word or a symbol as well as by hue, so `NO_COLOR` and a terminal that
cannot render the glyphs both get a rendering that still says
everything.

## What is waiting on you: `gsp waiting` (ENS-GSP-OWNER-001)

    gsp waiting

One digest over every PR GitHub currently reports open, one row per PR
whose derived owner state is waiting on you, oldest current wait first
and the PR number breaking a tie. A row carries the number, the age of
the current wait and the GitHub field that age was measured from, every
still-open decision id `gsp decide` identifies, and one line of what is
being asked - or `none recorded`, which is what the row says rather
than supplying a plausible ask. A PR whose evidence cannot be read is
named under the rows, with the source that could not be read, and never
guessed into a state.

The state is derived on each invocation from what GitHub reports and
the case file already on disk. Nothing is stored for it: no committed
file, no cache database, no remote store, and no label. The command is
local, free and read-only - it makes no model call, posts nothing, and
never merges.

**The one notification channel is `GSP_NOTIFY_HOOK`, unset by default.**
Four owner-actionable moments reach it - a PR acknowledged READY for
your merge, a round that halts for your decision, a Skeptic
`RECONSIDER`, and a lane ending - each at most once per PR, trigger and
head, a lane end keyed by its tag and carrying no title and no URL
because the record it is read from carries neither. The hook is
any executable of yours; `gsp help` states the contract it is called
with. A hook that is missing, exits non-zero or hangs is logged and
abandoned, and the command that fired it is neither failed nor delayed.
An owner who wants a phone push writes a one-line hook that calls their
own broker; no account, token or topic belongs in this repository.

## Fire and forget: `gsp feature`

    gsp feature specs/GOWN_PRODUCT_DETAIL_PAGE_SPECIFICATION.md \
        "Show a fabric-composition panel on the gown PDP"

One command for the whole of §2. It routes the unit, runs the spec round if the
route says one is needed, implements on a *separate* branch, runs the review
round to `READY`, and finishes with the §3.3 check. Everything is teed to
`~/.cache/gsp/feature-<slug>.log`, so an unattended run is readable afterwards.

**It stops at ready-to-merge and never merges** (§5). Beyond that it halts, on
purpose, at the five places ENS-WORKFLOW-001 says the call is not an agent's:

| Halt | Rule | Why it is not automated |
|---|---|---|
| The document does not govern the unit | §2 precedence | Finding the right spec is a judgement about the whole `specs/` tree |
| The spec is not agreed | FR-009 | The unit waits on a register item, and **recording one is the owner's call** |
| Spec-only unit | §2.1 | It leaves at step 3; steps 4–6 are vacuous and MUST NOT be performed |
| Implementer or fixer emits `RETURN-TO-STEP-1:` | FR-008 | The spec is silent or wrong; that returns the unit to step 1 |
| Review round hits the cap without `READY` | §3.3 | Reporting ready on an unclean round is exactly what FR-004 forbids |

The `RETURN-TO-STEP-1:` marker is a first-line contract in `impl.yaml` and
`pr-fix.yaml`. It exists so the orchestrator can tell "the spec does not settle
this" apart from an ordinary failed round — without it, a fixer would be looped
against a requirement that has not been written yet.

**The router is escalated to the cloud tier here**, unlike a bare `gsp route`.
Unattended, a wrong §0.3 call is *acted on* rather than read, and the local 8B
gets that call wrong (see the section below). `GSP_FEATURE_LOCAL_ROUTE=1`
overrides it; there is no good reason to.

`gsp feature` is a composition of commands that all still work alone — use them
step by step when you want to read the route yourself, which is the honest
default for anything load-bearing.

## The primary commands

Everything else in this file is machinery these two call.

    gsp define @notes.md          # problem statement -> reviewed spec PR
    # read it, merge it yourself
    gsp build-pr 57               # merged spec PR -> linked implementation PR
    gsp build GOWN_FABRIC_PANEL   # merged spec -> implementation PR (no PR provenance)

**`gsp define`** takes your problem statement — dictate into a file and pass
`@file`, or `-` for stdin — and runs one cloud agent that reads the repo,
checks any factual claim you made against the code, drafts the specification in
the house skeleton, registers it in `specs/README.md` §2 and §8, and opens the
PR carrying it alone. Then spec review rounds until the reviewer is clean, and
it **stops**.

It stops there deliberately. Merging is yours (§5), and a spec-only unit leaves
at step 3 anyway (§2.1) — there is no implementation phase to follow. The pause
is also the point at which a human reads the document before it binds anything.

**`gsp build`** takes the merged specification by name, id or path —
`GOWN_FABRIC_PANEL`, `ENS-FABRIC-001`, or the path — implements it on its own
branch, opens the PR, and runs review → fix until the reviewer returns `READY`.
Then the §3.3 check, and it stops. You merge that one too.

**`gsp build-pr <number>` is the preferred bridge from a specification update
to its implementation.** It requires the source PR to be merged into the
configured integration branch, verifies that its merge commit is contained in
the freshly fetched `origin/dev`, and requires exactly one changed governing
`specs/*.md` document (apart from `specs/README.md`). It then runs the same build
loop on `feat/<spec-slug>-pr<number>`. The implementation prompt and PR body
carry the source PR URL and merge SHA, and
`~/.cache/gsp/build-pr<number>.receipt` records the source-to-implementation
mapping and final `READY` state. The unique suffix allows later amendments to
the same specification to produce distinct implementation units.

### Receipts go stale on their own — `gsp receipts` (added 2026-09-15)

A receipt's `status` was only ever written at two moments: the first
implementation push (`reviewing`), and a build loop reaching `READY` inside
that same invocation. Nothing wrote to it afterwards. So a PR merged later, a
loop resumed after an interruption, or a chain finished by hand leaves the
receipt asserting a state that stopped being true — and the receipt is the
only durable record of what a spec PR actually produced.

That is not hypothetical. On 2026-09-15 all six receipts on this machine read
`reviewing` or `READY` while **every one** of their implementation PRs (#61,
#68, #72, #75, #81, #95) had merged, some of them eleven days earlier. Asked
"what has shipped?", the receipts could not answer, and the same question was
being answered wrongly at the time by `specs/README.md` §6 and by
ENS-ROADMAP-001 §4.7 — which is how REV-2 and REV-3 came to be queued as
unstarted work ten days after they merged.

    gsp receipts                  rebuild the ledger from GitHub (one call)
    gsp receipts list             read the local cache (may be stale)
    gsp receipts link <spec-pr> <roadmap-pr> <section>
    gsp receipts new  <spec-pr> <impl-pr> [spec-path]

`gsp receipts` with no argument now rebuilds the ledger from GitHub rather than
reading whatever happens to be in the cache. One batched `gh pr list` carries
every PR whose body names both marker lines this unit adds (`Spec-PR:` and
`Spec:`); each row's `status` is that same call's `.state` — never a stale
local write — and `implementation_merged_at` is taken from the same row's
`mergedAt`. Legacy receipts predating the marker lines are merged back in, with
one targeted `gh pr view` to refresh their status. `gsp receipts list` stays
the network-free cache-only read.

Run it before trusting any queue. A receipt's spec path still resolves a
`spec_id` from the index, and `index_sha` is refreshed on every receipt sync
writes (left untouched when the index helper is unavailable).

A receipt now also stores `spec_id=ENS-…-NNN` beside the `spec=` path, so the
governing document is still resolvable after it moves under the layered layout.
`build-pr` writes it from the merged spec's own header; `receipts new` sources
it from the index by path. `sync` backfills it into older path-only receipts by
resolving their `spec=` path through the index. Fall back is the path exactly
as before — and when a path no
longer exists (so the id could only be recovered by reading the old file back
out of git history, which `sync` does not attempt), the field is written as
`owner to confirm (spec_id)` and reported, never invented.

`link` records **which roadmap section a chain implements**. When one roadmap
PR is split across many spec PRs — ENS-ROADMAP-001 (#89) decides thirteen
candidates in §§4.1–4.13, each intended as its own spec PR and its own
implementation PR — nothing else in the repository or the cache captures that
parent link, so coverage cannot be read back. `build-pr` now writes it at the
moment it is true from `GSP_ROADMAP_PR` / `GSP_ROADMAP_SECTION`:

    GSP_ROADMAP_PR=89 GSP_ROADMAP_SECTION=4.4 gsp build-pr 94

`new` backfills a chain `build-pr` never created — a spec amended directly in
its implementation PR, or work finished before these fields existed.

A normal `gsp build <spec>` is always a fresh start. It fetches `origin/dev`,
resolves and reads the specification from that fetched Git tree (never from the
caller's current checkout), and creates `feat/<spec-filename-slug>` as a clean
dedicated worktree based exactly on `origin/dev`. If that branch already exists,
it stops instead of deleting recoverable work.

Use `gsp build continue <spec>` after an interrupted build. It finds or restores
the existing spec-named feature worktree without cleaning it, prints its commits
and uncommitted status relative to `origin/dev`, and lets the implementer finish
the in-place work. If an open implementation PR already exists, it skips the
first-push implementation call and resumes at the review loop.

If the branch it resumes is already contained in `origin/dev` — clean, no
commits ahead, and its PR merged — it prints `NOTHING TO BUILD`, names the
merged PR and exits 0 **without running the implementer**. That branch is spent;
a further unit of the same specification needs its own branch, so delete the
old one and its worktree and start a fresh `gsp build`. A worktree left behind
by a run that died before the first push looks identical in Git terms, which is
why the merged PR is part of the test and not an afterthought: without it, the
stub gets refused too. Should no open PR exist after the implementer has run,
the halt now distinguishes a branch whose work already merged from an
implementer that genuinely failed to open one — the open-only PR lookup cannot
see a merged PR, and used to blame the implementer for both.

It refuses to run if the document is not on `origin/dev` yet, because building
against a spec still sitting in an unmerged PR is how the code and the
requirement drift apart before either has landed.

Either command halts rather than guessing when the implementer or fixer emits
`RETURN-TO-STEP-1:` — the spec is silent or wrong, which is a spec change and
not a coding problem (FR-008). Logs land in `~/.cache/gsp/define-*.log` and
`build-*.log`.

### What the writer is held to

- **Your decisions bind.** A preference you stated is an answer, not an open
  question — you own the product. "No prices anywhere" is recorded as settled,
  never demoted into the §0.4 adoption gate.
- **Your factual claims do not.** *"I think we already have fabric in the
  collections file"* is checked against the code before the document repeats
  it, and reported CONFIRMED or CORRECTED with both sides quoted. A requester
  describing their own system is often describing an older version of it.
- **Nothing you asked for goes missing.** It must produce an ask-coverage
  table naming the section that carries each ask, or saying it was not carried
  and why. Dictation is where asks vanish, because you cannot easily re-read
  what you said.
- **Questions you left open stay open**, in §0.4 and the register, as yours
  (FR-010).
- **The `Status:` line.** §0.3 evaluates it mechanically, and documents here
  are already defective for getting it wrong — a bare `Proposed` is UNDEFINED,
  free-form prose is a defect, and asserting implementation-readiness while
  making adoption a prerequisite is the ENS-BOOKING-002 defect. The writer
  states its blocker explicitly.

## The daily shape

A unit that needs a spec change — the full sequence:

    gsp route specs/GOWN_PRODUCT_DETAIL_PAGE_SPECIFICATION.md \
        "Show the fabric panel on the gown PDP"        # step 0 — free
    # read the route. It is a draft, not a verdict — see the warning below.
    gsp specpr specs/GOWN_PRODUCT_DETAIL_PAGE_SPECIFICATION.md \
        spec/pdp-fabric-panel "Add §7.4: the fabric panel …"   # steps 1–2
    gsp specreview 52          # step 3 — and then STOP until it is clear
    # only now:
    gsp checkout 52 && gsp fix 52                              # step 5
    gsp review 52              # step 6
    gsp ready 52 booking       # step 7 — report ready; never merge

A unit whose spec is already agreed enters at step 5 (§4.1) and skips the first
three commands. `gsp route` is what decides which of those two you are in, and
the answer is not yours to pick (§4.4).

    gsp status                 # what is open and how far along it is
    gsp wfcheck 51             # free — is the PR body even compliant?
    gsp review 51              # cloud — findings
    # read ~/.cache/gsp/pr51-round5.md yourself before spending on a fixer
    gsp fix 51                 # cloud — takes the newest findings file
    gsp gates ~/…/ensans-storefront-booking booking && gsp delta booking

`gsp loop 51 3` chains review→fix up to three times and stops the moment the
reviewer returns `READY`. Use it when you trust the unit; use the individual
commands when you do not. **Read the findings before running the fixer** — that
is the one manual step worth keeping, because the fixer will act on a wrong
finding as readily as a right one.

## Concise, capped rounds - coupled to ENS-WORKFLOW-001 (2026-09-22)

Measured before this change, over eleven spec PRs on `ensans-storefront`
(#64-#107): 176 findings, 59% marked MAJOR, 37% about record-keeping (PR-body
formalities, version rows, stale pointers, counts), seven to eighteen rounds
per PR, and review bodies of 300-960 words of which 200-450 were a
"Checked and clean" narrative. One `pr-review` round cost 1.6-4M input tokens.
`gsp specloop` had no round cap by default, and `gsp review` never passed the
continuation parameters the recipe declared, so every round re-read the whole
PR. Retrospectives had escalated to Opus/Sol seventeen times in fourteen days.

What changed, and where each rule lives:

| Rule | Recipe / script | Spec clause |
|---|---|---|
| Three rounds per PR; round 3 verdict carries ` - DECIDE`; every loop stops and prints the owner's decision list | `pr-review`, `spec-review` (`round` param); `bin/gsp` `decide_packet`, `GSP_SPECLOOP_MAX=3` | ENS-WORKFLOW-001 §2.3, FR-012 |
| Only BLOCKER/MAJOR block; MINOR/QUESTION advisory; `ISSUES: n` counts blocking only | both reviewers, "SEVERITY - one test" | FR-004c |
| Record-keeping is one bundled MINOR finding, never a round of its own | both reviewers, check (d)/(e) | FR-013 |
| Owner decisions are `OWNER` findings: question, options, default; never graded | both reviewers; `pr-fix`/`spec-author` write `owner - … - default kept` | FR-014, README §8 |
| Spec review does not grade implementation detail the document does not need | `spec-review` check (d) | §2.4, FR-015 |
| Report budget: 8 findings x 5 lines, Coverage 5 bullets, Not verified 3 lines, under 450 words | both reviewers, "LENGTH BUDGET" | FR-013 |
| Round comment is one line per finding (`taken` / `refused` / `accepted` / `owner`) plus a `Gates:` line | `pr-fix`, `spec-author`; `gsp coverage` checks it | §3.2 |
| History rows are one sentence | `spec-author` | §3.1 |
| Round >= 2 reviews the delta (`previous_reviewed_sha`, `case_file` now passed) | `bin/gsp review` | - |
| Shared tool rules are a 10-line block, not 800 words, in every recipe; every recipe pins `extensions` | all recipes | - |
| Retro runs locally only, never escalates | `bin/gsp` `ladder_for retro` | - |
| Gates go to a file; only failure lines are read | `pr-fix`, reviewers | README §4 |

The workflow step -> command mapping that ENS-WORKFLOW-001 §2 now cites:

| Step | Command |
|---|---|
| 1-2 write/amend the spec, open the spec PR | `gsp define "<problem>"` (new) · `gsp specpr <spec> <branch> "<change>"` (amend) |
| 3 spec review rounds (max 3) | `gsp specreview <pr>` · `gsp specloop <pr>` |
| 5 first implementation push | `gsp build-pr <merged-spec-pr>` · `gsp impl <spec> "<what>" <branch>` |
| 6 implementation review -> fix (max 3) | `gsp review <pr>` · `gsp fix <pr>` · `gsp loop <pr>` |
| 7 ready check, report | `gsp ready <pr>` · `gsp wfcheck <pr>` · `gsp coverage <pr> <round>` |
| round budget spent | the loop prints `decide_packet`; the owner decides |
| the two spec-freeze stops (exit 6) | a property of steps 5-7, not a command |

## The two spec-freeze stops (ENS-GSP-FREEZE-001, 2026-11-20)

Two refusals decided by code, neither by a model, both before the first
model call of the arm they sit in. The arithmetic is
`libexec/gsp-freeze` (python3, stdlib only, zero model calls); `bin/gsp`
runs it and spends the verdict.

**Guard 1 - an implementation PR does not amend a specification.** It
computes the branch's own commits (`git rev-list --no-merges
origin/<base>..<head>`, never the PR's net file list) and refuses when
any commit at or after the **implementation boundary** - the first
commit touching a path outside `specs/` - touches a **frozen** path, or
when one commit touches a frozen path and a non-`specs/` path together,
or when a merge commit's own diff carries a frozen path neither parent
brought (`late`, `mixed`, `evil-merge`). Frozen is: any governing
document, `specs/README.md`, `specs/constitution.md`,
`specs/changes/**`, and an `M` or `D` under `specs/**/decisions/`. The
allowed exceptions are exactly three: the generated `specs/state/**`
(while the file still carries its `gsp state write` header), an **added**
decision record, and `specs/**/qa/**`. It runs in `review`, `fix`,
`loop`, `ready`, `wfcheck`, and in `build` and `impl` on the branch the
implementer just pushed - never in `specpr`, `specreview`, `specloop`,
`define`, `crosscheck`, `verify`, `asbuilt` or `paraphrase`, where
editing `specs/` is the point.

**Guard 2 - a build needs an agreed specification.** "Agreed" is
ENS-WORKFLOW-001 §0.3, read as a clause-level score of the document's
`Status:` block **as it stands on the base branch** - never from the
caller's working tree - joined to the `status:` of every decision record
the block names. The verdict classes are `adopted`, `authorised`,
`blocked`, `unresolvable`, `contradictory`, `bare`, `retired` and
`undefined`. It runs in `build`, `build-pr`, `impl` and `feature`, and
its result becomes the `Entry:` line the implementer is handed - the
document, the `Version:` read with it on the base branch, the class and
the clause - so ENS-WORKFLOW-001 §3.2's claim is generated from a
checked fact rather than asserted.

**Both refuse with exit 6**, distinct from `die`'s 1, `halt`'s 2, a
DECIDE packet's 3, a spent round cap's 4 and an invalid verdict's 5, and
each writes one `incidents.log` row (`spec-freeze-stop`,
`spec-agreed-stop`). A guard-1 refusal prints exactly two routes -
`gsp specpr <spec> <branch> "<change>"` for the amendment, or
ENS-WORKFLOW-001 §4.3 where the code disagrees with a clause the
document already carries - and no third.

**Both overrides are recorded, never inferred.** `gsp` sets neither
variable in any arm or profile, and `gate_env_mode()`'s `clean` mode
strips both before a gate runs.

- `GSP_SPEC_FREEZE_OVERRIDE="<direction>, <YYYY-MM-DD>"` is
  ENS-WORKFLOW-001 §2.2's operator direction. A value with no date is
  refused. It is spent against one head sha, recorded in the PR's case
  file and in one `spec-freeze-override` incident row, and must be given
  again after the next push. No default.
- `GSP_SPEC_AGREED_OVERRIDE=<record-id>` is ENS-WORKFLOW-001 §4.5's
  owner direction. It names a decision record that must resolve on
  `origin/<base>`, be `status: accepted`, be `decided_by: owner` and
  carry a `scope:` naming the specification's id - so forging it means
  having the owner merge it, which is the approval it represents. No
  default.

## The spec index: shell fetches, model digests (2026-09-23)

Every clause a round is handed from `specs/` now comes through one deterministic
helper, `libexec/gsp-spec-index` (python3, zero model calls), so a reviewer
never greps a 200 KB document to find a requirement:

| Command | What it returns | Cost |
|---|---|---|
| `gsp index build [out]` | `specs/index.json`: every document's id, version, status, sections with line ranges, requirement rows (tables and `- **FR-nnn:**` bullets, including indented continuations), decision ids, cross-references, and every record under `specs/**/decisions/` | local |
| `gsp index check [--strict] [--json]` | the CI invariants: record headers complete (`status`, `scope`, and `enforced_by` or `revisit_when`), no duplicate requirement ids across table rows and bullet requirements, `Version:`/`Status:` present; unregistered decision ids warn until records exist. `--json` prints the same diagnostics as an array of `{level, path, line, message}` for CI; exit 0 clean, 1 on any hard failure, 0 on warnings only unless `--strict` | local |
| `gsp spec get <doc> <§x.y|FR-nnn|OD-…>` | one clause plus the rows and decisions it names, one line each, capped; a bare bullet id or this document's `ENS-…-FR-nnn` bullet id resolves as `FR-nnn` | local |
| `gsp spec path <doc-id|file>` | the document's current path. An id resolves through the index (exact identity — a brief id never shadows its parent spec), so a document moved to `specs/features/<slug>/spec.md` is still found; a path still resolves as before | local |
| `gsp spec docs` | one line per document: id, version, byte size, requirement count, path | local |
| `gsp spec search "<query>" [--limit N] [--kind any\|requirement\|decision\|section]` | ranked lexical search over every requirement row, section heading and decision: one line per hit, `<score>\t<doc>\t<id>\t<path>:<line>\t<text>`; exit 1 when nothing matches | local |
| `gsp decision status <ID>` | a record header, or the README §8 register row and its state | local |
| `gsp decision index` | the register as markdown, generated | local |
| `gsp decision draft <doc> [out]` | one decision record per README §8 register row plus every OD-/DEC- id the document names, written to `--out` (default `~/.cache/gsp/decisions/`, the same staging area `decide_packet` uses). Fields are sourced only from the row: the status word maps open→proposed, resolved/closed/adopted→accepted, superseded→superseded; the Owner column becomes `decided_by`, a `YYYY-MM-DD` becomes `date`, and `scope` is the document id plus the section where the id first appears. Anything unsourceable is written empty and named in `revisit_when: owner to confirm (<field>)`; `enforced_by` appears only when the row names a test/script path. Never overwrites an existing file — prints `exists: <path>` | local |
| `gsp changes draft <doc> [out]` | splits the document's version-history table into `specs/changes/<date>-<doc-slug>-v<version>.md`, one file per row with the row text as the body, and prints the line that replaces the table: `**History:** see specs/changes/, newest v<newest>`. Neither command edits the source document | local |
| `gsp state write [dir]` | renders the generated `specs/state/` pair | local |
| `gsp state check [dir]` | exits 1 when a committed state file lost its generated-at header or differs from a fresh render; prints which file | local |
| `gsp reading <pr>` | exactly what the next review round is handed: the clauses the PR body names, resolved and capped at `GSP_READING_BUDGET` (6000 bytes) | local |
| `gsp reading pack <ref>... [--budget N] [--depth 0\|1] [--kind any\|requirement\|decision]` | a bounded reading pack for any set of ids, not only a PR body. Each ref is `"ENS-X-001 FR-015"` / `ENS-X-001:FR-015` / `"ENS-X-001 §3.4"` (a doc id followed by a §x.y or requirement token also works as two arguments), a bare decision id, a bare requirement id that exactly one document defines (ambiguous → exit 1 listing the candidates), or a doc id alone (its header block: title, version, status, section list with sizes). First line `# reading pack · corpus <sha> · <k> items · <bytes> bytes`; then the refs in the order given, then the rows and decisions they name once each (depth 1, default 12000 bytes); when the budget would be exceeded packing stops and a final `--- cut: <n> item(s) omitted for budget: <ids…>` names what was left out | local |

`gsp case <pr>` (ENS-GSP-CONT-001) is what a review loop has already
decided, read back from one file per PR at `$GSP_CACHE/case/pr<N>.json`.
Every round of `goose run` is `--no-session`, so round 3's `F2` used to
have no relation to round 1's `F2`; the case file gives each finding a
**stable id** that survives a round, together with its severity, the
status the fixer's own round comment gave it
(`open`/`fixed`/`refused`/`wontfix` - never inferred from a finding's
absence), the round it was first raised in, `new_scope` when that round
is later than 2, and its clause and location. `### F<n> - OWNER - ...`
items are tracked separately as `decisions`, with no status and no
severity, because nothing here resolves them.

It is built deterministically - local round files plus one `gh` call for
the fixer's posted dispositions, no model - by `libexec/gsp-case`, at the
end of every successful `gsp review` and `gsp fix`. Two findings are the
same finding when their `**Where:**` paths match and their
title-plus-`**Rule:**` token sets overlap by the same Jaccard 0.4 that
`stop_if_repeats` has used in production all along. `--json` prints the
file verbatim; `--prior` prints the compact unsettled block a round >= 2
reviewer is handed in place of the PR's whole inline-comment history;
`--rebuild` refreshes it first. `gsp clean <pr>` removes it.

Two ceilings come with it. `GSP_CASE_ROUND_CAP` (default 3, `0`
unlimited) is a per-PR round cap every driver reads from the same
function, so two `gsp loop` invocations against one PR no longer grant
three fresh rounds each; reaching it writes
`$GSP_CACHE/case/pr<N>-escalation.md` and exits 4 without starting
another round. 3 is ENS-WORKFLOW-001 §2.3's own three-rounds-per-PR
budget: the cap used to ship at 5 and so sat two rounds above the
budget it was meant to hold, which is what let rounds 4 and 5 run as
ordinary rounds.

Raising it above 3 takes a stated reason in the same invocation
(2026-10-19, FR-015): `GSP_CASE_ROUND_CAP=6` together with
`GSP_CASE_ROUND_CAP_REASON="owner: release blocker"`, or the equivalent
`--round-cap 6 --round-cap-reason "..."` flag pair on `gsp review`,
`gsp loop`, `gsp build`, `gsp build-pr` or `gsp feature`. The flag wins
where both are given. A raise with no reason is refused before any model
call, naming §2.3 — never a silent fall back to 3 (that would discard
the intent without saying so) and never a silent "cap reached" (which
would be indistinguishable from a loop that had honestly run out of
budget). `0` is the largest raise there is, so it needs a reason too. A
value at or below 3 needs none. Every accepted raise leaves exactly one
`round-cap`/`override` row in `$GSP_CACHE/incidents.log` carrying the
role, the PR, the cap and the reason as given — once per invocation, not
once per round — so a PR whose cap is raised again and again shows up as
a group in `gsp incidents summary` instead of as lost scrollback.

A refusal cites evidence (2026-11-10, FR-016..FR-019). The round
comment already says what was taken and what was refused; what it did
not say is why anyone should believe a refusal. `pr-fix` and
`spec-author` are now told that a `refused` line carries at least one
thing the next reviewer can open — a `path:line`, an `FR-nnn`, an
`OD-`/`DEC-` id, or a `§x.y` — and that a refusal which cannot carry
one is written `F<n> - owner - <question> - default kept` instead,
never as an unevidenced `refused` and never as silence. `pr-review` and
`spec-review` are told the matching half: a refusal citing nothing
openable is not "rejected with evidence" in ENS-WORKFLOW-001 FR-004a's
sense, so the reviewer MAY reopen that finding **once**, naming the
round it was refused in.

`gsp coverage` reads it for you. `libexec/gsp-case refusals <file|->`
splits a round comment's refused ids by whether their reason cites one
of those four forms (`taken`, `accepted` and `owner` lines are never
examined), and `gsp coverage` prints `UNEVIDENCED REFUSAL(S): F…` with
the two ways out. By default that is a **warning** and the exit stays 0,
so nothing changes behaviour on the day it ships; `GSP_REFUSAL_STRICT=1`
makes it exit 2 exactly as an unaccounted finding does. The check is
syntactic — it can tell that a refusal cites something openable, never
that the citation supports the refusal, which is why it warns first.
Every reporting invocation leaves one `refusal`/`warn`|`strict` row in
`$GSP_CACHE/incidents.log`, so the two weeks before the default is
flipped are read with `gsp incidents summary 14`, not from memory
(OD-GSP-CONT-001-004).

`GSP_REVIEW_BEHIND_LIMIT` (default 20, `0` no limit)
refuses to review a branch further behind its base than that, with the
exact rebase commands for the PR's own worktree - and the review clone
now refetches `origin/<base>` from the real remote on every round, not
once at clone time.

`gsp spec search` (2026-09-26) is the deterministic way to find a clause when
its id is unknown: no model, no MCP, no embeddings, nothing beyond python3's
`sqlite3`. The index rows (each requirement's text, bold and backticks
stripped, capped at 400 characters; every heading; every record and register
row) go into an FTS5 database at `$GSP_CACHE/spec-search-<corpus_sha>.sqlite`,
built on first use and reused while the corpus sha matches — a changed spec
means a new sha, a new file, and the old one is deleted. An id-shaped query
(`FR-015`, `ENS-CONV-001`, `OD-…`) is looked up directly first; otherwise the
terms are quoted (user input is never FTS5 syntax) and the first rung that
returns rows wins: all terms, any term, substring (trigram), fuzzy (share of
the query's trigrams). Ranking is FTS5 `bm25()` with `doc_id`, `item_id` as the
tie-break, so the same query over the same corpus prints byte-identical lines;
stderr says when a cache was built or a lower rung was used.

`gsp reading pack` (2026-09-26, step 3 of the spec-access design) is the
bounded reading a recipe or an agent asks for by id instead of reading files by
line ranges: "fetch these clauses at this budget". Every ref resolves through
the same `get`/decision lookups as `gsp spec get`, a clause asked twice appears
once, a depth-1 reference already in the pack is not repeated, and the byte
budget applies to the pack as a whole - the `--- cut:` line says exactly which
ids did not fit, so the caller can ask again narrower rather than guess. The
output is deterministic for a given corpus sha. Every reading recipe
(pr-review, spec-review, pr-fix, impl, spec-author, spec-write, spec-verify
and their DashScope variants) now tells the agent to read specs this way:
`gsp spec search` when the id is unknown, a pack at the recipe's budget
(12000 for reviewers, 8000 for authors and fixers, 6000 for implementers),
`gsp spec get` for one clause; a whole specification file is never read when
a pack or get can serve, and `sed -n` is for code and for checking a spec
line a pack has cited. `gsp reading <pr>` is the same
packing step fed the ids a PR body names; its output shape (the `Resolved by
gsp from index …` header, one clause per `###` block with its depth-1 lines,
then `Decisions named:`) is unchanged, because `pr-review` and `spec-review`
receive it as their `reading` parameter.

`gsp review` computes three recipe parameters from it before any model runs:
`reading` (the resolved clauses; the recipe's own default list applies when the
body names nothing, or with `GSP_READING=recipe`), `decisions` (one line per
decision id the body names, with its recorded state) and `constitution` (the
house rules from `specs/constitution.md`, or README §3 until that file exists).
`gsp fix`, `gsp impl`, `gsp specpr` and `gsp specloop` pass `constitution` too,
so the house-rules block every recipe used to carry verbatim is one text with
one source. Recipe defaults equal the old text, so a caller without gsp sees no
change.

Two reviewer rules ride with the parameters (pr-review, spec-review 2.1.0): a
finding against a decision recorded as accepted, closed or resolved is OWNER by
definition, never MAJOR; and an unknown decision id is one RECORD line. When a
round hits the §2.3 budget, `decide_packet` writes each OWNER finding as a
`status: proposed` record in `~/.cache/gsp/decisions/`, ready to be placed under
`specs/**/decisions/` once the corpus has that folder. `gsp receipts new`
records `index_sha`, and `gsp receipts sync` refreshes it on every receipt it
touches — the corpus the chain was judged against.

`gsp state write` is the committed snapshot of that same corpus plus the open
PR queue, under `specs/state/`: `queue.md`, one row per open PR, and
`decisions.md`, the register with open and proposed first. Each begins with a
`<!-- generated by gsp state write at <sha> -->` header, and the index sha is
the only stamp, so the same inputs re-render byte-for-byte identical. The
queue's columns are opt-in per directory: with `<dir>/queue.columns` reading
`stable` it carries `#`, `Title` and `Branch` only — the three that move just
when a PR opens or closes; absent, it carries six, adding rounds answered,
last review verdict and receipt status; any other word stops the command.
This repository commits the marker, because those three dropped columns moved
on every review round and two were read out of `$GSP_CACHE`, so a committed
value was one machine's cache and `gsp state check` could not pass on a
second machine. The six-column table always renders to
`$GSP_CACHE/state/queue-live.md` and stdout, never into a checkout, and
`gsp state check` compares only the columns the marker selects. The index
deliberately skips `specs/state/`, so the generated files are output, not
corpus — otherwise writing the state would move `corpus_sha`, and
`gsp state check` would see a different sha the moment the files it renders
are on disk.

Why this shape: measured on 2026-09-23, a spec-review round spent 26 of 35
shell commands locating text in `specs/`, and 9 of the last 20 findings were
owner or record items rather than defects. The index removes the first cost;
the decision state removes the second.

## GitHub is the review surface

Findings do not live in `~/.cache/gsp`. They live on the PR, as **inline review
comments anchored at `path:line`** — the shape this repository's rounds are
already written in (all 27 comments on #51 are inline; every review body is
empty). The local file is a mirror, not the source of truth.

    gsp review 51            # reviews, then posts the round to the PR
    gsp findings 51          # pull the newest posted round back down
    gsp post 51 <file>       # post a findings file by hand (retry path)
    gsp checkout 51          # create a worktree for the PR branch on this machine
    GSP_NO_POST=1 gsp review 51    # review without posting

That is what makes a round survive a different machine: reviewer runs on the
laptop, fixer picks the round up on the desktop, and neither needs the other's
filesystem. `gsp fix` now reads GitHub first and falls back to the local mirror
only when nothing is posted.

**The agent never posts.** `pr-review` is still forbidden from running
`gh pr review` or `gh pr comment`; `~/.local/libexec/gsp-review-io` does the
posting, from the extracted report. So what lands on the PR is exactly what you
can read locally, the reviewer keeps no write capability, and a review can never
be posted from the middle of a model's reasoning.

### What anchors and what does not

A comment can only be anchored to a line that is present in the diff. The helper
parses the diff hunks, anchors what it can, and puts the rest in the review body
under "Findings not anchorable to the diff" with the reason — so nothing is
silently dropped. On round 5 of #51: **8 of 9 anchored**, F8 went to the body
because `AvailableSlotPicker.tsx:785` is not in the diff.

`## Checked and clean` and `## Not verified` always go in the body; they are not
about a line.

### Reading a round back

`gsp findings <pr>` reassembles the markdown report from the posted review: the
verdict from the body, the findings from the inline comments (matched to the
review by `pull_request_review_id`, so other people's comments are not picked
up), then the non-anchorable ones and the trailing sections. Round numbers come
from a `<!-- gsp:review round=N head=SHA -->` marker in the body — invisible when
rendered, exact when parsed.

Re-posting the same round is refused unless `GSP_FORCE=1`, so a re-run after a
crash does not duplicate a round.

## Running reviews in parallel

One clone per PR, at `ensans-prs/review-pr<N>`, created on first use:

    gsp review 51 &
    gsp review 52 &        # different clone, no interference

They are **independent clones, not worktrees**, because a worktree shares the
main repository's remotes and the push guard has to bind the reviewer only —
disabling push on a shared remote would disable it for your own work too. The
`.git` here is 17M, so a clone costs a couple of seconds and about that much
disk. Each one gets `remote.origin.pushurl = DISABLED-BY-GSP` and sits on a
detached HEAD at the PR head.

A `flock` on `~/.cache/gsp/review-pr<N>.lock` keeps two reviews of the *same*
PR from yanking the checkout out from under each other. The second command now
waits and retries visibly for up to thirty minutes (one review takes about
25), then continues automatically
when the first reviewer releases the lock. Set `GSP_REVIEW_LOCK_WAIT` to change
the timeout in seconds (`0` restores fail-fast behavior). A timeout prints the
lock path and tells the operator that the same command is safe to resume.

    gsp clean         # remove clones whose PR is done, aged out and clean
    gsp clean 51      # remove one clone and its cached rounds
    gsp clean --locks|--states|--ledgers [--dry-run]
                     # sweep stale lock/state/ledger coordination files
    gsp clean --attempts [--dry-run]
                     # sweep the retained per-attempt captures (below)
    gsp clean --test-tmp [--dry-run]
                     # sweep the gate suite's own work dirs (below) -
                     # and this one runs on EVERY gsp clean anyway

Bare `gsp clean` used to be one `gh pr view` per clone and an unconditional
`rm -rf` for anything that was not `OPEN`. On 2026-12-16 that was 153 of 159
clones already done, and the sweep would have destroyed a dirty one along
with them. It now calls the same selection `gsp doctor --fix` calls, so the
two can never disagree about which clone is a zombie.

The old shared `ensans-prs/review-worktree` is no longer used by `gsp`. It is
left in place in case you use it by hand; delete it when you are ready.

## The read-only reaper: `gsp doctor` (ENS-GSP-PROV-001 §4.5)

`gsp clean` retires files this machine wrote for coordination. What it never
retired is the expensive litter: the worktree of a branch that merged three
weeks ago, the review clone of a closed PR, the lane run directory of a run
that finished. `gsp doctor` reports all of it under five headings and removes
nothing; `gsp doctor --fix` performs exactly the removals the same report
listed.

    gsp doctor        # list, with a reason per artifact. Removes nothing
    gsp doctor --fix  # remove exactly what the bare form listed

The headings are zombie worktrees, zombie review clones, zombie lane run
directories, stale locks and install status. One artifact is one line, with
its own reason, so the report is never silent about why something survived:

    gsp: would remove /home/me/work/gc-pr201 (merged)
    gsp: kept /home/me/work/gc-pr248 (PR still open)
    gsp: kept /home/me/work/gc-pr233 (not yet 48 hours past merge/close)
    gsp: kept /home/me/work/gc-pr219 (dirty tree)
    gsp: kept /home/me/work/gc-pr214 (live lane)
    gsp: kept /home/me/work/gc-spec-x (unresolved)

A worktree or a review clone is a zombie on four conditions, all of them:
its newest PR is `MERGED` or `CLOSED`, more than `GSP_CLEAN_STALE_HOURS`
(default 48) have passed since that `mergedAt`/`closedAt`, `git status
--porcelain` prints nothing, and no live lane's own `cwd` names it. **A dirty
tree is never removed**, however old or however merged its PR is, and neither
is a directory another session is working in. A branch GitHub does not answer
for at all reads `unresolved` and is only ever reported.

`--fix` also deletes the local branch of a removed **merged** worktree: those
commits are already in `origin`'s history under the merge commit, so the
local copy is redundant. A `CLOSED`-but-unmerged branch keeps its name, since
unlanded work has to stay reachable once the checkout is gone.

Liveness is `gsp cockpit snapshot --json`'s own `health`/`lifecycle`, read in
one call and shared by all three directory classes. `gsp doctor` contains no
`kill`, no `/proc` read and no `pid` file open of its own, because cockpit
already corroborates a live lane three ways and a second probe could only
disagree with it. The stale-locks heading is `gsp clean --locks`'s existing
rule, run and reprinted rather than restated, and the install heading is
`sync-goose-config --check`'s manifest rows alone - `--fix` never writes the
install, which only `sync-goose-config --install` does.

One `gh pr list` call decides every PR state on the report, capped by
`GSP_CLEAN_SYNC_LIMIT` (default 500) - the same call and the same cap
`gsp clean --locks` already uses.

## Round numbering

Rounds are counted from the PR itself, not from local state: `gsp` greps the
comment thread for `## Round <n> addressed`, the convention PR #51 already uses.
So the numbering survives a reboot, a different machine, and rounds you did by
hand.

## Gates

`pnpm install` fails in-repo (`EPERM … futime`, Windows mount under WSL), so
`gsp gates` tars the tree to a Linux temp dir, installs there, runs
`validate:catalog` / `check` / `test` / `build`, extracts the failing test set,
and writes it to `~/.cache/gsp/gates-<label>.txt`. Nothing is written back.

`gsp baseline` does the same for `origin/dev` and caches the result; `gsp delta`
diffs the two. That is the difference between "17 failures, same as baseline"
and "17 failures, but not the same 17" — the check specs/README.md §4 asks for
and the one a count alone cannot make.

Note `pnpm` here is 11.15.1 while the repo pins 10.4.1 via `packageManager`. It
has not bitten yet; if a gate result looks impossible, check that first.

## What runs locally, and why it is safe there

The rule the local tier earns its place with: **it never decides, it only
extracts.** Anything that is a count, a set comparison or a verdict is computed
in the shell, deterministically, and the model is handed the result to explain.

| Command | What the shell does | What the 8B model does |
|---|---|---|
| `gsp spec F [sec]` | slices the section out of the markdown by heading level | lists the MUST/SHOULD sentences with their `FR-` / `§` refs |
| `gsp wfcheck <pr>` | fetches the PR body | reports which §3.2 statements are absent |
| `gsp route <spec> "<unit>"` | extracts the `Status:` line, the §0.4 gate, the §8 register rows and the document's heading list | applies §0.3 and §4 to what it was handed |
| `gsp body <spec> …` | extracts the same, plus the cached failing-set delta | composes the §3.2 block, marking absent facts `TODO:` |
| `gsp ready <pr> [label]` | pulls the posted round, the delta and the body | verdicts the three §3.3 conditions |
| `gsp crosscheck <pr>` | fetches the body and the diff (or a gate log) | reports claims the source does not support |
| `gsp gates` | runs the gates, extracts the failing set, `comm`s it against the baseline | explains only the entries `comm` produced |
| `gsp integrate <pr>` | `rev-list --count`, `merge-tree` | **nothing — no model involved** |

That last row is the point. Ahead/behind counts and conflict detection are
exactly the kind of thing the local model gets wrong (it once answered "Tommaso
Moro (2)" for the most-PRs author when Dependabot also had 2), and exactly the
kind of thing git answers exactly and free. So git answers it.

`gsp gates` will not let the model near the failing set either: `comm -13`
produces the new failures, and `testdigest` is told in its own instructions that
the list is authoritative and it may not add to it.

### Feeding the local output upstream

`gsp spec` output can ride into the implementer as an index into the document:

    gsp spec specs/BOOKING_SLOT_PICKER_UX_REDESIGN.md 9 > /tmp/o9.md
    GSP_CHECKLIST=/tmp/o9.md gsp fix 51

`pr-fix` is told the checklist was extracted mechanically, is an index and not
the document, and that where the two disagree the specification wins. That
framing matters, because the extraction is imperfect: scanning §3 of
ENS-WORKFLOW-001 returned 10 obligations with their `FR-007` / `FR-009` / `FR-011`
refs correct in 54 seconds, but it marked every row "Applies when: always" even
for the ones §3.1 makes conditional, and it did not separate the §3.1 spec-PR
obligations from the §3.2 implementation ones. Useful as a map. Not a checklist
to tick.

## `gsp route` is a draft, not a verdict

Measured on 2026-08-28, on the two questions the router is asked:

- **Finding and reading the document — reliable.** Given the heading list it
  picked the right governing section, quoted the `Status:` line verbatim, and
  stopped inventing feature requirements once told not to.
- **The §0.3 judgement — not reliable.** Handed
  `BOOKING_SLOT_PICKER_UX_REDESIGN.md`, whose status line says §9 *"binds
  nothing until the spec round on its PR is clear"*, it **quoted that blocker
  and then answered `AGREED`**. A stated, unresolved precondition on
  implementation means **not agreed** (§0.3), so the correct answer was *waits
  on the register item*. That is FR-010's failure mode exactly — an agent
  picking the convenient half of a line and thereby granting itself a gate the
  owner holds.

So: read the `## Agreed?` block yourself, against the quoted words directly
beneath it. The router's value is that it *fetches and quotes the right words*;
deciding what they mean is a judgement an 8B model does not make. Where the
answer will be acted on:

    GSP_ROUTE_PROVIDER=chatgpt_codex GSP_ROUTE_MODEL=gpt-5.6-sol gsp route …

Two things are decided in shell instead, because a model can be talked out of
them and `comm` cannot:

- **Routing a feature against ENS-WORKFLOW-001 is refused outright.** That
  document owns the *order* in which work happens and is never a feature's
  requirements; asked twice with a UI change, the local model answered "YES,
  this governs it" both times. `GSP_ROUTE_PROCESS=1` overrides it for a genuine
  process change.
- **Truncation is announced.** The §8 register runs to tens of KB and the local
  context is 16K; `gsp route` caps it at `GSP_REGISTER_MAX` and says so in the
  output rather than letting the model answer from a silently clipped register.

## rtk: the filter Goose was not using

`rtk` was wired into Claude Code only — a `PreToolUse` hook in
`~/.claude/settings.json`. Goose has no equivalent hook (`rtk hook` supports
claude, cursor, gemini, copilot and droid, not goose), so until 2026-08-29
every Goose recipe here paid full price for its command output, on the cloud
tiers, which is where it hurts most.

Measured on this machine (`rtk gain`):

| Command | Saved |
|---|---|
| `rtk gh pr diff` | **91.9%** |
| `rtk git diff origin/dev…` | 85.8% |
| `rtk pnpm install` | 42.3% |
| `rtk grep` | 27.8% |
| `rtk read` | 11.5% |

`gh pr diff` is the single biggest one, and it is the core input to both
reviewers. On PR #51: **125,772 bytes raw → 24,278 filtered.** It keeps file
paths and `@@` hunk headers, so the `path:line` citations every review recipe
demands survive it. It does drop context lines — the recipes now say to treat
the condensed diff as a map and still open the exact range with `sed -n` around
a finding.

**It fixed a silent correctness bug, not just cost.** `gsp crosscheck` piped
`gh pr diff` into the local model capped at `GSP_MAXCHARS` (40,000). The raw
diff for #51 is 125KB — so two thirds of it were being cut off with no warning,
and the model was reporting on claims it could not see the evidence for.
Filtered, the whole diff fits under the cap. This is the silent-truncation trap
this README warns about, found in the tooling that warns about it.

Two places deliberately do **not** use it:

- **The gates.** `run_gates` compares the failing test SET against a baseline
  with `comm`. That arithmetic depends on vitest's exact output, and a filtered
  test log would break the distinction between a regression and the baseline.
  Gates run raw, and every implementer recipe is told so explicitly.
- **`gh --json` calls.** Already minimal, and filtering would mangle the jq
  output `gsp` parses.

`GSP_NO_RTK=1` bypasses it. The cloud recipes ask for `rtk` by name and are told
to fall back to the plain command if it is not on PATH, since a Goose session
may not inherit it.

## What the local tier does and does not decide

`gsp wfcheck` is free and takes ~27s. It answers one question well: **is a
required statement missing from the PR body?** — which specification and
version, the §0.4 gate status, the quoted `Status:` line, the gate results,
the outstanding verification.

It does **not** decide whether the specification is actually agreed. On PR #51
it marked C4/C5 "n/a — spec is agreed" from a body that describes §9 as
`Proposed`. That judgement is ENS-WORKFLOW-001 §0.3 reasoning and belongs to the
reviewer. Treat `wfcheck` as a completeness check, never as a verdict.

## What is deliberately not automated

- **Merging.** Both recipes prohibit it in their instructions, and §5 is quoted
  in both. `dev` is a live storefront and merge order has had consequences.
- **The spec round.** ENS-WORKFLOW-001 §2 steps 1–3 are a separate PR that
  carries the spec alone and stops at review. `pr-fix` is instructed that if a
  finding can only be resolved by amending a specification, it must stop and say
  so rather than write the code — that is a return to step 1, not a fix.
- **Approving.** `pr-review` never runs `gh pr review`. Its output is a file you
  read; posting it is your call.

## What PR #52 exposed (2026-08-29)

The first real `gsp define` run. `spec-write` produced a registered
specification and PR #52; round 1 of `spec-review` returned `ISSUES: 9`,
including a genuine catch — a literal `$4,000` in a research quotation, against
house rule 2's absolute no-prices rule. Then it fell over, and the way it fell
over exposed three bugs worth keeping written down.

**Two upstream failures, back to back.** The `spec-author` round hit *"You've
hit your session limit"* on the Claude tier and pushed nothing. The round-2
reviewer then died on an OpenAI `server_error` (500, request
`d0a969f6-62c4-4df0-9d72-fec5f7ee374b`). Neither is a defect here — but what
the orchestrator did about them was.

**Bug 1 — round numbering collided.** `rounds_done` counts `## Round N
addressed` comments, which only an *author* posts. When the author died it
posted nothing, so round 2 was numbered "round 1" again. `next_round` now takes
the max of answered rounds and **posted reviews** (`review_rounds_posted`
already existed and was unused for this).

**Bug 2 — a failed round deleted a successful one.** The reviewer wrote to
`pr<N>-round<r>.md` and, on failure, `rm -f`'d it. With the collision above,
that erased round 1's good findings. Extraction now goes to a `.partial` file
which is installed over `$out` only on success; a failed run never deletes a
file it did not write. The findings survived anyway — they were already posted
to the PR, and `gsp findings 52` pulled them back. That is exactly what "GitHub
is the review surface" is for, and this is the first time it paid.

**Bug 3 — an author that pushed nothing was not noticed.** The loop went
straight on to review an unchanged PR, spending a full cloud review to
rediscover findings it already held. `define` and `build` now compare the
branch head before and after the author/fixer; if it did not move, the round
did not happen, and they halt naming the resume command — `gsp specreview <pr>`,
**not** `gsp define`, which would open a second PR for the same document.

The shape of all three: the pipeline assumed its agents either succeed or
crash, and a cloud agent has a third state — it runs, burns its budget, and
returns nothing. Every loop that spends money on the next step needs a
did-anything-actually-happen check between them.

Not fixed: there is no retry. A transient 500 still ends the run, and the fix
is to re-run the same command once the upstream recovers.

## Gotchas found while building this

- **The reviewer must not delegate its JUDGEMENT** (revised 2026-08-31). The
  first live run spawned subagents and spent twelve minutes retrying
  `gh api repos/ensans/prs/51` — a wrong path the local 8B invented — before it
  was killed. The response was a blanket `delegate` ban in `pr-review`,
  `spec-review` and `spec-verify` plus `GOOSE_SUBAGENT_MAX_TURNS=1`. That
  overshot: the failure was **network access inside a subagent**, not
  delegation. Measured over the three days to 2026-08-31, the ban cost real
  money — 1,980 `shell`/`Terminal` calls on paid models against 9 `delegate`
  calls, a 220:1 ratio, with `gpt-5.6-sol` and Opus running their own `rg`.
  The ban is now scoped instead of blanket. Every cloud recipe carries the same
  clause:
    - **allowed** — mechanical enumeration over files already on disk, where
      the answer is a list and its correctness is checkable at a glance;
    - **forbidden** — verdicts, severities, any reading or application of a
      spec clause, and *any* network call (`gh`, `curl`, `git fetch`,
      `pnpm install`). Fetch remotely yourself, write it to a file, delegate
      reading the file. That single rule is what actually kills the `gh api`
      loop.
    - **the evidence rule** — a subagent's answer is a LEAD, never evidence.
      No `path:line` from a subagent reaches a report until the calling model
      re-opens the line itself. Reviewers must declare every delegated question
      in a `## Delegated` section, marked `confirmed` or `discarded`; a finding
      built on an unconfirmed lead may not appear.
    - **one round per question**, with `GOOSE_SUBAGENT_MAX_TURNS=4` in the
      review paths (was 1) and `6` globally. Hitting the cap means the wrong
      thing was delegated.
  Verified end-to-end on 2026-08-31: a Luna parent delegated a `routeMeta`
  enumeration, the local subagent answered correctly from `deltest/`, and the
  parent re-ran `rg` itself before reporting.
- **`impl` and `pr-fix` were never told delegation existed.** Neither recipe
  mentioned `delegate` in either direction, which is why 215 Opus `Terminal`
  calls in three days were grunt work. Both now carry the clause above.
- **The review clone needs executable dependencies.** Before starting the
  reviewer, `gsp review` checks `pnpm exec vitest --version`. If unavailable it
  links a PR worktree (or main checkout) dependency tree only when
  `pnpm-lock.yaml` is byte-identical; otherwise it runs a visible
  `pnpm install --frozen-lockfile`. The recipe must attempt `gsp gates` as a
  fallback rather than silently classifying local gates as unavailable.
- **The CLI interleaves tool calls with the answer.** `gsp review` keeps the
  whole trace in `pr<n>-round<r>.raw.log` and extracts the report from the last
  `## Verdict` heading to EOF. Without that, the fixer would be handed the
  reviewer's shell history as if it were findings.
- **Give the local model the RIGHT source of truth, or it will confidently
  report that everything is missing.** The first wiring of `gsp crosscheck`
  compared the whole PR body against a gate log. Every row came back MISSING —
  correctly, since a build log contains no specification — and the model then
  built a page of alarming conclusions on top of the category error. It now
  extracts the body's own `## Gates` section (falling back to lines naming a
  command or a count) and checks only that against the log. Same model, same
  recipe: 5 focused rows in 73s instead of 8 wrong ones in 130s.
- **A loose keyword grep is a bad narrowing.** The intermediate version filtered
  the body for `test|build|check|...` and dragged in prose that merely mentioned
  a test file, which the model then reported as a mismatch against a build log.
  Narrow structurally (by heading), not lexically.
- **`gpr` was taken** — it is an alias for `git pull --rebase` in your zsh
  config, and a shell alias silently wins over a script on `PATH`. Hence `gsp`.
- **`git fetch origin pull/N/head:branch` refuses** when that branch is checked
  out. The review clone now fetches to `FETCH_HEAD` and checks out detached,
  which is what you want for a reviewer anyway.

## Verified on 2026-08-28

- `gsp baseline` against `origin/dev`: `install`, `validate:catalog`, `check`
  and `build` all pass; `test` reports **exactly 17 failures, all in
  `server/tryon.test.ts`** — the baseline specs/README.md §4 documents, now
  cached at `~/.cache/gsp/baseline.txt` and diffable with `gsp delta`.
- `gsp wfcheck 51`: 27s, free, correctly located every §3.2 statement in the
  PR body.
- `gsp status`, `gsp rounds`, `gsp worktree`: read PR #51 as 4 rounds answered
  on `feat/booking-calendar-any-date-impl` in `ensans-storefront-booking`.
- `gsp gates` on the PR #51 worktree: 17 failing, `comm` against the cached
  baseline reports **no new failures** — independently matching what the
  reviewer concluded from its own run. The local digest correctly stayed silent.
- `gsp integrate 51`: 9 ahead of `dev`, 0 behind, clean tree, nothing to merge.
  No model involved.
- `gsp spec … DELIVERY_WORKFLOW_SPECIFICATION.md 3`: 10 obligations with
  `FR-007` / `FR-009` / `FR-011` refs correct, 54s, free.
- `gsp crosscheck 51 booking`: verified `pnpm check` clean, 17/628, build and
  `validate:catalog` clean against the actual log — and correctly flagged that
  the body's Prettier claim is **not** supported by it, because `gsp gates` does
  not run Prettier. 73s, free.
- **A real review round 5 on PR #51**, on Codex (Claude ACP was out of credit).
  ~11 minutes, 9 findings — 3 BLOCKER, 3 MAJOR, 3 MINOR — each citing a clause
  and a `path:line`, plus twenty "checked and clean" entries and seven items it
  explicitly declined to claim. It ran the gates itself against an independent
  `origin/dev` baseline and confirmed the failing set matched. It changed
  nothing: no commit, no comment, no review state. Output in
  `~/.cache/gsp/pr51-round5.md`.

  Note what the three blockers are: two are process findings (a spec amendment
  that travelled with its implementation; an implementation begun without an
  explicit no-issues round) and one is a house-rule violation (copy asserting
  availability the client cannot know). A reviewer given the specification finds
  those. A reviewer given only the diff does not.

## Reading actual spend: `gsp usage`

The Goose desktop cockpit groups spend by **provider**, so `gpt-5.6-sol`,
`gpt-5.6-terra` and `gpt-5.6-luna` all collapse into one `chatgpt_codex` row
and the Codex ladder looks like it never fires. It does — over the three days
to 2026-08-31, Luna and Terra were the two most-used models by call count. What
the cockpit was really showing is that Sol, at 30% of calls, was **79% of
spend**.

`usage_ledger` in the sessions database has the true per-call model, so:

    gsp usage [days]        # default 7
    gsp usage [days] --json # the same report as one JSON document

prints calls, tokens, cost and share per **provider and model** with its tier,
the frontier tier's share of spend, per-role turn percentiles, and a
**delegation health** block: `shell`+`Terminal` calls on paid models against
`delegate` calls, broken down by role. That ratio is the number to watch — it
was 220:1 before the delegation rules were scoped, which is the whole reason
the local tier looked unused.

Three things it deliberately will not do (ENS-GSP-TELE-001):

- **Guess a tier.** Every tier comes from `libexec/models.json`, keyed
  `"<provider>/<model>"` — a `usage_ledger` row has no provider column, so the
  provider is joined from `sessions.provider_name`. A pair the registry does
  not name renders `unregistered`, and a row whose provider cannot be resolved
  at all renders `unregistered (no provider)`, tallied separately so a registry
  gap and a `sessions` gap are never confused. Neither is ever a bare `?`.
- **Guess a price.** A cost is known if and only if `usage_ledger.cost` is
  non-`NULL`. The registry's `cost_per_1m_*` rates exist for lint and for
  rate-shopping by eye; they are never multiplied against tokens to
  manufacture a figure Goose itself declined to record. Ollama rows show
  `unknown`, not `0.00`: a local call is unpriced, which is not the same fact
  as a call that cost nothing.
- **Show a share of a partial total.** Below 90% cost coverage every spend
  percentage is withheld and the coverage figure is printed in its place. The
  cost-coverage line itself always prints, for calls and for tokens.

A rung the ladder names but the registry does not — or names with
`served_on_plan: false` — fails `bash tests/run`. That is the gate the
2026-09-15 `qwen3-coder-plus` incident went without: three ladder entries the
Token Plan does not serve, discovered by a live `404 model_not_found` on every
call rather than before merge.

## Cost tiers and a scoped retrospective (ENS-GSP-JUDGE-001)

`libexec/models.json` carries two fields beside `tier`:

- **`cost_tier`** — one of `FREE`, `LOW`, `MID`, `HIGH`, `UNPRICED`. A COST
  ranking, where `tier` is a CAPABILITY one. The two enums share no value, so
  no reader can conflate them: both Sonnet entries sit at `tier: STANDARD` and
  at different cost tiers, which is the whole reason the field exists.
- **`cost_multiplier`** — relative **quota weight within one
  provider's plan**, never money. That provider's cheapest
  `served_on_plan` entry is `1.0` and every other served rung of the same
  provider is expressed against it. It is not derived from any
  `cost_per_1m_*` field and for a subscription entry it
  cannot be: all three of those rates are `0` on every subscription entry, so
  the derivation would return one number for three rungs. **A comparison
  across providers is undefined** — a Codex Token Plan allowance and a Claude
  subscription allowance are different things. `10.0` is not ten times the
  money; `gsp-models lint` asserts ORDER, never magnitude.

Today: `claude-acp` is `claude-sonnet-5` `LOW`/`1.0`, `claude-sonnet-5[1m]`
`MID`/`2.0`, `claude-opus-5[1m]` `HIGH`/`10.0`; `chatgpt_codex` mirrors it with
`gpt-5.6-luna`, `gpt-5.6-terra` and `gpt-5.6-sol`. Local models are `FREE`/`0`
and every `rate_known: false` entry is `UNPRICED`/`null`.

**The expansion.** `gsp-models cost-ladder <provider>:<cost_tier>` turns a cost
ladder into ordinary `"<provider> <model>"` rungs: that provider's served
entries at the named tier ordered by multiplier ascending, then the same
provider's entries at the next tier up. It stops there — `MID` steps nowhere
and a `HIGH` entry is refused at the entry as well as at the step, so no
spelling of a cost ladder puts a judging role on a frontier rung. When every
rung of one is unavailable the role is not escalated outside it: `retro` is
skipped and its deterministic report stands alone, and any other of the eight
refuses and names the rungs.

**The retrospective is scoped.** `sessions.db` is one machine-wide file, and
the retrospective's token query windowed on time alone — so both repositories'
reports got every call on the host. The two 504-hour reports of 2026-12-15 are
byte-identical in their `== token usage ==` block, 8,937 calls and 157,929,703
input tokens each, while grouping the same calls by `sessions.working_dir`
splits them 5,662 / 2,853 / 2. The attribution was already on disk and simply
not joined. It is joined now: the per-command retrospective counts only the
sessions its own run ledger recorded, and `gsp retro <hours>` counts only
sessions whose `working_dir` is the repository root or under it. A call whose
session resolves to no working directory is reported on its own line and
attributed to no repository, and so is a pre-FR-015 run-ledger row whose
session column is `-`.

**And budgeted.** The model receives exactly two things and reads nothing else:
the deterministic report, and a code-assembled digest of the session
transcripts for those same sessions. One budget governs the hand-off, the
existing `GSP_RETRO_REPORT_BYTES`, whose default is now **120,000** — the
report is assembled first and the digest fills what is left, so the digest is
cut first and a report at the budget leaves none of it. The whole report stays
on disk at `$GSP_CACHE/retro/<label>.report` either way.

## Residual risk, stated plainly

The push guard and the detached HEAD stop the reviewer touching the branch via
git. They do **not** stop it calling the GitHub API through `gh`, which uses your
token, not the remote URL. Nothing in the reviewer recipe has a reason to, and
it is told not to — but the guarantee there is instruction, not mechanism. A
read-only token for the reviewer would close it properly.

## The fallback ladder (automatic, 2026-09-02)

The manual overrides below still work, but they are no longer the first line of
defence. Every model call in `gsp` goes through one function, `goose_run`, and
that is where the ladder lives.

It sorts an upstream failure into five classes, because they want five different
answers. The strings come off the real traces in `~/.cache/gsp/*.failed.log`:

| class | what it looks like | what happens |
| --- | --- | --- |
| `quota` | `Rate limit exceeded: The usage limit has been reached.`; Claude's `You've hit your weekly limit · resets 5am` / `monthly spend limit` / `session limit`, all carrying `"errorKind": "rate_limit"` | cross to the **other provider** — the subscription is spent, retrying is pointless for hours |
| `transient` | `server_is_overloaded`, `service_unavailable_error`, `server_error` | retry the **same** model, 15s then 30s |
| `context` | `prompt is too long` | step to the next rung; a smaller sibling will not help, a different one might |
| `action_limit` | `I've reached the maximum number of actions I can do without user input.` — Goose's own turn budget, **not** an upstream error, and it exits 0 | step to the next rung. A fresh session gets a fresh budget and finishes the remainder |
| `auth` | `Unauthorized`, `invalid_api_key` | **stop**. Swapping would hide a credential problem you need to fix |

Matching is confined to Goose's own `Ran into this error` block, with one
necessary exception: `action_limit` has no error block to match against, so it is
matched over the whole output and the phrase is spelled out in full, to stop a
diff or a review that merely *mentions* an action limit from discarding a run
that actually succeeded. A bare search for `503` or `401` across a run's output
would read a line number in a diff as an outage and throw away a good review.

The two newest classes were both found the hard way on PR #79 (2026-09-08):

* `action_limit` used to fall through to the `ok` short-circuit, because Goose
  exits 0 and prints no error marker. The ladder recorded the rung as a success,
  never retried and never stepped down, and `gsp build` halted at its own "the
  fixer made no commit" check with six findings fixed across 22 files stranded
  uncommitted in the worktree — plus a halt message blaming tier or credits that
  were in fact fine.
* Claude's **weekly** wording was absent from the `quota` patterns even though
  its monthly wording had been added for precisely this reason. Every Claude cap
  in `fallback.log` therefore read `fail`, which retires the rung outright
  instead of waiting out a window that reopens at a known hour.

### A failure `gsp` caused is not a failure of the provider's (2026-10-19)

The five classes above are all *upstream* failures. A sixth class, `local`,
is the opposite: it is `gsp`'s own failure, and it is deliberately not in
that table.

An attempt is `local` when it matched none of the phrase sets above, ran
for `GSP_LOCAL_MAX_SECONDS` (default 5) or less, and never printed Goose's
own `goose is ready` banner. A run that never became ready never reached a
provider at all — an unparsable recipe, a missing binary, a bad argument —
and the next rung can no more fix that than it can fix a rejected
credential. So `local` **stops**, exactly as `auth` does: no same-rung
retry, no swap, and nothing written to the circuit breaker.

The banner is the whole distinction. A refusal that arrives in under five
seconds *before* the banner is still classified by the class that owns it:
a rejected credential is `auth`, a spent window is `quota`, a refused
connection is `transient`. And a run that printed the banner is never
`local` however fast it then failed — it reached a provider.

This matters because the alternative was measured. Over the 14 days to
2026-10-19, `fallback.log` held 19 `fail` rows; 16 of them were six
complete ladder walks in which every rung was exhausted inside one second.
Every rung of those walks was charged a loss no provider caused, moving
five rungs' ok-rates by up to four points. One `local` row replaces each
such walk.

### The breaker fires on every failure class, not on quota alone

A spent window is not the only fact about a rung that outlives the
process that found it. `spec-verify` paid for two failed Codex rungs on
every call it made, and the storefront's granite retro rung failed 754
times out of 754, because the breaker only ever wrote on `quota`.

`transient`, `fail`, `context`, `auth` and `timeout` now take the same
escalating cooldown (15m, 1h, 4h, capped), recorded on the rung's own
`providers.json` entry with a `class` field naming the latest one. The
count is the *rung's*, not the class's: a failure of any of them
increments the one count. `local`, `action_limit` and `empty` still
write nothing, for the reason above: they are `gsp`'s own stop.

Three rules keep it honest:

- **Once per episode.** `transient` retries the same rung `GSP_RETRIES`
  times; the write happens after the last of them has failed, so one
  upstream episode is one consecutive failure. The one exception is a
  `transient` the *verdict post-condition* produced — see below.
- **Half-open.** Once a rung's `until` has passed, the next attempt is
  let through whole. A success clears the entry; a failure takes the
  step *after* the one that expired, never back to 15m.
- **A stated reset wins.** While a `quota` refusal's own parsed reset
  time is still ahead, a failure of any other class leaves that entry
  untouched. One entry never runs two cooldown clocks at once.

The count does not decay with the cooldown. It falls on a success, or
on `gsp probe clear <provider> <model>` - which is why
`gsp probe lint` refuses, rather than warns, when a role's rung-0 pin
has `GSP_CIRCUIT_FLOOR` (default 3) failures in a row. It runs at
profile-authoring time, outside any lane's wall clock, so a refusal
costs a rerun of the command instead of a wasted lane.

Under `GSP_NO_FALLBACK=1` a role has one rung and no ladder to name
instead, so an open circuit there stops the lane with that rung and its
`until` in the message. The return code is unchanged.

### One argument is capped at 128 KB, whatever `ARG_MAX` says (2026-11-27)

`--params key=<value>` is ONE argv string, and Linux caps a *single* argv
string at `MAX_ARG_STRLEN` = 131072 bytes however much room the 2 MB
`ARG_MAX` leaves. A larger value does not truncate and does not warn:
`execve` refuses it with `E2BIG`, the shell prints
`/usr/bin/env: Argument list too long`, and the attempt is classified
`local` by the rule above. Issue #201 — a 134,777-byte PR diff made
`gsp skeptic` fail before Goose started on every large PR, recorded the
verdict `unavailable`, and spent one of `GSP_SKEPTIC_MAX_RUNS` doing it.
(Since v1.3.0 an `unavailable` run charges nothing either way — the cap
counts verdicts, not attempts, issue #216.)

Every value a caller knows can be large now goes through `param_bound`,
which keeps at most `GSP_PARAM_MAX_BYTES` (default 100000) bytes of it
and, where it cuts, ends the value with one explicit line naming the
original byte size and the way to read the rest — for the Skeptic's diff
that is `git diff <merge-base>..HEAD` in the review clone the run
already stands in. The parameter list is unchanged: no path is handed to
a role in place of the text it asked for.

And a `local` failure no longer costs the Skeptic a run. No rung was
asked, so it writes no `unavailable` record against a head nothing
judged, and still stops loudly with one `skeptic-unavailable` row
(FR-021). Since v1.3.0 `skeptic)` charges `GSP_SKEPTIC_MAX_RUNS` only
once a valid envelope is in hand, so no failure of any class costs a
run of the cap.

### Every non-`ok` attempt's output now outlives the attempt

Each attempt's capture used to be a `mktemp` file deleted by `goose_run`'s
own `RETURN` trap, and the incident record kept only what a
`Ran into this error` grep found. An attempt with no such block therefore
recorded an empty detail and the output that would have explained it was
gone — 67 of 152 `model` incidents in that same window, and 19 of 19 of
the `fail`-result ones.

Every attempt that is not `ok` now keeps a capped copy at
`~/.cache/gsp/attempt-<recipe>-<run-id>-<k>.log`, mode 600: the last
`GSP_ATTEMPT_LOG_BYTES` bytes (default 8192), because the end is where a
failure's own words are. `<k>` counts attempts, not rungs, so a same-rung
retry cannot overwrite the evidence a repeated failure is made of, and the
`<recipe>` field keeps two roles that share one run id from overwriting
each other. An `ok` attempt keeps nothing, and the original capture is
still deleted on return.

`gsp clean --attempts` retires them on the same two-condition rule
`--ledgers` already uses: older than `GSP_CLEAN_STALE_HOURS` (default 48)
**and** the pid embedded in the name is dead. There is no archive step —
the file is already a capped copy of transient output, so
`retro/ledger.tsv` is never touched.

## The gate suite's own work dirs: `clean --test-tmp` (ENS-GSP-PROV-001 §4.6)

`bash tests/run` builds a throw-away corpus under
`${TMPDIR:-/tmp}/gsp-index-test.XXXXXX` and removes it in an `EXIT` trap.
A run that is `SIGKILL`ed, loses power or sleeps through its own timeout
never reaches that trap, and the tree stays — several thousand files each,
on the filesystem every later `mktemp` needs. Nothing swept them.

    gsp clean --test-tmp [--dry-run]   # sweep them explicitly

**It runs on every `gsp clean` anyway** — bare, with a PR number, or with
any other class flag — because an operator who has to know the flag exists
is an operator who finds out when `/tmp` is already full. The rule is two
conditions in a fixed order, liveness first:

1. Each work directory has a `.pid` sibling naming the `tests/run` process
   that owns it, the same shape `g.XXXXXX` already uses. A sibling naming a
   live pid keeps the directory **at any age** — `bash tests/run` takes the
   better part of twenty minutes, and must never be swept out from under
   itself. No sibling, or a sibling whose pid is dead, is unowned.
2. An unowned directory goes when it is also older than
   `GSP_CLEAN_TEST_TMP_STALE_HOURS` (default 2, hours) — **this one class's
   own setting**, and deliberately not FR-011's `GSP_CLEAN_STALE_HOURS`,
   which keeps its 48-hour default and its meaning for every other class
   `gsp clean` sweeps (`--locks`, `--states`, `--ledgers`, `--attempts`).
   A gate run finishes in well under an hour and condition 1 above already
   protects a still-running one at any age, so no legitimate
   `gsp-index-test.*` directory is ever two hours old — one knob per class,
   not a pair an operator could apply to the wrong one. Setting
   `GSP_CLEAN_STALE_HOURS` has no effect on this class at all.

The class is scoped to that one pattern. It does not match `g.XXXXXX`
(`gsp clean --gates-tmp`'s own ground, ENS-GSP-GATES-001) and it does not
match `gsp-freeze-*` (ENS-GSP-FREEZE-001's).

Before sweeping, `gsp clean` reads the temp filesystem's free-space and
free-inode percentages (`df -P` and `df -i -P`). When **either** is at or
below `GSP_CLEAN_TMP_MIN_PCT` (default 10), condition 2's
`GSP_CLEAN_TEST_TMP_STALE_HOURS` floor is dropped for that
run and every unowned directory goes regardless of age — a run close to
full frees everything it safely can. Inodes are read as well as blocks
because a temp filesystem full of small trees runs out of inodes first.

Afterwards it re-reads both. Still at or below the floor, it names each
surviving directory with the condition that saved it and then both
percentages against the threshold, on stderr:

    gsp: kept /tmp/gsp-index-test.Ab12Cd (live pid 48123)
    gsp: /tmp is still short on space: 41% of its blocks and 7% of its
         inodes are free, at or below the 10% floor
         (GSP_CLEAN_TMP_MIN_PCT) - a later command needing a temp file
         here will fail against this, not against anything it did

That report is advisory: it never changes the exit status. A directory
whose `rm -rf` cannot take the whole tree off disk (EBUSY, a sibling
process still writing) is named on stderr **once** and recorded in
`$GSP_CACHE/clean-stuck.list`. Later runs retry it silently — removal is
cheap and idempotent, and a transient EBUSY often clears — and the path is
pruned from the list by the run that confirms it is gone.

Rung 0 is always whatever the **recipe** pins, so recipes stay the single source
of truth for tiering and the ladder is purely the chain below them. Rungs are
ordered so the first fallback *crosses providers* — that is the one that
survives a spent subscription — and only then steps down in capability. The
**last rung is always DashScope** (added 2026-09-08):

| role | rung 0 (recipe) | rung 1 | rung 2 | rung 3 (floor) |
| --- | --- | --- | --- | --- |
| `pr-review` | codex sol | **claude opus** | codex terra | dashscope deepseek-v4-pro |
| `impl`, `research`, `spec-research` | claude opus | **codex sol** | claude sonnet | dashscope qwen3.8-max |
| `pr-fix`, `spec-write` | claude sonnet | **codex terra** | claude opus | dashscope qwen3.8-flash |
| `spec-review`, `spec-verify`, `spec-draft` | codex terra | **claude sonnet** | codex luna | dashscope qwen3.8-max |
| `spec-author`, `docs` | codex luna / terra | **claude sonnet** | codex terra | dashscope qwen3.8-flash |
| judging roles | claude sonnet-5 | claude sonnet-5[1m] | — | — |
| local | ollama granite | codex luna | — | dashscope deepseek-v4.1-flash |

The local rung exists for Ollama being down, not for quota — granite has none.

The eight **judging roles** — `ready`, `retro`, `testdigest`, `specscan`,
`wfcheck`, `crosscheck`, `validate`, `repl` — name a COST TIER rather than a
model (ENS-GSP-JUDGE-001 FR-004/FR-007), and their two rungs are whatever
`claude-acp:LOW` expands to in `libexec/models.json`. There is no third rung
and no frontier one: a cost ladder never yields a `cost_tier: HIGH` entry
(FR-005), and when both rungs are unavailable the role is not escalated
outside the ladder (FR-006) — `retro` is skipped and its deterministic report
stands alone, and any other of the eight refuses and names the rungs. They
ran on `ollama granite-agent` until 2026-12: measured over 27.0 days, 773 of
773 `retro` rows on that rung failed, against a median input of 892 bytes.

### Why the DashScope floor exists

> **Superseded in part, 2026-09-15 — "floor" now names a *property*, not a
> *position*.** Everything below about pay-per-token surviving a spent
> subscription still holds and is still why the rung is worth having. What no
> longer holds is the claim that it "goes last": `deepseek-v4-pro` leads
> `pr-review` and `glm-5.2` leads `spec-author`, both on fit. See the Peer tier
> in "The routing rule". The argument below explains why these models are the
> ones still answering in an outage; it is not an argument that they belong at
> the bottom when everything is healthy.

Rungs 1 and 2 are both *subscription* providers, so a single spent window can
take out the whole ladder. That is not hypothetical: on 2026-09-07 the `impl`
role lost claude opus (weekly limit), codex sol (subscription limit) and claude
sonnet (weekly limit) within twenty seconds, `goose_run` printed `every rung for
'impl' failed`, and `gsp build continue ENS-ANSWERHUB-001` died at step 5 with a
clean worktree, no commit, no PR and no receipt. The spec had merged two hours
earlier and the implementation simply never started.

DashScope is pay-per-token with no subscription cap, so it is the one rung that
is still answering exactly when the others are not. It goes **last**, not first,
because a demoted review is a weaker gate on what merges — it is a floor, not a
preference. For the same reason the floor model is chosen per role: `spec-review`
and `impl` get the frontier reasoner (`qwen3.8-max`) rather than the standard
tier, because those two are the roles where the tier *is* the point.

Two things have to be right for the rung to work, and both were wrong before:

* `~/.config/goose/custom_providers/dashscope.json` must point at the host the
  key belongs to. An `sk-sp-` **Token Plan** key is rejected by the ordinary
  `dashscope-intl.aliyuncs.com` host with `401 invalid_api_key`; it only works
  against `token-plan.<region>.maas.aliyuncs.com`.
* The model names must be ones the plan actually serves. `qwen3-coder-plus`,
  `qwen3-coder-flash` and `kimi-k2.7-code` return `404 model_not_found` on the
  Token Plan, so a ladder rung naming them dies just as dead as a spent
  subscription. List what is served before adding a name:

      curl -s "$BASE/models" -H "Authorization: Bearer $DASHSCOPE_API_KEY"

`gsp probe` now probes the DashScope rungs alongside the subscription ones, so a
mis-set base URL or a renamed model shows up there instead of at 3am mid-build.

Note the interaction with waiting: `on_limit=swap` only parks on the **last**
rung, which is now DashScope. A DashScope `quota` classification means a spend
cap rather than a subscription window, so `GSP_WAIT_MAX` will idle where it used
to retry — set `GSP_ON_LIMIT=fail` if you would rather the run stop.

### Waiting instead of demoting

Swapping is right when the work is checkable downstream. It is wrong when the
tier *is* the point: a review demoted to terra is a weaker gate on what merges.
So the ladder can park instead.

    GSP_ON_LIMIT=wait  GSP_WAIT_MAX=14400  gsp review 61

That polls with `probe.yaml` — one tool-free turn, ~50 tokens, and free once the
provider is actually refusing — and resumes **on the original model**. Waiting
itself spends nothing.

`define`, `build`, `build-pr`, `loop`, `specloop` and `feature` set
`GSP_WAIT_MAX=14400` (4h) for themselves, because they run unattended and
aborting mid-PR costs more than waiting. They still try the swap first; the wait
is what happens when the whole ladder is spent. One-shot commands still fail
fast unless you ask otherwise.

### Seeing it

    gsp probe            # which providers answer right now (6 probes, ~15s)
    gsp probe lint       # refuse a rung-0 pin already in a bad streak
    gsp fallbacks [n]    # what the ladder did: rung, result, per-rung tally
    gsp wait <provider> [model] [min]   # queue a build behind a spent window

`~/.cache/gsp/fallback.log` gets one row per model call. A column of `quota` on
one rung is the signal to **retier that role**, not to keep swapping.

    GSP_NO_FALLBACK=1    # one rung only — for measuring a model, not shipping
    GSP_RETRIES=<n>      # attempts per rung on a transient error (default 2)
    GSP_NOVERDICT_RETRIES=<n>   # …but 1 when the cause is "no verdict"

### A no-verdict rung is retried once, not twice (2026-12-26)

A reviewer run that exits cleanly but leaves no `## Verdict` heading and
no extractable envelope fails its post-condition, which demotes the rung
to `transient` so the ladder can try the next provider. Until now that
demotion also bought the full `GSP_RETRIES` budget: the identical,
unproductive question was re-asked on the identical rung up to three
times before any provider swap. Ninety-two incidents in one month went
that way, each costing about six minutes and 360k tokens.

A rung that produced no verdict on the first retry is not showing
evidence it might produce one on the second — nothing about the prompt,
the recipe or the provider changed between attempts. So that one cause
is bounded by `GSP_NOVERDICT_RETRIES` (default 1, so two attempts) while
every other transient cause keeps `GSP_RETRIES`. The bound is selected
from the demotion itself, not from the message text: a network error on
a `pr-review` attempt is classified `transient` by phrase and still gets
the full budget, and so does the `push` kind's own unmet check.

The incident row now also says *what* was wrong. When `VERDICT_LIB` is
readable, `goose_run` asks `gsp-verdict reasons` about the same capture
the extractor just read and appends its answer, so the detail field
reads `post-condition unmet: no verdict: <reason>; <reason>` instead of
the bare six words. It is best-effort — an unreadable library, a failing
command or empty output all leave the fixed phrase exactly as it was.

### Granular review tiering (opt-in)

`gsp usage 14` is blunt: `gpt-5.6-sol` is 40% of calls and **84% of spend**, at
~53K input tokens per call. The reviewer is the cost, and the Codex limit it
trips is what used to stop the pipeline.

Not every review round is worth frontier. Round 1 is — it is the first full read
of the diff against the specification, and a finding missed there survives to
merge. A later round re-reading a handful of fix commits is a different job.

    GSP_REVIEW_AUTOTIER=1 gsp loop 61

Rounds >= 2 with under 150 changed lines across under 8 files run on
`gpt-5.6-terra`. Round 1 never does, and neither does any PR touching `specs/` —
a spec change riding an implementation PR is itself a section 2 step 5 violation
the reviewer has to be sharp enough to catch. Caps are `GSP_AUTOTIER_LINES` and
`GSP_AUTOTIER_FILES`.

**Off by default.** It trades reviewer sharpness for tier on the gate that
decides what merges. Turn it on deliberately.

### What was NOT demoted, and why

`pr-review` stays on Codex while `impl` stays on Claude. That split is not an
accident of pricing — it is the only reason the review is independent of the
implementation. Putting both on the same model would be the largest single
saving available here and it would quietly delete the property the whole
workflow is built on. `docs` moved sol -> terra (2026-09-02) because it writes
*from* verified source rather than judging, and no reviewer reads it.

## GitHub: no failover, only fail-safe (2026-09-03)

There is no second GitHub. Nothing in `gsp` can fail *over* the way a model call
can, so the only honest strategies are to retry what is transient and to fail
**safe** — never cheap — on everything else.

Fail-cheap is what the code did, and it was worse than crashing. Two bugs, both
silent, both found by pointing a stubbed `gh` that always fails at the
orchestrator:

1. **`next_round` defaulted to `echo 0` when `gh` failed.** An unreachable
   GitHub made a PR sitting at round 7 review as **round 1** — overwriting
   `pr61-round1.md` with the new findings and posting a misnumbered review over
   the top. The comment above that function already describes fixing this exact
   class of bug once; the `|| echo 0` reintroduced it for the offline case.
2. **`gsp loop`'s push guard compared two empty strings.** It proves the fixer
   pushed by reading `head_of` before and after. When `ls-remote` failed both
   reads were empty, `[[ -n $b ]]` short-circuited, and a fixer that committed
   **nothing** read as success — so the loop went round again and re-reviewed an
   unchanged PR at full frontier cost.

What replaced them:

| call | policy |
| --- | --- |
| transient (5xx, rate limit, secondary rate, DNS, reset, TLS) | retry 3x, 5s/10s backoff |
| 404, bad flag, revoked token | fail immediately — retrying delays the report and changes nothing |
| reads that decide state (`next_round`, `rounds_done`, `pr_branch`) | never default; degrade loudly or refuse |
| the loop's push guard | `remote_head_or_die` — refuses rather than guessing |
| a completed review that cannot be posted | the **outbox** |

### The outbox

A finished review is tens of thousands of frontier tokens, and posting it is the
last step. If GitHub is down at that moment the findings are queued, not lost:

    gsp outbox          # what is held
    gsp outbox flush    # replay when GitHub is back

`post_review` re-queues on failure, so a flush that dies part way through leaves
the rest intact, and it verifies the review actually landed before clearing a
file. It also refuses to treat "GitHub cannot tell me whether round 3 is posted"
as "round 3 is not posted" — that is how a duplicate review appears the moment
the API recovers.

The local cache high-water mark is now a **floor on the round number in every
case**, not only offline. A round held in the outbox is invisible to both GitHub
counts, and without the floor the next review would reuse its number and
overwrite the file it had just written.

## The action log

Every failure — model, GitHub, gate — appends one tab-separated line to
`~/.cache/gsp/incidents.log`:

    when  pid  kind  subject  result  detail

Because the failures worth acting on are the **repeated** ones, and until now
each was a line of scrollback in a terminal that has since been closed.

    gsp incidents recent [n]      the tail
    gsp incidents summary [days]  counts by kind/result, worst offenders
    gsp incidents digest [days]   failure groups: count, first/last seen, example
    gsp incidents improve [days]  remediation proposals from a cloud tier

### Why `digest` has no model in it

The first version handed the log to granite and asked it to group and count. It
reported **2x** for a group the log says is **5x**. Counting is arithmetic, and
this README is already blunt about what an 8B is unreliable at. `awk` cannot get
it wrong, so awk does it and no model is involved.

`gsp incidents improve` is where a model earns its place: `incident-review.yaml`
(Codex Terra, read-only, with the fallback ladder behind it) reads the
deterministic report *alongside `~/.local/bin/gsp` and the recipes*, cites
`path:line` for each recurring group, and classifies it **WEATHER** (an upstream
hiccup the retry already handles — no change) or **DESIGN** (gsp reliably doing
something that fails). The counts are handed to it as authoritative and it is
told never to recompute them.

Two guardrails are written into that recipe, because they are the proposals a
cost-driven analyst would otherwise reach for: it may not suggest putting the
reviewer and implementer on the same model, and it may not suggest an agent
merge or a gate be relaxed. It is also told that "nothing here needs changing"
is a good answer — on its first real run it correctly called both recurring
groups weather and proposed nothing.

## When a cloud tier runs dry

Claude ACP returned *"You're out of usage credits"* on the first live review
(2026-08-28). Both roles take per-run overrides, so a dead tier is a flag, not a
blocked pipeline:

    GSP_REVIEW_PROVIDER=chatgpt_codex GSP_REVIEW_MODEL=gpt-5.6-sol gsp review 51
    GSP_FIX_PROVIDER=claude-acp       GSP_FIX_MODEL=claude-opus-5[1m] gsp fix 51

`pr-fix` and `spec-write` default to `claude-sonnet-5[1m]` (2026-08-31). Only
roles with an **independent reviewer downstream** were demoted: the fixer is
re-reviewed each round, and the spec writer is checked by `spec-verify` and
`spec-review`. `impl`, `research` and `spec-research` stay on Opus — a first
push and the evidence briefs everything else is built on have no such check.
Both demoted recipes carry an escalate-rather-than-guess clause: unsettled spec,
ambiguous clause, unexplained gate failure, or the word "presumably" means stop.

The three implementation roles used to share one override, so escalating the
fixer silently moved the implementer too. They are now separate, and each falls
back to `GSP_FIX_*` so the old blanket form still behaves as it always did:

    GSP_FIX_MODEL=claude-opus-5[1m]         gsp fix 51      # fixer only
    GSP_SPEC_WRITE_MODEL=claude-opus-5[1m]  gsp define ...  # spec writer only
    GSP_IMPL_MODEL=claude-opus-5[1m]        gsp build ...   # implementer only

Running both roles on the same model works but costs you the independent second
opinion, which is most of the value. Prefer swapping which role moves.

A run that dies mid-flight still writes a file. `gsp review` now checks the
output for a `## Verdict` heading and, if it is absent, renames it to
`*.failed` and exits non-zero — so the fixer is never handed a rate-limit
message as if it were findings. `gsp fix` re-checks the same thing.

## Files

**On the main path** (what `define` and `build` actually call):

- `~/.config/goose/recipes/spec-write.yaml` — problem statement -> a registered spec + PR (cloud)
- `~/.config/goose/recipes/spec-review.yaml` — reviews the document (cloud, read-only)
- `~/.config/goose/recipes/spec-author.yaml` — addresses spec findings, round 2+ (cloud)
- `~/.config/goose/recipes/impl.yaml` — first push of an implementation (cloud)
- `~/.config/goose/recipes/pr-review.yaml` — reviews the diff (cloud, read-only)
- `~/.config/goose/recipes/pr-fix.yaml` — addresses code findings (cloud)
- `~/.config/goose/recipes/ready.yaml` — the §3.3 conditions (local, free)
- `~/.config/goose/recipes/specscan.yaml` — obligations checklist (local, free)
- `~/.config/goose/recipes/probe.yaml` — provider liveness, one tool-free turn (~50 tokens). Not a workflow step: the fallback ladder calls it, and so does `gsp probe`.
- `~/.config/goose/recipes/incident-review.yaml` — reads the failure log plus the gsp source and proposes remediations (cloud, read-only). Called by `gsp incidents improve`.

**Off the main path**, still callable, kept because they are useful alone:
`spec-verify` (as-built cross-check of any document — worth running against the
older specs, whose descriptive claims rot silently), `route`, `wfcheck`,
`prbody`, `crosscheck`, `testdigest`, `research`, `docs`, `validate`, `repl`,
`comms`, `ghwork`.

**Superseded by `spec-write`** and unused by anything now — `intake.yaml`,
`spec-research.yaml`, `spec-draft.yaml`. They were a three-agent chain doing
what one agent does in `define`. Delete them when you are confident in the
replacement.

- `~/.config/goose/recipes/intake.yaml` — narrative breakdown (local, free)
- `~/.config/goose/recipes/spec-research.yaml` — evidence base for a new spec (cloud, read-only)
- `~/.config/goose/recipes/spec-draft.yaml` — authors a NEW spec + registers it (cloud)
- `~/.config/goose/recipes/spec-verify.yaml` — as-built cross-check (cloud, read-only)
- `~/.config/goose/recipes/route.yaml` — step 0, entry point (local, free)
- `~/.config/goose/recipes/spec-author.yaml` — steps 1–2, spec-only PR (cloud, writes `specs/` only)
- `~/.config/goose/recipes/spec-review.yaml` — step 3, reviews the document (cloud, read-only)
- `~/.config/goose/recipes/pr-review.yaml` — step 6, reviewer (cloud, read-only)
- `~/.config/goose/recipes/impl.yaml` — step 5, first push (cloud, writes code, never `specs/`)
- `~/.config/goose/recipes/pr-fix.yaml` — step 5, fixer (cloud, writes + pushes)
- `~/.config/goose/recipes/prbody.yaml` — §3.2 body composer (local, free)
- `~/.config/goose/recipes/ready.yaml` — §3.3 ready check (local, free)
- `~/.config/goose/recipes/wfcheck.yaml` — §3.2 body check (local, free)
- `~/.local/bin/gsp` — the orchestrator (backups: `gsp.bak.*`)

`gpr` was the obvious name and is already an alias for `git pull --rebase` in
your zsh config. Hence `gsp`.

## Cockpit usage compatibility (2026-09-16)

Cockpit v0.2.2 cannot import the timestamp shape in this Goose v1.47 database. `~/.local/bin/cockpit` now wraps the original `/usr/local/bin/cockpit`, refreshes an allowlisted metadata snapshot using `~/.local/bin/goose-cockpit-sync`, and keeps it current every three seconds while cockpit runs. Restart an existing cockpit to load `~/.config/agent-cockpit/config.toml`.

The snapshot at `~/.local/share/goose/cockpit-usage/sessions.db` contains only session IDs, model names, providers, timestamps and token counters. No transcript, tool output, credentials, or customer data is exported. The original Goose database is read-only. Cockpit counts Goose sessions, while `gsp usage` counts model calls.


### Review publication guard

A completed review that cannot be published now returns a nonzero status, preserving findings in the outbox and stopping author/fix loops before stale findings can be used. Pending reviews also block a resumed loop before any paid model call. Recover just the affected PR with `gsp outbox flush 101`; plain `gsp outbox flush` remains a global replay and should only be used intentionally.


### Explicit primary document for coordinated spec PRs

When a PR amends several documents, use `GSP_SPEC_DOCUMENT=specs/CONVERSION_TRACKING_SPECIFICATION.md gsp specloop 101` to keep refinement and the printed implementation handoff attached to ENS-CONV-001. The override must be a changed non-README Markdown document under `specs/`. Existing invocations retain their original first-document default. This selects the handoff document; a clean review still does not adopt it or close its owner/implementation gates.


## Install drift: the post-merge step (2026-10-06)

This repository ships not only the shareable `~/.config/goose` files but also
the `gsp` orchestrator (`bin/gsp`) and every `libexec/` helper it needs. Those
land in `~/.local` only when `sync-goose-config --install` runs; cloning the
repo does not install them, and a merged goose-config PR does not run on this
host until that step happens. Once a goose-config PR merges, therefore,
`sync-goose-config --install` is the next step, as part of this project's own
merge flow (`INSTALL.md` states the same thing). The install manifest
(`install-manifest.txt`) is the single source of truth for what that command
copies, and `gsp` now prints a one-line drift banner at command start whenever
the installed copy falls behind `origin/main`.
