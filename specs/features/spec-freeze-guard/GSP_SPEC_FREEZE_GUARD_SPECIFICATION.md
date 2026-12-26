# GSP Spec Freeze Guard — Two Mechanical Stops, No Model Judgement

**Specification ID:** ENS-GSP-FREEZE-001
**Status:** `Accepted` — `ENS-GSP-FREEZE-001-ADOPT` is `accepted` (owner,
2026-11-19, in session), so the implementing PR MAY begin; merging it is the
owner's act alone (constitution H-05, ENS-WORKFLOW-001 §5).
`OD-GSP-FREEZE-001-001` is also `accepted`, reversed from its drafted form
(§5.1). `-009` and `-010` are each a narrowed, delegated call accepted on
the owner's merge of PR #223 (constitution H-07), taking effect on that
PR's merge (§8.3). Accepting ADOPT does not ratify the other seven
delegated records, `-002` to `-008`, which stay `proposed` calls at the
defaults §5 is drafted to (ENS-WORKFLOW-001 FR-020) and gate nothing.
v1.0.6 retracts a false owner-written-instruction claim about `-009`/
`-010`, and takes the Skeptic's SLIMMER: FR-015 drops its two-anchor
assertion for FR-004's existing coverage (round 4's F1). v1.0.8 adds
FR-028, `agreed()`'s one scratch directory held by a context manager
(issue #334), taking the Skeptic's SLIMMER (ask a4f7c20e1afa). v1.0.9
adds FR-029 (issue #253): a blocker clause whose own label names a
unit other than every labelled authorisation's no longer reads as
contradicting it, recorded as `OD-GSP-FREEZE-001-011`, a drafter call
under FR-020 since it picks one of several possible readings — takes
the Skeptic's SLIMMER (ask 5035db03d931).
**Version:** 1.0.9
**Date:** 2026-11-19
**Owners:** the repository owner — adoption, and the eight delegated
calls of §0.4 should they wish to reverse any; no other approver.
**Governing and related specifications:** ENS-SDS-001 (normative
language, §0.1); ENS-WORKFLOW-001 (§0.3 what "agreed" means, §2 step 5
and FR-002, §2.2 the operator override, §2.6 decision records, §3.2 the
pre-push conditions, §4.1/§4.3/§4.5 the entry points) — enforced here,
never redefined (§0.2); the constitution's H-01, H-02, H-05, H-06 and
P-01; ENS-GSP-CORPUS-001 (FR-004 records, FR-006 registration, FR-007
the generated `specs/state/` files, and `governing_specs()`, whose path
filter this unit reuses); ENS-GSP-ASBUILT-001 (§0.1 and FR-009 — the
sweep writes nothing into a corpus, so it defines no as-built area for
§5.2 to exempt); ENS-GSP-GATES-001 (FR-017 the env-documentation form,
§4.9 the CI gate); ENS-GSP-QUOTA-001 (FR-010 the lane gate this guard
runs beside); ENS-GSP-CONT-001 (FR-006 the per-PR case file that holds
the single-use override marker); ENS-GSP-SKILL-001 (FR-003 and FR-019,
the operator skill and its drift guard); ENS-GSP-METRICS-001 (§5.6, the
threshold surface §9 hands its metric to).
**History:** see specs/changes/, newest v1.0.9

## 0. Document control and precedence

### 0.1 Normative language

MUST, MUST NOT, SHOULD, SHOULD NOT and MAY carry their ENS-SDS-001
meanings. A sentence without one of them is context, not a
requirement; every obligation this document creates sits in a §8 row.

### 0.2 Scope of authority

This document owns **two mechanical checks inside `bin/gsp` and one
Python helper under `libexec/`**, and nothing else:

1. a diff-and-commit-order check that refuses to drive an
   implementation PR whose own commits amend a specification (§5.1 to
   §5.3);
2. a status-and-records check that refuses to build against a
   specification that is not agreed (§5.4 to §5.5).

It leaves to others, explicitly:

- **What "agreed" means.** That is ENS-WORKFLOW-001 §0.3, in
  `agabuza/ensans-storefront`. §5.4 is a mechanisation of §0.3's four
  bullets and adds no state, no word and no authority to them. Where
  this document and §0.3 disagree, §0.3 wins and the helper is the
  defect (constitution H-06, P-01).
- **Whether a spec amendment may travel with its implementation.**
  That is ENS-WORKFLOW-001 FR-002 and its §2.2 operator override,
  already written. Guard 1 enforces FR-002; it does not restate it and
  it does not widen or narrow §2.2.
- **Whether the unit falls inside a scoped adoption.** A `Status:` line
  that reads `Adopted` for a named scope (ENS-REVIEWS-001 is one, §5.5)
  requires the unit to fall inside that scope. That is a judgement
  about subject matter, so guard 2 does not attempt it: the word is
  read, the scope is not. The router (`recipes/route.yaml` step 0) and
  the reviewer keep that call.
- **Any storefront process wording.** Issue #45 records that its
  process half "needs a spec PR in ensans-storefront". That PR is not
  this unit and MUST NOT be attempted from here (H-06). §4 lists it as
  the one named follow-up.
- **Metric thresholds.** §9's success metric names the quantity to
  count. The threshold row belongs to ENS-GSP-METRICS-001 §5.6 and is
  not added here.

### 0.3 Relationship to the documents this touches

**ENS-WORKFLOW-001 (H-06).** Everything guard 1 refuses is already
forbidden by FR-002 and §2 step 5 — "a spec change never travels with
its implementation unless the operator has overridden it under §2.2".
Everything guard 2 refuses is already forbidden by §3.2's first bullet
and §0.3. This unit changes **who notices**: a model reading a recipe
instruction today, deterministic code before the model call tomorrow.
No sentence of ENS-WORKFLOW-001 is amended, quoted as changed, or
relied on in a reading §0.3 does not already state.

**The constitution.** H-02 sends the clause parsing of §5.4 and the
commit-order arithmetic of §5.1 into Python under `libexec/` with tests
under `tests/`; §8.1 and §8.6 are written to it. H-01's gate is
`bash tests/run`, which §8.6 extends with one suite. H-05 is why §5.6's
guard-2 override can only ever point at a record the owner merged.

**ENS-GSP-CORPUS-001.** `governing_specs()` (`bin/gsp:6064-6069`)
already separates the governing documents of a `specs/` diff from the
change files, the records and the generated state. §5.1's frozen set is
that function's rule, restated as data the helper can hold, plus the
two classes `governing_specs()` drops that this unit must still judge
(records and change files, §5.2). FR-007's generated `specs/state/`
files are the one exception every recent implementation PR in this
repository actually needed (§2.5).

**ENS-GSP-ASBUILT-001.** The sweep is the as-built cross-check this
corpus has, and it deliberately writes **nothing** into a corpus: §0.1
("it never edits a specification, does not commit, does not open or
push a PR") and FR-009 ("the sweep writes only under `$GSP_CACHE`").
So there is no as-built notes area under `specs/` for §5.2 to exempt,
and this unit does not create one (OD-GSP-FREEZE-001-003). The two
routes ASBUILT §0.1 names for a drifted claim — ENS-WORKFLOW-001 §4.3,
or a `gsp specpr` amendment — are exactly the two routes §5.3's refusal
message prints.

**ENS-GSP-QUOTA-001 FR-010.** The lane gate refuses a lane whose every
rung is spent "before any clone or worktree". Both guards here sit in
the same place in each arm, for the same reason, and §8.2/§8.3 fix
their order relative to it: a refusal that is free MUST come before one
that costs a `gh` call.

**ENS-GSP-CONT-001 FR-006.** The per-PR case file is where §5.6's
guard-1 override records the head sha it was spent on, so one operator
direction cannot license an unbounded series of later amendments — the
failure PR agabuza/ensans-storefront#71 actually exhibits (§2.1).

### 0.4 Adoption gate

| Record | Status | Decided by | Kind |
|---|---|---|---|
| ENS-GSP-FREEZE-001-ADOPT | accepted | owner | adoption |
| OD-GSP-FREEZE-001-001 | accepted | owner | delegated |
| OD-GSP-FREEZE-001-002 | proposed | drafter | delegated |
| OD-GSP-FREEZE-001-003 | proposed | drafter | delegated |
| OD-GSP-FREEZE-001-004 | proposed | drafter | delegated |
| OD-GSP-FREEZE-001-005 | proposed | drafter | delegated |
| OD-GSP-FREEZE-001-006 | proposed | drafter | delegated |
| OD-GSP-FREEZE-001-007 | proposed | drafter | delegated |
| OD-GSP-FREEZE-001-008 | proposed | drafter | delegated |
| OD-GSP-FREEZE-001-009 | accepted | owner | delegated |
| OD-GSP-FREEZE-001-010 | accepted | owner | delegated |
| OD-GSP-FREEZE-001-011 | proposed | drafter | delegated |

**The one thing the owner alone can supply.**
`ENS-GSP-FREEZE-001-ADOPT` gates implementation. It is now `accepted`
(owner, 2026-11-19, in session), so this document's own `Status:` line
now lets the guard it specifies build it — the intended symmetry and
not an accident (§5.5 scores this document in its own table;
OD-GSP-FREEZE-001-007 records why the house default "once this
specification merges" was not used instead).

**The eight delegated calls.** Each is a call the drafter made on the
owner's standing instruction (ENS-WORKFLOW-001 FR-020), recorded
`proposed` so the owner may reverse it, and each names in its record
the one-line change that reverses it. §5 is drafted to all eight, so
none of them blocks drafting, review or — now that ADOPT is accepted —
building. The owner has already exercised this for one of the eight:
`-001` is `accepted`, reversed from its drafted form (§5.1); the
remaining seven stay `proposed`. They are, in one line each:

- **-001** *(accepted, reversed, owner, 2026-11-19, in session)* the
  range is every non-merge commit reachable from head and not
  reachable from `origin/<base>` — not first-parent-only — so a
  feature-to-feature merge's own commits are classified too, and a
  merge commit's own diff against its first parent is checked
  separately for an evil merge;
- **-002** the allowed area under `specs/` is the generated
  `specs/state/**`, an *added* decision record, and `specs/**/qa/**`;
- **-003** this unit creates no as-built notes area under `specs/`;
- **-004** guard 2 also runs in `gsp impl` and `gsp feature`, not only
  in `gsp build` and `gsp build-pr`;
- **-005** CI's `tests/run` enforces the guard over fixtures only,
  never over the pull request it is running on;
- **-006** the two overrides take two different forms, because they
  are exercised at two different moments;
- **-007** this document's `Status:` gates implementation on its ADOPT
  record rather than on its merge;
- **-008** a blocker whose condition is this document's own merge, or
  its reaching Ready, is resolved by its presence on the base branch.

### 0.5 Where the version history lives

ENS-GSP-CORPUS-001 FR-003 removed every in-document version-history
table from this corpus and replaced it with the `**History:**` pointer
above plus one file per version under `specs/changes/`. The house
skeleton's `### 0.5 Version history (a 1.0.0 row)` is therefore
discharged by `specs/changes/2026-11-19-ens-gsp-freeze-001-v1.0.0.md`
and not by a table here; `OD-GSP-SPECQ-001-003` already records that
the skeleton's row is stale in both corpora and names the one-line fix.
Writing the table instead would fail `tests/corpus`'s FR-003 case.

## 1. Executive decision

Two refusals go into `bin/gsp`, both decided by code, neither by a
model, and both before the first model call of the arm they sit in.

**Guard 1 — an implementation PR does not amend a specification.**
When `gsp` opens, reviews, fixes or readiness-checks an implementation
PR (`build`, `build-pr`, `impl`, `loop`, `fix`, `ready`, and
`wfcheck`), it computes the branch's own commits against its merge base
and refuses, exit 6, if any commit at or after the **implementation
boundary** touches a **frozen** path under `specs/`, or if any single
commit touches a frozen path and a path outside `specs/` together. The
message names every offending commit and path and routes the change to
`gsp specpr`. The allowed exceptions are exactly three and are named
in §5.2.

**Guard 2 — `gsp build` and `gsp build-pr` refuse a specification that
is not agreed.** "Agreed" is ENS-WORKFLOW-001 §0.3, mechanised in §5.4
as a clause-level read of the document's `Status:` block as it stands
**on the base branch**, joined to the `status:` field of every decision
record the block names. Eighteen of this repository's twenty governing
specifications pass it unchanged, including `ENS-GSP-HARD-001`, which
was built from four days ago through #162 → #163. Two fail, correctly:
`ENS-GSP-CHECK-001` (its ADOPT record is `proposed` and its own line
says building MUST NOT begin until it is accepted) and
`ENS-GSP-OWNER-001` (`Deprecated`, "MUST NOT be implemented"). This
document was a third until the owner accepted its own ADOPT record on
2026-11-19, in session (§0.4); it now passes alongside the other
eighteen.

**Both overrides are recorded, never inferred.** Guard 1's is
ENS-WORKFLOW-001 §2.2's operator direction, supplied in
`GSP_SPEC_FREEZE_OVERRIDE`, required to carry an ISO date, spent
against one head sha and no other. Guard 2's is a decision record on
the base branch — `GSP_SPEC_AGREED_OVERRIDE` names its id, and the
record must be `accepted` and `decided_by` the owner, which under H-05
means the owner merged it. `gsp` never sets either variable, and both
are stripped from the gate environment. The record's id and date then
replace the sentence `bin/gsp:6699` hands the implementer today,
`"step 5 - the specification is merged and agreed"`, which no code has
ever checked.

## 2. Problem and evidence

A merged specification is treated as an agreed contract. Two things
break that: the contract moves after the code is written, and the code
is written against a contract nobody agreed. Both are measurable in
both repositories, and in neither case is the rule missing — only its
enforcement.

### 2.1 The storefront evidence issue #45 names

**agabuza/ensans-storefront#71** (`feat(reviews): add Google review
section`, merged into `dev`) carries 18 changed files, of which one is
`specs/GOOGLE_REVIEWS_SPECIFICATION.md` at +22/−16. The net diff
understates what happened. The PR has 14 commits; **six of them touch
that specification**, and they are not the first six:

| Commit | Headline (abbreviated) |
|---|---|
| `8e9c7dd2a00c` | refine reviews rail visual experience |
| `0322e15c7fa3` | fix(reviews): address round 3 review findings |
| `989b40e77b96` | simplify reviews framing, arrow navigation |
| `2e4c22f902cf` | fix(reviews): missing nav labels, stale state |
| `113c44355a06` | fix(reviews): remove boilerplate per owner |
| `1563c3506d1c` | fix(reviews): remove source-attribution para… |

The first commit, `4c77957925b2 feat(reviews): add Google review
section`, touches no specification: the implementation push came first
and the amendments followed it, inside the review loop. The PR body
does record a deviation — "`specs/GOOGLE_REVIEWS_SPECIFICATION.md`
DR-REV-009/FR-037 were amended directly in this PR (owner-directed rail
redesign …) rather than in their own spec-only round — a documented,
deliberate deviation from ENS-WORKFLOW-001 §2 step 5, not an oversight"
— but it records it **once**, names no date, does not say FR-002 is
waived in §2.2's terms, and then five further amendments travelled
under it. None of the PR's 11 review comments names FR-002 or §2.2.

**Correction to the problem statement.** It says #71 "re-amended
GOOGLE_REVIEWS_SPECIFICATION.md twice". It is six commits, not two.
The figure matters for the design: a guard that refuses once, at the
moment the override is given, would have passed the first amendment and
the five that came after it. §5.6's single-use rule exists because of
this count.

**agabuza/ensans-storefront#105** (`feat(conv): U3 client ad-consent
prerequisite (partial)`) is **not** a spec-edit case — its seven
changed files are all under `client/`, and its own body says "no spec
edits". It is the cleanest available evidence for guard 2 instead. Its
body quotes the governing document's line verbatim: "**Status:**
Proposed — **not implementation-ready.** Open gates: **OQ-2** …
**OQ-7** … **R1** …", states "§0.4 adoption gate status: NOT
discharged", and then records what happened anyway: "GSP attempted
step-5 entry; independent Terra review rejected that route while the
governing adoption gate remains unresolved." A model caught it, on the
second rung, after the clone and after the implementer had run. That is
the cost guard 2 removes.

### 2.2 This corpus amends its own specifications inside impl PRs

The storefront is not the only corpus with this defect, and the local
evidence is stronger because every byte of it is checkable from this
checkout. Of the eight most recent merged `feat/*` pull requests in
`agabuza/goose-config`:

| PR | Branch | Governing specs it amended |
|---|---|---|
| #163 | feat/gsp-hardening-phase0-pr162 | none |
| #158 | feat/guardrail-metrics | four, plus 14 change files |
| #154 | feat/gsp-telemetry-foundations | none (`specs/state/` only) |
| #152 | feat/gsp-metrics | two, plus its own ADOPT record |
| #131 | feat/gsp-reviewer-independence | none (`specs/state/` only) |
| #122 | feat/gsp-operator-skill-pr121 | one, plus a change file |
| #120 | feat/gsp-preflight-quota-pr119 | none |
| #118 | feat/gsp-corpus-layout-pr102 | none (`specs/state/` only) |

Three of eight amended a governing specification inside the
implementation PR. Three touched only the generated `specs/state/`
files, which is why §5.2's first exception is load-bearing rather than
theoretical: without it, guard 1 would hard-stop 3 of the 8.

**#152 is the case that settles the design.** On branch
`feat/gsp-metrics` the commit order is: one merge, then
`a0a79f7bd`, `35aa7fe76`, `8854d709f`, `1f891a65f`, `97d356499` and
`01e197557` — the helper, the arm, an install fix, the tests, the docs
and a mode fix — and only **then** two specification commits,
`ef9c40cc0 spec(gsp-metrics): v1.0.3` and
`e28b464c6 spec(gsp-metrics): v1.0.4 the owner accepts
ENS-GSP-METRICS-001-ADOPT`. The second one rewrites the governing
document's own `Status:` line, inside the implementation PR, from:

```text
**Status:** `Proposed` — binds nothing until ENS-GSP-METRICS-001-ADOPT
is `accepted` in `specs/features/guardrail-metrics/decisions/` …
Implementation MUST NOT begin before then.
```

to:

```text
**Status:** `Accepted` — ENS-GSP-METRICS-001-ADOPT is `accepted`
(owner, 2026-11-18). …
```

and flips the §0.4 table row `ENS-GSP-METRICS-001-ADOPT` from
`proposed` to `accepted`. The owner did accept it, so the recorded fact
is true; the **mechanism** is the one both guards exist to stop. An
implementation PR discharged its own adoption gate, three days ago, in
this repository, and nothing refused.

### 2.3 The delegation brief asserts what it never checks

`gsp build` resolves the document from `origin/<base>`
(`bin/gsp:10040`), prints a line asserting the fact —
`say "merged:  yes, on origin/$base at …"` (`bin/gsp:10111`) — reads the
status block and prints its first 100 characters
(`st=$(status_line "$f")`, `bin/gsp:10189`), and then hands the
implementer this parameter:

```text
--params entry="step 5 - the specification is merged and agreed"
```

(`bin/gsp:6699`). The string is a constant. `$st` is never compared
against anything, never passed to the implementer, and never consulted
again. `recipes/impl.yaml`'s own instructions open with "Steps 1-4 are
already discharged: the specification is agreed and needs no
amendment" — an assertion the orchestrator supplied and never
verified. `gsp impl` is blunter still: its default entry point is
`"step 5 (section 4.1) - asserted by the caller, not routed"`
(`bin/gsp:7451`).

### 2.4 "Agreed" is a model judgement today

The only place in this repository where ENS-WORKFLOW-001 §0.3 is
actually evaluated is `recipes/route.yaml:66-87`, in prose, for a
model: "STEP A - is the governing specification AGREED? (section 0.3) /
It is agreed when ANY of these holds, judged only from the Status: line
and gate text supplied: A1 … A4." It is a faithful transcription of
§0.3, and it is a model call — escalated to the cloud tier precisely
because "acting unattended on a section 0.3 judgement an 8B model gets
wrong is the failure this command would otherwise industrialise"
(`bin/gsp:11087`, the `feature` arm). `gsp build` and
`gsp build-pr` do not call the router at all.

### 2.5 What the generated state files really need

`specs/state/queue.md` and `specs/state/decisions.md` are written by
`gsp state write` and carry a generator header —
`<!-- generated by gsp state write at <sha>; do not edit -->` — which
`tests/corpus`'s FR-007 case asserts and `gsp state check`
re-renders. `specs/state/queue.columns` is the one hand-written file in
that directory. Three of the eight implementation PRs above touched
nothing else under `specs/`. An exception for this directory is
therefore not a loophole being carved for convenience: it is the
difference between a guard that runs and a guard that is turned off.

### 2.6 Decisions recorded here

Nine records, one file each under
`specs/features/spec-freeze-guard/decisions/`, in ENS-WORKFLOW-001
§2.6's nine-key form.

`ENS-GSP-FREEZE-001-ADOPT` is the owner's and gates implementation
(§0.4). The eight delegated records, `-001` to `-008`, are calls made
under FR-020, recorded `proposed` rather than left open, because a
question the drafter answered is a record the owner may reverse and not
a question put back to them. Each names the one-line change that
reverses it and carries either an `enforced_by` test or a
`revisit_when` trigger, as ENS-GSP-CORPUS-001 FR-004 requires.

No record here is `accepted`. Nothing in §5 was stated by the owner in
the problem statement as a settled call about mechanism — the problem
statement sets the *goal* ("two mechanical guards … no model call to
decide either") and names the constraints, and every mechanism choice
below is the drafter's. Attributing one of them to the owner would be
manufacturing a record, which §6's attribution rule forbids.

## 3. Current implementation assessment

### 3.1 The rule is written five times and enforced zero times

Both rules already exist in this repository as prose addressed to a
model. Neither exists as code.

| Where | What it says | Who enforces |
|---|---|---|
| `impl.yaml:94` | "Do not amend any specification." | implementer |
| `pr-fix.yaml:72` | no amendment with its implementation | fixer |
| `pr-review.yaml:294` | an un-overridden one "is a BLOCKER" | reviewer |
| `wfcheck.yaml:29-32` | C3/C4 — quote the line, name the route | wfcheck |
| `route.yaml:66-87` | §0.3's A1–A4, in full | router |

(Paths are relative to `recipes/`.)

`recipes/pr-review.yaml:240` is the one place the defect is *graded*,
and it is a model's severity call. On agabuza/ensans-storefront#71 it
did not fire: six specification-touching commits reached `dev` and no
review comment on the PR names FR-002 or §2.2 (§2.1). On
agabuza/goose-config#152 the equivalent did not fire either (§2.2).
Nothing in `bin/gsp` — 8,857 lines — reads a changed-path list and
compares it against `specs/`, and nothing compares a `Status:` block
against anything.

### 3.2 What already exists and is reused rather than rebuilt

The guards need four things this repository already computes. Three
are unchanged; `status_block()` still owes FR-027's rule (below).

- **`governing_specs()`** (`bin/gsp:6064-6069`) — stdin is a changed
  path list, stdout the governing documents among them. Its filter is
  `^specs/.*\.md$`, minus `specs/(README|constitution)\.md`, minus
  `^specs/(changes|state)/` and `/decisions/`. §5.1's frozen set is
  this rule plus the three classes it drops (README, constitution,
  change files) and minus the two it must judge differently (records,
  state).
- **`status_line()`** (`bin/gsp:6007-6008`) — the `**Status:**` line
  plus its continuation lines, stopping at the next `**` line or the
  next blank line; it feeds the `prbody` parameter (`bin/gsp:7825`).
  §5.4's **status block** is `status_block()`'s output, still
  `status_line()`-bound; FR-027's crossing there is unbuilt.
- **`state_map()` / `state_is_open()`**
  (`libexec/gsp-spec-index:62-75`) — a record or register state word
  mapped onto the §2.6 enum, with `accepted`/`superseded` counted as
  resolved. §5.4's record lookup calls these and defines no second
  mapping.
- **`index_record()`** (`libexec/gsp-spec-index:196-207`) — a decision
  record's nine header keys. §5.4 reads `status` and `decided_by` from
  it rather than grepping the file.

### 3.3 Where there is no base ref, and what follows

Two surfaces look like natural homes for guard 1 and are not.

**`run_gates()`** (`bin/gsp:6855`) copies the source tree into a fresh
work directory with `tar` and runs each entry of `gate_list_for()`
inside it. It receives a directory and a label; it has no base ref, no
branch and no commit history, and `gate_env_mode()` strips `GSP_*` for
this repository on purpose. A diff-and-order check cannot be expressed
as a gate entry, so §5.3 does not put it there.

**`.github/workflows/gate.yml`** runs `bash tests/run` on every pull
request. `actions/checkout@v4` at its default depth gives the merge
result and one commit, so the per-commit history §5.1 needs is not
present; FR-024 of ENS-GSP-GATES-001 also pins the workflow to
`contents: read` and "the checkout and FR-023's one conditional install
are the only network use". Widening the checkout to make the guard
computable in CI would add a second enforcement point that can
disagree with `gsp`'s, over the pull requests of the *orchestrator*
repository rather than the implementation PRs the orchestrator drives.
OD-GSP-FREEZE-001-005 records the call: CI runs the guard's helper over
fixtures, as part of `tests/run`, and never over the pull request it is
running on. §4 lists the widening as a follow-up the owner may ask for.

## 4. Scope and non-goals

**In scope.** One new `libexec/gsp-freeze` (Python, standard library
only, mode 755); two new functions in `bin/gsp` and their call sites in
seven arms; two new environment variables; one new exit code; one new
`tests/freeze` suite sourced by `tests/run`; one line in
`install-manifest.txt` and its `INSTALL.md` partner; one root
`docs/REFERENCE.md` section and one command-table row; two `gsp help` env
lines; one row in the operator skill's pointer table; nine decision
records; one change file; one `specs/README.md` §2 row; and the
regenerated `specs/state/` files.

**Out of scope, and each for a stated reason.**

- **Any amendment to ENS-WORKFLOW-001.** H-06. Issue #45's process
  half "needs a spec PR in ensans-storefront"; that is the one named
  follow-up, and it is not attempted from here.
- **Changing any recipe.** `impl.yaml`, `pr-fix.yaml`,
  `pr-review.yaml`, `route.yaml` and `wfcheck.yaml` keep their prose:
  backing a true instruction with code does not falsify it, and
  touching a recipe costs an H-03 version bump for no behaviour
  change.
- **A new `gsp` subcommand.** The helper is directly runnable and
  documented. A subcommand would add a `gsp help` row, a
  `subcmd_help` arm, a `tests/prguard` entry and a name the operator
  skill's check 1 must know, for no capability (§6).
- **A metric row or a threshold.** ENS-GSP-METRICS-001 §5.6 owns
  those; §9 names the quantity to count and stops there.
- **An as-built notes area under `specs/`.** ENS-GSP-ASBUILT-001
  defines none and writes only under `$GSP_CACHE`
  (OD-GSP-FREEZE-001-003).
- **Enforcing either guard in CI over the pull request under test.**
  §3.3, OD-GSP-FREEZE-001-005.
- **Judging whether a unit falls inside a scoped adoption.** §0.2; the
  router and the reviewer keep that call.
- **Retro-scanning merged PRs to report past violations.** The helper
  can answer it (§9), but a report command is not this unit.

## 5. The two guards

### 5.1 Guard 1: the frozen set and the implementation boundary

**The diff range.** Guard 1 never reads the pull request's aggregate
file list. `gh pr view --json files` returns the *net* diff, which
cannot distinguish the shape ENS-WORKFLOW-001 §2 step 5 permits — "the
amendment and the code are two reviewed pushes, never one" — from the
shape it forbids. #71 proves the net diff is also a liar about volume:
one file at +22/−16 was six commits (§2.1).

The range is every non-merge commit reachable from `<head>` and not
reachable from `origin/<base>`, in commit order
(OD-GSP-FREEZE-001-001, reversed from its drafted first-parent form on
2026-11-19, in session):

```text
git -C <main> rev-list --no-merges --reverse origin/<base>..<head>
```

`--no-merges` drops merge commits from this list; what a merge commit
itself carries is judged separately, below. The range is deliberately
**not** `--first-parent`: a commit reachable only through a
feature-to-feature merge's second parent — the side branch — is still
"reachable from head and not reachable from origin/<base>", so it is
classified exactly like any other commit the branch introduces. A
`Merge origin/<base>` commit adds nothing to this list either way,
because every commit it carries is, by definition, already reachable
from `origin/<base>` and so excluded by the two-dot range — the same
outcome the drafted `--first-parent` form gave, by a simpler rule that
also catches the case `--first-parent` missed: a specification edit
smuggled in on a feature-to-feature merge's non-first parent.

**Evil merges.** A merge commit is never a member of the range above,
so the `mixed`/`late` classification below never fires on one — but a
merge commit can still introduce a frozen-path change that neither
parent's own diff carries. Guard 1 therefore also diffs every merge
commit reachable from `<head>` and not from `origin/<base>` — `git
rev-list --merges --reverse origin/<base>..<head>` — against its
first parent and refuses it, as a third class, **`evil-merge`**, where
that diff touches a
frozen path that is not already present in the diff either parent
independently contributes to the merge. An ordinary merge — one that
only combines its parents' own work — produces no such path and
passes.

**The frozen set.** A changed path is **frozen** when it is any of:

| Class | Rule |
|---|---|
| governing | `governing_specs()` accepts it |
| house | `specs/README.md`, `specs/constitution.md` |
| history | `specs/changes/**` |
| record-edit | an `M` or `D` under `specs/**/decisions/` |

`governing_specs()` is `bin/gsp:6064-6069` and is not restated: the
helper holds the same four expressions and `tests/freeze` asserts the
two agree on a shared path list (§8.6). The three classes the function
drops are added here because an implementation PR has no business in
any of them: `specs/README.md` is the register and the document map,
the constitution is the house rules, and a `specs/changes/` row records
a version bump that only a specification edit can have produced.

**record-edit, and why addition is not frozen.** ENS-WORKFLOW-001 §2.6
says "a delegated decision is recorded `proposed`, not open", and §3.2
requires the implementation PR's `Decisions:` line to name the records
it relies on. An implementer that discovers a delegated call and files
a `proposed` record for it is doing what §2.6 asks. An implementer that
**edits** an existing record is moving a contract: §2.6 also says "an
`accepted` record is immutable", and agabuza/goose-config#152 flipped
its own ADOPT record from `proposed` to `accepted` inside the
implementation PR (§2.2). So the rule is by git status letter, not by
the record's own `status:` field: `A` is allowed, `M` and `D` are
frozen, whatever the record says. Reading the field instead would make
the guard's verdict depend on the very value the offending commit is
changing.

**The implementation boundary** (OD-GSP-FREEZE-001-001). Walking the
range in commit order, the boundary is the **first commit that touches
at least one path outside `specs/`**. Before it, the branch is still
doing steps 1–2. At and after it, the branch has pushed
implementation.

**The three violation classes.**

| Class | Rule | Catches |
|---|---|---|
| `mixed` | one commit touches a frozen and a non-`specs/` path | one push |
| `late` | a commit at or after the boundary touches a frozen path | re-amend |
| `evil-merge` | merge diff has frozen path no parent brought | smuggled merge |

`mixed` is reported wherever it occurs in the range, including before
the boundary: a single commit carrying both is the combination FR-002
forbids and §2.2 is the only thing that permits. `evil-merge`'s rule in
full: a merge commit's own diff against its first parent touches a
frozen path that neither parent independently contributes to the
merge — a specification edit smuggled in on the merge commit itself,
rather than carried in by either parent's own history. `evil-merge` is
reported against the merge commit itself, which the range never walks,
so it is always printed as its own line rather than folded into a
boundary position.

**What the rule does to the real branches.** Every shape in §2 is
decided without a judgement call:

| Branch | Shape | Verdict |
|---|---|---|
| storefront #71 | code first, then 6 spec commits | 6 × `late` |
| goose-config #152 | 6 code commits, then 2 spec | 2 × `late` |
| goose-config #158 | code and spec interleaved | `late` |
| goose-config #122 | code, then one spec commit | `late` |
| goose-config #163 | code only | clean |
| goose-config #154 | `specs/state/queue.md` only | clean (§5.2) |
| the §2 step 5 shape | spec commits, then code | clean |
| `Merge origin/<base>` alone | nothing of its own | clean |
| a feature-to-feature merge | `specs/` edit, 2nd parent | `late` |

The two merge rows above, in full: a `Merge origin/<base>` commit that
carries nothing of its own is clean because every commit it brings in
is already reachable from the base. A feature-to-feature merge whose
non-first parent carries a `specs/` edit is `late`, naming that
parent's commit, because the edit reaches head only through the
merge's second parent.

### 5.2 Guard 1: the allowed exceptions, named exactly

Three, and no fourth (OD-GSP-FREEZE-001-002). A path under `specs/`
that is not frozen and not one of these three does not exist today; if
one appears, it is unfrozen by default, because freezing a path the
corpus has not got is how a guard acquires a false positive nobody
predicted.

**1. The generated state files: `specs/state/**`.** Written by
`gsp state write`, never by hand, and three of the eight implementation
PRs in §2.2 touched nothing else under `specs/`. The exception carries
one condition: a changed `specs/state/*.md` path MUST still carry the
generator header `<!-- generated by gsp state write at <sha>; do not
edit -->` as its first line after the change. A hand-edited state file
has lost the header and is frozen like anything else. The helper does
**not** re-render to check faithfulness — that is
`gsp state check`'s job (ENS-GSP-CORPUS-001 FR-007), it needs a `gh`
call, and duplicating it here would give two mechanisms that can
disagree. `specs/state/queue.columns` is hand-written and is frozen.

**2. An added decision record: `A` under `specs/**/decisions/`.** §5.1
states the rule and the reason.

**3. Screenshot and evidence directories: `specs/**/qa/**`.** This is
not a convenience. `agabuza/ensans-storefront` commit `4869aceed540`
is an implementation commit whose own message records
"`specs/.../qa/2026-10-05/`: FR-028's screenshot exit evidence (600px
and 375px)" — a governing specification requires the implementation to
commit screenshots under `specs/`. Freezing that path would make guard
1 refuse a PR that is satisfying a requirement. The directory holds no
normative text: it is PNGs.

**`specs/**/mocks/**` is deliberately NOT exempt.** The storefront has
such a directory, and the commits that created it are specification
commits — `4150ff20c60c spec(attr): linked measures … mocks v3` and
`6a21f05ac9ae spec(attr): v1.11.0 round 1`. A mock is drafted with the
document, not produced by the implementation, so an implementation PR
writing one is the defect, not an exception.

**There is no as-built exception** (OD-GSP-FREEZE-001-003). The
problem statement left this conditional — "as-built notes if
ENS-GSP-ASBUILT-001 defines such an area" — and it does not.
ENS-GSP-ASBUILT-001 §0.1 and FR-009 put the whole sweep report under
`$GSP_CACHE` and forbid the sweep from editing, committing, pushing or
posting anything; its §0.1 names the two routes a drifted claim takes,
and both of them are PRs of their own. So the allowed as-built area is
empty by construction, and §5.3's message prints ASBUILT's own two
routes rather than inventing a third.

### 5.3 Guard 1: where it runs, and what it says

**Seven call sites**, each the arm's first model-free statement after
its `subcmd_help`/`need_pr` guard and before any clone, worktree,
`quota_lane_gate` or model call:

| Arm | Subject | Moment |
|---|---|---|
| `review` | the PR's branch | before the review clone |
| `fix` | the PR's branch | before the worktree lookup |
| `loop` | the PR's branch | once, before iteration 1 |
| `ready` | the PR's branch | before the body fetch |
| `wfcheck` | the PR's branch | before the body fetch |
| `build` | the branch just pushed | after the PR exists |
| `impl` | the branch just pushed | after the push |

`build` and `impl` run it twice over: guard 2 fires before the
implementer (§5.4), and guard 1 fires on the branch the implementer
pushed, before the first review round. That second position is the one
that catches an implementer which edited `specs/` despite
`recipes/impl.yaml:94` — which is the whole reason a code check is
being added to a recipe instruction that already says so.

It does **not** run in `specpr`, `specreview`, `specloop`, `define`,
`crosscheck`, `verify`, `asbuilt` or `paraphrase`: those are the
specification side, where editing `specs/` is the point.

**The refusal.** Exit **6** — a new, distinct code, so a caller can
tell a freeze refusal from `die`'s 1, `halt`'s 2, a DECIDE packet's 3,
a spent round cap's 4 and an invalid verdict's 5 without parsing
stderr. The message carries, in order: the class, the commit, the
path; then the one route that applies; then the override and what it
requires. For example:

```text
gsp: #71 amends a specification inside an implementation PR.
     late   8e9c7dd2a00c  specs/GOOGLE_REVIEWS_SPECIFICATION.md
     late   0322e15c7fa3  specs/GOOGLE_REVIEWS_SPECIFICATION.md
     The implementation boundary is 4c77957925b2 (the first commit
     touching a path outside specs/).
     ENS-WORKFLOW-001 FR-002: a spec change never travels with its
     implementation. Route it instead:
       gsp specpr <spec> <branch> "<the amendment required>"   (step 1)
       or ENS-WORKFLOW-001 section 4.3 if the code disagrees with a
       clause the document already carries.
     Only the operator may waive FR-002 (section 2.2):
       GSP_SPEC_FREEZE_OVERRIDE="<direction>, <YYYY-MM-DD>"
     It is spent against one head sha and must be given again after
     the next push.
```

### 5.4 Guard 2: "agreed", machine-checkable

The subject is the **status block** of the document **as it stands on
the base branch** — `status_block()`'s output
(`libexec/gsp-freeze:362-405`; §3.2 on what it still owes FR-027), read from
`git show origin/<base>:<path>`, never from the caller's working tree. Reading
the working copy is how a branch could author its own permission.

**Step 0 — merged.** The document MUST resolve at
`origin/<base>:<path>`. `gsp build` already gets this for free:
`find_spec_in_ref` (`bin/gsp:10040`) resolves against that ref and dies
otherwise, and `build-pr` additionally proves the source PR's merge
commit is an ancestor of `origin/<base>`. Guard 2 adds no new work
here; it records the fact so steps 3 and 4 can use it.

**Step 1 — the word.** The first token of the block, lowercased, with
backticks and `**` stripped, read up to the first `—`, `-` or `.`:

| Word | Effect |
|---|---|
| `adopted`, `accepted` | continue at step 4 |
| `proposed`, `partly` | continue at step 2 |
| `draft`, `deprecated`, `superseded`, `retired` | NOT AGREED, `retired` |
| `withdrawn` | NOT AGREED, `retired` |
| anything else | NOT AGREED, `undefined` |

`accepted` is this corpus's spelling of ENS-WORKFLOW-001 §0.3's first
bullet (`Adopted`) and is read as that bullet. All four `Accepted`
documents here name an `accepted` ADOPT record, which step 4 then
checks, so the reading grants nothing the record does not
(§5.5). The `undefined` class is §0.3's own term for "the line is
free-form prose rather than a status".

**Step 2 — clauses, and which of them are in scope.** The rest of the
block is split into clauses on `;`, on ` — `, and on a `.` followed by
a space and a capital. A clause is **in scope for implementation**
only if it carries an implementation marker — `implement`,
`implementing PR`, `building`, `be built`, `begin`, `binds`,
`implementation-ready`. Two exclusions then apply, and they are what
keeps this corpus working:

- a clause whose only modal target is **merge, activation, deployment,
  production or release** is out of scope. ENS-GSP-CALIB-001's "no open
  decision blocks merging the implementing PR", ENS-GSP-AMEND-001's
  "the single thing that still blocks MERGE … is … H-05" and the
  storefront's "production activation and adoption outstanding, named
  as its own record" are each about a later gate, not about building;
- a clause about **drafting** is out of scope. "binds drafting nothing"
  appears in five documents here and says nothing about implementation.

An in-scope clause is a **blocker** if it carries a prohibitive or
conditional marker — `MUST NOT`, `may not`, `not implementation-ready`,
`only after`, `until`, `once`, `before`, `blocked`, `outstanding`,
`awaiting`, `pending` — and otherwise an **authorisation**.

A third exclusion applies once every clause in the block has a class
of its own (FR-029, `OD-GSP-FREEZE-001-011`): a clause's **label** is
the bold (`**…**`) or backtick-quoted text, if any, that opens it
before any other character, markup stripped and compared
case-insensitively. Where at least one authorisation clause in the
block carries a label, a blocker clause that also carries a label is
dropped to **out of scope** when its label matches none of those
authorisation labels — it names a different, named unit than the one
any authorisation in the block was given, and blocks nothing this
Status line is being asked to agree to. A blocker clause matching at
least one authorisation label is unaffected and still blocks; so is
every blocker clause with no label of its own, and so is every clause
in a block where no authorisation carries a label at all — the
ordinary, unscoped shape, where this exclusion never fires and every
blocker is read exactly as it was before this paragraph.

**Step 3 — resolving a blocker.** A blocker is resolved only if every
condition it names resolves:

| The condition names | Resolved when |
|---|---|
| this document's own merge or Ready | always — step 0 holds |
| a record id (`OD-*`, `DEC-*`, `*-ADOPT`) | that record is `accepted` |
| anything else | never — class `unresolvable` |

The first row is OD-GSP-FREEZE-001-008, and it is the load-bearing
call: "implementation may begin once this specification merges" and
"MAY begin once this specification reaches Ready" are the two house
phrasings, carried by seven documents between them, and step 0 has
already established the document is on the base branch. Under H-05 only
the owner can have put it there, so a merge-conditioned blocker is
discharged by the merge. Without this row the guard would refuse the
majority of the corpus, which the problem statement forbids.

The second row reads the record through
`libexec/gsp-spec-index`'s `index_record()` and `state_map()`
(§3.2) — `accepted` and `superseded` count as resolved, `proposed`,
`deprecated` and an unmapped word do not. A named id with no record
file is `unresolvable`, not resolved.

The third row is why the storefront's ENS-PDP-001 fails: its line reads
"implementation authorized only after the open studio decisions in §16
are answered". A section reference is not a record, so `gsp` cannot
know the answer and refuses rather than guessing — the conservative
direction, and the one §0.3 demands ("you do not pick a reading").

**Step 4 — the verdict.**

| Condition | Verdict | Class |
|---|---|---|
| an in-scope blocker is unresolved | NOT | `blocked` |
| an in-scope blocker cannot be resolved | NOT | `unresolvable` |
| an unresolved blocker beside an authorisation | NOT | `contradictory` |
| `proposed`/`partly`, no in-scope clause, no record | NOT | `bare` |
| `adopted`/`accepted`, no unresolved blocker | AGREED | `adopted` |
| `proposed`/`partly`, every blocker resolved | AGREED | `authorised` |

The `bare` row is §0.3's "a **bare `Proposed`** naming neither a
precondition nor an authorisation … under-specified rather than
decided". It is defined as "says nothing about implementation and names
no record" rather than "has no text after the word", because
ENS-GSP-CALIB-001's line names a record and resolves it without using
the word "implementation", and §0.3's A4 counts "naming … no blocker"
as authorisation. `specs/constitution.md` is the one `bare` document in
this corpus and is never a build target: `governing_specs()` excludes
it.

The `contradictory` row is §0.3's third table row — ENS-BOOKING-002,
"'implementation-ready' *and* 'adoption required before
implementation', in one line" — and §0.3's instruction for it is
explicit: "this specification does **not** pick a reading … Record it
as a register item … and the unit waits". The guard refuses and names
the class, so the refusal tells the owner which defect to fix. Step
2's third exclusion (FR-029) has already dropped a labelled blocker
naming a different unit than every labelled authorisation out of the
`blockers` list by the time this row is reached, so this row still
fires only where the blocker and the authorisation are about the same
unit — the same reading as before FR-029, for every block this
exclusion does not touch.

### 5.5 Guard 2 against the current corpus, document by document

Every governing document in `agabuza/goose-config`, scored by §5.4
against the status blocks as they stand on `main` at `24c4fc9` and the
record statuses in `specs/state/decisions.md`.

| Document | Word | In-scope blocker | Verdict |
|---|---|---|---|
| ENS-GSP-ASBUILT-001 | Accepted | none | AGREED |
| ENS-GSP-CALIB-001 | Proposed | none (merge-only) | AGREED |
| ENS-GSP-GATES-001 | Proposed | own merge | AGREED |
| ENS-GSP-METRICS-001 | Accepted | none | AGREED |
| ENS-GSP-HARD-001 | Proposed | own merge | AGREED |
| ENS-GSP-INSTALL-001 | Proposed | none | AGREED |
| ENS-GSP-LADR-001 | Proposed | own merge | AGREED |
| ENS-GSP-SKILL-001 | Proposed | none (authorised) | AGREED |
| ENS-GSP-AMEND-001 | Proposed | own Ready | AGREED |
| ENS-GSP-QUOTA-001 | Proposed | none (authorised) | AGREED |
| ENS-GSP-PROV-001 | Proposed | none | AGREED |
| ENS-GSP-HYG-001 | Proposed | none | AGREED |
| ENS-GSP-CONT-001 | Proposed | none | AGREED |
| ENS-GSP-INDEP-001 | Accepted | none | AGREED |
| ENS-GSP-SPECQ-001 | Accepted | none (authorised) | AGREED |
| ENS-GSP-VERD-001 | Proposed | own Ready | AGREED |
| ENS-GSP-TELE-001 | Proposed | own Ready | AGREED |
| ENS-GSP-CORPUS-001 | Proposed | none | AGREED |
| ENS-GSP-CHECK-001 | Proposed | ADOPT, `proposed` | **NOT — blocked** |
| ENS-GSP-OWNER-001 | Deprecated | — | **NOT — retired** |
| ENS-GSP-FREEZE-001 | Accepted | ADOPT, `accepted` | AGREED |

**Nineteen of twenty pass.** `ENS-GSP-HARD-001` passes, which the
problem statement required: it was built from through #162 → #163 on
2026-11-19, and its line — "implementation may begin once this
specification merges" — is resolved by step 3's first row.
`ENS-GSP-FREEZE-001` itself now passes too: the owner accepted
`ENS-GSP-FREEZE-001-ADOPT` on 2026-11-19, in session (§0.4), so its own
`Status:` line reads `Accepted` with no unresolved blocker, and step
4's `adopted` row applies — the guard this document specifies now
agrees it may be built, which is the intended symmetry
(OD-GSP-FREEZE-001-007 records why the house default "once this
specification merges" was not used instead).

**The two refusals are both correct.** ENS-GSP-CHECK-001's own line
says "building the implementing PR MUST NOT begin until
`ENS-GSP-CHECK-001-ADOPT` is accepted by the owner", and that record is
`proposed` (`specs/state/decisions.md`). ENS-GSP-OWNER-001 reads
"`Deprecated` — retired by the owner on 2026-11-18 without being
adopted … It binds nothing and MUST NOT be implemented."

**The storefront, for the rule's other half.** §0.3 defines "agreed"
and this corpus cannot exercise every shape it names. Measured on
`dev`:

| Document | Its line, in brief | Verdict |
|---|---|---|
| ENS-CONV-001 | "not implementation-ready", OQ gates | NOT — blocked |
| ENS-PDP-001 | "only after the open … decisions in §16" | NOT — unresolvable |
| ENS-REVIEWS-001 | `Adopted` for a named scope | AGREED (§0.2) |
| ENS-BKG-001 | authorised after review and merge | AGREED |
| ENS-BOOKING-002 | ready and adoption-required at once | NOT — contradictory |

ENS-CONV-001 is the document agabuza/ensans-storefront#105 was built
against (§2.1). ENS-REVIEWS-001 is the one #71 was built against: it is
agreed on the word, so #71's defect was guard 1's and not guard 2's —
the two guards are independent and this is the case that shows why both
are needed. ENS-BOOKING-002's reading is taken from §0.3's own table
rather than re-derived.

### 5.6 The two overrides, both recorded, neither inferable

They take two forms because they are exercised at two different
moments (OD-GSP-FREEZE-001-006).

**Guard 1: `GSP_SPEC_FREEZE_OVERRIDE`.** The override that exists is
ENS-WORKFLOW-001 §2.2's, and §2.2 is unambiguous about who holds it:
"Only the operator may waive FR-002 … An agent MUST NOT invoke this
override, infer it, or act as though it had been given." So the
mechanism is an environment variable the operator sets by hand, and
three rules make it honest:

1. **It must carry a date.** A value with no `YYYY-MM-DD` in it is
   refused with the same exit 6 — §2.2 requires the record to state
   "that the operator directed it, and the date", and a variable that
   cannot carry the date cannot carry the record.
2. **It is spent against one head sha.** The spend is written to the
   per-PR case file (ENS-GSP-CONT-001 FR-006) as the pair
   `(head sha, value)`. A later push moves the head, the spend no
   longer matches, and the guard refuses again. This is the rule
   agabuza/ensans-storefront#71 needed: one sentence in a PR body
   licensed six amendments across four rounds (§2.1).
3. **It is recorded whether or not anyone reads the terminal.** One
   `incident` row of kind `spec-freeze-override` carries the value,
   the PR, the branch, the boundary commit and every path it let
   through, so `gsp incidents` and §9's count can find it later.

**Guard 2: `GSP_SPEC_AGREED_OVERRIDE`.** `gsp build` runs before any
pull request exists, so there is no body to record a direction in.
ENS-WORKFLOW-001 §4.5 already says what the artifact is — the owner
"may direct a unit to proceed ahead of a gate the workflow would
otherwise hold it behind — a §0.4 row, a sibling amendment, an
unagreed status line. The direction is recorded". So the variable does
not carry the direction; it **names a decision record** that does, and
the record MUST satisfy all of:

- it resolves on `origin/<base>` — i.e. it is merged, which under H-05
  means the owner merged it;
- its `status:` is `accepted`;
- its `decided_by:` begins with `owner`;
- its `scope:` names the specification's id.

An agent cannot forge one: forging it means opening a PR and having the
owner merge it, which is the approval the override is meant to
represent. The record's id and date then go into the `entry` parameter
the implementer receives, replacing `bin/gsp:6699`'s constant, so
§3.2's `Entry:` line in the PR body is generated from the record rather
than asserted.

**Both variables, and both guards.** `gsp` never sets either variable
itself, in any arm or any profile it writes. `gate_env_mode()` already
strips `GSP_*` for this repository before a gate runs
(`bin/gsp:6684-6699`), so neither can leak into a gate. Each is
documented in `gsp help`'s env block in the ENS-GSP-GATES-001 FR-017
form, with "no default" stated, because a default would be gsp granting
itself the gate.

### 5.7 What neither guard does

- Neither edits a specification, opens a PR, posts a comment, or
  pushes. A refusal is an exit code, a message and one incident row.
- Neither calls a model. Both are pure functions of git state, the
  corpus and two environment variables.
- Neither blocks a specification PR. `specpr`, `specreview`,
  `specloop` and `define` are untouched (§5.3).
- Guard 2 does not judge subject matter: not whether the unit falls
  inside a scoped adoption, not whether the document governs the unit
  at all (`recipes/route.yaml` step 0 keeps that), not whether the
  specification is any good.
- Neither merges anything, ever (H-05, M-01).

## 6. Alternatives considered

One block per option: the option, why it was rejected, and who rejected
it. Blocks rather than a table because H-01 bounds every line at 80
columns and a three-column table of reasons cannot hold one.
`Rejected by owner` is used only where the problem statement itself
states the call, which is an accepted record;
`Rejected by drafter (proposed)` is a delegated call the owner may
still reverse (ENS-WORKFLOW-001 FR-020);
`Rejected by drafter, accepted by owner` marks a conclusion reached
under a delegated call the owner has since reviewed and left standing,
named by the record's id and its `accepted` date — distinct from
`Rejected by owner`, which names a call the problem statement made
directly. No rejection here is attributed to a named person or to a
maintainer.

**Ask a model whether the PR amends a specification.**
*Rejected by owner* — the problem statement asks for "two mechanical
guards inside gsp (no model call to decide either)". It is also the
status quo: `recipes/pr-review.yaml:240` already makes an
un-overridden amendment a BLOCKER, and it did not fire on
agabuza/ensans-storefront#71 or on agabuza/goose-config#152 (§3.1).

**Ask a model whether the specification is agreed.**
*Rejected by owner* — same clause. `recipes/route.yaml:66-87` is that
model call today, escalated to the cloud tier because an 8B model gets
§0.3 wrong (`bin/gsp:11087`), and `gsp build` does not reach it at all
(§2.4).

**Decide guard 1 from the pull request's net file list.**
*Rejected by drafter, accepted by owner* — OD-GSP-FREEZE-001-001,
`accepted` 2026-11-19, in session; the owner's reversal changed how the
range is walked (§5.1), not this conclusion. The net list
cannot tell ENS-WORKFLOW-001 §2 step 5's legal two-push shape from
FR-002's illegal one-push shape, because both show `specs/` in the
list. It also understates volume: #71's single changed specification
at +22/−16 was six commits (§2.1).

**Decide the boundary from commit message prefixes — `spec(` against
`feat(`.**
*Rejected by drafter, accepted by owner* — OD-GSP-FREEZE-001-001,
`accepted` 2026-11-19, in session; unaffected by the owner's reversal
of the range (§5.1). A prefix is
a convention, not a fact about the tree. #71's
`8e9c7dd2a00c refine reviews rail visual experience` amended a
specification under no prefix at all.

**Freeze every path under `specs/`, with no exceptions.**
*Rejected by drafter (proposed)* — OD-GSP-FREEZE-001-002. It would
hard-stop three of the eight implementation PRs in §2.2 over
`gsp state write` output, and it would refuse a storefront PR that is
satisfying a specification's own screenshot requirement
(`4869aceed540`, §5.2). A guard that refuses correct work is a guard
that gets switched off.

**Decide whether editing a decision record is frozen by reading that
record's own `status:` field.**
*Rejected by drafter (proposed)* — OD-GSP-FREEZE-001-002. The verdict
would depend on the value the offending commit is changing, and
agabuza/goose-config#152 changed exactly that field, from `proposed`
to `accepted`, inside the implementation PR (§2.2). The git status
letter is the fact the commit cannot rewrite.

**Exempt `specs/**/mocks/**` alongside `specs/**/qa/**`.**
*Rejected by drafter (proposed)* — OD-GSP-FREEZE-001-002. The two look
alike and are not. The storefront's mocks were created by
specification commits (`4150ff20c60c`, `6a21f05ac9ae`), its QA
screenshots by an implementation commit discharging a named FR
(`4869aceed540`). A mock is drafted with the document; an
implementation PR writing one is the defect.

**Require "agreed" to mean `Adopted` and nothing else.**
*Rejected by owner* — the problem statement requires a rule that "must
NOT break the current corpus" and names the `Proposed — … may begin
once this specification merges` form explicitly. Fifteen of this
corpus's nineteen agreed documents — including this one, now `Accepted`
— are `Proposed` or `Accepted`, not `Adopted` (§5.5).

**Treat "once this specification merges" as an unresolved blocker.**
*Rejected by owner* — OD-GSP-FREEZE-001-008. The problem statement
names ENS-GSP-HARD-001 as a document that "was just built from via
PR #162 -> #163", and that is its exact phrasing. Under H-05 only
the owner can have merged it, so the condition is discharged by the
merge step 0 has already established.

**Amend all twenty status lines into one machine-readable field.**
*Rejected by drafter (proposed)* — twenty specification PRs before the
guard can ship, and ENS-WORKFLOW-001 §0.3 is the authority on the
vocabulary, so inventing a field is the H-06 change this unit must not
make. The corpus's lines are already evaluable (§5.5); what was
missing was the evaluator.

**Add a `Machine-status:` header beside `Status:`.**
*Rejected by drafter (proposed)* — two sources of truth for one fact,
and §0.3 is explicit that "the authority is always the document's own
status line". A second header drifts from the first, and the drift is
silent.

**Add a `gsp freeze <pr>` subcommand so an operator can ask in
advance.**
*Rejected by drafter (proposed)* — `python3 libexec/gsp-freeze diff
--main . --base dev --head <branch>` already answers it and is what
`tests/freeze` drives. A subcommand costs a `gsp help` row, a
`SUBCMD_USAGE` entry, a `subcmd_help` arm, a `tests/prguard` case and
a name the operator skill's check 1 must know, for no capability the
helper lacks.

**Express guard 1 as an entry in `GSP_GATES`.**
*Rejected by drafter (proposed)* — `run_gates()` receives a directory
and a label, copies the tree with `tar --exclude=./.git`, and strips
`GSP_*` for this repository. There is no base ref, no branch and no
history inside a gate work directory (§3.3).

**Enforce guard 1 in `.github/workflows/gate.yml` over the pull
request it is running on.**
*Rejected by drafter (proposed)* — OD-GSP-FREEZE-001-005.
`actions/checkout@v4` at its default depth gives the merge result and
one commit, so §5.1's per-commit history is absent; ENS-GSP-GATES-001
FR-024 pins the workflow's network use; and it would gate the
orchestrator repository's own PRs rather than the implementation PRs
the orchestrator drives in `$GSP_MAIN`. The owner may ask for the
widening; §4 records it as a follow-up.

**Make guard 2's override a free-text reason in an environment
variable.**
*Rejected by drafter (proposed)* — OD-GSP-FREEZE-001-006. `gsp build`
runs before any pull request exists, so a free-text reason is recorded
nowhere at all. ENS-WORKFLOW-001 §4.5 requires the direction
*recorded*, and a merged record is the only artifact an agent cannot
produce for itself (H-05).

**Make guard 1's override good for the whole pull request.**
*Rejected by drafter (proposed)* — OD-GSP-FREEZE-001-006. That is
precisely what agabuza/ensans-storefront#71 had, in prose, in its own
body: one recorded deviation, then five further amendments travelling
under it across four rounds (§2.1).

**Warn and continue instead of refusing.**
*Rejected by owner* — the problem statement says a touched
specification "is a hard stop" and that a non-agreed build "stops
before any model call". A warning in an unattended overnight lane is a
line of log nobody reads before the cloud rungs are spent.

## 7. Risks and failure modes

One block per risk: what breaks, who or what notices it, and either the
mitigation or the decision that accepts it. "Nobody notices" is used
where it is the truth.

**§5.4's clause markers miss a phrasing a future status line uses, and
a non-agreed specification passes.**
*Noticed by:* nobody, until a PR has been built against a contract
nobody agreed — which is the §2.1 failure, unchanged.
*Mitigation:* `tests/freeze` pins all twenty-one real goose-config
status blocks and the five storefront shapes of §5.5 as fixtures with
their expected classes (§8.6), so a corpus change that moves a verdict
turns the H-01 gate red. The markers live in one declared table at the
top of the helper, not scattered through its code, so the fixture that
fails names the table row to extend.

**The markers over-match, and an agreed specification is refused.**
*Noticed by:* the operator, immediately, at exit 6.
*Mitigation:* the refusal prints the clause it read and the class it
assigned, so the fix is one spec PR amending that one line — and
`GSP_SPEC_AGREED_OVERRIDE` is the recorded escape in the meantime
(§5.6).

**An operator exports `GSP_SPEC_FREEZE_OVERRIDE` in a shell profile
and silently disables guard 1 for every lane on that host.**
*Noticed by:* nobody. This is the honest answer and it is the general
weakness of an environment-variable override.
*Mitigation, partial:* the single-use-per-head-sha rule (§5.6) bounds
the blast radius to one head per push rather than a whole session, and
one `spec-freeze-override` incident row is written per use, so §9's
count finds it even when no human read the terminal. The residual risk
is accepted: §2.2 gives the waiver to the operator and an agent must
not infer it, which leaves no mechanism that is both available to a
human at a keyboard and unavailable to a profile.

**`origin/<base>` is stale in `$MAIN`, so the merge base is wrong and
the range includes commits already on the base.**
*Noticed by:* the operator, as a refusal naming commits they recognise
as merged.
*Mitigation:* FR-008 fetches the base and the PR branch before
computing the range, and a fetch that fails is a refusal naming the
fetch — never a silent pass.

**The boundary rule misreads a branch whose first commit is a revert,
a lockfile bump or a `.gitignore` line.**
*Noticed by:* the operator, at a refusal naming a specification commit
that was legitimately part of a step-1 push.
*Mitigation:* `OD-GSP-FREEZE-001-001` (`accepted`, 2026-11-19, in
session) names this exact shape — a revert, a lockfile bump or a
`.gitignore` line as the first commit outside `specs/` — as its own
`revisit_when`; the 2026-11-19 reversal settled the range's merge
handling and left this trigger open. §5.6's override is the route
until it fires.

**A hand-edited `specs/state/*.md` passes because its generator header
was left in place.**
*Noticed by:* `gsp state check` and `tests/corpus`'s FR-007 case,
which re-render and compare.
*Accepted:* §5.2 deliberately does not duplicate `gsp state check`.
Two mechanisms for one fact disagree eventually, and the one that
already exists owns it (ENS-GSP-CORPUS-001 FR-007).

**A new directory appears under `specs/` and is neither frozen nor
exempt, so an implementation PR may write it.**
*Noticed by:* nobody.
*Accepted and stated:* §5.2 makes an unknown path under `specs/`
unfrozen by default. Freezing paths the corpus has not got is how a
guard acquires the false positive nobody predicted, and the cost of
this choice is bounded by the fact that a normative document is a
`.md` file under `specs/features/` or `specs/platform/`, which
`governing_specs()` already matches.

**Guard 2 passes a document that is `Adopted` for a scope the unit
falls outside.**
*Noticed by:* the router, at `recipes/route.yaml` step 0 and A1, and
the reviewer.
*By design:* §0.2 leaves scope-matching to them, because it is a
judgement about subject matter. ENS-REVIEWS-001 is exactly this shape
and is the document agabuza/ensans-storefront#71 was built against,
whose defect was guard 1's. That is the case showing the two guards
are independent (§5.5).

**The guard refuses mid-way through an unattended overnight lane and
the lane stops.**
*Noticed by:* the operator, in the morning, at exit 6 and an incident
row.
*Intended:* the alternative is the lane spending cloud rungs against a
moving or unagreed contract, which is the waste issue #45 was opened
about. Exit 6 is a distinct code precisely so a wrapper can tell a
freeze refusal from a transient failure and not retry it.

**The seven call sites drift: a new PR-driving arm is added and nobody
wires the guard into it.**
*Noticed by:* `tests/freeze`'s completeness case.
*Mitigation:* FR-009 and §8.6 put the arm list in the test the way
`tests/prguard`'s `PG_CMDS` holds the PR-taking subcommands — "this
list IS the completeness check, so a PR-taking subcommand missing from
it is the defect, not an omission in a test" (`tests/prguard:47-52`).

**`libexec/gsp-freeze` is missing or unparseable on an installed host,
and the guard silently passes.**
*Noticed by:* nobody — which is the worst failure in this document.
*Mitigation:* FR-007 makes a missing or unparseable helper a refusal
naming the install step, never a pass. The precedent is
ENS-GSP-METRICS-001 FR-020: "a check that passes because its rules
could not be read is worse than no check".

**`entry` becomes honest, and something downstream depended on the old
constant string.**
*Noticed by:* `tests/freeze` and the first `gsp impl` run.
*Mitigation:* FR-016 keeps the parameter's shape — one line naming the
route — and changes only its content. No recipe parses it; `impl.yaml`
interpolates it into the prompt as `{{ entry }}`.

**An amendment is genuinely needed mid-implementation and the operator
does not know an override exists.**
*Noticed by:* the operator, from the refusal itself.
*Mitigation:* §5.3's message prints `gsp specpr` with its argument
list, ENS-WORKFLOW-001 §4.3 as the other route, and the override with
the exact form it requires. A refusal that does not say what to do
next is a refusal that gets worked around.

## 8. Functional requirements

### 8.1 The helper: `libexec/gsp-freeze`

| ID | Requirement |
|---|---|
| **FR-001** | A new `libexec/gsp-freeze`, Python, stdlib only, 755. |
| **FR-002** | `diff` classifies a branch's commits against the set. |
| **FR-003** | The frozen set and the allowed area are declared data. |
| **FR-004** | `agreed` scores one status block plus its records. |
| **FR-005** | The clause markers are one declared table. |
| **FR-006** | Both modes print machine-readable lines and exit 0/2. |
| **FR-007** | A helper that cannot read its rules refuses, never passes. |
| **FR-028** | `agreed()`'s one scratch directory is a context manager. |

**FR-001.** The repository gains exactly one new file under
`libexec/`, mode 755, importing only the standard library, in the shape
`libexec/gsp-asbuilt` and `libexec/gsp-quota` already use: a
`subcommand`-style `argparse` front end, `git` invoked through
`subprocess` against an explicit `--main <dir>`, and no network call of
any kind. It never writes a file, never calls `gh` and never calls
`goose`.
*Acceptance:* `tests/freeze` asserts the file's mode is 755, that
`python3 -c 'import ...'` of its module list touches nothing outside
the standard library, and that a full run with `gh` and `goose` shimmed
to append-and-fail leaves both shim logs empty.

**FR-002.** `gsp-freeze diff --main <dir> --base <ref> --head <ref>`
computes the range of §5.1 — `git rev-list --no-merges --reverse
origin/<base>..<head>`, with each commit's changed paths read by
`git show --name-status --format=` or an equivalent per-commit call —
and separately diffs every merge commit reachable from `<head>` and
not from `origin/<base>` — found with `git rev-list --merges --reverse
origin/<base>..<head>` — against its first parent for an evil merge,
then prints one tab-separated line per violation:

```text
<class>\t<commit>\t<path>
```

`<class>` is `mixed`, `late` or `evil-merge` exactly as §5.1 defines
them. A `boundary\t<commit>` line is printed before the violations, or
`boundary\tnone` where no commit in the range touches a path outside
`specs/`. Order is commit order, then path order inside a commit, with
every `evil-merge` line printed last, after the range's own
violations, because it names a commit the range itself excludes.
*Acceptance:* `tests/freeze` builds the eight branch shapes §5.1's last
table names as fixture repositories and asserts the exact line set for
each, including that a `Merge origin/<base>` carrying nothing of its
own yields none, that the spec-then-code shape yields none, and that a
feature-to-feature merge whose non-first parent carries a `specs/`
edit yields exactly one `late` line naming that parent's commit.

**FR-003.** The frozen set and the allowed area are **declared data at
the top of the helper**, one entry per rule, not expressions buried in
a function: the four frozen classes of §5.1 and the three allowed
areas of §5.2. The governing-document expressions are the four of
`governing_specs()` (`bin/gsp:6064-6069`) and are not varied.
*Acceptance:* `tests/freeze` extracts `governing_specs()` from
`bin/gsp` with `sed`, as `tests/corpus` already does, runs both it and
the helper's classifier over one shared list of 30 paths covering every
class, and asserts the two agree on every path they both claim to
decide. It also asserts `specs/state/queue.columns` is frozen,
`specs/state/queue.md` with its header is allowed, the same file with
the header removed is frozen, an `A` under `decisions/` is allowed, an
`M` under `decisions/` is frozen, `specs/x/qa/d/a.png` is allowed and
`specs/x/mocks/m.html` is frozen.

**FR-004.** `gsp-freeze agreed --main <dir> --base <ref> --spec <path>`
reads the document at `<base>:<path>`, extracts the status block with
`status_block()` (FR-027's bullet rule), applies §5.4's five steps
including the record lookup, and prints one line:

```text
<verdict>\t<class>\t<the clause relied on>
```

`<verdict>` is `agreed` or `not-agreed`; `<class>` is one of
`adopted`, `authorised`, `blocked`, `unresolvable`, `contradictory`,
`bare`, `retired`, `undefined`. The record lookup resolves a record id
to its file under `<spec dir>/decisions/` first and then anywhere under
`specs/`, reading `status` through
`libexec/gsp-spec-index`'s `index_record()` and `state_map()`
(§3.2); it defines no second status mapping.
*Acceptance:* `tests/freeze` drives `agreed` over a fixture corpus
carrying all twenty-one goose-config status blocks of §5.5 verbatim
and the five storefront shapes, with the matching record files, and
asserts the verdict and the class of every one. The nineteen AGREED
rows and the two NOT rows are asserted individually, by id, so a
later corpus change cannot silently flip one.

**FR-005.** The implementation markers, the merge/deploy exclusions,
the drafting exclusion, the blocker markers and the self-resolving
conditions of §5.4 steps 2 and 3 are **one declared table** with one
row per marker, each row carrying the marker and the clause class it
assigns. Nothing matches by a regular expression written inline.
*Acceptance:* `tests/freeze` asserts the table is reachable as data
(the suite reads it and iterates it), that every marker §5.4 names
appears in it, and that removing any one row changes at least one
fixture verdict — so no row is dead.

**FR-006.** Both modes exit **0** when there is nothing to refuse and
**2** when there is, and reserve **1** for a usage or environment
error: a bad flag, an unreadable `--main`, a ref that does not resolve,
a `--spec` not present at `<base>`. Nothing is printed to stdout on an
exit 1.
*Acceptance:* `tests/freeze` asserts each exit status with a case for
each, and asserts stdout is empty on every exit 1.

**FR-007.** `bin/gsp` resolves the helper the way it resolves
`gsp-quota` — `$GSP_LIBEXEC_DIR` first, then `~/.local/libexec`, then
the repository's `libexec/` — and a helper that is **missing, not
executable, or exits 1** is a refusal (§8.2 FR-010, §8.3 FR-013),
never a pass. The message names the install step.
*Acceptance:* `tests/freeze` runs each guarded arm with the helper
path pointed at a non-existent file, at a non-executable file and at a
script that exits 1, and asserts all three refuse, that the message
names `INSTALL.md` or `sync-goose-config`, and that no model call and
no clone happened.

**FR-028.** `agreed()`'s one temporary-directory call site —
`Records.__init__`'s `self.tmp = tempfile.mkdtemp(...)`, the single
creation site issue #334 names — becomes a
`tempfile.TemporaryDirectory()` context manager scoped to `agreed()`'s
own call, in place of `mkdtemp()` with no matching removal. `diff`
builds no `Records` and has no scratch directory to leak; this
requirement names the one call site that has one, not an open-ended
"every temporary directory", because a second one does not exist
today. The directory MUST be gone whichever of `agreed()`'s three
exits is taken: a verdict returned to `main_agreed` (exit 0 or 2), or
an exception that unwinds past `Records` uncaught by `main()`'s own
`except Env` (exit 1). A context manager already gives this on all
three paths, so no bespoke `try`/`finally` is written to get it.
*Acceptance:* `tests/freeze` points `TMPDIR` at one empty directory
and runs `gsp-freeze agreed` twice, covering the two ways the
clean-up path is reached: once over a fixture that returns a
verdict — `agreed` or `not-agreed`, either one leaves through the
same normal return — and once over one built so a record file
`Records._file` reads is not valid UTF-8 text — raising past
`agreed()` rather than returning a verdict — and asserts the
directory is empty after each of the two, including the second,
where `gsp-freeze` itself exits nonzero with no `gsp-freeze:`-prefixed
message.

### 8.2 Guard 1 in `bin/gsp`

| ID | Requirement |
|---|---|
| **FR-008** | `spec_freeze_guard <pr>` fetches, ranges and classifies. |
| **FR-009** | Seven arms call it; the test holds the list. |
| **FR-010** | The refusal is exit 6, with the route and the override. |
| **FR-011** | `build` and `impl` run it on the branch just pushed. |

**FR-008.** A new `spec_freeze_guard <pr>` in `bin/gsp` resolves the
PR's branch and base with one `gh pr view --json headRefName,baseRefName`
call, runs `git -C "$MAIN" fetch origin <base> <branch>`, and calls
`gsp-freeze diff`. A `gh` call that cannot answer and a `fetch` that
fails are each a refusal naming what failed — the fail-safe rule
`bin/gsp`'s GitHub section already states ("fail SAFE - never cheap").
*Acceptance:* `tests/freeze` drives the function with a `gh` shim
returning a branch and base, a fixture `$MAIN`, and asserts: the range
computed matches FR-002's; one `gh` call, not two; and that a `gh` shim
exiting non-zero and a `fetch` against a missing remote each refuse
rather than pass.

**FR-009.** Seven arms call `spec_freeze_guard` as their first
model-free statement after `subcmd_help`/`need_pr` and before any
clone, worktree, `quota_lane_gate`, `gh pr view` of the body or model
call: `review`, `fix`, `loop`, `ready`, `wfcheck`, and — per FR-011 —
`build` and `impl`. `loop` calls it once, before iteration 1, not once
per iteration. It is called in **no** specification-side arm:
`specpr`, `specreview`, `specloop`, `define`, `crosscheck`, `verify`,
`asbuilt`, `paraphrase`.
*Acceptance:* `tests/freeze` holds the seven-arm list as a literal
array, the way `tests/prguard` holds `PG_CMDS`, and for each arm
asserts a violating fixture refuses with exit 6 before any file is
written to a throw-away `$GSP_CACHE` and before the `goose` shim is
reached. It holds the eight specification-side arms as a second array
and asserts each runs the guard **not at all**, by asserting a
violating fixture does not refuse. A PR-driving arm absent from the
first array is the defect, not an omission in the test.

**FR-010.** A refusal exits **6** and prints, in order: one line per
violation as `<class>  <short sha>  <path>`; the boundary commit and
what it means; ENS-WORKFLOW-001 FR-002 named as the rule; `gsp specpr`
with its argument list and §4.3 as the two routes
(ENS-GSP-ASBUILT-001 §0.1's two routes, no third); and
`GSP_SPEC_FREEZE_OVERRIDE` with its required form and its single-use
rule. One `incident` row of kind `spec-freeze-stop` is written,
carrying the PR, the branch, the class counts and the first offending
path.
*Acceptance:* `tests/freeze` asserts the exit status is 6 and not 1,
2, 3, 4 or 5; that the message names `gsp specpr`, `FR-002` and
`GSP_SPEC_FREEZE_OVERRIDE`; that it does **not** name a third route;
and that `incidents.log` gains exactly one `spec-freeze-stop` row with
the PR in its correlation column.

**FR-011.** In `build`, the guard runs after the implementer's push
has been confirmed and the PR number resolved — immediately before the
first `"$0" review` of the loop — so an implementer that edited
`specs/` despite `recipes/impl.yaml:94` is caught before a review round
is paid for. In `impl`, it runs after the `goose_run impl` call
returns, against the branch the arm was given, and is skipped with a
printed note where no PR exists yet (an `impl` that pushed nothing has
nothing to classify).
*Acceptance:* `tests/freeze` drives `build`'s loop with a `goose` shim
that commits an edit to a governing specification and pushes, and
asserts the run halts at exit 6 before the review clone exists; and
drives `impl` with a shim that pushes nothing and asserts the note is
printed and the arm exits 0.

### 8.3 Guard 2 in `bin/gsp`

| ID | Requirement |
|---|---|
| **FR-012** | `spec_agreed_guard <spec> <base>` runs before the lane. |
| **FR-013** | `build` and `build-pr` call it; `impl` and `feature` too. |
| **FR-014** | The refusal is exit 6 and quotes the clause it read. |
| **FR-015** | A corpus regression case derives its rows from the index. |
| **FR-016** | The `entry` parameter is built, not asserted. |
| **FR-027** | `status_block` reads the bullets after the lead sentence. |
| **FR-029** | A labelled blocker naming a different unit does not contradict. |

**FR-012.** A new `spec_agreed_guard <repo-relative-spec> <base>` in
`bin/gsp` calls `gsp-freeze agreed` against `origin/<base>` and
returns its verdict. It reads no file from the caller's working tree
and no file from the implementation worktree.
*Acceptance:* `tests/freeze` asserts that a fixture whose working-tree
copy of the document is agreed and whose `origin/<base>` copy is not
refuses, and that the reverse passes — so the ref, not the tree, is
proved to be the subject.

**FR-013.** `build` calls it immediately after `find_spec_in_ref`
resolves `$rel` (`bin/gsp:10040`) — before `quota_lane_gate`, before
the worktree, before `gsp spec`, and before `goose_run impl`.
`build-pr` calls it after its merge-ancestor check and before
`exec "$0" build`, so a refusal costs one `gh` call and no worktree.
`impl` calls it after `resolve_spec` and `feature` calls it before the
router, both per OD-GSP-FREEZE-001-004.
*Acceptance:* `tests/freeze` asserts, for each of the four arms, that
a non-agreed fixture refuses with no worktree created, no file under a
throw-away `$GSP_CACHE`, and the `goose` shim never reached; and that
`build-pr`'s refusal happens after its merged-PR checks, so a
non-merged source PR still gets the older, more specific message.

**FR-014.** A refusal exits **6** and prints: the document, its id and
its version; the verdict class; the clause the helper relied on,
quoted; what would resolve it (the record id and its current status,
where the class is `blocked`); and `GSP_SPEC_AGREED_OVERRIDE` with the
four conditions of §5.6. One `incident` row of kind
`spec-agreed-stop` carries the id, the class and the record id. Where
the class is `contradictory` or `bare`, the message states that the
line is a defect in that document and its owner's to resolve, and
names `gsp specpr` — §0.3's instruction, not a reading of it.
*Acceptance:* `tests/freeze` asserts the exit status, that the message
quotes the clause verbatim from the fixture, that a `blocked` refusal
names the record and the word `proposed`, and that a `contradictory`
refusal does not offer a reading.

**FR-015.** The corpus regression case lists governing documents from
`libexec/gsp-spec-index`'s own index rather than a literal list or
count, classifies each over this repository's `specs/` at `HEAD`, and
requires only that every indexed document classifies without error —
not which verdict or class it gets. Agreed/not-agreed branch coverage
stays with FR-004's fixed fixture bank (§8.1), which already asserts
every verdict and class by id; this case would only duplicate it. A
spec PR adding a governing document needs no edit here.
*Acceptance:* `tests/freeze` asserts a corpus with one added document
passes unedited, that no document count appears in the suite's text,
and that every document the live index enumerates classifies without
raising.

**FR-016.** The `entry` parameter `build` hands the implementer
(`bin/gsp:6699`) is **built from the guard's result** and no longer a
constant. It states the class, the clause relied on, and — where
§5.6's override was used — the override record's id and date, in one
line, so ENS-WORKFLOW-001 §3.2's `Entry:` line in the PR body is
generated from a checked fact. `impl`'s default
(`bin/gsp:7451`) keeps its "asserted by the caller, not routed"
wording only where an explicit fourth argument was supplied; otherwise
it too is built.
*Acceptance:* `tests/freeze` asserts the string
`"step 5 - the specification is merged and agreed"` appears nowhere in
`bin/gsp`, and that a passing fixture's `entry` parameter names the
class and quotes the clause, captured from the `goose` shim's
arguments.

**FR-027.** `status_block` includes the bullet list that immediately
follows the Status lead sentence, even across one blank line,
wherever it is read; a refusal under FR-014 names this rule in one
line, so a missed-bullet `not-agreed` verdict is traceable.
*Acceptance:* `tests/freeze` asserts a Status written as a lead
sentence, one blank line, then bullets classifies by its bullets'
content, and that a resulting refusal message states the
bullet-inclusion rule in one line.

**FR-029.** §5.4 step 2's clause classifier gains a third exclusion
(`OD-GSP-FREEZE-001-011`): once every clause in the block is
classified, a clause's **label** — the bold (`**…**`) or
backtick-quoted text, if any, opening it before any other character,
markup stripped, compared case-insensitively — is read against every
other clause's label in the same block. Where at least one
authorisation clause in the block carries a label, a blocker clause
that also carries a label is reclassified **out of scope** when its
label matches none of those authorisation labels, so it is never
placed beside an authorisation for step 4's `contradictory` row and
never tested for resolution under step 3. A blocker clause with no
label, and every clause in a block where no authorisation carries a
label, is unaffected: step 4's existing rows are reached exactly as
they were before this requirement. This is the house's "partly in
force" shape — a lead clause that authorises one named, labelled unit
and a bullet that truthfully reports a different, labelled unit as
not yet authorised or still blocked — read as buildable rather than
`not-agreed / contradictory`.
*Acceptance:* `tests/freeze` asserts two generic fixtures: a block
whose labelled authorisation and labelled blocker name the same unit
still scores `not-agreed / contradictory`, and a block whose labelled
blocker names a unit other than the block's one labelled authorisation
scores `agreed`, with the blocked bullet's own clause nowhere in the
verdict's relied-on clause. Every one of FR-004's twenty-one existing
status-block fixtures keeps its asserted verdict unchanged, since none
of them carries a labelled clause.

### 8.4 The two overrides, and what each records

| ID | Requirement |
|---|---|
| **FR-017** | `GSP_SPEC_FREEZE_OVERRIDE` needs a date and one head sha. |
| **FR-018** | `GSP_SPEC_AGREED_OVERRIDE` names a merged owner record. |
| **FR-019** | `gsp` never sets either; both are stripped from gates. |

**FR-017.** `GSP_SPEC_FREEZE_OVERRIDE`, when set to a non-empty value,
waives guard 1 for one head sha, and only when the value contains a
`YYYY-MM-DD` date. A value without one refuses with exit 6 and a
message quoting §2.2's requirement to state the direction and the
date. On a successful waiver the pair `(head sha, value)` is appended
to the PR's case file (ENS-GSP-CONT-001 FR-006) and one
`spec-freeze-override` incident is written (§5.6); a subsequent run
whose head sha does not match the recorded pair refuses again. No
value of this variable waives guard 2.
*Acceptance:* `tests/freeze` asserts: a dateless value refuses and
names §2.2; a dated value permits and writes the case-file pair and
the incident; a second run at the same head permits without a second
incident; a run after a new commit refuses; and that the variable set
during a guard-2 fixture changes nothing.

**FR-018.** `GSP_SPEC_AGREED_OVERRIDE`, when set, names a decision
record id. The guard waives guard 2 only when the record resolves at
`origin/<base>`, its `status:` is `accepted`, its `decided_by:` begins
with `owner`, and its `scope:` contains the specification's id. Each
failed condition is a distinct refusal message naming which one
failed. The accepted record's id and date go into FR-016's `entry`
line, and one `spec-agreed-override` incident is written. No value of
this variable waives guard 1.
*Acceptance:* `tests/freeze` asserts one case per condition — absent
at the base, `proposed`, `decided_by: drafter`, `scope:` naming a
different id — each refusing with its own message; the all-conditions
case permitting; the `entry` line carrying the id and date; and the
variable set during a guard-1 fixture changing nothing.

**FR-019.** No arm, function or profile in `bin/gsp` or under
`recipes/` sets, exports or defaults either variable, and
`gate_env_mode()`'s `clean` mode (`bin/gsp:6684-6699`) already removes
them before a gate runs. Both are documented in `gsp help`'s env block
with "no default" stated explicitly, in the ENS-GSP-GATES-001 FR-017
form.
*Acceptance:* `tests/freeze` greps `bin/gsp`, `recipes/` and
`skills/` for an assignment or `export` of either name and asserts
there is none; and asserts a gate run under `clean` sees neither
variable in its environment.

### 8.5 The documentation surfaces

| ID | Requirement |
|---|---|
| **FR-020** | Two `gsp help` env lines, in the FR-017 form. |
| **FR-021** | One root `docs/REFERENCE.md` section and one table row. |
| **FR-022** | One `install-manifest.txt` line and its `INSTALL.md` line. |
| **FR-023** | One operator-skill pointer row, with no default in it. |

**FR-020.** `gsp help`'s env block gains exactly two lines,
`GSP_SPEC_FREEZE_OVERRIDE` and `GSP_SPEC_AGREED_OVERRIDE`, each
stating what it does, what form its value takes and that it has no
default, in the form ENS-GSP-GATES-001 FR-017 requires of every new
variable. No other `gsp help` text changes, and no new command row is
added (§4).
*Acceptance:* `tests/freeze` asserts `gsp help` names both variables
and the words "no default" beside each, and that the command table
gained no row.

**FR-021.** The root `docs/REFERENCE.md` gains one section, placed with
the other operator sections, stating what each guard refuses, where it
runs, the exit code, the two routes a refusal prints, and the two
overrides and their recorded form. One row goes into the command table
that already carries `gsp review` — naming the guards as a property of
those commands, not as a command of their own. Nothing else in that
file is touched: ENS-GSP-CORPUS-001 §0.3 reserves its restructuring
for a later unit, ENS-GSP-README-001 (§9 step 2 of it is this
amendment).
*Acceptance:* `tests/freeze` asserts the section exists and names both
variables and exit 6, and that the diff against `origin/main` touches
no other `docs/REFERENCE.md` heading.

**FR-022.** `install-manifest.txt` gains `libexec/gsp-freeze` in its
sorted position and `INSTALL.md` the matching
`install -Dm755 libexec/gsp-freeze ~/.local/libexec/gsp-freeze` line.
ENS-GSP-INSTALL-001 needs no amendment: its destination mapping is
already mechanical over `libexec/<name>` and its mode rule already
yields 755 for a path that is neither `.md` nor `.json`.
*Acceptance:* `tests/install`'s FR-008 checker passes unchanged, and
`tests/freeze` asserts the installed helper resolves in the order
FR-007 fixes.

**FR-023.** `skills/gsp-operator/references/pointers.md` gains one row
in its fact table: what to do when a lane stops at exit 6, pointing at
the two routes and naming the two variables. It carries no default
value and no flag list, because ENS-GSP-SKILL-001 FR-003 forbids
exactly that.
*Acceptance:* `tests/skill`'s FR-019 drift guard passes unchanged —
which it only does once both variables are read by `bin/gsp`, since
check 2 fails an unread `GSP_*` — and `tests/freeze` asserts the row
exists and names neither a flag nor a number other than the exit code.

### 8.6 Tests

| ID | Requirement |
|---|---|
| **FR-024** | One `tests/freeze`, sourced by `tests/run`, offline. |
| **FR-025** | The fixtures are the real branch shapes and status lines. |

**FR-024.** One new `tests/freeze`, sourced by `tests/run` beside the
existing suites, using `$tmp`, `$repo`, `fail()` and `ok()` from
`tests/run`. Every case is local: a throw-away `$GSP_CACHE` per
invocation, fixture git repositories built under `$tmp`, and `gh` and
`goose` shimmed to append to a file and fail, so a case that reaches
either is a failure and not a network call. No case reads the
operator's real cache or makes a model call.
*Acceptance:* `tests/run` exits 0 with the new suite sourced, the
`gh`/`goose` shim logs are asserted empty at the end of the suite, and
the suite's own first lines state the offline contract the way
`tests/prguard` and `tests/corpus` do.

**FR-025.** The fixture corpus is **this corpus and the storefront's,
as measured**, not invented text:

- the eight branch shapes of §5.1's last table, built as real git
  histories with the real commit orders — code-then-spec, spec-then-
  code, interleaved, merge-from-base-alone, feature-to-feature-merge-
  carrying-a-spec-edit, state-only, qa-only and clean;
- all twenty-one status blocks of §5.5's first table, verbatim, with
  the record files whose `status:` they depend on;
- the five storefront shapes of §5.5's second table, verbatim;
- one `mixed` commit, one added record, one modified record, one
  header-stripped state file, one `qa/` addition, one `mocks/`
  addition, and one evil-merge commit whose own diff against its first
  parent touches a frozen path neither parent independently carries.

*Acceptance:* `tests/freeze` carries each fixture as literal text in
the suite, so the file itself is the record of what was measured, and
each assertion names the document or the PR it came from in a comment.

### 8.7 Implementing-PR hand-off

| ID | Requirement |
|---|---|
| **FR-026** | What the implementing PR may not widen. |

**FR-026.** The implementing PR MUST NOT, without a further spec PR:
add a `gsp` subcommand; touch any file under `recipes/`; amend
ENS-WORKFLOW-001 or any document in `agabuza/ensans-storefront`; add a
path to §5.1's frozen set or §5.2's allowed area; add a third override;
change an exit code other than adding 6; widen
`.github/workflows/gate.yml`; or add a metric or a threshold. Where it
finds one of these necessary, that is ENS-WORKFLOW-001 FR-008 and the
unit returns to step 1.
*Acceptance:* `tests/freeze` asserts `git diff --name-only
origin/main...HEAD` on the implementing branch touches no path under
`recipes/` and no file under `.github/`, and that `gsp help`'s command
table is byte-identical to `origin/main`'s.

## 9. Success metric

Issue #45's "Done when" is "Zero spec re-amendments inside impl PRs",
and the problem statement adds "a build against a non-agreed
specification stops before any model call". Both are counted, and both
counts are produced by the helper this unit adds, so the metric needs
no new machinery.

**Guard 1.** Over the merged implementation PRs of a window, run
`gsp-freeze diff` against each branch's merge base and head and count
the branches with at least one `late` or `mixed` violation that no
`spec-freeze-override` incident covers. The baseline, measured for
§2.2, is **three of the eight** most recent merged `feat/*` PRs in
`agabuza/goose-config` (#158, #152, #122) plus
agabuza/ensans-storefront#71. The target is zero.

**Guard 2.** Count `spec-agreed-stop` incident rows against the number
of `impl` model calls in the same window. A stop is a success, not a
failure: the measure is that no `impl` call exists for a document the
guard would have refused. The baseline is
agabuza/ensans-storefront#105, where the refusal came from a model on
the second rung, after the clone and after the implementer had run.

**Where the threshold lives.** Not here. ENS-GSP-METRICS-001 §5.6 owns
checked-in thresholds and OD-GSP-METRICS-001-013 holds the real values
until two weekly snapshots exist. This section names the quantity and
its source; proposing a row is a later unit (§4).

## 10. Acceptance

1. `bash tests/run` is green, including the new `tests/freeze`, with
   no network and no model call (FR-024).
2. `tests/freeze`'s corpus regression case lists documents from the
   index and confirms every indexed document classifies without
   error (FR-015).
3. `ENS-GSP-HARD-001` scores `agreed`, `ENS-GSP-FREEZE-001` itself now
   scores `agreed` too, and `ENS-GSP-CHECK-001` scores
   `not-agreed / blocked`, which is the problem statement's
   must-not-break test and its must-refuse test in one case (§5.5).
4. Each of the seven guarded arms refuses a violating fixture at exit
   6 before any worktree, clone, `quota_lane_gate` or model call, and
   each of the eight specification-side arms does not (FR-009).
5. Each of the four guard-2 arms refuses a non-agreed fixture before
   any model call (FR-013).
6. Neither override can be exercised without its recorded artifact: a
   dated operator direction spent on one head sha (FR-017), or a
   merged, `accepted`, owner-decided record naming the id (FR-018).
7. The string `"step 5 - the specification is merged and agreed"`
   appears nowhere in `bin/gsp` (FR-016).
8. No file under `recipes/`, no file under `.github/`, and no document
   in `agabuza/ensans-storefront` is touched (FR-026, H-06).
9. A Status written as lead sentence, blank line, then bullets
   classifies by its bullets, and a refusal names the rule (FR-027).
10. Every hand-written line added is within 80 columns, every recipe
    still parses as YAML, and no file's mode changes except the new
    helper's 755 (H-01).
11. `sync-goose-config --check` is clean after an install, and
    `tests/install` and `tests/skill` pass unchanged (FR-022, FR-023).
12. This specification PR, and the implementing PR after it, are never
    self-merged (H-05, M-01).
13. `TMPDIR` is empty after `gsp-freeze agreed` returns a verdict and
    after it raises unhandled, checked over the same fixture directory
    for a verdict call (either `agreed` or `not-agreed`) and an
    unhandled-error call (FR-028).
14. A block whose labelled blocker and labelled authorisation name the
    same unit still scores `not-agreed / contradictory`; a block whose
    labelled blocker names a different unit than the block's one
    labelled authorisation scores `agreed`; and every one of FR-004's
    twenty-one existing fixtures keeps its asserted verdict unchanged
    (FR-029).
