# GSP Skeptic Lane — One Blocking Push-Back, Fresh Eyes, Every PR

**Specification ID:** ENS-GSP-SKEPTIC-001
**Status:** `Accepted` — `ENS-GSP-SKEPTIC-001-ADOPT` is `accepted`
(2026-11-27, `decisions/`); implementation may begin. The merge of
this specification PR remains the owner's act alone (constitution
H-05, ENS-WORKFLOW-001 §5).
The eleven records `-001` to `-005`, `-016`, `-019`, `-024`, `-026`,
`-032` and `-033` are `accepted` — `-001` to `-005` were stated by the
owner on 2026-11-20 in issue #171 and in this unit's problem
statement, `-016` was accepted by
the owner on 2026-11-22, `-019` was stated by the owner on 2026-11-26
(§2.7), and `-024` and `-026` were each narrowed and accepted by
the owner on 2026-11-28 (§5.13) — `-024` by the owner's
posted "go slimmer" answer and `-026` by the owner's own written
instruction to this PR, both taking effect on this PR's merge
(constitution H-07) — `-032` was accepted by the owner's issue
#216 request (2026-11-29), effective on this PR's merge (H-07) —
and `-033` was accepted by the owner's issue #215 request
(2026-11-29), same PR, same merge (H-07) — and none of the eleven
is reopened further here.
The twenty-one records `-006` to `-015`, `-017`, `-018`, `-021` to
`-023`, `-025` and `-027` to `-031` are delegated calls recorded
`proposed` at the defaults §5 is drafted to (ENS-WORKFLOW-001 FR-020);
none of the twenty-one gates anything, unlike `-016` (FR-031), `-024`
(FR-038), `-026` (FR-040), `-032` (FR-019, FR-033) and `-033`
(FR-033, FR-043), which do. The
owner's three binding requirements of 2026-11-25 are quoted where
they bind (§0.4, §5.13) and are not delegated calls.
**Version:** 1.3.17
**Date:** 2026-12-27
**Owners:** the repository owner — adoption, and any of the twenty-five
delegated calls of §0.4 they wish to reverse; no other approver.
**Governing and related specifications:** ENS-SDS-001 (normative
language, §0.1); ENS-WORKFLOW-001 (§2.3 the round budget, §2.6 decision
records, §4.1/§4.3/§4.5 the entry points, §5 the merge gate, FR-014 and
FR-020) — hardened here, never redefined (§0.2, constitution H-06);
the constitution's H-01, H-02, H-03, H-05, H-06 and P-01;
ENS-GSP-CORPUS-001 (FR-004 records, FR-006 registration, FR-007 the
generated `specs/state/` files, and `governing_specs()`, whose path
filter §5.2 reuses); ENS-GSP-SPECQ-001 (FR-012 check f's OWNER route,
§6.5's research-brief heading — the boundary FR-031 item 2 amended, as
that document's v1.0.4); ENS-GSP-INDEP-001 (FR-008 the closed
checking-role list, FR-009 the family partition, FR-020 the named
fallback rung — all three extended to name `skeptic` by FR-031 item 1,
as that document's v1.0.8);
ENS-GSP-FREEZE-001 (§5.4 the "agreed" stop this composes with, §5.1's
frozen set, which is why both amendments are specprs and not edits in
an implementing PR); ENS-GSP-VERD-001 (FR-010's capture scan, reused
through `extract_candidate`, with no amendment owed); ENS-GSP-CONT-001
(FR-001 the per-PR case file and FR-010's round cap, neither of which
this unit writes to; and FR-021's `classify_out` class vocabulary,
read back through `last_attempt_row` and reused by FR-047 to name a
wall-clock exhaustion rather than built as a second classifier);
ENS-GSP-GATES-001 (§4.11 FR-034 to FR-040, merged as that document's
v1.0.19: `gates_ensure` establishes a head's gate result once per
round, from CI or a local run, and its own FR-039 names this
document's `skeptic)` arm as the one consumer still owed a parameter —
met here as FR-046, not restated);
ENS-GSP-AMEND-001 (FR-011/FR-013 `gsp decide`,
the decision mechanism this reuses rather than replacing);
ENS-GSP-QUOTA-001 (FR-010 the lane gate this lane also takes);
ENS-GSP-HARD-001 (FR-005 `timeout_for`, FR-007 the turn floor, FR-010
the context limit); ENS-GSP-CALIB-001 (FR-005, the cohort the new role
joins); ENS-GSP-TELE-001 (FR-017 the correlation record);
ENS-GSP-SKILL-001 (FR-003 and FR-019, the operator skill and its drift
guard; and §0.7/§4.14 FR-022, the EGM brainstorm hand-off, which v1.2.0
reconciles with ask mode in this same PR — see §0.3 and FR-038);
ENS-GSP-INSTALL-001 (FR-001/FR-008 the install manifest);
ENS-GSP-PROV-001 (FR-003's two shell-appended PR-body lines and FR-005's
body grep — the one amendment ask mode owes, ordered as FR-031's third
follow-up, never edited here);
ENS-GSP-METRICS-001 (§5.6, where §9's metric's threshold row belongs).
**History:** see specs/changes/, newest v1.3.17

## 0. Document control and precedence

### 0.1 Normative language

MUST, MUST NOT, SHOULD, SHOULD NOT and MAY carry their ENS-SDS-001
meanings. A sentence without one of them is context, not a
requirement; every obligation this document creates sits in a §8 row.

### 0.2 Scope of authority

This document owns **one new `gsp` lane** — a command, a recipe, a
Python helper, its own resolution rules and the places the lane is
invoked from — and nothing else:

1. `gsp skeptic <pr>`, one bounded model run per PR head (§5.1 to
   §5.6);
2. the resolution rule for each verdict, and the one transient stop
   that exists only while a resolution is still running (§5.7, §5.10);
3. the seven lane call sites that run it automatically once a review
   loop reaches READY (§5.9);
4. `gsp skeptic --ask <brief>` — **ask mode**, the earliest of the
   three Skeptic points and the mandatory first step of every arm that
   starts new work from an owner brief, resolved by the same no-wait
   rule as every other verdict (§2.7, §5.13).

It leaves to others, explicitly:

- **Whether a finding blocks a round.** That is ENS-GSP-CONT-001 and
  ENS-GSP-VERD-001. The Skeptic produces no `findings[]` entry, no
  severity and no round. It never grades (§5.12).
- **What the spec reviewer checks.** That is ENS-GSP-SPECQ-001. This
  unit does not widen, narrow or re-grade checks a to f. The one
  sentence of FR-012 that became redundant was amended there by
  FR-031 item 2 (that document's v1.0.4) and is not edited here.
- **The checking-role list and the fallback-rung table.** Those are
  ENS-GSP-INDEP-001 FR-008 and FR-020, both closed. `skeptic` was
  added to them by FR-031 item 1, that document's v1.0.8, and
  `bin/gsp` already names `skeptic` in both `INDEP_CHECKING_ROLES`
  and `indep_fallback_vars` (PR #195, merged ahead of this unit's own
  implementing PR); FR-023 states what that means for `gsp skeptic`.
- **What "agreed" means, and the stop built on it.** That is
  ENS-WORKFLOW-001 §0.3 as mechanised by ENS-GSP-FREEZE-001 §5.4.
  §5.10 states how the two stops compose and their order; it adds no
  word to either.
- **Whether the owner merges.** Nothing here merges, gates a merge, or
  can be satisfied by an agent (H-05, M-01, ENS-WORKFLOW-001 §5). The
  stops refuse `gsp` commands, never a human with the merge button.
- **Any storefront process wording.** This lane applies to
  `agabuza/ensans-storefront` the moment it is installed, with no
  per-repository code and no change to ENS-WORKFLOW-001 (H-06,
  OD-GSP-SKEPTIC-001-005). A process sentence in that corpus is a
  noted follow-up only (§4).
- **Metric thresholds.** §9 names the quantities to count.
  ENS-GSP-METRICS-001 §5.6 owns the threshold rows.
- **The interactive brainstorm an operator may run by hand.** That is
  ENS-GSP-SKILL-001 §0.7 and §4.14 FR-022. Ask mode does not replace
  it, install it or call it; the two sentences there that called it
  "the upstream step" and said "no lane calls it" are reworded in this
  same PR because ask mode falsifies them, and FR-022's brief-hygiene
  rules are kept in substance (FR-038, OD-GSP-SKEPTIC-001-029).
- **The receipt's own fields.** ENS-GSP-PROV-001 FR-003 owns the two
  literal lines `gsp body` appends and FR-005 owns the grep that
  rebuilds a receipt from them. The one `Skeptic-Ask:` line ask mode
  owes that document is ordered as FR-031's third follow-up specpr and
  is not written here; FR-041 states what holds in the interval.

### 0.3 Relationship to the documents this touches

**ENS-GSP-SPECQ-001.** FR-012, before FR-031's second follow-up
merged, was the narrowed form in which this corpus adopted EGM's
zoom-out push-back: the existence question was "at most one OWNER
`decisions[]` entry per round, and only when the research brief named
a concrete alternative under §6.5's heading". §2.2 shows that
condition could never be established from the spec reviewer's own
inputs under any entry point, because `recipes/spec-review.yaml` has
no `brief` parameter at all. This unit did not repair FR-012; the
follow-up specpr did, merged as ENS-GSP-SPECQ-001 v1.0.4, #189,
2026-11-25, moving the question to this document to ask once per
head instead. FR-012's "never graded, never a finding" boundary is
kept word for word — the Skeptic grades nothing either (§5.12).

**ENS-GSP-INDEP-001.** §0.7 records that this corpus deliberately did
**not** adopt EGM's fresh-context isolation "as a substitute for the
family check". This unit does not reverse that: the Skeptic is
family-checked exactly like every other checking role (FR-009), **and**
it is given a fresh context, because the two defend against different
things and the Skeptic needs both — a model handed the four rounds that
argued the PR to READY is a model that has already been persuaded
(§2.4). Fresh context is added here as a property of one role's inputs,
not as a replacement for any clause of ENS-GSP-INDEP-001.

**ENS-GSP-FREEZE-001.** Guard 2 refuses to build against a
specification that is not agreed. This unit's stop refuses to build
from a specification PR whose head carries no answered Skeptic verdict.
Two different facts, two different refusals, in a fixed order (§5.10).
Guard 1 is why all three of FR-031's amendments are specification PRs:
an implementing PR may not amend a specification, and neither
ENS-GSP-INDEP-001's FR-008 list nor ENS-GSP-SPECQ-001's FR-012 falls in
any of guard 1's three allowed areas. It is also why each left its code
half — `bin/gsp`'s role lists, `recipes/spec-review.yaml` check f — to
an implementing PR.

**ENS-GSP-AMEND-001.** `gsp decide` is the owner's decision surface for
a PR and `decide_packet` already writes one proposed record per OWNER
finding. The Skeptic reuses both: its question is posted in the same
`### F1 - OWNER - <question>` block `gsp-verdict` renders, and
`gsp-decide` gains **one source**, not a second mechanism (FR-016). An
owner who chooses to answer by hand still does so through `gsp decide`
(FR-015), but `gsp`'s own resolution (§5.7) no longer needs that
answer to proceed. Ask mode adds one selector to that same command and
no mechanism of its own: `gsp decide --ask <ask-id> --skeptic proceed`
names an ask instead of a PR, because at ask time no PR exists, and is
likewise never required for the arm to continue (FR-040).

**ENS-GSP-SKILL-001.** §0.7 of that document records an owner request
of 2026-11-10: EGM's `egm-brainstorm` skill is an interactive
adversarial challenge an operator runs in Claude Code before writing
the brief, documented as a hand-off into `gsp define` (its FR-022).
Two of its sentences — that the brainstorm is "optional and upstream"
as *the* upstream step, and that "no lane calls it" — are falsified by
ask mode, which is mandatory and is called by five arms (§5.13). The
owner's 2026-11-25 request is what falsifies them, so this PR amends
that document's §0.7 and §4.14 to the narrower true statement: the
brainstorm stays available as an **optional interactive companion**
before the brief is written, and the mandatory upstream step is `gsp`'s
own ask mode. Nothing else in ENS-GSP-SKILL-001 moves, and FR-022's
brief hygiene — the brief is never committed, only the owner's sections
reach `gsp define` — is kept in substance (FR-038).

**ENS-GSP-PROV-001.** A receipt is rebuilt from two lines `gsp body`
appends to a PR body by shell (its FR-003) and grepped back out of
GitHub (its FR-005). Ask mode wants a third line, `Skeptic-Ask:
<ask-id>`, so a receipt links the ask that licensed the work. That is
an amendment to two of that document's FRs, so it is ordered as
FR-031's third follow-up specpr rather than taken here, and FR-041
states what holds until it merges: the ask id is carried in the PR
body's own ask block, reachable by reading the PR, and no receipt field
is invented in the interval.

**ENS-GSP-VERD-001.** FR-010's capture scan is the hard part of turning
a `goose run` transcript back into an object, and it is already
written. `libexec/gsp-skeptic` calls `gsp-verdict`'s public
`extract_candidate` by path and validates the result against its own
envelope, so no clause of ENS-GSP-VERD-001 moves and its four-recipe
`render` kinds are untouched (OD-GSP-SKEPTIC-001-017).

**ENS-GSP-CONT-001.** The case file is a round artefact. The Skeptic is
not a round: it writes no `pr<N>-round<R>.md`, is not counted by
`next_round` or `posted_round`, never calls `case_build`, and never
consumes `--prior`. Its own state is one file per head under
`$GSP_CACHE/skeptic/` (FR-012).

**The constitution.** H-02 sends the envelope validation, the marker
parse and the record arithmetic into `libexec/gsp-skeptic` with
`tests/skeptic` under `tests/`. H-03 bumps `recipes/skeptic.yaml`'s own
`version:` on every change to it. H-06 is why this document hardens how
`gsp` runs the workflow and redefines no part of ENS-WORKFLOW-001.
H-01's gate is `bash tests/run`, which FR-030 extends with one suite.

### 0.4 Adoption gate

| Record | Status | Decided by | Kind |
|---|---|---|---|
| ENS-GSP-SKEPTIC-001-ADOPT | accepted | owner | adoption |
| OD-GSP-SKEPTIC-001-001 | accepted | owner | stated |
| OD-GSP-SKEPTIC-001-002 | accepted | owner | stated |
| OD-GSP-SKEPTIC-001-003 | accepted | owner | stated |
| OD-GSP-SKEPTIC-001-004 | accepted | owner | stated |
| OD-GSP-SKEPTIC-001-005 | accepted | owner | stated |
| OD-GSP-SKEPTIC-001-006 | proposed | drafter | delegated |
| OD-GSP-SKEPTIC-001-007 | proposed | drafter | delegated |
| OD-GSP-SKEPTIC-001-008 | proposed | drafter | delegated |
| OD-GSP-SKEPTIC-001-009 | proposed | drafter | delegated |
| OD-GSP-SKEPTIC-001-010 | proposed | drafter | delegated |
| OD-GSP-SKEPTIC-001-011 | proposed | drafter | delegated |
| OD-GSP-SKEPTIC-001-012 | proposed | drafter | delegated |
| OD-GSP-SKEPTIC-001-013 | proposed | drafter | delegated |
| OD-GSP-SKEPTIC-001-014 | proposed | drafter | delegated |
| OD-GSP-SKEPTIC-001-015 | proposed | drafter | delegated |
| OD-GSP-SKEPTIC-001-016 | accepted | owner | delegated |
| OD-GSP-SKEPTIC-001-017 | proposed | drafter | delegated |
| OD-GSP-SKEPTIC-001-018 | proposed | drafter | delegated |
| OD-GSP-SKEPTIC-001-019 | accepted | owner | stated |
| OD-GSP-SKEPTIC-001-021 | proposed | drafter | delegated |
| OD-GSP-SKEPTIC-001-022 | proposed | drafter | delegated |
| OD-GSP-SKEPTIC-001-023 | proposed | drafter | delegated |
| OD-GSP-SKEPTIC-001-024 | accepted | owner | delegated |
| OD-GSP-SKEPTIC-001-025 | proposed | drafter | delegated |
| OD-GSP-SKEPTIC-001-026 | accepted | owner | delegated |
| OD-GSP-SKEPTIC-001-027 | proposed | drafter | delegated |
| OD-GSP-SKEPTIC-001-028 | proposed | drafter | delegated |
| OD-GSP-SKEPTIC-001-029 | proposed | drafter | delegated |
| OD-GSP-SKEPTIC-001-030 | proposed | drafter | delegated |
| OD-GSP-SKEPTIC-001-031 | proposed | drafter | delegated |

**The one thing the owner alone can supply.**
`ENS-GSP-SKEPTIC-001-ADOPT` gates implementation. Accepting it costs
one extra cloud call on every PR `gsp` drives and one more on every ask
that starts new work (§5.13); every verdict after that either resolves
itself or waits only on the owner's eventual merge or close, never on a
typed command (§2.7). `ADOPT` is the one decision nothing but the owner
may make, and it is not a call a drafter may make for them.

**The three the owner stated on 2026-11-25.** v1.2.0 exists because the
owner asked for one thing: "Update the adversarial brainstorm step that
runs before define so it acts as a skeptic reviewing the owner's ask,
and make it a mandatory first step before any implementation starts."
Three requirements in that request are the owner's own and bind §5.13
without a delegated record between them and the text:

1. **What ask mode is for** — (a) assess whether the request makes
   sense; (b) look for a slimmer, easier or lower-effort way to reach
   the same goal (§5.13, FR-039).
2. **How deep it goes** — exactly five areas and no deeper: overall
   architecture, components, interactions, user experience, and general
   overlaps with other existing functionality. No line-level,
   code-level, test-level or wording review (§5.13, FR-039).
3. **That it is mandatory** — no entry point that starts new work from
   an owner brief may skip it (§5.13, FR-037, FR-038).

They are quoted rather than recorded as `accepted` records because the
request itself is the artefact and §2.6's attribution rule forbids
manufacturing a record for words already quoted where they bind. What
the owner delegated in the same breath — where exactly ask mode runs,
what it reads, how its verdict is recorded, and what it costs — is the
eight records `-024` to `-031`.

**The five the owner has already made.** `-001` to `-005` are the
owner's own, stated in issue #171 and in this unit's problem statement
on 2026-11-20, recorded `accepted` and bound by §5. They are: the
verdict is blocking (`-001`); every PR, no size threshold (`-002`); the
specification-PR focus (`-003`); the implementation-PR focus (`-004`);
and a repository-agnostic built-in lane with no per-repository code
(`-005`). §5 is written to all five and reopens none of them.

**The sixth the owner has made, later.** `-019` is the owner's own,
stated on 2026-11-26 (§2.7) and recorded `accepted`. It narrows
`-001`: the verdict stays blocking in the sense that every verdict
still produces a recorded fact and a posted comment, but no verdict's
resolution is left waiting on an owner command — `gsp` resolves each
one itself, by the rules `-020` to `-023` state, and the owner's only
act stays the merge. `-019` supersedes `OD-GSP-SKEPTIC-001-007` (§6);
it does not reopen `-001` to `-005`.

**The sixteen delegated calls.** Each is a call the drafter made on
the owner's standing instruction (ENS-WORKFLOW-001 FR-020), recorded
`proposed` so the owner may reverse it, and each names in its record
the one-line change that reverses it — `-016`, below, was one such
call until the owner accepted it on 2026-11-22, and its bullet stays
in this list marked `accepted`. §5 is drafted to all sixteen, so none
of them blocks drafting, review or — once ADOPT is accepted —
building. In one line each:

- **-006** one recipe with a `mode` parameter, not two recipes;
- **-007** a `PROCEED` verdict needs no separate owner action, the
  owner's merge being the decision — the one the owner may flip to
  "always explicit";
- **-008** the per-PR run cap is 3, and reaching it stops further runs
  without unblocking the PR;
- **-009** the budget is at most 3 points, 60 words a point, 400 words
  a comment;
- **-010** the Skeptic reuses the review clone and its lock rather
  than taking a clone of its own;
- **-011** the Skeptic gets no balanced-pair seat, exactly as
  `spec-paraphrase` has none;
- **-012** `GSP_SKEPTIC=off` exists as a seam, and every skip writes
  one incident row;
- **-013** exit 7 is the unanswered-verdict stop; 6 stays reserved for
  ENS-GSP-FREEZE-001;
- **-014** an earlier owner decision stands across a head move only
  when the diff against the merge base is byte-identical;
- **-015** `gsp build` notes and continues when it cannot resolve the
  specification's own PR, rather than refusing every build;
- **-016** *(accepted, as drafted, 2026-11-22)* both ordered amendments
  are follow-up specprs, not edits in this PR or in the implementing
  one;
- **-017** `libexec/gsp-skeptic` calls `gsp-verdict`'s
  `extract_candidate` rather than duplicating the scan or amending
  ENS-GSP-VERD-001;
- **-018** the lane runs in seven arms, `specnew` and `feature`
  included, which the problem statement does not name;
- **-021** a code-mode `SLIMMER` runs one automatic `gsp fix` round
  whose brief carries every surviving point, unless taking any one
  point's alternative would break a governing acceptance criterion,
  in which case it is `auto-proceed`;
- **-022** a spec-mode `SLIMMER` is resolved by the owner's merge of
  the spec PR with the verdict visible — never a block on `gsp build`
  or `build-pr` — and, while the PR is still open, at most one
  `specpr` round may apply the slimmer scope first;
- **-023** `RECONSIDER` parks the PR (draft, a label, a comment) and
  the lane exits 0 and moves to other work, rather than stopping.

**The eight ask-mode delegated calls.** Added by v1.2.0 for the
owner's 2026-11-25 request (§2.6): the same standing instruction
(ENS-WORKFLOW-001 FR-020) delegates where ask mode runs, what it
reads, how its verdict is recorded, and what it costs. Six are
recorded `proposed`; `-024` and `-026` are `accepted`, both narrowed on
this PR's own merge (§5.13), and are the two of the eight that gate
anything (FR-038, FR-040). In one line each:

- **-024** *(narrowed and accepted, 2026-11-28)* ask mode's call sites
  are the five arms of §5.13's table and the eight that never run
  it — `build`/`build-pr` among the eight, on the owner's own
  "go slimmer" answer — with `impl` conditional on its brief;
- **-025** ask mode is given the brief plus a high-level map of the
  repository — the tree, the spec index, the README headings — and no
  source file and no review history;
- **-026** *(narrowed and accepted, 2026-11-28)* ask mode reuses
  §5.5's three verdicts; `RECONSIDER` alone stops the arm before any
  drafting and exits 0, the same no-wait rule `-019` states for a PR
  head, while `SLIMMER`'s surviving points pass into the drafting
  call as an advisory input the writer must dispose of one by one;
- **-027** the ask record is keyed by an ask id, a digest of repository
  and brief, and its verdict is carried into the PR body the lane later
  opens;
- **-028** ask mode is the earliest of three Skeptic points and
  replaces neither of the other two;
- **-029** the EGM brainstorm stays an optional interactive companion
  and stops being called "the upstream step";
- **-030** ask mode takes no new role: the skeptic role's pins, its
  fallback rung, its quota gate and its off seam, with a smaller turn
  cap;
- **-031** ask mode's acceptance criteria are fixtures in
  `tests/skeptic`, and one risk row carries the gate's latency and the
  wording-tweak ask.

### 0.5 Where the version history lives

ENS-GSP-CORPUS-001 FR-003 removed every in-document version-history
table from this corpus and replaced it with the `**History:**` pointer
above plus one file per version under `specs/changes/`. The house
skeleton's `### 0.5 Version history (a 1.0.0 row)` is therefore
discharged by
`specs/changes/2026-11-21-ens-gsp-skeptic-001-v1.0.0.md` and not by a
table here; `OD-GSP-SPECQ-001-003` already records that the skeleton's
row is stale in both corpora and names the one-line fix. Writing the
table instead would fail `tests/corpus`'s FR-003 case.

## 1. Executive decision

One new lane goes into `gsp`, and it runs at **three** points.

The first is **ask mode**, added in v1.2.0 on the owner's 2026-11-25
request: `gsp skeptic --ask <brief>`, one bounded model run against the
owner's brief and a high-level map of the target repository, run as the
**mandatory first step** of every arm that starts new work from a brief
— `define`, `specnew`, `specpr`, `feature`, and `impl` when it has a
brief and no governing specification. It runs before any model call
that drafts or researches, reviews exactly five areas and goes no
deeper, and a `RECONSIDER` stops the arm and exits 0 **before** a
line is drafted; a `SLIMMER` does not stop — its points fold into the
drafting call that follows as an advisory input (§5.13).

The second and third are the PR points, unchanged since v1.0.0:
`gsp skeptic <pr>`, one bounded model run against one PR head, run
automatically as the **last** step of every review loop `gsp` drives,
after the loop reaches READY and before the PR is reported ready — once
for a specification PR and once for the implementation PR built from
it.

| Point | When it runs | Subject | Mode |
|---|---|---|---|
| ask | before any drafting, first | the owner's request | `ask` |
| spec PR | at READY, before the hand-off | the document's PR | `spec` |
| impl PR | at READY, before the hand-off | the implementation PR | `code` |

Ask mode is the earliest of the three and the cheapest — at most one
model call per ask, on a map rather than a tree — and it replaces
neither of the others (§5.13, OD-GSP-SKEPTIC-001-028). The rest of this
section describes the two PR points; §5.13 is ask mode's.

It is given the PR diff, the repository, and its governing
specification when one resolves — and **not** the review thread, the
round findings or the case file, so it is not anchored on the rounds
that argued the PR to READY. It
answers one of two fixed question sets, chosen by code from the PR's own
file list: holistic for a specification PR (does this change make sense
here; is there a slimmer alternative; what does doing nothing cost),
technical for an implementation PR (would a different approach have been
better; is anything out of line with the repository's conventions; is
anything new where something existing should have been used; is
anything redundant).

It returns one of three verdicts — `PROCEED`, `SLIMMER` or
`RECONSIDER` — in a machine-readable marker on one posted PR comment,
with at most three push-back points, each naming a concrete alternative
and citing `path:line` or a specification id. A point that names no
alternative or cites nothing is **dropped by code**, not argued with.

The verdict is never silent, and no step of it waits on an owner
command. It produces exactly one record per PR head, posted as one
comment, and `gsp` resolves it by its own rules (§5.7): a `PROCEED`
verdict needs no action — the owner's merge is the decision; an
`unavailable` verdict means `goose_run`'s own ladder found no rung
that could answer, and the PR is then ready either way; a `SLIMMER` on an
implementation PR runs one automatic `gsp fix` round whose brief
carries every surviving point, one finding per point;
a `SLIMMER` on a specification PR is resolved by the owner's merge of
that PR with the verdict already posted on it; and a `RECONSIDER`
parks the PR — draft, a label, a comment — and the lane moves to other
work. `gsp decide <pr> --skeptic proceed|slimmer` stays available as
an optional override of an open PR's own resolution; it is never a
required step, and no agent or recipe in this repository runs it
(§5.7).

It never grades, never loops, and is never re-raised for a head it has
already judged — except where its own automatic resolution produces a
new head, which is then judged on its own terms (§5.8). Every
mechanical part — the verdict parse, the per-head record, the
resolution itself — is code, bounded to the one fix or `specpr` round
each `SLIMMER` path allows, with no model call beyond that bound. An
unavailable Skeptic is reported, never hidden, and it never stops a
PR.

## 2. Problem and evidence

### 2.1 Nothing in gsp grades the change itself

Three roles read a change before the owner does, and none of them is
allowed to ask whether the change should be made.

- **`spec-review`** checks a document for defects. Its own prompt
  closes check f with "Whether the feature should exist at all is never
  a finding and is never graded"
  (`recipes/spec-review.yaml:267-268`), which ENS-GSP-SPECQ-001 FR-012
  states normatively.
- **`pr-review`** checks an implementation against its specification.
  Its subject is conformance, and ENS-GSP-SPECQ-001 §0.3 is explicit
  that "a round that argues the owner out of their own feature has
  produced an opinion, not a review".
- **`ready`** (`recipes/ready.yaml`) checks the §3.3 conditions on a
  PR that has already passed review.

So between "review says READY" and "the owner merges" there is no role
whose job is to ask, with the whole repository in view, whether the
change makes sense and whether a slimmer one would do.

### 2.2 check f's one OWNER question cannot be asked

Before FR-031's second follow-up merged, ENS-GSP-SPECQ-001 FR-012 left
one route: the existence question "is reported as at most **one**
OWNER `decisions[]` entry per round, and only when the research brief
named a concrete alternative under §6.5's heading". Two facts closed
that route in practice even then, and the merged follow-up has since
foreclosed it outright — ENS-GSP-SPECQ-001 v1.0.4, #189, 2026-11-25.

**The heading only exists under two entry points.** `spec-research` is
run from exactly two call sites: `gsp research` (`bin/gsp:10342`) and
`gsp specnew` (`bin/gsp:10902`). `gsp define` reaches
`goose_run spec-write` (`bin/gsp:6405` gates the lane for it) and never
researches; `gsp specpr` reaches `goose_run spec-author`
(`bin/gsp:11363-11369`) and never researches. Under either of those two
entry points no brief exists at all, so FR-012's condition is false by
construction.

**The reviewer is never handed the brief.** `recipes/spec-review.yaml`
declares nine parameters — `pr`, `repo`, `round`, `reading`, `focus`,
`previous_reviewed_sha`, `case_file`, `constitution`, `decisions`
(`recipes/spec-review.yaml:122-169`) — and `brief` is not among them.
The word "brief" appears in that file exactly once, inside check f's own
condition (`recipes/spec-review.yaml:271`), and the prompt never names
the path the brief is written to (`$GSP_CACHE/brief-<slug>.md`,
`bin/gsp:10340`). So even under `specnew` the reviewer cannot establish
the condition from its own inputs.

The conclusion was stronger than "effectively never asked": the one
OWNER question check f ever allowed was one the spec reviewer had no
input that could license. That was a defect in FR-012's plumbing, and
repairing FR-012 itself was **not** this unit (§4) but the merged
follow-up's — the question belongs to a role that is given the
repository, not to one given a document and nine parameters. The
routing sentences in `recipes/spec-review.yaml` check f that the
amendment leaves retired-but-present are the implementing PR's to drop
(FR-031 item 2).

### 2.3 The review loop is built to anchor its reviewer

Everything ENS-GSP-CONT-001 added is, by design, context that carries a
prior round's conclusions into the next one:

- `case_file` hands round *n* "every tracked finding by stable id, with
  the status the fixer's own round comment gave it"
  (`libexec/gsp-case:1-30`);
- `--prior` hands a round ≥ 2 reviewer "the compact block" of what
  earlier rounds settled (`bin/gsp:261`, `gsp-case`'s `cmd_prior`);
- `previous_reviewed_sha` narrows round *n* to
  `git diff <prev-sha>..HEAD` (`recipes/spec-review.yaml:217-219`);
- ENS-GSP-SPECQ-001 FR-011 forbids re-raising a refused finding on the
  same ground.

That is correct for a defect reviewer — it is what stops round 4 from
rediscovering round 1 — and it is exactly wrong for the question "should
this exist". A model told that three rounds have already settled the
shape of a change is a model that has been argued into the change before
it reads a line of it. The Skeptic therefore gets none of it (§5.3), and
that denial is the single property this unit exists to create.

### 2.4 What the corpus already borrowed from EGM, and what it left

`google/elephant-goldfish-model` is cited as a technique source in five
documents of this corpus. Two of those citations bear on this unit:

- **ENS-GSP-SPECQ-001 §2** borrowed "a zoom-out standard that rejects
  abstractions built for speculative future requirements and tells the
  author to search the codebase rather than reinvent"
  (`specs/features/spec-quality/GSP_SPEC_QUALITY_SPECIFICATION.md:210`)
  — and landed it as a *drafting* instruction plus check f's narrowed,
  unaskable OWNER entry.
- **ENS-GSP-INDEP-001 §0.7** borrowed "fail loudly, never degrade
  silently" and the reviewer-status table, and recorded that it
  "explicitly does not adopt EGM's fresh-context approach as a
  substitute for the family check"
  (`.../GSP_REVIEWER_INDEPENDENCE_SPECIFICATION.md:1431`).

So the push-back half of EGM's reviewer was adopted as advice to the
writer and as a question nobody can ask, and the fresh-context half was
declined as a substitute for something else. This unit takes the
push-back as a role of its own, and takes fresh context as that role's
input property rather than as a substitute for the family check, which
still applies to it (§5.11).

### 2.5 Where a lane reaches READY today, and stops

Seven arms of `bin/gsp` take a PR to READY and then report it:

| Arm | READY branch | Subject |
|---|---|---|
| `define` | `bin/gsp:9890-9907` | specification PR |
| `specloop` | `bin/gsp:12656-12670` | specification PR |
| `specnew` | `bin/gsp:10978-10988` | specification PR |
| `build` | `bin/gsp:10263-10282` | implementation PR |
| `build-pr` | `bin/gsp:9934`, execs `build` | implementation PR |
| `loop` | `bin/gsp:12773-12780` | implementation PR |
| `feature` | `bin/gsp:11265-11275` | implementation PR |

Each of them, at that branch, writes the READY acknowledgement
(`ready_ack_write`, `bin/gsp:480`) and prints a block that hands the PR
to the owner. Nothing runs between the acknowledgement and the hand-off.
That gap is where the Skeptic goes (§5.9).

### 2.6 Decisions recorded here

Thirty-one records, one file each under
`specs/features/skeptic-lane/decisions/`, in ENS-WORKFLOW-001 §2.6's
nine-key form — nineteen from v1.0.0, four added by v1.1.0 for the
owner's no-wait request (`-019`, `-021` to `-023`), and eight added by
v1.2.0 for ask mode (`-024` to `-031`).

`ENS-GSP-SKEPTIC-001-ADOPT` is the owner's and gates implementation
(§0.4). `OD-GSP-SKEPTIC-001-001` to `-005` are `accepted` because the
owner stated each of them outright, dated 2026-11-20, in issue #171 and
in this unit's problem statement; each record quotes the owner's own
words and states what reopening it would cost. `-019` is `accepted`
for the same reason, dated 2026-11-26 (§2.7): it quotes the owner's own
words, narrows `-001`'s blocking clause (§0.4, §5.7), and supersedes
`-007` to the extent §6 states. `-016` is `accepted` for a different
reason: the owner confirmed it as drafted on 2026-11-22, in the
operator session (§0.4). The remaining sixteen records of v1.0.0 and
v1.1.0 are calls the drafter made under FR-020, recorded `proposed`
rather than left open, because a question the drafter answered is a
record the owner may reverse and not a question put back to them. Each
names the one-line change that reverses it and carries either an
`enforced_by` test or a `revisit_when` trigger, as ENS-GSP-CORPUS-001
FR-004 requires. A future record here that supersedes or narrows an
accepted one is accepted on the owner's merge of the PR that records
it, per constitution H-07.

Besides `-016` (above), no other record of v1.0.0 or v1.1.0 is
`accepted`. Nothing in §5 beyond the six — `-001` to `-005` and
`-019` — was stated by the owner as a settled call about mechanism:
the problem statement sets the goal and the five bindings and says
"the author decides details", the 2026-11-26 request sets the sixth
and says the owner should not have to be involved in the workflow at
all, and every other choice below is the drafter's. Attributing one of
them to the owner would be manufacturing a record, which §6's
attribution rule forbids.

The same rule is why v1.2.0 adds six more `proposed` records and two
new `accepted` ones — `-024`, narrowed and accepted on this PR's own
merge via the owner's posted "go slimmer" answer, and `-026`, narrowed
and accepted the same way via the owner's own written instruction of
2026-11-28, quoted where it binds (§0.4, §5.13). The owner's 2026-11-25
request states three requirements — what ask mode is for, that it
stops at five areas, and that it is mandatory — and those are quoted
verbatim where they bind (§0.4, §5.13), which is the artefact. A record
restating a quotation adds a file and no fact. Everything the same
request left to the drafter — the call sites, the input, the verdict
route, the record, the ordering against the two PR points, the EGM
reconciliation, the cost seams and the fixtures — is one record each,
`-024` to `-031`; two of those eight, `-024` and `-026`, have since
been narrowed by the owner within this same PR.

### 2.7 The owner's 2026-11-26 request: no step waits on a command

Overnight 2026-11-26, three Skeptic verdicts blocked a build until the
owner typed `gsp decide <pr> --skeptic …`: #168 (verdict
`unavailable` — the Skeptic produced no verdict on `claude-acp`,
itself #194), #193 (`SLIMMER` on a specification PR that had already
merged) and #196 (`SLIMMER` on an implementation PR). Separately, the
live install was stale until the owner ran
`sync-goose-config --install` by hand (#191), and #192 waited on a
per-head freeze waiver (#197). That waiver is a separate
ENS-GSP-FREEZE-001 amendment; it is cited as evidence for the same
owner request and is not duplicated or amended here.

The owner, verbatim:

> Regarding the commands, I should not have to be involved in the
> workflow at all. It should be fully organized and orchestrated by
> the agent running it (you) or within the GSP functionalities
> themselves.

This is `OD-GSP-SKEPTIC-001-019` (§6): it extends §5.7's existing
principle — "the owner's merge IS the decision" — from `PROCEED` to
every verdict this unit produces, so `gsp` resolves `unavailable`,
`SLIMMER` and `RECONSIDER` by its own rules (§5.7) and nothing in this
lane blocks on an owner command. `gsp decide <pr> --skeptic` stays as
an optional override (§5.7), and no part of `-001` to `-005` reopens:
every verdict is still produced, still posted and still recorded; what
changes is who resolves it when it is not `PROCEED`.

### 2.8 Nothing challenges the ask before the drafting starts

The v1.0.0 lane runs at READY. By then the document exists, its shape
has been argued through up to three rounds, and the cheapest change —
not writing it — costs the most to take. Three facts, measured in the
tree, say nothing asks earlier.

**The brief reaches a writer and nobody else.** `gsp define` goes
straight to `goose_run spec-write` (`bin/gsp:6405` gates the lane for
it) and `gsp specpr` straight to `goose_run spec-author`
(`bin/gsp:11363-11369`). Neither researches, neither reviews, and the
first checking role of either path runs after a PR exists (§2.2).

**The writer is instructed to treat the ask as settled.**
`recipes/spec-write.yaml:79-83` reads "A preference they stated is an
ANSWER, not an open question … Record it as a §2.6 record,
`status: accepted`, `decided_by: owner`", and `spec-draft` carries the
same rule at `recipes/spec-draft.yaml:89-94`. That is correct for a
writer and it means the one role that sees the brief first is the role
least able to push back on it.

**The one adversarial step that does exist is optional, interactive and
outside `gsp`.** ENS-GSP-SKILL-001 §0.7 documents EGM's
`egm-brainstorm` as a hand-off a human may run in Claude Code before
writing the brief, and states in terms that "No entry point requires
it, no lane calls it". An unattended lane therefore has no challenge
before drafting at all, and an attended one has one only if the
operator remembers. That is the gap the owner's 2026-11-25 request
closes, and closing it is what makes two of that document's sentences
false and reworded here (§0.3, FR-038).

### 2.9 The Skeptic wanders into the gate (issue #364)

On PR #347, at head `570292f`, three runs in a row on the
`claude-acp/claude-sonnet-5[1m]` rung — the only independent one
available; the same-vendor fallback was correctly refused
(incident row 2026-12-26 03:55, `independence ... refused`) — ended on
`timeout_for skeptic`'s own 1500s clock (FR-025) with no envelope. The
raw log of the last attempt shows why: the role's last two notes
before going silent for seven more terminal calls were "Let me check
the test files too, and verify the gate actually passes" and "then run
the actual gate." It had set out to re-run `bash tests/run`, which
takes 20 to 40 minutes on the machine in question — longer than the
role's own 1500s budget allows and longer than the per-repository gate
timeout the reviewer's own run is given. The round that took the same
PR to READY at the same head had already run that gate, green, in
Actions. The work the Skeptic walked into was not only unfinishable in
its own budget; it was also already done, by a role whose checklist —
line length, YAML validity, execute bits, the gate itself — the
Skeptic's own narrower question (is there a slimmer way to the same
goal) has no need of.

Nothing in `recipes/skeptic.yaml` tells the role this: FR-006 denies it
the round's findings and the case file, but it was never told the gate
itself is out of its own scope, or that a result for this exact head
already exists and does not need producing twice. The incident log
holds eleven `timeout` rows for the Skeptic on this rung between
2026-12-17 and 2026-12-26; #347 is simply the one whose log shows the
cause. ENS-GSP-GATES-001 §4.11 (FR-034 to FR-040, merged as that
document's v1.0.19) already has the review round read or run the gate
once per head and keep the result in `$CACHE/gates-review-pr<pr>.log`;
its own FR-039 hands that result to `pr-review.yaml` and `pr-fix.yaml`
and names the Skeptic as the one consumer of the same mechanism this
document still owes (§4, FR-046). The failure mode costs nothing the
PR is blocked on — `unavailable` is terminal and ready-passing either
way (§5.7) — but it spends a run of FR-019's cap and a cloud call on
work the reviewer already paid for, and it leaves the owner without
the second opinion that call was for (§2.7).

A second, narrower gap sits beside the first: nothing in the per-head
record or the `skeptic-unavailable` incident row says, in words, that
the run ended on its own clock rather than on a rung that answered
with something unusable. `libexec/gsp-skeptic`'s stored
`resolution_detail` reads the same generic "no rung produced a valid
envelope" whichever of the two happened, and the incident row's own
free-text detail for a ladder exhaustion — "every rung spent or
failed" — says so no more precisely, bundling a wall-clock exhaustion
together with an auth rejection, a quota refusal or a context overflow
on the last rung tried. An operator reading either artefact cannot
tell #347's cause from a different one without opening the raw
capture (FR-047).

## 3. Current implementation assessment

### 3.1 What already exists and is reused rather than rebuilt

| Need | What already does it | Where |
|---|---|---|
| a read-only clone on a head | `review_clone_sync` | `bin/gsp:7532-7640` |
| one worker per PR | `review-pr<N>.lock` | `bin/gsp:7538` |
| pull JSON out of a capture | `extract_candidate` | `libexec/gsp-verdict:257` |
| the owner's question block | `_render_decision` | `libexec/gsp-verdict:421` |
| gather owner questions | `gsp decide` | `bin/gsp:9239` |
| the spec files of a diff | `governing_specs()` | `bin/gsp:6064-6069` |
| the house rules as text | `constitution_text()` | `bin/gsp` |
| rung independence | `INDEP_CHECKING_ROLES` | `bin/gsp:2484-2485` |
| a named fallback rung | `indep_fallback_vars` | `bin/gsp:2509-2538` |
| quota before setup | `quota_lane_gate` | `bin/gsp:1478` |
| wall clock per role | `timeout_for` | `bin/gsp:1763` |
| turn cap per role | `max_turns_floor` | `bin/gsp:1795` |
| correlation on every row | `corr_pr_round` | `bin/gsp` |
| one incident row | `incident` | `bin/gsp` |
| help for one subcommand | `SUBCMD_USAGE` | `bin/gsp:185` |
| a head's own gate result | `gates_ensure` | ENS-GSP-GATES-001 §4.11 |
| the last rung's failure class | `last_attempt_row` | `bin/gsp:2790` |

Four of those are load-bearing for this unit's own "is anything new
where something existing should have been used" question, and the
answer has to be yes for the lane that asks it:

- **The clone.** `review)` clones `$MAIN` into `$REVIEWS/review-pr<N>`
  (`bin/gsp:5579-5645`), cleans it, disables its push URL, fetches the base and
  `refs/pull/<pr>/head`, detaches on the head and refuses a branch too
  far behind its base. That block is inline in one arm. FR-007 extracts
  it unchanged into one function both arms call, so this repository
  holds exactly one `git clone --no-hardlinks` and one place that
  writes `DISABLED-BY-GSP`. The `pnpm` bootstrap that follows it stays
  in `review)`: the Skeptic runs no gate (OD-GSP-SKEPTIC-001-010).
- **The capture scan.** `extract_candidate` is public and already
  handles the four shapes a `goose run` capture takes — a bare last
  line, a wrapped stream event, a whole-document object and a fenced
  block (`libexec/gsp-verdict:147-249`). `libexec/gsp-skeptic` calls
  it and validates the result itself (OD-GSP-SKEPTIC-001-017).
- **The owner question.** `gsp decide` already gathers
  `### F<n> - OWNER - <title>` blocks and reads a `Default:` line out
  of each (`libexec/gsp-decide:53-72`, `:90-102`). The Skeptic's comment
  carries exactly that shape, so the block an owner reads on a Skeptic
  comment is the block they read on a review round.
- **The decision command.** `gsp decide <pr>` is the owner's
  one-sitting view of what is open on a PR. The Skeptic's question is
  listed there and answered there (FR-015, FR-016).

### 3.2 What does not exist and has to be added

- **No role is denied context.** Every recipe that reads a PR is handed
  the round's findings, the case file or both. There is no precedent in
  `recipes/` for a role whose parameter list is deliberately short, so
  FR-006 makes the denial a property of the recipe's declared
  parameters and asserts it in a test rather than trusting a prompt.
- **No verdict vocabulary outside the review enum.** `VERDICT_ENUM`
  (`libexec/gsp-verdict:58-61`) holds five review verdicts and none of
  them fits a push-back. The Skeptic's envelope is its own.
- **Nothing posts a non-round comment with a machine-readable marker.**
  `<!-- gsp:reviewed round=N head=SHA -->` (`bin/gsp:9169`) is written
  into a findings file and `gsp:review round=N` into a posted *review*;
  both are counted as rounds by `posted_round` (`bin/gsp:4425`) and by
  `post_review`'s duplicate guard (`bin/gsp:4002`). A Skeptic comment
  MUST carry neither string (FR-011).
- **No exit code means "a decision is missing".** `bin/gsp` uses 1
  (`die`), 2 (lane halt), 3 (DECIDE escalation), 4 (round cap) and 5
  (`die5`, a counted failure). ENS-GSP-FREEZE-001 claims 6 and is not
  yet implemented, so this unit takes 7 and reserves 6
  (OD-GSP-SKEPTIC-001-013).
- **No per-head, non-round state directory.** `$GSP_CACHE` holds
  per-round files, a case file, a ready ack and a specloop checkpoint.
  The Skeptic's record is per head and is none of those (FR-012).

### 3.3 Where the lane runs, and where there is nothing to hook

`gsp specpr` opens a specification PR and stops before any review
(`bin/gsp:11380`), and `gsp impl` makes the first implementation push and
stops (`bin/gsp:11003`). Neither reaches a READY verdict, so neither is a
**PR-point** call site: that point runs when a loop *reaches READY*, and
these two hand off to `gsp specreview` and `gsp review` for that. Both
are **ask-mode** call sites, because both start new work from an owner
brief — `specpr` always, `impl` when it is handed a brief and no
governing specification resolves (§5.13, FR-038). The two facts are
different: one is about a head that has been reviewed, the other about
a request that has not been drafted. A bare
`gsp specreview` or `gsp review` that returns READY is likewise not a
lane; it writes the ready ack (`bin/gsp:9181`) and stops. For those
paths the enforcement is the stop in `gsp ready` and in
`gsp build`/`gsp build-pr` (FR-017, FR-018), which is where an operator
driving by hand meets the same gate as an unattended lane.

## 4. Scope and non-goals

**In scope.** One new `libexec/gsp-skeptic` (Python, standard library
only, mode 755); one new `recipes/skeptic.yaml`; one new `gsp skeptic`
subcommand; one new `--skeptic` flag pair on `gsp decide`; one
extracted clone function and seven call sites in `bin/gsp`; one
transient mechanical stop and four automatic resolution rules
(FR-033–FR-036); one new exit code; one new role in `timeout_for`,
`max_turns_floor`, `context_limit_for` and `quota_lane_gate`; nine new
incident kinds; six new environment variables; one new source in
`libexec/gsp-decide`; one new `tests/skeptic` suite sourced by
`tests/run`, including a non-`goose-config` fixture repository; one line
in `install-manifest.txt` and its `INSTALL.md` partner; one root
`README.md` command row and one section; one `gsp help` command row and
the env lines; one row in the operator skill's pointer table;
thirty-one decision records; two change files; one `specs/README.md`
§2 row; and the regenerated `specs/state/` files.

**Also in scope, from v1.2.0 and bounded by §5.13.** One `--ask`
invocation form on `gsp skeptic` and a third permitted value, `ask`, of
the recipe's existing `mode` parameter (FR-002, FR-037); one closed
ask-mode question set naming exactly five areas (FR-039); the five
ask-mode call sites and the pre-drafting stop (FR-038); one ask record
keyed by an ask id, and the ask block the lane carries into the PR body
it later opens (FR-041); one `--ask <ask-id>` selector on `gsp decide`
beside the existing `--skeptic` pair (FR-040); one ask-mode turn cap
and its `GSP_MAX_TURNS_SKEPTIC_ASK` override (FR-043); the ask cases of
`tests/skeptic` (FR-044); one risk block (§7); eight decision records;
and — in the same PR, because this amendment is what falsifies them —
the reworded §0.7 and §4.14 of **ENS-GSP-SKILL-001**, bumped to v1.3.0
with its own change file (FR-038).

**Also in scope, from v1.3.16 (issue #364).** The recipe's own
instructions stating in terms that the role does not run `bash
tests/run`, any other gate command, or the reviewer's own mechanical
checks, naming the review round at the same head as the evidence for
those instead (FR-045); one optional `gates` parameter on
`recipes/skeptic.yaml`, in code mode only, filled by the calling arm
from the identical block its own review or fix round already built
for that head — this document's `skeptic)` arm is a **consumer** of
the one mechanism ENS-GSP-GATES-001 §4.11 FR-039 already names for it,
not a second way to read a head's gate result (FR-046); and one
further word in the per-head record's and the `skeptic-unavailable`
incident row's own detail text for the one case where the last rung
attempted classified `timeout` (ENS-GSP-CONT-001 FR-021, read back by
`last_attempt_row`), so that cause reads apart from a rung that
answered with no valid envelope, without a second classifier of this
unit's own (FR-047).

**Out of scope, and each for a stated reason.**

- **Repairing ENS-GSP-SPECQ-001 FR-012's plumbing.** §2.2 shows the
  check-f OWNER route cannot fire. Handing `spec-review` a `brief`
  parameter would be a change to that document's own FR and to its
  recipe, and the question has moved out of `spec-review` anyway
  (FR-031 item 2, merged as that document's v1.0.4). Named as a
  follow-up, not attempted here.
- **Editing ENS-GSP-INDEP-001, ENS-GSP-SPECQ-001 or ENS-GSP-PROV-001
  here.** All three amendments FR-031 names are follow-up
  specification PRs (OD-GSP-SKEPTIC-001-016); two have already merged
  (ENS-GSP-INDEP-001 v1.0.8, ENS-GSP-SPECQ-001 v1.0.4, #189/#190) and
  the third (ENS-GSP-PROV-001's `Skeptic-Ask:` line) has not.
  ENS-GSP-FREEZE-001 guard 1 is why none of them could ride in an
  implementing PR either. The one second document this unit does edit
  is ENS-GSP-SKILL-001, and only because this amendment is what makes
  two of its sentences false: a specification PR may carry that
  reconciliation — ENS-GSP-SKILL-001's own PR carried amendments to
  ENS-GSP-INSTALL-001 and ENS-GSP-HYG-001 the same way — and leaving a
  false sentence standing for the length of a follow-up is the worse of
  the two options (FR-038, OD-GSP-SKEPTIC-001-029).
- **`gsp-freeze`'s `status_block` reading only the first paragraph.**
  Issue #215's related note; `ENS-GSP-FREEZE-001` owns `status_block`
  and its one-paragraph rule, not this unit.
- **Amending ENS-GSP-GATES-001 or ENS-GSP-CONT-001.** Both already own
  the mechanisms FR-046 and FR-047 consume — the per-head gate result
  (§4.11, merged as ENS-GSP-GATES-001 v1.0.19) and the per-attempt
  class vocabulary `last_attempt_row` reads back (ENS-GSP-CONT-001
  FR-021) — and FR-039 of the first already names this document as
  the companion it is owed, not the other way round. Nothing in either
  document changes here; this unit is a consumer, not a second
  producer, of what each already built (issue #364).
- **Any amendment to ENS-WORKFLOW-001.** H-06. If the storefront's
  process text should name the Skeptic step, that is a specification PR
  in `agabuza/ensans-storefront` and MUST NOT be attempted from here.
  It is the one named process follow-up.
- **Making the Skeptic grade, block a round, or raise a finding.**
  §5.12. The round machinery is ENS-GSP-CONT-001's and is untouched.
- **A second review loop, an iteration, or a "skeptic round".** §5.12
  and OD-GSP-SKEPTIC-001-008: one run per head, a per-PR run cap, and
  no re-raise.
- **Gating the owner's merge.** H-05, M-01. The stops refuse `gsp`
  commands only.
- **Per-repository configuration of the question sets.**
  OD-GSP-SKEPTIC-001-005: the lane is repository-agnostic, so the two
  question sets are the same everywhere. A repository that wants a
  third set is a later unit.
- **A metric threshold row.** ENS-GSP-METRICS-001 §5.6 owns those; §9
  names the quantities and stops.
- **Amending ENS-GSP-VERD-001 to hold a fifth envelope.**
  OD-GSP-SKEPTIC-001-017: reuse is one function call, and a shared
  enum would couple two units' release ordering for no capability.
- **Retro-scanning merged PRs for push-back that was never asked for.**
  The helper can answer it (§9); a report command is not this unit.
- **Any ask-mode review deeper than §5.13's five areas.** The owner
  fixed the depth on 2026-11-25: architecture, components,
  interactions, user experience, overlaps — and no line-level,
  code-level, test-level or wording review. A point outside the five is
  dropped by code (FR-039), and widening the set is a later unit with
  the owner's own decision behind it.
- **Reading source files, tests or the review history in ask mode.**
  The input is the brief plus the map of §5.13
  (OD-GSP-SKEPTIC-001-025). A deeper read is both the wrong depth and
  the wrong cost for a step every lane now pays.
- **Making the EGM brainstorm mandatory, installing it, or retiring
  it.** It stays an optional interactive companion, installed by the
  operator (ENS-GSP-SKILL-001 §0.7 as reworded here, FR-038).
- **A `gsp ask` command of its own.** Ask mode is one invocation form
  of the lane that already exists, on the role that already exists
  (OD-GSP-SKEPTIC-001-030). A second subcommand would need its own
  usage row, help row, three budget arms and quota gate for one
  parameter's worth of difference.
- **Re-asking an answered ask.** One ask id, one question, one answer
  (FR-037). A revised brief is a new ask by construction, because the
  ask id is a digest of the brief.

## 5. The lane

### 5.1 The command, and one bounded run

`gsp skeptic <pr>` is the PR-point form of the lane, and
`gsp skeptic --ask <brief>` is the ask-mode form (§5.13). The two share
one arm, one recipe, one helper and one role; §5.1 to §5.12 state the
PR-point form, and every rule in them holds in ask mode except where
§5.13 states otherwise. It takes one PR number, makes at
most one model call, posts at most one comment, writes one record and
exits. It is safe to re-run: a second invocation at the same head finds
the record, prints it and exits 0 **without a model call and without a
second comment**. `GSP_FORCE=1` is the one way to spend a second call on
a head already judged, and it replaces the record rather than adding to
it.

Its usage row is `SUBCMD_USAGE[skeptic]`, and `subcmd_help skeptic
"${1:-}"` is the arm's first statement, before any cache write, `gh`
call or model call — the shape ENS-GSP-SPECQ-001 FR-020 item 1 fixed
after `--help` left litter behind in eleven arms.

The order inside the arm is fixed, cheapest refusal first:

1. `subcmd_help`, then `need_pr`;
2. the `GSP_SKEPTIC=off` seam (FR-032) — free, and it is a skip, not a
   refusal;
3. the per-PR run cap (FR-019) — free, one record read;
4. the per-head record (FR-012) — free, one record read;
5. `quota_lane_gate skeptic` (FR-026) — before any clone;
6. the mode decision (§5.2) — one `gh pr view --json files` call;
7. the clone and the detach (FR-007);
8. the model call;
9. the envelope, the budget and the evidence filter (FR-008 to FR-010);
10. the comment and the record (FR-011, FR-012).

### 5.2 Mode, decided by code

There are three question sets and no model decides which one is asked.
`ask` is decided by the invocation form, not by a file list: there is
no PR at ask time, so `--ask` selects it outright and the two clauses
below never run (§5.13). For `gsp skeptic <pr>` the mode is `spec` or
`code`, and
the arm reads the PR's own changed-file list — the same
`gh pr view <pr> --json files -q '.files[].path'` call `specloop`
already makes (`bin/gsp:12579`) — and classifies:

- every changed path matches `governing_specs()`' filter or lies under
  `specs/` → **spec mode**;
- any changed path lies outside `specs/` → **code mode**.

Code mode wins a mixed PR deliberately: the owner's decision `-004`
says the implementation-PR read "covers the implementation AND its
specification", so a PR that carries both is read by the set that reads
both. A PR with no changed files at all is a refusal, not a mode.

This rule is why the lane needs no per-repository code
(OD-GSP-SKEPTIC-001-005). A repository with no `specs/` tree never
reaches spec mode, and code mode runs there with "no governing
specification" stated as a fact rather than inferred as an absence.

### 5.3 Fresh context: what it reads, and what it is denied

**Given to the Skeptic, and nothing else:**

| Input | Source |
|---|---|
| the PR diff against its merge base | the detached clone |
| the repository tree, read-only | the detached clone |
| the governing specification(s) | mode-dependent — see below |
| the house rules | `constitution_text()` |
| the PR title and body | one `gh pr view` call |
| the mode, and its question set | §5.2, decided by code |
| the gate result, code mode only | the calling arm's `gates` block, see below |

**Resolving the governing specification, by mode.** In spec mode the
document being written is among the PR's own changed files, so
`governing_specs()` on the diff is enough (§5.2). In code mode the diff
carries no `specs/*.md` path by construction, so that same call returns
nothing; the arm instead calls `resolve_source_spec_pr`, the one
function FR-018 defines for `build`/`build-pr` — `$GSP_SOURCE_SPEC_PR`,
then the receipts ledger, then the `Merge pull request #<n>` subject of
the merge commit that last touched the document on the base — and
reads that PR's `governing_specs()`-filtered file from the repository
tree already given to the Skeptic, never a second clone or `gh` call.

The governing specification is **optional**, not mandatory, in code
mode: `resolve_source_spec_pr`'s three steps exist to serve a PR that
`gsp build-pr` itself produced in this same run or cache, and a normal
standalone code PR — hand-written, built on another machine, or simply
never routed through `gsp build-pr` — has none of the three by
construction. No operator set `$GSP_SOURCE_SPEC_PR` for it; no receipt
names it; and there is no known document path for the merge-commit step
to search for, because finding that path *is* the unresolved question.
That is not a degraded case the resolution is expected to repair; it is
the ordinary case for most of the PRs `gsp skeptic` will ever see, and
FR-005's prompt renders it exactly as it renders a resolved one — by
stating, as a fact, that **no governing specification was found**. A
code-mode run that renders that sentence has fully satisfied FR-005;
nothing further is owed.

**Resolving the gate result, by mode (issue #364).** In code mode the
calling arm's own review or fix round has already called
`gates_ensure` for this exact head and already assembled the `gates`
text ENS-GSP-GATES-001 FR-016/FR-031 build for `pr-review.yaml` and
`pr-fix.yaml` — the gate list, the cached log's `result:` and any
`GATE FAILED:`/`GATE TIMEOUT:` labels, and the staleness check against
the current head. The `skeptic)` arm MUST NOT read
`$CACHE/gates-review-pr<pr>.log` itself, call `gates_ensure` a second
time, or run any gate command of its own to answer a question about
the suite; it receives the identical block its own call site already
holds and passes it unchanged (FR-046). In spec mode there is no such
block to pass: ENS-GSP-GATES-001 touches `pr-review.yaml` and
`pr-fix.yaml` only, never `spec-review.yaml`, so a spec-mode run, an
ask-mode run and a resume invocation each carry the recipe's own
default, which states the review round is the evidence and names no
gate for this role to run (FR-046).

**Denied, by construction:**

- the posted review thread and every round's findings;
- `$GSP_CACHE/pr<N>-round*.md`, in any form;
- the case file, `--prior`, and `previous_reviewed_sha`;
- the ready report and the ready acknowledgement;
- the research brief, where one exists;
- any `focus` string an operator passed to a review round.

The denial is a property of the **recipe's declared parameters**, not of
its prose: `recipes/skeptic.yaml` declares no `findings`, `prior`,
`case_file`, `coverage`, `round`, `focus` or `previous_reviewed_sha`
key, and the arm passes none. A prompt that merely asks a model not to
look is not a denial — the model is running in a clone on the same
host as `$GSP_CACHE`. What makes this honest is that the arm never
names a path into it and the test asserts the parameter list (FR-006).

The one honest residual: a Skeptic that chooses to read the PR's own
comment thread over `gh` has read the review. The recipe's extension
list therefore carries no `gh` tool affordance beyond what the diff
needs, and FR-006's test asserts the prompt instructs the role not to
read the PR's reviews. That is prose, and it is recorded as prose in
§7's risk table rather than claimed as a guarantee.

### 5.4 The two PR-point question sets

**Spec mode — holistic, the owner's `-003`:**

1. Does this change make sense for **this** repository — its
   constitution, its existing specifications, the way it already does
   this kind of thing?
2. Is there a more efficient, streamlined or **slimmer** alternative to
   what is proposed and scoped? Name it concretely, or say there is
   none.
3. What does **doing nothing** cost? Name the cost currently being
   paid, or say it is zero.

**Code mode — technical, the owner's `-004`, covering the
implementation and its specification:**

1. Would a different **implementation approach** have been better? Name
   it, and what it would have cost.
2. Is anything built **out of line with this repository's conventions**?
   Cite the convention and the departure.
3. Is anything **completely new where something existing should have
   been used**? Cite the existing thing by `path:line`.
4. Is anything **redundant** — built twice, or built and unused?

Each set is a closed list in the recipe. A point that answers none of
its mode's questions is dropped by the budget filter like any other
unsupported point (§5.5). The third set — ask mode's five areas — is
§5.13's, is closed in the same recipe the same way, and is the only one
of the three whose depth the owner fixed in words (§0.4).

### 5.5 The verdict vocabulary, and the budget

The run's final answer is one JSON object, forced by the recipe's
`response.json_schema` exactly as ENS-GSP-VERD-001 FR-001 forces a
review's:

```json
{
  "schema_version": "1.0",
  "mode": "spec",
  "verdict": "SLIMMER",
  "head": "<sha40>",
  "points": [
    {"what": "...", "alternative": "...", "evidence": "bin/gsp:1316"}
  ],
  "doing_nothing_costs": "..."
}
```

`verdict` is exactly one of:

| Verdict | Meaning |
|---|---|
| `PROCEED` | the change makes sense as scoped; no point survives |
| `SLIMMER` | a concrete slimmer alternative exists, and is named |
| `RECONSIDER` | the change itself does not make sense here |

The three are ordered and the verdict MUST match the points:
`PROCEED` carries zero surviving points, and `SLIMMER` and
`RECONSIDER` carry at least one. A verdict that disagrees with its own
points after the filter below is corrected **down** by code, never up:
a `SLIMMER` whose every point was dropped becomes `PROCEED`, and one
`skeptic-points-dropped` incident row says so (FR-010). Nothing is
ever corrected upward, because code cannot invent a point.

In ask mode the envelope carries `ask_id` in place of `head`, every
point carries one more required key, `area`, and `doing_nothing_costs`
is required as it is in spec mode (§5.13, FR-037). Nothing else in this
section changes shape.

**Every point MUST name a concrete alternative and cite evidence.**
`alternative` is non-empty prose naming a thing that exists or a
narrower scope that could be written; `evidence` is either a
`path:line` or `path:line-line` in the repository under review, or a
specification id, section or requirement id (`ENS-GSP-INDEP-001`,
`§5.4`, `FR-012`). A point missing either, or citing a path the clone
does not contain, is **dropped** — not down-graded, not reported as a
weaker point. An unsupported "this might not be needed" is not a
push-back and does not reach the owner.

**The budget is small and fixed** (OD-GSP-SKEPTIC-001-009): at most
**3** points; at most **60** words in a point's `what` and 60 in its
`alternative`; at most **400** words in the rendered comment, excluding
the marker and the owner block (FR-009). A fourth point is dropped. A
point over its word cap is dropped whole —
never truncated, because half a cited argument is a misquotation.
Every drop is named in the posted comment by its reason, so a dropped
point is visible and not silent.

**What the evidence rule becomes in ask mode.** Ask mode reads no file
in full, so a `path:line` citation would be a citation of something it
did not read. Its evidence is therefore one of: a path **without** a
line that the repository map actually lists, a specification id or
requirement id from the spec index, or a README heading from the map —
and its `area` MUST be one of §5.13's five. A point whose `area` is
absent or outside the five is dropped as `outside the five areas`, a
point citing a path the map does not list is dropped as
`evidence not found in the map`, and a point citing a line number is
dropped as `line-level citation in ask mode` (FR-039). Everything else
— the three-point cap, the word caps, the drop-whole rule and the
correct-down rule — is this section's, unchanged.

### 5.6 The posted comment, and the per-head record

**One issue comment per head**, posted with `gh pr comment`, never a
review. It carries, in order:

1. the marker, on its own line and first:

   ```text
   <!-- gsp:skeptic head=<sha40> verdict=<V> mode=<spec|code>
        points=<n> dropped=<m> run=<k> -->
   ```

   written by shell and parsed by `libexec/gsp-skeptic`, on one
   physical line (the wrap above is this document's);
2. `## Skeptic verdict: <V>` and one sentence;
3. the surviving points, each with its alternative and its citation;
4. the dropped points, by reason, one line each;
5. in spec mode, the cost of doing nothing;
6. exactly one informational block, in `gsp decide`'s own block
   shape, naming the resolution `gsp` already took or is taking and
   the owner's optional override (§5.7):

   ```text
   ### F1 - OWNER - Proceed as specified, or go slimmer?
   - **Where:** `<governing spec or the diff>`
   Options: proceed as specified, go slimmer
   Default taken: <see §5.7>
   ```

   The title and the `Options:` line are rendered per verdict —
   `RECONSIDER`'s reads "Merge the parked PR as drafted, or close
   it?" with `Options: merge, close` — but the shape stays the one
   `gsp decide`'s `owner_findings_in` already parses, so the block is
   listed there exactly as any other.

The comment MUST NOT contain the strings `gsp:review round=` or
`gsp:reviewed round=`: both are round markers, counted by
`posted_round` (`bin/gsp:4425`) and by `post_review`'s duplicate guard
(`bin/gsp:4002`), and a Skeptic comment that was counted as a round
would spend a round of ENS-WORKFLOW-001 §2.3's budget on something that
is not a review.

**The record** is one file per head,
`$GSP_CACHE/skeptic/pr<N>-<head12>.json`, holding the envelope as
filtered, the verdict, the run ordinal, whether a decision exists and
what it was, and the diff digest §5.8 compares. A sibling
`$GSP_CACHE/skeptic/pr<N>.runs` holds the per-PR run count. Neither is
a round artefact and neither is ever read by a review recipe.

**In ask mode there is no comment and no PR to carry one.** The same
record format is written to `$GSP_CACHE/skeptic/ask-<askid12>.json`
with `mode: ask`, keyed by the ask id rather than a head, and the
rendered verdict is **printed** instead of posted (§5.13, FR-041). The
per-head record of a PR the ask later produced carries `ask_id`, and
the PR body carries the ask block, so the two keys join into one
lineage the owner reads once.

### 5.7 Authority: the owner's merge is the decision, for every verdict

The Skeptic has exactly one authority: it produces **one record per PR
head**, posted as one comment. It grades nothing, blocks no round, and
is never re-raised for a head it has already judged — except where its
own resolution below produces a new head to judge (§5.8).
`OD-GSP-SKEPTIC-001-019` (§2.7) extends §5's founding principle — "the
owner's merge IS the decision" — from `PROCEED` alone to every verdict:
`gsp` resolves each one by the rule below, and the owner's only
remaining act is the merge. This narrows, without reopening,
`OD-GSP-SKEPTIC-001-001`'s blocking clause: the verdict stays blocking,
but the "owner's final recorded decision" it quotes is now the
resolution `gsp` itself produces by the rules below, with an owner
command kept only as an optional override (FR-015).

**`PROCEED`** — unchanged from `OD-GSP-SKEPTIC-001-007`. The question
is posted with `Default taken: proceed as specified — satisfied by
your merge, with no separate action`, the record is written
`answered: implicit`, and the PR is ready (FR-014).

**`unavailable`** — no verdict could be extracted or validated from
any rung `goose_run skeptic` tried (FR-021, FR-033): its own pin, the
shared checking-role ladder it joins, then its named fallback, last —
the same quota, circuit, de-duplication and independence logic every
recipe's run already gets. The record is then
written `answered: implicit-unavailable`, the posted comment says the
Skeptic could not run on any rung and that the owner's merge decides,
and the PR is ready — terminal for that head until a new READY head or
`GSP_FORCE=1` (FR-033). It never blocks.

**`SLIMMER` on an implementation PR** — `gsp` takes the slimmer
points itself: the lane runs **one** `gsp fix` round whose brief
carries every surviving point, one finding per point, and review
then continues as usual over that round's head. The record is
written `answered: auto-slimmer` naming the fix round's resulting
head, reported only when the round was briefed on, and took, every
point. **Exception:** when the fix writer finds that taking any one
point's alternative would break an acceptance criterion of the
governing specification — the merged specification being the
owner's own prior decision, which this unit does not reopen — it
makes no change to any point; the record is written
`answered: auto-proceed` naming the first such conflicting
criterion, and the next review round checks that the criterion
still holds. The fix writer is the component that makes this call;
the following review round is the component that checks it
(FR-034).

**`SLIMMER` on a specification PR** — the verdict is posted on the
spec PR before the owner merges it, so **the owner's merge of that PR
with the verdict already visible on it is the decision to proceed as
written**; the record is written `answered: merge`. `gsp build` and
`gsp build-pr` therefore never refuse a merged specification on a
`SLIMMER` of its own PR (FR-018, FR-035). While the specification PR
is still open, the lane MAY apply the slimmer scope with **one**
`gsp specpr` round when doing so does not contradict a requirement the
owner's own brief stated; otherwise it proceeds as drafted. Either way
the verdict and whatever the lane did about it are visible on the PR
before the merge that decides it (FR-035).

**`RECONSIDER`** — the PR is not built further. The lane parks it:
draft, a `gsp:reconsider` label, one comment carrying the Skeptic's
points, and then exits 0 and moves to other work. The operator's
report lists every parked PR. The owner's merge or close of a parked
PR is the decision; no `gsp decide` step is required to keep other
work moving (FR-036).

**`gsp decide <pr> --skeptic proceed|slimmer` stays an optional
override, never a required step.** It lets the owner skip ahead of a
resolution the lane would otherwise perform itself — proceeding before
an automatic fix round lands, or recording a slimmer scope by hand.
No recipe in this repository calls it and no agent MUST run it, which
`tests/skeptic` asserts by grepping `recipes/` for the flag.

**Who may run it.** Unchanged: `gsp` cannot authenticate the owner, and
the recorded `by=<login>` is the GitHub account the `gh` token belongs
to, the same trust model the merge button has — true of both forms,
`gsp decide <pr> --skeptic …` and `gsp decide --ask <ask-id>
--skeptic …`. §7 carries the residual risk of a human running it on
the owner's behalf with "nobody notices" where that is the truth.

### 5.8 When the head moves

A verdict and its resolution are both bound to one head sha. When the
head moves, exactly one of three things happens, and code decides
which (OD-GSP-SKEPTIC-001-014):

1. **The diff did not change.** The new head's diff against the merge
   base has the same digest as the judged head's — a rebase, an amend,
   a force-push with no content change. The verdict **and** its
   resolution carry forward: the record for the new head is written
   `carried_from: <old head12>`, no comment is posted and no model call
   is made. This is the only case in which an earlier resolution
   stands unexamined.
2. **The diff changed, and the next review round reaches READY.** The
   Skeptic runs again, on the new head, and produces one new verdict.
   The earlier resolution is carried into the new record as
   `prior_resolution: <outcome> at <old head12>` and is printed in the
   new comment, so a reader is not shown the question from zero — but
   a new verdict **is** produced, because the thing the earlier one
   judged has changed.
3. **The diff changed and no review round has reached READY yet.**
   Nothing happens. The Skeptic runs only at a READY head (§5.9), so a
   fix push mid-loop costs nothing. This is what bounds the cost to at
   most one Skeptic call per READY head rather than one per push.

An automatic `gsp fix` round (code-mode `auto-slimmer`) or `gsp specpr`
round (spec-mode, while the PR is still open) is expected to move the
head — that is the whole point of taking the alternative — so case 2
is its normal successor, and the verdict it produces is resolved by
§5.7's rules like any other. The per-PR run cap (FR-019) is what keeps
that from being an unbounded exchange.

### 5.9 Where the lane runs automatically

In seven arms, at the point §2.5's table names, between the READY
acknowledgement and the block that hands the PR to the owner
(OD-GSP-SKEPTIC-001-018):

| Arm | Mode it will resolve | What runs automatically on `SLIMMER` |
|---|---|---|
| `define` | spec | one `specpr` round, while the PR is open (§5.7) |
| `specloop` | spec | one `specpr` round, while the PR is open (§5.7) |
| `specnew` | spec | one `specpr` round, while the PR is open (§5.7) |
| `build` | code | one `gsp fix` round (§5.7), unless `auto-proceed` |
| `build-pr` | code | via its `exec` into `build` |
| `loop` | code | one `gsp fix` round (§5.7), unless `auto-proceed` |
| `feature` | code | one `gsp fix` round (§5.7), unless `auto-proceed` |

`RECONSIDER` parks the PR in every arm, the same way, regardless of
mode (§5.7).

`specnew` and `feature` are not in the owner's list and are included
anyway: each makes the same `goose_run` calls against the same PR as a
named arm, so leaving them out would leave the gate open for whoever
types the other command. The reasoning is `OD-GSP-FREEZE-001-004`'s,
reused (OD-GSP-SKEPTIC-001-018).

In the three `build`-shaped arms the Skeptic runs **before** `gsp ready`
(`bin/gsp:10269`, `:11269`), so the §3.3 conditions are checked on a PR
whose Skeptic verdict is already resolved or resolving. In `define`,
`specloop`, `specnew` and `loop` there is no `ready` call, so the arm
checks the record itself.

These seven call sites are the **PR points** and v1.2.0 changes none
of them: not their position, not their arms, not their stop, not their
message. Ask mode's call sites are a separate table in §5.13, run at a
different time, on a different subject, and an ask verdict never
satisfies a PR-point verdict or the other way round (FR-042,
OD-GSP-SKEPTIC-001-028). What the PR point gains is one printed line:
where the lineage has an ask record, the comment names it as
`prior ask verdict: <V> (<ask-id>)`, so the owner reads one lineage
rather than two unrelated questions (FR-041).

An arm that cannot **finish** its own automatic resolution within this
run — the fix round refuses at its own entry guard, the fix round or
the specpr round hits its own round cap, or the park itself fails —
exits 7 and prints the verdict, what the lane attempted, the reason
it did not finish (FR-034), and the exact command to resume
it (`gsp skeptic <pr>`, or, where the owner chooses to skip ahead of
the lane's own resolution, `gsp decide <pr> --skeptic proceed|slimmer`,
§5.7). That exit is a transient mid-resolution state, not a wait on an
owner command (`OD-GSP-SKEPTIC-001-019`, §2.7): the next run of the
same lane resumes and clears it. It does **not** retract the READY
acknowledgement: review did reach READY, the push-back and its
resolution are a separate fact, and clearing the ack would make the
next invocation pay for a re-review of a tree that already passed.

### 5.10 How this composes with ENS-GSP-FREEZE-001's "agreed" stop

Two stops, two different facts, in a fixed order. Both run before any
model call in their arm.

| | FREEZE guard 2 | the Skeptic stop |
|---|---|---|
| asks | is the document agreed? | was the Skeptic answered? |
| reads | the status block + records | the per-head record + `gh` |
| subject | the specification's text | the specification's PR head |
| cost | free (the tree) | one `gh` call |
| exit | 6 | 7 |

**The order is guard 2 first.** ENS-GSP-FREEZE-001 §0.3 fixes the rule
— "a refusal that is free MUST come before one that costs a `gh` call"
— and guard 2 reads the tree while this stop reads GitHub. So
`gsp build` and `gsp build-pr` check `agreed` first and the Skeptic
record second, and a document that is both not-agreed and
not-skeptic-answered is refused at exit 6 with the agreed message. Both
refusals name the other's existence in one line, so an operator who
clears the first is not surprised by the second.

**For an implementation PR, the two facts stay independent.** `agreed`
is a property of the specification that governs the PR; the Skeptic's
resolution is a property of the implementation PR's own head. A
governing specification can be perfectly agreed while the
implementation PR's own Skeptic resolution is still running — a
`gsp fix` round not yet landed, a park not yet written — and guard 2's
pass says nothing about that
(§5.7). The converse also happens: a `PROCEED` verdict says nothing
about whether `ADOPT` was accepted.

**For a specification PR, the owner's merge now satisfies both, by
design.** A `SLIMMER` on a specification PR is resolved by the same
merge that satisfies guard 2's `agreed`: the owner's merge of the spec
PR, with the verdict already posted on it, is both "this document is
now agreed" and "proceed as written" (§5.7, `answered: merge`). That
is the one case where the two stops are deliberately the same act,
because both questions are about the same PR and the owner has
exactly one act — the merge — to answer them with. The `unavailable`
and `RECONSIDER` cases on a specification PR do not share the act:
each resolves on its own — `unavailable` within the one
`goose_run skeptic` call, `RECONSIDER` by the park — while the PR is
still open, before guard 2 is satisfied, because the document is not
yet merged.

**Ordering in time.** ENS-GSP-FREEZE-001 is `Accepted` and not yet
implemented (there is no `tests/freeze` and no `libexec/gsp-freeze` in
the tree as of this document's date). Neither unit depends on the
other's code: the Skeptic's stop is written as its own check, and if
FREEZE's guard 2 lands first the Skeptic stop sits after it; if the
Skeptic lands first, guard 2 is inserted ahead of it when it lands.
`tests/skeptic` asserts its own stop's behaviour and never guard 2's.

### 5.11 Independence, quota, and the role tables

**Independence.** The Skeptic is a **checking role**. It reads work it
did not write and reports on it, which is exactly
ENS-GSP-INDEP-001 FR-008's class, so FR-009's family partition applies
to it: a rung whose model family is one of the branch's author families
is moved behind the independent rungs, and a rung identical to the
author's own model is dropped and the run refused.

ENS-GSP-INDEP-001 FR-008's list and FR-020's table are both **closed**,
and the reconciliation was **ordered, not argued**, in the shape
ENS-GSP-SPECQ-001 FR-019 established for `spec-paraphrase`: a follow-up
specification PR added `skeptic` to that document's FR-008 list and a
`skeptic` → `GSP_SKEPTIC_FALLBACK_` row to its FR-020 table, with its
own change file and version bump (FR-031 item 1). **That amendment has
merged** — ENS-GSP-INDEP-001 v1.0.8, 2026-11-22 — so the partition
above is normative text now, not a pending one.

The **code** half, ENS-GSP-INDEP-001 v1.0.8 named as this document's
implementing PR's own work, never that amendment's (ENS-GSP-INDEP-001
§5, last non-goal) — and `bin/gsp` already names `skeptic` in both
`INDEP_CHECKING_ROLES` and `indep_fallback_vars` (PR #195, merged
ahead of this unit's own implementing PR). FR-023 states what that
means for `gsp skeptic` at the implementing PR's own time.

**Its own pins.** `GSP_SKEPTIC_PROVIDER` and `GSP_SKEPTIC_MODEL` are the
steady-state override, read by `role_override SKEPTIC` exactly as
`SPEC_VERIFY_OVERRIDE` is built (`bin/gsp:52`).
`GSP_SKEPTIC_FALLBACK_PROVIDER` and `GSP_SKEPTIC_FALLBACK_MODEL` are the
one named fallback rung FR-020 gives a checking role: appended last by
`goose_run` itself, both halves or nothing, not cut by
`GSP_NO_FALLBACK`, and partitioned by FR-009 like any other rung.
`skeptic` joins `ladder_for`'s existing `spec-review|spec-verify|
spec-draft` case (FR-033) rather than taking a case of its own, so the
one `goose_run skeptic` call already walks that shared ladder before
this named fallback — no second walk. A `claude-acp` rung anywhere in
that ladder answers under FR-033's named schema strip, not silently
dead whenever Codex is the one rung spent (issue #215 item 1,
OD-GSP-SKEPTIC-001-033).

**No balanced-pair seat** (OD-GSP-SKEPTIC-001-011). `reviewer_pair`
(`bin/gsp:673-679`) names `pr-review`, `spec-review` and
`spec-verify` and nothing else; `spec-paraphrase` is a checking role
with no seat, and `tests/specq` asserts no `rr-spec-paraphrase.count`
is ever created. The Skeptic takes the same shape: its pin, the ladder,
then its fallback rung. Adding a seat would make the Skeptic's vendor
alternate round-robin with the reviewer's, which is the opposite of
what a second, independent opinion wants.

**Quota.** `quota_lane_gate skeptic "${SKEPTIC_OVERRIDE[@]}"` runs
before the clone, in the place ENS-GSP-QUOTA-001 FR-010 requires: a
lane whose every rung is spent must not pay for setup it cannot use.
The gate sees the role's pin, its fallback rung and the ladder, which
is what `quota_lane_gate` already assembles.

**The three budget tables.** `skeptic` gets a named arm in each, never
the catch-all:

| Table | Value | Why that value |
|---|---|---|
| `timeout_for` | 1500 | a reviewer's wall clock; 600 is not enough |
| `max_turns_floor` | 25 | the reviewer floor; a repo read needs it |
| `context_limit_for` | 160000 | the review group's window |

600 seconds is the catch-all and would be wrong for the same reason
`ENS-GSP-AMEND-001 FR-008` gives: a brand-new recipe name falling into
it "is not enough time to even read" the subject
(`bin/gsp:1772-1775`).

**Ask mode takes the same three rows and one smaller cap.** It is the
same role and the same recipe, so `timeout_for skeptic` and
`context_limit_for skeptic` are its values too; its turn cap is **12**,
not 25, because its subject is a brief and a map rather than a
repository, and it is passed by the arm with
`GSP_MAX_TURNS_SKEPTIC_ASK` as its override. No fourth table arm, no
new role name and no second pin pair (FR-043,
OD-GSP-SKEPTIC-001-030).

**Independence in ask mode, stated.** Ask mode runs before any writer
has touched the branch, so the author ledger ENS-GSP-INDEP-001 FR-007
fills is empty for that lineage and FR-009's family partition has no
author family to move a rung behind. The rung is the role's pin, then
the ladder, then its named fallback — the same selection §5.11 states
above, with the partition a no-op rather than a skipped step. This adds
no clause to ENS-GSP-INDEP-001 and FR-031's first follow-up covers the
role's listing for both modes at once.

**Telemetry.** `goose_run skeptic` writes the role's own rows in
`fallback.log`, the run ledger and `cap-invocations.jsonl` with no new
code, because those are keyed on the recipe name. The arm calls
`corr_pr_round "$pr" "$CORR_UNKNOWN"` — the PR is in scope and there is
no round, which is `ready)`'s own shape (`bin/gsp:7842`). Nine incident
kinds are added, each a countable fact §9 reads:
`skeptic-verdict`, `skeptic-stop`, `skeptic-unavailable`,
`skeptic-points-dropped`, `skeptic-skipped`, `skeptic-auto-slimmer`,
`skeptic-auto-proceed`, `skeptic-merge-resolved` and `skeptic-parked`.

### 5.12 What the Skeptic never does

- **It never grades.** No severity, no `findings[]`, no BLOCKER, no
  MAJOR. ENS-GSP-SPECQ-001 FR-012's boundary — never a finding, never
  graded — holds here word for word.
- **It never blocks a round.** It is not a round, is not counted by
  `next_round` or `posted_round`, consumes no round of
  ENS-WORKFLOW-001 §2.3's budget, and touches neither the case file nor
  ENS-GSP-CONT-001 FR-010's round cap.
- **It never loops on its own.** One verdict per head, and a per-PR run
  cap of 3 (FR-019) that counts the first judgment and every automatic
  fix or specpr round together — never an `unavailable` run, which
  charges nothing. There is no Skeptic round 2 on the same head and no
  re-raise of a point already resolved.
- **It never edits, directly.** The `skeptic)` arm itself runs in a
  detached clone with the push URL set to `DISABLED-BY-GSP`; it writes
  one comment, one record and incident rows, and nothing else. A
  resolution that writes — the one `gsp fix` or `gsp specpr` round
  (FR-034, FR-035), or the draft-and-label park (FR-036) — is a
  separate step the calling arm takes afterward, through the writer
  roles that already exist for it; the Skeptic's own code never
  becomes a write.
- **It never merges, and it never gates a merge.** H-05, M-01. The one
  exit-7 stop — reachable from `gsp ready`, `gsp build` and
  `gsp build-pr` — exists only while a resolution is still running and
  clears on its own; it refuses `gsp` commands, never a human with the
  merge button, and never an owner's command either
  (`OD-GSP-SKEPTIC-001-019`, §2.7).
- **It never passes silently.** Every path that cannot produce a
  verdict — a spent ladder, an invalid envelope, a `gh` failure, the
  run cap — writes an incident row and is resolved by FR-033–FR-036,
  never a silent pass (FR-021). In ask mode the same failure leaves
  the lane **not** drafting, with the same row (FR-043).
- **It never reviews code in ask mode.** No line, no test, no wording,
  no diff — there is no diff yet. The five areas of §5.13 are the whole
  depth, and a point outside them is dropped by code (FR-039).
- **It never writes the owner's brief for them.** A `SLIMMER` names an
  alternative; the revised brief is the owner's to write, and it is a
  new ask because the ask id is a digest of it (FR-037).
- **It never runs the gate.** Not `bash tests/run`, not a gate command
  of its own, and not the reviewer's mechanical checks — line length,
  YAML validity, execute bits, the suite. The review round at the same
  head is the evidence, handed down as `gates` (FR-045, FR-046).

### 5.13 Ask mode: the Skeptic before any drafting

Added in v1.2.0 on the owner's request of 2026-11-25: "Update the
adversarial brainstorm step that runs before define so it acts as a
skeptic reviewing the owner's ask, and make it a mandatory first step
before any implementation starts."

**Where the Skeptic runs, in order.**

| Point | When | Subject | Mode |
|---|---|---|---|
| ask | first, before any drafting | the owner's request | `ask` |
| spec PR | at READY, before hand-off | the document's PR head | `spec` |
| impl PR | at READY, before hand-off | the code PR's head | `code` |

The stops differ as the subjects do, but neither waits on an owner
command (§2.7): an unanswered `RECONSIDER` ask holds the arm only
**while the model call is in flight** (FR-040) — a `SLIMMER` ask holds
nothing, its points instead folding into the drafting call that
follows — and an unanswered PR verdict holds a PR from being reported
ready only until the Skeptic has run at all (§5.7).

Ask mode is the earliest and the cheapest of the three: at most one
model call per ask, against a brief and a map rather than a tree. It
**replaces neither** of the PR points, which are unchanged (§5.9,
FR-042).

**What it is for.** Two questions, the owner's own: (a) does the
request make sense; (b) is there a slimmer, easier or lower-effort way
to reach the same goal. Nothing else.

**How deep it goes, and no deeper.** Exactly five areas:

1. overall architecture;
2. components;
3. interactions;
4. user experience;
5. general overlaps with other existing functionality.

There is **no** line-level, code-level, test-level or wording review in
this mode. The recipe's ask-mode question set names the five and says
so in terms, every point carries an `area` key that MUST be one of
them, and a point outside the five is dropped by code with its reason
(FR-039). Anything outside the five is out of scope for this mode, not
a weaker point in it.

**The command.** `gsp skeptic --ask <brief>`, where `<brief>` is the
owner's brief text or `@<file>` in the shape `gsp define` already
accepts. The **ask id** is a digest of the target repository and the
brief text, twelve hex characters, printed by the arm as its first
line; it is the key everything about the ask is filed under
(OD-GSP-SKEPTIC-001-027). A revised brief is a different digest and so
a different ask, which is why nothing re-asks and nothing re-raises.

**Where it runs** (OD-GSP-SKEPTIC-001-024, narrowed 2026-11-28). First
in the arm, before any `goose_run` that drafts or researches:

| Arm | Ask mode | Why |
|---|---|---|
| `define` | always, first | starts new work from an owner brief |
| `specnew` | always, first | starts new work from an owner brief |
| `specpr` | always, first | an amendment is new work too |
| `feature` | always, first | starts new work from an owner brief |
| `impl` | only with a brief and no governing spec | otherwise asked upstream |
| `specloop` | never | continues an existing document's review |
| `loop` | never | continues an existing implementation's review |
| `fix` | never | acts on findings that already exist |
| `review` | never | reads a PR; starts nothing |
| `specreview` | never | reads a PR; starts nothing |
| `ready` | never | checks a PR that has been reviewed |
| `build` | never | the spec-PR Skeptic verdict already asked |
| `build-pr` | never, via its `exec` into `build` | the same |

The eight non-brief arms are listed to make the absence a decision
rather than an omission. `specloop`, `loop`, `fix`, `review`,
`specreview` and `ready` each continue work an ask already licensed,
so asking again mid-loop would spend a call to re-litigate a question
the owner answered. `build` and `build-pr` are listed for a different
reason: they take no brief at all, building instead from a merged
specification whose own Skeptic verdict — §5.9's PR point — already
asked the existence and slimmer-alternative questions on that
document. A retrofitted ask against them would substitute that
document's `## 1. Executive decision` section for an owner brief that
was never written, which is not a pre-drafting challenge and duplicates
the spec-PR point for every legacy lineage; the owner rejected exactly
that design on 2026-11-28, answering "go slimmer" to the Skeptic's own
verdict on this PR's head (OD-GSP-SKEPTIC-001-024). No build is gated
on a missing ask, and no backfill command is added: nothing is blocked
for a backfill to unblock.

**The one conditional arm, precisely.** `impl` is a call site only
where it is given a brief and `governing_specs()` on its argument
resolves nothing — a brief with a governing specification has been
through `define` or `specpr`, which asked.

**What it reads** (OD-GSP-SKEPTIC-001-025):

| Input | Source |
|---|---|
| the owner's brief | the `<change>`/brief argument |
| the top-level tree | one `ls`-shaped read of `$GSP_MAIN` |
| the spec index: every id and title | `gsp index`'s own output |
| the README's headings | the headings alone, not the bodies |
| the house rules | `constitution_text()` |
| the five areas, and the two questions | the recipe, mode `ask` |

That map is what makes the five areas answerable: architecture,
components, interactions, user experience and overlap are all readable
from a tree, a list of specification titles and a set of headings.
**Denied, by construction and for the same reason §5.3 denies the
review thread:** no source file in full, no test file, no diff, no
review history, no case file, no round file, no `$GSP_CACHE` path of
any kind, and no PR comment thread. Ask mode runs where there is no PR
at all, so §5.3's one honest residual — a model that chooses to read
the review over `gh` — does not exist here; there is nothing yet to
read.

**The verdict, and why neither further step waits on a command**
(OD-GSP-SKEPTIC-001-026, narrowed 2026-11-28). The vocabulary is
§5.5's, unchanged: `PROCEED`, `SLIMMER`, `RECONSIDER`, at most three
points, each naming one of the five areas and a concrete alternative.

- **`PROCEED`** — the lane continues, with no owner action. The record
  is written `answered: implicit` and says the answer was implicit,
  exactly as §5.7 does for a `PROCEED` at a PR head.
- **`SLIMMER`** — the lane **does not stop**. The surviving points —
  their areas and alternatives — pass into the arm's own drafting call
  as one additional, advisory input, and the record is written
  `answered: auto-slimmer`. The owner's own preferences, already
  stated in the brief, stay binding and win over any point: a point is
  advisory, not an instruction, and the writer never overrides
  something the owner stated in order to take one. For each point the
  writer's own output records a disposition — `taken`, or
  `taken: false` with a one-sentence reason — which the PR the arm
  later opens makes visible (FR-041). No owner action is needed to
  reach this: the question was asked and the answer folded into the
  one call that was already going to run.
- **`RECONSIDER`** — the lane **stops before any drafting**, prints
  the verdict and its points, and the arm exits **0** and moves on to
  other work — exactly as a PR-head `RECONSIDER` parks its PR rather
  than stopping (§5.7, `OD-GSP-SKEPTIC-001-019`). Nothing was drafted,
  so the stop is free to take unattended and the owner is never
  blocked waiting on it. Two things can happen next, neither of them a
  wait:
  1. a revised brief is re-run — a new ask, because the id is a digest
     of the brief;
  2. the owner records `gsp decide --ask <ask-id> --skeptic proceed` as
     an optional override, which a later re-run of the *same* brief
     then honours with no second model call.

That override exists for `RECONSIDER` only: a `PROCEED` or `SLIMMER`
record never stopped, so there is nothing on either to override, and
`gsp decide --ask … --skeptic proceed` against one refuses, naming the
verdict. No third way out of a `RECONSIDER` exists, and the override is
not available to an agent: `gsp decide --skeptic` is the owner's in
both its forms (§5.7), no recipe names it, and `tests/skeptic` asserts
that (FR-040).

**What the stop costs when it fires.** Only `RECONSIDER` stops now
(R4, OD-GSP-SKEPTIC-001-026). When it does: nothing drafted, nothing
pushed, no PR opened, no round spent. That is the whole value of
moving the question earlier: the v1.0.0 stop fires after a document
exists and three rounds have argued it; this one fires while the
cheapest change is still free. A `SLIMMER` costs less still — its
points ride along inside the drafting call that was already going to
run, so moving the question earlier buys a cheaper correction, not a
stop, for the case the owner judged worth taking as an input rather
than a wait (§0.4, `-026`).

**The record, and what the PR later shows**
(OD-GSP-SKEPTIC-001-027). One file per ask,
`$GSP_CACHE/skeptic/ask-<askid12>.json`, in §5.6's format with
`mode: ask`, holding the filtered envelope, the verdict, the five-area
drops with reasons, `brief_digest`, a `decision` object absent until
the owner writes one on a `RECONSIDER`, and — on a `SLIMMER` — a
`dispositions` object the drafting call fills in, one entry per
surviving point: `taken: true`, or `taken: false` with a one-sentence
`reason`. A point the writer's own output never mentions is rendered
`no disposition recorded`, which is not a validation failure and not a
new gate (R1, R2, OD-GSP-SKEPTIC-001-026). When the lane that ran the
ask later opens its PR, five hand-offs follow — four of them this
unit's — each with a named producer and a named consumer (FR-041):

| Hand-off | Produced by | Consumed by |
|---|---|---|
| the ask block in the PR body | the arm that opens the PR | the owner |
| point dispositions in the ask block | the arm's drafting call | the owner |
| `ask_id` in the per-head record | `gsp skeptic <pr>` | `gsp-skeptic record` |
| the `prior ask verdict` line | `gsp skeptic <pr>` | the owner |
| `Skeptic-Ask:` in the receipt | FR-031's third follow-up | `gsp receipts` |

The fifth row is the one this unit does not write: the receipt's own
fields are ENS-GSP-PROV-001's (§0.3), so until that follow-up merges
the ask id is reachable from a receipt only by reading the PR body it
names, and FR-041 says so rather than claiming a link that is not
there.

**The off seam, the quota gate and the budget**
(OD-GSP-SKEPTIC-001-030). `GSP_SKEPTIC=off` disables ask mode exactly
as it disables the PR points, and each skip writes one
`skeptic-skipped` incident row through the same `skeptic_skip_row`
(`bin/gsp:4690`), naming the arm and the ask id in place of a PR.
`quota_lane_gate skeptic` runs before the map is read. The role,
its pins (`GSP_SKEPTIC_PROVIDER`/`_MODEL`), its fallback rung and its
incident kinds are the ones §5.11 and FR-027 already define — **no new
role** — and the only budget difference is the smaller turn cap of 12
(§5.11, FR-043).

**The order inside the arm**, cheapest refusal first, the shape §5.1
fixes for the PR point:

1. `subcmd_help`, then the brief argument — an empty brief is a
   refusal, not an ask;
2. the ask id;
3. the `GSP_SKEPTIC=off` seam — free, a skip and not a refusal;
4. the ask record — free: an existing record of any verdict exits 0
   with no model call, reprinting it; what the calling arm then does
   with a `SLIMMER` or `RECONSIDER` verdict is FR-040's rule, not this
   step's;
5. `quota_lane_gate skeptic`;
6. the map;
7. the model call;
8. the envelope, the budget and the five-area filter;
9. the record, then the printed verdict.

## 6. Alternatives considered

One block per option: the option, why it was rejected, and who rejected
it. Blocks rather than a table because H-01 bounds every line at 80
columns and a three-column table of reasons cannot hold one.
`Rejected by owner` is used only where the problem statement or issue
#171 states the call, which is an accepted record;
`Rejected by drafter (proposed)` is a delegated call the owner may
still reverse (ENS-WORKFLOW-001 FR-020);
`Rejected by drafter, accepted by owner` marks a conclusion reached
under a delegated call the owner has since reviewed and left standing,
named by the record's id and its `accepted` date — distinct from
`Rejected by owner`, which names a call the problem statement made
directly. No rejection here is attributed to a named person or to a
maintainer.

**Widen `spec-review` check f so the reviewer asks the question.**
*Rejected by owner* — issue #171 asks for "a new built-in gsp lane"
whose read is made "with fresh eyes and the whole repository in view".
The spec reviewer is handed a document and nine parameters, three of
which exist to carry prior rounds' conclusions forward (§2.3), so the
reviewer is the one role that structurally cannot have fresh eyes. It
is also the status quo and it does not fire: §2.2 shows check f's OWNER
route has no input that could license it.

**Fix ENS-GSP-SPECQ-001 FR-012 instead — hand `spec-review` the
brief.**
*Rejected by drafter, accepted by owner* — OD-GSP-SKEPTIC-001-016,
`accepted` 2026-11-22. It would
make check f's question askable under `specnew` and `research` only, and
`define` and `specpr` — the two entry points this corpus actually uses
— still have no brief to hand over. It is also the wrong role: a brief
written before drafting cannot name an alternative the drafted document
invented. The plumbing defect is recorded in §2.2 and named as a
follow-up; it is not this unit's repair.

**Make the Skeptic a review round, graded like any other.**
*Rejected by owner* — the problem statement says the Skeptic "never
grades, never loops". Grading would put it inside
ENS-WORKFLOW-001 §2.3's three-round budget and
ENS-GSP-CONT-001 FR-010's cap, so the push-back would compete with
defect review for rounds, and the first thing a round-pressed loop drops
is the item that cannot block.

**Advisory only: post the verdict and let the lane continue.**
*Rejected by owner* — `OD-GSP-SKEPTIC-001-001`: "the PR waits for the
owner's final recorded decision before it can proceed". An advisory
line in an unattended overnight lane is a log nobody reads; the same
argument ENS-GSP-FREEZE-001 §6 makes against warning instead of
refusing applies unchanged.

**A size threshold — skip the Skeptic on small PRs and bug fixes.**
*Rejected by owner* — `OD-GSP-SKEPTIC-001-002`: "EVERY PR gsp drives
gets the step … small ones and bug fixes included. No size threshold
skips it." A threshold is also the easiest thing in the world to fall
under: three of the four cheapest PRs to review are the ones where a
slimmer alternative is most likely to exist.

**Give the Skeptic the review thread, so it can see what was already
argued.**
*Rejected by owner* — the problem statement is explicit: "it is NOT
given the review thread or the case file findings, so it is not anchored
on the rounds that got the PR to READY". §2.3 is the evidence: every
context-carrying mechanism ENS-GSP-CONT-001 added is a mechanism for
agreeing with the previous round.

**Per-repository configuration: let each repository supply its own
question set.**
*Rejected by owner* — `OD-GSP-SKEPTIC-001-005`: "gsp tooling only, no
per-repository code". A per-repository question file would also be the
first thing a repository under time pressure empties.

**Two recipes, `skeptic-spec.yaml` and `skeptic-code.yaml`.**
*Rejected by drafter (proposed)* — OD-GSP-SKEPTIC-001-006. The two
modes share everything that costs anything: the fresh-context parameter
list, the response schema, the budget, the verdict vocabulary, the
provider pin and the independence class. They differ in one closed list
of questions. Two recipes would double every table this unit touches —
`timeout_for`, `max_turns_floor`, `context_limit_for`,
`INDEP_CHECKING_ROLES`, `indep_fallback_vars`, the quota gate, the
calibration cohort, two H-03 version bumps — and
ENS-GSP-HYG-001 removed recipe forks from this repository for exactly
that reason.

**Reuse the `pr-review` or `spec-review` recipe with a different
`focus` string.**
*Rejected by drafter (proposed)* — the focus string is one of the
inputs §5.3 denies, and those recipes' whole frame is the frame this
unit must not have: a severity ladder, a `findings[]` array, a round
number, a case file and a verdict enum of READY/NOT READY. Reusing them
would mean suppressing most of two prompts and then asserting the
suppression held.

**Add `PROCEED`/`SLIMMER`/`RECONSIDER` to ENS-GSP-VERD-001's
`VERDICT_ENUM` and reuse the whole verdict module.**
*Rejected by drafter (proposed)* — OD-GSP-SKEPTIC-001-017. It couples
two units' release ordering — the Skeptic's implementing PR could not
land until a VERD-001 amendment specpr merged — and it puts two
unrelated vocabularies in one enum that `verdict_is_ready`,
`is_decide`, `mismatch` and four `render` kinds all branch on. Calling
`extract_candidate` costs one `importlib` load and borrows the part
that is genuinely hard (the four capture shapes).

**Duplicate the capture scan inside `libexec/gsp-skeptic`.**
*Rejected by drafter (proposed)* — OD-GSP-SKEPTIC-001-017. Forty lines
of "find the last JSON object in a `goose run` transcript", maintained
twice, is the precise defect this unit's own code-mode question 3 exists
to catch. A lane that asks "is anything completely new where something
existing should have been used" may not ship as the answer.

**A clone of its own, `$REVIEWS/skeptic-pr<N>`.**
*Rejected by drafter (proposed)* — OD-GSP-SKEPTIC-001-010. A second
full clone per PR on disk, a second lock, a second place that writes
`DISABLED-BY-GSP`, and a second copy of the behind-limit check — for a
tree the review clone already holds at the same head. The lane runs
after review, never beside it, so sharing the lock costs no waiting.

**A balanced-pair seat, so the Skeptic alternates vendors round-robin
with the reviewer.**
*Rejected by drafter (proposed)* — OD-GSP-SKEPTIC-001-011. Parity is a
reporting property of the review rota (ENS-GSP-INDEP-001 FR-019); the
Skeptic wants a *second, differently-shaped* opinion, and a rota that
sometimes hands it the same vendor that just reviewed is the opposite
of that. `spec-paraphrase` is the precedent: a checking role with a
fallback prefix and no seat.

**One verdict per PR rather than one per head.**
*Rejected by drafter (proposed)* — OD-GSP-SKEPTIC-001-014. That is
exactly the shape `agabuza/ensans-storefront#71` had for its recorded
deviation, as ENS-GSP-FREEZE-001 §2.1 records: one answer, then five
further changes travelling under it. A *go slimmer* answer is expected
to change the diff, so a per-PR answer would license the change it
objected to.

**Re-run the Skeptic on every push.**
*Rejected by drafter (proposed)* — OD-GSP-SKEPTIC-001-008. A fix round
pushes once or twice per round, so a per-push trigger multiplies the
cost by the round count and asks the owner a question about a tree that
has not been reviewed yet. Running only at a READY head bounds the cost
to at most one call per READY head (§5.8 case 3).

**No off switch at all, the way ENS-GSP-INDEP-001 FR-016 has none.**
*Rejected by drafter (proposed)* — OD-GSP-SKEPTIC-001-012. `tests/run`
drives `gsp define`, `gsp build` and `gsp build-pr` over fixtures and
would reach a real model call from the gate; `GSP_QUOTA`,
`GSP_ASBUILT_AUTO` and `GSP_METRICS_AUTO` are each an existing seam of
exactly this shape (`tests/run:21`, `:28`, `:36`). The seam is made
visible rather than denied: every skip writes a `skeptic-skipped`
incident row, so §9 can count a host that quietly turned the lane off.

**Require an explicit recorded owner decision for `PROCEED` too.**
*Rejected by drafter (proposed)* — OD-GSP-SKEPTIC-001-007, which the
problem statement asks be recorded as a proposed OD the owner can flip
to "always explicit". On the expected distribution most verdicts are
`PROCEED`, so an explicit click there would add a step to the common
case and teach the owner to answer without reading. Under H-05 the
merge is already an act only the owner can perform, so a `PROCEED` that
merges has been decided by the only party that could decide it.

**Record the owner's answer as a decision record in `specs/`.**
*Rejected by drafter (proposed)* — the answer is about one pull
request's head, not about the corpus, and a record under
`specs/**/decisions/` outlives the head it answered. It is also
unreachable: ENS-GSP-FREEZE-001 guard 1 refuses an implementation PR
that writes under `specs/`, so an implementation PR could not record
its own Skeptic answer that way at all.

**Let the Skeptic open the slimmer PR itself.**
*Rejected by drafter (proposed)* — a checking role that writes has
destroyed the independence that made it worth running, which is the
argument `bin/gsp:10963-10965` already makes for `spec-verify` reporting
drift rather than repairing it. *Go slimmer* routes to `gsp specpr` or
`gsp fix`, roles that already exist for writing.

**Let an unavailable Skeptic pass the PR through.** *Rejected by owner* — the
problem statement: "An escape for an unavailable Skeptic (all rungs
spent/failed) must fail visibly, not silently pass." FR-021 makes it a stop
with an incident row. *Narrowed, now stated directly in FR-021* (the
superseded `-020` drew this line; `OD-GSP-SKEPTIC-001-032` only widened the
ladder): once `goose_run`'s own ladder has failed on every rung, an
unavailable Skeptic no longer stops the PR — but it still fails **visibly**,
with the incident row and a posted comment stating the Skeptic could not run,
never a silent pass. The original rejection stands for a silent pass; it does
not stand for a visible, non-blocking one.

**Invent a new, persisted code-PR-to-specification provenance
mechanism — a PR-body `Specification:` line, or a commit trailer,
written by every entry point that opens an implementation PR and read
back by the Skeptic.**
*Rejected by drafter (proposed)* — no entry point writes such a line
today, so this would be a writer-side change to `gsp impl`, `gsp
build` and `gsp build-pr` as well as a reader-side change here, each
landing on its own release schedule, for a fact §5.3's three-step
resolution already recovers wherever `gsp` itself produced the PR
traceably. The PRs that resolution cannot reach — hand-written ones,
or ones from before this mechanism existed — would still resolve to
nothing, so the new machinery would narrow the no-provenance case
without removing it. Making the specification optional in FR-005
removes the need to reach for a wider mechanism at all: the no-spec
sentence is a complete answer, not a gap one more input could close.

**Keep `gsp decide <pr> --skeptic` as the required way to clear a
`SLIMMER` or `RECONSIDER`, as `OD-GSP-SKEPTIC-001-007` originally
specified.**
*Rejected by owner, 2026-11-26* (`OD-GSP-SKEPTIC-001-019`, §2.7) —
quoted in full there: "I should not have to be involved in the
workflow at all. It should be fully organized and orchestrated by the
agent running it (you) or within the GSP functionalities themselves."
Three overnight PRs (#168, #193, #196) sat on exactly this requirement
the night of 2026-11-25/26. The flag is kept as an optional override
(§5.7) because an owner who wants to answer by hand still may; it is
the requirement that a human answer before the lane can continue that
is reversed.

**Keep the EGM brainstorm as the step before `define`, and require it
rather than building ask mode.**
*Rejected by owner* — the 2026-11-25 request asks for a skeptic step
that `gsp` runs and that no entry point can skip. EGM's brainstorm is a
Claude Code plugin an operator installs, runs interactively and may
forget (ENS-GSP-SKILL-001 §0.7); an unattended `gsp define` at 02:00
cannot run it at all, and a mandatory step a lane cannot execute is not
a gate. It stays available as an optional companion, which is the only
part of it this corpus can keep honestly
(OD-GSP-SKEPTIC-001-029).

**Run ask mode in every arm, including `specloop`, `loop` and `fix`.**
*Rejected by drafter (proposed)* — OD-GSP-SKEPTIC-001-024. Those arms
continue work an ask already licensed, so a second ask would re-ask a
question the owner answered, spend a call per round, and make the
answer depend on which arm the operator happened to type. The arms that
*start* work from a brief are the ones a brief can be challenged in,
and they are the five in §5.13's table.

**Retrofit ask mode onto `build` and `build-pr`, keyed by a lineage
lookup, for lineages missing an ask.**
*Rejected by owner, 2026-11-28* — this PR's own round-8 head
(`f2a310139ccac27d48478941235ace9668cb5450`) carried exactly this
design; the Skeptic's verdict on it named the defect: substituting the
specification's `## 1. Executive decision` section for the owner's
brief is not a pre-drafting challenge, it duplicates the spec-PR
Skeptic point for every legacy lineage, and the `lineage`/`brief_source`
fields it needs exist for no other call site. The owner answered the
posted `go slimmer` option (`gsp decide 192 --skeptic slimmer`,
2026-11-28T00:21:53+01:00), narrowing `OD-GSP-SKEPTIC-001-024` to the
five arms that receive an actual owner brief before drafting
(constitution H-07). `build` and `build-pr` instead rely on the
specification-PR Skeptic verdict they already carry (§5.9); no build is
gated on a missing ask, so no backfill command is added either.

**Give ask mode the repository, not a map.**
*Rejected by drafter (proposed)* — OD-GSP-SKEPTIC-001-025. The five
areas the owner fixed are all answerable from a tree, a list of
specification titles and a set of headings; a full tree read buys
depth the owner excluded in the same sentence, and it buys it at the
context and wall-clock cost of a review, on a step that now runs
before every piece of new work. The honest version of "read more" is
"review deeper", which is out of scope (§4).

**Let ask mode read the review history of the work it is asked about.**
*Rejected by drafter (proposed)* — OD-GSP-SKEPTIC-001-025. §2.3's
argument applies a fortiori: a model shown the rounds that argued a
previous version of this work into existence has been argued into the
new one before it reads the brief. Fresh context is the property the
whole unit exists to create (§5.3).

**Advisory ask mode: print the push-back and draft anyway.**
*Rejected by owner, narrowed 2026-11-28* — the 2026-11-25 request makes
the call itself "a mandatory first step before any implementation
starts", and that stays true in full: nothing skips the ask, and
`RECONSIDER` still stops the arm before any drafting
(`OD-GSP-SKEPTIC-001-026`). What the 2026-11-28 narrowing changes is
`SLIMMER` only, and not into the alternative rejected here: its
surviving points are not a line nobody reads, they are a required,
disposed input the writer must account for one point at a time, and
the ask block in the PR body makes every disposition visible (§5.13,
FR-040, FR-041) — a world apart from printing a verdict nothing
downstream is bound to look at.

**A new `ask` role with its own recipe, pins and budget arms.**
*Rejected by drafter (proposed)* — OD-GSP-SKEPTIC-001-030. It is the
same job, the same vocabulary, the same evidence discipline and the
same owner route; what differs is one closed question set and one turn
cap, which is exactly the difference `mode` already carries for `spec`
and `code` (OD-GSP-SKEPTIC-001-006). A second role would double five
tables, the quota gate, the calibration cohort and the independence
listing for no capability.

**Key the ask record by branch, by specification path, or by date
instead of a digest of the brief.**
*Rejected by drafter (proposed)* — OD-GSP-SKEPTIC-001-027. At ask time
there is no branch, no PR and often no document path: the brief is the
only thing that exists, so it is the only thing the key can be made
of. A digest also gets the re-ask rule for free — a revised brief is a
new id, and an unrevised one is the same id — where a date-keyed record
would re-ask an unchanged brief and a path-keyed one would answer for a
document nobody has written yet.

**Record the ask verdict on the PR only, once a PR exists.**
*Rejected by drafter (proposed)* — OD-GSP-SKEPTIC-001-027. The whole
point of the stop is that it fires when no PR exists; a record that
waits for one cannot block the drafting call that would create it. The
record is written first and carried into the PR body afterwards, which
is the same order §5.6 uses for the comment and for the same reason.

**Let an ask verdict satisfy the PR points, or the reverse.**
*Rejected by drafter (proposed)* — OD-GSP-SKEPTIC-001-028. They ask
different questions about different artefacts: "should this be built"
against a brief, and "is this the right change" against a diff. A
`PROCEED` on a brief says nothing about the document that brief
produced — which is precisely the case §5.8's per-head rule exists to
catch one level down.

**Assert ask mode in prose and leave the five areas to the prompt.**
*Rejected by drafter (proposed)* — OD-GSP-SKEPTIC-001-031. §3.2's
lesson is this unit's own: a denial that lives in a prompt is a
request, and the recipe's declared parameters plus a fixture are what
make it a property. So the five areas are an enum `code` checks, the
stop before drafting is a fixture that fails if `goose` is called at
all, and the question set's depth is a recipe-content assertion.

## 7. Risks and failure modes

One block per risk: what breaks, who or what notices it, and either the
mitigation or the decision that accepts it. "Nobody notices" is used
where it is the truth.

**One more cloud call on every PR `gsp` drives.**
*Noticed by:* the operator, in `gsp usage`, and `gsp metrics`'s weekly
snapshot.
*Mitigation, partial:* the call is bounded three ways — once per READY
head, at most 3 runs per PR (FR-019), and a 1500s/25-turn budget
(FR-025) against a prompt whose output is capped at 400 words. A
re-run at a judged head costs nothing (§5.1), and §5.8 case 1 makes a
rebase free. *Accepted by owner:* `OD-GSP-SKEPTIC-001-002` requires
the step on every PR with no size threshold, so the cost is the price
of the decision, not an oversight. §9 counts it.

**The same-vendor fallback rung carries the run, and the push-back is
a model of the author's own family.**
*Noticed by:* the posted provenance line
(ENS-GSP-INDEP-001 FR-014) and one `used-fallback-rung` row in
`fallback.log`.
*Mitigation, partial:* FR-009 drops a rung *identical* to the author's
model outright and refuses the run; a same-family, non-identical rung
is moved last and runs only when nothing independent is left. So the
weakest case the Skeptic can reach is a different model of the author's
family, labelled as such on the PR. The residual is accepted for the
same reason `OD-E00-1` accepted it for review: a Skeptic that parks
until a vendor recovers is a lane that stops overnight.
*And:* FR-031's INDEP amendment has merged (v1.0.8, 2026-11-22), so
the partition is normative, and `bin/gsp` already names `skeptic` in
`INDEP_CHECKING_ROLES` (PR #195, merged ahead of this unit's own
implementing PR) — FR-023 states what that means for `gsp skeptic`
at the implementing PR's own time (§5.11).

**A Skeptic that always says `PROCEED`.**
*Noticed by:* §9's verdict mix, which is the metric this unit exists to
make countable: verdicts by value over a window, per mode.
*Mitigation, partial:* the budget filter can only ever push a verdict
*down* toward `PROCEED` (§5.5), so a `PROCEED`-only run is a model
property and not a code one, and the fixture suite pins the filter's
direction. There is no code mitigation for a compliant model, and
pretending otherwise would be the dishonest answer. What exists is the
measurement and the pins: a role whose verdict mix is 100% `PROCEED`
over a window is a role to re-pin, and `GSP_SKEPTIC_PROVIDER`/`_MODEL`
is how.

**A Skeptic that objects to everything, and the owner answers
`proceed` reflexively.**
*Noticed by:* §9's answered-outcome mix — `proceed` against `slimmer`
— read beside the verdict mix.
*Mitigation:* the evidence rule is the whole defence. A point with no
concrete alternative or no citation is dropped by code (FR-010), and a
verdict whose every point was dropped becomes `PROCEED` with an
incident row. A model cannot produce a blocking verdict without
naming something that exists.

**Round churn: an automatic `gsp fix` round, a new push, another
`SLIMMER`, and again.**
*Noticed by:* the operator, at the run cap's message.
*Mitigation:* the per-PR run cap of 3 (FR-019,
OD-GSP-SKEPTIC-001-008). Reaching it stops further automatic fix or
specpr rounds: in code mode the last `SLIMMER` is then resolved as
`auto-proceed`, exactly as the acceptance exception already resolves
one (§5.7), so the cycle ends with a record rather than with a PR that
nothing can move. In spec mode nothing further is owed — the owner's
merge was always the pending decision (§5.7) — so the cap has nothing
to end there.

**An automatic slimmer trims something the owner wanted.**
*Noticed by:* the owner, reading the PR before merging it — the
record and the comment both say which alternative was taken and why.
*Mitigation, partial:* the merge is still the decision (§5.7): nothing
is ever applied without the posted record being visible on the PR
first, and a spec-mode slimmer scope is applied only when it does not
contradict a requirement the owner's own brief stated. There is no
code mitigation beyond that for a code-mode `gsp fix` round that took
a worse alternative than the owner would have chosen — the same
residual every automatic fix round carries, now exercised without a
human gate in front of it. *Accepted:* `OD-GSP-SKEPTIC-001-021`,
`-022` — the cost of the owner's 2026-11-26 request (§2.7) is this
risk, not an oversight, and the posted record is what makes it
reviewable after the fact rather than invisible.

**A PR evades the Skeptic by reaching READY four times.**
*Noticed by:* the `skeptic-run-cap` incident row, and §9's count of
PRs that hit the cap.
*Accepted:* the cap is the lesser of two failures. Without it the
exchange is unbounded; with it, a determined evader gets a PR whose
last verdict is whatever run 3 said — and in code mode an unresolved
`SLIMMER` there is resolved `auto-proceed` (§5.7), never left blocked.
The only evasion the cap actually grants is three `PROCEED`-then-change
cycles, or three auto-resolved `SLIMMER` cycles, which the owner's
merge still sees either way.

**An operator exports `GSP_SKEPTIC=off` in a shell profile and
silently disables the lane for every PR on that host.**
*Noticed by:* nobody reading the terminal. This is the honest answer
and it is the general weakness of an environment-variable seam.
*Mitigation, partial:* one `skeptic-skipped` incident row per skipped
command, so §9's count finds it even when no human read the output, and
`gsp help` documents the variable as a seam rather than a knob
(OD-GSP-SKEPTIC-001-012).

**`gsp decide --skeptic` is run by an agent rather than by the owner.**
*Noticed by:* the `by=<login>` field in the posted decision comment,
and nothing else automatically.
*Mitigation, partial:* no recipe in this repository names the flag and
`tests/skeptic` asserts that (FR-015), so an agent `gsp` drives cannot
reach it by following its own instructions. Beyond this corpus's own
roles the limit is the `gh` token's, which is the same limit the merge
button has under H-05. *Accepted:* requiring a merged artefact, the way
ENS-GSP-FREEZE-001 §5.6's guard-2 override does, would deadlock — the
PR being decided is not merged yet.

**The Skeptic reads the PR's review thread over `gh` anyway and is
anchored after all.**
*Noticed by:* nobody. A model that chose to look leaves no trace the
arm can see.
*Mitigation, partial:* the arm passes no path into `$GSP_CACHE` and the
recipe declares none of the seven denied parameters (FR-006), so the
anchoring context is not handed over; the prompt instructs the role not
to read the PR's reviews. That last clause is prose and is recorded
here as prose. A stronger guarantee would need a sandbox the
orchestrator does not have.

**The mode decision misclassifies a PR.**
*Noticed by:* the operator, immediately: the posted comment names its
mode in the marker and in its first line.
*Mitigation:* the rule is two clauses over a file list (§5.2) with no
model call, and `tests/skeptic` pins it over five fixture file lists —
specs-only, code-only, mixed, generated-state-only, and a repository
with no `specs/` tree at all.

**A repository with no `specs/` and no conventions file gets a
content-free code-mode read.**
*Noticed by:* the owner, reading a comment whose points all cite the
diff and nothing else.
*Accepted:* `OD-GSP-SKEPTIC-001-005` requires the lane to work in any
repository `gsp` runs against. Code mode's questions 3 and 4 — is
anything new where something existing should have been used, is
anything redundant — are answerable from the tree alone, which is the
floor the evidence rule enforces anyway.

**`gsp build` cannot resolve which PR produced the specification, and
builds unchecked.**
*Noticed by:* the operator, at a loud note, and a
`skeptic-unresolved-spec-pr` incident row.
*Accepted:* OD-GSP-SKEPTIC-001-015. Three resolution steps are tried —
`$GSP_SOURCE_SPEC_PR`, the receipts ledger, then the merge commit that
brought the document to the base — and refusing every `gsp build` whose
lookup failed would stop all building over a provenance gap that
`gsp build-pr` does not have. `gsp build-pr`, which is handed the PR
number, never takes this path.

**Exit 7 collides with a code ENS-GSP-FREEZE-001's implementation
later claims.**
*Noticed by:* `tests/skeptic` and `tests/freeze`, whichever lands
second, and by `gsp help`'s exit-code table.
*Mitigation:* 6 is reserved here and not used
(OD-GSP-SKEPTIC-001-013); this unit takes 7, which no arm of `bin/gsp`
returns today.

**A `gh pr comment` that fails after the model call, so a paid verdict
is lost.**
*Noticed by:* the operator, at the arm's failure.
*Mitigation:* the record is written **before** the comment is posted
(FR-012), so the verdict survives a posting failure and a re-run posts
it from the record with no second model call. There is no outbox: the
Skeptic is not a round, so `outbox_queue`'s round-numbered contract
does not fit it, and the record plus a free re-run covers the same
ground.

**The verdict mix stays flat because the role's calibration cohort
mixes two modes.**
*Noticed by:* nobody; it shows up only as a turn cap that fits neither
mode well.
*Accepted:* OD-GSP-SKEPTIC-001-006. One recipe means one
`recipe_title`, which is what `role_of()` groups a calibration sample
by (ENS-GSP-CALIB-001 FR-005), so spec-mode and code-mode runs share a
cohort. The floor of 25 is the reviewer floor and binds either way;
splitting the cohort is a reason to split the recipe, and `revisit_when`
on `-006` names exactly that trigger.

**A mandatory gate in front of every lane that starts work — latency on
every piece of new work, including an ask that is only a wording
tweak.**
*Noticed by:* the operator, who waits for it before anything is
drafted on a `RECONSIDER`; and §9's ask counts, which separate asks
that stopped a lane (`RECONSIDER`) from asks that passed or were
folded into drafting (`PROCEED`, `SLIMMER`).
*Mitigation, partial:* ask mode is the cheapest of the three points by
construction — one model call, a 12-turn cap (§5.11), a map rather
than a tree, and an output capped at three points — and an answered
ask is free to re-run, so a lane re-entered after an owner answer pays
nothing. For the wording-tweak case the honest statement is that the
cost is paid: a brief reading "rename the column header" still buys one
ask, because the seam that could skip it is a size threshold, and
`OD-GSP-SKEPTIC-001-002` refused one for the PR points on the ground
that a threshold is the easiest thing in the world to sit just under.
The same reasoning holds here and the same answer is taken: no
exemption by size, label or repository. What a wording tweak *does* get
is the cheapest possible `PROCEED` — the five areas have nothing to say
about it, so every point is dropped as `outside the five areas` and the
verdict is corrected down to `PROCEED` by code (§5.5, FR-039), which
needs no owner action at all (§5.13).
*Accepted:* the owner's 2026-11-25 request makes the step mandatory in
terms. §9 counts the latency's frequency so the decision can be
revisited with numbers rather than impressions, and
`OD-GSP-SKEPTIC-001-024` names the one-line reversal — dropping an arm
from §5.13's table — if it is.

**A Skeptic that wanders into the gate anyway, duplicating the
reviewer's own work and spending its own wall clock on it (issue
#364).**
*Noticed by:* `tests/skeptic`'s recipe-content check (FR-045), and,
after the fact, the incident rows §2.9 counts.
*Mitigation, partial:* FR-045's instruction and FR-046's handed-down
gate result leave the role nothing to go looking for, so there is
nothing left for it to go looking for. There is no code mitigation for
a model that reads the sentence and runs the suite anyway, the same
residual every prose instruction in this recipe already carries
(§5.3's "the one honest residual"); what changes is that the model is
no longer *uninstructed*, which PR #347's own log shows it was.
*Accepted:* a stronger guarantee would need a sandbox this
orchestrator does not have, exactly as §5.3 already accepts for the
review-thread residual.

## 8. Functional requirements

### 8.1 The command, the recipe and the fresh context

| ID | Requirement |
|---|---|
| **FR-001** | `gsp skeptic <pr>`: one bounded run, safe to re-run. |
| **FR-002** | One new `recipes/skeptic.yaml` with a `mode` parameter. |
| **FR-003** | Mode is decided by code from the PR's file list. |
| **FR-004** | The spec-mode question set is a closed list of three. |
| **FR-005** | The code-mode question set is a closed list of four. |
| **FR-006** | The denied inputs are absent from the parameter list. |
| **FR-007** | The review clone block is extracted and reused, not copied. |

**FR-001.** `bin/gsp` gains one `skeptic)` arm. `SUBCMD_USAGE[skeptic]`
carries its usage, whose first line begins `usage: gsp skeptic <pr>`,
and `subcmd_help skeptic "${1:-}"` is the arm's first statement,
followed immediately by `need_pr "${1:-}" skeptic` — before any cache
write, `gh` call, clone or model call. The arm makes **at most one**
`goose_run` call, posts **at most one** comment and writes **one**
record. The ten ordered steps of §5.1 are the arm's order.
*Acceptance:* `tests/skeptic` asserts `gsp skeptic --help` prints the
usage and exits 0 having created nothing under `$GSP_CACHE` and made no
`gh` call; that `gsp skeptic notanumber` dies on `need_pr`; that
`grep -c 'goose_run skeptic' bin/gsp` is 1; and that a second
invocation at the same head makes no `goose_run` call and posts no
second comment, while `GSP_FORCE=1` makes exactly one of each.
`tests/prguard`'s completeness list gains `skeptic`.

**FR-002.** One new `recipes/skeptic.yaml`, version `1.0.0`, title
`Skeptic`, pinned to a frontier checking rung, declaring a top-level
`response.json_schema` for §5.5's envelope and a `mode` parameter whose
three permitted values are `spec`, `code` and `ask` (v1.2.0: `ask` is
the third, FR-037). There is no second Skeptic
recipe (OD-GSP-SKEPTIC-001-006). H-03 binds every later change to it
to its own `version:` bump.
*Acceptance:* `tests/skeptic` asserts the file parses as YAML, declares
`mode`, declares a `response.json_schema` whose `verdict` enum is
exactly the three values of §5.5, that `mode`'s permitted values are
exactly `spec`, `code` and `ask`, and that `recipes/skeptic-*.yaml`
matches no file. `libexec/gsp-recipe-lint` passes it.

**FR-003.** The arm resolves the mode with no model call, from one
`gh pr view <pr> --repo <repo> --json files -q '.files[].path'` call:
every path under `specs/` → `spec`; any path outside `specs/` → `code`;
an empty file list → a refusal naming the PR. The resolved mode is
passed as `--params mode=<spec|code>` and written into the marker and
the record. `ask` is never resolved from a file list: `--ask` selects
it before this classifier runs, and the classifier is not reached in
that form (§5.2, FR-037).
*Acceptance:* `tests/skeptic` drives five fixture file lists through the
classifier — specs-only, code-only, mixed, `specs/state/`-only, and a
list from a fixture repository with no `specs/` directory — and asserts
the mode for each, with `goose` shimmed to fail if it is called.

**FR-004.** In `spec` mode the prompt asks exactly the three questions
of §5.4, in that order, and no fourth: does the change make sense for
this repository; is there a more efficient, streamlined or slimmer
alternative to what is proposed and scoped; what does doing nothing
cost. The third is answered in the envelope's own
`doing_nothing_costs` field, so it cannot be silently skipped.
*Acceptance:* `tests/skeptic` asserts the recipe's spec-mode block names
all three, that `doing_nothing_costs` is required by the schema in spec
mode, and that a spec-mode envelope missing it fails validation.

**FR-005.** In `code` mode the prompt asks exactly the four questions of
§5.4, in that order, and no fifth: would a different implementation
approach have been better; is anything out of line with this
repository's conventions; is anything completely new where something
existing should have been used; is anything redundant. The prompt states
that the subject is the implementation, together with its governing
specification **when one resolves** (OD-GSP-SKEPTIC-001-004); the
specification is **optional** in this subject, not mandatory.
Resolution is attempted through `resolve_source_spec_pr` (FR-018) —
`$GSP_SOURCE_SPEC_PR`, then the receipts ledger, then the merge-commit
subject — and read from the repository tree already in the clone,
never a second `gh` call. When all three steps fail — the expected
outcome for a PR `gsp build-pr` did not itself produce — the prompt
states that no governing specification was found, as a fact (§5.3),
and that sentence alone discharges this requirement.
*Acceptance:* `tests/skeptic` asserts the recipe's code-mode block names
all four and names the specification as an optional part of the
subject; and, over one code-only fixture whose PR resolves to a
specification and one that resolves to none, that the rendered prompt
carries that document's text in the first case and the
no-specification sentence in the second, with no second `gh pr view`
call either way and no assertion failure in the unresolved case.

**FR-006.** `recipes/skeptic.yaml` MUST NOT declare a `findings`,
`prior`, `case_file`, `coverage`, `round`, `focus` or
`previous_reviewed_sha` parameter, and the `skeptic)` arm MUST NOT pass
one. The arm MUST NOT read, name or pass any path matching
`pr*-round*.md`, the case file, the ready report or the research brief.
The prompt MUST instruct the role not to read the PR's reviews or
review comments.
*Acceptance:* `tests/skeptic` asserts, over the real recipe, that none
of the seven keys appears in its `parameters:` block; that the
`skeptic)` arm's text names no `round`, `case`, `prior`, `findings`,
`brief` or `previous_reviewed_sha` path; and that a run over the
fixture repository completes with a `$GSP_CACHE` containing round files
and a case file for that PR, none of which is opened — proved by making
those files unreadable (mode 000) for the duration of the run.

**FR-007.** The lock-clone-clean-detach block of `review)`
(`bin/gsp:5558-5645`) is extracted verbatim into one function,
`review_clone_sync <pr>`, called by `review)` and by `skeptic)`. The
`pnpm` bootstrap that follows it stays in `review)`. After the change
`bin/gsp` contains exactly one `git clone --no-hardlinks`, one
`DISABLED-BY-GSP` write and one behind-limit check
(OD-GSP-SKEPTIC-001-010).
*Acceptance:* `tests/skeptic` asserts each of those three strings
appears exactly once in `bin/gsp`; `tests/run`'s existing review cases
pass unchanged; and a Skeptic run and a review round on the same PR
serialise on `$GSP_CACHE/review-pr<N>.lock` rather than racing.

### 8.2 The verdict, the budget and the evidence rule

| ID | Requirement |
|---|---|
| **FR-008** | The envelope and the three-value verdict vocabulary. |
| **FR-009** | The budget: 3 points, 60 words each, 400 words total. |
| **FR-010** | Every point names an alternative and cites evidence. |
| **FR-011** | One posted comment, with the marker, never a round. |
| **FR-012** | One record per head, written before the comment. |
| **FR-013** | `libexec/gsp-skeptic`, Python, stdlib, 755. |

**FR-008.** The run's final answer is one JSON object with the keys of
§5.5 — `schema_version`, `mode`, `verdict`, `head`, `points[]`,
`doing_nothing_costs`, and in `ask` mode `ask_id` in place of `head`
plus a required `area` on every point (FR-037) — and `verdict` is
exactly one of `PROCEED`,
`SLIMMER`, `RECONSIDER`. An envelope that cannot be extracted, or that
fails validation, is a counted failure: one `skeptic-unavailable`
incident row and a non-zero exit, never a pass (FR-021). After the
filters of FR-009 and FR-010, a `SLIMMER` or `RECONSIDER` with zero
surviving points is rewritten to `PROCEED` by code and one
`skeptic-points-dropped` row records it. No code path ever raises a
verdict.
*Acceptance:* `tests/skeptic` drives `libexec/gsp-skeptic` over fixture
captures: a valid envelope of each verdict; a capture with no JSON; a
capture whose object is missing each required key in turn; a verdict
outside the enum; and a `SLIMMER` whose only point is unsupported,
asserting the rewrite to `PROCEED`, the incident row, and that no
fixture ever produces a verdict stronger than the model wrote.

**FR-009.** The envelope's `points` array holds at most 3 items; a
`what` or `alternative` over 60 words, and any point beyond the third,
is dropped whole — never truncated. The rendered comment holds at most
400 words excluding the marker and the owner block. Every drop is
listed in the comment by its reason (`over the point budget`,
`over the word budget`, `no alternative named`, `no evidence cited`,
`evidence not found in the tree`) (OD-GSP-SKEPTIC-001-009).
*Acceptance:* `tests/skeptic` asserts a four-point envelope posts three
points and one `over the point budget` drop line; a 61-word `what` is
dropped and named; and the rendered body's word count is at or under
400 for a worst-case fixture.

**FR-010.** A point is kept only when its `alternative` is non-empty
and its `evidence` matches either a repository path with a line or line
range (`<path>:<n>` or `<path>:<n>-<n>`) whose `<path>` exists in the
detached clone, or a specification identifier — a document id, a `§`
section reference, or an `FR-nnn`. A point failing either test is
dropped with its reason. Nothing is reported as a weaker point. In
`ask` mode the evidence test is §5.13's instead: a path the map lists
with **no** line, a specification id or requirement id from the index,
or a README heading from the map; a line-level citation is itself a
drop reason, because ask mode read no file (FR-039).
*Acceptance:* `tests/skeptic` asserts a point with an empty
`alternative` is dropped; a point citing `does/not/exist.ts:4` is
dropped as `evidence not found in the tree`; a point citing
`ENS-GSP-INDEP-001 FR-009` is kept; a point citing `§5.4` is kept; and
a point whose evidence is the prose "probably somewhere in bin/gsp" is
dropped.

**FR-011.** The arm posts exactly one issue comment per head with
`gh pr comment`, never `gh pr review` and never through `post_review`.
Its first line is the §5.6 marker on one physical line. Its body
carries, in order: the verdict heading, the surviving points, the
dropped points, `doing_nothing_costs` in spec mode, and exactly one
`### F1 - OWNER - <question>` block with a `Options:` line and a
`Default taken:` line. The comment MUST NOT contain the substrings
`gsp:review round=` or `gsp:reviewed round=`. Where the PR's lineage
has an ask record, the body carries one further line,
`prior ask verdict: <V> (<ask-id>)` (FR-041). In `ask` mode the arm
posts **nothing**: there is no PR, so the rendered verdict is printed
and the record is the artefact (§5.13, FR-041).
*Acceptance:* `tests/skeptic` asserts, over a shimmed `gh` that records
its argv, that exactly one `pr comment` call is made and no `pr review`
call; that the posted body's first line matches the marker regex and
contains no round marker; that `posted_round` and `next_round` over the
fixture PR return the same values before and after the comment; and
that `libexec/gsp-decide`'s `owner_findings_in` finds exactly one block
in the body.

**FR-012.** Before the comment is posted, the arm writes
`$GSP_CACHE/skeptic/pr<N>-<head12>.json`, holding the filtered
envelope, the verdict, the mode, the run ordinal, the digest of
`git diff <merge-base>..<head>`, the dropped points with reasons, and a
`decision` object that is absent until FR-015 writes it, and `ask_id`
where the PR's lineage has an ask record (FR-041). It also
increments `$GSP_CACHE/skeptic/pr<N>.runs`. Neither file is read by any
review recipe, and `gsp clean <pr>` removes both. The ask record of
FR-041 is the same format under a different key and is removed by
`gsp clean` only with its lineage's PR, never while an ask is
unanswered.
*Acceptance:* `tests/skeptic` asserts the record exists and validates
after a run whose `gh pr comment` is shimmed to fail, that a re-run then
posts from the record with no `goose_run` call, that `gsp clean <pr>`
removes the record and the run counter, and that `gsp case <pr>
--rebuild` is byte-identical before and after a Skeptic run.

**FR-013.** One new `libexec/gsp-skeptic`, Python, standard library
only, mode 755, in the shape `libexec/gsp-quota` and
`libexec/gsp-asbuilt` already use: an `argparse` subcommand front end,
no network call, no `gh` call, no `goose` call. Its subcommands are
`parse <raw>` (extract, validate, filter, print the filtered envelope
and the drop list), `render <json>` (the comment body), `marker <json>`
(the one marker line), `record` (read, write and query the per-head
record, including `answered`), and `mode <file-list>` (FR-003's
classifier). It obtains the raw object by loading
`libexec/gsp-verdict` as a module by path and calling its public
`extract_candidate`, and validates with its own envelope check
(OD-GSP-SKEPTIC-001-017). A helper that cannot load its sibling, or
cannot read its own rules, refuses — never passes.
*Acceptance:* `tests/skeptic` asserts the file's mode is 755; that its
import list touches nothing outside the standard library plus the
sibling load; that a full run with `gh` and `goose` shimmed to
append-and-fail leaves both shim logs empty; and that with
`libexec/gsp-verdict` made unreadable the helper exits non-zero naming
it, rather than reporting a verdict.

### 8.3 Authority and the one transient stop

| ID | Requirement |
|---|---|
| **FR-014** | `PROCEED` needs no owner action; nothing else does either. |
| **FR-015** | `gsp decide <pr> --skeptic proceed\|slimmer`, optional. |
| **FR-016** | `gsp decide <pr>` lists the Skeptic verdict and resolution. |
| **FR-017** | `gsp ready` refuses only a mid-resolution verdict, exit 7. |
| **FR-018** | `build`/`build-pr` refuse the same, after guard 2, never a |
|  | merged spec's own `SLIMMER`. |
| **FR-019** | One verdict per head, a per-PR run cap. |
| **FR-020** | What a head move re-runs, and when a resolution stands. |
| **FR-021** | A first-run failure is `implicit-unavailable`, terminal. |
| **FR-033** | `skeptic` joins the shared checking-role `ladder_for` case; |
|  | `goose_run` does the rest. |
| **FR-034** | code-mode `SLIMMER`: one automatic `gsp fix` round. |
| **FR-035** | spec-mode `SLIMMER`: the merge is the decision. |
| **FR-036** | `RECONSIDER`: park, report, move on, exit 0. |

**FR-014.** `libexec/gsp-skeptic record answered <pr> <head>` exits 0
when the head's record carries any of: a `PROCEED` verdict
(`answered: implicit`); an `unavailable` verdict, `goose_run skeptic`
itself having found no rung able to answer (`answered:
implicit-unavailable`, FR-033); a code-mode `SLIMMER` whose automatic
fix round has landed (`answered: auto-slimmer`) or whose acceptance
exception fired (`answered: auto-proceed`, FR-034); a spec-mode
`SLIMMER` whose PR has since merged (`answered: merge`, FR-035); or an
explicit `decision.outcome` of `proceed` or `slimmer` (FR-015). It
exits non-zero only in the transient window before any of those holds
— no record yet, or an automatic fix/specpr round still running.
`RECONSIDER` is never reported "answered" by this function: FR-036
parks the PR instead of routing it back through `gsp ready` at all.
The same function answers an ask: `record answered --ask <ask-id>`
applies the identical rule to the ask record — a `PROCEED`, or a
`SLIMMER`/`RECONSIDER` that already exited 0 and moved on (FR-040),
counts as answered with no `decision` object required — so there is
one definition of "answered" and not two. This is
`OD-GSP-SKEPTIC-001-019`'s mechanism (§2.7): it supersedes
`OD-GSP-SKEPTIC-001-007`'s "`SLIMMER` and `RECONSIDER` block until an
explicit recorded owner decision exists" for the reasons §5.7 states,
while leaving `OD-GSP-SKEPTIC-001-007`'s `PROCEED` clause untouched.
*Acceptance:* `tests/skeptic` asserts all six `answered` cases above
report answered with no `decision` object present; that a
`SLIMMER`/`RECONSIDER` record with no automatic resolution attempted
yet reports not answered; that the `PROCEED`/`implicit` case is
byte-for-byte unchanged
from v1.0.2's behaviour; and that `record answered --ask <ask-id>`
applies the same rule to an ask record.

**FR-015.** `gsp decide <pr> --skeptic proceed` and
`gsp decide <pr> --skeptic slimmer` each: refuse when no Skeptic record
exists for the PR's current head, naming `gsp skeptic <pr>`; post one
PR comment carrying
`<!-- gsp:skeptic-decision head=<sha40> outcome=<outcome>
by=<login> at=<iso8601> -->` on one physical line, where `<login>` is
`gh api user -q .login`; write `decision` into the per-head record;
and print the route — `gsp specpr` for a spec-mode PR, `gsp fix` for a
code-mode one — when the outcome is `slimmer`. The two flags are
mutually exclusive, never combine with any other `gsp decide`
argument, and no file under `recipes/` names `--skeptic`. The command
is an optional override: an owner may run it to pre-empt the lane's
own automatic resolution (FR-033–FR-036) at any time, including before
that resolution has run, but no `gsp` recipe, lane or arm ever runs it
(unchanged, OD-GSP-SKEPTIC-001-019, §2.7). The ask form,
`gsp decide --ask <ask-id> --skeptic proceed|slimmer`, is the same pair
with an ask id in place of the PR argument: it refuses when no ask
record carries that id, writes `decision` into the ask record, posts
**no** comment (there is no PR), and — exactly like the PR-point
form — is never required before the arm exits 0 on a `SLIMMER` or
`RECONSIDER`; it only changes what a *later* re-run with the same
brief does (FR-040).
*Acceptance:* `tests/skeptic` asserts the refusal when no record
exists; the single comment and its marker; the record's `decision`
object; the printed route per mode; that the flags do not combine; that
`--ask` and a PR argument are mutually exclusive; and
`grep -rlE -- '--skeptic|--ask' recipes/` finds nothing.

**FR-016.** Bare `gsp decide <pr>` gains one section,
`-- Skeptic verdict (resolved by gsp's own rules, §5.7) --`, printing
the verdict, the head, the mode, the surviving points and how it was
resolved: `implicit`, `implicit-unavailable`, `auto-slimmer`,
`auto-proceed`, `merge`, an explicit `decision.outcome`, `parked`, or
`pending` while an automatic resolution is still running — and, where
the PR's lineage has an ask, the ask verdict beneath it as
`prior ask verdict` with its ask id and how it resolved (FR-041).
`libexec/gsp-decide` gains **one source**: issue comments carrying the
`gsp:skeptic` marker, yielding the block under a stable id
`SK-<head12>` with no round number, listed beside the existing owner
findings and never merged into them. The existing three sources and
their round mapping are unchanged, and a Skeptic comment never
acquires a round.
*Acceptance:* `tests/skeptic` asserts `gsp decide <pr>` prints the
section with the right resolution value in each of FR-014's six
"answered" cases, the `parked` case (FR-036) and the `pending` case;
and `tests/continuity`'s and `tests/amendment`'s existing `gsp decide`
cases pass unchanged, proving the three original sources did not move.

**FR-017.** `gsp ready <pr>` refuses with **exit 7** only while the PR's
current head is mid-resolution: no Skeptic record yet, or one whose
`record answered` call reports not-answered because its automatic fix
round or specpr round (FR-034, FR-035) has not yet completed. It is
never a wait on an owner command
(OD-GSP-SKEPTIC-001-019, §2.7): the condition clears on its own once
that round completes, and the message says so, naming
`gsp skeptic <pr>` to resume it and, only as the owner's own option,
`gsp decide <pr> --skeptic …` to pre-empt it. The check runs after
`review_publication_ready` and `stale_review_guard` and **before**
`goose_run ready`, so a refused PR costs no model call. A `RECONSIDER`
record is never checked here: FR-036 parks that PR before `gsp ready`
would ever be reached.
*Acceptance:* `tests/skeptic` asserts exit 7 and no `goose_run` call
for a PR with no record and for one whose fix round is injected to
fail mid-run; and exit 0 with the model call made for a `PROCEED`
record, an `implicit-unavailable` record, an `auto-slimmer` record, and
an `auto-proceed` record.

**FR-018.** `gsp build-pr <spec-pr>` refuses with exit 7 when that PR's
merge head's Skeptic resolution is still mid-run (FR-017's condition),
before the `exec` into `build` and before any clone — but **never**
when that PR has merged carrying a `SLIMMER` of its own, because a
merged specification PR's `SLIMMER` is resolved `answered: merge` by
construction (FR-035): the merge itself is the fact that clears it.
`gsp build <spec>` resolves the specification's own PR with one new
function, `resolve_source_spec_pr`, in three steps —
`$GSP_SOURCE_SPEC_PR`, then the receipts ledger, then the
`Merge pull request #<n>` subject of the merge commit that last
touched the document on the base — and applies the same rule: it
refuses with exit 7 only on a mid-run resolution, never on a merged
`SLIMMER`; when all three resolution steps fail it emits one loud note
and one `skeptic-unresolved-spec-pr` incident row and continues
(OD-GSP-SKEPTIC-001-015). `resolve_source_spec_pr` is the one
implementation of those three steps; §5.3/FR-005's code-mode resolution
calls the same function rather than a second copy. Both checks run
**after** ENS-GSP-FREEZE-001's guard 2 where that guard is present, per
§5.10's order, and before any model call either way.
*Acceptance:* `tests/skeptic` asserts exit 7 for `build-pr` on a
mid-run fixture with no clone created; exit 0 for `build-pr` on a
merged spec PR carrying an `answered: merge` `SLIMMER` record; the
three resolution steps for `build`, one fixture each; the
note-and-continue path with its incident row; that in a tree carrying
guard 2 the agreed refusal is the one reported when both conditions
fail; and that `grep -c 'resolve_source_spec_pr()' bin/gsp` is 1.

**FR-019.** The Skeptic produces exactly one verdict per PR head and
never re-raises one for a head it has already resolved: a run finding
a resolved record for the current head makes no model call. Per PR it
runs at most `GSP_SKEPTIC_MAX_RUNS` times (default 3,
OD-GSP-SKEPTIC-001-008), counting a run only once it writes a verdict
— `PROCEED`, `SLIMMER` or `RECONSIDER` — across the first judgment of
a head and any automatic fix round or specpr round FR-034/FR-035
spend; a run resolved `unavailable` (FR-021, FR-033) writes no verdict
and is not counted (owner, issue #216, 2026-11-29). `implicit-unavailable`
being terminal per head (FR-021), with the lane called once per READY
branch (FR-022), is what still bounds repeated `unavailable` runs — no
new counter is added. Reaching the cap writes one `skeptic-run-cap`
incident row, makes no further model call, and resolves whatever is
still open as the cap's own terms state — a code-mode `SLIMMER` as
`auto-proceed`
(§7), a spec-mode one as still pending the owner's merge (§5.7, which
needed nothing from the cap) — so the cap ends the exchange and never
leaves the PR permanently stuck on it. The Skeptic writes no
`findings[]` entry, no severity, no round file, and never calls
`case_build`, `next_round` or `ready_ack_write`.
*Acceptance:* `tests/skeptic` asserts the run counter increments once
per new head and once per automatic round FR-034 spends, and stays
unchanged across a run resolved `unavailable`; that run 4 makes no
`goose_run` call, writes the incident row, and resolves run
3's code-mode `SLIMMER` as `auto-proceed`; and that the strings
`case_build`, `next_round` and `ready_ack_write` do not appear inside
the `skeptic)` arm.

**FR-020.** On a head move, `libexec/gsp-skeptic` compares the new
head's `git diff <merge-base>..<head>` digest with the judged head's:

- **equal** — the record is copied forward with
  `carried_from: <old head12>`, the earlier resolution included; no
  comment, no model call, and the earlier resolution **stands**
  unexamined;
- **different** — the next run produces a new verdict for the new
  head, carrying `prior_resolution: <outcome> at <old head12>` into the
  record and the comment; the earlier resolution does **not** stand
  (OD-GSP-SKEPTIC-001-014).

The head move that follows an automatic `gsp fix` or `gsp specpr`
round (FR-034, FR-035) is the ordinary case of "different", not a
special one: that round's own push is what moves the head, and the
new verdict it produces is resolved by the same rules like any other.
A head move with no READY verdict triggers nothing: the lane runs only
at a READY head (FR-022).
*Acceptance:* `tests/skeptic` asserts a rebase onto an unchanged base
carries the record and the resolution forward with no `goose_run`
call; that a content change produces a new verdict carrying
`prior_resolution`; that the head move an automatic fix round makes is
read by this same comparison with no special-cased code path; and that
a mid-loop fix push with no READY verdict produces no record at all.

**FR-021.** A first run that cannot produce a verdict — `goose_run
skeptic` exhausts FR-033's own ladder with no rung answering, an
envelope that cannot be extracted or validated, a `gh` call that
fails, or a clone that cannot be synced — writes the per-head record
`answered: implicit-unavailable` and one `skeptic-unavailable`
incident row, and the arm exits non-zero (`die5`, a counted failure).
The PR is ready regardless (§5.7, §2.7, FR-014): `implicit-unavailable`
is terminal for that head, and only `GSP_FORCE=1` or a new READY head
runs the arm against it again (FR-033).
*Acceptance:* `tests/skeptic` asserts, for each of the four failure
injections, a non-zero exit, the incident row, and the record reading
`answered: implicit-unavailable`; that `gsp ready` passes regardless;
and that a second plain `gsp skeptic <pr>` call against that head, with
a rung then shimmed available, makes no `goose_run` call and reprints
the same record.

**FR-033.** `unavailable`'s ladder. `ladder_for` (`bin/gsp:803-956`)
joins `skeptic` to the existing `spec-review|spec-verify|spec-draft`
case instead of a case of its own; `goose_run skeptic` is then called
once, with fallback enabled, exactly as every other recipe's call is
(`bin/gsp:2088-2213`). That one call already assembles the full rung
order — the role's own pin, then the shared ladder case, then its
named fallback (ENS-GSP-INDEP-001 FR-020, §5.11) last — and already
skips a rung `gsp quota` or the circuit marks unavailable, never asks
one rung twice, and partitions every rung by FR-009's independence
rule, same-vendor last resort included (§7, ENS-GSP-INDEP-001 FR-016).
No part of this is new code in `libexec/gsp-skeptic`; FR-021's failure
is simply what that one call reports once none of its rungs answered.
A `claude-acp` rung anywhere in it runs `recipes/skeptic.yaml` with
`response.json_schema` stripped, named beside `_verdict_schema_recipe`
rather than inside it (OD-GSP-SKEPTIC-001-033, item 1), with the shape
stated once in the recipe's own prompt as a fenced `json` block naming
FR-008's keys (item 2). Ask mode makes the same call with no `$pr`:
its notes name the ask id instead, so `set -u` raises nothing (item 3,
FR-043).
*Acceptance:* `tests/skeptic` asserts a skipped or failed rung reaching
the next available one records that rung's verdict with no
`implicit-unavailable` record; that `ladder_for skeptic` matches `ladder_for
spec-review`; that no rung is ever asked twice; that a `claude-acp` rung
posts a valid envelope with the schema stripped and the shape read from
`recipes/skeptic.yaml`'s own fenced `json` block; and that the
ask-mode call's notes carry the ask id, never `$pr`, under `set -u`.

**FR-034.** code-mode `SLIMMER` resolution. On an implementation PR,
the arm that owns the resolution (one of `build`, `build-pr`'s `exec`
into `build`, `loop`, `feature`) runs **one** `"$0" fix "$pr"` round
whose brief carries every one of the Skeptic's surviving points, one
finding per point, each rendered from that point's own `alternative`
text, counted against FR-019's run cap. The rendered brief is a
findings file `"$0" fix` accepts unchanged, carrying a `## Verdict`
line the entry guard requires. When that round lands a new head, the
per-head record for the judged head is written `answered:
auto-slimmer` naming the fix round's resulting head — reported only
when the round was briefed on, and took, every point — and review
continues as usual over it (§5.8 case 2).
**Exception:** the round's resolution is all-or-nothing per round: if
`pr-fix`'s own run reports that taking any one point's alternative
would break an acceptance criterion of the PR's governing
specification — read the same way FR-005 reads one — it makes no
change to any point, and the record is written `answered:
auto-proceed` naming the first such conflicting criterion by id; the
next review round's `pr-review` checks that the named criterion still
holds, exactly as any other acceptance criterion it already checks.
The fix writer is the component that decides whether to take the
round's points; the following review round is the component that
checks the exception's own claim. When the round fails to start, the
`skeptic-stop` row's detail and the printed refusal each name the
reason (FR-027, §5.9); the per-head record stays unresolved, so the
next run of the same lane resumes it.
*Acceptance:* `tests/skeptic` asserts a code-mode `SLIMMER` fixture
with two surviving points yields a brief with two findings, one per
point, each carrying that point's own alternative text, checked by
running `"$0" fix` itself with its `pr-fix` model call shimmed, so
the brief clears the real `## Verdict` guard rather than a
re-implementation of it; that the round triggers exactly one `fix`
invocation regardless of how many points it briefs; that a second
`SLIMMER` run on the same PR does not trigger a second one until the
first round's head is judged; that a `pr-fix` run shimmed to report
the acceptance-criterion exception on one of the two points yields
`answered: auto-proceed` naming that point's criterion, with no
`fix` push made and neither point taken; that a round shimmed to
fail to start leaves the `skeptic-stop` row's detail and the printed
refusal naming the reason, and the per-head record still unresolved;
and that `gsp build`/`gsp build-pr` pass at exit 0 once either
resolution's record is written.

**FR-035.** spec-mode `SLIMMER` resolution. On a specification PR, no
automatic action is required for the PR to proceed: the verdict is
posted before the owner can merge, so the merge itself — with the
verdict already visible on the PR being merged — is the resolution,
and the per-head record is written `answered: merge` the first time
any `gsp` command reads a record whose PR the `gh` API reports merged.
`gsp build` and `gsp build-pr` MUST NOT refuse a merged specification
PR's own `SLIMMER` under any circumstance (FR-018). While the
specification PR is still open, the arm that owns it (`define`,
`specloop` or `specnew`) MAY run **one** `"$0" specpr` round applying
the named alternative, and does so only when the alternative does not
contradict a requirement stated in the owner's own brief for that PR
(the same brief FR-005's resolution reads, where one exists); when it
does contradict, or when no brief is available to check against, the
arm takes no action and the PR proceeds as drafted, pending the
owner's merge. Either branch counts one run against FR-019's cap.
*Acceptance:* `tests/skeptic` asserts a merged-spec-PR `SLIMMER`
fixture reports `answered: merge` and that `gsp build-pr` against it
exits 0 with no clone created for the Skeptic check; an open-spec-PR
`SLIMMER` fixture whose alternative does not contradict a fixture
brief triggers exactly one `specpr` invocation; and a fixture whose
alternative does contradict the brief, and one with no brief at all,
each take no action and leave the PR open and unmerged.

**FR-036.** `RECONSIDER` resolution. The arm makes the PR a GitHub
draft (`gh pr ready --undo`), applies a `gsp:reconsider` label, posts
one comment carrying the Skeptic's surviving points under a heading
stating the PR is parked pending the owner's merge or close, writes
the per-head record `answered: parked`, and then **exits 0** — it does
not call `gsp ready` and does not stop the lane that invoked it; the
lane's report lists the PR as parked and moves on to other work. A
parked record is never reported "answered" in FR-014's sense, because
nothing routes it back through `gsp ready` to ask: a draft PR has no
merge button for `gsp ready` to clear a path to, so the exclusion is
GitHub's own, not a second exit-7 case this unit invents.
*Acceptance:* `tests/skeptic` asserts a `RECONSIDER` fixture ends with
the PR drafted, labelled, commented and recorded `answered: parked`,
the arm's own exit code 0, and no `goose_run ready` call made; and
that the operator-facing report (whichever arm ran it) names the
parked PR by number.

### 8.4 Where the lane runs automatically

| ID | Requirement |
|---|---|
| **FR-022** | Seven arms run the Skeptic at their READY branch. |

FR-022 is the **PR points** and v1.2.0 changes no word of it. Ask
mode's call sites are FR-038's, and the two sets are read together in
§5.13's first table.

**FR-022.** Each of `define`, `specloop`, `specnew`, `build`,
`build-pr` (through its `exec` into `build`), `loop` and `feature`
invokes `"$0" skeptic "$pr"` at the READY branch §2.5's table names —
after the READY acknowledgement, before the block that hands the PR to
the owner, and in the three `build`-shaped arms before `"$0" ready`
(OD-GSP-SKEPTIC-001-018). The arm then resolves whatever verdict came
back, by §5.7's rules and FR-033–FR-036: `PROCEED` and
`implicit-unavailable` fall straight through; a code-mode `SLIMMER`
runs its one `fix` round or its `auto-proceed` exception (FR-034); a
spec-mode `SLIMMER` runs its one `specpr` round or leaves the PR open
for the merge (FR-035); `RECONSIDER` parks the PR and the arm exits 0
(FR-036). An arm whose own resolution attempt fails to complete — the
`fix` or `specpr` round itself dies, or the park fails — stops with
exit 7, printing the verdict, what was attempted, and the
exact `gsp skeptic <pr>` command to resume it; it does **not** clear
the READY acknowledgement, and it does not wait on an owner command to
clear (OD-GSP-SKEPTIC-001-019, §2.7). Once a resolution completes the
arm prints its normal hand-off block, naming which resolution fired.
*Acceptance:* `tests/skeptic` drives all seven arms over the fixture
repository with `goose` shimmed to emit a fixture envelope for each of
the five verdict paths, and asserts for each: exactly one Skeptic
invocation; the hand-off block naming the resolution that fired on
`PROCEED`, `implicit-unavailable`, `auto-slimmer` and `auto-proceed`;
the parked report on `RECONSIDER` with exit 0; exit 7 and the printed
resume command only when the resolution step itself is shimmed to
fail; and that `ready_ack_sha <pr>` is unchanged by any exit-7 case.
An eighth case asserts `specpr` and `impl` invoke the Skeptic at **no
PR point** — `gsp skeptic <pr>` is called from neither arm — which is
a different assertion from FR-038's, where both are ask-mode call
sites.

### 8.5 Independence, quota, budgets and telemetry

| ID | Requirement |
|---|---|
| **FR-023** | The checking-role conditional, stated not assumed. |
| **FR-024** | `GSP_SKEPTIC_*` pins and the named fallback rung. |
| **FR-025** | Named arms in the three budget tables, not the catch-all. |
| **FR-026** | `quota_lane_gate skeptic` before the clone. |
| **FR-027** | The correlation record and the five incident kinds. |

**FR-023.** ENS-GSP-INDEP-001's FR-008 list names `skeptic` as of
v1.0.8 (2026-11-22, FR-031 item 1), so the Skeptic **is** a checking
role and FR-009's family partition applies to it: a rung identical to
the author's model is dropped and the run refused, and a same-family
rung runs only when nothing independent is left. `INDEP_CHECKING_ROLES`
and `indep_fallback_vars` are this unit's implementing PR's own to
state, not that document's (ENS-GSP-INDEP-001 §5, last non-goal) — and
`bin/gsp` already names `skeptic` in both (PR #195, merged ahead of
this unit's own implementing PR), so that partition already applies to
every `gsp skeptic` run: the ledger and registry lookup happen, and
FR-009's drop-or-refuse rule is live now, not pending. The conditional
is stated here; the filter's own behaviour stays that document's to
test and is never re-tested here (the shape ENS-GSP-SPECQ-001 FR-019
set).
*Acceptance:* `tests/skeptic` asserts the conditional and never the
filter, and only half of it is that suite's own: its FR-023 block
(`tests/skeptic:2926-2928`) greps `bin/gsp` for `skeptic` in
`INDEP_CHECKING_ROLES` to pick which branch to run; on this tree's
`listed` branch (`tests/skeptic:2953-2955`) that grep is the only
check made, not an assertion carried further. The other half — that
`bin/gsp`'s `indep_fallback_vars` also names `skeptic`, so `gsp
skeptic` already reads the author ledger and the model registry and
FR-009's drop-or-refuse rule already applies to it, matching PR #195
(merged ahead of this unit's own implementing PR) — is asserted by
`tests/independence`'s FR-008/FR-009 cases: statically at
`tests/independence:655-681`, and by driving the refusal, the
same-family fallback and the named fallback rung at
`tests/independence:1251-1327`. The implementing PR's body links the
merged amendment this partition rests on; the filtered behaviour
itself stays `tests/independence`'s to assert, never duplicated into
`tests/skeptic`.

**FR-024.** `GSP_SKEPTIC_PROVIDER` and `GSP_SKEPTIC_MODEL` are the
role's steady-state override, built by `role_override SKEPTIC` into
`SKEPTIC_OVERRIDE` beside `SPEC_VERIFY_OVERRIDE` (`bin/gsp:52`).
`GSP_SKEPTIC_FALLBACK_PROVIDER` and `GSP_SKEPTIC_FALLBACK_MODEL` are
the named fallback rung, written out in full in
`indep_fallback_vars`'s closed table under the prefix
`GSP_SKEPTIC_FALLBACK_`, and subject to that function's both-halves-or-
nothing rule. The Skeptic gets **no** `reviewer_pair` seat
(OD-GSP-SKEPTIC-001-011).
*Acceptance:* `tests/skeptic` asserts all four names appear verbatim in
`bin/gsp`; that a pair with one half set is ignored with a note naming
the missing half; that `$GSP_CACHE/rr-skeptic.count` is never created
by any run; and that `tests/skill`'s guard against a profile assigning
a `GSP_*` name no code reads passes for all four.

**FR-025.** `timeout_for skeptic` prints `1500`, `max_turns_floor
skeptic` prints `25` and `context_limit_for skeptic` prints `160000` —
each a named arm, never the 600s / 8-turn catch-all. `GSP_TIMEOUT_SKEPTIC`,
`GSP_MAX_TURNS_SKEPTIC` and `GSP_CONTEXT_LIMIT_SKEPTIC` override them
through the existing `role_env` convention with no new code. In `ask`
mode the wall clock and the context window are the same two values and
the turn cap is **12**, passed by the arm and overridden by
`GSP_MAX_TURNS_SKEPTIC_ASK`; no fourth arm is added to any of the three
tables, because ask mode is not a fourth role (FR-043,
OD-GSP-SKEPTIC-001-030).
*Acceptance:* `tests/hardening`'s existing table case gains three rows;
`tests/skeptic` asserts each override wins over its default, that an
ask run is launched with a 12-turn cap, and that
`GSP_MAX_TURNS_SKEPTIC_ASK` wins over it while `max_turns_floor
skeptic` still prints `25`.

**FR-026.** `skeptic)` calls
`quota_lane_gate skeptic "${SKEPTIC_OVERRIDE[@]}"` before the clone and
before the mode's `gh` call, in the position ENS-GSP-QUOTA-001 FR-010
requires. No `--also` rung is passed: the arm selects no later tier.
*Acceptance:* `tests/skeptic` asserts, with a loopback quota seam
returning `hard` for every rung, that the arm halts with no clone
created and no `gh pr view` call.

**FR-027.** The arm calls `corr_pr_round "$pr" "$CORR_UNKNOWN"` as its
first telemetry act, so every row it writes carries the PR and `-` for
the round (ENS-GSP-TELE-001 FR-017). `goose_run skeptic` writes the
role's own `fallback.log`, run-ledger and `cap-invocations.jsonl` rows
with no new code. Nine incident kinds are added and no others:
`skeptic-verdict` (one per posted verdict, with the verdict value),
`skeptic-stop` (one per exit-7 refusal, naming the arm, now reserved
for a resolution step that failed to complete rather than for a
verdict awaiting an owner), `skeptic-unavailable` (FR-021's first-run
failure), `skeptic-points-dropped` (FR-008's rewrite),
`skeptic-skipped` (FR-032), `skeptic-auto-slimmer` (FR-034's fix
round), `skeptic-auto-proceed` (FR-034's exception, naming the
criterion), `skeptic-merge-resolved` (FR-035's `answered: merge`) and
`skeptic-parked` (FR-036). `skeptic-run-cap` and
`skeptic-unresolved-spec-pr` are detail values of `skeptic-stop` and
`skeptic-skipped` respectively, not kinds of their own. Ask mode adds
**no sixth kind**: at ask time there is no PR and no round, so the arm
calls `corr_pr_round "$CORR_UNKNOWN" "$CORR_UNKNOWN"` and every row it
writes carries the ask id in its detail field, where a PR-point row
carries `pr#<N>` (FR-043).
*Acceptance:* `tests/skeptic` asserts one row of each kind under its
trigger, each carrying a twelve-field correlation record with the PR
and `-`; that an ask-mode row carries `-` for both and its ask id in
the detail field; that no kind outside the five is written by an ask
run; and `tests/telemetry`'s prune case covers the new kinds with
no change.

### 8.6 Surfaces, install and the off seam

| ID | Requirement |
|---|---|
| **FR-028** | Five documentation surfaces, one row each. |
| **FR-029** | The helper installs and is drift-checked. |
| **FR-030** | `tests/skeptic`, sourced by `tests/run`, one case per FR. |
| **FR-031** | Three ordered follow-up amendment specification PRs, |
|  | two merged. |
| **FR-032** | `GSP_SKEPTIC=on\|off`, and every skip leaves a row. |

**FR-028.** The lane is discoverable on five surfaces, one row each, and
no surface gains anything else. Ask mode adds **one line to each of the
same five** and no sixth surface: the usage row names the `--ask`
form, the `gsp help` command row names it as the mandatory first step,
the environment block names `GSP_MAX_TURNS_SKEPTIC_ASK`, the
`docs/REFERENCE.md` section names the five areas and the two ways out,
and the operator skill's pointer table points "whether the owner has
answered the ask" at `gsp decide --ask <ask-id>` (FR-044).

1. **`SUBCMD_USAGE[skeptic]`** in `bin/gsp` (FR-001).
2. **`gsp help`'s command table** — one row beside `gsp ready`'s,
   naming the PR argument, that it is a cloud read-only call, and that
   it posts one comment.
3. **`gsp help`'s environment block** — `GSP_SKEPTIC`,
   `GSP_SKEPTIC_MAX_RUNS`, `GSP_SKEPTIC_PROVIDER`/`_MODEL`, and the two
   `GSP_SKEPTIC_FALLBACK_*` names in the FR-020 list beside
   `GSP_PARAPHRASE_FALLBACK_*` (`bin/gsp:13171-13172`), plus one line
   naming exit 7.
4. **`docs/REFERENCE.md`** — one row in the `## Commands` block beside
   `gsp paraphrase`'s (`docs/REFERENCE.md:531`) and one short section
   stating the verdict vocabulary and the two outcomes.
5. **The operator skill** — one row in
   `skills/gsp-operator/references/pointers.md`'s "Read it from" table
   (`:10-17`) pointing "how a PR's Skeptic verdict was resolved" at
   `gsp decide <pr>`. It carries no flag, default or value of its own
   (ENS-GSP-SKILL-001 FR-003), and it names no owner step: resolution
   is `gsp`'s own, per ENS-GSP-SKILL-001's amended procedure row
   (ENS-GSP-SKILL-001 FR-009).

*Acceptance:* `tests/skeptic` asserts each of the five; `tests/skill`'s
drift guard passes; and `tests/run`'s existing "every command the
README table names exists" case covers the new row with no change.

**FR-029.** `libexec/gsp-skeptic` gains one line in
`install-manifest.txt`, installing to `~/.local/libexec/gsp-skeptic` at
mode 755, and its `INSTALL.md` partner line. `recipes/skeptic.yaml`
needs no manifest line: `sync-goose-config` syncs the recipe tree
wholesale (`sync-goose-config:138-148`).
*Acceptance:* `tests/install`'s manifest and `install_md_check()` cases
cover the new line; `sync-goose-config --check` is clean after an
install; `tests/skill` passes unchanged.

**FR-030.** One new `tests/skeptic`, sourced by `tests/run` after
`tests/independence` and before `tests/corpus`, with at least one case
per functional requirement above, offline, with `gh` and `goose`
shimmed, and with no dependence on the live `$GSP_CACHE` or the live
corpus. It builds **two** fixture repositories: one shaped like this
corpus (a `specs/` tree, a constitution, a `bin/`), and one shaped like
nothing here — a bare repository with `src/`, `package.json` and **no**
`specs/` directory — and drives a full code-mode run, a posted verdict
and its resolution (an `auto-slimmer` fix round on a `SLIMMER`
fixture, a park on a `RECONSIDER` one) in the second, which is what
proves the lane carries no per-repository code
(OD-GSP-SKEPTIC-001-005). It also covers the four fixtures
§7/§10 require across either fixture repository: an `unavailable` run
ending ready once its ladder is exhausted (FR-033); a code-mode
`SLIMMER` run triggering exactly one `fix` round (FR-034); a
merged-spec-PR `SLIMMER` fixture that does not block `gsp build-pr`
(FR-035); and a `RECONSIDER` fixture that parks its PR and exits 0
(FR-036). v1.2.0 adds the ask cases to this same suite and no second
suite (FR-044).
*Acceptance:* `bash tests/run` is green with the new suite; the
non-`goose-config` fixture's run posts a verdict and reaches its own
resolution with no per-repository branch in the code that does it; and
no case reaches the network or a model.

**FR-031.** Three amendments are owed to other documents, and each is
a **follow-up specification PR**, never an edit in this PR and never
an edit in an implementing PR — ENS-GSP-FREEZE-001 guard 1 refuses an
implementation PR that writes under `specs/`, and no target falls in
its three allowed areas (OD-GSP-SKEPTIC-001-016). **Two have merged**,
each with its own change file and version bump; the third has not:

1. **ENS-GSP-INDEP-001 v1.0.8** (2026-11-22) — `skeptic` added to
   FR-008's closed checking-role list and a `skeptic` →
   `GSP_SKEPTIC_FALLBACK_` row added to FR-020's table. This one was
   **ordered before** the Skeptic's implementing PR; it deliberately
   did not edit `bin/gsp`, naming that as this document's implementing
   PR's own work (its §5) — and `bin/gsp` already names `skeptic` in
   both places (PR #195, merged ahead of this unit's own implementing
   PR). FR-023 states what that means for `gsp skeptic` at the
   implementing PR's own time.
2. **ENS-GSP-SPECQ-001 v1.0.4** (2026-11-22) — FR-012 amended so the
   existence question is no longer `spec-review`'s to raise even as an
   OWNER entry, naming this document as where it lives. Checks a to f
   are otherwise untouched and the boundary "never a finding, never
   graded" is kept word for word. The matching deletion of the routing
   sentences from `recipes/spec-review.yaml` check f is **still owed**,
   as a follow-up *implementing* PR against that document (its §3's
   v1.0.4 out-of-scope note); until it lands, check f's OWNER route
   remains as written and unaskable (§2.2), and the two questions do
   not conflict because check f's cannot fire.
3. **ENS-GSP-PROV-001** (v1.2.0, ask mode) — amend FR-003 to append a
   third literal line, `Skeptic-Ask: <ask-id>`, and FR-005's body grep
   to carry it into the receipt, with that document's change file and
   version bump. This one is **not** a precondition either: until it
   merges, the ask id is carried in the PR body's own ask block and is
   reachable from a receipt only by reading that PR, which FR-041
   states as the interval behaviour rather than claiming a receipt
   field that does not exist.

One amendment is **not** a follow-up, and is in this PR:
**ENS-GSP-SKILL-001** §0.7 and §4.14 FR-022 (FR-038). This amendment is
what makes two of that document's sentences false — "no lane calls it"
and the brainstorm as *the* upstream step — so the reconciliation rides
with the fact that falsified them (§0.3, §4,
OD-GSP-SKEPTIC-001-029).

A further follow-up is **noted, not owed**: process wording in
`agabuza/ensans-storefront` naming the Skeptic step, ask mode included.
That is a specification PR in that repository and MUST NOT be attempted
from here (H-06).

**What "base-branch state" means, for this acceptance and for every
other check that reads the same resolution.** The base is this
branch's **merge base with the default branch** — the commit it was
cut from — regardless of whether the default branch has gained commits
since that fork and regardless of whether HEAD is attached to a branch
or detached; neither fact is grounds to fall back to a different ref,
and no candidate qualifies merely by being a literal ancestor of HEAD.
The branch's own remote-tracking ref MUST NOT be chosen as that base,
attached or detached alike: on a detached HEAD the branch's own name is
still available where the hosted gate sets it, and MUST be read from
there and used to apply the same exclusion an attached HEAD gets from
its own branch name. The two overrides already ordered ahead of this
resolution — what CI states the base is, then an explicit test override
— are unchanged and continue to outrank it; nothing here reopens their
order. This changes **how** the base is found, not **what** is checked
against it: every existing assertion of this requirement, and of every
other check that reuses the same resolved base — FR-043's "no new
`GSP_*` name" check among them — stands unweakened and unremoved; the
fix is confined to the one shared resolution they both read.
*Acceptance:* the implementing PR's body names all three amendments,
states which had merged, and links them. `tests/skeptic` asserts that
this repository's `specs/features/reviewer-independence/`,
`specs/features/spec-quality/` and
`specs/features/provenance-cache-janitor/` are byte-identical to their
base-branch state in the Skeptic's own implementing PR — including when
the default branch has gained commits past the merge base since this
branch forked, and when the check runs against a detached HEAD — and
that the branch's own remote-tracking ref is never chosen as that base
in either case.

**FR-032.** `GSP_SKEPTIC=on|off` is read with `GSP_QUOTA`'s exact
semantics: `on` by default including when unset or empty; `off`
disables the lane outright — no model call, no clone, no comment, no
record; any other value reads as `on` and warns once, so a typo cannot
quietly disable it. Every command that skips the step because the seam
is `off` writes one `skeptic-skipped` incident row naming the arm and
the PR (OD-GSP-SKEPTIC-001-012). There is no per-PR, per-repository or
per-label exemption. The same seam and the same row cover **ask mode**:
`off` disables it outright — no model call, no map read, no record —
and `skeptic_skip_row` names the arm and the ask id in place of a PR
(FR-043). There is no ask-only seam and no per-brief exemption.
*Acceptance:* `tests/skeptic` asserts the three value classes, the
warn-once on a typo, one incident row per skipped command, that an
`off` ask writes its row and lets the arm draft with no ask record, and
that
`GSP_SKEPTIC=off` is what lets `tests/run`'s other suites drive
`gsp define`, `gsp build` and `gsp build-pr` without a model call.

### 8.7 Ask mode

| ID | Requirement |
|---|---|
| **FR-037** | `gsp skeptic --ask <brief>`: one bounded run per ask id. |
| **FR-038** | The five ask call sites, the eight that never run it. |
| **FR-039** | Exactly five areas, enforced in code, and no deeper. |
| **FR-040** | `RECONSIDER`'s stop; `SLIMMER`'s points feed drafting. |
| **FR-041** | The ask record, its dispositions, and the PR-body carry. |
| **FR-042** | Three points in a fixed order; none replaces another. |
| **FR-043** | The off seam, the quota gate, the role and the cap. |
| **FR-044** | `tests/skeptic`'s ask cases and the five surfaces. |

**FR-037.** `gsp skeptic --ask <brief>` is the ask-mode invocation of
the one `skeptic)` arm, where `<brief>` is the owner's brief text or
`@<file>`. It resolves `mode=ask` from the invocation form and never
from a file list (FR-003), computes the **ask id** as a
twelve-character digest of the target repository and the brief text,
prints that id as its first line, makes **at most one** `goose_run`
call, posts **no** comment, and writes **one** record (FR-041). An
empty or whitespace-only brief is a refusal naming the argument. The
nine ordered steps of §5.13 are the arm's order in this form, and a
second invocation with the same brief finds the record, prints it and
exits with no model call — `GSP_FORCE=1` is the one way to spend a
second call on an ask already judged. The envelope is §5.5's with
`ask_id` in place of `head`, a required `area` on every point, and
`doing_nothing_costs` required (FR-008).
*Acceptance:* `tests/skeptic` asserts that `gsp skeptic --ask ""`
refuses without a model call; that two runs over the same brief make
exactly one `goose_run` call between them and that the second prints
the first's verdict; that `GSP_FORCE=1` makes a second; that the same
brief yields the same ask id across runs and a brief differing by one
character yields a different one; and that an ask-mode envelope
missing `area` on a point, or missing `ask_id`, fails validation.

**FR-038.** Ask mode runs as the **first** step — before any
`goose_run` that drafts or researches, and before any `git` write — in
each of: `define`, `specnew`, `specpr`, `feature`; and `impl` when it is
handed a brief and `governing_specs()` resolves no specification for
it. It MUST NOT run in `specloop`, `loop`, `fix`, `review`,
`specreview`, `ready`, `build` or `build-pr` — the last two rely on the
specification-PR Skeptic verdict already recorded for the lineage they
build, never a retrofitted ask against it (OD-GSP-SKEPTIC-001-024,
narrowed 2026-11-28). In the same PR, ENS-GSP-SKILL-001 §0.7 and
§4.14 are reworded so that document no longer calls the EGM brainstorm
*the* upstream step or states that no lane calls it: it is an
**optional interactive companion** before the brief is written, the
mandatory upstream step is ask mode, and FR-022's brief hygiene — the
brief is never committed, only the owner's sections reach `gsp define`
— is unchanged in substance (OD-GSP-SKEPTIC-001-029).
*Acceptance:* `tests/skeptic` drives all five ask-mode arms over the
fixture repositories with `goose` shimmed to emit a fixture envelope
and asserts, for each, exactly one ask invocation and that it precedes
every other `goose_run` call in the arm's shim log; that each of the
eight non-brief arms, `build` and `build-pr` included, makes none; that
`impl` with a governing specification makes none and `impl` with a
bare brief makes one; and `tests/skill` asserts that
`skills/gsp-operator/references/upstream-brainstorm.md` and `SKILL.md`
carry no sentence calling the brainstorm mandatory or the only upstream
step, with FR-022's existing checks passing unchanged.

**FR-039.** The recipe's `ask` block asks the owner's two questions —
does the request make sense, and is there a slimmer, easier or
lower-effort way to the same goal — over exactly five areas: overall
architecture; components; interactions; user experience; general
overlaps with other existing functionality. It states in terms that
there is **no** line-level, code-level, test-level or wording review in
this mode, and names no sixth area. Every point's `area` MUST be one of
the five; `libexec/gsp-skeptic` drops a point whose `area` is absent or
outside them as `outside the five areas`, a point citing a path the map
does not list as `evidence not found in the map`, and a point citing a
line number as `line-level citation in ask mode`. A `SLIMMER` or
`RECONSIDER` whose every point was dropped is corrected **down** to
`PROCEED` with one `skeptic-points-dropped` row, exactly as FR-008
requires at a PR head.
*Acceptance:* `tests/skeptic` asserts, over the real recipe, that the
`ask` block names each of the five areas verbatim, that it names no
other area, and that it carries the no-deeper sentence naming line,
code, test and wording review; and over fixture envelopes, that a point
with `area: "test coverage"` is dropped as `outside the five areas`,
that a point citing `bin/gsp:1737` is dropped as a line-level citation,
that a point citing `ENS-GSP-INDEP-001 FR-009` is kept, and that an
all-dropped `SLIMMER` is reported as `PROCEED` with its incident row.

**FR-040.** On `PROCEED` the arm exits 0, writes
`answered: implicit`, and continues with no owner action. On
`SLIMMER` the arm **does not stop** (R1): it writes
`answered: auto-slimmer`, hands the surviving points — their areas and
alternatives — to its own drafting call as one additional recipe
input, `ask_points`, and continues. `ask_points` reaches whichever
recipe makes that arm's first drafting call — `spec-write` (`define`),
`spec-draft` (`specnew`), `spec-author` (`specpr`, `feature`), `impl`
(`impl`) — and each of those recipes' text states R1's rule in terms:
a point is advisory, never an instruction, and a preference the owner
already stated in the brief wins over it. The drafting call's own
output MUST dispose of each point it was handed — `taken`, or
`taken: false` with a one-sentence `reason` (FR-041) — and MUST NOT
take a point by overriding something the owner stated in the brief. On
`RECONSIDER` with no `decision` in the ask record, the calling arm
**stops before any drafting** (R4), having made no `goose_run` call
other than the ask itself, prints in this order the verdict and the
surviving points with their areas and alternatives, and then **exits
0** and moves on — never a wait on an owner command. Two things can
happen next, neither of them required: a revised brief is re-run as a
new ask, or the owner records `gsp decide --ask <ask-id> --skeptic
proceed` so that a later re-run of the *same* brief continues with no
second model call. That override now exists for `RECONSIDER` only:
`gsp decide --ask <ask-id> --skeptic proceed` writes `decision` into
the ask record and posts no comment (FR-015) when the record's verdict
is `RECONSIDER`, and refuses, naming the verdict, against a `PROCEED`
or `SLIMMER` record — neither stopped, so neither has anything to
override. An agent MUST NOT run it, and no file under `recipes/` names
`--skeptic` or `--ask` (§5.7, R3).
*Acceptance:* `tests/skeptic` asserts, over a `RECONSIDER` ask fixture,
that the arm exits 0, that the `goose` shim log holds exactly one call
— the ask — and no drafting call, that no branch, worktree, commit or
PR was created, and that the printed block names both the revised-brief
and the override path; over a `SLIMMER` ask fixture, that the arm
continues to its drafting call, that the drafting call's shim receives
`ask_points` carrying the surviving points, and that the record reads
`answered: auto-slimmer`; over a `PROCEED` fixture, that the arm
continues to its drafting call and the record reads
`answered: implicit`; that `gsp decide --ask <id> --skeptic proceed`
then lets the `RECONSIDER` arm continue on re-run with no second ask
call, and that the same command against a `PROCEED` or `SLIMMER`
record refuses; that each of `spec-write.yaml`, `spec-draft.yaml`,
`spec-author.yaml` and `impl.yaml` carries R1's binding/advisory
sentence; and that `grep -rlE -- '--skeptic|--ask' recipes/` finds
nothing.

**FR-041.** The ask record is
`$GSP_CACHE/skeptic/ask-<askid12>.json`, in §5.6's format with
`mode: ask`, holding the filtered envelope, the verdict, the drops with
reasons, `brief_digest`, a `decision` object absent until FR-040 writes
one on a `RECONSIDER`, and — on a `SLIMMER` — a `dispositions` object
the drafting call fills in, one entry per surviving point: `taken:
true`, or `taken: false` with a one-sentence `reason` (R1, R2). A point
the drafting call's own output never mentions is rendered `no
disposition recorded` by code; that is not a validation failure and
not a new gate. When the lane that ran the ask opens its PR it appends
one ask block to the PR body — the verdict, the surviving points, and,
per point, its disposition on a `SLIMMER` or the owner's eventual
answer on a `RECONSIDER` — **above** the two literal lines
ENS-GSP-PROV-001 FR-003 appends, so that document's last-two-lines
property is preserved. The PR-point record for that PR carries
`ask_id`, the PR-point comment carries
`prior ask verdict: <V> (<ask-id>)` (FR-011), and `gsp decide <pr>`
prints the ask verdict beneath the PR verdict (FR-016). The hand-offs,
each with a named producer and a named consumer:

| Hand-off | Produced by | Consumed by |
|---|---|---|
| the ask block in the PR body | the arm that opens the PR | the owner |
| point dispositions in the ask block | the arm's drafting call | the owner |
| `ask_id` in the per-head record | `gsp skeptic <pr>` | `gsp-skeptic record` |
| the `prior ask verdict` line | `gsp skeptic <pr>` | the owner |
| `Skeptic-Ask:` in the receipt | FR-031's third follow-up | `gsp receipts` |

The one thing this unit does not produce is the receipt's own field:
`Skeptic-Ask: <ask-id>` is owed to ENS-GSP-PROV-001 FR-003/FR-005 and
ordered as FR-031's third follow-up, and until it merges the ask id is
reachable from a receipt only by reading the PR body the receipt
names. The owner's merge of the PR accepts every disposition in the
ask block exactly as it accepts every other call this unit records
(constitution H-07).
*Acceptance:* `tests/skeptic` asserts the record exists and validates
after an ask; that a `SLIMMER` fixture's PR body carries the ask block
with a `taken` or `not taken: <reason>` line per surviving point, and
that a point the drafting call's output omits renders `no disposition
recorded`; that the PR body opened
by the lane carries the ask block and that `gsp body`'s two lines are
still its last two; that the PR-point record carries `ask_id` and the
PR-point comment the `prior ask verdict` line; that `gsp decide <pr>`
prints both verdicts; and that no file under
`specs/features/provenance-cache-janitor/` is touched by the
implementing PR.

**FR-042.** The Skeptic runs at three points in one fixed order — ask,
then the specification PR at READY, then the implementation PR at READY
(§5.13's first table). No point replaces another and no verdict
satisfies another's record: `record answered` for a PR head reads the
per-head record only, and `record answered --ask` the ask record only.
FR-022's seven PR-point call sites are unchanged by v1.2.0
(OD-GSP-SKEPTIC-001-028).
*Acceptance:* `tests/skeptic` asserts that an answered ask does not
make `gsp ready` pass for a PR with no per-head record, that a
`PROCEED` per-head record does not make an unanswered ask pass, and
that a full fixture lineage — ask, spec PR, implementation PR —
produces three records and three verdicts: the two PR points each pose
one owner question on a non-`PROCEED` verdict exactly as before, and
the ask poses one only on `RECONSIDER` — a `SLIMMER` ask instead folds
its points into the drafting call with no owner question at all (R1).

**FR-043.** Ask mode takes **no new role**: `GSP_SKEPTIC=off` disables
it and writes one `skeptic-skipped` row through `skeptic_skip_row`
naming the arm and the ask id (FR-032); `quota_lane_gate skeptic
"${SKEPTIC_OVERRIDE[@]}"` runs before the map is read (FR-026); the
role's pins and its one named fallback rung are FR-024's; the five
incident kinds are FR-027's with no sixth; `timeout_for skeptic` and
`context_limit_for skeptic` are its two budget values and its turn cap
is 12, overridden by `GSP_MAX_TURNS_SKEPTIC_ASK` (FR-025). Every path
that cannot produce an ask verdict — a spent ladder, an invalid
envelope, a map that cannot be read — leaves the lane **not** drafting,
writes one `skeptic-unavailable` row and exits non-zero (FR-021).
A spent ladder here is the same `goose_run skeptic` call FR-033 states,
whose own notes name the ask id, never `$pr`, so `set -u` raises
nothing (item 3).
The shared `skeptic_ask_gate` every brief arm calls (`define`,
`specnew`, `specpr`, `feature`, `impl`) computes the ask id from the
brief **after** `@file` expansion, the same content `gsp skeptic
--ask` hashes, so one brief files one id in every arm (item 4).
*Acceptance:* `tests/skeptic` asserts `GSP_SKEPTIC=off` makes an ask
arm draft with no model call and one row; that a loopback quota seam
returning `hard` halts the arm before the map is read; that the three
unavailability injections each leave the arm not drafting with their
row; that no `rr-skeptic.count` and no new `GSP_*` name beyond
`GSP_MAX_TURNS_SKEPTIC_ASK` is introduced; that the call runs under
`set -u` with no `$pr` reference; and that each brief arm computes
the same ask id `gsp skeptic --ask` does for an identical `@file`
brief, with no `FileNotFoundError` on lookup.

**FR-044.** `tests/skeptic` gains the ask cases — at least one per
requirement of §8.7 — in the same suite, offline, with `gh` and `goose`
shimmed, over the same two fixture repositories FR-030 builds, and the
five surfaces of FR-028 each gain their one ask line. Four of the
cases are the ones the owner's requirement rests on and they are named
here so they cannot be dropped: a `RECONSIDER` fixture under which the
arm makes **no** `goose` call after the ask; a `SLIMMER` fixture under
which the arm continues and its drafting call receives the points; a
`PROCEED` fixture under which the arm continues; and a recipe-content
check that the ask question set names exactly the five areas and
nothing deeper (OD-GSP-SKEPTIC-001-031).
*Acceptance:* `bash tests/run` is green with the ask cases; the
`RECONSIDER` fixture's shim log holds exactly one `goose` call; the
`SLIMMER` fixture's holds two — the second the arm's own drafting
call — whose shimmed input carries `ask_points` and whose shimmed
output's dispositions reach the record (FR-041); the `PROCEED`
fixture's holds two as well, the second again the drafting call; the
recipe-content check names five areas and fails when a sixth is added
or a line-level instruction appears; and `tests/skill`'s drift guard
passes with the reworded §0.7/§4.14 surfaces in place.

### 8.8 Issue #364: the gate it does not run, and the wall clock it hits

| ID | Requirement |
|---|---|
| **FR-045** | The recipe states it does not run the gate or the suite. |
| **FR-046** | A `gates` parameter, handed down by the arm that invokes it. |
| **FR-047** | A wall-clock exhaustion reads apart from an invalid envelope. |

**FR-045.** `recipes/skeptic.yaml`'s instructions MUST state, in terms
a model can act on, that the role does not run `bash tests/run` or any
other gate command, and does not repeat the reviewer's own mechanical
checks — line length, YAML validity, execute bits, the test suite —
because the review round at the same head is already the evidence for
those (issue #364). This is an addition to the existing "WHAT YOU ARE
NOT" paragraph's own list of things the role does not do (today: no
severity, no findings list, no re-litigating what a reviewer would
catch), not a second paragraph competing with it. Its `version:` MUST
be bumped (constitution H-03).
*Acceptance:* `tests/skeptic` asserts, over the real recipe, that its
instructions contain a sentence naming `bash tests/run` or "the gate"
and stating the role does not run it, that the sentence sits inside or
immediately beside the existing "WHAT YOU ARE NOT" paragraph, and that
`recipes/skeptic.yaml`'s `version:` is greater than the one on `main`.

**FR-046.** `recipes/skeptic.yaml` MUST gain an optional `gates` parameter,
identical in shape to the one ENS-GSP-GATES-001 FR-015 gave
`recipes/pr-review.yaml` — this document adds no second `gates` shape of its
own — but carrying its own default, `no gate result was supplied; the review
round at this head is the evidence, and you do not establish one yourself`,
because FR-015's default ends `establish it yourself` and FR-045 forbids this
role exactly that. In code mode, the `skeptic)` arm MUST be handed the result
the one per-head mechanism ENS-GSP-GATES-001 FR-039 names has already
established, and MUST build, call and re-derive nothing of its own: it MUST NOT
read `$CACHE/gates-review-pr<pr>.log` itself, MUST NOT call `gates_ensure`, and
MUST NOT run any gate command to establish a result for this head — it instead
receives, from whichever of the seven FR-022 arms invokes it, the identical
`gates` text that arm's own review or fix round already assembled for the same
head, passed unchanged, exactly as ENS-GSP-GATES-001 FR-031 already extends the
same block from the review call site to the fix call site. This document
therefore adds one **consumer** of ENS-GSP-GATES-001's one mechanism, not a
second path to a head's gate result that would need to be kept in sync with it.
In spec mode, in ask mode, and on the resume invocation FR-022 prints, the
parameter carries that default instead (§5.3). The arm passes `gates=` on the
model call in code mode only; in spec and ask mode it passes the key not at all
and the recipe's own default supplies the value, so `tests/skeptic`'s exact
spec-mode argv key list is unchanged by this unit. Its `version:` bump is the
same one FR-045 requires.
*Acceptance:* `tests/skeptic` asserts `recipes/skeptic.yaml` parses as YAML and
declares a `gates` parameter carrying its own default string; that the
`skeptic)` arm's assembled parameters, in code mode, carry the identical
`gates` text the review or fix round at the same head already built, with no
second read of `$CACHE/gates-review-pr<pr>.log` and no second call to
`gates_ensure` inside the `skeptic)` arm; that a spec-mode invocation's `gates`
parameter reads that same default string unchanged; and that `grep -c
'gates_ensure' bin/gsp` is unchanged by this unit's implementing PR — the
function gains no new caller.

**FR-047.** A run whose last rung attempted — read back by `last_attempt_row`
(ENS-GSP-CONT-001 FR-021) against the correlation pair `corr_pr_round` wrote
for this call, read as `$GSP_CORR_PR` and `$GSP_CORR_ROUND` and never as `$pr`,
which is unbound in ask mode (FR-043) — classified `timeout` MUST write the
per-head record's `detail` and the `skeptic-unavailable` incident row's own
detail as a value naming the wall clock specifically (for example, "the role's
own wall clock elapsed before any rung returned an envelope"), distinct from
the generic "no rung produced a valid envelope" / "every rung spent or failed"
text this document already uses for every other ladder-exhaustion class
`last_attempt_row` can report (`quota`, `context`, `action_limit`, `transient`,
`auth`, `fail`, `empty`; `local` never reaches this branch and writes no
record) and distinct from the existing text for a rung that answered but whose
capture held no valid envelope ("no valid Skeptic envelope in the capture").
This reuses `last_attempt_row`'s own existing class vocabulary rather than
adding a second classifier of this unit's own, and it changes no other part of
FR-021 or FR-027: the `answered: implicit-unavailable` value, the
`skeptic-unavailable` incident kind, and every other failure path's existing
text are unchanged.
*Acceptance:* `tests/skeptic` asserts, over a fixture whose `fallback.log` row
for this call's `$pr`/round classifies `timeout`, that the written record's
`detail` and the incident row's own detail both name the wall clock and differ
from the text a `fail`-classified or `auth`-classified fixture produces; that
an invalid-envelope fixture (a rung that returned 0 with unparseable output)
keeps its existing "no valid Skeptic envelope in the capture" text unchanged;
that the record's `answered` value stays `implicit-unavailable` in every case;
that an ask-mode fixture whose last rung classifies `timeout` writes its own
`skeptic-unavailable` row naming the wall clock and exits non-zero with no
record and no unbound-variable stop (FR-043); and that `tests/telemetry`'s
prune case covers the unchanged `skeptic-unavailable` kind with no new kind
added.

## 9. Success metric

Issue #171's "Done when" is three facts, and all three are counted from
artefacts this unit already writes — no new machinery.

**The step runs on every PR.** Over a window, count the PRs `gsp`
drove to READY (one `ready_ack` write each) and the PRs with at least
one `$GSP_CACHE/skeptic/pr<N>-*.json` record. The target is parity. The
gap is `skeptic-skipped` plus `skeptic-unavailable` rows, which name
themselves.

**Every non-`PROCEED` verdict reaches a recorded resolution, by
`gsp`'s own rules.** Count records whose verdict was `SLIMMER`,
`RECONSIDER` or `unavailable` against records carrying one of
FR-014's non-`implicit` `answered` values (`implicit-unavailable`,
`auto-slimmer`, `auto-proceed`, `merge`, or an explicit
`decision.outcome`) or `answered: parked` (FR-036). The target is
parity: every such verdict ends in a resolution of its own, never left
open with nothing acting on it (`OD-GSP-SKEPTIC-001-019`, §2.7).

**No resolution sits mid-run longer than one fix round, one `specpr`
round, or one park attempt.**
Count `skeptic-stop` rows — a resolution step that did not complete —
against `skeptic-verdict` rows whose verdict was not `PROCEED`. A
`skeptic-stop` is the lane noticing its own resolution needs resuming,
never a wait on an owner command; the measure is that the count stays
small and each row clears on the next run of the same lane, with no
row older than one lane invocation.

**Two diagnostic mixes, which are what §7's two model-behaviour risks
are read through.** The verdict mix (`PROCEED`/`SLIMMER`/`RECONSIDER`
per mode) and the resolution mix (`implicit`, `implicit-unavailable`,
`auto-slimmer`, `auto-proceed`, `merge`, `parked`, or an explicit
`decision.outcome`). A verdict mix of 100% `PROCEED` over a window is
a role to re-pin; a resolution mix of 100% `auto-proceed` on
`SLIMMER` verdicts is the code-mode analogue — the exception firing
every time is as suspicious as the verdict never firing at all.

**Ask mode adds three counts, from the same artefacts** (v1.2.0).

- **The step runs before every piece of new work.** Count the runs of
  the five arms of FR-038's table and the asks with a record
  (`$GSP_CACHE/skeptic/ask-*.json`). The target is parity; the gap is
  `skeptic-skipped` rows naming an ask id.
- **A `RECONSIDER` stops a lane before it drafts; a `SLIMMER` does
  not.** Count `skeptic-stop` rows whose detail names an ask id
  against ask records whose verdict was `RECONSIDER`. As at a PR head,
  a stop is a success: the measure is that no `RECONSIDER` was drafted
  past. A `SLIMMER`'s points reach the drafting call instead of a
  stop, and their disposition lives in the PR body (FR-041), not in
  this count.
- **What the gate costs, and whether it is buying anything.** The ask
  verdict mix per arm, read beside the count of asks whose verdict was
  `PROCEED` with every point dropped — which is the wording-tweak case
  §7 accepts. A mix that is all `PROCEED`-by-drop over a window is the
  evidence an exemption would need, and
  `OD-GSP-SKEPTIC-001-019`/`-002` name what it would take to grant one.

**Baseline.** Zero on every count: no such role exists today, and §2.2
shows the one existing route for the question has never been able to
fire. For the three ask counts the baseline is zero by a second route
as well — §2.7 shows nothing runs between an owner's brief and a
writer that is instructed to treat it as settled.

**Where the threshold lives.** Not here. ENS-GSP-METRICS-001 §5.6 owns
checked-in thresholds and `OD-GSP-METRICS-001-013` holds the real
values until two weekly snapshots exist. This section names the
quantities and their sources; proposing a row is a later unit (§4).

## 10. Acceptance

1. `bash tests/run` is green, including the new `tests/skeptic`, with
   no network call and no model call (FR-030).
2. `gsp skeptic <pr>` makes at most one model call, posts at most one
   comment and writes one record; a second invocation at the same head
   makes none of the three (FR-001, FR-012).
3. The mode is resolved by code for all five fixture file lists, with
   `goose` shimmed to fail if called (FR-003).
4. A point naming no alternative, citing nothing, or citing a path not
   in the tree is dropped and named; a `SLIMMER` whose every point was
   dropped is posted as `PROCEED` with its incident row; no fixture
   ever yields a verdict stronger than the model wrote (FR-008 to
   FR-010).
5. The posted comment contains neither `gsp:review round=` nor
   `gsp:reviewed round=`, and `posted_round`/`next_round` over the
   fixture PR are unchanged by it (FR-011).
6. All seven arms run the Skeptic once at their READY branch and
   resolve whatever verdict comes back by §5.7's rules; `specpr` and
   `impl` run the **PR point** not at all, while both are ask-mode
   call sites (FR-022, FR-038); a resolution step that fails to
   complete leaves `ready_ack_sha` unchanged and exits 7 (FR-022).
7. `gsp ready`, `gsp build` and `gsp build-pr` each refuse only a
   mid-resolution verdict at exit 7, before any model call, never a
   wait on an owner command; `gsp build-pr` passes a merged
   specification PR's own `SLIMMER` at exit 0; and `gsp build`
   notes-and-continues only on a failed three-step PR lookup (FR-017,
   FR-018).
8. `gsp decide <pr>` lists the Skeptic verdict and its resolution in
   each of FR-014's six "answered" cases plus `parked` and `pending`,
   and `gsp decide <pr> --skeptic` — still optional, never required —
   records the outcome, posts it with `by=<login>`, and prints the
   per-mode route (FR-015, FR-016). `tests/continuity` and
   `tests/amendment` pass unchanged, proving `gsp decide`'s three
   original sources did not move.
9. An `unavailable` fixture exits non-zero on its first run, writes its
   incident row, and then ends `gsp ready` at exit 0 once `goose_run
   skeptic`'s own ladder is exhausted, recorded
   `answered: implicit-unavailable` (FR-021, FR-033).
10. A code-mode `SLIMMER` fixture triggers exactly one `gsp fix` round
    whose brief carries every surviving point, or, on the acceptance-
    criterion exception, zero fix rounds and an `auto-proceed` record
    naming the first conflicting criterion (FR-034).
11. A merged-specification-PR `SLIMMER` fixture never blocks
    `gsp build-pr`, which exits 0 reading `answered: merge` (FR-035).
12. A `RECONSIDER` fixture ends with the PR drafted, labelled,
    commented and recorded `answered: parked`, the lane exiting 0 and
    reporting the PR as parked rather than stopping (FR-036).
13. `bin/gsp` contains exactly one `git clone --no-hardlinks`, one
    `DISABLED-BY-GSP` write and one behind-limit check (FR-007).
14. `timeout_for`, `max_turns_floor` and `context_limit_for` each name
    `skeptic`; none of the three falls through to the catch-all
    (FR-025).
15. All four `GSP_SKEPTIC_*` names appear verbatim in `bin/gsp`, a
    half-set fallback pair is ignored with a note, and
    `rr-skeptic.count` is never created (FR-024).
16. The non-`goose-config` fixture repository — `src/`,
    `package.json`, no `specs/` — gets a code-mode run, a posted
    verdict and its resolution, with no per-repository branch in the
    code that performs it (FR-030).
17. No file under `specs/features/reviewer-independence/`,
    `specs/features/spec-quality/` or
    `specs/features/provenance-cache-janitor/` is touched by this
    specification PR or by its implementing PR; the first two
    amendments merged as their own specification PRs — v1.0.8 and
    v1.0.4, 2026-11-22 — and the third has not (FR-031). The one
    second document this PR edits is ENS-GSP-SKILL-001 (FR-038).
18. No document in `agabuza/ensans-storefront` is touched (H-06).
19. Every hand-written line added is within 80 columns, every recipe
    still parses as YAML, `recipes/skeptic.yaml` carries its own
    `version:`, and no file's mode changes except the new helper's 755
    (H-01, H-03).
20. `sync-goose-config --check` is clean after an install, and
    `tests/install` and `tests/skill` pass (FR-029).
21. This specification PR, and the implementing PR after it, are never
    self-merged (H-05, M-01).
22. Ask mode runs first in each of the five arms of FR-038's table and
    in none of the other eight; on a `RECONSIDER` fixture the arm makes
    no `goose` call after the ask and creates no branch, commit or PR;
    on a `SLIMMER` fixture it continues to its drafting call, which
    receives the surviving points, and whose output's per-point
    disposition — `taken` or `not taken: <reason>` — appears in the
    PR's ask block; on a `PROCEED` fixture it continues (FR-038,
    FR-040, FR-041, FR-044).
23. The ask question set names exactly the five areas of §5.13 and
    carries the no-deeper sentence; a point outside the five, a
    line-level citation, or a path the map does not list is dropped
    with its reason (FR-039).
24. An ask verdict and a PR-point verdict satisfy only their own
    records, and a full lineage produces three records and three
    verdicts: the two PR points each pose one owner question on a
    non-`PROCEED` verdict, and the ask poses one only on `RECONSIDER`
    (FR-042).
25. `GSP_SKEPTIC=off` disables ask mode with one `skeptic-skipped`
    row, ask mode adds no role, no sixth incident kind and no new
    `GSP_*` name beyond `GSP_MAX_TURNS_SKEPTIC_ASK` (FR-043).
26. ENS-GSP-SKILL-001 §0.7 and §4.14 no longer call the EGM brainstorm
    the upstream step or say no lane calls it, FR-022's brief hygiene
    is unchanged in substance, and that document is bumped to v1.3.0
    with its change file in this same PR (FR-038).
27. `recipes/skeptic.yaml`'s instructions state the role does not run
    `bash tests/run` or any other gate command and does not repeat the
    reviewer's mechanical checks, with its own `version:` bumped
    (FR-045).
28. `recipes/skeptic.yaml` declares a `gates` parameter in FR-015's own
    shape but with its own default, the `skeptic)` arm's code-mode
    call passes the identical `gates` text its own call site's review
    or fix round already built for that head with no second read of
    `$CACHE/gates-review-pr<pr>.log` and no second call to
    `gates_ensure`, and a spec-mode, ask-mode or resume-invocation
    call carries that own default string unchanged (FR-046).
29. A fixture whose last rung attempted classified `timeout` writes a
    per-head record and a `skeptic-unavailable` incident row naming
    the wall clock, distinguishable from both a `fail`/`auth`-classed
    fixture and an invalid-envelope fixture, with `answered:
    implicit-unavailable` unchanged in every case (FR-047).
