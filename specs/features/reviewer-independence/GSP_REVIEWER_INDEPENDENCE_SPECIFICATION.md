# GSP Reviewer Independence — A Guard in Code, Not a Convention

**Specification ID:** ENS-GSP-INDEP-001
**Status:** `Accepted` — ENS-GSP-INDEP-001-ADOPT is `accepted` (owner,
2026-11-10). OD-E00-1 is `accepted` (owner, 2026-11-09) and §4 is written
to it. OD-GSP-INDEP-001-001, -002, -003, -006, -007 and -008 are
`accepted` (owner, 2026-11-10); -004, -005, -009 and -010 stay
`proposed` at the defaults §4 already makes binding. -008 is settled by
exempting generated `specs/state/*.md` files from H-01's 80-column rule
in the constitution.
**Version:** 1.0.9
**Date:** 2026-11-22
**Owners:** the repository owner (adoption, OD-E00-1, and the three
owner-only calls, all accepted 2026-11-10); no other approver.
**Map:** Reviewer independence enforced in code at rung selection, with
a per-branch author ledger.
**Related specifications:** ENS-GSP-TELE-001 (FR-001 the model registry
— this unit adds its eighth field and amends its lint and test, §4.1,
OD-GSP-INDEP-001-005), ENS-GSP-LADR-001 (FR-001/FR-011 `classify_out`
and the error-only ladder this unit filters but does not reorder),
ENS-GSP-QUOTA-001 (FR-009's `defer-quota`/`skip-quota` rows and the
soft/hard rule the tail of §4.4 steps past), ENS-GSP-HARD-001
(FR-001/FR-002 the circuit this unit reads and never writes),
ENS-GSP-AMEND-001 (FR-004–FR-007, the amendment recipes and the
synthesised reviewer pin §4.4 must be able to drop), ENS-GSP-VERD-001
(FR-010/FR-011 the rendered findings file §4.6 adds a line to),
ENS-GSP-PROV-001 (`gsp clean`, which does not sweep this unit's ledger
— OD-GSP-INDEP-001-006), ENS-GSP-SKILL-001 (§4.8's gotcha row, and
FR-005's two env profiles and their drift guard, which §4.11 amends —
OD-GSP-INDEP-001-010), ENS-GSP-GATES-001 (§4.6's rule that a read
variable is documented in `gsp --help`'s `Env:` block),
ENS-GSP-CORPUS-001 (FR-004/FR-006 for registration, FR-007 for the
generated `specs/state/` files, and FR-002 for the constitution's own
text — where H-01's carve-out for generator-written state files
lives, which §7 item 4 relies on),
ENS-GSP-SKEPTIC-001 (FR-031 item 1, the follow-up amendment this
document fulfils, and FR-023, the interval clause it retires —
OD-GSP-SKEPTIC-001-016),
and the constitution's H-01, H-02, H-05, H-06 and P-01.
**History:** see specs/changes/, newest v1.0.9

## 0. Scope notes and open questions

### 0.1 What this unit changes, and what it must not

Today `gsp` chooses a reviewer by configuration and hopes. The README
states the rule as an invariant — "the reviewer must never be the model
that wrote the code in that PR" (`docs/REFERENCE.md:#the-front-half-was-missing-until-2026-08-28`) — and then says,
in a block quote directly beneath it, that nothing enforces it
(`docs/REFERENCE.md:#why-this-way-round-revised-2026-08-28`). This unit makes the rule a check in code, at the one
place in `bin/gsp` whose own comment already claims to be that check.

What it must not change: the ladder's composition and order
(`ladder_for`), `classify_out`'s classes, the circuit's JSON schema, the
quota verdicts, the recipes' prompts, or what any role is asked to do. A
checking role's rung list is *filtered and reordered* by this unit, and
from v1.0.5 it may also gain **exactly one** rung: the explicit reviewer
fallback the operator names in the environment (§4.10, FR-020). No new
provider, model or recipe appears — the added rung is one an operator
wrote down, resolved through the same registry and partitioned by the
same FR-009 rule as every rung the ladder produced.

A reviewer who finds a new ladder rung, a changed `classify_out` class,
a reordered `ladder_for` case or an edited prompt has found a defect in
the implementing change, not a design choice. FR-020's rung is the one
addition this document licenses, it is bounded to the checking roles,
and it carries no exemption from anything in §4.4.

### 0.2 Normative language

MUST, MUST NOT, SHOULD and MAY carry their ENS-SDS-001 meanings. Every
MUST in this document is numbered `FR-nnn` in §4; a sentence in §0 to §3
describes or motivates and binds nothing on its own.

### 0.3 Scope of authority, and where this unit's records live

This document owns one new file, `libexec/gsp-authors`, one new suite,
`tests/independence`, and in `bin/gsp` exactly: the rung-selection loop
at `bin/gsp:quota_parked_line`, the `ok` arm of the attempt dispatch at
`bin/gsp`, the `GSP_REVIEW_BRANCH` setting at every
`goose_run` of a checking or author role — FR-013's two tables: the
`review`, `specreview`, `specloop`, `loop`, `verify`, `specnew`, `fix`,
`define`, `build`, `impl`, `feature` and `specpr` arms — the provenance
line written beside `bin/gsp`, and the `gsp --help` env block. It owns
the `family` field it adds to `libexec/models.json` and the two
validators that would otherwise reject it (§4.1).

From v1.0.5 it additionally owns, in `bin/gsp`, the explicit reviewer
fallback rung: the role-to-variable table FR-020 names, the append that
puts that rung last in `rungs`, the clause FR-022 adds to
`quota_lane_gate`'s rung set, and the `used-fallback-rung` row FR-023
writes. It owns the six `GSP_*_FALLBACK_PROVIDER`/`_MODEL` assignments
FR-024 adds to each of the two env profiles under
`skills/gsp-operator/references/`, and the three clauses FR-025 adds to
their drift guard in `tests/skill`. Those three files are
ENS-GSP-SKILL-001's (its FR-005), so §4.11 is a recorded touch on that
document exactly as §4.1 is a recorded touch on ENS-GSP-TELE-001's
(OD-GSP-INDEP-001-010, OD-GSP-INDEP-001-005). It owns no other byte of
either profile: the writer pins, `GSP_ON_LIMIT` and `GSP_NO_FALLBACK`
keep the values they carry today.

It owns no recipe, no ladder, no verdict arithmetic, no circuit record
and no quota adapter. Registration follows ENS-GSP-CORPUS-001 FR-004 and
FR-006: this unit's twelve records live in
`specs/features/reviewer-independence/decisions/`, and the generated
rows in `specs/state/decisions.md` are where their state is read from —
rows H-01's generator-header carve-out exempts from its 80-column
clause (§7 item 4).

H-06 (boundary) holds, and is the reason this unit is in scope at all:
it hardens *how* `gsp` picks the model that runs an ENS-WORKFLOW-001
review round. The round's recipe, its findings format, its verdict
vocabulary and the storefront's merge gate are untouched. A storefront
round that was already independent by configuration runs byte-identically
after this change; one that was not now says so, or does not run.

### 0.4 The three owner-only questions, and the seven delegated defaults

**Owner-only, and all three accepted as drafted (owner, 2026-11-10).
What each carries forward is its record's `revisit_when`, not an open
call. None gated building.**

- **OD-GSP-INDEP-001-006 — does the author ledger get swept, and with
  what retention?** `gsp clean` (ENS-GSP-PROV-001) sweeps locks, states,
  ledgers, gate temporaries and attempt logs by pattern, all of them
  files directly under `$GSP_CACHE`. This unit's ledger is a
  *subdirectory*, `$GSP_CACHE/authors/`, with one append-only TSV per
  branch, so no existing rule reaches it and none is added here. §4.2
  FR-006 states the consequence plainly — the ledger grows without
  bound, at roughly one 60-byte row per successful author round — and
  §5 makes the sweep a non-goal. The question the owner settles is
  whether a `gsp clean --authors` arm is worth a later unit and what
  retention it would use. Deleting the directory by hand is safe at any
  time and degrades every affected branch to `unverified` (§4.6), never
  to a false `verified`.
- **OD-GSP-INDEP-001-007 — does `unverified` ever become a halt?**
  §4.6 FR-015 runs the round and labels it. The alternative — refuse to
  review a branch with no recorded author and no recognised trailer —
  would refuse every human PR, which is why it is not the drafted
  behaviour. Whether, after the ledger has run long enough to be
  trusted, a `gsp`-authored branch reading `unverified` should halt
  instead is an owner call that needs data this unit exists to produce.
- **OD-GSP-INDEP-001-008 — how is H-01 reconciled with the generated
  `specs/state/*.md` rows?** This is the one question that is not about
  this unit's behaviour, and the one that reached an acceptance item
  rather than nothing: §7 item 4. `bash tests/run` compels a
  `gsp state write` after any specification edit and that generator
  emits rows far past 80 columns, so H-01's gate clause and its
  80-column clause could not both hold for any specification PR here.
  The owner took the first of the two routes rather than the second:
  H-01 now exempts a file carrying the `gsp state write` generator
  header from its 80-column clause (`specs/constitution.md:#rules`,
  ENS-GSP-CORPUS-001 FR-002), hand-written lines stay inside 80
  columns, and FR-007's generator is left unwrapped. §7 item 4 is
  written to that carve-out and closes by building; nothing in §4 ever
  waited on it.

**Delegated, recorded `proposed` for ratification, and already binding
on §4.** Each was dictated in the problem statement or is the one
reading of it that the code admits; §4 is written to each, so a change
of answer is an amendment to this document, not a redraft.

- **OD-GSP-INDEP-001-001 — family granularity is the weight vendor.**
  The owner's list is adopted and extended by three entries it did not
  reach (§4.1, FR-001).
- **OD-GSP-INDEP-001-002 — the same-vendor fallback's shape.** A
  non-identical rung of an author family, never the identical model.
- **OD-GSP-INDEP-001-003 — no env override permits identical-model
  self-review.**
- **OD-GSP-INDEP-001-004 — OD-GSP-INDEP-001-002 is enforced as an
  ordered tail, not as a selection-time predicate.** This is the one
  place where the
  problem statement's wording does not survive contact with the code,
  and §0.5 item 4 states why.
- **OD-GSP-INDEP-001-005 — the registry grows an eighth field, so this
  unit amends ENS-GSP-TELE-001's lint and its test.** "Note the touch"
  understates what is required: both validators reject an unknown field
  today, so the touch is a gate failure unless they are amended in the
  same change (§0.5 item 1).
- **OD-GSP-INDEP-001-009 — the explicit reviewer fallback is a
  per-role environment rung, not an exemption from
  `GSP_NO_FALLBACK`.** The alternative — make `GSP_NO_FALLBACK=1` mean
  "pinned only, except for checking roles, which also get their ladder"
  — was rejected: it silently changes what one variable means for half
  the roles, and it hands the reviewer every ladder rung rather than
  the one rung an operator chose and can read back. §4.10 is written to
  the env pair (§0.5 item 7).
- **OD-GSP-INDEP-001-010 — the profile's reviewer fallback is the
  other Claude tier at the same context window.** Opus writers get a
  Sonnet fallback, Sonnet writers an Opus one; §4.11 states the rule
  and both profiles, and it is a recorded touch on
  ENS-GSP-SKILL-001 FR-005.

### 0.5 Seven corrections to the problem statement

Recorded here because a false premise that reaches §4 becomes invisible.
Items 1 to 6 correct the v1.0.0 problem statement; item 7 corrects this
document's own v1.0.0–v1.0.4 premise and is why v1.0.5 exists. Each is
re-stated with its evidence in §2. Items 4 and 7 change what §4
requires; the rest make the case larger, not smaller.

1. **Adding `family` to `models.json` fails the gate today, in two
   places.** The problem statement asks for "a `family` field on every
   `libexec/models.json` entry (owned by ENS-GSP-TELE-001; note the
   touch), plus a test that every entry has one". A note is not enough.
   `libexec/gsp-models` rejects any key outside its seven-name
   `FIELDS` tuple, `tests/telemetry` lints the committed registry
   with it, and `tests/telemetry` asserts `set(e) == FIELDS`
   against its own seven-name literal. Adding the field without
   amending all three turns `bash tests/run` red — the H-01 gate. The
   test the problem statement asks for therefore already exists in two
   copies and is amended rather than written (§4.1, FR-002).
2. **Both DeepSeek entries are already registered.** "Register both
   `deepseek-v4-pro` and `deepseek-v4-pro-0813`" reads as if one were
   missing. Both are present (`libexec/models.json`, 25 entries, lint
   `ok`), and both are reachable: `-0813` through `ladder_for`'s
   `pr-review` and `spec-review` rungs and `reviewer_pair`, the bare
   name through `recipes/pr-review.yaml`'s own pin. What FR-001 adds is
   a `family` on each, which is also why the distinction matters: they
   are the same *family* and different *models*, so under
   OD-GSP-INDEP-001-002 one may review the other's work.
3. **The owner's family list does not cover three of the 25 entries.**
   `ollama/granite4.1:8b` does not match `granite-*`; `ollama/ornith:9b`
   matches no pattern at all; and `ollama/qwen2.5-coder:14b` and
   `ollama/qwen3.5:9b` are Alibaba weights served locally, which the
   `qwen*` rule does reach but only because it is written against the
   model half rather than the provider. FR-001 writes an explicit
   `family` per entry instead of a glob, so no pattern has to be right,
   and names the three it extends.
4. **"Cooling or quota-hard" cannot be evaluated where the filter
   runs.** The problem statement asks the filter to apply
   OD-GSP-INDEP-001-002's same-vendor fallback when "none remain or all
   remaining are cooling
   or quota-hard". The filter runs at `bin/gsp:quota_parked_line`, in rung
   *selection*. The circuit check runs at `bin/gsp:quota_lane_gate`, the quota
   check at `bin/gsp:quota_sweep_gate` — both inside the per-rung attempt loop,
   both after selection, and the quota one costs an HTTP call per rung.
   Predicting them at selection would duplicate two checks and spend
   quota probes on rungs that may never be reached. §4.4 FR-010 keeps
   the dictated *outcome* and moves the mechanism: selection appends
   the same-vendor rungs behind the independent ones as a marked tail,
   and the existing loop reaches that tail only after every independent
   rung was cooling, quota-hard or failed — which is
   OD-GSP-INDEP-001-002's condition, evaluated by the code that already
   evaluates it.
   OD-GSP-INDEP-001-004 records the substitution.
5. **The `specnew` order is draft, verify, review — not draft, review,
   verify.** All three are on Terra, which is the claim that matters and
   it is confirmed. The sequence in the arm is `spec-draft`
   (`bin/gsp:case_round_cap_reason`), then `spec-verify` (`bin/gsp:case_round_cap_reason`), then
   `gsp specreview` (`bin/gsp:case_round_cap_grant`). Worth correcting because
   `spec-verify` runs *before* any review exists, so on the default path
   the first thing that checks Terra's draft is Terra.
6. **`Co-Authored-By:` inference currently yields only `anthropic`.**
   `origin/main` carries 171 such trailers, all Claude
   (`Opus 5.5`, `Opus 5 (1M context)`, `Sonnet 5`, `Fable 5.1`,
   `Opus 5`); there is no Codex or OpenAI trailer in the history, and
   `gsp`'s own writer roles add none — `git grep -n 'Co-Authored-By'`
   over `bin/gsp` and `recipes/` returns nothing. The OpenAI arm of
   FR-005 is therefore specified and tested against a fixture, not
   against this repository's history, and the trailer path is a
   *secondary* source: it catches the Claude Code sessions that author
   PRs by hand, which is exactly the population the ledger cannot see.
7. **FR-010's tail is unreachable in the lane it was written for.**
   Up to v1.0.4 this document assumed the same-vendor tail is composed
   from rungs the ladder already produced. In the lane that governs
   this repository it produces none: the committed profile
   (`skills/gsp-operator/references/env-goose-config.md`) exports
   `GSP_NO_FALLBACK=1`, and `bin/gsp` then skips `ladder_for`
   entirely, so a checking role's `rungs` is rung 0 — the pinned Codex
   reviewer — alone. When Codex is spent there is nothing behind it to
   partition: FR-009 finds one rung, FR-010's tail is empty, and the
   round parks on `wait_for_provider` under `GSP_ON_LIMIT=wait`. That
   is the behaviour OD-E00-1 rejected on the owner's own authority,
   reached not by any rule in §4 but by a configuration §4 never
   reached. §4.10 closes it by giving the checking roles one rung that
   `GSP_NO_FALLBACK` does not cut, and §4.11 sets it in both profiles.
   The author roles keep `GSP_NO_FALLBACK`'s meaning exactly:
   park/wait is the right answer for a writer, because a writer that
   swaps vendor silently is the defect `docs/REFERENCE.md:#why-this-way-round-revised-2026-08-28` records.

### 0.6 What the implementing PR may not quietly widen

- No new provider, model or recipe. The filter removes and reorders
  rungs that `ladder_for`, `reviewer_pair` and the caller already
  produced; it never invents one. The one rung it *appends* is
  FR-020's, and that rung is not invented either: an operator wrote its
  `provider/model` into the environment, and it is dropped like any
  other if FR-009 finds it identical.
- No widening of FR-020 past the checking roles. The six author roles
  of FR-007 read no `_FALLBACK_` variable, and `GSP_NO_FALLBACK=1`
  leaves their `rungs` rung 0 alone, byte for byte as today. An
  implementing change that gives a writer a silent vendor swap has
  broken the thing `docs/REFERENCE.md:#why-this-way-round-revised-2026-08-28` records, not implemented
  FR-020.
- No write to the circuit. A rung dropped for independence is not a
  rung that failed, and FR-012 states that as a prohibition: no
  `record_quota`, no `circuit_record`, no cooldown, ever, from this
  unit's code path.
- No second ledger. The author ledger is one TSV per branch under
  `$GSP_CACHE/authors/`; `fallback.log`, `$RUN_LEDGER`, the case file
  and the circuit keep their shapes exactly.
- No env escape hatch for identical-model self-review (FR-016,
  OD-GSP-INDEP-001-003). `GSP_NO_FALLBACK=1` and an explicit
  `--provider/--model` are not escape hatches either: both are
  *filtered*, and a run left with nothing independent refuses.

### 0.7 The technique this borrows, and where it goes further

From `google/elephant-goldfish-model` (EGM), two things:

- **Fail loudly, never degrade silently.** EGM's rule is that "a review
  in the same context is not a Goldfish review"; its consequence here is
  FR-011 — a round that cannot be independent exits non-zero and halts
  the loop exactly as a reviewer failure does, rather than running and
  being counted.
- **The synthesizer's "Reviewer Status" table**, which states per
  reviewer whether it completed or did not run. Its consequence here is
  FR-014: every findings file and every posted review body carries one
  provenance line, so independence is a readable fact about a round
  rather than an assumption about a configuration.

Where this goes further than EGM: EGM isolates a reviewer by giving the
*same model* a fresh context. That defends against contamination by
conversation and not at all against a model's own blind spots. This unit
checks the **model family in code at rung selection**, so neither a
caller pin nor a fallback can collapse independence — which is precisely
the collapse `docs/REFERENCE.md:#why-this-way-round-revised-2026-08-28` records and nothing currently prevents.

## 1. Purpose

The rule is already written down twice and enforced zero times.

`docs/REFERENCE.md:#the-front-half-was-missing-until-2026-08-28`: "the reviewer must never be the model that wrote
the code in that PR. Direction is taste; sameness is the defect. If one
tier is unavailable, skip the round rather than let one model review its
own branch." `bin/gsp:state_queue_row`, in the `specreview` arm's own comment: "The
reviewer is never the model that wrote the spec." And `bin/gsp:quota_parked_line`,
the comment above the loop that would be the check: "Caller pins cannot
bypass Contributor eligibility or self-review checks."

The loop under that comment copies every rung into `eligible`
unconditionally (`bin/gsp`). It computes `cp` and `cm` — the
candidate's provider and model, rung 0's `"|"` sentinel resolved — and
then uses neither. The check is a no-op with its operands already in
scope.

Two live paths break the rule today, and a third is one quota refusal
away:

1. **The default `specnew` path.** `spec-draft` is pinned to
   `chatgpt_codex/gpt-5.6-terra`, `spec-verify` to the same, and
   `spec-review` leads on the same (§2). A new specification is drafted
   by Terra and then checked twice by Terra, on the default path, with
   no flag set.
2. **The fallback path.** An author role whose own rungs are spent walks
   onto the reviewer's model. `docs/REFERENCE.md:#why-this-way-round-revised-2026-08-28` records the near miss:
   authoring PR #98, `spec-author` hit three transient errors on
   `chatgpt_codex/gpt-5.6-luna` and fell to
   `claude-acp/claude-sonnet-5[1m]`; had the reviewer's ladder fallen
   the same way, Sonnet would have reviewed its own text and the round
   would have been posted as independent.
3. **The amendment path.** When a round is classified as an amendment,
   `bin/gsp:decision_open_ids` *synthesises* a reviewer pin —
   `--provider chatgpt_codex --model gpt-5.6-terra` — and `GSP_REVIEW_`
   `AUTOTIER=1` synthesises the same pin at `bin/gsp:next_round`. On a
   specification Terra drafted, the light re-review is pinned to Terra
   by `gsp` itself, with no operator involved.

With two vendors live, every fallback is a candidate for self-review:
the ladder has nowhere else to go.

This unit makes the guard real, and makes the one case it cannot fix —
a branch with no recorded author — say so instead of passing silently.

**And a fourth path, which v1.0.5 adds: the pinned-only lane, where
the reviewer does not fall back at all.** The guard above decides *who*
may review. It says nothing about whether anyone is left to ask, and in
this repository's own lane nobody is: the committed profile exports
`GSP_NO_FALLBACK=1`, which cuts every checking role to its pinned Codex
rung, and `GSP_ON_LIMIT=wait`, which parks that rung when its window is
spent. OD-E00-1 settled on the owner's own authority that review
degrades rather than waits; the profile does the opposite, and FR-010's
same-vendor tail — written for exactly this case — is unreachable
because there is no second rung for it to be composed from (§0.5 item
7, §2). The overnight runs only finished because a hand-written night
env outside the repository re-pinned the reviewer to Claude Sonnet
while the Codex circuit cooled. A profile whose stated rule needs an
out-of-repo workaround to hold is not a profile that states the rule.
§4.10 gives the checking roles one fallback rung that `GSP_NO_FALLBACK`
does not cut, and §4.11 commits it.

## 2. Evidence

Measured 2026-11-09 against this worktree's `HEAD` (`8383dd3`). Every
figure is reproducible from the command beside it.

**The no-op check.** `bin/gsp:quota_parked_line`:

```bash
  # Caller pins cannot bypass Contributor eligibility or self-review checks.
  local candidate cp cm
  local -a eligible=()
  for candidate in "${rungs[@]}"; do
    cp=${candidate%%|*}; cm=${candidate#*|}
    [[ $candidate == "|" ]] && { cp=$r0_p; cm=$r0_m; }
    eligible+=("$candidate")
  done
```

`cp` and `cm` are assigned and never read: `git grep -n '\bcp\b' bin/gsp`
and the same for `cm` return these two lines and nothing else in
`goose_run`. The function the comment describes is the loop body that
was never written.

**The default `specnew` path is Terra three times.** From the recipes'
own `settings:` blocks and `bin/gsp`:

| Step | Recipe | Rung 0 | Source |
|---|---|---|---|
| draft | `spec-draft` | `chatgpt_codex/gpt-5.6-terra` | recipe pin |
| as-built | `spec-verify` | `chatgpt_codex/gpt-5.6-terra` | balanced pair |
| review | `spec-review` | `chatgpt_codex/gpt-5.6-terra` | balanced pair |

`reviewer_pair` (`bin/gsp:reviewer_pair`) returns a Codex rung and a DashScope
rung for `spec-review|spec-verify`; `balanced_rungs`
(`bin/gsp`) appends the DashScope seat only when
`dashscope_configured`. With no `DASHSCOPE_API_KEY` — the state this
host is in — the pair has one seat, so the alternation that makes the
two vendors peers has nothing to alternate with and Codex leads every
round. `spec-draft` shares the checking roles' `ladder_for` case
(`bin/gsp:1-: case spec-review|spec-verify|spec-draft`), so its rung 1
is Terra's own ladder neighbour too.

**No per-branch record of authorship exists.** A `fallback.log` row is
six tab-separated columns written at `bin/gsp:timeout_for` —
timestamp, recipe, `provider/model`, class, status, recipe version — and
the two skip rows (`bin/gsp:quota_lane_gate`, `quota_log` at
`bin/gsp`) have the same shape. There is no PR column, no branch
column, and no seventh field. `$RUN_LEDGER`'s row
(`bin/gsp:timeout_for`) is the same six with a duration in place of the
version. Nothing in `$GSP_CACHE` answers "which model wrote this
branch".

**Only two vendors are live.** `libexec/models.json` registers 25 models
across four providers (`chatgpt_codex`, `claude-acp`, `dashscope`,
`ollama`). `dashscope` needs `DASHSCOPE_API_KEY`, which
`dashscope_configured` reports absent here — and `bin/gsp` acts on that,
dropping a DashScope rung 0 outright. `ollama` serves `granite-agent`
for `retro` and the local roles, never a checking role. So the reviewer
pool for `pr-review`, `spec-review` and `spec-verify` is Codex and
Claude, and an author role that exhausts its own vendor has exactly one
other place to land: the reviewer's.

**The registry has no `family`, and will not accept one.**

```
$ python3 libexec/gsp-models --registry libexec/models.json lint
libexec/models.json: 25 entries, all seven fields present and consistent
```

`libexec/gsp-models` fixes `FIELDS` at seven names;
`libexec/gsp-models` reports `unknown field(s)` for anything else;
`libexec/gsp-models:RegistryError` prints the count above. `tests/telemetry`
runs that lint against the committed registry and
`tests/telemetry` re-asserts the seven-name set independently.
Three edits, not one note.

**Both DeepSeek names are present and both are reachable.**
`dashscope/deepseek-v4-pro` (HEAVY) is `recipes/pr-review.yaml`'s own
pin; `dashscope/deepseek-v4-pro-0813` (HEAVY) is the rung
`ladder_for` and `reviewer_pair` both name.

**The trailers that exist are all Claude.**
`git log --format='%b' origin/main | grep -i co-authored-by | sort |
uniq -c` yields 87 `Claude Opus 5.5`, 46 `Claude Opus 5 (1M context)`,
20 `Claude Sonnet 5`, 14 `Claude Fable 5.1`, 4 `Claude Opus 5` — 171
rows, one vendor. No `gsp` role writes a trailer at all.

**`GSP_REVIEW_BRANCH` does not exist.** `git grep -n GSP_REVIEW_BRANCH`
returns nothing. The branch is nonetheless already in hand at both loop
call sites — `specloop` computes `br=$(pr_branch "$pr")`
(`bin/gsp:spec_freeze_guard`) and `loop` computes `lp_br=$(pr_branch "$pr")`
(`bin/gsp:freeze_agreed_remedy`) — and `pr_branch` itself is `bin/gsp:pr_branch`. The
reviewer's own clone is on a **detached HEAD** by construction
(`bin/gsp`), which is why the branch must be passed in rather
than read from the tree the reviewer is standing in.

**The provenance line has an exact precedent.**
`insert_amendment_note` (`bin/gsp:insert_amendment_note`) already inserts one line
immediately below the `## Verdict` value of a findings file, after
`mark_verdict_partial` has rewritten that value, and is called at
`bin/gsp`. FR-014 reuses its shape and its call site.

**The committed profile cannot reach FR-010's tail.** Added for
v1.0.5, measured 2026-11-13 against this worktree's `HEAD`.
`skills/gsp-operator/references/env-goose-config.md` exports
`GSP_NO_FALLBACK=1` and `GSP_ON_LIMIT=wait`. In `bin/gsp` those two
values have these consequences, in this order:

- `bin/gsp` — `GSP_NO_FALLBACK=1` skips `ladder_for`, so
  `rungs` is rung 0 alone.
- `bin/gsp:ladder_for` — the same value drops the ladder from
  `quota_lane_gate`'s rung set.
- `bin/gsp:ladder_for` — `GSP_ON_LIMIT=wait` then parks that one rung
  on `wait_for_provider`.

So for `spec-review`, `spec-verify`, `pr-review`, the two `-amendment`
recipes and `spec-paraphrase`, the whole rung list in this lane is the
pinned `chatgpt_codex/gpt-5.6-terra`. FR-009's partition over a
one-element list is a no-op, FR-010's tail is empty by construction,
and a spent Codex window parks the round rather than degrading it —
the outcome OD-E00-1 names and rejects.

The profile's own prose says the opposite in three places, which is the
drift this amendment closes: its rule 2 ("the reviewer becomes the
other model of the writer's own vendor … rather than waiting"), the
same rule in `env-storefront.md`, and `docs/REFERENCE.md:#model-routing-codex-tiers-replace-muse-2026-09-23` ("a spent Codex
reviewer falls back to the other Claude model rather than waiting").
Three statements of a behaviour no committed setting produces.

**The workaround lives outside the repository.** The overnight runs
set reviewer pins to Claude Sonnet from a hand-written night env
(`~/work/night-*/gc.env`, its `_rv_cool` arm) while the Codex circuit
was cooling. Nothing in this repository records that, nothing tests it,
and a lane started without it parks. FR-024 replaces it with six
committed assignments per profile, which the drift guard then holds in
place (FR-025).

**The balanced-pair counter advances before any filter could run.**
`balanced_rungs` increments `$CACHE/rr-<recipe>.count` under `flock`
while *composing* the rung list (`bin/gsp`), which is before
`bin/gsp:quota_parked_line`. A seat this unit filters out has therefore already been
counted. §4.9 records the drift rather than hiding it.

## 3. Scope

**In scope.** One new helper, `libexec/gsp-authors` (Python, H-02). One
new suite, `tests/independence`, sourced by `tests/run`. In
`libexec/models.json`, a `family` on each of the 25 entries. In
`libexec/gsp-models`, the `FIELDS` tuple, the `family` validation, the
lint's summary line, and one new `families` subcommand. In
`tests/telemetry`, the two seven-name assertions. In `bin/gsp`: the
rung-selection loop at `1543-1552`, the `ok` arm at `1939-1941`, the
`GSP_REVIEW_BRANCH` setting in the twelve arms of FR-013's two tables
(`review`, `specreview`, `specloop`, `loop`, `verify`, `specnew`,
`fix`, `define`, `build`, `impl`, `feature`, `specpr`), the provenance
insertion beside `4729`, and the `Env:` block at `6775`. In
`docs/REFERENCE.md`, the "Open gap" block quote at `417-434`. In
`skills/gsp-operator/references/gotchas.md`, one new numbered row.

Added in v1.0.5. In `bin/gsp`: the checking-role-to-variable table and
the append that puts FR-020's rung last in `rungs`, the matching clause
in `quota_lane_gate` (`bin/gsp:quota_lane_gate`), FR-023's `used-fallback-rung`
row, and the five new names in the `Env:` block. In
`skills/gsp-operator/references/env-goose-config.md` and
`env-storefront.md`, ten new assignments each and the prose that reads
them back. In `tests/skill`, FR-005's required-variable list, its
`profile_vendors` helper and one new assertion. In `docs/REFERENCE.md`,
the two-vendor note at `3-14` and the two tail bullets of the box
FR-017 already owns. In `tests/independence`, three new cases.

Added in v1.0.8. `skeptic` in FR-008's list and the
`GSP_SKEPTIC_FALLBACK_` row of FR-020's table
(ENS-GSP-SKEPTIC-001 FR-031 item 1, OD-GSP-SKEPTIC-001-016). Round 1
corrected FR-020's Env:-block clause, FR-024, FR-025 and FR-025's
Acceptance line to match: each had read five pairs/ten assignments/
ten names before skeptic's seventh role made FR-020's table six
pairs/twelve, and each now reads six/twelve. No other clause of this
document changes beyond that correction. The matching edit to
`INDEP_CHECKING_ROLES` and `indep_fallback_vars` in `bin/gsp` is the
Skeptic's own implementing PR, built from this spec after it merges;
this PR writes no code.

**Out of scope.** `ladder_for` and `reviewer_pair`'s contents.
`classify_out`. `libexec/gsp-circuit` and every circuit record.
`libexec/gsp-quota` and every adapter. Every recipe under `recipes/`
(none is touched, so H-03 bumps nothing). `libexec/gsp-review-io`'s
posting mechanics. `gsp clean` and the ledger's retention
(OD-GSP-INDEP-001-006). The rest of `README.md`.
`GSP_CONTEXT_AND_TOKEN_EFFICIENCY.md`, `INSTALL.md`, `config.yaml`,
`sync-goose-config`.

## 4. Requirements

| ID | Requirement |
|---|---|
| **FR-001** | Every registry entry carries a `family`. |
| **FR-002** | Both registry validators accept and check `family`. |
| **FR-003** | `gsp-authors record` appends one row per author round. |
| **FR-004** | `gsp-authors families`/`models` answer from the ledger. |
| **FR-005** | `families` also infers from `Co-Authored-By:` trailers. |
| **FR-006** | With nothing known, the answer is `unknown`. |
| **FR-007** | An author role that classifies `ok` is recorded. |
| **FR-008** | The checking roles are a closed, named list. |
| **FR-009** | Author-family rungs are dropped, caller pin included. |
| **FR-010** | Same-vendor rungs follow as a marked tail. |
| **FR-011** | Only-identical refuses: non-zero, zero goose calls. |
| **FR-012** | One `skip-independence` row; never a circuit write. |
| **FR-013** | `GSP_REVIEW_BRANCH` names the branch under work. |
| **FR-014** | Findings files and review bodies carry a provenance line. |
| **FR-015** | `unverified` runs the round and says so. |
| **FR-016** | No environment variable permits identical self-review. |
| **FR-017** | The reference's "Open gap" box describes the guard. |
| **FR-018** | The operator skill's gotchas gain the matching row. |
| **FR-019** | The pair counter's drift is documented where it is read. |
| **FR-020** | A checking role gets one env-named fallback rung, last. |
| **FR-021** | That rung is partitioned and refused like any other. |
| **FR-022** | The lane gate counts it, so `wait` parks only if it is spent. |
| **FR-023** | A `used-fallback-rung` row counts each time it serves. |
| **FR-024** | Both env profiles set it to the other Claude tier. |
| **FR-025** | The profiles' drift guard holds FR-024 in place. |

### 4.1 The family registry

**FR-001.** Each of the 25 entries in `libexec/models.json` MUST carry a
`family` field: a non-empty string naming the **weight vendor** — who
trained the weights — not the provider that serves them
(OD-GSP-INDEP-001-001). The committed values are exactly:

| Entry | `family` |
|---|---|
| `chatgpt_codex/gpt-5.6-sol` | `openai` |
| `chatgpt_codex/gpt-5.6-terra` | `openai` |
| `chatgpt_codex/gpt-5.6-luna` | `openai` |
| `claude-acp/claude-opus-5[1m]` | `anthropic` |
| `claude-acp/claude-sonnet-5[1m]` | `anthropic` |
| `claude-acp/claude-sonnet-5` | `anthropic` |
| `dashscope/qwen3.8-max` | `alibaba` |
| `dashscope/qwen3.8-flash` | `alibaba` |
| `dashscope/qwen3.7-max` | `alibaba` |
| `dashscope/qwen3.7-plus` | `alibaba` |
| `dashscope/qwen3.6-flash` | `alibaba` |
| `dashscope/qwen3-coder-plus` | `alibaba` |
| `dashscope/qwen3-coder-flash` | `alibaba` |
| `dashscope/glm-5.2` | `zhipu` |
| `dashscope/deepseek-v4-pro` | `deepseek` |
| `dashscope/deepseek-v4-pro-0813` | `deepseek` |
| `dashscope/deepseek-v4.1-flash` | `deepseek` |
| `dashscope/deepseek-v4-flash-0731` | `deepseek` |
| `dashscope/deepseek-v4-flash` | `deepseek` |
| `ollama/granite-agent` | `ibm` |
| `ollama/granite-agent:latest` | `ibm` |
| `ollama/granite4.1:8b` | `ibm` |
| `ollama/qwen2.5-coder:14b` | `alibaba` |
| `ollama/qwen3.5:9b` | `alibaba` |
| `ollama/ornith:9b` | `ollama/ornith:9b` |

The field is **explicit per entry, never a glob**. The owner's
granularity list is adopted; three entries it does not reach are
assigned here and flagged in OD-GSP-INDEP-001-001 for ratification:
`ollama/granite4.1:8b` (the list said `granite-*`, which this name does
not match) and `ollama/qwen2.5-coder:14b` / `ollama/qwen3.5:9b` (Alibaba
weights under the `ollama` provider, which the list's `qwen*` rule
reaches only by reading the model half). `ollama/ornith:9b` matches no
pattern in the list, so it **fails closed**: its family is its own
`provider/model` string, which is also the rule for a model that is not
in the registry at all. A model is thus never silently grouped with
weights it does not share.

An **unregistered** `provider/model` — one the registry has no entry for
— has as its family that exact `provider/model` string. Consequences,
both intended: it matches no registered family, so it is never dropped
as an author family it does not belong to; and it matches only itself,
so it is correctly refused as its own reviewer.

*Acceptance:* `tests/independence` loads the committed registry and
asserts every entry has a non-empty string `family`, that the 25 values
are exactly the table above, and that `families` (FR-002) resolves an
absent key to the key itself.

**FR-002.** `libexec/gsp-models` MUST accept and validate `family`, and
`tests/telemetry` MUST be amended to the eight-field set. Concretely:

- `FIELDS` (`libexec/gsp-models`) gains `"family"`, so
  `lint`'s `missing`/`extra` checks (`:92-99`) require it and still
  reject anything beyond the eight.
- `lint` reports a `family` that is absent, not a string, or empty
  after stripping, in the same `problems` list and the same format as
  every other field error.
- The summary at `libexec/gsp-models:RegistryError` reads `all eight fields`, and
  the module docstring's "exactly seven fields" block gains the row.
- A new `families` subcommand reads `provider/model` lines on stdin and
  prints `<provider/model>\t<family>` per line, resolving an
  unregistered key to itself per FR-001. This is the one reader
  `libexec/gsp-authors` and `bin/gsp` use; no second family table
  exists anywhere.
- `tests/telemetry`'s `FIELDS` literal gains `"family"` and the
  loop asserts the type and non-emptiness, so the suite that owns the
  registry's shape keeps owning it.

This is a touch on ENS-GSP-TELE-001's files and is recorded as one
(OD-GSP-INDEP-001-005). It adds no behaviour to `gsp usage`: `family`
is read by this unit and by nothing in the cost or tier arithmetic.

*Acceptance:* `python3 libexec/gsp-models --registry libexec/models.json
lint` exits 0 and prints `all eight fields`; a fixture registry with a
`family` removed, empty, or non-string fails the lint naming the key and
the field; `tests/run` is green, which is the only proof FR-002 needs
that the three edits of §0.5 item 1 were all made.

### 4.2 The author ledger

**FR-003.** A new helper, `libexec/gsp-authors` (Python, H-02), MUST
provide:

```text
gsp-authors record <branch> <provider/model> [--recipe R]
```

appending one row to `$GSP_CACHE/authors/<branch-slug>.tsv`, creating
the directory with mode 700 if absent. The row is four tab-separated
fields: an ISO8601 timestamp, the `provider/model` verbatim, the
resolved family, and the recipe (`-` when `--recipe` is absent). The
file is append-only; nothing in this unit rewrites or truncates it.

`<branch-slug>` is the branch name with every character outside
`[A-Za-z0-9._-]` replaced by `-`, which maps `spec/foo` to `spec-foo`.
Two distinct branches can therefore collide onto one slug, and the
consequence is stated rather than engineered away: a collision can only
*add* author families to a branch's set, so it can make a reviewer be
dropped that need not have been — never admit one that should have
been. Erring toward more independence is the correct direction for this
ledger, and it is why no hash disambiguator is specified.

Every write is best-effort in exactly the sense `fallback.log`'s rows
are (`bin/gsp:timeout_for`): a ledger that cannot be written MUST NOT
change a classification, a return code or a path. A missing row later
reads as `unverified` (FR-015), which is the honest degradation.

**FR-004.** The same helper MUST provide:

```text
gsp-authors families <branch> [--repo-dir D] [--base B]
gsp-authors models <branch>
```

`families` prints the recorded families for that branch, one per line,
sorted and de-duplicated, plus the families FR-005 infers from trailers.
`models` prints the recorded exact `provider/model` strings, one per
line, sorted and de-duplicated, **from the ledger only** — a trailer
names a vendor, never a rung, so it can contribute a family and never a
model. The pair is what FR-009 and FR-010 need: `families` says who may
not review, `models` says which rung is the identical one.

`--repo-dir` defaults to `$GSP_MAIN` and `--base` to
`${GSP_SPEC_BASE:-dev}`; both exist so a test can point the helper at a
fixture repository with no network and no real remote.

**FR-005.** `families` MUST also read the `Co-Authored-By:` trailers of
`origin/<base>..<head>` in `--repo-dir`, mapping:

- a trailer naming `Claude` or `anthropic.com` to `anthropic`;
- a trailer naming `Codex`, `ChatGPT`, `GPT` or `openai.com` to
  `openai`.

Matching is case-insensitive on the trailer's whole value. A trailer
matching neither contributes nothing — it is not an error and it is not
`unknown`; it simply adds no family, because guessing a vendor from an
unrecognised name is how a wrong family gets a correct reviewer dropped.
A git invocation that fails (no such ref, no remote, not a repository)
contributes nothing either and MUST NOT be an error: `families` answers
from whatever sources it has.

`<head>` is the branch argument when it resolves in `--repo-dir`,
else `HEAD`. Per §0.5 item 6 the OpenAI arm has no instance in this
repository's history, so FR-005's acceptance drives it from a fixture.

**FR-006.** When the ledger holds no row for the branch and no trailer
yields a family, `families` MUST print exactly `unknown` and exit 0.
`unknown` is a value, not an error: FR-015 turns it into a labelled
round rather than a halt. `models` prints nothing in that case and
exits 0.

The ledger is append-only and nothing sweeps it
(OD-GSP-INDEP-001-006): one row is on the order of 60 bytes, one row
per successful author round, under `$GSP_CACHE/authors/`, which `gsp
clean`'s pattern rules do not reach (§0.4). Deleting the directory is
safe and degrades affected branches to `unverified`.

*Acceptance (FR-003–FR-006):* `tests/independence` drives the helper
against a throw-away `$GSP_CACHE` and a fixture git repository: a
`record` then a `families` returns the family; two records of different
models in one family return one line; `models` returns both model
strings; a branch with only a Claude trailer returns `anthropic`; a
branch with only a fixture OpenAI trailer returns `openai`; an
unrecognised trailer returns `unknown`; a branch with neither returns
`unknown`; a `record` against an unwritable cache exits 0 and changes
nothing.

### 4.3 Recording on success

**FR-007.** In `goose_run`'s `ok` arm (`bin/gsp`), when the
recipe is one of the **author roles** —

```text
impl  pr-fix  spec-draft  spec-write  spec-author  docs
```

— and `GSP_REVIEW_BRANCH` is non-empty, `gsp` MUST record the rung that
actually served against that branch, via FR-003, with `--recipe` set to
the recipe's bare name. The rung recorded is the one the row at
`bin/gsp:timeout_for` reports: `${prov:-$r0_p}/${mdl:-$r0_m}`, the served
model and not the pin that was asked for. A role not in the list records
nothing, and a classification other than `ok` records nothing: the
ledger holds work that landed.

`goose_run` MUST additionally export, on the `ok` arm,
`GSP_SERVED_PROVIDER` and `GSP_SERVED_MODEL` for the rung that served.
FR-014's call site has no other way to name the reviewer: nothing in
`goose_run` reports its chosen rung to its caller today
(`git grep -n GSP_SERVED bin/gsp` returns nothing).

The author branch comes from the same `GSP_REVIEW_BRANCH` the checking
roles read (FR-013). It is one variable and not two because every arm
that runs an author role is already working on exactly one branch, and
a second name would be a second thing to forget to set.

FR-013's **author-role table** is what supplies it, and is where this
requirement would otherwise be unsatisfiable: in v1.0.0 that
requirement named only the checking-role arms, so no author-role call
site carried the variable and this clause recorded nothing. The table
names every arm that runs one of the six roles above and the branch
each already holds. `docs` is the one role with no row, because
`bin/gsp` has no call site for it at all — `ladder_for`'s
`spec-author|docs` case (`bin/gsp:outbox_summary`) and `recipes/docs.yaml` are its
only mentions — and an arm that ever invokes it falls under FR-013's
rule by construction.

An author role run outside those arms — a bare `goose run`, or a new
arm that omits the setting — records nothing, and the branch later
reads `unverified` (FR-015) rather than a false `verified`. That is the
honest degradation and not a licence: FR-013 is a MUST on every arm the
table names.

*Acceptance:* with a `goose` shim that succeeds, driving `goose_run
impl` with `GSP_REVIEW_BRANCH=b` leaves one ledger row naming the shim's
served rung and `--recipe impl`; driving `goose_run pr-review` the same
way leaves none; driving `goose_run impl` with a shim that fails leaves
none; `GSP_SERVED_PROVIDER`/`_MODEL` read back as the served rung.

### 4.4 Filtering at rung selection

**FR-008.** The **checking roles** are exactly:

```text
spec-review  spec-verify  pr-review
spec-review-amendment  pr-review-amendment
spec-paraphrase  skeptic
```

`spec-paraphrase` was added in v1.0.4 by the reconciliation
ENS-GSP-SPECQ-001 FR-019 orders: whichever of the two implementing PRs
lands second carries it. The paraphraser checks a spec for its owner,
so it must not be a model of the family that authored the branch.

`skeptic` was added in v1.0.8 by ENS-GSP-SKEPTIC-001 FR-031 item 1
(OD-GSP-SKEPTIC-001-016), the follow-up amendment that document's §4
owes this one. The Skeptic checks a branch for its own recorded
author, so it must not be a model of the family that wrote it either.
This amendment states the requirement only; the matching edit to
`INDEP_CHECKING_ROLES` in `bin/gsp` is a separate implementing PR
built from this spec (ENS-GSP-SKEPTIC-001 FR-023).

The list is closed and lives in one place in `bin/gsp`. For any other
recipe, rung selection MUST behave byte-identically to today: the filter
is a no-op and no ledger or registry lookup is made at all.

**FR-009.** For a checking role, the loop at `bin/gsp:quota_parked_line` MUST
partition `rungs`, preserving order within each part, using the family
of each candidate's `cp/cm` — the operands that loop already computes
and discards (§2) — and the author families of `$GSP_REVIEW_BRANCH`:

- **independent** — family not in the author families;
- **same-family, non-identical** — family in the author families, but
  the exact `provider/model` not in FR-004's `models` list;
- **identical** — the exact `provider/model` is in that list.

Every **identical** rung is dropped outright and never restored, by any
flag, pin or fallback (FR-016). A **caller pin** — rung 0, whether the
operator's `--provider/--model`, `GSP_REVIEW_PROVIDER`/`_MODEL`, or the
pin `gsp` synthesises for an amendment round at `bin/gsp:decision_open_ids` and
`bin/gsp:next_round` — is partitioned by the same rule as every other rung
and carries no exemption. Rung 0's `"|"` sentinel is resolved to
`$r0_p/$r0_m` first, which is what the existing line
`[[ $candidate == "|" ]] && { cp=$r0_p; cm=$r0_m; }` already does.

When the author families are `unknown` (FR-006), every rung is
independent by construction, the partition is a no-op, and the round
runs with FR-015's label.

**FR-010.** `rungs` MUST then be the independent part followed by the
same-family non-identical part, in that order, with the index of the
first same-family rung retained for FR-014
(OD-GSP-INDEP-001-002, OD-GSP-INDEP-001-004).

The tail is **not** reached by a prediction made at selection time.
`goose_run`'s existing loop steps to it only after every independent
rung ahead of it was skipped as cooling (`bin/gsp:quota_lane_gate`), skipped or
deferred by the pre-flight quota check (`bin/gsp:quota_sweep_gate`), or
attempted and failed. That is OD-GSP-INDEP-001-002's condition — "no
rung outside the author families is available (filtered out, cooling or
quota-hard)" —
evaluated by the code that already evaluates it, with no second circuit
read and no extra quota probe (§0.5 item 4). The observable outcome is
the dictated one: an author-family rung serves a review only when
nothing independent could.

Order within the tail is the ladder's own. No rung is promoted,
demoted or reordered relative to its ladder neighbours by this unit;
the tail is the ladder's own sequence with the independent rungs lifted
out in front of it.

**FR-011.** If **both** parts are empty — every rung was identical —
`goose_run` MUST, before any `goose run` invocation:

- file an incident of kind `independence` naming the recipe, the branch
  and the author families;
- print a note naming the branch, the author families and the rungs it
  refused;
- return non-zero.

A caller that drives rounds MUST treat that return exactly as it treats
a reviewer failure: `loop`, `specloop` and `specnew` halt, the round is
not counted, no findings file is written, nothing is posted, and the
verdict is never READY. Zero `goose run` calls are made and zero tokens
are spent. This is the behaviour `docs/REFERENCE.md:#the-front-half-was-missing-until-2026-08-28` already asks for
— "skip the round rather than let one model review its own branch" — and
EGM's "fail loudly, never degrade silently" (§0.7).

`GSP_NO_FALLBACK=1` reaches this arm by construction: `rungs` is then
rung 0 plus, from v1.0.5, FR-020's fallback rung when the operator named
one. With no fallback named, a pin of the identical model is the whole
ladder and the round refuses; with one named, the ladder is two rungs
and refuses only if *both* are identical. That is correct and is not an
edge case to soften — it is the one- or two-rung version of the same
rule, and an operator who names the author's exact model as the
fallback gets the refusal rather than a self-review (§7 item 1 case
13).

**FR-012.** Each dropped rung MUST append exactly one row to
`$CACHE/fallback.log`, in the six-column shape `skip-cooldown` already
uses (`bin/gsp:quota_lane_gate`), with `skip-independence` in the result
column and `0` in the status column. One row per dropped rung, written
at selection, so a shortened ladder is readable afterwards rather than
silent.

Dropping a rung MUST NOT write the circuit: no `record_quota`, no
`circuit_record`, no cooldown, no `circuit_reset`. An independence drop
is not a provider failure, and a rung parked for a cooldown it never
earned would then be unavailable to the *author* roles that may
legitimately use it. `gsp ladder` (`bin/gsp:reviewed_head`) counts the new
word with no change: it tallies column 4 generically.

*Acceptance (FR-008–FR-012):* see §7's test list, which names one case
per clause.

### 4.5 Naming the branch under work

**FR-013.** `GSP_REVIEW_BRANCH` MUST be in the environment of every
`goose_run` that runs a checking role (FR-008) **or an author role**
(FR-007), naming the branch that invocation reviews or authors. One
variable serves both kinds, for the reason §4.3 gives: a second name
would be a second thing to forget to set.

It MUST be set **per invocation** — an environment prefix on the
`goose_run` call, or an assignment inside the `( cd "$wt" && … )`
subshell that already wraps every author call — and MUST NOT be one
`export` at arm scope. `feature` is why: it runs `spec-author` against
`spec/$slug` and `impl` against `$br` in the same arm, so one arm-wide
value would name the wrong branch for one of the two, and a wrong
branch reads another branch's ledger — which can *admit* a rung FR-009
should have dropped, not merely drop one it need not have.

Both tables below abbreviate a `bin/gsp` line number to `:nnnn`.

The checking-role arms:

| Arm | Value | Source |
|---|---|---|
| `review` | the PR's `headRefName` | `pr_branch` (`bin/gsp:pr_branch`) |
| `specreview` | inherited from the `review` it `exec`s | — |
| `specloop` | its own `$br` | `bin/gsp:spec_freeze_guard` |
| `loop` | its own `$lp_br` | `bin/gsp:freeze_agreed_remedy` |
| `verify` | the current branch of `$root` | `rev-parse` in `$root` |
| `specnew` | its own `$br` `:5639` | its own `spec-verify` `:5716` |

`specnew`'s row is added in v1.0.1: it runs `spec-verify` itself
(`bin/gsp:case_round_cap_reason`) rather than through `"$0" verify`, so the arm that
drafts a specification is also an arm that runs a checking role on it.

The author-role arms. Each already holds the branch it is authoring and
already passes it to the recipe as `--params branch` or `--post-ref`,
so no arm computes a new value:

| Arm | Author role(s) | Value |
|---|---|---|
| `fix` | `pr-fix` `:4956` | `pr_branch "$pr"` `:4957` |
| `define` | `spec-write` `:5192`, `spec-author` `:5226` | `$br` `:5172` |
| `build` | `impl` `:5453` | `$br` `:5348` |
| `impl` | `impl` `:5795` | `$br`, argument 3 `:5775` |
| `specnew` | `spec-draft` `:5702`, `spec-author` `:5762` | `$br` `:5639` |
| `feature` | `spec-author` `:5898` | `spec/$slug` `:5900` |
| `feature` | `impl` `:5943` | `$br` `:5831` |
| `specpr` | `spec-author` `:6055` | `$br`, argument 2 `:6037` |
| `specloop` | `spec-author` `:6537` | `$br` `:6409` |

An arm reached through `"$0"` — `build-pr`'s `exec "$0" build`, `loop`'s
`"$0" fix`, `feature`'s `"$0" review` and `"$0" specreview`, `define`'s
and `specnew`'s `"$0" specreview` — computes its own value from its own
PR or branch and needs no prefix from its caller. Because nothing is
exported at arm scope, no parent's value can reach a child that does
not set its own, which is what makes `review`'s operator fallback below
safe.

It MUST NOT be derived inside `goose_run` from the working tree: the
reviewer's clone is on a detached HEAD by construction
(`bin/gsp`), so a tree-derived answer there is `HEAD` and not a
branch. `specloop` and `loop` already hold the value (§2); `review`
reads `${GSP_REVIEW_BRANCH:-$(pr_branch "$pr")}`, so an operator can
name the subject of a bare `gsp review` and a `pr_branch` that cannot
answer leaves the variable empty, which FR-006 and FR-015 turn into
`unverified` rather than into a halt. Every other arm in both tables
assigns its own computed value and discards any inherited one.

An operator MAY set `GSP_REVIEW_BRANCH` explicitly for a bare
`gsp review`; it is documented in the `Env:` block at `bin/gsp:resolve_spec_die`
alongside the variables it sits with, per ENS-GSP-GATES-001 §4.6's
documentation rule. It is a *subject* selector, never an override: it
says which branch is being reviewed, so it selects which ledger
FR-004 reads and nothing else. It cannot restore an identical rung,
exempt a pin from FR-009's partition, or widen what FR-016 forbids. A
wrong value therefore reads the wrong branch's author families — which
is why every arm in both tables computes its own and only a bare
`gsp review`, with no parent arm to inherit from, falls back to it.

### 4.6 Provenance on every round

**FR-014.** Every findings file a checking role produces, and every
review body posted from it, MUST carry exactly one provenance line:

```text
Reviewer: <provider/model> (<family>) · author families: <set|unknown> ·
independence: verified|same-vendor fallback|unverified
```

`<provider/model>` is the rung that served, from FR-007's
`GSP_SERVED_PROVIDER`/`_MODEL`. `<family>` is FR-002's answer for it.
`<set>` is FR-004's families, comma-separated and sorted, or `unknown`.
The status word is:

- `verified` — author families are known and the served rung's family
  is not among them;
- `same-vendor fallback` — the served rung came from FR-010's tail;
- `unverified` — the author families are `unknown` (FR-015).

The line is inserted into the findings file the way
`insert_amendment_note` inserts its own (`bin/gsp:insert_amendment_note`): one line
below the `## Verdict` value, after `mark_verdict_partial`, so it can
never occupy or overwrite the verdict line that
`verdict_is_ready` reads (`bin/gsp:verdict_is_ready`). Because
`post_review` posts the findings file as written
(`bin/gsp:classify_out`, `libexec/gsp-review-io post`), the posted body
carries the line with no change to the posting helper.

A `·` separator and no trailing full stop, so the line is one `grep`
away in a log, a file or a PR.

**FR-015.** A round whose author families are `unknown` MUST run, and
MUST say `unverified`. A human-authored PR has no ledger row and may
have no recognised trailer; refusing it would refuse the normal case.
The label is the deliverable: a reader can tell a round that was checked
from one that merely was not contradicted. Whether this ever becomes a
halt is OD-GSP-INDEP-001-007, accepted as drafted and revisited only
per its own `revisit_when` (§0.4).

*Acceptance (FR-014–FR-015):* `tests/independence` asserts the line's
exact shape in a findings file for each of the three status words, that
it sits immediately below the verdict value and never on it, and that
`verdict_is_ready` still reads the verdict correctly with the line
present.

### 4.7 No override

**FR-016.** No environment variable, flag, recipe field or config key
MUST permit a model to review its own work
(OD-GSP-INDEP-001-003). Specifically: `GSP_NO_FALLBACK`,
`GSP_FORCE`, `GSP_REVIEW_PROVIDER`/`_MODEL`,
`GSP_SPEC_REVIEW_PROVIDER`/`_MODEL`, `GSP_AMEND_PROVIDER`/`_MODEL`,
`GSP_REVIEW_AUTOTIER`, `GSP_REVIEW_RECIPE`, the six
`GSP_*_FALLBACK_PROVIDER`/`_MODEL` pairs FR-020 adds, and an explicit
`--provider/--model` are all subject to FR-009's partition, and none
restores an identical rung. The implementing change MUST NOT add a
variable that does, and `tests/independence` MUST assert that
`GSP_FORCE=1` and `GSP_NO_FALLBACK=1` each still refuse an
identical-only ladder.

FR-020's pair is named here deliberately rather than left to the
general rule. It is the one variable this unit adds that *lengthens* a
checking role's rung list, so it is the one most likely to be mistaken
for an escape hatch. It is not one: it names a rung, the rung is
partitioned, and a rung FR-009 calls identical is dropped with a
`skip-independence` row whether a ladder or an operator supplied it.

The reversal, if the owner ever wants one, is to edit this requirement
and its record — not to set a variable. That asymmetry is the point:
the guard's value is that it cannot be turned off in a hurry at 02:00.

### 4.8 Documentation

**FR-017.** `docs/REFERENCE.md`'s "Open gap" block quote (`417-434`) MUST be
replaced by a description of the guard: that the rule is enforced at
rung selection by model family, that caller pins and fallback are
filtered too, that a round with nothing independent left refuses rather
than running, that a round with no known author runs and is labelled
`unverified`, and the provenance line's shape. The operator workaround
the box documents — pin the reviewer away and set `GSP_NO_FALLBACK=1` —
MUST be removed, because after this unit a pin of the author's family
is dropped and the pin is no longer the mechanism.

The two surrounding sentences at `docs/REFERENCE.md:#the-front-half-was-missing-until-2026-08-28` stay word for word:
they state the rule, and this unit does not change the rule.

**v1.0.5 adds two obligations to the same box, and one outside it.**
The box MUST say that the last-resort tail is composed from the
ladder's own same-family rungs *and* from the role's explicit fallback
rung (FR-020), naming the `GSP_<ROLE>_FALLBACK_PROVIDER`/`_MODEL` pair,
and MUST say that `GSP_NO_FALLBACK=1` cuts the ladder but not that
rung — so a pinned-only lane still degrades rather than parking. The
sentence it must not leave standing is the current bullet's "reached
only once every independent rung was cooling, out of quota or failed",
read in a lane where the ladder supplies no rung to reach.

Outside the box, `docs/REFERENCE.md:#model-routing-codex-tiers-replace-muse-2026-09-23`'s two-vendor note already says "a
spent Codex reviewer falls back to the other Claude model rather than
waiting". That sentence MUST gain the mechanism — the fallback pair,
set in the two env profiles FR-024 names — so the claim is traceable
to a committed setting. Today it is traceable only to an env file that
is not in this repository (§2), which is the whole defect v1.0.5
closes. The two-vendor note is otherwise untouched, and the rest of
`docs/REFERENCE.md` stays out of scope (§3).

**FR-018.** `skills/gsp-operator/references/gotchas.md` MUST gain one
numbered row in that file's own three-part shape — the mistake, the
one-line fix, the evidence — reading, in substance: a round that
refuses with an independence incident is not a broken reviewer; the fix
is to give the ladder a rung outside the author's family (or to
authorise the owner's call on the vendor), never to re-run with a pin,
which is filtered. Evidence: this document's §2 and
`docs/REFERENCE.md:#why-this-way-round-revised-2026-08-28`. That file is ENS-GSP-SKILL-001's (§4.8 of it), and
its own preamble already provides for this: "a run that measures an
eighth adds a row here and a change file".

**FR-019.** The balanced-pair counter's drift MUST be documented where
the counter is read. `balanced_rungs` increments
`$CACHE/rr-<recipe>.count` while composing the rung list
(`bin/gsp`), which is before the filter at `bin/gsp:quota_parked_line`, so a
seat this unit drops has already been counted and the measured 50/50
parity of `docs/REFERENCE.md:#the-routing-rule` drifts by one tick per filtered seat. The
implementing change MUST add a comment at `balanced_rungs` stating that,
and MUST NOT move the increment. The risk is **accepted**: moving the
increment behind the filter would couple a parity counter to a ledger
lookup inside a `flock`, and parity is a reporting property while
independence is a correctness one. Re-reading the counter's meaning is
the cheaper fix if the drift ever matters, and
ENS-GSP-INDEP-001-ADOPT's `revisit_when` names it.

### 4.9 Implementing-PR hand-off

Every obligation this document places on the implementing PR's body:

| Requirement | PR-body evidence |
|---|---|
| §4.1 FR-002 | The `lint` output showing `all eight fields`. |
| §4.4 FR-012 | A `fallback.log` excerpt with a `skip-independence` row. |
| §4.5 FR-013 | `git grep -n GSP_REVIEW_BRANCH bin/gsp`, one hit per arm. |
| §4.6 FR-014 | One real provenance line per status word. |
| §6 | The three counted figures, from the commands §6 names. |
| §7 item 2 | `bash tests/run` exit status, from a fresh checkout. |
| §7 item 4 | `awk 'length>80'` over the diff: only `specs/state/*`. |
| §4.10 FR-020 | `git grep -n _FALLBACK_PROVIDER bin/gsp`, the role table. |
| §4.10 FR-023 | A `fallback.log` excerpt with a `used-fallback-rung` row. |
| §4.11 FR-024 | Both profiles' six pairs, and the writer pin each avoids. |
| §4.11 FR-025 | `bash tests/skill` exit status with the guard's new clauses. |

### 4.10 The explicit reviewer fallback rung

**FR-020.** For a **checking role** (FR-008), `goose_run` MUST append
one further rung to `rungs`, after the ladder block at
`bin/gsp` and after the balanced-pair reordering at
`bin/gsp:role_env`, so that it is the **last** entry of the list. The
rung is `$<prefix>PROVIDER/$<prefix>MODEL` for that role's prefix, and
the role-to-prefix table is closed and lives in one place in `bin/gsp`,
beside `INDEP_CHECKING_ROLES`:

| Checking role | Variable prefix |
|---|---|
| `pr-review` | `GSP_REVIEW_FALLBACK_` |
| `spec-review` | `GSP_SPEC_REVIEW_FALLBACK_` |
| `spec-verify` | `GSP_SPEC_VERIFY_FALLBACK_` |
| `spec-review-amendment` | `GSP_AMEND_FALLBACK_` |
| `pr-review-amendment` | `GSP_AMEND_FALLBACK_` |
| `spec-paraphrase` | `GSP_PARAPHRASE_FALLBACK_` |
| `skeptic` | `GSP_SKEPTIC_FALLBACK_` |

The prefixes mirror the steady-state pin each role already reads
(`GSP_REVIEW_*`, `GSP_SPEC_REVIEW_*`, `GSP_SPEC_VERIFY_*`,
`GSP_AMEND_*`, `GSP_SKEPTIC_*`), so a profile reads as a pin and its
fallback on adjacent lines. The two amendment recipes share
`GSP_AMEND_FALLBACK_` exactly as they share
`GSP_AMEND_PROVIDER`/`_MODEL` today.
`spec-paraphrase` has no steady-state pin and gains a fallback prefix
anyway: it is a checking role under FR-008, so a lane that parks it is
the same defect §0.5 item 7 names.

`skeptic`'s row is added in v1.0.8 by the same amendment that adds it
to FR-008 (ENS-GSP-SKEPTIC-001 FR-031 item 1, OD-GSP-SKEPTIC-001-016).
Its prefix mirrors `GSP_SKEPTIC_PROVIDER`/`_MODEL`, the steady-state
pin ENS-GSP-SKEPTIC-001 FR-024 already names, so no special case is
needed the way `spec-paraphrase`'s absent pin required one. The code
that reads the row — `indep_fallback_vars`'s table in `bin/gsp` — is
that document's implementing PR to write, not this one's.

Four clauses bound the append:

- **Both halves, or nothing.** The rung is appended only when both
  `_PROVIDER` and `_MODEL` are set and non-empty. A pair with one half
  set MUST be ignored and MUST emit one `note` naming the variable
  that is missing — never a half-resolved rung, and never a silent
  drop. A fallback rung has to be an exact `provider/model` because
  FR-009's identical test is on that exact string; this is also why
  `spec-verify` carries both halves here while its steady-state pin is
  provider-only (§4.11).
- **`GSP_NO_FALLBACK` does not cut it.** The append happens whether or
  not `GSP_NO_FALLBACK=1`. That variable's meaning is unchanged —
  "the *ladder* does not run" — and FR-020's rung is not a ladder
  rung; it is one rung an operator named, for one role, in writing
  (OD-GSP-INDEP-001-009).
- **No duplicate.** If the resolved `provider/model` already appears in
  `rungs`, nothing is appended. In a lane with the ladder live this is
  the normal case, and FR-020 is then a no-op.
- **Checking roles only.** For every other recipe, including each of
  FR-007's six author roles, no `_FALLBACK_` variable is read and
  `rungs` is composed byte-identically to today. An author role under
  `GSP_NO_FALLBACK=1` still has rung 0 alone and still parks under
  `GSP_ON_LIMIT=wait`; that is the decided behaviour for a writer and
  this requirement does not touch it (§0.6).

Each of the twelve variable names MUST appear in `gsp --help`'s `Env:`
block beside `GSP_NO_FALLBACK`, per ENS-GSP-GATES-001 §4.6's rule that
a variable the code reads is a variable the help documents, and the
block MUST state that the pair applies to checking roles only.

*Acceptance:* `tests/independence` drives `goose_run spec-review` with
`GSP_NO_FALLBACK=1` and the pair set, and asserts the resolved rung is
the last entry of `rungs`; with only `_PROVIDER` set, that no rung is
appended and the note names `_MODEL`; with the pair naming a rung
already present, that `rungs` is unchanged in length; and with
`goose_run impl` under the same environment, that `rungs` is rung 0
alone (§7 item 1 case 14).

**FR-021.** FR-020's rung MUST pass through §4.4 unchanged and carries
no exemption from any clause of it. Concretely, it is partitioned by
FR-009 on its family exactly as every other candidate is:

- family not in the author families — it joins the **independent**
  part, in last place, and serves only after every rung ahead of it
  was cooling, out of quota or failed;
- family in the author families, exact `provider/model` not in FR-004's
  `models` list — it joins FR-010's **tail**, and when it serves the
  provenance line reads `same-vendor fallback` (FR-014), which is the
  case §4.11 configures the profiles for;
- exact `provider/model` in that list — it is **identical**, and it is
  dropped outright with one `skip-independence` row (FR-012), never
  restored by any flag or pin (FR-016).

If the partition leaves nothing, FR-011's refusal applies unchanged:
non-zero exit, zero `goose run` calls, one `independence` incident,
nothing posted, the loop halting as on a reviewer failure. An operator
who names the branch's own author model as the fallback therefore gets
a refusal, not a self-review — which is the one outcome
OD-GSP-INDEP-001-003 forbids and the reason FR-020 appends a rung
rather than bypassing the filter.

*Acceptance:* §7 item 1 cases 12 and 13.

**FR-022.** `quota_lane_gate` (`bin/gsp:quota_lane_gate`) MUST include
FR-020's rung in the set it checks, under the same four clauses. That
function's own contract is "every rung THIS lane may hand `goose_run`,
not the recipe's pin alone" (`bin/gsp:ladder_for`), and from v1.0.5 the
fallback rung is one of those. Without this clause the amendment does
not reach the behaviour it exists to fix: the lane halts or parks at
`bin/gsp:ladder_for` before `goose_run` is ever called, so the rung
appended at `bin/gsp:timeout_for` is never consulted.

The consequence is the intended one and MUST be stated where the gate
is read: under `GSP_ON_LIMIT=wait`, a checking role parks only when the
pinned reviewer **and** its fallback rung are both spent or parked.
`GSP_ON_LIMIT=wait` therefore keeps its meaning and stops being the
thing that costs a night's budget to one spent vendor
(ENS-GSP-QUOTA-001 §2, quoted in OD-E00-1).

*Acceptance:* `tests/independence` seeds a circuit in which the pinned
Codex rung is parked and the fallback Claude rung is not, drives
`quota_lane_gate spec-review` with `GSP_NO_FALLBACK=1` and
`GSP_ON_LIMIT=wait`, and asserts it returns 0 without calling
`wait_for_provider`; with both rungs parked, that it parks exactly as
it does today.

**FR-023.** Each invocation in which FR-020's rung is the rung that
**served** MUST append exactly one row to `$CACHE/fallback.log`, in the
same six-column shape every other row uses, with `used-fallback-rung`
in the result column and `0` in the status column, written on the `ok`
arm immediately after the attempt row at `bin/gsp:_verdict_shape_block`.

"Served" is decided by **membership, not by index**: the resolved
`provider/model` of FR-020's rung MUST be retained in a variable beside
`INDEP_TAIL_KEYS` (`bin/gsp:max_turns_floor`) and compared against
`${prov:-$r0_p}/${mdl:-$r0_m}`, the rung the attempt row reports. The
reason is the one FR-010's own comment already gives for retaining keys
rather than an index: the DashScope rung-0 drop shifts the list by one
and the same-model collapse can remove entries from it, so a position
recorded at selection does not survive what runs next.

A separate row rather than a changed one, for two reasons §0.6 already
fixes: `fallback.log`'s existing rows keep their shapes exactly, and
column 4 of an attempt row is `classify_out`'s class, which this unit
does not own. `gsp ladder` tallies column 4 generically
(`bin/gsp:skeptic_on`), so the new word needs no change there, and the row is
best-effort exactly as FR-012's is — a ledger that cannot be written
changes no classification, return code or path.

What the row buys, and why it is not redundant with what exists: the
provenance line says `same-vendor fallback` for *any* tail rung, and a
`skip-independence` row counts rungs that were **dropped**. Neither
distinguishes the rung an operator named from a rung the ladder
happened to supply. `grep -c used-fallback-rung` counts exactly the
rounds the explicit fallback carried, which is the quantity the later
metrics unit's independence-mix metric needs. Rows for a fallback rung
that was attempted and failed are **not** required: the attempt row at
`:2341` already records that, and "served" is the countable event.

*Acceptance:* `tests/independence` asserts one `used-fallback-rung` row
after a round the fallback rung served, naming that rung; zero rows
after a round an independent ladder rung served; zero rows after a
round in which the fallback rung was dropped as identical, which
instead leaves the `skip-independence` row FR-012 requires.

### 4.11 The lane profiles and their guard

**FR-024.** Both env profiles under `skills/gsp-operator/references/`
MUST assign all six of FR-020's pairs — twelve assignments each, one per
line, in the one flat block, in the file's existing shape (each
variable exactly once, no stacked dated override, no inline function).

The rule, stated once and applied to both files: **the reviewer
fallback is the writers' own vendor and the other tier of it, at the
same context window.** This is OD-GSP-INDEP-001-002's "non-identical
rung of an author family" made concrete for a two-vendor lane, and
OD-GSP-INDEP-001-010 records it. The committed values are:

Every `_FALLBACK_PROVIDER` in both profiles is `claude-acp`; the
`_FALLBACK_MODEL` values are:

| Profile | Writer `_MODEL` pins | Every `_FALLBACK_MODEL` |
|---|---|---|
| `env-goose-config` | `claude-opus-5[1m]` | `claude-sonnet-5[1m]` |
| `env-storefront` | `claude-sonnet-5[1m]` | `claude-opus-5[1m]` |

Three choices in that table are deliberate and are recorded rather than
left to a reader:

1. **The writers' vendor, not a third one.** There is no third vendor
   (§2); `dashscope` is forced out in both profiles and `ollama` never
   serves a checking role. Claude is the only place the reviewer can
   go when Codex is spent, which is what makes this a `same-vendor
   fallback` round under FR-014 rather than an independent one. The
   cost is the one OD-E00-1 took knowingly: a sibling of the authoring
   model shares its blind spots. FR-014 says so on every round it
   applies to, and §6 counts them.
2. **The other tier, not the other window of the same tier.** The
   registry also holds `claude-acp/claude-sonnet-5`, which is
   non-identical to `claude-sonnet-5[1m]` and would therefore pass
   FR-009. It is rejected: it is the same weights with a smaller
   context window, so it is a reviewer with the writer's blind spots
   *and* less of the branch in view — strictly worse than the other
   tier at no saving this lane needs. Opus is the storefront's
   fallback even though that lane pins Sonnet for cost, because the
   fallback serves only when Codex is spent and a weaker gate is not
   the economy to make.
3. **Never the writers' own model.** Neither table row names a model
   that appears as a writer `_MODEL` pin in the same profile. If one
   ever did, FR-009 would call it identical, FR-012 would log a
   `skip-independence` row and FR-011 would refuse the round — the
   guard holds either way, but a profile that configures its own
   refusal is a profile that lies about its steady state, which is
   why FR-025 makes it a gate failure instead.

`GSP_NO_FALLBACK=1` and `GSP_ON_LIMIT=wait` MUST keep their current
values in `env-goose-config.md`, and `GSP_NO_FALLBACK=0` /
`GSP_ON_LIMIT=swap` theirs in `env-storefront.md`. The goose-config
lane stays pinned-only for its writers — no silent vendor swap for an
author role — and `wait` keeps its meaning, now bounded by FR-022: the
lane parks only when the pinned reviewer *and* its fallback are both
spent. Each profile's prose MUST read that back, and its "Reviewer
selection" rule 2 MUST name the variables that now implement it, so the
rule stops being one "a human follows" for the fallback half. Rule 3 —
never the writer's identical model — remains ENS-GSP-INDEP-001's to
enforce in code, and the prose MUST keep saying so.

Editing `env-storefront.md` is not a change in `agabuza/ensans-storefront`
and does not touch H-06: the file is a reference under `skills/` in
*this* repository, describing that lane's environment. Nothing in the
storefront repository is read, written or required to change (§5).

*Acceptance:* `tests/skill` asserts the twelve assignments per profile and
the values above (FR-025); `tests/independence` asserts that loading
either profile's block and driving `goose_run spec-review` for a branch
whose recorded author is that profile's writer pin yields the
profile's fallback rung in FR-010's tail, with the provenance line
reading `same-vendor fallback`.

**FR-025.** `tests/skill`'s FR-005 drift guard MUST be amended in three
places, so that FR-024 is held in place by the gate rather than by
prose:

- its required-variable list (`tests/skill`) gains the twelve
  names, for both profiles, so a profile that drops a pair fails;
- `profile_vendors`' `WRITERS` and `CHECKERS` tuples MUST explicitly
  exclude any key containing `_FALLBACK`, with a comment saying why: a
  fallback pair shares the writers' vendor **by design**, which is the
  one case that check's "a writer and a checker share a vendor" fault
  must not fire on. Today the exclusion is accidental — its regex
  captures `REVIEW_FALLBACK` as a role name that matches neither tuple
  — and an accidental exemption is one a later edit removes without
  noticing;
- one new assertion: within a profile, no `_FALLBACK_MODEL` value may
  equal any writer `_MODEL` value in that same profile. This is
  FR-024's point 3 as data, and it is the clause that would have caught
  the drift this amendment exists to close had it existed sooner.

The guard MUST keep every clause it has today, including the one that
rejects a profile assigning a `GSP_*` variable that no code reads
(`tests/skill`). FR-020's role table puts all twelve names
literally in `bin/gsp`, so that clause passes on the names themselves
rather than on a prefix the code builds at run time — which is the
reason the table is literal and not constructed from the role name the
way `role_override` constructs its own (`bin/gsp:role_override`).

*Acceptance:* `bash tests/skill` is green against both committed
profiles; a fixture profile with one `_FALLBACK_MODEL` moved onto the
writer's pinned model fails, naming the variable and the profile; a
fixture profile with one pair deleted fails, naming the missing
variable; and the existing writer/checker overlap fixture
(`tests/skill`) still fails for its own reason, unchanged.

## 5. Non-goals

- Changing `ladder_for` or `reviewer_pair`: no rung is added, removed
  or reordered in either (§0.1).
- A third vendor. The ladders would be easier to keep independent with
  DashScope live, and that is a configuration and billing matter, not a
  specification one.
- Context isolation. The reviewer already runs in a separate clone on a
  detached HEAD with pushes disabled; this unit adds nothing there, and
  explicitly does not adopt EGM's fresh-context approach as a
  substitute for the family check (§0.7).
- Sweeping or bounding the author ledger (OD-GSP-INDEP-001-006).
- Making `unverified` a halt (OD-GSP-INDEP-001-007).
- Moving the balanced-pair increment behind the filter (FR-019).
- Inferring a family from a model name by pattern at runtime: FR-001's
  field is explicit, and an unregistered model fails closed.
- Any `gsp usage` or cost behaviour from the new registry field.
- Backfilling the ledger from history. The trailer inference of FR-005
  is the only retrospective source, and it is deliberately partial.
- Wrapping `gsp state write`'s rows, or touching H-01's text. H-01's
  carve-out for files carrying the generator header already settles
  what this unit tripped over (OD-GSP-INDEP-001-008, §7 item 4); the
  constitution's text (ENS-GSP-CORPUS-001 FR-002) and the generator
  (FR-007) stay that document's, and this unit changes neither.
- Any change in `agabuza/ensans-storefront` (H-06). FR-024 edits
  `env-storefront.md`, a reference file in *this* repository that
  describes that lane; the storefront repository itself is not read,
  written or required to change.
- Changing what `GSP_NO_FALLBACK` or `GSP_ON_LIMIT` mean. FR-020 adds
  a rung those variables do not reach; it does not redefine either,
  and both keep their committed values in both profiles (FR-024).
- Giving the author roles a fallback rung. FR-020 is bounded to the
  checking roles, and a writer that swaps vendor silently stays the
  defect `docs/REFERENCE.md:#why-this-way-round-revised-2026-08-28` records (§0.6).
- A second fallback rung, or a fallback ladder. FR-020 appends exactly
  one rung per checking role; an operator who wants more sets
  `GSP_NO_FALLBACK=0` and gets the ladder, which is what that variable
  is for.
- The independence-mix metric itself. FR-023 makes the explicit
  fallback countable; counting it, and any telemetry key or CI job
  that reports it, belongs to the later metrics unit.
- Implementing `skeptic`'s entries in `bin/gsp`. FR-008 and FR-020
  name it normatively in v1.0.8; `INDEP_CHECKING_ROLES` and
  `indep_fallback_vars` are edited by ENS-GSP-SKEPTIC-001's own
  implementing PR (FR-031 item 1, OD-GSP-SKEPTIC-001-016), not by
  this document's.

## 6. Success metric

Three counted figures, all measurable from one week of real rounds
after the implementing PR merges, and all reported rather than
estimated:

| Metric | Before | Target |
|---|---|---|
| Reviewer family is an author family | unmeasurable | 0 |
| Posted rounds with a provenance line | 0 | every one |
| Checking rounds parked on a spent vendor | the whole lane | 0 |

The first is *unmeasurable before*, not zero: that is the finding. With
no per-branch author record (§2) the question cannot be asked of the
existing logs at all, which is why the problem statement's own evidence
for the collapse is a near miss reconstructed by hand
(`docs/REFERENCE.md:#why-this-way-round-revised-2026-08-28`) rather than a count. After this unit the question
is a `grep` over `fallback.log` for `skip-independence` and over posted
bodies for `independence: `.

The third is new in v1.0.5 and is the one §0.5 item 7 asks for. Its
"before" is not a number either: with `GSP_NO_FALLBACK=1` and
`GSP_ON_LIMIT=wait` committed, *every* checking round in this lane
parks when Codex is spent, and the only rounds that did not were the
ones a night env outside the repository rescued (§2). Its target is
0 — not "fewer", because after FR-020 and FR-022 a park requires both
the pinned reviewer and its named fallback to be spent at once, which
on two live subscriptions is the vendor-outage case and not the
quota-window case.

Two further figures are reported and not targeted: the share of rounds
reading `unverified` — high at first, every human PR is one, and its
trend is the data OD-GSP-INDEP-001-007 needs — and the share of
checking rounds the explicit fallback rung carried, which FR-023 makes
countable and the later metrics unit's independence-mix metric
consumes. A rising share of the second is not a regression; it is the
price of the first being 0, made visible instead of assumed.

Commands, stated so the figures are reproducible:
`grep -c skip-independence $GSP_CACHE/fallback.log`,
`gh pr view <n> --json reviews -q '.reviews[].body' | grep -c
'independence: '`, `grep -c used-fallback-rung
$GSP_CACHE/fallback.log`, and, for the park count,
`grep -c wait_for_provider` over the lane's run log.

## 7. Acceptance

This specification is satisfied when:

1. Every requirement in §4 has a case in a new `tests/independence`,
   sourced by `tests/run` the way `ladder` and `quota` are, running
   offline: a `goose` shim on `PATH`, a throw-away `$GSP_CACHE`, a
   fixture git repository for FR-005, no network and no model call.
   The suite reaches `goose_run` through the library split
   `tests/ladder` already uses (`awk '/^cmd=\$\{1:-\}/{exit}'`), so no
   command arm runs. The named cases are:
   1. **Cross-vendor over author-family.** Author families
      `{openai}` recorded for the branch; `spec-review`'s rungs are
      Terra, Sonnet, DeepSeek-pro; the shim is asked for
      `claude-acp/claude-sonnet-5[1m]`, and Terra is never invoked.
   2. **Caller pin of the author family is dropped.** The same branch,
      `--provider chatgpt_codex --model gpt-5.6-terra` passed
      explicitly; the pin is filtered, an independent rung serves, and
      one `skip-independence` row names the pin.
   3. **Same-vendor fallback.** Author families `{anthropic}`;
      every Codex rung cooling in a seeded circuit; the served rung is
      a *different* Claude model than the recorded one, the provenance
      line reads `same-vendor fallback`, and the ladder's
      `skip-cooldown` rows are unchanged in shape.
   4. **Only the identical model left.** Author family `{anthropic}`
      with `claude-acp/claude-sonnet-5[1m]` recorded, and that the
      only rung (`GSP_NO_FALLBACK=1`): non-zero exit, **zero** `goose`
      shim invocations, one `independence` incident, no findings file,
      nothing posted.
   5. **`GSP_FORCE=1` and `GSP_NO_FALLBACK=1` do not restore it**
      (FR-016): the same refusal, twice.
   6. **No record, no trailer.** `families` reads `unknown`, every rung
      is eligible, the round runs, and the provenance line reads
      `unverified`.
   7. **Trailer-only inference.** A fixture repository whose
      `origin/dev..head` carries one `Co-Authored-By: Claude …`
      trailer and no ledger row yields `anthropic`; a fixture OpenAI
      trailer yields `openai`; an unrecognised trailer yields
      `unknown`.
   8. **Unregistered model.** A rung absent from the registry has its
      own `provider/model` as its family: it is eligible against any
      registered author family, and refused against itself.
   9. **A non-checking role is untouched** (FR-008): `impl`'s rung
      order is byte-identical with and without a recorded author, and
      no ledger or registry read occurs.
   10. **Every registry entry has a `family`** (FR-001), and the lint
       accepts eight fields and rejects a missing or empty one
       (FR-002).
   11. **Every arm that runs a checking or author role names the
       branch** (FR-013): a static read of `bin/gsp` asserts that each
       of the twelve arms in FR-013's two tables sets
       `GSP_REVIEW_BRANCH` on the invocation rather than once at arm
       scope, that `feature`'s two author calls carry `spec/$slug` and
       `$br` respectively, and that `specnew`'s own `spec-verify` call
       carries `$br`. Paired with case 1 of §4.3's acceptance, this is
       what makes FR-007 reachable: a recorded author round requires
       both the clause and the variable.
   12. **Codex parked, the named fallback serves** (FR-020, FR-021,
       FR-022, FR-023, FR-014). The committed goose-config profile's
       values: `GSP_NO_FALLBACK=1`, `GSP_ON_LIMIT=wait`, the
       `spec-review` pin on `chatgpt_codex/gpt-5.6-terra` and
       `GSP_SPEC_REVIEW_FALLBACK_PROVIDER=claude-acp` /
       `_MODEL=claude-sonnet-5[1m]`. Author families `{anthropic}`
       with `claude-acp/claude-opus-5[1m]` recorded for the branch,
       and the Codex rung parked in a seeded circuit. Assert: `rungs`
       is two entries, the fallback last; `quota_lane_gate` returns
       without calling `wait_for_provider`; the shim is asked for
       `claude-acp/claude-sonnet-5[1m]` and for nothing else; the
       provenance line reads `independence: same-vendor fallback`; and
       `fallback.log` carries one `used-fallback-rung` row naming that
       rung. With the Codex rung *not* parked, the same environment
       serves Terra, the provenance line reads `verified`, and there
       is no `used-fallback-rung` row.
   13. **The author's own model as the fallback is refused** (FR-021,
       FR-011, FR-016). The same branch and the same recorded author,
       with `GSP_SPEC_REVIEW_FALLBACK_MODEL=claude-opus-5[1m]` — the
       exact model that wrote it — and the Codex rung parked:
       non-zero exit, **zero** `goose` shim invocations, one
       `independence` incident, one `skip-independence` row naming the
       fallback rung, no `used-fallback-rung` row, no findings file,
       nothing posted. Repeated with `GSP_FORCE=1` and with
       `GSP_NO_FALLBACK=1` set alongside: the same refusal each time.
   14. **An author role under `GSP_NO_FALLBACK=1` still parks**
       (FR-020's fourth clause, §0.6). With every `_FALLBACK_` pair of
       case 12 exported and `GSP_NO_FALLBACK=1`, driving `goose_run
       impl` leaves `rungs` as rung 0 alone — byte-identical to the
       same drive with no `_FALLBACK_` variable set — and no
       `_FALLBACK_` variable is read on that path. With
       `GSP_ON_LIMIT=wait` and that one rung spent,
       `quota_lane_gate impl` parks exactly as it does today. The
       same assertion for `pr-fix`, `spec-draft`, `spec-write` and
       `spec-author`.
2. `bash tests/run` exits 0, run from a **fresh checkout** of the head
   commit — not from the worktree — because `core.fileMode` is `false`
   here and `tests/independence` is a new file whose mode the gate
   checks (gotcha 1 of §4.8's file).
3. Every recipe under `recipes/` still parses as YAML. None is touched,
   so no `version:` is bumped (H-03).
4. H-01's 80-column rule holds here, and this document claims no
   exemption of its own. Every line this unit writes by hand is inside
   80 columns — the specification, the twelve records, `bin/gsp`,
   `libexec/gsp-authors`, `tests/independence`, `README.md`,
   `libexec/models.json`, `install-manifest.txt`, `sync-goose-config` —
   and the implementing PR shows that measurement (§4.9).

   The generated `specs/state/*.md` rows are the only lines past 80
   columns, and H-01 exempts them in its own text: a file carrying the
   `gsp state write` generator header ("generated by gsp state write at
   <sha>; do not edit") is outside the 80-column clause, while every
   hand-written line stays within it (`specs/constitution.md:#rules`,
   owner 2026-11-10). The exemption is constitutional, so P-01 is
   satisfied — it is H-01 carving itself, not a specification claiming
   a licence it cannot grant. ENS-GSP-CORPUS-001 §7 item 4 —
   "`specs/state/*.md` is generated (FR-007) and exempt" — is not what
   this item rests on, and does not need to be.

   The condition the carve-out answers is still the one this unit
   tripped over, and is unchanged. `tests/corpus` asserts that
   both committed state files carry the generator header stamped with
   the *current* corpus sha, so `bash tests/run` — H-01's own gate,
   item 2 above — fails until `gsp state write` has rewritten them
   after any specification edit, and that generator emits rows of 129
   to 184 columns. The rows this unit's registration adds at
   `specs/state/decisions.md` and `specs/state/decisions.md` are exempt on the same
   terms as the 42 such rows already committed.

   This item is therefore **satisfied by building**, and its evidence
   is the §4.9 measurement: `awk 'length>80'` over the implementing
   PR's diff reports lines inside `specs/state/*.md` and nowhere else.
   Neither this specification PR nor its implementing PR stands in
   breach of H-01, and neither declares one
   (OD-GSP-INDEP-001-008, accepted).
5. No file's execute mode changes; `tests/independence` is added 644,
   like every other suite `tests/run` sources.
6. `libexec/gsp-authors` is added with mode 755, the one new executable
   this unit adds, and `install-manifest.txt` and
   `sync-goose-config` carry it exactly as they carry
   `libexec/gsp-quota` (ENS-GSP-INSTALL-001 FR-001).
7. `python3 libexec/gsp-spec-index --root . check` reports `ok` with 0
   warnings, and resolves `ENS-GSP-INDEP-001` to this file and each of
   this unit's twelve decision ids to a record.
8. The PR carries no secret, key or token; `.gitignore` is unchanged or
   only extended (H-04).
9. This specification PR and its implementing PR are never self-merged
   (H-05, M-01).
10. The implementing PR's body carries every row of §4.9.
