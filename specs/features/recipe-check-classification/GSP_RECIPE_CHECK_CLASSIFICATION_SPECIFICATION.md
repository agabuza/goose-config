# GSP Recipe Check Classification — Deterministic Code vs Model

**Specification ID:** ENS-GSP-CHECK-001
**Status:** `Proposed` — drafting is complete; building the implementing PR
MUST NOT begin until `ENS-GSP-CHECK-001-ADOPT` is accepted by the owner, and
merging it is the owner's act alone (constitution H-05, ENS-WORKFLOW-001 §5).
**Version:** 1.0.0
**Map:** Deterministic code for countable recipe checks; models only for
judgement (#37).
**History:** see specs/changes/, newest v1.0.0
**Owners:** agabuza
**Governing and related specifications:** ENS-SDS-001; ENS-WORKFLOW-001;
ENS-GSP-CORPUS-001; ENS-GSP-VERD-001; ENS-GSP-TELE-001

## 0. Document control and precedence

### 0.1 Normative language

MUST, MUST NOT, SHOULD and MAY have the meanings assigned by ENS-SDS-001.
Each requirement in §4 is addressed in full as
`ENS-GSP-CHECK-001-FR-nnn` and abbreviated `FR-nnn` inside this document.

### 0.2 Scope of authority

This document owns one boundary: for the nine local-tier recipes named in
§1, which work is performed by tested Python under `libexec/` and which
work remains a model classification. It owns the result contract that model
classification crosses, and it owns the disposition of the three
`delegate`-instruction blocks named in the problem statement.

It owns nothing in ENS-WORKFLOW-001. `ready` and `wfcheck` evaluate text
against §3.3 and §3.2 of that document; this unit changes neither those
obligations, nor what passing one means, nor when a unit may be reported
ready. Per constitution H-06 the storefront workflow is out of scope here:
this unit hardens how `gsp` runs that workflow, it does not redefine it.

It does not choose providers or models. The local tier stays
`ollama/granite-agent` where a model is retained; what changes is what that
model is asked to decide.

### 0.3 Relationship to related specifications

- **ENS-GSP-VERD-001 overlaps this unit on `recipes/ready.yaml` and must be
  read with it.** That document's FR-008 already requires `ready.yaml` to
  gain `response.json_schema` and a rewritten prompt, "preserving the
  R1/R2/R3 conditions and their PASS/FAIL/UNCLEAR grading at lines 37-60
  unchanged". This unit moves the *authority* for R1 and R2 out of the model
  while leaving the three conditions, their names and their grading
  vocabulary exactly where VERD-001 puts them. The reconciliation is
  recorded as `OD-GSP-CHECK-001-003` and specified in §4.3; nothing here
  edits VERD-001's document.
- **ENS-GSP-VERD-001 also owns the `response.json_schema` mechanism** and
  the `goose_run` capture changes that read it back (its FR-009, FR-010).
  This unit reuses that mechanism for the local-tier recipes rather than
  defining a second one, and defers to VERD-001 for the review roles
  (`pr-review`, `spec-review`, `spec-verify`) which are not in scope here.
- **ENS-GSP-TELE-001** owns `gsp usage` and `libexec/models.json`. §2's
  measurements are read out of that implementation; this unit changes
  neither.
- **ENS-GSP-CORPUS-001** owns this corpus's layout. This document sits at
  `specs/features/recipe-check-classification/` to satisfy its FR-001, and
  its decisions sit in that directory's `decisions/`, not in a README
  register — that register was deleted by CORPUS-001 FR-006.
- **Constitution H-02** already requires that new parsing and comparison
  logic be Python under `libexec/` with a test under `tests/`
  (`specs/constitution.md:#rules`). This unit applies that existing rule to
  a set of checks; it does not create a new one.

### 0.4 Adoption gate

**Owner:** agabuza. Implementation is blocked until the owner accepts or
rejects `ENS-GSP-CHECK-001-ADOPT`
(`decisions/ENS-GSP-CHECK-001-ADOPT.md`). The gate carries four calls:

1. the §1 deterministic/model split, recipe by recipe;
2. the §4.6 result contract and its fail-closed rule;
3. the §4.7 disposition of the three `delegate` blocks — remove from two,
   keep in the third (`OD-GSP-CHECK-001-002`); and
4. the §0.3 reconciliation with ENS-GSP-VERD-001 FR-008
   (`OD-GSP-CHECK-001-003`).

The constraints the problem statement states outright — this repository
only under H-06, deterministic work as tested Python under `libexec/`, the
countable parts of `ready` and `wfcheck` as a floor rather than a ceiling,
and no change to the storefront workflow — are recorded as accepted owner
constraints in `OD-GSP-CHECK-001-001` (proposed for the owner's
acceptance), rather than re-opened as questions.

### 0.5 Open questions, not raised to an owner decision

- **The same `delegate` bullet lives in four recipes this unit does not
  touch**: `spec-write.yaml:136`, `spec-author.yaml:177`,
  `spec-verify.yaml:90` and `:103`, and `spec-review.yaml:81`. The problem
  statement names three recipes and this unit follows it (§3.2). Two of the
  untouched four are the heaviest measured users of `delegate` (§2.7), so
  this is a deliberate deferral, not an oversight. Recorded as
  `OD-GSP-CHECK-001-004`.
- **Whether `retro` leaves the model entirely** is the largest single
  saving available and is out of scope here. `retro` is 292 of the 373
  local calls in the measured week (§2.2) and its input is already a
  deterministic table that `bin/gsp:wait_for_provider` states has "no model
  involved, so the numbers are facts". The model adds prose to facts.
  Recorded as `OD-GSP-CHECK-001-005`.
- **Whether `granite-agent`'s deployed `num_ctx` should rise** toward the
  131,072 its weights were trained for, instead of only shrinking the
  payloads sent to it (§2.3). This is a host configuration question, not a
  recipe question. Recorded as `OD-GSP-CHECK-001-006`.
- **The exact numeral each touched recipe's `version:` bumps to** is the
  implementing PR's to choose per constitution H-03; this document requires
  only that each strictly increases.

## 1. Executive decision

The split is drawn on one line: **a model may classify, it may not count.**
Issue #37's "Done when" states the same rule as its acceptance test — "No
Granite output is used as a count anywhere in gsp" — and §2.4 records the
measured miscount that motivates it.

Deterministic Python therefore takes every property observable from the
supplied text without opinion: a count, a required field's presence, an
exact quoted line, a set comparison. A model is retained only for the
residual question that is genuinely a judgement, and its answer crosses a
validated JSON boundary before anything reads it.

- `ready`: **code** — R1 verdict parse and `ISSUES: n`; R2 gate and failing-set
  comparison in full; R3 presence of an outstanding statement; **model** — R3
  only: whether the change has a surface that could not be checked locally and
  went unnamed.
- `wfcheck`: **code** — C1, C2 and C6 in full; C3's exact-quote comparison;
  presence of the named route (C4) and clause (C5); **model** — Whether C3, C4
  and C5 apply at all; whether C7's statement is sufficient.
- `route`: **code** — Input and result validation only; **model** — Entry-point
  selection from scope, status, gate and register text.
- `crosscheck`: **code** — Input and result validation only; **model** — Claim
  extraction and `MATCH`/`MISMATCH`/`MISSING`.
- `specscan`: **code** — Input and result validation only; the "Count" line;
  **model** — Normative-obligation extraction and applicability.
- `testdigest`: **code** — Input and result validation only; the new-failure set
  is already computed by `bin/gsp` and is authoritative; **model** —
  Failure-kind classification and explanation.
- `intake`: **code** — Input and result validation only; **model** — Ask /
  decision / asserted-fact / gap assignment.
- `prbody`: **code** — Input and result validation only; **model** — Faithful
  composition of supplied facts.
- `retro` (opt-in): **code** — The report it reads is already deterministic;
  result validation only; **model** — Bounded prose summary. Not a gate (§3.2).

Of the three `delegate`-instruction blocks: **removed** from
`recipes/impl.yaml` and `recipes/pr-fix.yaml`, which made zero delegate
calls in the measured week; **kept** in `recipes/pr-review.yaml`, which made
14 of the 45 (§2.7). The issue's own criterion is "drop the `delegate`
instructions from recipes where the use rate is ~0", and that is what this
applies. Removing the block is a prompt-text change in this repository; it
removes no capability from Goose and touches no storefront behaviour.

## 2. Evidence

Measured on this checkout at `3854880`, 2026-10-09, against the installed
`gsp` and `goose` 1.47.0. Every figure below is reproducible by the command
named beside it.

### 2.1 What routes to the local tier today

All eight recipes the problem statement names declare
`goose_provider: ollama` with `goose_model: granite-agent`, tool-free
(`extensions: []`) and `temperature: 0.0`: `ready.yaml:4-8`,
`wfcheck.yaml:4-8`, `route.yaml:4-8`, `crosscheck.yaml:4-8`,
`specscan.yaml:4-8`, `testdigest.yaml:4-8`, `intake.yaml:4-6`,
`prbody.yaml:4-8`. `retro.yaml:7-11` declares the same model with the
`developer` extension and `max_turns: 4`.

`retro` is opt-in exactly as the problem statement says: `gsp_exit_retro`
returns early unless `GSP_RETRO=1` (`bin/gsp`), whose comment
records why — "This fired 113 times a week and wrote nothing anyone read".

**Correction to the problem statement.** Thirteen recipes route to
`granite-agent`, not eight. Beyond the eight named and `retro`, the same
model is declared by `comms.yaml:6`, `ghwork.yaml:6`, `repl.yaml:6` and
`validate.yaml:6`. Those four are not pass/fail gates and the problem
statement does not name them; they stay out of scope (§3.2), but the count
of what runs on the 8B model is larger than the issue states.

### 2.2 Where the local tier's calls actually go

`gsp usage 7` reports 373 `ollama/granite-agent` calls in the seven days to
2026-10-09, 5% of 7,680 total calls. Attributing each ledger row to its
recipe title gives:

| Recipe title | granite calls, 7d | Share |
|---|---|---|
| Token Retrospective (`retro`, opt-in) | 292 | 78.3% |
| Workflow Compliance Check (`wfcheck`) | 19 | 5.1% |
| Ready-to-Report Check (`ready`) | 14 | 3.8% |
| Spec Writer (delegate subagents) | 8 | 2.1% |
| Delegated Task (delegate subagents) | 7 | 1.9% |
| Test Failure Digest (`testdigest`) | 6 | 1.6% |
| Provider Liveness Probe | 6 | 1.6% |
| Spec Obligation Scanner (`specscan`) | 5 | 1.3% |
| PR Body Composer (`prbody`) | 5 | 1.3% |
| Workflow Entry Router (`route`) | 3 | 0.8% |
| schema probes (three recipes) | 6 | 1.6% |
| Cross-Check (`crosscheck`) | 1 | 0.3% |
| Narrative Intake (`intake`) | 1 | 0.3% |
| **total** | **373** | |

**This reorders the problem.** The eight recipes the issue names account
for 54 calls, 14.5% of local traffic. The opt-in `retro` it mentions only
in parentheses accounts for 292, 78.3%. The issue's framing — that the
eight checks are what sits on the 8B model — is true but is not where the
volume is. Two consequences, both deliberate:

1. This unit is justified by **correctness**, not by call volume. `ready`
   and `wfcheck` are 33 calls a week, and they are pass/fail gates; a wrong
   verdict on either costs a round or ships a defect. Cost is not the case
   for changing them, and this document does not claim a token saving for
   them.
2. The volume case belongs to `retro`, which this unit does not touch
   (§0.5, `OD-GSP-CHECK-001-005`).

### 2.3 The model's deployed shape

`ollama show granite-agent` reports 8.8B parameters, a trained context
length of 131,072, and a runtime `num_ctx` of 16,384. So the problem
statement's "8B" and "16K context" are both right about what is deployed,
with one correction: **16K is a host setting, not the model's ceiling.**
`bin/gsp` records the consequence this repository already lives with —
`rtk` filtering is "the difference between the diff fitting in granite's
16K context and being silently truncated". `libexec/models.json`
carries the model as tier `LOCAL` at zero cost; it records no context
window, so no code reads one.

### 2.4 The measured counting failure

Issue #37 records the validation that motivates the whole split: on 51
specloop logs Granite "got terminal state right on 46/51 ... but round
counts wrong (agabuza/ensans-storefront#200: reported 10, actual 3)". That
is the shape of the risk precisely — the classification was reliable, the
count was not, and the count was off by a factor of three. It is
`UNCHECKABLE` from this checkout (the 51 logs are not tracked) and is
carried as the requester's reported evidence, not as a reproduced figure.

### 2.5 `ready`: R2's arithmetic is already deterministic

The decisive piece of evidence for `ready`. Before the model is invoked,
`bin/gsp:pr_body_file` already computes R2's answer in shell:

- it counts the baseline (`wc -l < "$CACHE/baseline.txt"`) and the labelled
  run, and
- it computes the regression *set* with `comm -13`, not merely a count, and
- where no baseline is cached it says so in those words — "NO BASELINE
  CACHED - no set comparison exists."

That string is then handed to the model as the `gates` parameter, and
`ready.yaml:46-52` asks the model to decide whether "the failing SET
compared against the baseline, not merely the count" is stated honestly.
The model is therefore being asked to re-read arithmetic the shell has
already done, and `ready.yaml:50-52` names the exact failure this is meant
to catch: "A count that matches the baseline while the SET differs is a
FAIL, and it is the specific failure this check exists to catch." A set
comparison is the one thing an 8B model measurably cannot be trusted with
(§2.4), and here it is not even necessary.

R1 is countable on the same footing. The verdict line's grammar is already
machine-readable and already parsed by deterministic code:
`bin/gsp:quota_lane_admit` matches `^`?(ISSUES: [0-9]+|READY)[^`]* - DECIDE`?`
inside
`is_decide()`. `ready.yaml:39-45` makes the rule arithmetic — "`ISSUES: n`
for any n above zero is a FAIL" — and makes absence `UNCLEAR` rather than a
pass, because "reviewer SILENCE is never approval (FR-004)".

R3 is not countable. `ready.yaml:53-58` asks whether the change "plainly
has a surface nobody could check from a laptop" when nothing is named as
outstanding. Whether a surface exists is a judgement about the change;
whether a statement is present is not. The two separate cleanly.

### 2.6 `wfcheck`: which of the seven criteria are structural

`wfcheck.yaml:20-45` lists C1–C7 and `wfcheck.yaml:38-40` already marks C3,
C4 and C5 as the conditional ones. Against that text:

- **C1** (names the specification and its version) and **C2** (states the
  §0.4 adoption-gate status, or that there is none) are presence checks on
  a body. `libexec/gsp-spec-index` already carries the specification-id
  pattern, and `libexec/gsp-spec-index` the requirement-reference pattern.
- **C6** (gate results, commands run, and the test delta "including a
  comparison against the expected baseline") is the same set comparison as
  `ready`'s R2, and is deterministic for the same reason.
- **C3** requires that a body relying on a `Status:` line "QUOTES THE EXACT
  WORDS of that line". Whether the body relies on it is a judgement; once
  it does, comparing the quoted words against the document's actual
  `Status:` line is a string comparison, and `gsp spec` can fetch that
  line. A model paraphrase-detector is strictly worse than `==` here.
- **C4** and **C5** likewise split: the precondition is a judgement, the
  presence of a named register item or a named clause is not.
- **C7** (verification that could not be performed locally is named as
  outstanding) splits as `ready`'s R3 does: presence is structural,
  sufficiency is not.

`wfcheck` is also the one recipe where the deterministic part can be
checked against something other than the body: `bin/gsp:goose_run` fetches
the body from GitHub and passes nothing else, so today every C1–C7 verdict
rests on the body's own self-report.

### 2.7 The three `delegate` blocks: size, and measured use

The three blocks are textually identical four-line bullets of 300 bytes
each (~75 prompt tokens), inside each recipe's "TOOLS AND COST" section:
`recipes/impl.yaml:instructions`, `recipes/pr-fix.yaml:instructions`,
`recipes/pr-review.yaml:response`.

**Correction to the problem statement.** The claim that these three "cost
prompt tokens for almost no use" holds for two of them and fails for the
third. Attributing every `delegate` tool call in the measured week to its
recipe gives 45 calls in total:

| Recipe | `delegate` calls, 7d |
|---|---|
| Spec Reviewer (`spec-review`, not in scope) | 17 |
| **PR Reviewer (`pr-review`)** | **14** |
| Spec Writer (`spec-write`, not in scope) | 14 |
| **Implementer (`impl`)** | **0** |
| **PR Fixer (`pr-fix`)** | **0** |

`impl` and `pr-fix` carried the instruction through 1,504 and 894 turns
respectively and never once used it. `pr-review` is the second-heaviest
user of `delegate` in the repository. Removing the block from `pr-review`
would delete the instruction from the one recipe of the three that answers
it — which is why FR-012 keeps it.

Two further facts bound the decision:

- **The saving is negligible, and this document does not claim otherwise.**
  The blocks sit in the recipe instructions, which `gsp usage 7` shows are
  served from cache on 97% of `impl` turns and 93% of `pr-fix` turns. At 75
  tokens across 30 `impl` and 45 `pr-fix` sessions, full-rate cost is on
  the order of 6,000 prompt tokens a week against a measured weekly total
  of 1.0 billion. The honest reason to remove an instruction nothing
  follows is that it is not true of the role, not that it is expensive.
- **The block is load-bearing where `delegate` is used.** It pins
  provider, model, `max_turns` and extensions at the call site, and
  `GSP_CONTEXT_AND_TOKEN_EFFICIENCY.md:#2-delegation-pinned-at-the-call-site`
  records why that pinning is
  not redundant with `config.yaml:GOOSE_SUBAGENT_PROVIDER`'s `GOOSE_SUBAGENT_*`
  defaults:
  "Goose issue 9644 documents versions where the orchestrator supplies its
  own provider/model and silently bypasses those defaults." In those
  versions an unpinned `delegate` call from a frontier-model reviewer runs
  the subagent on the frontier model. Removing the pin from a recipe that
  does delegate converts a 0-cost local call into a paid one — the exact
  outcome the issue is trying to avoid.

### 2.8 Collision check

Searched: every file under `specs/`, for each recipe name in scope, for
`delegate`, for `json_schema`, and for `libexec`. Three documents mention a
recipe in scope. One is a real collision:

- **ENS-GSP-VERD-001 FR-008 claims `recipes/ready.yaml`** and requires its
  R1/R2/R3 grading preserved "unchanged" while adding
  `response.json_schema`. This unit changes who decides R1 and R2.
  Reconciled in §0.3 and FR-004; recorded as `OD-GSP-CHECK-001-003`.
- **ENS-GSP-VERD-001 §5** explicitly excludes `retro` from its shared
  verdict enum because "it produces a token-efficiency summary, never a
  READY/NOT READY review verdict". Consistent with §1's treatment of
  `retro` as not a gate.
- `ENS-GSP-PROV-001` and `ENS-GSP-AMEND-001` mention `prbody` and
  `crosscheck` in passing without claiming their implementation. No
  conflict.

No storefront specification is amended, quoted as changed, or relied on for
anything but the meaning of §3.2 and §3.3, which this unit leaves intact.

## 3. Scope and non-goals

### 3.1 In scope

- one new tested Python module under `libexec/`, plus its tests under
  `tests/`, implementing the deterministic column of §1;
- the result contract in §4.6 and the fail-closed rule that goes with it;
- wiring `ready` and `wfcheck` to compute their structural verdicts before
  any model call;
- adding `response.json_schema` to the recipes that keep a model, reusing
  ENS-GSP-VERD-001's mechanism; and
- removing the `delegate` block from `impl.yaml` and `pr-fix.yaml`.

### 3.2 Non-goals

- **Any change to ENS-WORKFLOW-001, its §3.2 or §3.3 obligations, what
  passes them, or the storefront repository.** H-06. The problem statement
  says "no change to the storefront workflow itself" and this unit makes
  none.
- No change to `comms`, `ghwork`, `repl` or `validate`, which route to the
  same model but are not named and are not gates (§2.1).
- No change to `retro`'s model boundary (§0.5).
- No removal of the `delegate` block from `spec-write`, `spec-author`,
  `spec-verify` or `spec-review` (§0.5).
- No change to provider selection, the fallback ladder, `classify_out`, the
  circuit breaker, or `num_ctx` on the host (§0.5).
- No new automated gating. `ready` stays report-only: its closing line
  "Merging is the user's call (section 5)" survives verbatim, and nothing
  in this unit merges, auto-merges or enables either.
- No claimed token saving for `ready` and `wfcheck`, and no target call
  reduction (§2.2).
- No change to ENS-GSP-VERD-001's or ENS-GSP-TELE-001's documents.

## 4. Requirements

### 4.1 The deterministic module

| ID | Requirement |
|---|---|
| **FR-001** | One tested Python module under `libexec/`; no network or model. |
| **FR-002** | It never grants a pass for absent evidence. |
| **FR-003** | Its verdict vocabulary is the recipes' existing one. |

**FR-001.** The deterministic work lands as Python under `libexec/`, named
by the implementing PR, with tests under `tests/` sourced by `tests/run`
(constitution H-01, H-02). It MUST run with no Ollama process, no network
and no GitHub access, taking its inputs as strings and files. A test MUST
demonstrate that.

**FR-002.** A deterministic check MUST decide only a property observable in
its input: a count, the presence of a required statement, an exact string
comparison, or a set comparison. Where a required value is absent,
malformed or ambiguous, the result MUST be the recipe's existing
non-passing value — `UNCLEAR` where the recipe grades `UNCLEAR`, otherwise
`FAIL` — and MUST NOT be a pass. No code path may convert an absent
required statement into `PASS`.

**FR-003.** Results MUST use each recipe's existing vocabulary and
identifiers: `PASS`/`FAIL`/`UNCLEAR` with ids `R1`–`R3` for `ready` and
`C1`–`C7` for `wfcheck`. This unit introduces no new verdict word.

### 4.2 No model output is read as a count

| ID | Requirement |
|---|---|
| **FR-004** | No model output is used as a count or a set comparison. |

**FR-004.** No number a model emitted may be read by `gsp` as a count, a
length, a round number, or a set difference. Where a count or set
comparison decides a verdict, deterministic code computes it and the
model's role is at most to report it. This is issue #37's "Done when" and
it is this document's primary acceptance test (§7).

### 4.3 `ready`

| ID | Requirement |
|---|---|
| **FR-005** | R1 is decided deterministically from the verdict line. |
| **FR-006** | R2 is decided deterministically from the gate sets. |
| **FR-007** | R3 splits: presence deterministic, sufficiency on the model. |

**FR-005.** R1's verdict MUST be computed by FR-001's module from the
findings text: `ISSUES: n` with n > 0 is `FAIL`; `READY` is `PASS`; a
missing, blank or unparseable verdict line is `UNCLEAR`, never `PASS`,
preserving `ready.yaml:42-45`'s rule that reviewer silence is not approval.
The parse MUST accept the grammar `bin/gsp:quota_lane_admit` already matches,
including
a `- DECIDE` suffix, and the implementing PR MUST NOT introduce a second,
divergent regex for the same line.
*Acceptance:* fixtures for `ISSUES: 0`, `ISSUES: 3`, `READY`,
`READY - DECIDE`, an empty findings list with no verdict line, and a
findings body quoting the word "DECIDED" in prose (the near-miss
`bin/gsp:quota_lane_admit` records) each assert the stated verdict.

**FR-006.** R2's verdict MUST be computed by FR-001's module from the
baseline and labelled gate files themselves — the same two files
`bin/gsp:pr_body_file` reads — by set comparison, not from the prose summary
built for the model. The verdict is `PASS` only when the labelled failing
set is a subset of the baseline set; any member of the labelled set absent
from the baseline is a `FAIL` naming that member; a missing baseline is
`UNCLEAR`, carrying forward the existing wording that no set comparison
exists. A count that equals the baseline while the set differs MUST be a
`FAIL` — `ready.yaml:50-52` names that as the specific failure the check
exists to catch, and FR-004 is why no model decides it.
*Acceptance:* a fixture whose labelled count equals the baseline count but
whose set differs by one test asserts `FAIL` and names that test; a fixture
with no baseline file asserts `UNCLEAR`.

**FR-007.** R3 splits. FR-001's module decides whether the body contains an
outstanding-verification statement at all; that presence result is
deterministic and MUST NOT be overridden by the model. Only the residual
question — whether the change has a surface that could not have been
verified locally and was left unnamed (`ready.yaml:53-58`) — is classified
by the model, and its answer is `PASS`, `FAIL` or `UNCLEAR` with a quoted
span. Where the deterministic presence check finds no statement, the model
MAY return `FAIL`; it MUST NOT return `PASS`.

Both FR-005 and FR-006 keep R1, R2 and R3 as three named conditions graded
`PASS`/`FAIL`/`UNCLEAR`, and keep `ready`'s closing line "Merging is the
user's call (section 5)" verbatim, so ENS-GSP-VERD-001 FR-008's `coverage[]`
still carries three rows with its vocabulary intact. What changes is which
component computes two of the three values. Whichever of the two units
lands second MUST preserve the other's requirement rather than reverting
it; that sequencing is `OD-GSP-CHECK-001-003`.

### 4.4 `wfcheck`

| ID | Requirement |
|---|---|
| **FR-008** | C1, C2 and C6 are decided deterministically. |
| **FR-009** | C3's quote is compared by string equality, not judged. |
| **FR-010** | C4, C5 and C7 split presence from judgement. |

**FR-008.** C1, C2 and C6 MUST be decided by FR-001's module. C1 requires a
specification identifier and a version; C2 requires either an adoption-gate
status or an explicit statement that the document carries no gate; C6
requires the gate commands, the test delta, and a comparison against the
baseline. Each absent element yields `FAIL` quoting nothing, or `UNCLEAR`
where the recipe's existing text grades absence that way
(`wfcheck.yaml:37-43`). C6's set comparison is subject to FR-004.
*Acceptance:* a body naming a specification without a version asserts C1
`FAIL`; a body stating "all tests pass" with no baseline comparison asserts
C6 `FAIL`, which is the count-without-set failure again.

**FR-009.** Where the body quotes a `Status:` line, C3's verdict MUST be
decided by comparing the quoted words against that document's actual
`Status:` line, fetched through `libexec/gsp-spec-index`, by string
equality after whitespace normalisation only. A paraphrase MUST be `FAIL`
and MUST show both strings. Where the referenced document cannot be
resolved, C3 is `UNCLEAR` naming what could not be read — never `PASS`.

**FR-010.** C4, C5 and C7 split as FR-007 splits R3: the model classifies
whether the precondition applies, FR-001's module decides whether the
required statement, register item or clause reference is present. A
conditional criterion whose precondition the model finds absent is `PASS`
with evidence `n/a - precondition absent`, preserving
`wfcheck.yaml:38-40`'s existing contract word for word.

### 4.5 The recipes that keep a model

| ID | Requirement |
|---|---|
| **FR-011** | Seven recipes keep their classification on a model. |

**FR-011.** These seven keep their semantic work on the local model, because
each one's output is a classification or a composition of free text, not a
measurement: route selection (`route.yaml:41-47`), claim status
(`crosscheck.yaml:19-27`), obligation extraction
(`specscan.yaml:19-38`), failure kind (`testdigest.yaml:23-39`), narrative
bucketing (`intake.yaml`), faithful composition (`prbody.yaml:50-83`), and
a bounded summary (`retro.yaml:28-40`). Deterministic code around them is
limited to input validation and FR-013's result validation. Two consequences
of FR-004 are normative here: `specscan`'s trailing "Count" line MUST be
computed from the extracted rows by code, not copied from the model's own
tally; and `testdigest`'s new-failure list, which `bin/gsp` already computes
by set comparison and `testdigest.yaml:25-28` already declares
authoritative, MUST NOT be re-derived from the model's output.

### 4.6 The result contract

| ID | Requirement |
|---|---|
| **FR-012** | Every model-backed recipe declares `response.json_schema`. |
| **FR-013** | An invalid result is an operational error and fails closed. |

**FR-012.** Each recipe retaining a model classification MUST declare a
`response.json_schema` block, the same mechanism ENS-GSP-VERD-001 §2
confirms against the installed goose 1.47.0 and whose capture path its
FR-009 and FR-010 define. This unit defines no second transport. The schema
MUST carry, per classified item, an id drawn from the fixed set the
deterministic caller requested, a verdict from that recipe's existing
vocabulary, and the evidence span the recipe already demands. It MUST NOT
carry a count (FR-004). Additional properties MUST be rejected. The
implementing PR MUST record one real invocation per recipe as a committed
fixture before writing the unwrap logic, exactly as ENS-GSP-VERD-001 §0.2
requires, rather than inventing the event shape.

**FR-013.** Invalid JSON, a schema violation, an unknown verdict word, a
duplicate or unrequested item id, a timeout, a refusal, or an unavailable
model is an operational error. For `ready` and `wfcheck` — the two pass/fail
gates — an operational error MUST surface as a non-passing result naming the
error, and MUST NOT be reported as `PASS` or as `Report ready: YES`. A retry
MAY be made with identical evidence and identical requested ids; a retry
MUST NOT turn an error into a pass without a newly validated result. The
deterministic verdicts computed under FR-005, FR-006, FR-008 and FR-009
remain valid and MUST still be reported when the model call fails, so a
local-model outage degrades the gate to its structural half rather than
removing it.

### 4.7 The `delegate` instruction blocks

| ID | Requirement |
|---|---|
| **FR-014** | Removed from impl and pr-fix; kept in pr-review. |

**FR-014.** The four-line `delegate` bullet MUST be removed from
`recipes/impl.yaml:instructions` and `recipes/pr-fix.yaml:instructions`, which
made
zero delegate calls across 1,504 and 894 measured turns (§2.7). It MUST be
kept in `recipes/pr-review.yaml:response`, which made 14 of the week's 45
delegate calls and whose call-site pinning
`GSP_CONTEXT_AND_TOKEN_EFFICIENCY.md:#2-delegation-pinned-at-the-call-site`
records as a defence against
Goose issue 9644. Each touched recipe's surrounding instructions,
provider and model settings, and unrelated role guidance MUST be left
byte-identical apart from the removed lines and the `version:` bump H-03
requires. Nothing in `config.yaml`'s `GOOSE_SUBAGENT_*` defaults changes.
*Acceptance:* `grep -c 'delegate` (provider' recipes/impl.yaml
recipes/pr-fix.yaml` returns 0 for both and 1 for
`recipes/pr-review.yaml`; each touched recipe still parses as YAML and its
`version:` strictly increased.

### 4.8 Tests and the gate

| ID | Requirement |
|---|---|
| **FR-015** | A new test file under `tests/`, sourced by `tests/run`. |
| **FR-016** | The implementing PR reports the H-01 gate in full. |

**FR-015.** The deterministic module's tests land in one new file under
`tests/`, sourced by `tests/run` ahead of the corpus cases in the same
manner and for the same stated reason as `tests/hardening` and
`tests/telemetry` (`tests/run`). Coverage MUST include, for each
deterministic check: a passing case, a failing case, an absent-value case,
a malformed-value case, and — for every model-backed path — an invalid-JSON
case and a model-unavailable case asserting FR-013's fail-closed result.

**FR-016.** Before the implementing unit is reported ready, its PR MUST
report `bash tests/run`, that every touched recipe parses as YAML, that no
added or modified line exceeds 80 columns, and that no file's execute mode
changed (constitution H-01). It MUST state that no storefront
specification or file was changed (H-06).

## 5. Success metric

Issue #37's own: **no Granite output is read as a count anywhere in `gsp`.**
Measured as a reviewable assertion, not a number — the implementing PR
enumerates every place a model's output reaches a numeric or set-valued
decision and shows each one now computed by FR-001's module.

Secondary, and deliberately modest: `ready`'s R1 and R2 and `wfcheck`'s C1,
C2 and C6 return identical verdicts on identical input across runs, which
they cannot do today at `temperature: 0.0` on a model whose counting error
§2.4 records. No token-saving target is claimed (§2.2).

## 6. Decision records

Records are files in this directory's `decisions/`, per ENS-GSP-CORPUS-001
FR-004; this corpus has no README register (its FR-006).

| ID | Status |
|---|---|
| `ENS-GSP-CHECK-001-ADOPT` | proposed |
| `OD-GSP-CHECK-001-001` | proposed |
| `OD-GSP-CHECK-001-002` | proposed |
| `OD-GSP-CHECK-001-003` | proposed |
| `OD-GSP-CHECK-001-004` | proposed |
| `OD-GSP-CHECK-001-005` | proposed |
| `OD-GSP-CHECK-001-006` | proposed |

Every record is `proposed` until the owner accepts or reverses it
(ENS-WORKFLOW-001 §2.6). `-001` records the problem statement's stated
constraints; `-004`..`-006` are deferrals with a `revisit_when`.

## 7. Acceptance

The unit is acceptable when all of the following hold:

1. FR-001's module exists under `libexec/`, is tested under `tests/`, and
   runs with no model, no network and no GitHub access.
2. No model output is read as a count or a set comparison anywhere in
   `gsp` (FR-004, §5).
3. `ready`'s R1 and R2 and `wfcheck`'s C1, C2, C6 and C3's quote comparison
   are computed deterministically, and each still reports under its
   existing id and vocabulary.
4. A model-unavailable or invalid-result run of `ready` or `wfcheck`
   reports a non-passing result naming the error, and still reports its
   deterministic verdicts (FR-013).
5. No test asserts that an absent required statement yields `PASS`, and one
   test asserts it cannot (FR-002).
6. `impl.yaml` and `pr-fix.yaml` carry no `delegate` block; `pr-review.yaml`
   still does; every touched recipe's `version:` strictly increased.
7. `bash tests/run` is green and the H-01 checks are reported (FR-016).
8. ENS-WORKFLOW-001 §3.2 and §3.3 are unchanged, no storefront file is
   touched, and the PR says so.
9. `ENS-GSP-CHECK-001-ADOPT` is accepted before implementation begins, and
   the owner — not an agent — performs the merge (H-05,
   ENS-WORKFLOW-001 §5).
