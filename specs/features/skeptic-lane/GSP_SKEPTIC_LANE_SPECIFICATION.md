# GSP Skeptic Lane — One Blocking Push-Back, Fresh Eyes, Every PR

**Specification ID:** ENS-GSP-SKEPTIC-001
**Status:** `Proposed` — `ENS-GSP-SKEPTIC-001-ADOPT` is `proposed`, so
drafting, review and the merge of this specification PR may proceed but
**implementation MUST NOT begin** until that record is `accepted`; the
merge is the owner's act alone (constitution H-05, ENS-WORKFLOW-001 §5).
The five records `-001` to `-005` are `accepted` — the owner stated them
on 2026-11-20 in issue #171 and in this unit's problem statement — and
they are not reopened here. `OD-GSP-SKEPTIC-001-016` is also `accepted`,
as drafted (owner, 2026-11-22; #190 merged 2026-11-25). The other twenty
records, `-006` to `-015` and `-017` to `-026`, are delegated calls
recorded `proposed` at the defaults §5 is drafted to (ENS-WORKFLOW-001
FR-020); none of them gates anything. The owner's three binding
requirements of 2026-11-25 are quoted where they bind (§0.4, §5.13) and
are not delegated calls.
**Version:** 1.1.0
**Date:** 2026-11-25
**Owners:** the repository owner — adoption, and any of the twenty-one
delegated calls of §0.4 they wish to reverse; no other approver.
**Governing and related specifications:** ENS-SDS-001 (normative
language, §0.1); ENS-WORKFLOW-001 (§2.3 the round budget, §2.6 decision
records, §4.1/§4.3/§4.5 the entry points, §5 the merge gate, FR-014 and
FR-020) — hardened here, never redefined (§0.2, constitution H-06);
the constitution's H-01, H-02, H-03, H-05, H-06 and P-01;
ENS-GSP-CORPUS-001 (FR-004 records, FR-006 registration, FR-007 the
generated `specs/state/` files, and `governing_specs()`, whose path
filter §5.2 reuses); ENS-GSP-SPECQ-001 (FR-012 check f's OWNER route,
§6.5's research-brief heading — the boundary §5.10 amends by the one
follow-up specpr FR-031 names); ENS-GSP-INDEP-001 (FR-008 the closed
checking-role list, FR-009 the family partition, FR-020 the named
fallback rung — extended by the second follow-up specpr FR-031 names);
ENS-GSP-FREEZE-001 (§5.4 the "agreed" stop this composes with, §5.1's
frozen set, which is why both amendments are specprs and not edits in
an implementing PR); ENS-GSP-VERD-001 (FR-010's capture scan, reused
through `extract_candidate`, with no amendment owed); ENS-GSP-CONT-001
(FR-001 the per-PR case file and FR-010's round cap, neither of which
this unit writes to); ENS-GSP-AMEND-001 (FR-011/FR-013 `gsp decide`,
the decision mechanism this reuses rather than replacing);
ENS-GSP-QUOTA-001 (FR-010 the lane gate this lane also takes);
ENS-GSP-HARD-001 (FR-005 `timeout_for`, FR-007 the turn floor, FR-010
the context limit); ENS-GSP-CALIB-001 (FR-005, the cohort the new role
joins); ENS-GSP-TELE-001 (FR-017 the correlation record);
ENS-GSP-SKILL-001 (FR-003 and FR-019, the operator skill and its drift
guard; and §0.7/§4.14 FR-022, the EGM brainstorm hand-off, which v1.1.0
reconciles with ask mode in this same PR — see §0.3 and FR-034);
ENS-GSP-INSTALL-001 (FR-001/FR-008 the install manifest);
ENS-GSP-PROV-001 (FR-003's two shell-appended PR-body lines and FR-005's
body grep — the one amendment ask mode owes, ordered as FR-031's third
follow-up, never edited here);
ENS-GSP-METRICS-001 (§5.6, where §9's metric's threshold row belongs).
**History:** see specs/changes/, newest v1.1.0

## 0. Document control and precedence

### 0.1 Normative language

MUST, MUST NOT, SHOULD, SHOULD NOT and MAY carry their ENS-SDS-001
meanings. A sentence without one of them is context, not a
requirement; every obligation this document creates sits in a §8 row.

### 0.2 Scope of authority

This document owns **one new `gsp` lane** — a command, a recipe, a
Python helper, four mechanical stops and the places the lane is
invoked from — and nothing else:

1. `gsp skeptic <pr>`, one bounded model run per PR head (§5.1 to
   §5.6);
2. the owner-decision route and the three stops that make the verdict
   blocking (§5.7, §5.10);
3. the seven lane call sites that run it automatically once a review
   loop reaches READY (§5.9);
4. `gsp skeptic --ask <brief>` — **ask mode**, the earliest of the
   three Skeptic points, the mandatory first step of every arm that
   starts new work from an owner brief, and the fourth stop, which
   holds such an arm **before** it drafts (§5.13).

It leaves to others, explicitly:

- **Whether a finding blocks a round.** That is ENS-GSP-CONT-001 and
  ENS-GSP-VERD-001. The Skeptic produces no `findings[]` entry, no
  severity and no round. It never grades (§5.12).
- **What the spec reviewer checks.** That is ENS-GSP-SPECQ-001. This
  unit does not widen, narrow or re-grade checks a to f. The one
  sentence of FR-012 that was redundant was retired by a follow-up
  specpr (FR-031), merged as ENS-GSP-SPECQ-001 v1.0.4, #189,
  2026-11-25, and not edited here.
- **The checking-role list and the fallback-rung table.** Those are
  ENS-GSP-INDEP-001 FR-008 and FR-020, both closed. Adding `skeptic`
  to them was an amendment to that document, ordered as the second
  follow-up specpr (FR-031), merged as ENS-GSP-INDEP-001 v1.0.8,
  #190, 2026-11-25; §5.11 states what that means here.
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
  rules are kept in substance (FR-034, OD-GSP-SKEPTIC-001-024).
- **The receipt's own fields.** ENS-GSP-PROV-001 FR-003 owns the two
  literal lines `gsp body` appends and FR-005 owns the grep that
  rebuilds a receipt from them. The one `Skeptic-Ask:` line ask mode
  owes that document is ordered as FR-031's third follow-up specpr and
  is not written here; FR-037 states what holds in the interval.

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
Guard 1 is why all three of FR-031's amendments are specification PRs: an
implementing PR may not amend a specification, and neither
ENS-GSP-INDEP-001's FR-008 list nor ENS-GSP-SPECQ-001's FR-012 falls in
any of guard 1's three allowed areas.

**ENS-GSP-AMEND-001.** `gsp decide` is the owner's decision surface for
a PR and `decide_packet` already writes one proposed record per OWNER
finding. The Skeptic reuses both: its question is posted in the same
`### F1 - OWNER - <question>` block `gsp-verdict` renders, and
`gsp-decide` gains **one source**, not a second mechanism (FR-016). The
owner's answer is recorded through `gsp decide` too (FR-015). Ask mode
adds one selector to that same command and no mechanism of its own:
`gsp decide --ask <ask-id> --skeptic proceed` names an ask instead of a
PR, because at ask time no PR exists (FR-036).

**ENS-GSP-SKILL-001.** §0.7 of that document records an owner request
of 2026-11-10: EGM's `egm-brainstorm` skill is an interactive
adversarial challenge an operator runs in Claude Code before writing
the brief, documented as a hand-off into `gsp define` (its FR-022).
Two of its sentences — that the brainstorm is "optional and upstream"
as *the* upstream step, and that "no lane calls it" — are falsified by
ask mode, which is mandatory and is called by six arms (§5.13). The
owner's 2026-11-25 request is what falsifies them, so this PR amends
that document's §0.7 and §4.14 to the narrower true statement: the
brainstorm stays available as an **optional interactive companion**
before the brief is written, and the mandatory upstream step is `gsp`'s
own ask mode. Nothing else in ENS-GSP-SKILL-001 moves, and FR-022's
brief hygiene — the brief is never committed, only the owner's sections
reach `gsp define` — is kept in substance (FR-034).

**ENS-GSP-PROV-001.** A receipt is rebuilt from two lines `gsp body`
appends to a PR body by shell (its FR-003) and grepped back out of
GitHub (its FR-005). Ask mode wants a third line, `Skeptic-Ask:
<ask-id>`, so a receipt links the ask that licensed the work. That is
an amendment to two of that document's FRs, so it is ordered as
FR-031's third follow-up specpr rather than taken here, and FR-037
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
| ENS-GSP-SKEPTIC-001-ADOPT | proposed | owner | adoption |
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
| OD-GSP-SKEPTIC-001-019 | proposed | drafter | delegated |
| OD-GSP-SKEPTIC-001-020 | proposed | drafter | delegated |
| OD-GSP-SKEPTIC-001-021 | proposed | drafter | delegated |
| OD-GSP-SKEPTIC-001-022 | proposed | drafter | delegated |
| OD-GSP-SKEPTIC-001-023 | proposed | drafter | delegated |
| OD-GSP-SKEPTIC-001-024 | proposed | drafter | delegated |
| OD-GSP-SKEPTIC-001-025 | proposed | drafter | delegated |
| OD-GSP-SKEPTIC-001-026 | proposed | drafter | delegated |

**The one thing the owner alone can supply.**
`ENS-GSP-SKEPTIC-001-ADOPT` gates implementation. Accepting it costs
one extra cloud call on every PR `gsp` drives, one more on every ask
that starts new work (§5.13), and a refusal that can stop an unattended
lane at exit 7 — before it drafts, or before it reports a PR ready —
waiting on a human. That is the intended effect, not a side effect, and
it is not a call a drafter may make for the owner.

**The three the owner stated on 2026-11-25.** v1.1.0 exists because the
owner asked for one thing: "Update the adversarial brainstorm step that
runs before define so it acts as a skeptic reviewing the owner's ask,
and make it a mandatory first step before any implementation starts."
Three requirements in that request are the owner's own and bind §5.13
without a delegated record between them and the text:

1. **What ask mode is for** — (a) assess whether the request makes
   sense; (b) look for a slimmer, easier or lower-effort way to reach
   the same goal (§5.13, FR-035).
2. **How deep it goes** — exactly five areas and no deeper: overall
   architecture, components, interactions, user experience, and general
   overlaps with other existing functionality. No line-level,
   code-level, test-level or wording review (§5.13, FR-035).
3. **That it is mandatory** — no entry point that starts new work from
   an owner brief may skip it (§5.13, FR-033, FR-034).

They are quoted rather than recorded as `accepted` records because the
request itself is the artefact and §2.6's attribution rule forbids
manufacturing a record for words already quoted where they bind. What
the owner delegated in the same breath — where exactly ask mode runs,
what it reads, how its verdict is recorded, and what it costs — is the
eight records `-019` to `-026`.

**The five the owner has already made.** `-001` to `-005` are the
owner's own, stated in issue #171 and in this unit's problem statement
on 2026-11-20, recorded `accepted` and bound by §5. They are: the
verdict is blocking (`-001`); every PR, no size threshold (`-002`); the
specification-PR focus (`-003`); the implementation-PR focus (`-004`);
and a repository-agnostic built-in lane with no per-repository code
(`-005`). §5 is written to all five and reopens none of them.

**The twenty-one delegated calls.** Each is a call the drafter made on
the owner's standing instruction (ENS-WORKFLOW-001 FR-020), recorded
`proposed` so the owner may reverse it, and each names in its record
the one-line change that reverses it. §5 is drafted to all twenty-one,
so none of them blocks drafting, review or — once ADOPT is accepted —
building. The owner has already exercised this for one of the
twenty-one: `-016` is `accepted`, as drafted (2026-11-22; #190 merged
2026-11-25); the remaining twenty stay `proposed`. In one line each:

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
- **-019** ask mode's call sites are the six arms of §5.13's table and
  the six that never run it, with `impl` conditional on its brief;
- **-020** ask mode is given the brief plus a high-level map of the
  repository — the tree, the spec index, the README headings — and no
  source file and no review history;
- **-021** ask mode reuses §5.5's three verdicts and stops a lane at
  exit 7 **before** any drafting, with two named ways out;
- **-022** the ask record is keyed by an ask id, a digest of repository
  and brief, and its verdict is carried into the PR body the lane later
  opens;
- **-023** ask mode is the earliest of three Skeptic points and
  replaces neither of the other two;
- **-024** the EGM brainstorm stays an optional interactive companion
  and stops being called "the upstream step";
- **-025** ask mode takes no new role: the skeptic role's pins, its
  fallback rung, its quota gate and its off seam, with a smaller turn
  cap;
- **-026** ask mode's acceptance criteria are fixtures in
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

The first is **ask mode**, added in v1.1.0 on the owner's 2026-11-25
request: `gsp skeptic --ask <brief>`, one bounded model run against the
owner's brief and a high-level map of the target repository, run as the
**mandatory first step** of every arm that starts new work from a brief
— `define`, `specnew`, `specpr`, `feature`, `impl` when it has a brief
and no governing specification, and `build`/`build-pr` only where no
ask record exists for the lineage. It runs before any model call that
drafts or researches, reviews exactly five areas and goes no deeper,
and a `SLIMMER` or `RECONSIDER` stops the arm at exit 7 **before** a
line is drafted (§5.13).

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
neither of the others (§5.13, OD-GSP-SKEPTIC-001-023). The rest of this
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

The verdict is blocking. It produces exactly one owner question per PR
head, answered through the existing decision mechanism — `gsp decide` —
with two outcomes: *proceed as specified*, or *go slimmer*, which
routes back to `gsp specpr` for a specification PR and `gsp fix` for an
implementation one. A `PROCEED` verdict needs no separate owner action;
the owner's merge is the decision. `SLIMMER` and `RECONSIDER` block
until an explicit recorded decision exists: `gsp ready` fails the PR at
exit 7, and `gsp build`/`gsp build-pr` refuse to build from a
specification PR in that state.

It never grades, never loops and is never re-raised for the same head.
Every mechanical part — the verdict parse, the per-head record, the
three stops — is code with no model call. An unavailable Skeptic fails
visibly: the PR is not ready, and only an explicit recorded owner
decision moves it.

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
run from exactly two call sites: `gsp research` (`bin/gsp:6823`) and
`gsp specnew` (`bin/gsp:7353`). `gsp define` reaches
`goose_run spec-write` (`bin/gsp:6405` gates the lane for it) and never
researches; `gsp specpr` reaches `goose_run spec-author`
(`bin/gsp:7736-7741`) and never researches. Under either of those two
entry points no brief exists at all, so FR-012's condition is false by
construction.

**The reviewer is never handed the brief.** `recipes/spec-review.yaml`
declares nine parameters — `pr`, `repo`, `round`, `reading`, `focus`,
`previous_reviewed_sha`, `case_file`, `constitution`, `decisions`
(`recipes/spec-review.yaml:124-163`) — and `brief` is not among them.
The word "brief" appears in that file exactly once, inside check f's own
condition (`recipes/spec-review.yaml:271`), and the prompt never names
the path the brief is written to (`$GSP_CACHE/brief-<slug>.md`,
`bin/gsp:6821`). So even under `specnew` the reviewer cannot establish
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
  earlier rounds settled (`bin/gsp:226`, `gsp-case`'s `cmd_prior`);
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
  (`specs/features/spec-quality/GSP_SPEC_QUALITY_SPECIFICATION.md:192`)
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
| `define` | `bin/gsp:6450-6463` | specification PR |
| `specloop` | `bin/gsp:8210-8222` | specification PR |
| `specnew` | `bin/gsp:7424-7432` | specification PR |
| `build` | `bin/gsp:6749-6763` | implementation PR |
| `build-pr` | `bin/gsp:6490`, execs `build` | implementation PR |
| `loop` | `bin/gsp:8320-8324` | implementation PR |
| `feature` | `bin/gsp:7659-7666` | implementation PR |

Each of them, at that branch, writes the READY acknowledgement
(`ready_ack_write`, `bin/gsp:387`) and prints a block that hands the PR
to the owner. Nothing runs between the acknowledgement and the hand-off.
That gap is where the Skeptic goes (§5.9).

### 2.6 Decisions recorded here

Twenty-seven records, one file each under
`specs/features/skeptic-lane/decisions/`, in ENS-WORKFLOW-001 §2.6's
nine-key form — nineteen from v1.0.0 and eight added by v1.1.0 for ask
mode (`-019` to `-026`).

`ENS-GSP-SKEPTIC-001-ADOPT` is the owner's and gates implementation
(§0.4). `OD-GSP-SKEPTIC-001-001` to `-005` are `accepted` because the
owner stated each of them outright, dated 2026-11-20, in issue #171 and
in this unit's problem statement; each record quotes the owner's own
words and states what reopening it would cost.
`OD-GSP-SKEPTIC-001-016` is also `accepted`, as drafted (owner,
2026-11-22; #190 merged 2026-11-25). The other twenty remaining
records are calls the drafter made under FR-020, recorded `proposed`
rather than left open, because a question the drafter answered is a
record the owner may reverse and not a question put back to them. Each
names the one-line change that reverses it and carries either an
`enforced_by` test or a `revisit_when` trigger, as
ENS-GSP-CORPUS-001 FR-004 requires.

No other record here is `accepted` besides `-016` above. Nothing in §5
beyond the five was stated by the owner as a settled call about
mechanism: the problem statement sets the goal and the five bindings
and says "the author decides details", and every other choice below is
the drafter's. Attributing one of them to the owner would be
manufacturing a record, which §6's attribution rule forbids.

The same rule is why v1.1.0 adds eight `proposed` records and no new
`accepted` one. The owner's 2026-11-25 request states three
requirements — what ask mode is for, that it stops at five areas, and
that it is mandatory — and those are quoted verbatim where they bind
(§0.4, §5.13), which is the artefact. A record restating a quotation
adds a file and no fact. Everything the same request left to the
drafter — the call sites, the input, the verdict route, the record, the
ordering against the two PR points, the EGM reconciliation, the cost
seams and the fixtures — is one record each, `-019` to `-026`.

### 2.7 Nothing challenges the ask before the drafting starts

The v1.0.0 lane runs at READY. By then the document exists, its shape
has been argued through up to three rounds, and the cheapest change —
not writing it — costs the most to take. Three facts, measured in the
tree, say nothing asks earlier.

**The brief reaches a writer and nobody else.** `gsp define` goes
straight to `goose_run spec-write` (`bin/gsp:6405` gates the lane for
it) and `gsp specpr` straight to `goose_run spec-author`
(`bin/gsp:7736-7741`). Neither researches, neither reviews, and the
first checking role of either path runs after a PR exists (§2.2).

**The writer is instructed to treat the ask as settled.**
`recipes/spec-write.yaml:61-65` reads "A preference they stated is an
ANSWER, not an open question … Record it as a §2.6 record,
`status: accepted`, `decided_by: owner`", and `spec-draft` carries the
same rule at `recipes/spec-draft.yaml:71-76`. That is correct for a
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
false and reworded here (§0.3, FR-034).

## 3. Current implementation assessment

### 3.1 What already exists and is reused rather than rebuilt

| Need | What already does it | Where |
|---|---|---|
| a read-only clone on a head | `review)`'s clone block | `bin/gsp:5579-5645` |
| one worker per PR | `review-pr<N>.lock` | `bin/gsp:5558-5578` |
| pull JSON out of a capture | `extract_candidate` | `libexec/gsp-verdict:212` |
| the owner's question block | `_render_decision` | `libexec/gsp-verdict:256` |
| gather owner questions | `gsp decide` | `bin/gsp:6013` |
| the spec files of a diff | `governing_specs()` | `bin/gsp:3871-3876` |
| the house rules as text | `constitution_text()` | `bin/gsp` |
| rung independence | `INDEP_CHECKING_ROLES` | `bin/gsp:1786-1788` |
| a named fallback rung | `indep_fallback_vars` | `bin/gsp:1813-1831` |
| quota before setup | `quota_lane_gate` | `bin/gsp:1060` |
| wall clock per role | `timeout_for` | `bin/gsp:1316` |
| turn cap per role | `max_turns_floor` | `bin/gsp:1345` |
| correlation on every row | `corr_pr_round` | `bin/gsp` |
| one incident row | `incident` | `bin/gsp` |
| help for one subcommand | `SUBCMD_USAGE` | `bin/gsp:176` |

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
  block (`libexec/gsp-verdict:102-204`). `libexec/gsp-skeptic` calls
  it and validates the result itself (OD-GSP-SKEPTIC-001-017).
- **The owner question.** `gsp decide` already gathers
  `### F<n> - OWNER - <title>` blocks and reads a `Default:` line out
  of each (`libexec/gsp-decide:38-41`, `:59-71`). The Skeptic's comment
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
  (`libexec/gsp-verdict:43-46`) holds five review verdicts and none of
  them fits a push-back. The Skeptic's envelope is its own.
- **Nothing posts a non-round comment with a machine-readable marker.**
  `<!-- gsp:reviewed round=N head=SHA -->` (`bin/gsp:5953`) is written
  into a findings file and `gsp:review round=N` into a posted *review*;
  both are counted as rounds by `posted_round` (`bin/gsp:3199`) and by
  `post_review`'s duplicate guard (`bin/gsp:2895`). A Skeptic comment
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
(`bin/gsp:7742`), and `gsp impl` makes the first implementation push and
stops (`bin/gsp:7447`). Neither reaches a READY verdict, so neither is a
**PR-point** call site: that point runs when a loop *reaches READY*, and
these two hand off to `gsp specreview` and `gsp review` for that. Both
are **ask-mode** call sites, because both start new work from an owner
brief — `specpr` always, `impl` when it is handed a brief and no
governing specification resolves (§5.13, FR-034). The two facts are
different: one is about a head that has been reviewed, the other about
a request that has not been drafted. A bare
`gsp specreview` or `gsp review` that returns READY is likewise not a
lane; it writes the ready ack (`bin/gsp:5965`) and stops. For those
paths the enforcement is the stop in `gsp ready` and in
`gsp build`/`gsp build-pr` (FR-017, FR-018), which is where an operator
driving by hand meets the same gate as an unattended lane.

## 4. Scope and non-goals

**In scope.** One new `libexec/gsp-skeptic` (Python, standard library
only, mode 755); one new `recipes/skeptic.yaml`; one new `gsp skeptic`
subcommand; one new `--skeptic` flag pair on `gsp decide`; one
extracted clone function and seven call sites in `bin/gsp`; the three
mechanical stops of §5.7 and §5.10; one new exit code; one new role in
`timeout_for`,
`max_turns_floor`, `context_limit_for` and `quota_lane_gate`; five new
incident kinds; six new environment variables; one new source in
`libexec/gsp-decide`; one new `tests/skeptic` suite sourced by
`tests/run`, including a non-`goose-config` fixture repository; one line
in `install-manifest.txt` and its `INSTALL.md` partner; one root
`README.md` command row and one section; one `gsp help` command row and
the env lines; one row in the operator skill's pointer table;
twenty-seven decision records; two change files; one `specs/README.md`
§2 row; and the regenerated `specs/state/` files.

**Also in scope, from v1.1.0 and bounded by §5.13.** One `--ask`
invocation form on `gsp skeptic` and a third permitted value, `ask`, of
the recipe's existing `mode` parameter (FR-002, FR-033); one closed
ask-mode question set naming exactly five areas (FR-035); the six
ask-mode call sites and the pre-drafting stop (FR-034); one ask record
keyed by an ask id, and the ask block the lane carries into the PR body
it later opens (FR-037); one `--ask <ask-id>` selector on `gsp decide`
beside the existing `--skeptic` pair (FR-036); one ask-mode turn cap
and its `GSP_MAX_TURNS_SKEPTIC_ASK` override (FR-039); the ask cases of
`tests/skeptic` (FR-040); one risk block (§7); eight decision records;
and — in the same PR, because this amendment is what falsifies them —
the reworded §0.7 and §4.14 of **ENS-GSP-SKILL-001**, bumped to v1.1.0
with its own change file (FR-034).

**Out of scope, and each for a stated reason.**

- **Repairing ENS-GSP-SPECQ-001 FR-012's plumbing.** §2.2 shows the
  check-f OWNER route cannot fire. Handing `spec-review` a `brief`
  parameter would be a change to that document's own FR and to its
  recipe, and the question is moving out of `spec-review` anyway
  (FR-031). Named as a follow-up, not attempted here.
- **Editing ENS-GSP-INDEP-001, ENS-GSP-SPECQ-001 or ENS-GSP-PROV-001
  here.** All three amendments FR-031 names are follow-up
  specification PRs (OD-GSP-SKEPTIC-001-016). ENS-GSP-FREEZE-001
  guard 1 is why they cannot ride in an implementing PR either. The one
  second document v1.1.0 does edit is ENS-GSP-SKILL-001, and only
  because this amendment is what makes two of its sentences false: a
  specification PR may carry that reconciliation — ENS-GSP-SKILL-001's
  own PR carried amendments to ENS-GSP-INSTALL-001 and ENS-GSP-HYG-001
  the same way — and leaving a false sentence standing for the length
  of a follow-up is the worse of the two options (FR-034,
  OD-GSP-SKEPTIC-001-024).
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
  dropped by code (FR-035), and widening the set is a later unit with
  the owner's own decision behind it.
- **Reading source files, tests or the review history in ask mode.**
  The input is the brief plus the map of §5.13
  (OD-GSP-SKEPTIC-001-020). A deeper read is both the wrong depth and
  the wrong cost for a step every lane now pays.
- **Making the EGM brainstorm mandatory, installing it, or retiring
  it.** It stays an optional interactive companion, installed by the
  operator (ENS-GSP-SKILL-001 §0.7 as reworded here, FR-034).
- **A `gsp ask` command of its own.** Ask mode is one invocation form
  of the lane that already exists, on the role that already exists
  (OD-GSP-SKEPTIC-001-025). A second subcommand would need its own
  usage row, help row, three budget arms and quota gate for one
  parameter's worth of difference.
- **Re-asking an answered ask.** One ask id, one question, one answer
  (FR-033). A revised brief is a new ask by construction, because the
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
already makes (`bin/gsp:8133`) — and classifies:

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
is required as it is in spec mode (§5.13, FR-033). Nothing else in this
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
dropped as `line-level citation in ask mode` (FR-035). Everything else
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
6. exactly one owner question, in `gsp decide`'s own block shape:

   ```text
   ### F1 - OWNER - Proceed as specified, or go slimmer?
   - **Where:** `<governing spec or the diff>`
   Options: proceed as specified, go slimmer
   Default taken: <see §5.7>
   ```

The comment MUST NOT contain the strings `gsp:review round=` or
`gsp:reviewed round=`: both are round markers, counted by
`posted_round` (`bin/gsp:3199`) and by `post_review`'s duplicate guard
(`bin/gsp:2895`), and a Skeptic comment that was counted as a round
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
rendered verdict is **printed** instead of posted (§5.13, FR-037). The
per-head record of a PR the ask later produced carries `ask_id`, and
the PR body carries the ask block, so the two keys join into one
lineage the owner reads once.

### 5.7 Authority: the owner's decision, and the stop

The Skeptic has exactly one authority: it produces **one owner question
per PR head**. It grades nothing, blocks no round, and is never
re-raised for a head it has already judged.

**What each verdict needs from the owner**
(OD-GSP-SKEPTIC-001-007, the one the owner may flip):

- **`PROCEED`** — nothing. The question is posted with
  `Default taken: proceed as specified — satisfied by your merge, with
  no separate action`, the record is written `answered: implicit`, and
  the PR is ready. The owner's merge **is** the decision; asking for a
  recorded click as well would add a step to the common case for no
  information, and under H-05 the merge is already an act only the
  owner can perform. The record and the comment both say so, so an
  implicit answer is never invisible.
- **`SLIMMER`** and **`RECONSIDER`** — an explicit recorded decision.
  Until one exists the PR is **not ready**: `gsp ready` refuses at exit
  7 (FR-017), `gsp build`/`gsp build-pr` refuse to build from it
  (FR-018), and the lane that ran the Skeptic stops and prints the
  command that answers it.

The owner may flip `PROCEED` to needing an explicit decision too by
accepting a reversal of `OD-GSP-SKEPTIC-001-007`; the record names the
one-line change (`skeptic_answered()` stops treating `PROCEED` as
satisfied).

**How the owner answers — the existing mechanism, extended by one
flag.** `gsp decide <pr>` is already the owner's one-sitting view of
everything open on a PR (ENS-GSP-AMEND-001 FR-011). It gains:

- `gsp decide <pr>` lists the Skeptic's question under its own heading,
  with the verdict, the head, the surviving points and whether it is
  answered (FR-016);
- `gsp decide <pr> --skeptic proceed` records *proceed as specified*;
- `gsp decide <pr> --skeptic slimmer` records *go slimmer* and prints
  the route — `gsp specpr <spec> <branch> "<the slimmer scope>"` for a
  specification PR, `gsp fix <pr>` for an implementation one.

Either flag posts **one** PR comment carrying
`<!-- gsp:skeptic-decision head=<sha40> outcome=<proceed|slimmer>
by=<login> at=<iso8601> -->` and writes the outcome into the per-head
record. The decision is therefore recorded in two places and visible on
the PR, which is the issue's own "Done when".

**Who may run it.** `gsp` cannot authenticate the owner, and it does not
pretend to: the recorded `by=<login>` is the GitHub account the `gh`
token belongs to, which is the same trust model the merge button has.
An agent MUST NOT run `gsp decide --skeptic` in either form —
`gsp decide <pr> --skeptic …` or
`gsp decide --ask <ask-id> --skeptic …` — no recipe in this
repository calls either, and `tests/skeptic` asserts that no file under
`recipes/` names `--skeptic` or `--ask`. That is an enforced boundary on this
corpus's own roles and an honest limit elsewhere; §7 carries the
residual risk with "nobody notices" where that is the truth.

### 5.8 When the head moves

A verdict and a decision are both bound to one head sha. When the head
moves, exactly one of three things happens, and code decides which
(OD-GSP-SKEPTIC-001-014):

1. **The diff did not change.** The new head's diff against the merge
   base has the same digest as the judged head's — a rebase, an amend,
   a force-push with no content change. The verdict **and** the owner's
   decision carry forward: the record for the new head is written
   `carried_from: <old head12>`, no comment is posted and no model call
   is made. This is the only case in which an earlier decision stands.
2. **The diff changed, and the next review round reaches READY.** The
   Skeptic runs again, on the new head, and produces one new question.
   An earlier decision is carried into the new record as
   `prior_decision: <outcome> at <old head12>` and is printed in the
   new comment, so the owner is not asked from zero — but the question
   **is** asked, because the thing it was answered about has changed.
3. **The diff changed and no review round has reached READY yet.**
   Nothing happens. The Skeptic runs only at a READY head (§5.9), so a
   fix push mid-loop costs nothing. This is what bounds the cost to at
   most one Skeptic call per READY head rather than one per push.

A *go slimmer* answer is expected to move the head — that is the whole
point of it — so case 2 is its normal successor. The per-PR run cap
(FR-019) is what keeps that from being an unbounded exchange.

### 5.9 Where the lane runs automatically

In seven arms, at the point §2.5's table names, between the READY
acknowledgement and the block that hands the PR to the owner
(OD-GSP-SKEPTIC-001-018):

| Arm | Mode it will resolve | What a block does |
|---|---|---|
| `define` | spec | the lane stops; prints the answer command |
| `specloop` | spec | the lane stops; prints the answer command |
| `specnew` | spec | the lane stops; prints the answer command |
| `build` | code | the lane stops before step 7 |
| `build-pr` | code | via its `exec` into `build` |
| `loop` | code | the lane stops instead of printing READY |
| `feature` | code | the lane stops before step 7 |

`specnew` and `feature` are not in the owner's list and are included
anyway: each makes the same `goose_run` calls against the same PR as a
named arm, so leaving them out would leave the gate open for whoever
types the other command. The reasoning is `OD-GSP-FREEZE-001-004`'s,
reused (OD-GSP-SKEPTIC-001-018).

In the three `build`-shaped arms the Skeptic runs **before** `gsp ready`
(`bin/gsp:6750`, `:7660`), so the §3.3 conditions are checked on a PR
whose Skeptic question exists. In `define`, `specloop`, `specnew` and
`loop` there is no `ready` call, so the arm checks the record itself.

These seven call sites are the **PR points** and v1.1.0 changes none of
them: not their position, not their arms, not their stop, not their
message. Ask mode's call sites are a separate table in §5.13, run at a
different time, on a different subject, and an ask verdict never
satisfies a PR-point verdict or the other way round (FR-038,
OD-GSP-SKEPTIC-001-023). What the PR point gains is one printed line:
where the lineage has an ask record, the comment names it as
`prior ask verdict: <V> (<ask-id>)`, so the owner reads one lineage
rather than two unrelated questions (FR-037).

A blocked lane exits 7 and prints, in this order: the verdict, the
points, the two outcomes, and the exact command
(`gsp decide <pr> --skeptic proceed|slimmer`). It does **not** retract
the READY acknowledgement: review did reach READY, the push-back is a
separate fact, and clearing the ack would make the next invocation pay
for a re-review of a tree that already passed.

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

**They cannot be satisfied by the same act, and that is deliberate.**
`agreed` is a property of the merged document; the Skeptic answer is a
property of the pull request that produced it. A document can be
perfectly agreed and carry an unanswered `SLIMMER` on the PR that wrote
it — that is precisely the case the owner's `-001` wants caught. The
converse also happens: a `PROCEED` verdict says nothing about whether
`ADOPT` was accepted.

**One place where an owner's act satisfies both.** If the owner answers
*go slimmer* and the slimmer scope is recorded as an accepted decision
record on the document, that record is also an input to guard 2's
status-plus-records join (ENS-GSP-FREEZE-001 §5.4). This unit does not
require that — the Skeptic answer is recorded on the PR, not in the
corpus — and it does not forbid it. Where both happen, both stops pass
for their own reasons.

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

ENS-GSP-INDEP-001 FR-008's list is **closed** and now names `skeptic`;
its FR-020 table carries the `GSP_SKEPTIC_FALLBACK_` row too. The
reconciliation was **ordered, not argued**, in the shape
ENS-GSP-SPECQ-001 FR-019 already established for `spec-paraphrase`:
FR-031's follow-up specification PR amended that document's FR-008
list and FR-020 table, with its own change file and version bump,
merging as ENS-GSP-INDEP-001 v1.0.8 (#190, 2026-11-25). FR-023 states
what this means for `gsp skeptic` at the implementing PR's own time.

**Its own pins.** `GSP_SKEPTIC_PROVIDER` and `GSP_SKEPTIC_MODEL` are the
steady-state override, read by `role_override SKEPTIC` exactly as
`SPEC_VERIFY_OVERRIDE` is built (`bin/gsp:52`).
`GSP_SKEPTIC_FALLBACK_PROVIDER` and `GSP_SKEPTIC_FALLBACK_MODEL` are the
one named fallback rung FR-020 gives a checking role: appended last,
both halves or nothing, not cut by `GSP_NO_FALLBACK`, and partitioned
by FR-009 like any other rung.

**No balanced-pair seat** (OD-GSP-SKEPTIC-001-011). `reviewer_pair`
(`bin/gsp:576-582`) names `pr-review`, `spec-review` and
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
(`bin/gsp:1325-1328`).

**Ask mode takes the same three rows and one smaller cap.** It is the
same role and the same recipe, so `timeout_for skeptic` and
`context_limit_for skeptic` are its values too; its turn cap is **12**,
not 25, because its subject is a brief and a map rather than a
repository, and it is passed by the arm with
`GSP_MAX_TURNS_SKEPTIC_ASK` as its override. No fourth table arm, no
new role name and no second pin pair (FR-039,
OD-GSP-SKEPTIC-001-025).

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
no round, which is `ready)`'s own shape (`bin/gsp:7842`). Five incident
kinds are added, each a countable fact §9 reads:
`skeptic-verdict`, `skeptic-stop`, `skeptic-unavailable`,
`skeptic-points-dropped` and `skeptic-skipped`.

### 5.12 What the Skeptic never does

- **It never grades.** No severity, no `findings[]`, no BLOCKER, no
  MAJOR. ENS-GSP-SPECQ-001 FR-012's boundary — never a finding, never
  graded — holds here word for word.
- **It never blocks a round.** It is not a round, is not counted by
  `next_round` or `posted_round`, consumes no round of
  ENS-WORKFLOW-001 §2.3's budget, and touches neither the case file nor
  ENS-GSP-CONT-001 FR-010's round cap.
- **It never loops.** One run per head, at most one question per head,
  and a per-PR run cap of 3 (FR-019). There is no Skeptic round 2 on
  the same head and no re-raise of a point the owner answered.
- **It never edits.** It runs in a detached clone with the push URL set
  to `DISABLED-BY-GSP`. It writes one comment, one record and incident
  rows, and nothing else.
- **It never merges, and it never gates a merge.** H-05, M-01. The
  three stops refuse `gsp ready`, `gsp build` and `gsp build-pr`.
- **It never passes silently.** Every path that cannot produce a
  verdict — a spent ladder, an invalid envelope, a `gh` failure, the
  run cap — leaves the PR **not** ready and writes an incident row
  (FR-021). In ask mode the same failure leaves the lane **not**
  drafting, with the same row (FR-039).
- **It never reviews code in ask mode.** No line, no test, no wording,
  no diff — there is no diff yet. The five areas of §5.13 are the whole
  depth, and a point outside them is dropped by code (FR-035).
- **It never writes the owner's brief for them.** A `SLIMMER` names an
  alternative; the revised brief is the owner's to write, and it is a
  new ask because the ask id is a digest of it (FR-033).

### 5.13 Ask mode: the Skeptic before any drafting

Added in v1.1.0 on the owner's request of 2026-11-25: "Update the
adversarial brainstorm step that runs before define so it acts as a
skeptic reviewing the owner's ask, and make it a mandatory first step
before any implementation starts."

**Where the Skeptic runs, in order.**

| Point | When | Subject | Mode |
|---|---|---|---|
| ask | first, before any drafting | the owner's request | `ask` |
| spec PR | at READY, before hand-off | the document's PR head | `spec` |
| impl PR | at READY, before hand-off | the code PR's head | `code` |

The stops differ as the subjects do: an unanswered ask holds the arm
**before it drafts** (FR-036), and an unanswered PR verdict holds a PR
from being reported ready (§5.7).

Ask mode is the earliest and the cheapest of the three: at most one
model call per ask, against a brief and a map rather than a tree. It
**replaces neither** of the PR points, which are unchanged (§5.9,
FR-038).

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
(FR-035). Anything outside the five is out of scope for this mode, not
a weaker point in it.

**The command.** `gsp skeptic --ask <brief>`, where `<brief>` is the
owner's brief text or `@<file>` in the shape `gsp define` already
accepts. The **ask id** is a digest of the target repository and the
brief text, twelve hex characters, printed by the arm as its first
line; it is the key everything about the ask is filed under
(OD-GSP-SKEPTIC-001-022). A revised brief is a different digest and so
a different ask, which is why nothing re-asks and nothing re-raises.

**Where it runs** (OD-GSP-SKEPTIC-001-019). First in the arm, before
any `goose_run` that drafts or researches:

| Arm | Ask mode | Why |
|---|---|---|
| `define` | always, first | starts new work from an owner brief |
| `specnew` | always, first | starts new work from an owner brief |
| `specpr` | always, first | an amendment is new work too |
| `feature` | always, first | starts new work from an owner brief |
| `impl` | only with a brief and no governing spec | otherwise asked upstream |
| `build` | only with no ask record for the lineage | pre-landing work |
| `build-pr` | the same, via its `exec` into `build` | the same |
| `specloop` | never | continues an existing document's review |
| `loop` | never | continues an existing implementation's review |
| `fix` | never | acts on findings that already exist |
| `review` | never | reads a PR; starts nothing |
| `specreview` | never | reads a PR; starts nothing |
| `ready` | never | checks a PR that has been reviewed |

The six non-brief arms are listed to make the absence a decision rather
than an omission: each of them continues work an ask already licensed,
and asking again mid-loop would spend a call to re-litigate a question
the owner answered.

**The two conditional arms, precisely.** `impl` is a call site only
where it is given a brief and `governing_specs()` on its argument
resolves nothing — a brief with a governing specification has been
through `define` or `specpr`, which asked. `build` and `build-pr` run
ask mode only where **no** ask record names the lineage, which is the
pre-landing case and empties as asks accumulate; there the brief
argument is the specification's own `## 1. Executive decision` section,
named in the record as `brief_source: spec` so a stand-in is never
mistaken for the owner's words. The **lineage** is the `$GSP_MAIN`-
relative path of the specification the ask produced, written into the
ask record when the lane resolves it, and it is the only key
`build`/`build-pr` can look an ask up by: they are never handed the
brief the ask was made from.

**What it reads** (OD-GSP-SKEPTIC-001-020):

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

**The verdict, and the two ways out** (OD-GSP-SKEPTIC-001-021). The
vocabulary is §5.5's, unchanged: `PROCEED`, `SLIMMER`, `RECONSIDER`, at
most three points, each naming one of the five areas and a concrete
alternative.

- **`PROCEED`** — the lane continues, with no owner action. The record
  is written `answered: implicit` and says the answer was implicit,
  exactly as §5.7 does for a `PROCEED` at a PR head.
- **`SLIMMER`** or **`RECONSIDER`** — the lane **stops before any
  drafting**, at **exit 7**, and prints the verdict, its points, and
  the two ways out:
  1. re-run with a revised brief — a new ask, because the id is a
     digest of the brief;
  2. record `gsp decide --ask <ask-id> --skeptic proceed` and continue
     as asked.

No third way out exists, and neither way is available to an agent:
`gsp decide --skeptic` is the owner's in both its forms (§5.7), no
recipe names it, and `tests/skeptic` asserts that (FR-036).

**What the stop costs when it fires.** Nothing drafted, nothing pushed,
no PR opened, no round spent. That is the whole value of moving the
question earlier: the v1.0.0 stop fires after a document exists and
three rounds have argued it; this one fires while the cheapest change
is still free.

**The record, and what the PR later shows**
(OD-GSP-SKEPTIC-001-022). One file per ask,
`$GSP_CACHE/skeptic/ask-<askid12>.json`, in §5.6's format with
`mode: ask`, holding the filtered envelope, the verdict, the five-area
drops with reasons, `brief_digest`, `brief_source`, `lineage` and a
`decision` object absent until the owner writes one. When the lane that
ran the ask later opens its PR, four hand-offs follow — three of them
this unit's — each with a named producer and a named consumer (FR-037):

| Hand-off | Produced by | Consumed by |
|---|---|---|
| the ask block in the PR body | the arm that opens the PR | the owner |
| `ask_id` in the per-head record | `gsp skeptic <pr>` | `gsp-skeptic record` |
| the `prior ask verdict` line | `gsp skeptic <pr>` | the owner |
| `Skeptic-Ask:` in the receipt | FR-031's third follow-up | `gsp receipts` |

The fourth row is the one this unit does not write: the receipt's own
fields are ENS-GSP-PROV-001's (§0.3), so until that follow-up merges
the ask id is reachable from a receipt only by reading the PR body it
names, and FR-037 says so rather than claiming a link that is not
there.

**The off seam, the quota gate and the budget**
(OD-GSP-SKEPTIC-001-025). `GSP_SKEPTIC=off` disables ask mode exactly
as it disables the PR points, and each skip writes one
`skeptic-skipped` incident row through the same `skeptic_skip_row`
(`bin/gsp:3488`), naming the arm and the ask id in place of a PR.
`quota_lane_gate skeptic` runs before the map is read. The role,
its pins (`GSP_SKEPTIC_PROVIDER`/`_MODEL`), its fallback rung and its
incident kinds are the ones §5.11 and FR-027 already define — **no new
role** — and the only budget difference is the smaller turn cap of 12
(§5.11, FR-039).

**The order inside the arm**, cheapest refusal first, the shape §5.1
fixes for the PR point:

1. `subcmd_help`, then the brief argument — an empty brief is a
   refusal, not an ask;
2. the ask id;
3. the `GSP_SKEPTIC=off` seam — free, a skip and not a refusal;
4. the ask record — free: an answered record exits 0 with no model
   call, an unanswered `SLIMMER` or `RECONSIDER` exits 7 with none
   either;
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
argument `bin/gsp:7409-7411` already makes for `spec-verify` reporting
drift rather than repairing it. *Go slimmer* routes to `gsp specpr` or
`gsp fix`, roles that already exist for writing.

**Let an unavailable Skeptic pass the PR through.**
*Rejected by owner* — the problem statement: "An escape for an
unavailable Skeptic (all rungs spent/failed) must fail visibly, not
silently pass." FR-021 makes it a stop with an incident row, openable
only by an explicit recorded owner decision.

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

**Keep the EGM brainstorm as the step before `define`, and require it
rather than building ask mode.**
*Rejected by owner* — the 2026-11-25 request asks for a skeptic step
that `gsp` runs and that no entry point can skip. EGM's brainstorm is a
Claude Code plugin an operator installs, runs interactively and may
forget (ENS-GSP-SKILL-001 §0.7); an unattended `gsp define` at 02:00
cannot run it at all, and a mandatory step a lane cannot execute is not
a gate. It stays available as an optional companion, which is the only
part of it this corpus can keep honestly
(OD-GSP-SKEPTIC-001-024).

**Run ask mode in every arm, including `specloop`, `loop` and `fix`.**
*Rejected by drafter (proposed)* — OD-GSP-SKEPTIC-001-019. Those arms
continue work an ask already licensed, so a second ask would re-ask a
question the owner answered, spend a call per round, and make the
answer depend on which arm the operator happened to type. The arms that
*start* work from a brief are the ones a brief can be challenged in,
and they are the six in §5.13's table.

**Give ask mode the repository, not a map.**
*Rejected by drafter (proposed)* — OD-GSP-SKEPTIC-001-020. The five
areas the owner fixed are all answerable from a tree, a list of
specification titles and a set of headings; a full tree read buys
depth the owner excluded in the same sentence, and it buys it at the
context and wall-clock cost of a review, on a step that now runs
before every piece of new work. The honest version of "read more" is
"review deeper", which is out of scope (§4).

**Let ask mode read the review history of the work it is asked about.**
*Rejected by drafter (proposed)* — OD-GSP-SKEPTIC-001-020. §2.3's
argument applies a fortiori: a model shown the rounds that argued a
previous version of this work into existence has been argued into the
new one before it reads the brief. Fresh context is the property the
whole unit exists to create (§5.3).

**Advisory ask mode: print the push-back and draft anyway.**
*Rejected by owner* — the 2026-11-25 request makes it "a mandatory
first step before any implementation starts", and
`OD-GSP-SKEPTIC-001-001` already settled that a Skeptic verdict waits
for the owner. An advisory line printed a second before a drafting call
is a line nobody reads, and the document it did not stop is the
expensive artefact (OD-GSP-SKEPTIC-001-021).

**A new `ask` role with its own recipe, pins and budget arms.**
*Rejected by drafter (proposed)* — OD-GSP-SKEPTIC-001-025. It is the
same job, the same vocabulary, the same evidence discipline and the
same owner route; what differs is one closed question set and one turn
cap, which is exactly the difference `mode` already carries for `spec`
and `code` (OD-GSP-SKEPTIC-001-006). A second role would double five
tables, the quota gate, the calibration cohort and the independence
listing for no capability.

**Key the ask record by branch, by specification path, or by date
instead of a digest of the brief.**
*Rejected by drafter (proposed)* — OD-GSP-SKEPTIC-001-022. At ask time
there is no branch, no PR and often no document path: the brief is the
only thing that exists, so it is the only thing the key can be made
of. A digest also gets the re-ask rule for free — a revised brief is a
new id, and an unrevised one is the same id — where a date-keyed record
would re-ask an unchanged brief and a path-keyed one would answer for a
document nobody has written yet.

**Record the ask verdict on the PR only, once a PR exists.**
*Rejected by drafter (proposed)* — OD-GSP-SKEPTIC-001-022. The whole
point of the stop is that it fires when no PR exists; a record that
waits for one cannot block the drafting call that would create it. The
record is written first and carried into the PR body afterwards, which
is the same order §5.6 uses for the comment and for the same reason.

**Let an ask verdict satisfy the PR points, or the reverse.**
*Rejected by drafter (proposed)* — OD-GSP-SKEPTIC-001-023. They ask
different questions about different artefacts: "should this be built"
against a brief, and "is this the right change" against a diff. A
`PROCEED` on a brief says nothing about the document that brief
produced — which is precisely the case §5.8's per-head rule exists to
catch one level down.

**Assert ask mode in prose and leave the five areas to the prompt.**
*Rejected by drafter (proposed)* — OD-GSP-SKEPTIC-001-026. §3.2's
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
*And:* FR-031's INDEP amendment has merged as a document —
ENS-GSP-INDEP-001 v1.0.8, #190, 2026-11-25; FR-023 states what this
means for `gsp skeptic` at the implementing PR's own time.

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

**Round churn: *go slimmer*, a new push, another `SLIMMER`, and
again.**
*Noticed by:* the operator, at the run cap's message.
*Mitigation:* the per-PR run cap of 3 (FR-019,
OD-GSP-SKEPTIC-001-008). Reaching it stops further model calls and
does **not** unblock the PR: the last verdict and its decision still
govern, so the cap ends the exchange without ending the gate.

**A PR evades the Skeptic by reaching READY four times.**
*Noticed by:* the `skeptic-run-cap` incident row, and §9's count of
PRs that hit the cap.
*Accepted:* the cap is the lesser of two failures. Without it the
exchange is unbounded; with it, a determined evader gets a PR whose
last verdict is whatever run 3 said — and if that was an unanswered
`SLIMMER`, the PR is still blocked. The only evasion the cap actually
grants is three `PROCEED`-then-change cycles, which the owner's merge
still sees.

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
drafted; and §9's ask counts, which separate asks that stopped a lane
from asks that passed.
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
verdict is corrected down to `PROCEED` by code (§5.5, FR-035), which
needs no owner action at all (§5.13).
*Accepted:* the owner's 2026-11-25 request makes the step mandatory in
terms. §9 counts the latency's frequency so the decision can be
revisited with numbers rather than impressions, and
`OD-GSP-SKEPTIC-001-019` names the one-line reversal — dropping an arm
from §5.13's table — if it is.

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
three permitted values are `spec`, `code` and `ask` (v1.1.0: `ask` is
the third, FR-033). There is no second Skeptic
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
that form (§5.2, FR-033).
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
plus a required `area` on every point (FR-033) — and `verdict` is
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
drop reason, because ask mode read no file (FR-035).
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
`prior ask verdict: <V> (<ask-id>)` (FR-037). In `ask` mode the arm
posts **nothing**: there is no PR, so the rendered verdict is printed
and the record is the artefact (§5.13, FR-037).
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
where the PR's lineage has an ask record (FR-037). It also
increments `$GSP_CACHE/skeptic/pr<N>.runs`. Neither file is read by any
review recipe, and `gsp clean <pr>` removes both. The ask record of
FR-037 is the same format under a different key and is removed by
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

### 8.3 Authority, the owner's decision and the three stops

| ID | Requirement |
|---|---|
| **FR-014** | `PROCEED` needs no owner action; the other two block. |
| **FR-015** | `gsp decide <pr> --skeptic proceed\|slimmer` records it. |
| **FR-016** | `gsp decide <pr>` lists the Skeptic question. |
| **FR-017** | `gsp ready` refuses an unanswered verdict at exit 7. |
| **FR-018** | `build` and `build-pr` refuse one, after guard 2. |
| **FR-019** | One question per head, no re-raise, a per-PR run cap. |
| **FR-020** | What a head move re-runs, and when a decision stands. |
| **FR-021** | An unavailable Skeptic fails visibly, never passes. |

**FR-014.** `libexec/gsp-skeptic record answered <pr> <head>` exits 0
when the head's record carries a `PROCEED` verdict, **or** an explicit
`decision.outcome` of `proceed` or `slimmer`; otherwise non-zero. The
same function answers an ask: `record answered --ask <ask-id>` applies
the identical rule to the ask record, so there is one definition of
"answered" and not two (FR-036). A
`PROCEED` record is written `answered: implicit` and its comment's
`Default taken:` line says the owner's merge is the decision
(OD-GSP-SKEPTIC-001-007). Reversing that record is one change to this
function: `PROCEED` stops being sufficient.
*Acceptance:* `tests/skeptic` asserts the four cases — `PROCEED` with no
decision (answered), `SLIMMER` with no decision (not answered),
`SLIMMER` with `proceed` (answered), `SLIMMER` with `slimmer`
(answered) — and that the single-function reversal reds exactly one
case.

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
argument, and no file under `recipes/` names `--skeptic`. The ask form,
`gsp decide --ask <ask-id> --skeptic proceed|slimmer`, is the same pair
with an ask id in place of the PR argument: it refuses when no ask
record carries that id, writes `decision` into the ask record, posts
**no** comment (there is no PR), and on `slimmer` prints the route —
re-run the arm with a revised brief (FR-036).
*Acceptance:* `tests/skeptic` asserts the refusal when no record
exists; the single comment and its marker; the record's `decision`
object; the printed route per mode; that the flags do not combine; that
`--ask` and a PR argument are mutually exclusive; and
`grep -rlE -- '--skeptic|--ask' recipes/` finds nothing.

**FR-016.** Bare `gsp decide <pr>` gains one section,
`-- Skeptic verdict (blocking until answered) --`, printing the
verdict, the head, the mode, the surviving points and
`answered: yes|no`, and — where the PR's lineage has one — the ask
verdict beneath it as `prior ask verdict` with its ask id and
`answered` value (FR-037). `libexec/gsp-decide` gains **one source**: issue
comments carrying the `gsp:skeptic` marker, yielding the block under a
stable id `SK-<head12>` with no round number, listed beside the
existing owner findings and never merged into them. The existing three
sources and their round mapping are unchanged, and a Skeptic comment
never acquires a round.
*Acceptance:* `tests/skeptic` asserts `gsp decide <pr>` prints the
section with the right `answered` value in all four FR-014 cases; and
`tests/continuity`'s and `tests/amendment`'s existing `gsp decide` cases
pass unchanged, proving the three original sources did not move.

**FR-017.** `gsp ready <pr>` refuses with **exit 7** when the PR's
current head has no Skeptic record, or has one `record answered` calls
unanswered. The check runs after `review_publication_ready` and
`stale_review_guard` and **before** `goose_run ready`, so a refused PR
costs no model call. The message names the verdict, the two outcomes
and the exact `gsp decide <pr> --skeptic …` command.
*Acceptance:* `tests/skeptic` asserts exit 7 and no `goose_run` call for
a PR with no record and for one with an unanswered `SLIMMER`; and exit 0
with the model call made for a `PROCEED` record and for an answered
`SLIMMER`.

**FR-018.** `gsp build-pr <spec-pr>` refuses with exit 7 when that PR's
merge head has no answered Skeptic record, before the `exec` into
`build` and before any clone. `gsp build <spec>` resolves the
specification's own PR with one new function, `resolve_source_spec_pr`,
in three steps — `$GSP_SOURCE_SPEC_PR`, then the receipts ledger, then
the `Merge pull request #<n>` subject of the merge commit that last
touched the document on the base — and refuses with exit 7 on an
unanswered record; when all three steps fail it emits one loud note and
one `skeptic-unresolved-spec-pr` incident row and continues
(OD-GSP-SKEPTIC-001-015). `resolve_source_spec_pr` is the one
implementation of those three steps; §5.3/FR-005's code-mode resolution
calls the same function rather than a second copy. Both checks run
**after** ENS-GSP-FREEZE-001's guard 2 where that guard is present, per
§5.10's order, and before any model call either way.
*Acceptance:* `tests/skeptic` asserts exit 7 for `build-pr` on an
unanswered fixture with no clone created; the three resolution steps for
`build`, one fixture each; the note-and-continue path with its incident
row; that in a tree carrying guard 2 the agreed refusal is the one
reported when both conditions fail; and that
`grep -c 'resolve_source_spec_pr()' bin/gsp` is 1.

**FR-019.** The Skeptic produces exactly one owner question per PR head
and never re-raises one for a head it has judged: a run finding a
record for the current head makes no model call. Per PR it runs at most
`GSP_SKEPTIC_MAX_RUNS` times (default 3, OD-GSP-SKEPTIC-001-008);
reaching the cap writes one `skeptic-run-cap` incident row, makes no
further model call, and leaves the last verdict and its decision
governing — so the cap ends the exchange and never unblocks the PR. The
Skeptic writes no `findings[]` entry, no severity, no round file, and
never calls `case_build`, `next_round` or `ready_ack_write`.
*Acceptance:* `tests/skeptic` asserts the run counter increments once
per new head; that run 4 makes no `goose_run` call, writes the incident
row, and leaves `gsp ready` refusing when run 3's verdict was an
unanswered `SLIMMER`; and that the strings `case_build`, `next_round`
and `ready_ack_write` do not appear inside the `skeptic)` arm.

**FR-020.** On a head move, `libexec/gsp-skeptic` compares the new
head's `git diff <merge-base>..<head>` digest with the judged head's:

- **equal** — the record is copied forward with
  `carried_from: <old head12>`, the earlier decision included; no
  comment, no model call, and the earlier decision **stands**;
- **different** — the next run produces a new question for the new
  head, carrying `prior_decision: <outcome> at <old head12>` into the
  record and the comment; the earlier decision does **not** stand
  (OD-GSP-SKEPTIC-001-014).

A head move with no READY verdict triggers nothing: the lane runs only
at a READY head (FR-022).
*Acceptance:* `tests/skeptic` asserts a rebase onto an unchanged base
carries the record and the decision forward with no `goose_run` call;
that a content change produces a new question carrying
`prior_decision`; and that a mid-loop fix push with no READY verdict
produces no record at all.

**FR-021.** Every path that cannot produce a verdict leaves the PR
**not** ready and writes one incident row: all rungs spent or failed,
an envelope that cannot be extracted or validated, a `gh` call that
fails, or a clone that cannot be synced. The arm exits non-zero
(`die5`, a counted failure) and the per-head record, if written at all,
carries `verdict: unavailable`, which `record answered` treats as
unanswered. The only escape is an explicit recorded owner decision
(FR-015), which is visible on the PR.
*Acceptance:* `tests/skeptic` asserts, for each of the four failure
injections, a non-zero exit, the incident row, and that `gsp ready`
then refuses at exit 7; and that `gsp decide <pr> --skeptic proceed`
clears it and `gsp ready` then passes.

### 8.4 Where the lane runs automatically

| ID | Requirement |
|---|---|
| **FR-022** | Seven arms run the Skeptic at their READY branch. |

FR-022 is the **PR points** and v1.1.0 changes no word of it. Ask
mode's call sites are FR-034's, and the two sets are read together in
§5.13's first table.

**FR-022.** Each of `define`, `specloop`, `specnew`, `build`,
`build-pr` (through its `exec` into `build`), `loop` and `feature`
invokes `"$0" skeptic "$pr"` at the READY branch §2.5's table names —
after the READY acknowledgement, before the block that hands the PR to
the owner, and in the three `build`-shaped arms before `"$0" ready`
(OD-GSP-SKEPTIC-001-018). When the resulting record is unanswered the
arm stops with exit 7, printing the verdict, the points, the two
outcomes and the `gsp decide` command; it does **not** clear the READY
acknowledgement. When the record is answered the arm prints its normal
hand-off block unchanged.
*Acceptance:* `tests/skeptic` drives all seven arms over the fixture
repository with `goose` shimmed to emit a fixture envelope, and asserts
for each: exactly one Skeptic invocation; exit 7 and the printed command
on an unanswered `SLIMMER`; the unchanged hand-off text on `PROCEED`;
and that `ready_ack_sha <pr>` is unchanged by the refusal. An eighth
case asserts `specpr` and `impl` invoke the Skeptic at **no PR point**
— `gsp skeptic <pr>` is called from neither arm — which is a different
assertion from FR-034's, where both are ask-mode call sites.

### 8.5 Independence, quota, budgets and telemetry

| ID | Requirement |
|---|---|
| **FR-023** | The checking-role conditional, stated not assumed. |
| **FR-024** | `GSP_SKEPTIC_*` pins and the named fallback rung. |
| **FR-025** | Named arms in the three budget tables, not the catch-all. |
| **FR-026** | `quota_lane_gate skeptic` before the clone. |
| **FR-027** | The correlation record and the five incident kinds. |

**FR-023.** Once ENS-GSP-INDEP-001's FR-008 list names `skeptic`, the
Skeptic is a checking role and FR-009's family partition applies to it:
a rung identical to the author's model is dropped and the run refused,
and a same-family rung runs only when nothing independent is left.
Until FR-031's amendment merges, `gsp skeptic` runs on its recipe pin
and its `GSP_SKEPTIC_*` pins with **no** filter and no ledger or
registry lookup, exactly as ENS-GSP-INDEP-001 FR-008 requires of any
recipe outside its list. The conditional is stated here; the filter's
own behaviour is that document's to test and is never re-tested here
(the shape ENS-GSP-SPECQ-001 FR-019 set).
*Acceptance:* `tests/skeptic` asserts the conditional and never the
filter: that `gsp skeptic` completes on its recipe pin, with no author
ledger and no registry read, in a tree whose `bin/gsp` does not name
`skeptic` in `INDEP_CHECKING_ROLES`. The implementing PR's body states
which case applied and links the amendment when one was owed.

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
tables, because ask mode is not a fourth role (FR-039,
OD-GSP-SKEPTIC-001-025).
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
with no new code. Five incident kinds are added and no others:
`skeptic-verdict` (one per posted verdict, with the verdict value),
`skeptic-stop` (one per exit-7 refusal, naming the arm),
`skeptic-unavailable` (FR-021), `skeptic-points-dropped` (FR-008's
rewrite) and `skeptic-skipped` (FR-032). `skeptic-run-cap` and
`skeptic-unresolved-spec-pr` are detail values of `skeptic-stop` and
`skeptic-skipped` respectively, not kinds of their own. Ask mode adds
**no sixth kind**: at ask time there is no PR and no round, so the arm
calls `corr_pr_round "$CORR_UNKNOWN" "$CORR_UNKNOWN"` and every row it
writes carries the ask id in its detail field, where a PR-point row
carries `pr#<N>` (FR-039).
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
| **FR-031** | Three ordered follow-up amendment specification PRs. |
| **FR-032** | `GSP_SKEPTIC=on\|off`, and every skip leaves a row. |

**FR-028.** The lane is discoverable on five surfaces, one row each, and
no surface gains anything else. Ask mode adds **one line to each of the
same five** and no sixth surface: the usage row names the `--ask`
form, the `gsp help` command row names it as the mandatory first step,
the environment block names `GSP_MAX_TURNS_SKEPTIC_ASK`, the
`README.md` section names the five areas and the two ways out, and the
operator skill's pointer table points "whether the owner has answered
the ask" at `gsp decide --ask <ask-id>` (FR-040).

1. **`SUBCMD_USAGE[skeptic]`** in `bin/gsp` (FR-001).
2. **`gsp help`'s command table** — one row beside `gsp ready`'s,
   naming the PR argument, that it is a cloud read-only call, and that
   it posts one comment.
3. **`gsp help`'s environment block** — `GSP_SKEPTIC`,
   `GSP_SKEPTIC_MAX_RUNS`, `GSP_SKEPTIC_PROVIDER`/`_MODEL`, and the two
   `GSP_SKEPTIC_FALLBACK_*` names in the FR-020 list beside
   `GSP_PARAPHRASE_FALLBACK_*` (`bin/gsp:8607-8608`), plus one line
   naming exit 7.
4. **`README.md`** — one row in the `## Commands` block beside
   `gsp paraphrase`'s (`README.md:531`) and one short section stating
   the verdict vocabulary and the two outcomes.
5. **The operator skill** — one row in
   `skills/gsp-operator/references/pointers.md`'s "Read it from" table
   (`:10-17`) pointing "whether the owner has answered the Skeptic" at
   `gsp decide <pr>`. It carries no flag, default or value of its own
   (ENS-GSP-SKILL-001 FR-003).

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
and an exit-7 stop in the second, which is what proves the lane carries
no per-repository code (OD-GSP-SKEPTIC-001-005).
v1.1.0 adds the ask cases to this same suite and no second suite
(FR-040).
*Acceptance:* `bash tests/run` is green with the new suite; the
non-`goose-config` fixture's run posts a verdict and stops a PR; and no
case reaches the network or a model.

**FR-031.** Three amendments are owed to other documents, and each is a
**follow-up specification PR**, never an edit in this PR and never an
edit in the implementing PR — ENS-GSP-FREEZE-001 guard 1 refuses an
implementation PR that writes under `specs/`, and no target falls
in its three allowed areas (OD-GSP-SKEPTIC-001-016):

1. **ENS-GSP-INDEP-001** — add `skeptic` to FR-008's closed
   checking-role list and a `skeptic → GSP_SKEPTIC_FALLBACK_` row to
   FR-020's table, with that document's change file and version bump.
   This one is **ordered before** the Skeptic's implementing PR, and
   has merged as a document — ENS-GSP-INDEP-001 v1.0.8, #190,
   2026-11-25; FR-023 states what this means for `gsp skeptic` at the
   implementing PR's own time.
2. **ENS-GSP-SPECQ-001** — amend FR-012 so the existence question is no
   longer `spec-review`'s to raise even as an OWNER entry, naming this
   document as where it lives. Checks a to f are otherwise untouched,
   and the boundary "never a finding, never graded" is kept word for
   word. This one was **not** a precondition, and has merged —
   ENS-GSP-SPECQ-001 v1.0.4, #189, 2026-11-25; the one thing it left
   for the implementing PR is dropping the now-retired routing
   sentences from `recipes/spec-review.yaml` check f (§2.2).
3. **ENS-GSP-PROV-001** (v1.1.0, ask mode) — amend FR-003 to append a
   third literal line, `Skeptic-Ask: <ask-id>`, and FR-005's body grep
   to carry it into the receipt, with that document's change file and
   version bump. This one is **not** a precondition either: until it
   merges, the ask id is carried in the PR body's own ask block and is
   reachable from a receipt only by reading that PR, which FR-037
   states as the interval behaviour rather than claiming a receipt
   field that does not exist.

One amendment is **not** a follow-up, and is in this PR:
**ENS-GSP-SKILL-001** §0.7 and §4.14 FR-022 (FR-034). This amendment is
what makes two of that document's sentences false — "no lane calls it"
and the brainstorm as *the* upstream step — so the reconciliation rides
with the fact that falsified them (§0.3, §4,
OD-GSP-SKEPTIC-001-024).

A further follow-up is **noted, not owed**: process wording in
`agabuza/ensans-storefront` naming the Skeptic step, ask mode included.
That is a specification PR in that repository and MUST NOT be attempted
from here (H-06).
*Acceptance:* the implementing PR's body names all three amendments,
states which had merged, and links them. `tests/skeptic` asserts that
this repository's `specs/features/reviewer-independence/`,
`specs/features/spec-quality/` and
`specs/features/provenance-cache-janitor/` are byte-identical to their
base-branch state in the Skeptic's own implementing PR.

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
(FR-039). There is no ask-only seam and no per-brief exemption.
*Acceptance:* `tests/skeptic` asserts the three value classes, the
warn-once on a typo, one incident row per skipped command, that an
`off` ask writes its row and lets the arm draft with no ask record, and
that
`GSP_SKEPTIC=off` is what lets `tests/run`'s other suites drive
`gsp define`, `gsp build` and `gsp build-pr` without a model call.

### 8.7 Ask mode

| ID | Requirement |
|---|---|
| **FR-033** | `gsp skeptic --ask <brief>`: one bounded run per ask id. |
| **FR-034** | The six ask call sites, the six that never run it. |
| **FR-035** | Exactly five areas, enforced in code, and no deeper. |
| **FR-036** | The stop before drafting, and the two ways out. |
| **FR-037** | The ask record, and its carry into the PR body. |
| **FR-038** | Three points in a fixed order; none replaces another. |
| **FR-039** | The off seam, the quota gate, the role and the cap. |
| **FR-040** | `tests/skeptic`'s ask cases and the five surfaces. |

**FR-033.** `gsp skeptic --ask <brief>` is the ask-mode invocation of
the one `skeptic)` arm, where `<brief>` is the owner's brief text or
`@<file>`. It resolves `mode=ask` from the invocation form and never
from a file list (FR-003), computes the **ask id** as a
twelve-character digest of the target repository and the brief text,
prints that id as its first line, makes **at most one** `goose_run`
call, posts **no** comment, and writes **one** record (FR-037). An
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

**FR-034.** Ask mode runs as the **first** step — before any
`goose_run` that drafts or researches, and before any `git` write — in
each of: `define`, `specnew`, `specpr`, `feature`; `impl` when it is
handed a brief and `governing_specs()` resolves no specification for
it; and `build`/`build-pr` when no ask record names the lineage, with
the specification's own `## 1. Executive decision` section as the brief
and `brief_source: spec` in the record. It MUST NOT run in `specloop`,
`loop`, `fix`, `review`, `specreview` or `ready`
(OD-GSP-SKEPTIC-001-019). In the same PR, ENS-GSP-SKILL-001 §0.7 and
§4.14 are reworded so that document no longer calls the EGM brainstorm
*the* upstream step or states that no lane calls it: it is an
**optional interactive companion** before the brief is written, the
mandatory upstream step is ask mode, and FR-022's brief hygiene — the
brief is never committed, only the owner's sections reach `gsp define`
— is unchanged in substance (OD-GSP-SKEPTIC-001-024).
*Acceptance:* `tests/skeptic` drives all six ask-mode arms over the
fixture repositories with `goose` shimmed to emit a fixture envelope
and asserts, for each, exactly one ask invocation and that it precedes
every other `goose_run` call in the arm's shim log; that each of the
six non-brief arms makes none; that `impl` with a governing
specification makes none and `impl` with a bare brief makes one; that
`build` with an ask record for the lineage makes none and `build`
without one makes exactly one; and `tests/skill` asserts that
`skills/gsp-operator/references/upstream-brainstorm.md` and `SKILL.md`
carry no sentence calling the brainstorm mandatory or the only upstream
step, with FR-022's existing checks passing unchanged.

**FR-035.** The recipe's `ask` block asks the owner's two questions —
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
that a point citing `bin/gsp:1316` is dropped as a line-level citation,
that a point citing `ENS-GSP-INDEP-001 FR-009` is kept, and that an
all-dropped `SLIMMER` is reported as `PROCEED` with its incident row.

**FR-036.** On `PROCEED` the arm exits 0, writes
`answered: implicit`, and the calling arm continues with no owner
action. On `SLIMMER` or `RECONSIDER` with no `decision` in the ask
record, the calling arm **stops before any drafting** with **exit 7**,
having made no `goose_run` call other than the ask itself, and prints
in this order: the verdict, the surviving points with their areas and
alternatives, and the two ways out — re-run with a revised brief, or
`gsp decide --ask <ask-id> --skeptic proceed`. `gsp decide --ask
<ask-id> --skeptic proceed|slimmer` writes `decision` into the ask
record and posts no comment (FR-015); an agent MUST NOT run it in
either form, and no file under `recipes/` names `--skeptic` or `--ask`
(§5.7).
*Acceptance:* `tests/skeptic` asserts, over a `SLIMMER` ask fixture,
that the arm exits 7, that the `goose` shim log holds exactly one call
— the ask — and no drafting call, that no branch, worktree, commit or
PR was created, and that the printed block names both ways out and the
exact command; over a `PROCEED` fixture, that the arm continues to its
drafting call and the record reads `answered: implicit`; that
`gsp decide --ask <id> --skeptic proceed` then lets the `SLIMMER` arm
continue on re-run with no second ask call; and that
`grep -rlE -- '--skeptic|--ask' recipes/` finds nothing.

**FR-037.** The ask record is
`$GSP_CACHE/skeptic/ask-<askid12>.json`, in §5.6's format with
`mode: ask`, holding the filtered envelope, the verdict, the drops with
reasons, `brief_digest`, `brief_source`, `lineage` and a `decision`
object absent until FR-036 writes one. `lineage` is the
`$GSP_MAIN`-relative path of the specification the ask produced,
written when the lane resolves it, and is the key `build`/`build-pr`
look an ask up by (FR-034). When the lane that ran the ask opens its
PR it appends one ask block to the PR body — the verdict, the surviving
points and the owner's answer — **above** the two literal lines
ENS-GSP-PROV-001 FR-003 appends, so that document's last-two-lines
property is preserved. The PR-point record for that PR carries
`ask_id`, the PR-point comment carries
`prior ask verdict: <V> (<ask-id>)` (FR-011), and `gsp decide <pr>`
prints the ask verdict beneath the PR verdict (FR-016). The one thing
this unit does not produce is the receipt's own field: `Skeptic-Ask:
<ask-id>` is owed to ENS-GSP-PROV-001 FR-003/FR-005 and ordered as
FR-031's third follow-up, and until it merges the ask id is reachable
from a receipt only by reading the PR body the receipt names.
*Acceptance:* `tests/skeptic` asserts the record exists and validates
after an ask; that `lineage` is written when the lane resolves the
document and that `build` finds the ask by it; that the PR body opened
by the lane carries the ask block and that `gsp body`'s two lines are
still its last two; that the PR-point record carries `ask_id` and the
PR-point comment the `prior ask verdict` line; that `gsp decide <pr>`
prints both verdicts; and that no file under
`specs/features/provenance-cache-janitor/` is touched by the
implementing PR.

**FR-038.** The Skeptic runs at three points in one fixed order — ask,
then the specification PR at READY, then the implementation PR at READY
(§5.13's first table). No point replaces another and no verdict
satisfies another's record: `record answered` for a PR head reads the
per-head record only, and `record answered --ask` the ask record only.
FR-022's seven PR-point call sites are unchanged by v1.1.0
(OD-GSP-SKEPTIC-001-023).
*Acceptance:* `tests/skeptic` asserts that an answered ask does not
make `gsp ready` pass for a PR with no per-head record, that a
`PROCEED` per-head record does not make an unanswered ask pass, and
that a full fixture lineage — ask, spec PR, implementation PR —
produces three records and three verdicts with one owner question each.

**FR-039.** Ask mode takes **no new role**: `GSP_SKEPTIC=off` disables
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
*Acceptance:* `tests/skeptic` asserts `GSP_SKEPTIC=off` makes an ask
arm draft with no model call and one row; that a loopback quota seam
returning `hard` halts the arm before the map is read; that the three
unavailability injections each leave the arm not drafting with their
row; and that no `rr-skeptic.count` and no new `GSP_*` name beyond
`GSP_MAX_TURNS_SKEPTIC_ASK` is introduced.

**FR-040.** `tests/skeptic` gains the ask cases — at least one per
requirement of §8.7 — in the same suite, offline, with `gh` and `goose`
shimmed, over the same two fixture repositories FR-030 builds, and the
five surfaces of FR-028 each gain their one ask line. Three of the
cases are the ones the owner's requirement rests on and they are named
here so they cannot be dropped: a `SLIMMER` fixture under which the arm
makes **no** `goose` call after the ask; a `PROCEED` fixture under
which the arm continues; and a recipe-content check that the ask
question set names exactly the five areas and nothing deeper
(OD-GSP-SKEPTIC-001-026).
*Acceptance:* `bash tests/run` is green with the ask cases; the
`SLIMMER` fixture's shim log holds exactly one `goose` call; the
`PROCEED` fixture's holds two, the second being the arm's own drafting
call; the recipe-content check names five areas and fails when a sixth
is added or a line-level instruction appears; and `tests/skill`'s drift
guard passes with the reworded §0.7/§4.14 surfaces in place.

## 9. Success metric

Issue #171's "Done when" is three facts, and all three are counted from
artefacts this unit already writes — no new machinery.

**The step runs on every PR.** Over a window, count the PRs `gsp`
drove to READY (one `ready_ack` write each) and the PRs with at least
one `$GSP_CACHE/skeptic/pr<N>-*.json` record. The target is parity. The
gap is `skeptic-skipped` plus `skeptic-unavailable` rows, which name
themselves.

**An unanswered verdict keeps the PR from READY.** Count
`skeptic-stop` rows against `skeptic-verdict` rows whose verdict was
`SLIMMER` or `RECONSIDER`. A stop is a success, not a failure: the
measure is that no such verdict reached a merge without a recorded
decision.

**The decision is recorded and visible.** Count records carrying a
`decision` object against records whose verdict was `SLIMMER` or
`RECONSIDER`. The target is parity, and a shortfall is a PR sitting on
an unanswered question — which is the intended state, not a defect,
until the owner answers.

**Two diagnostic mixes, which are what §7's two model-behaviour risks
are read through.** The verdict mix (`PROCEED`/`SLIMMER`/`RECONSIDER`
per mode) and the answered-outcome mix (`proceed`/`slimmer`). A
verdict mix of 100% `PROCEED` over a window is a role to re-pin; one
with no `PROCEED` at all, answered `proceed` every time, is the same.

**Ask mode adds three counts, from the same artefacts** (v1.1.0).

- **The step runs before every piece of new work.** Count the runs of
  the six arms of FR-034's table and the asks with a record
  (`$GSP_CACHE/skeptic/ask-*.json`). The target is parity; the gap is
  `skeptic-skipped` rows naming an ask id.
- **An unanswered ask stops a lane before it drafts.** Count
  `skeptic-stop` rows whose detail names an ask id against ask records
  whose verdict was `SLIMMER` or `RECONSIDER`. As at a PR head, a stop
  is a success: the measure is that no such verdict was drafted past.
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
6. All seven arms run the Skeptic once at their READY branch; `specpr`
   and `impl` run the **PR point** not at all, while both are ask-mode
   call sites (FR-022, FR-034); a refusal leaves `ready_ack_sha`
   unchanged (FR-022).
7. `gsp ready`, `gsp build` and `gsp build-pr` each refuse an
   unanswered verdict at exit 7 before any model call, and `gsp build`
   notes-and-continues only on a failed three-step PR lookup (FR-017,
   FR-018).
8. `gsp decide <pr>` lists the Skeptic question in all four answered /
   unanswered combinations, and `gsp decide <pr> --skeptic` records the
   outcome, posts it with `by=<login>`, and prints the per-mode route
   (FR-015, FR-016). `tests/continuity` and `tests/amendment` pass
   unchanged, proving `gsp decide`'s three original sources did not
   move.
9. Each of the four unavailability injections exits non-zero, writes
   its incident row, and leaves `gsp ready` refusing; an explicit
   recorded owner decision is the only thing that clears it (FR-021).
10. `bin/gsp` contains exactly one `git clone --no-hardlinks`, one
    `DISABLED-BY-GSP` write and one behind-limit check (FR-007).
11. `timeout_for`, `max_turns_floor` and `context_limit_for` each name
    `skeptic`; none of the three falls through to the catch-all
    (FR-025).
12. All four `GSP_SKEPTIC_*` names appear verbatim in `bin/gsp`, a
    half-set fallback pair is ignored with a note, and
    `rr-skeptic.count` is never created (FR-024).
13. The non-`goose-config` fixture repository — `src/`,
    `package.json`, no `specs/` — gets a code-mode run, a posted
    verdict and an exit-7 stop (FR-030).
14. No file under `specs/features/reviewer-independence/`,
    `specs/features/spec-quality/` or
    `specs/features/provenance-cache-janitor/` is touched by this
    specification PR or by its implementing PR; all three amendments
    are their own specification PRs (FR-031). The one second document
    v1.1.0 edits is ENS-GSP-SKILL-001 (FR-034).
15. No document in `agabuza/ensans-storefront` is touched (H-06).
16. Every hand-written line added is within 80 columns, every recipe
    still parses as YAML, `recipes/skeptic.yaml` carries its own
    `version:`, and no file's mode changes except the new helper's 755
    (H-01, H-03).
17. `sync-goose-config --check` is clean after an install, and
    `tests/install` and `tests/skill` pass (FR-029).
18. This specification PR, and the implementing PR after it, are never
    self-merged (H-05, M-01).
19. Ask mode runs first in each of the six arms of FR-034's table and
    in none of the other six; on a `SLIMMER` fixture the arm makes no
    `goose` call after the ask and creates no branch, commit or PR; on
    a `PROCEED` fixture it continues (FR-034, FR-036, FR-040).
20. The ask question set names exactly the five areas of §5.13 and
    carries the no-deeper sentence; a point outside the five, a
    line-level citation, or a path the map does not list is dropped
    with its reason (FR-035).
21. An ask verdict and a PR-point verdict satisfy only their own
    records, and a full lineage produces three records and three
    verdicts with one owner question each (FR-038).
22. `GSP_SKEPTIC=off` disables ask mode with one `skeptic-skipped`
    row, ask mode adds no role, no sixth incident kind and no new
    `GSP_*` name beyond `GSP_MAX_TURNS_SKEPTIC_ASK` (FR-039).
23. ENS-GSP-SKILL-001 §0.7 and §4.14 no longer call the EGM brainstorm
    the upstream step or say no lane calls it, FR-022's brief hygiene
    is unchanged in substance, and that document is bumped to v1.1.0
    with its change file in this same PR (FR-034).
