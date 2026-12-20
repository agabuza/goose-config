# GSP Judging Tier — Cost Tiers, And A Retrospective Off The Local Rung

**Specification ID:** ENS-GSP-JUDGE-001
**Status:** `Proposed` — the implementing PRs MAY begin once this
specification reaches Ready, per the owner's standing 2026-10-01
instruction not to wait on merge for the high-impact backlog.
`ENS-GSP-JUDGE-001-ADOPT` is `proposed` and gates nothing here.
`OD-GSP-JUDGE-001-001` is `accepted`, being the owner's own words of
2026-12-16. `OD-GSP-JUDGE-001-002` is `accepted` too, by merge of PR
#278 (H-07). The three remaining delegated records, `-003`, `-004`
and `-005`, plus the new `-006`, are `proposed`: each is a call the
owner may reverse (§0.4, H-07).
**Version:** 1.0.1
**Date:** 2026-12-17
**Owners:** the repository owner — adoption, the weekly call budget
of §2.5, and the four delegated records; no other approver.
**Map:** Judging and summarising roles off the local rung and onto the
cheapest Claude rung the subscription serves, `cost_tier` and
`cost_multiplier` in the model registry so a role names a cost tier
rather than a model, and a retrospective scoped to one repository that
claims only what the per-call token ledger measures. Read it before
changing a judging role's rung, or before adding a field to
`libexec/models.json`.
**Governing and related specifications:** ENS-SDS-001 (normative
language, §0.1); the constitution's H-01, H-02, H-03, H-05, H-06,
H-07 and P-01; ENS-GSP-TELE-001 (FR-001 the registry entry this unit
widens by two fields, FR-003/FR-004 the ladder lint it reuses, FR-013
and FR-022 the token basis every figure in §5.5 is stamped with,
FR-015 the run-ledger `session` column §2.4 joins on, FR-024 the
byte cap §5.4 replaces, and v1.0.9's §4.9 FR-025 to FR-030 — the
per-attempt token ledger §5.5 reads and §5.6 orders against, open as
PR #267 and PR #276); ENS-GSP-HARD-001 (FR-021 `GSP_RETRO` stays
opt-in, FR-022 the `empty` incident); ENS-GSP-LADR-001 (error-only
fallback, which a cost ladder walks unchanged); ENS-GSP-INDEP-001
(FR-001 `family`, untouched by the two new fields);
ENS-GSP-METRICS-001 (§5.4's families A and B, which this unit reads
and does not change); ENS-GSP-CHECK-001 (FR-011, the seven recipes
that keep their classification on a model, §0.3);
ENS-GSP-PROSE-001 (FR-001 the prose rule, FR-003's word caps,
FR-004's `Why:` line); ENS-GSP-CORPUS-001
(FR-003 the `**History:**` pointer, FR-006 registration);
ENS-GSP-FREEZE-001 (Guard 2, which the `Status:` block is written to
pass).
**History:** see specs/changes/, newest v1.0.1

## 0. Document control and precedence

### 0.1 Normative language

MUST, MUST NOT, SHOULD and MAY carry their ENS-SDS-001 meanings.
Every MUST in this document is numbered `ENS-GSP-JUDGE-001-FR-nnn`
in §8 and written there as a bare `FR-nnn`. A sentence in §0 to §7
describes, motivates or measures; it binds nothing on its own.
Where §5 and §8 disagree, §8 governs.

### 0.2 Scope of authority

This document owns:

- the two new `libexec/models.json` fields of §5.1, their values and
  their invariants;
- the cost-ladder expansion of §5.2, and which roles may name one;
- the eight-recipe judging and summarising set of §5.3, and the
  `settings:` pin each of those recipes carries;
- what evidence a retrospective is built from and how much of it
  reaches the model (§5.4), and what an improvement claim in its
  output must carry (§5.5).

It owns no other recipe's ladder, no existing registry field, and no
report other than the retrospective's. `gsp usage`, `gsp metrics`,
`gsp incidents`, `gsp fallbacks` and `gsp status` print
byte-identically after this change.

### 0.3 Relationship to the documents this touches

**ENS-GSP-TELE-001 FR-001** lists what a registry entry carries, as
"each carrying" — a list this document extends by exactly two fields
and contradicts in nothing. The field list stays in FR-001; §5.1
defines only what the two new fields *mean*. Two code sites close
the set and must widen with it: `libexec/gsp-models`'s `FIELDS`
tuple (`libexec/gsp-models`) and the `validate()` check that
reports any further key as an unknown field
(`libexec/gsp-models`). That widening is implementation, not
an amendment of FR-001's text (`OD-GSP-JUDGE-001-002`).

**ENS-GSP-LADR-001** governs when a ladder steps: error only. A cost
ladder is an expansion into the same `"provider model"` rungs
`ladder_for` already yields, so it is walked by the existing code
under the existing rule and LADR-001 is unchanged.

**ENS-GSP-CHECK-001 FR-011** keeps the semantic work of seven
recipes on a model rather than in deterministic code — `retro`,
`crosscheck`, `specscan` and `testdigest` among them — and its §0.2
states that it chooses no provider and no model. FR-007 changes the
rung that model runs on and nothing about what it is asked to decide,
so FR-011 holds unchanged, as do `specscan`'s code-computed Count
line and `testdigest`'s set comparison.

**ENS-GSP-HARD-001 FR-021** keeps the automatic per-command
retrospective behind `GSP_RETRO=1`. This document does not change
that default, and §2.5's weekly figure is stated for both settings.

**ENS-GSP-METRICS-001** already carries the week-over-week and
baseline diff this unit's claims are shaped like, and its `B8`
(tokens per PR and per round) is declared `null` for want of a
correlation key — a key §2.4 shows is live. Re-declaring `B8` is
METRICS-001's act, not this document's. §5.5 reads the per-attempt
row directly and claims nothing about `B8`, and neither §5.5 nor any
requirement here changes a METRICS-001 family.

**H-06.** `recipes/prbody.yaml` is the storefront's own PR-body
recipe (ENS-GSP-PROSE-001 FR-010), so it is outside §5.3's set
however local its pin is.

### 0.4 Adoption gate

Five questions are the owner's and are open:

- `ENS-GSP-JUDGE-001-ADOPT` — adopt this document as drafted?
- `OD-GSP-JUDGE-001-003` — is 236 judging calls a week acceptable?
- `OD-GSP-JUDGE-001-004` — are the three `claude-acp` multipliers
  right?
- `OD-GSP-JUDGE-001-005` — does `claude-acp` serve a rung below
  `claude-sonnet-5`?
- `OD-GSP-JUDGE-001-006` — are the three `chatgpt_codex` multipliers
  right?

`OD-GSP-JUDGE-001-001` and `OD-GSP-JUDGE-001-002` record what the
owner already decided and are `accepted`. No record here gates a
build: the `Status:` block states what may begin.

## 1. Executive decision

The local rung is removed from every judging and summarising role and
replaced by a two-rung ladder on the cheapest Claude rung the
subscription serves, with the next Claude cost tier behind it and no
frontier rung at all. `libexec/models.json` gains `cost_tier` and
`cost_multiplier`, so "cheap" is a fact in the registry rather than a
model name in a case arm, and a judging role names a cost tier. The
retrospective's evidence is scoped to the repository it runs for,
bounded by one stated input budget, and any improvement it claims
carries a before and an after figure from the per-call token ledger
or reads `not measured` and claims nothing.

## 2. Problem and evidence

### 2.1 The local rung fails every judging job it is given

`ladder_for` gives `retro` one rung, `ollama granite-agent`
(`bin/gsp`), and twelve more recipes pin the same model in
their own `settings:` block — `ready` among them
(`recipes/ready.yaml:description`, `recipes/retro.yaml:extensions`).

Measured on 2026-12-17 against the archived run ledger
`~/.cache/gsp/retro/ledger.tsv`, a 27.0-day window on the storefront:
**773 of 773 `retro` rows failed** — 468 `transient`, 305 `empty`,
zero `ok`. The owner's brief said 754 of 754; the re-measured figure
is 773. `$RETRO_DIR` holds 307 deterministic reports, every one
written in December 2026, and **no summary beside any of them**: the
17 `.md` summaries there are all dated 2026-09-08 or 2026-09-09.

The failure is not confined to silence. On 2026-11-27
`~/.cache/gsp/ready-ack-pr429` recorded `verdict=READY` at
`bcc8f441` at 16:11:30, and `~/.cache/gsp/pr429-ready.json`, written
at 20:04:21 the same day, answered `NOT READY` with
`blocking_count: 2` and an empty `findings` array — two blocking
findings claimed and none named. Its `R1` row cites a `RECORD`
finding as proof the last round was not clean, and its `R3` row
cites "Not verified: none." as a *violation* of the rule to name
outstanding verification.

### 2.2 The retrospective's evidence is not scoped to a repository

`retro_report`'s token query windows on time alone —
`from usage_ledger where created_timestamp >= ?`
(`bin/gsp:state_dir`), and the tool census at `bin/gsp:state_write` does the
same. `sessions.db` is one machine-wide file, so both repositories'
reports get every call on the host.

The two 504-hour reports of 2026-12-15 prove it: the
`== token usage ==` block of
`~/.cache/gsp-goose-config/retro/manual-504h-20261215-010645.report`
and of `~/.cache/gsp/retro/manual-504h-20261215-010657.report` are
byte-identical, both reading 8,937 calls and 157,929,703 input
tokens.

The attribution is already on disk and simply not joined. Over the
same 504 hours, grouping those calls by `sessions.working_dir`
splits them: storefront 5,662 calls / 85,809,066 in / 7,918,970 out;
goose-config 2,853 / 70,955,977 / 13,419,650; everything else 2
calls.

A second bound compounds it. `GSP_RETRO_REPORT_BYTES` caps the copy
handed to the model at 20,000 bytes (`bin/gsp:register_rows`), and the
goose-config report above is 123,474 bytes — 16% of it crossed. That
cap bit exactly **once in 307 reports**: the per-command report's
median is 892 bytes and its p90 is 1,384. So truncation explains the
aggregate `gsp retro <hours>` form and explains none of §2.1's 773
failures. The per-command retro was handed about 892 bytes of fact
and still could not summarise them.

### 2.3 The registry cannot express "cheap"

All three `claude-acp` entries carry `cost_per_1m_input`,
`cost_per_1m_output` and `cost_per_1m_cache_read` of `0` under
`cost_source: "subscription"` (`libexec/models.json`), so the
registry's only cost columns collapse Opus, Sonnet and Sonnet-1M to
one number. `tier` does not help: it is a vendor-spanning capability
ladder (ENS-GSP-TELE-001 FR-001), and both Sonnet entries sit at
`STANDARD`. There is no field a role could name to mean "the cheap
one", and the field set is closed — `validate()` reports any ninth
key as an unknown field (`libexec/gsp-models`).

`claude-acp/claude-sonnet-5` — the registered Sonnet entry without
the 1M window — has **zero rows in either repository's run ledger**.
It is registered and never called. `README.md` records both
it and the `[1m]` form resolving against the live provider on
2026-08-31.

### 2.4 The per-call ledger: what exists, and what is in flight

Two things are called a per-call ledger and only one of them is the
one the brief means.

**Goose's own `usage_ledger` is per call and already joinable.**
59,478 rows, each with `session_id`, `model`, `input_tokens`,
`output_tokens`, `total_tokens`, `cache_read_tokens`, `cost`,
`cost_source` and `is_compaction`; all 59,478 join `sessions`.
ENS-GSP-TELE-001 FR-015's run-ledger row is live and its thirteenth
column is the goose session id, which is that join key: the row
`2026-11-27T16:13:58 / retro / 20261127_69` resolves to 4
`usage_ledger` rows totalling 7,624 in and 116 out, and the same row
carries the PR (column 11) and the round (column 12).

**But its `claude-acp` rows are stubs.** Over the 504 hours to
2026-12-17, 923 `claude-acp` calls sum to 18,733,150
input-plus-output and 2,812,233,489 `total_tokens` — a factor of 150
— while every non-`claude-acp` row's input-plus-output equals its
`total_tokens` exactly (159,380,069), with 74,388,096 cache reads
recorded separately. TELE-001 §4.8 put that ratio at about 127;
re-measured it is 150. So the one vendor this unit moves its judging
roles onto is the one vendor whose `usage_ledger` input count cannot
be read at all.

**The ledger the brief means is ENS-GSP-TELE-001 v1.0.9 §4.9.**
FR-025 widens FR-015's per-attempt row from 11 columns to 17, adding
`input_tokens`, `output_tokens`, `cache_read_tokens`,
`cache_write_tokens`, `cost_notional` and `cost_basis`. FR-026 sources
the `claude-acp` four from what Claude Code itself recorded for that
attempt's session — a probe first and the session transcript as the
fallback that ships either way — and states outright that they never
touch `usage_ledger`. That amendment is PR #267 and its implementation
is PR #276; **both are open and neither is merged.** It is the
dependency §5.6 orders against, and it is a real one: §5.5's figures
for a `claude-acp` rung have no honest source until FR-026 lands.

### 2.5 What this costs per week

Granite calls are free; Claude calls are not. Counting the §5.3 set
across both repositories' archived ledgers over 27 days: `retro`
773, `testdigest` 55, `specscan` 39, `wfcheck` 23, `ready` 19, and
`crosscheck`, `validate` and `repl` none — **909 calls, or 236 a
week**, of which 200 are the retrospective.

That 200 is spent only where `GSP_RETRO=1` is set, which today is
the storefront profile and not goose-config, whose ledger holds no
`retro` row at all. **With `GSP_RETRO` at its ENS-GSP-HARD-001
FR-021 default of `0`, the figure is 36 calls a week.** Against the
923 `claude-acp` calls already made in 21 days (§2.4), 236 a week is
roughly a 54% increase in Claude calls, on the cheapest rung and at
the §5.4 input budget.

### 2.6 Decisions recorded here

| id | status | what |
|---|---|---|
| `OD-GSP-JUDGE-001-001` | accepted | The owner's 2026-12-16 direction. |
| `OD-GSP-JUDGE-001-002` | accepted | Two new fields, no TELE-001 amendment. |
| `OD-GSP-JUDGE-001-003` | proposed | 236 judging calls a week. |
| `OD-GSP-JUDGE-001-004` | proposed | The three `claude-acp` multipliers. |
| `OD-GSP-JUDGE-001-005` | proposed | Is there a rung below Sonnet? |
| `OD-GSP-JUDGE-001-006` | proposed | The three `chatgpt_codex` multipliers. |

## 3. Current implementation assessment

`ladder_for` is one `case` over recipe names returning
`"provider model"` lines, and every rung is a literal. A cost tier
cannot be expressed in it today, and the `retro)` arm's comment
("Local only: if granite is down the retro is skipped, never
escalated") is the rule this unit keeps while changing the rung it
applies to.

`libexec/gsp-models` already has the two seams this needs: `lint`,
which validates the registry, and `ladder-lint`, which reads
`"provider model"` rungs on stdin and is what ENS-GSP-TELE-001
FR-003 and FR-004 are enforced through. A cost-tier rule is a third
assertion over the same two inputs, not a new mechanism.

`do_retro` already assembles a capped copy, prints the report path,
distinguishes `empty` from `fail`, and keeps the deterministic
report when the model says nothing (ENS-GSP-TELE-001 FR-024). Only
what goes *into* that copy, and how much, changes.

## 4. Scope and non-goals

**In scope.** Two registry fields; a cost ladder and the roles that
may name one; the eight recipes of §5.3 and the removal of their
local pin; the retrospective's scoping, input budget and
measured-change rule; the tests for each.

**Non-goals.** Batch pricing and any pay-per-token lane are deferred
to M3 (`OD-GSP-JUDGE-001-001`). No existing ladder for a reviewing,
fixing, writing or implementing role changes. No vendor dollar price
enters the registry: the three subscription entries keep
`cost_per_1m_*: 0` (§5.1). `gsp usage`'s arithmetic is untouched.
`recipes/prbody.yaml` is untouched (H-06, §0.3). The retrospective
stays opt-in.

## 5. The cost ladder and the retrospective

### 5.1 Two new registry fields

`cost_tier` is a **cost** ranking and `tier` is a **capability**
ranking; the two enums share no value, so no reader can conflate
them. `cost_tier` is one of `FREE`, `LOW`, `MID`, `HIGH`,
`UNPRICED`.

`cost_multiplier` states, for a flat-rate subscription model, the
**relative quota weight** of one unit of work on that rung — how
much of the plan's allowance it consumes — and never a vendor dollar
price. The registry's dollar columns stay `0` under `cost_source:
"subscription"` and nothing here is derived from them (§2.3). Within
one provider the cheapest served rung is `1.0` and every other
served rung of that provider is expressed against it. **A comparison
across providers is undefined** and no requirement here makes one:
a Codex Token Plan allowance and a Claude subscription allowance are
different things and their multipliers are not commensurable.

For a pay-per-token model with `rate_known: true` and a dated
citation, the multiplier is that entry's `cost_per_1m_input` over
the same provider's cheapest served rung. For `rate_known: false`
there is no basis and the entry is `UNPRICED` with a `null`
multiplier. A local model consumes no plan allowance and is `FREE`
with `0`.

The two fields must agree: within one provider, no `LOW` entry's
multiplier exceeds a `MID` entry's, and no `MID` exceeds a `HIGH`.

The three `claude-acp` values the judging ladder depends on are
`claude-sonnet-5` `LOW`/`1.0`, `claude-sonnet-5[1m]` `MID`/`2.0`,
`claude-opus-5[1m]` `HIGH`/`10.0` — the `[1m]` step being a window
premium on the same weights, the Opus step a capability one. These
numbers bind their **order**, which is all §5.2 reads
(`OD-GSP-JUDGE-001-004`).

The three `chatgpt_codex` entries carry the same zero-price shape
under `cost_source: "subscription"` (§2.3): `gpt-5.6-luna`
`LOW`/`1.0`, `gpt-5.6-terra` `MID`/`2.0`, `gpt-5.6-sol` `HIGH`/`10.0`,
mirroring the `ECONOMY`/`STANDARD`/`FRONTIER` order their own `tier`
field already states. FR-001 widens every registry entry, not only
`claude-acp`'s three, so these three need a value for the same
reason. No role of this document names a `chatgpt_codex` ladder, so
FR-004 never reads this order; it exists so FR-001's lint accepts the
three entries and so an implementing PR invents no number
(`OD-GSP-JUDGE-001-006`).

### 5.2 A role names a cost ladder

A cost ladder is written `<provider>:<cost_tier>`. It expands, at
the point `ladder_for` yields rungs, to that provider's
`served_on_plan` entries at that cost tier ordered by
`cost_multiplier` ascending, followed by the same provider's entries
at the next cost tier up, in the same order. It stops there: a cost
ladder never reaches `HIGH`, so a judging role cannot walk onto a
frontier rung.

`claude-acp:LOW` therefore expands today to
`claude-acp claude-sonnet-5`, then `claude-acp claude-sonnet-5[1m]`.
The rungs are ordinary `"provider model"` lines and ENS-GSP-LADR-001
walks them under its existing error-only rule.

FR-003 and FR-004 together govern exactly one ladder, `claude-acp:LOW`
stepping to `MID` — the only ladder a role of §5.3 names. A ladder
written at `FREE` or `UNPRICED` is not defined by this document.

When every rung of a cost ladder is unavailable the role does not
run and is not escalated — the rule the `retro)` arm states today
(§3), now written for the whole set. The retrospective is skipped
and its deterministic report stands alone; a judging command that
must answer refuses and says which rung was unavailable.

### 5.3 The judging and summarising set

Eight recipes judge or summarise and move to `claude-acp:LOW`:
`ready`, `retro`, `testdigest`, `specscan`, `wfcheck`, `crosscheck`,
`validate`, `repl`. Each loses its `ollama`/`granite-agent`
`settings:` pin, so the ladder is what selects the rung.

The other local-pinned recipes stay as they are and are named here
so the boundary is not a judgement call: `prbody` (H-06, §0.3),
`route` and `intake` (they route and triage), `comms` (it drafts),
`ghwork` (it calls `gh`).

The cheapest tier is for these eight and nothing else. No reviewing,
fixing, writing, implementing or Skeptic role may name a cost ladder
or carry `claude-acp/claude-sonnet-5` as a rung. The existing
`chatgpt_codex gpt-5.6-luna` rungs under `pr-fix` and `spec-author`
are unaffected: they name a model, not a cost ladder, and they are
the owner's 2026-09-15 fit-based design (`OD-GSP-JUDGE-001-002`).

### 5.4 The retrospective's evidence, scoped and bounded

Every retrospective is built from the repository it runs for. The
per-command form scopes by the session ids its own run ledger
recorded (§2.4) — exact, because those are the sessions the command
created. The aggregate `gsp retro <hours>` form scopes by
`sessions.working_dir` resolving under the repository root. A
pre-FR-015 row whose session column is `-` is counted in a stated
unattributed line, never silently folded into either repository.

The model receives exactly two things and reads nothing else: the
deterministic report, and a deterministic digest of the goose session
transcripts for those same sessions — the `messages` rows
`retro_report` already reads at `bin/gsp:retro_report`, now scoped the same
way the token table is. The digest is assembled by code, so what the
model gets is still measurement rather than prose it must re-read.

One budget governs the whole hand-off: at most 120,000 bytes,
carried by the existing `GSP_RETRO_REPORT_BYTES`, whose default
rises from 20,000. No second environment name is introduced. Within
it the report is assembled first and the transcript digest fills
what remains, so a large report can never be crowded out by
transcript text; when the total would exceed the budget the digest
is cut first and the existing truncation notice states the figures,
as `do_retro` does today. The whole report stays on disk at
`$RETRO_DIR` either way (ENS-GSP-TELE-001 FR-024).

### 5.5 Measured change, or nothing

An improvement claim in a retrospective carries a **before** figure,
an **after** figure, the window each covers, and the basis each is
stated on.

The figures are read from the per-attempt row ENS-GSP-TELE-001
FR-025 widens — its `input_tokens`, `output_tokens` and
`cache_read_tokens` fields and its `cost_basis` — and from nowhere
else. For a `claude-acp` attempt that means FR-026's source, Claude
Code's own record for that attempt, never `usage_ledger`, whose
`claude-acp` input count §2.4 measures as wrong by a factor of 150.
A field the row carries as `-` is not a zero; it is an absent
measurement, and FR-012 governs it.

Two figures on different bases are never subtracted: a claim whose
two sides carry different `cost_basis` values reads `not measured`.

Where either side has no row, or the row's field is `-`, the claim
reads `not measured` and the retrospective asserts nothing else about
it. It does not estimate, extrapolate or reason from the absence.

### 5.6 Delivery order

**Ships first**, depending on nothing new: the two registry fields
and their lint, the cost-ladder expansion, the eight recipes' move
off the local rung, the ban of §5.3, the retrospective's
repository scoping and the one input budget.

**Ships second**: §5.5's measured change. It depends on the per-call
token ledger, which is ENS-GSP-TELE-001 v1.0.9 §4.9 FR-025 to FR-030
— spec PR #267 and implementation PR #276, both open on 2026-12-17
and neither merged (§2.4). The second PR is opened after #276 merges,
and it also waits on the first stage: a measured-change claim about a
ladder that has not moved has no before side to read.

**What the dependency is, exactly.** Not the existence of a ledger —
goose's `usage_ledger` is already per call and already joins through
FR-015's session column (§2.4). It is FR-026's `claude-acp` token
source. Every rung §5.3 introduces is a `claude-acp` rung, and
`usage_ledger` reports those rows as stubs, so without FR-026 every
figure §5.5 could state about a judging call would be `not measured`
by FR-012 — correct, and useless. The first stage is therefore
specified to ship complete and silent about measurement, not
degraded.

## 6. Alternatives considered

One row per option, laid out as blocks: H-01 bounds every line at 80
columns and a three-column table of reasons cannot hold one.

**Amend ENS-GSP-TELE-001 rather than write a new document.**
*Rejected by drafter (proposed)* — TELE-001 is 1,015 lines in the
pre-skeleton format with no §0 and no Alternatives or Risks section,
and this unit's subject is a ladder and a report, not a registry. The
registry part of it is two fields FR-001's "each carrying" already
admits (§0.3), which is the only piece an amendment would have
carried.

**Keep the local rung and lengthen the prompt.**
*Rejected by owner* — 773 of 773 failures against a median 892-byte
input (§2.1, §2.2) is not a prompting problem.

**Give the judging roles an Opus fallback behind the Sonnet rungs.**
*Rejected by owner* — it reverses the unit. The brief forbids the
cheapest tier escalating to a frontier rung, and `bin/gsp` records
what happens when it may: 17 retrospectives walked to Opus or Sol in
14 days.

**Derive the multiplier from `cost_per_1m_input`.**
*Rejected by drafter (proposed)* — every subscription entry prices at
`0` (§2.3), so the derivation returns one number for three rungs. This
is the ask point the Skeptic raised, and §5.1 answers it by stating
what the field measures instead.

**Add a second cost ranking to the existing `tier` field.**
*Rejected by drafter (proposed)* — `tier` is a vendor-spanning
capability ladder read by `tier()` and `gsp usage`, and overloading it
would make one word mean role fit in one reader and cost in another.
`cost_tier`'s five values overlap `tier`'s five in none.

**Scope the retrospective by `$GSP_CACHE` rather than by session.**
*Rejected by drafter (proposed)* — the cache directory names the
profile, not the calls. `sessions.working_dir` and the run ledger's
session column name the work (§2.4), and two profiles can point at one
repository.

**Read `usage_ledger` for §5.5 instead of waiting for FR-026.**
*Rejected by drafter (proposed)* — this was the Skeptic's ask point,
and checking it is what found the answer. `usage_ledger` is per call
and its correlation key is live, so for a Codex or DashScope rung it
would serve. But every rung §5.3 introduces is `claude-acp`, and
`usage_ledger`'s `claude-acp` rows are stubs by a factor of 150
(§2.4), so the one measurement this unit most needs is the one it
cannot supply. FR-026 is the source; §5.6 waits for it.

## 7. Risks and failure modes

One row per risk, as blocks, for the reason §6 gives.

**236 Claude calls a week exhaust quota implementation work needed.**
Noticed by `gsp quota` and by the next lane that parks. Stated, not
mitigated: the cheapest rung, no frontier escalation, and
`GSP_RETRO`'s opt-in default holds it at 36 a week (§2.5). Accepting
the figure is the owner's call, `OD-GSP-JUDGE-001-003`.

**`claude-acp/claude-sonnet-5` has never been called from this stack.**
Noticed by the first judging call, as a step to the `MID` rung. The
ladder's second rung is the form in daily use, so a first rung that
cannot answer costs one step, not the call (§2.3).

**A smaller Claude rung exists and `LOW` is set one tier too high.**
Noticed by `gsp probe`. `OD-GSP-JUDGE-001-005` is the question; the
multiplier rule of §5.1 re-bases a provider without a schema change.

**The transcript digest puts repository content in a summary on disk.**
Nobody notices automatically. Accepted: the summary lands under
`$GSP_CACHE`, already the home of findings, round files and raw
transcripts, which `.gitignore` keeps out of the tree (H-04).

**A reader treats `10.0` as ten times the money.**
Noticed by a reader of the registry, or by nobody. §5.1 and FR-002
state what the number measures, and the lint asserts order, never
magnitude.

**PR #267 or PR #276 is abandoned or lands in a different shape.**
Noticed by whoever opens the second-stage PR and finds no widened
row. §5.6's first stage is complete without it and ships alone;
§5.5's requirements then stay unbuilt and this document is the record
of why, rather than a half-measured retrospective nobody can audit.

**`claude-acp` starts reporting `usage_ledger` tokens honestly and
FR-026's separate source then disagrees with it.**
Noticed by `gsp usage`'s cost-coverage line. ENS-GSP-TELE-001 owns
both sources and their reconciliation; §5.5 reads the per-attempt row
whatever FR-026 chooses to fill it from, so this document needs no
change when that moves.

## 8. Functional requirements

| ID | Requirement |
|---|---|
| **FR-001** | Registry entries gain `cost_tier` and `cost_multiplier`. |
| **FR-002** | `cost_multiplier` is provider-local quota weight, not money. |
| **FR-003** | The two fields agree in order within a provider. |
| **FR-004** | `<provider>:<cost_tier>` expands to rungs, two tiers deep. |
| **FR-005** | A cost ladder never yields a `HIGH` rung. |
| **FR-006** | An exhausted cost ladder skips or refuses, never escalates. |
| **FR-007** | Eight recipes move to `claude-acp:LOW` and lose their pin. |
| **FR-008** | No checking or writing role reaches the cheapest tier. |
| **FR-009** | A retrospective's evidence is scoped to one repository. |
| **FR-010** | One input budget of 120,000 bytes governs the hand-off. |
| **FR-011** | An improvement claim carries before, after, window and basis. |
| **FR-012** | No ledger row on either side: `not measured`, no claim. |
| **FR-013** | FR-011 and FR-012 ship after FR-001 to FR-010 have merged. |

**FR-001.** Every `libexec/models.json` entry MUST carry
`cost_tier`, one of `FREE`, `LOW`, `MID`, `HIGH`, `UNPRICED`, and
`cost_multiplier`, a number at least `0` or `null`. `UNPRICED` pairs
with `null` and with `rate_known: false`; every other value pairs
with a number; `FREE` pairs with `0`. `libexec/gsp-models` accepts
the widened set and rejects an entry missing either field.
*Acceptance:* `gsp-models lint` passes on the populated registry and
fails, naming the key, on a fixture entry missing `cost_tier`, on
`UNPRICED` with a number, on `LOW` with `null`, and on `FREE` with
`1.0`.

**FR-002.** `cost_multiplier` MUST be documented, in
`libexec/gsp-models` and in the registry's own header comment, as
relative quota weight within one provider's plan, with that
provider's cheapest `served_on_plan` entry at `1.0`, and MUST NOT be
derived from any `cost_per_1m_*` field of a `cost_source:
"subscription"` entry. No cross-provider comparison is defined.
*Acceptance:* a test asserts the three `claude-acp` entries keep
`cost_per_1m_input`, `cost_per_1m_output` and
`cost_per_1m_cache_read` at `0`, that each provider having a served
entry has exactly one at `1.0`, and that no code path compares
multipliers across two providers.

**FR-003.** Within one provider, no `LOW` entry's
`cost_multiplier` MUST exceed any `MID` entry's, and no `MID`
entry's MUST exceed any `HIGH` entry's.
*Acceptance:* `gsp-models lint` passes on the populated registry and
fails, naming both entries, on a fixture where one provider's `LOW`
entry is `3.0` and its `MID` entry is `2.0`.

**FR-004.** A `ladder_for` entry written `<provider>:LOW` MUST expand
to that provider's `served_on_plan` entries at `LOW` ordered by
`cost_multiplier` ascending, then that provider's entries at `MID` in
the same order. A `<provider>:MID` entry MUST expand to that
provider's `MID` entries only, per FR-005's bar on a `HIGH` rung.
Either form MUST yield ordinary `"provider model"` lines. A ladder
written at `FREE` or `UNPRICED` is not defined by this document.
*Acceptance:* a test asserts `ladder_for retro` against a fixture
registry yields `claude-acp claude-sonnet-5` then
`claude-acp claude-sonnet-5[1m]`, in that order, and that a fixture
adding a second `LOW` entry at `1.5` places it between them.

**FR-005.** A cost ladder MUST NOT yield a rung whose entry is
`cost_tier: HIGH`, whatever its own tier.
*Acceptance:* a fixture registry whose provider has `LOW`, `MID` and
`HIGH` entries: assert the expansion of `<provider>:MID` holds the
`MID` entries and no `HIGH` one, and that the test names the rung it
would have added.

**FR-006.** When every rung of a cost ladder is unavailable, the
role MUST NOT be escalated to any rung outside that ladder. `retro`
is skipped and its deterministic report is kept and its path
printed; any other role of §5.3 refuses, naming the unavailable
rungs. The `empty` and `fail` incidents of ENS-GSP-HARD-001 FR-022
are unchanged.
*Acceptance:* stub both rungs unavailable; assert `gsp retro` exits
0, writes no summary, keeps the report under `$RETRO_DIR` and prints
its path; assert `gsp ready <pr>` exits non-zero naming both rungs
and makes no further model call.

**FR-007.** `ready`, `retro`, `testdigest`, `specscan`, `wfcheck`,
`crosscheck`, `validate` and `repl` MUST resolve through
`claude-acp:LOW` and MUST NOT carry a `goose_provider: ollama` pin.
Each recipe touched bumps its `version:` (H-03).
*Acceptance:* a test asserts none of the eight files matches
`goose_model:\s*granite-agent`, that each resolves to §5.2's two
rungs, that `prbody`, `route`, `intake`, `comms` and `ghwork` still
carry their local pin byte-identically, and that each of the eight
has a risen `version:` against `main`.

**FR-008.** A role in the reviewing, fixing, writing, judging,
implementing or Skeptic set MUST NOT name a cost ladder, and MUST NOT
carry `claude-acp/claude-sonnet-5` at any rung position. The set is
`pr-review`, `pr-review-amendment`, `spec-review`,
`spec-review-amendment`, `spec-verify`, `spec-draft`, `spec-author`,
`spec-write`, `pr-fix`, `impl`, `research`, `spec-research`,
`skeptic`, `docs` and `incident-review`. A rung naming a model
outright is unaffected, including the `chatgpt_codex gpt-5.6-luna`
rungs of `pr-fix` and `spec-author`, the `chatgpt_codex
gpt-5.6-terra` rung of `incident-review` (`bin/gsp:8107`), and the
`claude-acp claude-sonnet-5[1m]` rung of `docs` (§5.3).
*Acceptance:* extend the ENS-GSP-TELE-001 FR-003 ladder walk: assert
no rung of those fifteen roles matches `<provider>:<cost_tier>` or
resolves to `claude-acp/claude-sonnet-5`, that the walk fails naming
the role and the rung on a fixture adding either, and that every
`gpt-5.6-luna` and `gpt-5.6-terra` rung present today is still
yielded.

**FR-009.** A retrospective MUST count only calls belonging to the
repository it runs for: the per-command form by the session ids its
own run ledger recorded, the `gsp retro <hours>` form by
`sessions.working_dir` under that repository's root. A row with no
resolvable session MUST be reported on its own line, never
attributed.
*Acceptance:* a fixture `sessions`/`usage_ledger` pair holding calls
from two working directories plus one row with an unresolvable
session: assert the report for each repository counts only its own
calls, that the two reports differ, and that the unattributed row
appears once, on its own line, in both.

**FR-010.** The bytes handed to the retrospective model MUST NOT
exceed `GSP_RETRO_REPORT_BYTES`, whose default is `120000`. The
deterministic report is assembled first; the transcript digest fills
the remainder and is the first thing cut. No other input reaches the
model, and no new environment variable is introduced.
*Acceptance:* a fixture whose report is 10,000 bytes and whose
transcript digest is 500,000: assert the handed file is at most 120,000
bytes, contains the whole report, carries the existing truncation
notice with both figures, and that the untruncated report remains at
`$RETRO_DIR`. A second fixture whose report alone exceeds the budget
asserts the digest is absent entirely. A third assertion counts the
distinct `GSP_*` names in `bin/gsp` and finds it unchanged.

**FR-011.** Every improvement a retrospective claims MUST carry a
before figure, an after figure, the window each covers, and the
`cost_basis` of each, read from the per-attempt row
ENS-GSP-TELE-001 FR-025 widens and from no other source. A
`claude-acp` attempt's figures MUST come from FR-026's source, never
from `usage_ledger`. Two figures whose `cost_basis` values differ
MUST NOT be compared.
*Acceptance:* a fixture widened ledger with a `claude-acp` row and a
`chatgpt_codex` row: assert a claim over each prints both figures
with that row's own `cost_basis`, that a claim whose two sides carry
different `cost_basis` values prints `not measured`, and that no code
path reads `usage_ledger` for a `claude-acp` figure.

**FR-012.** Where either side of a claim has no per-attempt row, or
that row carries the field as `-`, the retrospective MUST print
`not measured` for it and MUST make no further assertion about that
improvement — no estimate, no extrapolation and no inference from the
absence. A `-` MUST NOT be read as a zero.
*Acceptance:* a fixture window with rows on one side only, and a
second whose row carries `input_tokens` as `-`: assert both lines
read `not measured`, that the output carries no number for either
claim, that neither is reported as a 100% reduction, and that the run
still exits 0.

**FR-013.** FR-011 and FR-012 MUST be implemented in a PR opened
after both the PR carrying FR-001 to FR-010 and ENS-GSP-TELE-001's
implementation of FR-025 to FR-030 (PR #276) have merged. The first
PR ships complete and silent about measurement.
*Acceptance:* the second PR's body names both merged PRs and the
commit sha of each; a test asserts the first PR's retrospective
output carries no before/after line, and that the widened
per-attempt row FR-011 reads is present in the tree before the
second PR's own tests run.
