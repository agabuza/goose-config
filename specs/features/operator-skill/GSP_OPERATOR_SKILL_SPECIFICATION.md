# GSP Operator Skill — One Carried Procedure for Claude Code Sessions

**Specification ID:** ENS-GSP-SKILL-001
**Status:** `Proposed` — ENS-GSP-SKILL-001-ADOPT and all nine of
OD-GSP-SKILL-001-001 to -009 are `accepted` in `decisions/` (-007
refines which Claude model reviews when Codex is spent, never the
identical one; -008 makes Claude the committed default checker for
every checking role in both profiles and Codex an operator-chosen
re-pin; -009 makes the operator agent run the live install itself and
removes every wait on an owner command from the procedure — see each
record's own `date:` field). Building the implementing PR may begin.
**Version:** 1.4.3
**Date:** 2026-12-02
**Owners:** the repository owner (adoption, and the six decisions, all
accepted 2026-10-22; the two-vendor operating mode of §0.6, decided
2026-11-09; the interactive brainstorm companion of §0.7, requested
2026-11-10 and narrowed by their request of 2026-11-25; the
Claude-first checking mode of §0.6, decided 2026-11-22 and 2026-11-25;
the no-owner-command procedure of §0.8, requested 2026-11-26); no
other approver.
**Map:** A Claude Code operator skill for `gsp`, installed by
`sync-goose-config` and drift-gated; the EGM brainstorm it documents is
an optional companion, not a gate.
**Related specifications:** ENS-GSP-INSTALL-001 (FR-001 the manifest and
its destination mapping, FR-005 the drift surface, FR-007 the banner,
FR-008 INSTALL.md agreement — this unit amends FR-001 and FR-008, §4.6),
ENS-GSP-QUOTA-001 (FR-001 the four verdicts, OD-GSP-QUOTA-001-001 the
soft/hard rule the skill restates as procedure), ENS-GSP-CONT-001 (the
per-PR round cap and FR-015's override flags), ENS-GSP-GATES-001
(§4.6, the env-documentation rule this follows), ENS-GSP-CORPUS-001
(this corpus's layout, and §0.3's rule that correcting a root
`README.md` line the same change falsifies is not the reserved phase-2
split — FR-021 rests on it), ENS-GSP-HYG-001 (FR-004 the
description/escalation lint and FR-005 the registry check, both of
which FR-020's new recipe pins must still pass — this unit obliges the
implementing PR to amend FR-004's acceptance sentence, §4.13),
ENS-GSP-INDEP-001 (FR-016 the identical-rung drop the swap rule of
§0.6/FR-005 leans on, FR-020/FR-024 the named fallback rung and the
two profiles' pairs it owns, FR-014 the `same-vendor fallback`
provenance label — `PR #190`, merged as v1.0.8, added the Skeptic's
row to both at the spec level; the matching `bin/gsp` edit stays a
separate implementing PR, per that document's own §4.4),
ENS-GSP-SKEPTIC-001 (FR-024 the Skeptic's own
`GSP_SKEPTIC_PROVIDER`/`_MODEL` steady pin this unit names in a
profile for the first time, FR-031's item 1 the merged `PR #190`
fulfils; §5.13 ask mode and its FR-037/FR-038 — the mandatory
pre-drafting step `gsp` itself runs, which is why §0.7 and §4.14 no
longer call the EGM brainstorm the upstream step; that document's
v1.2.0 and this unit's v1.3.0 are the same specification PR),
ENS-GSP-COCKPIT-001 (FR-003/FR-004 the launch record's third file,
`launch.json`, amended into FR-014 by this same PR; the matching
`scripts/launch` edit stays a separate implementing PR, per that
document's own FR-040),
and the constitution's H-01, H-02, H-03, H-04, H-05 and H-06.

## 0. Scope notes and open questions

### 0.1 This unit writes an operating procedure, not a feature

Nothing here changes what `gsp` *does*. No line of `bin/gsp` and no
helper under `libexec/` is touched (§5). What it adds is a Claude Code
skill — a directory of text and three bash scripts — that an agent
session loads instead of re-deriving the procedure from a 1,734-line
README, 362 lines of `gsp help` and the leftover lane scripts of the
last run. A reviewer who finds this unit changing orchestrator *logic*
has found a defect in the implementing change, not a design choice.

**One bounded exception, from v1.0.2.** The two-vendor mode of §0.6
makes three recipes' rung-0 pins and one root-`README.md` note agree
with the operator rule FR-005 states, so that a lane run without a
profile routes the way one run with it does (FR-020, FR-021). That is
a routing *default*, not logic: the only recipe keys that move are
`settings.goose_provider`, `settings.goose_model`, the one
`description:` sentence naming the pin, and `version:` (H-03). No
recipe's `instructions:`, `prompt:`, `parameters:` or `extensions:`
block changes, and no `GSP_*` knob is added. §3, §5 and §7 are amended
to that width and no wider.

**A second bounded exception, from v1.4.0.** FR-023's refusal to nest
a lane touches `bin/gsp` at exactly two points: `goose_run()`'s
exported marker and the one refusal check every lane-starting arm
shares — never a role's provider, model, ladder or verdict logic. §3,
§5 and §7 are amended to that width and no wider.

The skill is therefore judged on two things and no others: that every
pointer in it resolves against the code at the commit under review
(§4.11, the drift guard), and that it carries the procedure rather than
a copy of the documents it points at (§4.2, OD-GSP-SKILL-001-002).

### 0.2 Why the skill lives here and not in Claude Code's memory

Claude Code's auto-memory is the thing already tried, and §2 measures
why it did not hold. It is keyed to one project directory, so the
memory written while operating `gsp` from the storefront checkout is
invisible to a session started in the goose-config checkout — which is
the checkout this corpus's own PRs are worked from. It stores facts, not
runnable steps. And it goes stale silently, because nothing compares it
to the code. A skill in this repository inverts all three: it is
user-level and so directory-independent (OD-GSP-SKILL-001-006,
`accepted`), it carries scripts that run, and it is gated by a test in
the same repository as the code it describes (§4.11).

### 0.3 The skill is not the writers' instructions

`gsp`'s writer and reviewer roles are driven by recipes under
`recipes/`, which the model sees as a recipe and never as a Claude skill.
Every rule that binds a writer stays in its recipe. This skill binds the
*operator* — the Claude Code session that chooses an entry point,
sources an env profile, launches a lane and reads the result back. The
two never share text: a rule that belongs to both is written in the
recipe and *pointed at* from the skill (§4.2).

### 0.4 The two delegated calls, accepted at their drafted defaults

**Accepted on 2026-10-22.** The two questions this section held open
are the owner's and are now `accepted` in `decisions/`, each at the
default this section already recorded — neither default changed, so no
requirement in §4 moves. What was accepted:

- **OD-GSP-SKILL-001-005 — the skill's name.** `gsp-operator`. Every
  path in §4 reads `skills/gsp-operator/`, and §4.1, §4.6 and §4.8 name
  it directly rather than through a placeholder.
- **OD-GSP-SKILL-001-006 — user-level or per-repo install.**
  User-level, `~/.claude/skills/gsp-operator/`. The rejected
  alternative is a per-repo `.claude/skills/` in each target checkout,
  which would reintroduce exactly the directory-scoping §0.2 exists to
  remove, and would need one copy per checkout.

Nothing in this document is open. All six delegated calls — the home
repository, the pointers-not-copies rule, the merge policy, the
agents-may-iterate grant, the name and the install level — are
`accepted` (§2.6). A future delegated record here that supersedes or
narrows an accepted one is accepted on the owner's merge of the PR
that records it, per constitution H-07.

### 0.5 What the implementing PR may not quietly widen

The skill is the deliverable; the scripts are three, named in §4.10, and
no fourth is added. `merge-gate` never merges — it is a gate and a
printed command line, and §4.10 FR-013 states that as a prohibition,
not a preference, because the one thing an operator skill must never
grow is a way to merge on its own authority (H-05,
OD-GSP-SKILL-001-003).

### 0.6 Two-vendor mode, Claude-first (owner, 2026-11-09/22/25)

Since 2026-11-09 two subscriptions are live: Claude (`claude-acp`) and
Codex (`chatgpt_codex`). The DashScope platform (DeepSeek, Qwen, GLM)
is gone, and with it every rung and every pin this unit's two env
profiles and three of their sibling recipes still name (§2, measured
2026-11-09). Codex session capacity has since been the repeated
bottleneck, and the owner moved every checking role onto Claude by
default (OD-GSP-SKILL-001-008, `accepted`, 2026-11-25):

> 2026-11-22: "Make sure we're not stuck with Codex reviewers because
> there's no session capacity on Codex. Everything should run purely
> on Claude, swapping between Opus and Sonnet for reviews."
>
> 2026-11-25: "If we run out of Codex capacity, switch between the
> available Claude-based models to unblock yourself." — extended on
> the same date to apply to this skill and to the storefront profile.

The owner's decisions, binding, and recorded here because FR-005's
profiles are where an operator reads them:

1. **Claude checks first, for every checking role, in both profiles.**
   Writers (`spec-research`, `impl`, `spec-write`, `spec-draft`,
   `spec-author`, `pr-fix`, `docs`) keep running on `claude-acp` as
   before — the goose-config lane's on Opus (`claude-opus-5[1m]`), the
   storefront lane's on Sonnet (`claude-sonnet-5[1m]`). The six
   checking roles — `spec-review`, `pr-review`, `spec-verify`, the
   post-READY amendment round, the paraphrase check and, named in a
   profile for the first time by this amendment, the Skeptic
   (`GSP_SKEPTIC_PROVIDER`/`_MODEL`,
   `GSP_SKEPTIC_FALLBACK_PROVIDER`/`_MODEL`; ENS-GSP-SKEPTIC-001
   FR-024) — follow one rule, stated once rather than as two
   per-profile lists because the rule is the same rule in each: *the
   checker is the other Claude model from the writer, and the
   fallback is the writer's own model, which serves only a PR another
   model wrote.* So: goose-config's writers are Opus, its checkers
   are Sonnet with a named Opus fallback; the storefront's writers
   are Sonnet, its checkers are Opus with a named Sonnet fallback.
   `spec-verify` and `spec-paraphrase` cannot follow this rule and are
   named as exceptions, not left for a reader to find a gap — FR-005
   states why and what each keeps instead.
2. **Both profiles set `GSP_DASHSCOPE=0`.** Unchanged since 2026-11-09.
3. **Codex is optional, never a default.** An operator MAY re-pin a
   checking role's provider/model pair to `chatgpt_codex` for one run,
   in the *lane's* own copy of the profile, but only after `gsp quota`
   shows that exact rung `ok` (`quota.md`'s re-pin procedure, FR-006).
   This replaces the 2026-11-09 rule that a spent Codex reviewer falls
   back to Claude: Codex is no longer the steady state a round falls
   back *from*, so nothing falls back to it either — an operator
   reaches for it by choice, never by default, and the named Claude
   fallback pair stays committed either way.
4. **The committed recipe defaults follow the same rule** — three
   recipe pins (FR-020) and a dated note in the root `README.md`
   (FR-021), both from v1.0.2 and both already on `claude-acp`;
   neither is reopened by this amendment (§3).

Pinning every checker to Claude costs cross-vendor independence,
accepted as a cost and recorded in OD-GSP-SKILL-001-008: a checking
round is same-vendor by construction now, not only on a deviation from
a cross-vendor steady state, and ENS-GSP-INDEP-001 FR-014's provenance
line labels every such round `same-vendor fallback` whether the rung
that served was the committed checker pin or its named fallback.

OD-GSP-SKILL-001-007 (`accepted`, 2026-11-10) answered the narrower
question this amendment generalises: which Claude model serves, and
that it is never the identical one. That answer does not change; it
is no longer only a fallback's shape, because rule 1 above makes it
the steady state's shape too. The guard that enforces "never the
identical model" in code is ENS-GSP-INDEP-001 FR-016, which — unlike
when OD-GSP-SKILL-001-007 was drafted — is now written and accepted
(v1.0.7) and already read by `bin/gsp` for every checking role FR-008
closes its list over — `spec-review`, `pr-review`, `spec-verify`, the
two `-amendment` recipes and `spec-paraphrase`. The Skeptic is not
among them: FR-008's `INDEP_CHECKING_ROLES` does not yet name
`skeptic` (`bin/gsp:cap_history_write`), so `indep_checking_role("skeptic")`
returns false and the family-partition/identical-drop block the guard
runs (`bin/gsp:classify_out`) never consults a Skeptic pin. An identical
Skeptic pin is therefore not yet refused by code; see the follow-up
paragraph below.

Pinning every checker to `gpt-5.6-terra` moved the storefront lane's
`pr-review` off its designed frontier seat (`gpt-5.6-sol`,
`reviewer_pair` at `bin/gsp:reviewer_pair`) onto the standard tier while Codex
was the default checker; with Claude now the default, that consequence
no longer applies to the committed profile, only to a round an
operator re-pins under point 3.

**Follow-up, not attempted here.** Two gaps were left for `PR #190`,
merged into ENS-GSP-INDEP-001 as v1.0.8, rather than closed by this
unit:

- FR-008 now names `skeptic` (v1.0.8), closing this gap at the spec
  level; its code counterpart, the `INDEP_CHECKING_ROLES` list, does
  not yet (a separate implementing PR, per that document's own §4.4),
  so FR-016's identical-rung drop does not yet run for the Skeptic —
  an identical `GSP_SKEPTIC_PROVIDER`/`_MODEL` pin is not refused by
  code today, even though rule 1 above states it never should be one.
  Closing the remaining gap is landing that implementing PR, which is
  FR-016/FR-008's enforcement reaching the Skeptic in code, not a new
  rule.
- ENS-GSP-INDEP-001 FR-020 appends exactly one named fallback rung per
  checking role and its own §5 names "a second fallback rung, or a
  fallback ladder" a non-goal. Under rule 1 a role whose checker tier
  and whose fallback tier are both spent has nowhere further to go
  within this document's means: letting a checking role swap
  `claude-sonnet-5[1m]`<->`claude-opus-5[1m]` more than once needs its
  own ENS-GSP-INDEP-001 FR-020 amendment, which is not this one.

`PR #190`, merged, added the Skeptic's row to FR-020/FR-024
(ENS-GSP-SKEPTIC-001 FR-031 item 1) and closed the first gap above by
adding `skeptic` to FR-008's list — at the spec level; the matching
`bin/gsp` edit is the separate implementing PR that document's §4.4
defers. Neither gap adds a second fallback rung, and neither
does this unit.

**H-06.** This stays inside the boundary. Which vendor checks a
storefront PR is how `gsp` runs ENS-WORKFLOW-001, not what
ENS-WORKFLOW-001 says: the workflow's steps, its verdict vocabulary
and its merge gate are untouched, and neither this PR nor its
implementing PR edits `agabuza/ensans-storefront` or its corpus. The
storefront env profile is a file in *this* repository.

### 0.7 The interactive brainstorm is an optional companion

Owner request, 2026-11-10, **narrowed by their request of 2026-11-25.**
As of 2026-11-10 there was no adversarial challenge before drafting at
all: `gsp define` wrote the document from the problem statement it was
handed, and the first objection arrived from a reviewer after the PR
already existed. google/elephant-goldfish-model's `egm-brainstorm`
skill performs an interactive version of that challenge and already
runs in Claude Code, so this unit adds no `gsp` code and no new
orchestrator behaviour — only a documented hand-off from that skill's
output into `gsp define` (§4.14 FR-022).

**What changed on 2026-11-25.** The owner asked for the challenge to be
a step `gsp` itself runs and that no entry point can skip, and
ENS-GSP-SKEPTIC-001 §5.13 is that step: **ask mode**, a skeptic read of
the owner's own request over five fixed areas, run as the mandatory
first step of `define`, `specnew`, `specpr`, `feature` and two
conditional arms, stopping the lane at exit 7 before it drafts
(ENS-GSP-SKEPTIC-001 FR-037, FR-038). So the hand-off below is **no
longer "the upstream step"**: the mandatory upstream step is ask mode,
and the brainstorm is an **optional interactive companion** an operator
may run before writing the brief. It is kept, not retired, because it
does what ask mode cannot — converse with the operator while the brief
is still being formed, in their own session — and it cannot be the
mandatory step, because it is a plugin invoked by hand and an
unattended lane cannot run it (OD-GSP-SKEPTIC-001-024).

Three boundaries keep it a companion and not a dependency:

- **Optional, and upstream of the brief rather than of the lane.** No
  entry point requires it; a session that skips it is still operating
  this skill correctly, and the step a session may **not** skip is
  `gsp`'s own ask mode, which the lane runs for it. The companion is
  reachable from one Step 1 row and one reference file, and from
  nowhere else.
- **Installed by the operator, not by this repository.** EGM is a
  Claude Code plugin the operator installs once; it is not a line in
  `install-manifest.txt`, so FR-016's mapping, FR-018's drift surface
  and hard rule 5 are all untouched (§5).
- **Its output is scratch, never a tracked file.** The brief is an
  input to `gsp define`, not a document this corpus carries, and
  `gsp define` still writes the specification.

**H-06.** Documenting an optional step a human takes *before*
`gsp define` changes nothing ENS-WORKFLOW-001 says and nothing the
storefront workflow can observe: no verdict, no round, no gate and no
merge policy moves, and neither this PR nor its implementing PR edits
`agabuza/ensans-storefront` or its corpus. The same holds for the
2026-11-25 narrowing: ask mode's own gate is
ENS-GSP-SKEPTIC-001's to specify and `gsp`'s to run, and all this
document does is stop claiming a step that document now owns.

### 0.8 No step waits on an owner command (owner, 2026-11-26)

Overnight 2026-11-26, the live install was stale until the owner ran
`sync-goose-config --install` by hand (#191), and separate overnight
PRs sat on `gsp decide <pr> --skeptic …` and on a per-head freeze
waiver (#192/#197 — a separate ENS-GSP-FREEZE-001 amendment, cited
here as evidence and not duplicated). The owner, verbatim:

> Regarding the commands, I should not have to be involved in the
> workflow at all. It should be fully organized and orchestrated by
> the agent running it (you) or within the GSP functionalities
> themselves.

This is `OD-GSP-SKILL-001-009` (`accepted`, 2026-11-26). It changes
two things this skill carries and adds one procedure row:

1. **Hard rule 5 (§4.7 FR-009) is no longer "the owner runs the
   install."** The operator agent runs `sync-goose-config --install`
   itself, from a clean checkout of `origin/main`, whenever the drift
   banner FR-012 names reports the live install is behind. The
   owner's merge to `main` is the approval of *what* gets installed;
   running the already-approved install is no longer withheld from
   the agent. No lane writes the live install any other way — that
   half of the rule is unchanged.
2. **Hard rule 1 (§4.7 FR-009) keeps its cap, and adds what happens at
   it.** The round cap itself is still the owner's to raise (unchanged
   substance); reaching it with a `BLOCKER` or `MAJOR` still open is
   now something the operator records in its report and moves past,
   onto other work, rather than a point where the session waits.
3. **One new hard rule (§4.7 FR-009, a seventh).** "A verdict or gate
   is resolved by `gsp`'s own rules; the operator reports, it does not
   wait." This generalises rules 1 and 5 above and covers every other
   gate this skill names — the Skeptic's verdict
   (ENS-GSP-SKEPTIC-001 §5.7, `OD-GSP-SKEPTIC-001-019`) foremost among
   them, since that document's own resolution rules are what a
   session operating this skill meets most often.

**What it does not do.** It does not let the operator merge on its
own authority (H-05, FR-010, hard rule unchanged); it does not let the
operator touch the live install any way other than
`sync-goose-config --install` from a clean `origin/main` checkout; and
it does not reopen any of `OD-GSP-SKILL-001-001` to `-008`.

## 1. Purpose

Owner request, 2026-10-22: "create a skill for GSP usage, so that agents
fully understand the GSP workflows without having to go through all the
GSP setup every time I initiate a task."

Every new Claude Code session that operates `gsp` pays the same startup
cost. It must learn which of the entry points fits the situation, which
of two target repositories it is pointed at and which env file selects
it, which provider pins the owner last asked for, how to launch a lane
that outlives the tool call, and which of a dozen one-line mistakes the
last session already made. None of that is in the code, and none of it
survives the session: it was in the lane scripts and the stacked env
file of the run that happened to be last (§2).

The result is measurable and was measured. The 2026-10-18..21 run left
its operating procedure as 33 shell scripts in a working directory, and
a single env file whose answer to "which reviewer" is the eleventh of
eleven stacked overrides. One recurring mistake — polling a running
`gsp` instead of waiting on it — cost 1,398 turns and 371M context
tokens in the fortnight to 2026-10-18 before the retro named it.

This unit makes the procedure a tracked, installed, gated artefact: one
directory in this repository, installed to the user's skill directory by
the same command that installs `bin/gsp`, and failed by this
repository's own gate the moment it names something the code no longer
has.

## 2. Evidence

Measured 2026-10-22 on this host, against this worktree's `HEAD`
(`e1fc895`) and the live state the problem statement cites. Figures the
problem statement stated and this section corrects are marked.

**The startup cost is real, and larger than stated.**

- **`GSP_*` knobs.** Stated: 116. Measured: 83 names appear in
  `gsp help`, 127 are read by `bin/gsp` itself, and 138 appear across
  tracked files (`bin/`, `libexec/`, `recipes/`, `config.yaml`,
  `sync-goose-config`).
- **README.** Stated: 1,647 lines. Measured: 1,734 (`README.md`).
- **Subcommands.** Stated: ~20. Measured: 44 distinct command names in
  `gsp help`'s command rows, and 45 counting `help`, which dispatches
  but prints no row of its own (§4).
- **`gsp help` itself.** Not stated. Measured: 362 lines, of which the
  env block below `bin/gsp:resolve_spec_die`'s `Env:` line is the bulk.
- **Target repositories.** Stated: 2. Confirmed: the default, and
  `agabuza/goose-config` selected by `~/work/gsp-goose-config.env`.

Each correction makes the case stronger, not weaker, and each is the
measurement the skill's §4.9 first step exists to keep honest.

**The procedure really was the leftover scripts.**
`~/work/night-2026-10-18/` holds 393 files, of which 33 are `*.sh`;
the lane scripts the problem statement names are all present
(`wbuild.sh`, `wbuild2.sh`, `sfix.sh`, `wfix.sh`, `wfixonly.sh`,
`specchain.sh`, `rv-batch.sh`, `rv109.sh`, `rv116.sh`, `rv118.sh`,
`rv120.sh`, `rvg.sh`, plus `wimpl.sh`, `wspec.sh`, `wdef.sh`), fifteen
of them lane drivers. `~/work/night-2026-10-18/gc.env` sources
`~/work/gsp-goose-config.env` and then stacks dated overrides labelled
`D8`, `D10`, `D13`, `D14`, `D21`, `D32`, `D45` and `D46`: `D13` moves
the reviewer from Codex Sol to Terra, `D21` moves it to Sonnet, and
`D32` makes it alternate between Terra and Sonnet through an inline
shell function with its own turn-counter file. The file's current
reviewer is not readable without executing it.

**The recurring mistakes are each attributable.**

- **`+x` dropped under `core.fileMode=false`.** `git config
  core.fileMode` reads `false` both in this worktree and in
  `~/work/goose-config`. The stale memory file (below) already records
  `chmod +x bin/gsp libexec/gsp-spec-index tests/run` as the workaround
  — a workaround that only holds if the gate is verified from a fresh
  checkout of the commit.
- **`gsp state write` with the wrong `gsp` or env.** `gc.env`'s `D8`
  had to redefine `gsp()` as a shell function over `$GC/bin/gsp`
  precisely because the installed copy was not the one under test.
- **`bin/gsp` invoked by a relative path.** PR #109, merged, is titled
  "pass recipes by absolute path so a reviewed PR cannot supply its
  reviewer's recipe".
- **A READY PR tested without merging current main.** PR #109's body
  records its head `81873fb` as `54c29b4` plus a merge of `origin/main`
  `c3a957b` (#112), with a conflict in `tests/calibration` and
  `tests/hardening`'s shim changed to match #112 — the combination,
  not any one PR, is what broke.
- **Polling a running `gsp`.** `~/work/night-2026-10-18/
  MORNING-REPORT.md` row C7: "1,398 poll turns / 371M ctx in 2 wk",
  adopted there as an operator rule.
- **Two concurrent `gsp impl` on one `GSP_MAIN`.** Every lane calls
  `git -C "$MAIN" worktree add` (`bin/gsp:skeptic_ask_gate`, `bin/gsp`,
  `bin/gsp:skeptic_park`,
  `bin/gsp:case_round_cap_reason`, `bin/gsp:owner_evidence`), which writes
  `$MAIN/.git/config`; every lock `gsp`
  holds is per-PR (`bin/gsp:own_change_diff`, `bin/gsp:param_bound`,
  `bin/gsp:spec_freeze_guard`), never per
  `GSP_MAIN`.

**Auto-memory is scoped, factual and stale — all three, verifiably.**
There are 291 project directories under `~/.claude/projects/`. The `gsp`
operating notes live in two of them, keyed to storefront checkouts
(`-mnt-c-Users-gabuz-projects-ensans-storefront-gsp` and
`...-storefront-fable`); no `memory/` directory exists for
`-home-agabuza-work-goose-config`, so a session started in the
goose-config checkout sees none of it. The content is prose facts, not
runnable steps. And it is stale in exactly the three ways stated:
`.../-storefront-fable/memory/gsp-review-command.md` says "`gsp review`
cannot review the goose-config repo even with `GSP_REPO`/`GSP_MAIN`
overrides — it runs the ensans pnpm gates and dies on 'No
package.json'", which `bin/gsp:goose_run` has since falsified (the gate table
gives `agabuza/goose-config` `bash tests/run`); the same file gives a
hand-rolled "Deploying goose-config to live" procedure of `install`
commands, superseded by `sync-goose-config --install`
(ENS-GSP-INSTALL-001 FR-003); and it pins "Codex Sol reviews" for
goose-config night work, which `gc.env`'s own `D13`/`D21`/`D32`
overrides had already replaced.

**The two facts the skill's first step depends on already exist.**
`libexec/gsp-drift:cmd_check` prints `installed %s is behind origin/main %s;
run sync-goose-config --install`, and `bin/gsp:3695-3711` emits it once
at command start unless `GSP_NO_DRIFT_CHECK=1`. Observed live while
measuring the figures above: `installed 3854880 is behind origin/main
51ec6bc`.

**The install hook has exactly one shape to extend.**
`sync-goose-config` (`manifest_dest`) maps `bin/gsp` and
`libexec/*` and returns non-zero for anything else, so an unmapped
manifest line is skipped by both `--install` (`bin/gsp`) and `--check`
(`bin/gsp`). `sync-goose-config` (`manifest_mode`) returns 644 for
`*.json` and 755 for every other line. `tests/install` derives the
expected `INSTALL.md` command block from the manifest using those same
two rules. Those three places, and nothing else, are what a new
destination family touches.

**Measured 2026-11-09: the profiles and the pins now contradict the
live subscriptions.** Same host, this worktree's `HEAD` (`8383dd3`).

- **`GSP_DASHSCOPE=1` in both committed profiles**
  (`references/env-goose-config.md:27`, `env-storefront.md:32`).
  `dashscope_configured()` (`bin/gsp:dashscope_configured`) returns true on that
  value
  alone, before any key check, so `bin/gsp:review_publication_ready`'s "drop a
  DashScope
  rung that has no key" filter never fires and every dead DashScope
  rung stays in every ladder and in rung 0.
- **The storefront profile pins all three checker roles to DashScope**
  (`env-storefront.md:47-54`, `dashscope/deepseek-v4-pro-0813`) and
  pins no writer for `spec-author` or `spec-draft` at all. With
  `spec-author`'s ladder (`bin/gsp:outbox_summary`) led by
  `dashscope deepseek-v4.1-flash` and its recipe pinning
  `dashscope/glm-5.2`, an amendment round spends two dead calls per
  role and then lands writer *and* checker on
  `chatgpt_codex/gpt-5.6-terra` — Terra reviewing Terra's own changes.
- **The goose-config profile cannot author at all.** It sets
  `GSP_NO_FALLBACK=1` and `GSP_ON_LIMIT=wait` and pins no
  `GSP_SPEC_AUTHOR_*`, so `spec-author`'s only rung is its recipe pin
  `dashscope/glm-5.2`: every author round fails or parks. `gsp specnew`
  drafts with `spec-draft`, whose recipe pins
  `chatgpt_codex/gpt-5.6-terra` — the reviewer's own model.
- **`docs` has no env override to pin.** The provider overrides
  `bin/gsp` reads are `GSP_SPEC_RESEARCH_*`, `GSP_SPEC_DRAFT_*`,
  `GSP_SPEC_AUTHOR_*`, `GSP_SPEC_VERIFY_*`, `GSP_SPEC_WRITE_*`,
  `GSP_IMPL_*`, `GSP_FIX_*`, `GSP_REVIEW_*`, `GSP_SPEC_REVIEW_*`,
  `GSP_AMEND_*`, `GSP_INTAKE_*` and `GSP_ROUTE_*`; there is no
  `GSP_DOCS_PROVIDER`. `docs.yaml`'s own pin is the only committed
  place that role can be routed from, which is why FR-020 reaches
  recipes and not profiles alone.
- **The ladder's own fallback breaks the rule point 3 states.** With
  `GSP_DASHSCOPE=0` the `spec-review` ladder (`bin/gsp:outbox_held`) is
  `chatgpt_codex gpt-5.6-terra` then `claude-acp claude-sonnet-5[1m]`.
  In the storefront lane the writers are `claude-sonnet-5[1m]`, so an
  unattended fallback puts the checker on the writer's *identical*
  model; in the goose-config lane `GSP_NO_FALLBACK=1` means there is
  no fallback and the lane parks. Neither is the owner's answer, which
  is why FR-005 makes the Claude fallback an explicit pin switch.
- **Changing a pin alone fails the recipe lint.** Measured by running
  `libexec/gsp-recipe-lint` over a copy of `recipes/` with only the
  three `settings` pairs FR-020 names changed: five failures, all
  ENS-GSP-HYG-001 FR-004 — `spec-author.yaml` and `docs.yaml` for
  `DashScope` and `GLM-5.2`, `spec-draft.yaml` for `Terra`. Each names
  its old pin as its own tier, which the lint's self-pin exemption
  stops covering the moment the pin moves. `recipes/` as committed is
  clean (`29 recipe(s) clean`).
- **Review rotation collapses to one seat, correctly.**
  `balanced_rungs` (`bin/gsp:balanced_rungs`) adds the DashScope seat only when
  `dashscope_configured` (`bin/gsp:dashscope_configured`), so `GSP_DASHSCOPE=0`
  leaves the
  Codex seat alone. The committed profiles pin reviewers explicitly, so
  the rotation is bypassed either way (`bin/gsp`) — but the root
  `docs/REFERENCE.md`'s "two seats … alternating round-robin" sentence
  (`docs/REFERENCE.md:#model-routing-codex-tiers-replace-muse-2026-09-23`) is
  now false, which is what FR-021 corrects. The
  `Peer` tier row
  (`docs/REFERENCE.md:#model-routing-codex-tiers-replace-muse-2026-09-23`) is
  false for the same reason, but it sits in
  a lower dated layer of the file, below the `# Goose setup` heading;
  FR-021 supersedes it from the top rather than editing it, and says
  why.

**Measured 2026-11-10: the brief mixes owner decisions with reviewer
objections, and the writer roles cannot tell the two apart.** EGM's
`skills/egm-brainstorm/SKILL.md`, read from its own `main` on
2026-11-10; an upstream file can move, which is why §4.12 obliges the
implementing PR to re-read it and date the reading.

- **The brief's required headings, in the order that file gives them:**
  `## Overview`, `## Analysis`, `## Goals vs. Non-Goals`,
  `## Alternatives Weighed`, `## Key Decisions & Staging for Next
  Steps`, under a `# [Feature Name]` title with `Author` and `Date`
  metadata lines. `## Analysis` is *second* — the objections are read
  before the decisions and written in the same voice. (The owner's
  request names the last section "Key Decisions"; the heading above is
  its full upstream form.)
- **Its destination is the working directory.** EGM writes
  `concepts_brief.md` "in the working directory or the harness's
  artifact directory", and the target repository is where a brainstorm
  has the context to be adversarial. A run inside a checkout therefore
  leaves an untracked file at that checkout's root, and this
  repository's `.gitignore` names neither the file nor a directory
  holding it.
- **Both writer roles treat a stated decision as binding.**
  `gsp define` runs `spec-write` (`bin/gsp`), whose narrative rule
  reads "A preference they stated is an ANSWER, not an open question …
  Record it as a §2.6 record, `status: accepted`, `decided_by: owner`"
  (`recipes/spec-write.yaml:instructions`). `spec-draft`, which `gsp specnew`
  runs, carries the same rule at `recipes/spec-draft.yaml:parameters`:
  "The narrative is intent, and its decisions bind … Putting a settled
  decision in the adoption gate is as much a failure as answering an
  open one."
- **So the whole brief is the wrong input.** Handed the brief entire as
  `gsp define @<brief>`, a writer that obeys those rules records every
  objection under `## Analysis` as an accepted owner decision. The
  failure is silent: the document is well-formed, and a reviewer
  objection carried as the owner's own words is indistinguishable from
  one.
- **A bare brief filename would also fail the gate.** `tests/skill`'s
  FR-019 check 3 resolves every backticked bare `*.md` name in a skill
  file against this repository and fails when no such file exists, so
  the reference must name the brief with a directory prefix or without
  backticks (FR-022).

## 3. Scope

In scope: a new directory `skills/gsp-operator/` (`SKILL.md`,
`references/`, `scripts/`); new lines in `install-manifest.txt`; in
`sync-goose-config`, `manifest_dest` and `manifest_mode` alone; the
`INSTALL.md` command block and its surrounding sentence; a new
`tests/skill` suite sourced by `tests/run`; the `INSTALL.md`-versus-
manifest checker in `tests/install` (§4.6 FR-017); and a one-paragraph
amendment to ENS-GSP-INSTALL-001 FR-001 and FR-008 with its change file
(§4.6 FR-016).

Also in scope, from v1.0.2 and bounded by §0.1: the `settings` pin
pair, the one `description:` sentence naming it, and the `version:`
line of `recipes/spec-author.yaml`, `recipes/spec-draft.yaml` and
`recipes/docs.yaml` (§4.13 FR-020); a dated note at the top of the root
`docs/REFERENCE.md`'s model-routing section (FR-021); and a one-sentence
amendment to ENS-GSP-HYG-001 FR-004's acceptance with its change file
(FR-020).

Also in scope, from v1.0.5 and bounded by §0.7: one new
`skills/gsp-operator/references/` file documenting the brainstorm
hand-off, and one row in `SKILL.md`'s Step 1 that reaches it
(§4.14 FR-022). That reference is an ordinary skill file: it takes its
`install-manifest.txt` line under FR-016's existing rule like any
other, and needs no new install rule, no `gsp` code and no recipe
change.

Also in scope, from v1.3.0 and bounded by §0.7's 2026-11-25
narrowing: the wording of §0.7 and of §4.14 FR-022 that called the
brainstorm *the* upstream step or said no lane calls it, which
ENS-GSP-SKEPTIC-001 §5.13 falsifies. This is a wording reconciliation
and nothing more — no requirement of this document is added, removed
or renumbered, FR-022's brief hygiene is unchanged in substance, and
no file under `skills/` gains a rule it did not have. ENS-GSP-SKEPTIC-001
owns ask mode itself; this document only stops claiming it.

Also in scope, from v1.4.0 and bounded by §0.1's second exception: the
two `bin/gsp` points FR-023 names, `scripts/launch`'s signal-safe
completion (FR-014), and two new rows in
`skills/gsp-operator/references/gotchas.md` (FR-011).

Out of scope: `bin/gsp` except the two points FR-023 names, every helper under
`libexec/`, `config.yaml`, `permission.yaml`, every recipe and every recipe key
FR-020 does not name, every part of the root `README.md` outside FR-021's note —
including the `Peer` tier row at `README.md:#how-it-works`, which FR-021
supersedes without editing
— `GSP_CONTEXT_AND_TOKEN_EFFICIENCY.md`, the export direction of
`sync-goose-config` (the no-flag and `--push` modes), and every specification
other than ENS-GSP-INSTALL-001 and ENS-GSP-HYG-001.

## 4. Requirements

**The command set every check below tests against.** A *command row* of
`bin/gsp help`'s output is an **indented** line whose first word is
`gsp`; its **command names** are the words which follow each `gsp` on
that row. The row `  gsp define <problem|@file|-> [rounds]` contributes
`define`, and a multi-word row such as
`  gsp build continue <spec name|id|path>` contributes `build` — the
word after the `gsp`, not the whole phrase. Three cases decide the set's
edges, and each is a case a check would otherwise reject a real command
set over:

- The unindented first line of output, `gsp - Goose orchestration …`,
  is not a command row, so `-` is never a member.
- A row that packs several commands —
  `  gsp post <pr> [file]   gsp findings <pr>   gsp checkout <pr>` —
  contributes one name per `gsp` on it, so `findings` and `checkout`
  are members as much as `post` is.
- `help` prints no row of its own, yet `bin/gsp:first_line` dispatches it and
  §4.2 requires the skill to point at it. It is a member by name.

Wherever this specification checks that a word the skill presents as a
`gsp` subcommand is real, the check is membership in that set of command
names — never in the set of the rows' first words, which is `gsp` alone.
At the commit under test the rows yield 44 command names, and the set
has 45 members with `help` (§2).

### 4.1 The skill directory and the Claude Code skill format

| ID | Requirement |
|---|---|
| **FR-001** | `skills/gsp-operator/` holds SKILL.md, references/, scripts/. |
| **FR-002** | `SKILL.md` carries the frontmatter fields and is ≤ 200 lines. |

**FR-001.** The repository gains `skills/gsp-operator/` containing
exactly `SKILL.md`, a `references/` directory of one `*.md` file per
subject §4.2–§4.5, §4.8 and §4.14 name, and a `scripts/` directory holding the
three scripts of §4.10 and nothing else. `references/` and `scripts/`
each hold at least one file; no other directory is added under
`skills/`.

**FR-002.** `SKILL.md` opens with YAML frontmatter delimited by `---`
lines carrying at least `name` and `description`. `name` equals the
directory name (`gsp-operator`, OD-GSP-SKILL-001-005). `description` is
one sentence that names, in its own words, `gsp`, `goose-config`, a
spec PR and a review loop, so a session doing any of that work selects
it; it does not describe the skill's internals. The whole file,
frontmatter included, is at most 200 lines and every line is at most 80
columns (H-01). Detail that does not fit is a `references/` file that
`SKILL.md` names by path, read on demand — `SKILL.md` carries the
decision tree, the hard rules and the pointers, and defers everything
longer.
*Acceptance:* `tests/skill` asserts `SKILL.md` exists, that its first
line is `---`, that a closing `---` follows, that `name:` and
`description:` appear between them, that `name:`'s value is
`gsp-operator`, that `description:`'s value matches each of `gsp`,
`goose-config`, `spec` and `review` case-insensitively, that
`wc -l < SKILL.md` is ≤ 200, and that no line in any `*.md` under
`skills/` exceeds 80 columns.

### 4.2 Pointers, never copies

| ID | Requirement |
|---|---|
| **FR-003** | Every fact the code owns is named, not restated. |

**FR-003.** The skill states procedure — what to do, in which order,
and what to do when it fails. For every fact `gsp` itself can print, it
names the command that prints it and stops: the flag and variable
reference is `gsp help`; the open-PR list is `gsp status`; what each
rung has left is `gsp quota`; what a PR's review loop has already
decided is `gsp case <pr>`; the open owner findings are
`gsp decide <pr>`; the queue is `specs/state/queue.md`; the decisions
register is `specs/state/decisions.md`; the house rules are
`specs/constitution.md`; the fallback ladder and the parallel-review
rules are the `docs/REFERENCE.md` headings "The fallback ladder
(automatic, 2026-09-02)" and "Running reviews in parallel".

Consequently no file under `skills/` carries a `GSP_*` default value, a
flag list for a subcommand, a rung order, a provider's model list, a PR
number's state, or a round count. Where the procedure needs a number
that is the code's (`GSP_QUOTA_MAX_PCT`'s ceiling, the round cap), it
names the variable or the requirement that owns it and says where to
read the current value. Naming the *interface* that sets such a value —
`GSP_CASE_ROUND_CAP` and the `--round-cap` pair of FR-009 rule 1 — is
neither a value nor a subcommand's flag list, and is not forbidden. Two
exceptions, both necessary and both bounded: the env profiles of §4.4
are files whose content *is* variable assignments, and the gotchas
reference of §4.8 may quote the one-line fix for a mistake.
*Acceptance:* `tests/skill` asserts every one of the nine pointers above
appears verbatim somewhere under `skills/gsp-operator/`, and that no
`*.md` file under `skills/` outside `references/env-*.md` contains a
line matching `^\s*(export\s+)?GSP_[A-Z0-9_]+=`.

### 4.3 The entry decision tree

| ID | Requirement |
|---|---|
| **FR-004** | One row per entry point: when to use it, and which env. |

**FR-004.** `SKILL.md` carries a decision tree over the eleven entry
points `define`, `specpr`, `specloop`, `build-pr`, `build`, `impl`,
`loop`, `fix`, `review`, `specreview` and `ready`. Each gets, in one or
two lines: the situation it is the right answer to, the situation it is
the *wrong* answer to where that is a known mistake, and which env
profile of §4.4 to source first. The tree is reachable from the
situation, not from the command name — an operator who knows only "the
owner handed me a problem statement" or "a spec PR is merged and needs
building" finds the entry point without reading all eleven rows. Each
row names its command; it does not restate the command's arguments
(FR-003), which `gsp help` holds.

The tree carries one row that is not an entry point: the situation
where the problem is not yet clear enough to state, whose answer is the
optional interactive brainstorm of §4.14 and then `define`. It names no
twelfth `gsp` command, and the eleven above are unchanged — which is
why the acceptance below still counts eleven. That row is a companion
and not a gate: every one of the eleven that starts new work from a
brief runs ENS-GSP-SKEPTIC-001's ask mode itself, first, whether or not
the operator took the companion step (§0.7).
*Acceptance:* `tests/skill` asserts each of the eleven names appears in
`SKILL.md`, and that each is a command name of `bin/gsp help` as §4
defines it at the commit under test (check 1 of §4.11, which is what
makes a renamed subcommand fail the gate).

### 4.4 Env profiles as files, and quota handling

| ID | Requirement |
|---|---|
| **FR-005** | One flat env profile per repository, two-vendor pins. |
| **FR-006** | Quota verdicts are handled per ENS-GSP-QUOTA-001. |

**FR-005.** `skills/gsp-operator/references/` holds one env profile per
target repository — `env-storefront.md` for `agabuza/ensans-storefront`
and `env-goose-config.md` for `agabuza/goose-config` — each a single
block an operator sources or copies, with one comment line per
assignment saying why that value. Each profile sets, at minimum, the
repository selectors (`GSP_REPO`, `GSP_MAIN`, `GSP_REVIEWS`,
`GSP_CACHE`, `GSP_SPEC_BASE`, `GSP_BASELINE_REF`), `GSP_DASHSCOPE`,
`GSP_ON_LIMIT`, `GSP_NO_FALLBACK`, and both the `_PROVIDER` and the
`_MODEL` pin for every writer and checker role that has an override
`bin/gsp` reads:

- **writers, on `claude-acp`:** `GSP_SPEC_RESEARCH_*`,
  `GSP_SPEC_DRAFT_*`, `GSP_SPEC_AUTHOR_*`, `GSP_SPEC_WRITE_*`,
  `GSP_IMPL_*`, `GSP_FIX_*`. The model is `claude-opus-5[1m]` in
  `env-goose-config.md` and `claude-sonnet-5[1m]` in
  `env-storefront.md` — unchanged by this amendment.
- **checkers, on `claude-acp` by default, in both profiles:**
  `GSP_SPEC_REVIEW_*`, `GSP_REVIEW_*`, `GSP_AMEND_*` and, named in a
  profile for the first time here, `GSP_SKEPTIC_*`. Each pins the
  *other* Claude model from the profile's own writer pin above —
  `claude-sonnet-5[1m]` in `env-goose-config.md`,
  `claude-opus-5[1m]` in `env-storefront.md` — and each carries a
  `GSP_<ROLE>_FALLBACK_PROVIDER`/`_MODEL` pair naming the writer's own
  model, which serves only a PR a different model wrote (rule 1
  below; ENS-GSP-INDEP-001 FR-020/FR-024, and FR-031 item 1 for the
  Skeptic's row, fulfilled by `PR #190`).
- **`GSP_SPEC_VERIFY_*` and `GSP_PARAPHRASE_*` do not follow that
  rule — named here as exceptions rather than left for a reader to
  find a gap (§0.6 point 1).** `spec-verify` keeps its provider-only
  pin on `chatgpt_codex`, matching its own recipe's pin, because a
  provider override that disagrees with the recipe's own provider
  asks `goose run` for a `provider/model` pair absent from
  `libexec/models.json` (recipe_model() reads the recipe's model
  field literally, regardless of a provider override); only its
  already-committed `GSP_SPEC_VERIFY_FALLBACK_*` pair is Claude, and
  moving rung 0 itself needs the recipe's own pin moved too, which
  §0.1 and §3 keep outside this unit. `spec-paraphrase` has no
  env-settable pin of either kind at all — `gsp paraphrase` calls it
  with no override, so rung 0 is always the recipe's
  `chatgpt_codex`/`gpt-5.6-luna`; only its `GSP_PARAPHRASE_FALLBACK_*`
  pair is Claude, and it keeps its pre-amendment swapped-tier value
  rather than the writer's-own-model value rule 1 states for the
  other five roles, because the branch `spec-paraphrase` checks is
  normally the writer's own — a writer's-own-model fallback here
  would usually be the identical rung ENS-GSP-INDEP-001 FR-016 drops,
  leaving the role with no working fallback at all.

`GSP_DASHSCOPE` is `0` in both profiles (§0.6 point 2). `docs` is a
writer with no override variable of its own, so it is pinned in its
recipe and not here (FR-020, §2).

Each profile states, in prose beside the block, the **reviewer
selection** rule. It replaces the reviewer *alternation* rule earlier
versions required, which two live vendors cannot satisfy: alternating
puts the checker on the writer's vendor half the time (§0.6). It also
replaces the *Claude-writes-Codex-checks* rule v1.0.5 stated, which
stalled every checking role whenever Codex session capacity ran out
(§0.6, OD-GSP-SKILL-001-008).

1. The checker is the other Claude model from the writer: Opus-written
   work is checked by Sonnet, Sonnet-written work by Opus.
2. The fallback is the writer's own model, which serves only a PR a
   different model wrote — never the branch's own writer, which
   ENS-GSP-INDEP-001 FR-016 drops as an identical rung regardless of
   which half of the pair names it, for every checking role FR-008's
   closed list covers. The Skeptic is the one named exception: FR-008
   now lists `skeptic` (v1.0.8, `PR #190` merged), but its code
   counterpart, the `INDEP_CHECKING_ROLES` list, does not yet (a
   separate implementing PR, per that document's §4.4) — so this drop
   does not yet run for `GSP_SKEPTIC_PROVIDER`/`_MODEL` and an operator
   still follows rule 2 by hand there until that implementing PR lands
   (§0.6's follow-up paragraph).
3. Codex is never the default. An operator MAY re-pin a checking
   role's `_PROVIDER`/`_MODEL` pair to `chatgpt_codex` for one run,
   but only after `gsp quota` shows that exact rung `ok`
   (`quota.md`'s re-pin procedure, FR-006), and only in the *lane's*
   own copy of this block.

Rules 1-3 are OD-GSP-SKILL-001-008 (`accepted`, 2026-11-25, §0.6),
which folds in OD-GSP-SKILL-001-007's earlier answer (`accepted`,
2026-11-10) on which Claude model serves and that it is never the
identical one — that answer is now the steady state's shape, not only
a fallback's. The guard that enforces "never the identical model" in
code is ENS-GSP-INDEP-001 FR-016, written and accepted (v1.0.7); here
it is additionally an operator rule the profile states, because the
code guards the model call and the profile is what an operator reads
before making one.

A profile is flat: one assignment per variable, each appearing once,
with no dated override stacked on an earlier value and no inline shell
function. That is the property `gc.env` lost (§2) and the reason the
profiles replace it: the current checker must be readable by eye, and
`D32`'s turn-counter function means `gc.env`'s is not. The selection
rule is therefore written as a procedure the operator (or a lane script
the skill tells it to write) performs, not as code inside the profile.
A rule-3 Codex re-pin is performed by editing the *lane's* copy of the
block; the committed profile's steady state is rule 1, which is what
the acceptance below checks and why a profile committed pinned to
Codex fails the gate.
*Acceptance:* `tests/skill` asserts both files exist; that each names
every variable listed above, `GSP_SKEPTIC_*` included; that each
assigns `GSP_DASHSCOPE=0`; that within each file every checker pin
naming a `_PROVIDER` is `claude-acp`, `GSP_SPEC_VERIFY_PROVIDER`
excepted (`chatgpt_codex`, §0.6 point 1); that no writer pin's
`_MODEL` value equals any checker pin's `_MODEL` value, among the
roles that name one on each side; that each file carries the words
`reviewer
selection` and `same-vendor fallback` and carries no `alternat`-rooted
word; that no `GSP_*` name is assigned twice in one file; that neither
file contains a line matching `^\s*[a-z_]+\(\)` (no shell function);
and that every `GSP_*` name assigned in either file is read somewhere
in `bin/gsp` or `libexec/` (check 2 of §4.11).

**FR-006.** The skill's quota procedure is ENS-GSP-QUOTA-001's, named
and not restated: it points at `gsp quota` for the current rows and at
`libexec/gsp-quota`'s four exit codes for their meaning, and it states
the operator-facing consequence of each. A `soft` verdict (a window at
or above `GSP_QUOTA_MAX_PCT`) means prefer an alternative rung whose own
check says it has quota, and if no alternative has quota, continue on
the original rather than waiting. A `hard` verdict means that rung does
not start: wait per `GSP_ON_LIMIT`, or skip to a rung that has quota,
and wait only when no other rung does. The skill states that `unknown`
is fail-open and changes nothing. It does not restate the exit-code
numbers, the threshold's value or the endpoint shapes
(FR-003).

`quota.md` additionally carries the one piece of operator guidance
FR-005 rule 3 depends on: a checking role's provider/model pair may
be re-pinned to `chatgpt_codex` for one run only after `gsp quota`
shows that exact rung `ok`, and the re-pin is made in the *lane's*
own copy of the profile — the committed profile and its named Claude
fallback pair are unchanged by a re-pin (§0.6 point 3). This is
procedure stated once here rather than once per profile, which both
profiles then point at instead of restating.
*Acceptance:* `tests/skill` asserts a `references/` file names
`gsp quota`, `GSP_QUOTA_MAX_PCT`, `GSP_ON_LIMIT` and
`ENS-GSP-QUOTA-001`, and that it contains the words `soft` and `hard`;
that `ENS-GSP-QUOTA-001` resolves through `gsp spec path`; and that
the same file names `chatgpt_codex` and `re-pin` beside `ok`, so the
re-pin procedure is reachable from the one place FR-005 points at it.

### 4.5 Launch and wait, never poll

| ID | Requirement |
|---|---|
| **FR-007** | Every lane is launched through `scripts/launch`. |
| **FR-008** | One bounded wait per lane; concurrent `impl` is staggered. |
| **FR-023** | A lane refuses to start another lane. |

**FR-007.** The skill's only sanctioned way to start a `gsp` lane is
`scripts/launch` (§4.10 FR-014). `SKILL.md` states that a lane started
any other way — a foreground call, a bare `&`, a tool-backgrounded
command without a status file — is a defect, because the tool call that
started it outlives neither the lane nor the session.

**FR-008.** The skill states one waiting discipline and forbids the
alternative by name: wait on the status file `scripts/launch` writes,
with a single `Monitor`-style bounded wait or one backgrounded command
that notifies on exit, and never with a loop over `sleep`, `tail`,
`pgrep` or `until` that spends a turn per iteration. It states the cost
that bought this rule (§2, C7: 1,398 poll turns, 371M context tokens)
so the rule is not mistaken for a style preference. It further states
that two lanes which both run `gsp impl` against one `GSP_MAIN` are
staggered — the second starts only after the first has created its
worktree — because every lane's `git -C "$MAIN" worktree add` writes
the same `$MAIN/.git/config` and `gsp`'s locks are per-PR, never per
`GSP_MAIN` (§2).
*Acceptance:* `tests/skill` asserts `SKILL.md` or a `references/` file
names `scripts/launch`, the words `setsid` and `nohup`, and `GSP_MAIN`;
and that the launch script path FR-014 names exists and is executable.

**FR-023, added 2026-11-30 (#178, #200).** `goose_run()` exports one
in-lane marker, `GSP_LANE=1`, into every recipe run's environment
(`run_env`, `bin/gsp` ~2564-2575). `scripts/launch` and every `bin/gsp`
arm that starts a lane refuse, with a one-line message and a non-zero
exit, when `GSP_LANE` is already set; `help`, `status`, `quota`,
`case` and `index` are unaffected.
*Acceptance:* `tests/skill` asserts `goose_run` exports `GSP_LANE`;
that `GSP_LANE=1 scripts/launch x -- true` and each lane-starting
`bin/gsp` arm exit non-zero printing a one-line refusal and start no
process; and that `GSP_LANE=1 bin/gsp status` still runs.

### 4.6 Installed by `sync-goose-config`, drift-checked like any path

| ID | Requirement |
|---|---|
| **FR-016** | `skills/<name>/...` maps to `~/.claude/skills/<name>/...`. |
| **FR-017** | `INSTALL.md` and its checker cover the new destination. |
| **FR-018** | Skill drift is reported by `sync-goose-config` unchanged. |

FR-016 to FR-018 sit here, before FR-009's number: a requirement id
never moves once it is written, and this subsection was numbered after
the ones below it.

**FR-016.** `install-manifest.txt` gains one line per file under
`skills/gsp-operator/`, and `sync-goose-config`'s `manifest_dest`
(`sync-goose-config`) gains one mechanical rule beside its two
existing ones: `skills/<name>/<rest>` maps to
`$install_home/.claude/skills/<name>/<rest>`, preserving every
intervening directory (OD-GSP-SKILL-001-006). `manifest_mode`
(`sync-goose-config`) is extended so that a listed path under
`skills/*/scripts/`
is 755 and a listed `*.md` is 644; the existing rules — 644 for
`*.json`, 755 otherwise — keep their current effect on every path they
already cover, so no `bin/` or `libexec/` entry changes mode. The
install loop (`sync-goose-config`), its backup of a differing previous copy and
the
provenance stamp are unchanged: a skill file is an ordinary manifest
path from `--install`'s point of view.

Because ENS-GSP-INSTALL-001 FR-001's own text states the destination
mapping and the mode rule as closed lists ("`bin/gsp` ->
`$HOME/.local/bin/gsp`; `libexec/<name>` ->
`$HOME/.local/libexec/<name>`", "644 for every `*.json` entry, 755 for
every other listed path"), the implementing PR amends those two
sentences in the same PR to add this third family, bumps that document
to v1.0.7 and adds its change file under `specs/changes/`. It adds no
other requirement there and changes no other sentence.
*Acceptance:* `tests/skill` asserts, against a fixture repository and a
fixture `GSP_INSTALL_HOME` (the seam `tests/install` already uses), that
`sync-goose-config --install` copies a manifest line
`skills/x/SKILL.md` to `$GSP_INSTALL_HOME/.claude/skills/x/SKILL.md`
mode 644 and `skills/x/scripts/y` to
`$GSP_INSTALL_HOME/.claude/skills/x/scripts/y` mode 755; and that every
file under `skills/` in this repository appears in
`install-manifest.txt` and every `skills/` line in the manifest names a
file that exists.

**FR-017.** `INSTALL.md`'s generated command block gains the
corresponding `install -Dm<mode> skills/... ~/.claude/skills/...` line
per manifest entry, and `tests/install`'s FR-008 checker
(`tests/install`) is extended to derive the expected destination and
mode for a `skills/` line by the same two rules FR-016 states, so the
block and the manifest still cannot disagree. The checker's existing
derivation for `bin/gsp` and `libexec/*` is unchanged.
*Acceptance:* `bash tests/run` passes with the extended checker, and
`tests/skill` asserts the checker rejects a fixture `INSTALL.md` whose
skill line names the wrong mode.

**FR-018.** No new drift code is written. `sync-goose-config --check`
already reports `missing` or `content-differs` for every manifest line
whose `manifest_dest` resolves (`sync-goose-config:manifest_dest`), so once
FR-016's mapping exists a hand-edited or absent installed skill file is
reported as a drift row like any other and makes `--check` non-zero,
under ENS-GSP-INSTALL-001 FR-005's unchanged logic.
*Acceptance:* `tests/skill` asserts that with a fixture skill installed
and then modified in place, `sync-goose-config --check` prints a row
naming that `skills/...` path and exits non-zero.

### 4.7 The hard rules the skill carries

| ID | Requirement |
|---|---|
| **FR-009** | Seven hard rules, stated as prohibitions. |
| **FR-010** | The merge policy, stated as the skill's own binding text. |

**FR-009.** `SKILL.md` carries these seven, each in one or two lines,
each phrased as what must not happen rather than as advice:

1. At the per-PR round cap the owner decides whether to raise it. The
   cap is the code's — `bin/gsp`'s `CASE_ROUND_CAP_DEFAULT`, which
   ENS-GSP-CONT-001 owns and ENS-WORKFLOW-001 §2.3's round rule fixes,
   raised through `GSP_CASE_ROUND_CAP` or the equivalent
   `--round-cap <n>` / `--round-cap-reason "<why>"` pair
   (ENS-GSP-CONT-001 FR-015) — so `SKILL.md` names the default's
   variable, both overrides and `gsp help` as where to read the
   current value, and states no number (FR-003). The cap is not
   raised by an agent; raising it past the default is an owner
   instruction, recorded as one. Reaching the cap with a `BLOCKER` or
   `MAJOR` still open is not a wait: the operator records it in its
   report and moves on to other work (`OD-GSP-SKILL-001-009`, §0.8).
2. A PR is merged only on an explicit READY at the *current* head. A
   READY acknowledged against an earlier head is not a READY
   (`bin/gsp:agreed_override_or_die` loops again when the head moves past the
   ack).
3. A BLOCKER or MAJOR finding is never overruled by an operator. It is
   fixed, or it becomes an owner finding.
4. A writer writes only inside its own worktree. No lane edits the
   checkout another lane reads `bin/gsp` from, and no lane runs
   `git checkout` there.
5. The live install (`~/.local`, `~/.config/goose`,
   `~/.claude/skills`) is never written except by
   `sync-goose-config --install`, run only from a clean checkout of
   `origin/main`. The operator agent runs that command itself whenever
   the drift banner (FR-012) reports the installed copy is behind
   `origin/main` — the owner's merge to `main` is the approval of what
   gets installed, not a second approval this rule still withholds
   (`OD-GSP-SKILL-001-009`, §0.8). No lane writes the live install any
   other way.
6. Another session's lanes, logs, status files and worktrees are never
   touched — not killed, not cleaned, not read-and-acted-on.
7. A verdict or a gate is resolved by `gsp`'s own rules; the operator
   reports, it does not wait. This covers every gate this skill
   names, the Skeptic's verdict foremost
   (ENS-GSP-SKEPTIC-001 §5.7, `OD-GSP-SKEPTIC-001-019`) — the one an
   operating session meets most often — and generalises rules 1 and 5
   above (`OD-GSP-SKILL-001-009`, §0.8).

**FR-010.** `SKILL.md` carries the merge policy as its own binding text,
not as a pointer, because it is the one rule an agent must not have to
resolve a reference to obey (OD-GSP-SKILL-001-003):

- The default is **no merge**: open or push the PR, report it ready,
  stop.
- `agabuza/ensans-storefront` is **never** merged through this skill,
  under any instruction routed through it.
- An `agabuza/goose-config` PR may be merged only when the owner has
  granted merge authority for the current run, and then only through
  `scripts/merge-gate` and the command line it prints.
- Agents may iterate on `agabuza/goose-config` — spec PR, then
  implementation PR — to keep this skill current
  (OD-GSP-SKILL-001-004).

*Acceptance:* `tests/skill` asserts `SKILL.md` names
`agabuza/ensans-storefront` and `agabuza/goose-config` in its merge
section, contains the words `never` and `merge authority`, names
`scripts/merge-gate`, and names `sync-goose-config --install`; that it
names `BLOCKER`, `MAJOR` and `READY`; that hard rule 5's text names
`origin/main` and does not say the owner alone runs the install; and
that a seventh hard rule's text contains the words `resolved` and
`does not wait`.

### 4.8 The gotchas reference

| ID | Requirement |
|---|---|
| **FR-011** | One entry per recurring mistake, each with a one-line fix. |

**FR-011.** `references/gotchas.md` carries one entry per recurring
mistake, each a one-line statement of the mistake and a one-line fix.
The seven §2 measured:

1. `+x` dropped under `core.fileMode=false` — verify every gate from a
   FRESH checkout of the commit, never from the worktree.
2. `gsp state write` run with the wrong `gsp` or without the repo's env
   — run `scripts/state-regen`, which uses the worktree's own `bin/gsp`
   and that repository's profile.
3. `bin/gsp` invoked by a relative path — always absolute, which
   `scripts/launch` enforces.
4. `git checkout` inside the checkout lanes read `bin/gsp` from —
   never; take a separate worktree.
5. A READY PR tested without merging current main — merge
   `origin/<base>` into the head first, which `scripts/merge-gate`
   does.
6. Polling a running `gsp` — one bounded wait on the status file
   (§4.5).
7. Two concurrent `gsp impl` on one `GSP_MAIN` — stagger them; the
   second starts only after the first worktree exists.

Each entry names its evidence — the PR number, the retro row or the
code line §2 cites — so a reader can tell a measured mistake from a
superstition. The list is open: a later run that measures a new one adds
an eighth row and a change file, not a new reference file.
*Acceptance:* `tests/skill` asserts `references/gotchas.md` exists and
carries at least seven entries, and that each of `core.fileMode`,
`gsp state write`, `GSP_MAIN`, `READY` and `scripts/merge-gate` appears
in it.

### 4.9 The first step of every use

| ID | Requirement |
|---|---|
| **FR-012** | Step one: if behind `origin/main`, self-install, don't wait. |

**FR-012.** `SKILL.md`'s first instruction, before any entry point is
chosen, is to establish which `gsp` is in play: read the drift banner
`gsp` already prints at command start
(`libexec/gsp-drift:cmd_check`, `bin/gsp:goose_run`) and, if it says the
installed
copy is behind `origin/main`, run `sync-goose-config --install` itself
from a clean checkout of `origin/main`, before relying on any
behaviour this skill describes — hard rule 5 (FR-009) is what commits
the agent to doing this itself rather than waiting on the owner
(`OD-GSP-SKILL-001-009`, §0.8). A worktree the agent already holds
that is not itself a clean `origin/main` checkout is not used for the
install; the skill names taking a fresh one for it, and states that
the *current* lane may still proceed from that other checkout's own
`bin/gsp` while the install runs, so the work in front of the agent is
never blocked on the install completing first.
*Acceptance:* `tests/skill` asserts `SKILL.md` names `origin/main`,
`sync-goose-config --install` and `gsp-drift` or the banner's own
wording; that it instructs the agent to run the install itself rather
than wait for the owner; that it names a clean `origin/main` checkout
as the install's own precondition; and that the banner's format
string `installed %s is behind origin/main %s` is still present in
`libexec/gsp-drift` at the commit under test.

### 4.10 The three scripts

| ID | Requirement |
|---|---|
| **FR-013** | `merge-gate <repo> <pr>` gates and prints; it never merges. |
| **FR-014** | `launch <tag> -- <args..>` detaches, writes a status file. |
| **FR-015** | `state-regen` regenerates state with the right gsp and env. |

Every script is bash, `set -euo pipefail`-clean (H-02), adds no
dependency beyond `git`, `gh` and `python3` — already required by
`gsp` — and is installed 755 (FR-016).

**FR-013. `scripts/merge-gate <repo> <pr>`.** It refuses
`agabuza/ensans-storefront` outright, before any network call, exiting
non-zero with a message naming OD-GSP-SKILL-001-003. For any other
repository it resolves the PR's head commit and its base, makes a fresh
clone or detached worktree *at that head commit* (never the operator's
working checkout, so `core.fileMode` and local edits cannot affect the
result — §4.8 row 1), merges `origin/<base>` into it, and runs the
repository's gate: for `agabuza/goose-config` that is
`env -i HOME=<home> PATH=<path> bash tests/run`, the invocation the
constitution's H-01 gate and `bin/gsp:goose_run`'s gate table name. It
reports pass or fail and the full 40-character head sha.

It never merges, and holds no credential that would let it: on a pass it
*prints* the exact line
`gh pr merge <N> -R <repo> --merge --match-head-commit <sha>` and the
ROLLBACK row to add to the PR body, and exits. A failure to merge
`origin/<base>`, a gate failure, and a head that moved while it ran are
each a distinct non-zero exit with its own message.
*Acceptance:* `tests/skill` asserts, offline with `gh` and `git` shimmed,
that `merge-gate agabuza/ensans-storefront 1` exits non-zero naming the
repository and makes no `gh` call; that on a fixture pass it prints a
line matching
`^gh pr merge [0-9]+ -R \S+ --merge --match-head-commit [0-9a-f]{40}$`;
that it prints a line containing `ROLLBACK`; and that the string
`gh pr merge` appears in the script only inside a `printf`/`echo`
argument, never as a command — asserted by grepping that no line invokes
it.

**FR-014. `scripts/launch <tag> -- <gsp args..>`.** It resolves
`bin/gsp` to an absolute path (§4.8 row 3), starts it under `setsid`
in its own process group so the lane outlives the shell and the
session, and writes four files under a per-run directory keyed by
`<tag>`: a log holding the lane's combined output, a status file
that a supervisor OUTSIDE that process group — never a trap inside it
— appends to when the lane ends for ANY reason (a normal
exit, a signal, or a kill of the whole group), with a line reading
`exit=<rc>` (naming the signal, when one killed it) followed by a
`DONE` marker line — the two written in two steps with the lane-end
observer between them (ENS-GSP-OBS-001 FR-001) — and `launch.json`,
mode 600, written best-effort
before the lane starts, holding the resolved `gsp` path, the argv, the
cwd, the start time and a `GSP_*`-only environment map
(ENS-GSP-COCKPIT-001 FR-003, FR-004), and `observed.json`, written
best-effort at lane end (ENS-GSP-OBS-001 FR-002). It prints both paths
and exits 0 as soon as the lane is started. A `<tag>` that is already running is
refused rather than overwritten.
*Acceptance:* `tests/skill` asserts that `launch t -- <a shim that exits
7>` returns promptly, that the status file eventually holds `exit=7` and
a `DONE` line, that the log holds the shim's output, that the gsp path
in the log or status file is absolute, and that a second `launch t` for
a live tag exits non-zero; and that `launch t2 -- <a shim that SIGTERMs
its own process group>` still leaves `exit=`/`DONE` in `t2`'s status
file, naming the signal (#174, #209 item 1). `launch.json`'s own
content and best-effort failure mode are asserted by
ENS-GSP-COCKPIT-001's own suite, `tests/cockpit` FR-003 and FR-004, and
`observed.json`'s by `tests/observe`, not
here.

**FR-015. `scripts/state-regen`.** It regenerates `specs/state/` using
the *worktree's own* `bin/gsp` by absolute path and the env profile of
the repository being regenerated (§4.4), then reports what changed. It
refuses to run when `GSP_REPO` and the worktree it was invoked in
disagree, which is the mistake §4.8 row 2 names, and it never edits a
state file by hand (`specs/README.md` §4).
*Acceptance:* `tests/skill` asserts, with `gsp` shimmed, that
`state-regen` invokes an absolute `bin/gsp` path with `state write`,
that it exports or requires the profile's `GSP_REPO` and `GSP_MAIN`,
and that it exits non-zero when `GSP_REPO` names a repository the
invoking worktree's `origin` remote does not.

### 4.11 The drift guard

| ID | Requirement |
|---|---|
| **FR-019** | `tests/skill` fails on any pointer the code no longer has. |

**FR-019.** A new `tests/skill`, sourced by `tests/run` the way the
other suites are (`tests/run`), runs offline against this
repository's own `skills/` and fails when:

1. a word the skill presents as a `gsp` subcommand is not a command
   name of `bin/gsp help` as §4 defines it;
2. a `GSP_*` name any file under `skills/` mentions is read nowhere in
   `bin/gsp` or `libexec/`;
3. a path under `skills/` that a skill file names does not exist, or a
   named `scripts/` entry is not executable;
4. `SKILL.md` exceeds 200 lines, or lacks `name` or `description` in its
   frontmatter (FR-002);
5. any pointer FR-003's acceptance enumerates is absent.

Checks 1 and 2 are what make the guard bite on someone else's change: a
PR that removes or renames a subcommand, or deletes the last read of a
`GSP_*` variable the skill names, fails `bash tests/run` until the skill
is updated in the same PR. The suite is hermetic — it invokes
`bin/gsp help` with `gh` and `goose` shimmed to fail and `GSP_*` already
unset by `tests/run`, reads `bin/gsp` and `libexec/` as text, and
makes no network call and no model call.

A false positive has one escape hatch and it is not a suppression list:
the skill sentence is rewritten so it no longer names the thing. There
is no allow-list file, because an allow-list is how this guard would rot
the same way the memory did (§2).
*Acceptance:* the five cases above, each driven by a fixture
`skills/<name>/` copy under `$tmp` in which exactly one fault is
injected — an unknown subcommand, an unread `GSP_*` name, a missing
script path, a 201-line `SKILL.md`, a frontmatter with `description`
removed — and each asserted to fail; plus one case asserting the real
`skills/gsp-operator/` passes every check.

### 4.12 Implementing-PR hand-off

Every obligation this document places on the implementing PR's body:

| Requirement | PR-body evidence |
|---|---|
| §4.6 FR-016 | The ENS-GSP-INSTALL-001 v1.0.7 amendment and its change file. |
| §4.6 FR-017 | That `tests/install`'s other cases are unchanged and pass. |
| §4.11 FR-019 | The `tests/skill` check count, and that `tests/run` exits 0. |
| §6 metric | The `wc -l` figure for `SKILL.md` and the per-file list. |
| §4.10 | That no script merges: the grep §4.10 FR-013 names, and its result. |
| §4.4 FR-005 | Both profiles' diff, and their `GSP_DASHSCOPE` line. |
| §0.6/§4.4 FR-005 | The six checker pins now `claude-acp`; its exceptions. |
| §4.4 FR-006 | `quota.md`'s re-pin wording, naming `chatgpt_codex` and `ok`. |
| §4.13 FR-020 | The three `version:` values, before and after. |
| §4.13 FR-020 | The recipe-lint result over the real `recipes/`. |
| §4.13 FR-020 | The ENS-GSP-HYG-001 v1.0.5 amendment and its change file. |
| §4.13 FR-021 | The README note, and that no historic section moved. |
| §4.13 FR-021 | That the superseded `Peer` tier row is left standing. |
| §0.6 | OD-GSP-SKILL-001-007's status when the PR opens. |
| §0.6 | OD-GSP-SKILL-001-008's status when the PR opens. |
| §0.8 FR-009 | OD-GSP-SKILL-001-009's status; hard rules 1, 5, 7 text. |
| §0.8 FR-012 | `SKILL.md`'s self-install step, naming `origin/main`. |
| §4.14 FR-022 | The reference's `wc -l`, and the Step 1 row that reaches it. |
| §4.14 FR-022 | EGM's install lines and headings, re-read upstream, dated. |
| §4.14 FR-022 | That no brief is committed; `.gitignore` unchanged. |
| §0.7, §4.14 | That no skill file calls the brainstorm the upstream step. |
| §4.10 FR-014 | The SIGTERM test: `exit=`/`DONE` written after a group kill. |
| §4.5 FR-023 | `GSP_LANE` export in `goose_run`, and each arm's refusal test. |
| §4.8 FR-011 | The two new gotcha rows (#174/#209, #178/#200) by row number. |

### 4.13 The committed routing defaults

| ID | Requirement |
|---|---|
| **FR-020** | Three recipes' rung-0 pins match the FR-005 rule. |
| **FR-021** | The root `docs/REFERENCE.md` says the mode changed, and when. |

FR-020 and FR-021 are this document's one bounded step outside
`skills/` (§0.1). They exist because FR-005 binds an operator who
*sources a profile*, while a lane run without one is routed by the
recipe pin alone — which today sends two of the three writer recipes
to a dead platform and the third to the reviewer's own model (§2).

**FR-020.** `recipes/spec-author.yaml`, `recipes/spec-draft.yaml` and
`recipes/docs.yaml` each pin `settings.goose_provider: claude-acp` and
`settings.goose_model: claude-sonnet-5[1m]`, so a run with no profile
routes the way a run with the storefront profile does (§0.6 point 1).
Sonnet and not Opus is the committed default because a profile-less run
is the less-known case and Sonnet is the tier both lanes can afford;
the goose-config lane raises it to Opus through its profile (FR-005).
Each of the three bumps its own `version:` (H-03), and no other file
under `recipes/` is touched.

Each of the three also has the one `description:` sentence naming its
old tier rewritten to name the new one. That is not cosmetic:
ENS-GSP-HYG-001 FR-004's lint fails a description that names a
provider or model other than the recipe's own pin without an
escalation word earlier in the same sentence, and all three
descriptions name their *old* pin — measured, five lint failures from
changing the `settings` pairs alone (§2). Because ENS-GSP-HYG-001
FR-004's acceptance paragraph states as a fact that `spec-author.yaml`
passes by the self-pin exemption for "DashScope", the implementing PR
amends that one sentence, bumps that document to v1.0.5 and adds its
change file under `specs/changes/`. It adds no requirement there and
changes no other sentence.
*Acceptance:* `tests/skill` asserts each of the three recipes pins
`goose_provider: claude-acp` and a `goose_model` beginning `claude-`,
and that each pinned `<provider>/<model>` pair is a
`served_on_plan: true` key of `libexec/models.json`; `bash tests/run`
passes, which runs ENS-GSP-HYG-001 FR-008's lint over the real
`recipes/` through `tests/hygiene`; and the implementing PR's body
states the three `version:` values before and after.

**FR-021.** The root `docs/REFERENCE.md`'s model-routing section — the
one that opens the file, above the `# Goose setup` heading — gains a
short note at its top, headed with the date, stating that two
subscriptions are live, that Claude writes and Codex reviews, and that
the current pins are the two profiles FR-005 names, *by path* rather
than by copying their values (FR-003). The historic sections below it
are not edited, moved or deleted: they are dated records of earlier
routing and stay readable as such — the established style
ENS-GSP-README-001 calls "a dated `##` section per change"; that
unit's own new entry page is explicitly not written this way (its
§5.2), because it is the later unit ENS-GSP-CORPUS-001 §0.3 reserved,
and this file's dated layers are what move there unedited.

This is the one root-`docs/REFERENCE.md` edit this unit makes, and
ENS-GSP-CORPUS-001 §0.3's own rule allows it: the section's "two seats
… alternating round-robin" sentence
(`docs/REFERENCE.md:#model-routing-codex-tiers-replace-muse-2026-09-23`) is a
line this same change falsifies, it is inside the section the note
heads, and correcting such a line "is not the phase-2 split". Splitting
or rewriting the file stays a non-goal (§5).

**One falsified line is left standing, deliberately.** The `Peer` tier
row (`docs/REFERENCE.md:#model-routing-codex-tiers-replace-muse-2026-09-23`) is
falsified by the same change, and
FR-021 does *not* correct it. That row sits under the `# Goose setup`
heading, in a dated layer below the section this note heads, and the
root `docs/REFERENCE.md` is a stack of dated layers with the newest on
top — the `2026-09-23` section already supersedes the `2026-08-27` one
the same way. The note therefore supersedes the `Peer` row where a
reader meets it first, and the row stays readable as the record of what
routing was before. Editing it would mean editing a historic section,
which this unit's own non-goal and ENS-GSP-CORPUS-001 §0.3's phase-2
reservation both forbid; correcting every line the two-vendor mode
falsifies *below* the top section is that phase's work, not this
unit's.
*Acceptance:* `tests/skill` asserts that above `docs/REFERENCE.md`'s
`# Goose setup` heading there appear a `2026-11-09` date, the words
`claude-acp` and `chatgpt_codex`, and both profile paths
(`skills/gsp-operator/references/env-goose-config.md` and
`env-storefront.md`); that the two `docs/REFERENCE.md` headings FR-003
points at — "The fallback ladder (automatic, 2026-09-02)" and "Running
reviews in parallel" — are still present, so the note cannot be
delivered by deleting what the skill points at; and that the `Peer`
tier row's `DashScope` cell is still present below the `# Goose setup`
heading, so the superseded row is left standing rather than quietly
corrected.

### 4.14 The interactive brainstorm hand-off

| ID | Requirement |
|---|---|
| **FR-022** | One reference for the hand-off, and the row that reaches it. |

**FR-022.** `skills/gsp-operator/references/upstream-brainstorm.md` is
added, and `SKILL.md` reaches it from two places and no others: the
file list at the top of `SKILL.md`, and the one Step 1 row FR-004 names
— the problem is not yet clear enough to state → the interactive
brainstorm, then `define`. The reference states procedure and nothing
more (FR-003): it names EGM's facts, points at EGM's own
`skills/egm-brainstorm/SKILL.md` for that skill's own rules, and does
not restate them.

**v1.3.0, and the one sentence this requirement may not carry.** The
reference and that Step 1 row MUST NOT present the brainstorm as
mandatory, as a precondition of any entry point, or as the only
adversarial step before drafting: `gsp`'s ask mode is the mandatory
step and the lane runs it (§0.7, ENS-GSP-SKEPTIC-001 §5.13). The
reference names ask mode in one line — that the lane will ask anyway,
so the companion is for forming the brief, not for passing a gate —
and carries no flag, default or value of ask mode's own (FR-003).
Everything below is unchanged in substance; only the words "the
upstream step" leave it.

Four steps, and no fifth:

1. **Install, once, in Claude Code** —
   `claude plugin marketplace add google/elephant-goldfish-model`, then
   `claude plugin install egm@egm`. The operator runs these;
   `sync-goose-config` does not, and EGM is not an
   `install-manifest.txt` line (§0.7, hard rule 5).
2. **Brainstorm in the target repository** — `/egm:egm-brainstorm
   <idea>`, run there so the challenge has that code in front of it.
3. **Keep the brief out of every commit.** EGM writes its brief to the
   working directory (§2), so the reference names a scratch location
   outside `GSP_MAIN` and outside every worktree a lane reads, states
   that the brief is written or moved there before step 4, and states
   that it is never staged. No `.gitignore` entry is added: the file
   lives outside the repository, which is why §7 item 7 stays true.
4. **Build the `define` input from the owner's sections only** —
   `## Overview`, `## Goals vs. Non-Goals`, `## Alternatives Weighed`
   and `## Key Decisions & Staging for Next Steps`. The brief's
   `## Analysis` section is reviewer objections, not owner decisions:
   it is either left out of that input, or carried in it under a
   heading reading exactly `Reviewer objections (not decisions)`. Then
   `gsp define @<that file>`.

Step 4 is the whole reason this is a reference file and not a sentence
reading "brainstorm first". A writer role obeys its recipe: handed the
brief entire, `spec-write` records every objection under `## Analysis`
as an accepted owner decision, because its narrative rule says a
stated preference *is* an answer (`recipes/spec-write.yaml:instructions`, §2).
The split is performed by the operator, in the file they hand over —
not by `gsp`, which gains no flag for it (§5), and not by the writer,
which has no way to tell the two voices apart.

The reference names the brief with a directory prefix or without
backticks, never as a bare `*.md` name on its own, because FR-019
check 3 resolves such a name against this repository and would fail the
gate over a file that is deliberately not here (§2).
*Acceptance:* `tests/skill` asserts
`references/upstream-brainstorm.md` exists and that `SKILL.md` names it
by path, so it is reachable; that no file under `skills/` calls the
brainstorm mandatory, a precondition, or the upstream step, and that
the reference names ask mode in one line
(ENS-GSP-SKEPTIC-001 FR-038's second clause); that the reference
contains
`claude plugin marketplace add google/elephant-goldfish-model`,
`claude plugin install egm@egm`, `/egm:egm-brainstorm`, `gsp define`,
each of the four step-4 headings and the exact heading
`Reviewer objections (not decisions)`; that applying FR-019 check 3's
own pattern to the reference yields no name absent from this repository
— the brief in particular is not matched by it; and that the real
`skills/gsp-operator/` still passes all five FR-019 checks with the new
file present (§4.11's final case).

## 5. Non-goals

- Any change to `gsp`'s logic: `bin/gsp`, `libexec/`, `config.yaml`,
  `permission.yaml` (§0.1, §3), except the two points FR-023 names —
  and, under `recipes/`, every key but the three `settings` pins,
  their one `description:` sentence and their `version:` lines that
  FR-020 names.
- Enforcing the reviewer-selection rule in code. That guard is
  ENS-GSP-INDEP-001 (§0.6); here the rule is operator prose.
- Editing `agabuza/ensans-storefront` or its corpus (H-06, §0.6).
- A skill for the `goose-run` writers or reviewers. They see recipes,
  not Claude skills, and every writer rule stays in its recipe (§0.3).
- Storefront product knowledge of any kind.
- Current queue or run history in the skill: both are generated or
  per-run, and the skill points at `specs/state/queue.md` and
  `gsp status` instead (FR-003).
- Splitting or rewriting the root `README.md` (ENS-GSP-CORPUS-001 §0.3
  reserves that for its own phase). FR-021's dated note at the top of
  the model-routing section is §0.3's correction case, not the split,
  and no historic section is edited — including the `Peer` tier row at
  `docs/REFERENCE.md:#model-routing-codex-tiers-replace-muse-2026-09-23`, which
  this mode falsifies and FR-021 supersedes from
  the top instead of correcting in place.
- A fourth script, or any script that can merge (§0.5).
- Teaching `sync-goose-config`'s export direction about `skills/`: the
  skill is authored in the repository and the installed copy is the
  derivative, so the no-flag and `--push` modes stay as they are (§3).
- An allow-list or suppression mechanism for FR-019 (§4.11).
- `gsp define --brief <file>` performing §4.14 step 4's split in code.
  The split is the operator's, in the file they hand over; a flag that
  parsed another project's headings would make EGM's artifact an input
  format `gsp` must keep working. A later unit may take it if the owner
  wants it.
- Installing, vendoring or version-pinning EGM from this repository. It
  is a Claude Code plugin the operator installs (§0.7), and no
  `install-manifest.txt` line names it.
- Publishing the brief as an RFC. EGM's own publish route is EGM's;
  here the brief is scratch and the document is what `gsp define`
  writes (§4.14 step 3).
- Requiring the brainstorm before any entry point. It is an optional
  interactive companion (§0.7), and FR-004's eleven entry points are
  unchanged. The mandatory pre-drafting step is ENS-GSP-SKEPTIC-001
  §5.13's ask mode, which `gsp` runs inside the lane; specifying it,
  gating it or documenting its flags is that document's, not this
  one's (FR-003).
- Automating the install via a merge hook or CI, with no session in
  the loop at all: ENS-GSP-INSTALL-001 §0.4 holds that question as its
  own stated non-goal, unamended here. FR-009 rule 5 (§0.8) is
  narrower and different — an operator agent that notices the drift
  banner runs the install itself, on the owner's already-given merge
  approval, which is not an unattended trigger on every merge.

## 6. Success metric

Three countable figures, each measured on the implementing PR's head and
stated in its body:

- **What must be read to choose an entry point and an env.** Before:
  the 1,734-line README, 362 lines of `gsp help`, and 33 lane scripts
  in the last run's working directory. Target: `SKILL.md` alone, at
  most 200 lines (FR-002).
- **Stacked dated overrides needed to read the current reviewer.**
  Before: 11, `gc.env`'s `D8` through `D46`, one of them an inline
  shell function. Target: 0 — one assignment per variable, read by eye
  (FR-005).
- **Pointers in the skill that no gate verifies.** Before: all of them,
  which is how the auto-memory went stale (§2). Target: 0 (FR-019).
- **Dead rungs a role probes before it reaches a live one.** Before: 2
  for storefront `spec-author` (the recipe pin `dashscope/glm-5.2`,
  then `dashscope deepseek-v4.1-flash`), and all of them for
  goose-config `spec-author`, whose only rung is that dead pin under
  `GSP_NO_FALLBACK=1` (§2). Target: 0 in both lanes (FR-005, FR-020).
- **Rounds whose checker is the writer's own model.** Before: every
  storefront amendment round after round 1, where writer and checker
  both land on `chatgpt_codex/gpt-5.6-terra` (§2). Target: 0, with a
  same-vendor fallback round labelled as one (FR-005 rules 2 and 3).

The second and third are exact and are asserted by `tests/skill`. The
first is a reading-load target, not a claim that the README and
`gsp help` stop being read — they remain the source of truth the skill
points at (FR-003); what drops is what must be read *before* the first
command.

Deliberately not a metric: the recurrence rate of the §4.8 mistakes. It
is the outcome this unit exists for, and it is the one figure a
specification cannot measure at merge time — it needs a run. The honest
statement is that the gate measures whether the procedure is *present
and current*, and only a later retro can measure whether it was
*followed*.

## 7. Acceptance

This specification is satisfied when:

1. Every requirement in §4 has a case in a new `tests/skill`, sourced by
   `tests/run` the way `install` and `corpus` are, running offline — no
   network, no model call, every `gh` and `goose` shimmed to fail.
2. `env -i HOME=<home> PATH=<path> bash tests/run` exits 0.
3. Every recipe under `recipes/` still parses as YAML, and each of the
   three FR-020 touches has bumped its own `version:` (H-03).
4. No line added or modified exceeds 80 columns, `SKILL.md` and every
   `references/` file included (H-01, FR-002).
5. The only execute-mode additions are the three `scripts/` entries of
   §4.10, each a new executable script (H-01); `tests/skill` is added
   644, like the other suites `tests/run` sources.
6. `libexec/gsp-recipe-lint` passes over the real `recipes/` through
   `tests/hygiene`, with FR-020's three rewritten descriptions; no
   recipe outside those three changes, and in those three no key but
   `settings.goose_provider`, `settings.goose_model`, the one
   `description:` sentence and `version:` changes.
7. The PR carries no secret, key or token; the env profiles of FR-005
   name credential *variables* and never a value (H-04). `.gitignore` is
   unchanged or only extended.
8. `gsp index check` reports `ok` with 0 warnings and resolves
   ENS-GSP-SKILL-001 to this path.
9. The ENS-GSP-INSTALL-001 amendment of FR-016 is in the same PR, with
   its change file, and changes no sentence of that document other than
   FR-001's mapping and mode lists and FR-008's covered destinations.
10. This specification PR and its implementing PR are never self-merged
    (H-05, FR-010).
11. The ENS-GSP-HYG-001 FR-004 acceptance amendment FR-020 obliges is
    in the same PR, with its change file, and changes no other sentence
    of that document.
12. FR-021's note is the only change to the root `docs/REFERENCE.md`, and both
    `docs/REFERENCE.md` headings FR-003 points at still resolve.
13. `references/upstream-brainstorm.md` is reachable from `SKILL.md`,
    `tests/skill` passes with it present including FR-019's five
    checks, no `concepts_brief.md` is committed, and `.gitignore` is
    unchanged (§4.14 FR-022).
14. No file under `skills/` calls the brainstorm mandatory, a
    precondition or the upstream step, the reference names ask mode in
    one line, and FR-022's brief hygiene is unchanged in substance
    (§0.7, §4.14 FR-022, ENS-GSP-SKEPTIC-001 FR-038).
15. A lane killed by SIGTERM or SIGKILL of its whole process group
    still leaves `exit=`/`DONE` in its status file (§4.10 FR-014);
    `GSP_LANE=1` makes every lane-starting `bin/gsp` arm and
    `scripts/launch` refuse and start nothing, while `status`,
    `quota`, `case`, `index` and `help` are unaffected (§4.5 FR-023).

**History:** see specs/changes/, newest v1.4.3
