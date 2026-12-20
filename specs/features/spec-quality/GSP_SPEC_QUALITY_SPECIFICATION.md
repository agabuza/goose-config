# GSP Spec Quality — One Skeleton, Alternatives, Risks, Necessity

**Specification ID:** ENS-GSP-SPECQ-001
**Status:** `Accepted` — `ENS-GSP-SPECQ-001-ADOPT` is `accepted` (owner,
2026-11-10), so the implementing PR may be built; merging it is the
owner's act alone (constitution H-05, ENS-WORKFLOW-001 §5).
`OD-GSP-SPECQ-001-001`, `-002`, `OD-E06-1` and `-006` are `accepted`;
`-003`, `-004` and `-005` are `proposed` delegated calls at the defaults
§6 is drafted to (§0.4), gating nothing.
**Version:** 1.0.6
**Map:** One shared spec skeleton with Alternatives and Risks sections,
a necessity-and-reuse lens in research and review, and `gsp paraphrase`
— an opt-in, off-PR comprehension read for the owner. Read it before
changing a `spec-*` recipe.
**History:** see specs/changes/, newest v1.0.6
**Date:** 2026-12-18
**Owners:** the repository owner (adoption, the four accepted records
and the three proposed delegated calls of §0.4); no other approver.
**Related specifications:** ENS-GSP-HYG-001 (FR-006, the static
`instructions:` rule that decides where the skeleton is interpolated,
§6.3), ENS-GSP-INSTALL-001 (FR-001 the manifest and its destination
mapping, FR-003/FR-004 the install loop, FR-005 the drift surface,
FR-008 `INSTALL.md` agreement — this unit amends FR-001 and FR-008,
§6.4), ENS-GSP-SKILL-001 (FR-016/FR-017, the third destination family
this unit's fourth one copies, and §0.3, which keeps writer rules out of
the operator skill), ENS-GSP-CORPUS-001 (FR-003 the `**History:**` line,
FR-006, which deleted this corpus's §8 register — FR-012),
ENS-GSP-VERD-001 (FR-001, the review response schema this unit does not
change), ENS-GSP-QUOTA-001 (FR-010, the halt-before-setup ordering
FR-003 follows), ENS-GSP-INDEP-001 (FR-008's closed checking-role list
and FR-009's rung filter — FR-019 uses them when that unit is present
and names the one sentence it disagrees with until then),
ENS-GSP-SKEPTIC-001 (FR-031 item 2, naming this unit's FR-012 as the
one follow-up specpr that moves the existence question to it),
ENS-GSP-METRICS-001 (Family C's rounds-to-READY distribution, §6.11
FR-029's source for the trial's own keep-or-remove measure),
ENS-GSP-TELE-001 (FR-017, whose `usage_ledger` table carries no PR or
round column — §6.11 FR-029 corrects the brief's own "usage ledger"
wording against this fact), ENS-WORKFLOW-001 §2.4, FR-004c, FR-012
(what makes a round a round, which this unit's FR-018 stays outside
of), FR-013, FR-014, FR-018 and FR-020 (the review budget and the
owner-decision rules this unit works inside), and the constitution's
H-01, H-02, H-03, H-05 and H-06.

## 0. Scope notes and open questions

### 0.1 Normative language

MUST, MUST NOT, SHOULD and MAY carry their usual normative force. Every
normative requirement this document introduces is numbered in §6; no
sentence outside §6 creates an obligation §6 does not repeat. Inside
this document a requirement is abbreviated `FR-nnn` and addressed in
full as `ENS-GSP-SPECQ-001-FR-nnn`.

### 0.2 What a drafter is handed, plus one command that posts nothing

No lane gains a step, no verdict gains a value, no severity class is
added and no report changes shape. What changes is the text four
recipes carry, and one new file — the skeleton — that `bin/gsp` reads
and passes in, exactly as it already reads and passes
`specs/constitution.md`
(`bin/gsp`, `constitution_text()`). A reviewer who finds this unit
changing how a round is counted, how a verdict is computed, or what a
report looks like has found a defect in the implementing change, not a
design choice.

The one addition that is not drafter-facing text is `gsp paraphrase`
(§6.8): a new top-level command, opt-in and manual, whose whole output
is one file under `$GSP_CACHE` and that file's path on stdout. It is
not a step of any lane, nothing in `bin/gsp` calls it, and it writes
nothing to GitHub. A round becomes a round when `post_review`
publishes a review carrying `gsp:review` (`bin/gsp:classify_out`, `bin/gsp:classify_out`), and
rounds are counted from what is on the PR (`bin/gsp:classify_out`,
`:2094-2097`); a command that makes no GitHub write can therefore no
more add a round than `gsp verify` can (FR-018). The paragraph above
still holds in full: after this unit `gsp` answers one more question
and decides nothing new.

### 0.3 The lens targets unowned MUSTs and duplication

Two existing rules bound the new reviewer check, and neither is
negotiable here. `recipes/spec-research.yaml:instructions` states that a
decision the requester stated is settled and is not reopened — "do not
research whether they should have made it".
`recipes/spec-review.yaml:instructions` lists, under WHAT NOT TO REPORT, "a
rule you dislike that is consistent and satisfiable". ENS-WORKFLOW-001
FR-018 makes a finding against an `accepted` record an OWNER item by
definition, never MAJOR.

So the lens of §6.6 has exactly three targets, all of them mechanical:
a MUST no named observer consumes, a rule another document or component
already governs, and a document this PR creates that is missing one of
the two new sections. Of the three, only the second can block a round,
and only because it is an ordinary contradiction graded by the rule
that already grades contradictions — no new blocking route is created
(FR-011 row 2, FR-014). Whether the feature should exist at all is
never a graded finding, and since FR-012's amendment `spec-review`
raises it in no form at all — not even as an OWNER `decisions[]`
entry — because that question now belongs to ENS-GSP-SKEPTIC-001. A
round that argues the owner out of their own feature has produced an
opinion, not a review.

### 0.4 What is decided, and what awaits the owner's acceptance

**Accepted, the owner's own (`decided_by: owner`).**

- **OD-GSP-SPECQ-001-002** — the constraints the problem statement
  stated: one goose-owned skeleton file passed in like `constitution`,
  §3's heading, manifest-and-`sync-goose-config` parity with
  ENS-GSP-INSTALL-001, the one-line `none credible` escape, no new
  severity class and no report-shape change, the lens never grading
  whether a feature should exist, and H-06 in scope. Each is carried as
  a requirement in §6 and none is reopened here.
- **OD-E06-1** — "implement all proposed changes" (owner, 2026-11-09).
  The owner-facing comprehension paraphrase is built, and built as an
  opt-in, off-PR command: a read-only recipe handed the document and
  nothing else, an economy rung on the checking vendor, one file under
  `$GSP_CACHE`, and never a PR comment. §6.8's FR-016..FR-021 carry it;
  what the call accepted and what it knowingly left weak is in the
  record, not restated here (ENS-WORKFLOW-001 FR-019).
- **OD-GSP-SPECQ-001-006** — a measured trial, not a committed feature
  (owner, 2026-12-16, ADOPT on the orchestrator landscape review of the
  same date). §6.11's pre-round-1 comprehension step is built behind one
  variable, off by default, reusing §6.8's own recipe and cache file
  rather than changing `gsp paraphrase` itself. The owner's own
  confidence in it is low — round count is mostly driven by factual and
  structural findings a paraphrase cannot see, not comprehension gaps —
  and FR-029 states the keep-or-remove measure the trial is run to
  answer, not to assume.

**Delegated, recorded `proposed`, awaiting the owner's acceptance
(ENS-WORKFLOW-001 FR-020).** Each is a call taken at the default §6 is
drafted to, so accepting any of the four moves no requirement; none
blocks adoption or the implementing PR.

- **OD-GSP-SPECQ-001-001** — the storefront corpus's `specs/README.md`
  is not changed by this unit, and the reviewer checks the two new
  sections only on a document the PR under review *creates*, never on a
  document that already existed. §6.6 FR-013 is drafted to exactly this
  default.
- **OD-GSP-SPECQ-001-003 — the merged skeleton keeps
  `### 0.5 Version history`.** Both embedded copies carry that row
  (§2), and both corpora have since replaced version-history tables
  with a one-line `**History:**` pointer and a file under
  `specs/changes/` — this corpus by ENS-GSP-CORPUS-001 FR-003, the
  storefront corpus in fact (§2). The call taken is to carry the row
  through unchanged, because the ask was to merge two copies and add
  two sections, not to re-date the skeleton. What it costs is stated in
  §5: every new document is told to write a table its own corpus
  deletes. Replacing the row with the `**History:**` pointer is a
  one-line change the owner may direct; FR-002 forbids the implementing
  PR from making it unasked.
- **OD-GSP-SPECQ-001-004 — the skeleton's path rule is left alone.**
  `recipes/spec-write.yaml:instructions` tells the writer to choose "a
  `SCREAMING_SNAKE_SPECIFICATION.md` filename under `specs/`", and both
  corpora now place documents under `specs/features/<slug>/` or
  `specs/platform/` (§2). That sentence sits outside the skeleton block
  in one recipe and has no counterpart in the other, so merging the
  skeleton does not reach it. The call taken is to leave it and name it
  here; correcting it is a separate unit.
- **OD-GSP-SPECQ-001-005 — `paraphrase-<id>.md` is keyed to the
  document, not to the PR.** `<id>` is the document's own
  `**Specification ID:**`, slugged, so a PR argument and a path
  argument naming the same document write the same file (FR-017
  item 2). What the call costs is in §5: two PRs amending one document
  overwrite each other's paraphrase, and a second read of the same
  document overwrites the first. Keying it to `pr<N>` instead is a
  one-line change the owner may direct.

**Open, needing a fact, an account or a sign-off only the owner holds:
none.** Every question this unit raised is either a requirement in §6 or
one of the seven records above.

### 0.5 What the implementing PR may not quietly widen

- One new file under `recipes/templates/`, and it is the skeleton. No
  second template, no `templates/` sibling, no shared-fragment
  mechanism. The unit's only other new file under `recipes/` is the one
  recipe FR-016 adds, `recipes/spec-paraphrase.yaml`.
- No change to `recipes/spec-author.yaml` (the amendment writer), which
  carries no skeleton and is not in scope (§3).
- No change to the review response schema
  (`recipes/schemas/review-response.schema.json`) and none to the
  finding budget: ENS-WORKFLOW-001 FR-013 and
  `recipes/spec-review.yaml:instructions` stand as they are (FR-014).
- No change to `sync-goose-config`'s export direction. The skeleton is
  authored in this repository and the installed copy is the derivative,
  the same asymmetry ENS-GSP-SKILL-001 §3 states for `skills/`.
- No posting path and no new GitHub write. `gsp paraphrase` reads and
  writes one local file; `libexec/gsp-review-io` gains nothing and is
  not touched, and no round is created or counted (FR-018).
- No new step in `gsp define`, `gsp specnew`, `gsp specloop`,
  `gsp feature` or `gsp loop`, and no new `gsp ready` condition. The
  operator runs `gsp paraphrase`, or no one does (FR-017 item 5) —
  except that `gsp specreview` gains the one step §6.11 FR-027 states,
  and only when `GSP_SPECQ_COMPREHENSION_FIRST=1` (off by default).

## 1. Purpose

Owner request, 2026-11-09, in three parts. First, that a new
specification be *prompted* to record its rejected alternatives and its
failure modes, instead of leaving both in the chat log. Second, that the
skeleton which would have to carry those prompts stop existing in two
already-divergent copies. Third, that something in the sequence ask
whether a new rule has a consumer and whether an existing component or
document already does the job.

The three are one unit because the second is the precondition for the
first: there is no single place to add a section to. Adding
"Alternatives considered" to both embedded copies would make the two
copies differ in two more ways, and which copy a drafter sees depends on
which entry point the operator chose — `gsp define` or `gsp specnew`.

The techniques are borrowed from `google/elephant-goldfish-model`: one
template every step references; a rejection that names who rejected it;
a brainstorm step that is the alternatives' only source; and a zoom-out
standard that rejects abstractions built for speculative future
requirements and tells the author to search the codebase rather than
reinvent. That repository is not vendored here, and §2 cites it as
evidence about nothing.

**A fourth ask, carried here by amendment (v1.0.2).** On the same day
the owner asked that something read the finished document the way they
read it before merging — once, in plain language, with no reading pack
and no context beyond the document — and say back what it requires.
The decision is one line, `OD-E06-1`, "implement all proposed
changes", and it bounded the feature in the same breath: opt-in,
manual, and never posted to the PR.

It belongs in this unit rather than in its own because it is the same
complaint from the other end. §6.1's two sections ask the drafter to
write down what they rejected and what they fear; §6.8 asks a reader
who knows software and does not know this project whether the result
can be restated at all. A list of undefined terms does not find a
document whose terms are all defined but whose parts do not connect;
the paraphrase does, and a section that cannot be paraphrased is
itself the finding.

That technique is borrowed from the same repository as the other three
— `agents/comprehension.md` and `egm-review`'s Stage 6: paraphrase
first, read the document alone, and, since "you do not know this
project, you do know software", flag only the terms specific to the
project. The value lands on the *owner's* merge read rather than on an
agent's, because agents already get reading packs (`bin/gsp:stop_if_repeats`,
`:4649`) and a pack is exactly the context this read is defined by not
having.

**A fifth ask, carried here by amendment (v1.0.5).** Owner decision,
2026-12-16 (ADOPT), on the orchestrator landscape review of the same
date: 27 of the 63 goose-config PRs merged in the four weeks before it
were specs, and spec-review rounds are where much of that loop's time
goes. A document a fresh reader cannot follow produces findings that
are really comprehension failures, reached the slow way — a full round
— when §6.8's reader already exists and is cheaper. §6.11 reuses it as
a trial: run once, before the first full spec-review round, behind one
variable that is off by default; the answer the trial owes is whether
rounds actually drop, not whether the idea sounds right. The owner's
own confidence in it is low, and the document says so rather than
implying otherwise.

## 2. Evidence

Measured 2026-11-09 against this worktree's base commit (`8383dd3`), the
installed `~/.config/goose` on this host, and the newest storefront
corpus copy available offline (its
`specs/platform/DELIVERY_WORKFLOW_SPECIFICATION.md` reads v1.6.0).
Figures the problem statement stated and this section corrects are
marked. The paragraphs v1.0.2 adds for §6.8 are measured 2026-11-10
against the same base commit; one of them reads a branch rather than
this corpus, and says so.

**The skeleton exists twice, and the copies already differ in ten of
their twenty-one rows.** `recipes/spec-draft.yaml:instructions` and
`recipes/spec-write.yaml:instructions` each embed a `THE HOUSE SKELETON`
block: a lead-in of three lines against two, then a twenty-one-row
document outline in each. Diffed as text, the outlines differ in ten
rows — twelve lines of the drafter's copy against ten of the writer's,
two rows wrapping to two lines in one copy and one in the other. One
difference is semantic and is the one the problem statement names:
`recipes/spec-draft.yaml:instructions` reads `## 3. Research basis`,
`recipes/spec-write.yaml:instructions` reads
`## 3. Current implementation assessment`. The other nine are wording
and column alignment — `**Owners:** <from the brief>` against
`**Owners:** <who must approve>`, and five `### 0.x` rows whose comment
columns were re-aligned in one copy and not the other.

**`spec-research.yaml` already agrees with `spec-write.yaml`, so the
drafter's copy is the outlier.** `recipes/spec-research.yaml:instructions` tells
the researcher that current state "becomes the specification's 'current
implementation assessment' section". A document drafted through
`gsp specnew` is therefore handed a brief written for a section heading
its own skeleton does not name.

**Neither copy has either new section, and no recipe asks for either.**
Searching all 29 recipes for `alternativ`, `risks`, `failure mode`,
`already does`, `duplicat` and `reinvent` yields five lines, none of
them a prompt for any of the three: `recipes/docs.yaml:instructions`,
`recipes/spec-author.yaml:instructions`, `recipes/spec-author.yaml:instructions`,
`recipes/spec-write.yaml:instructions` and `recipes/intake.yaml:instructions`.

**The sections are absent here and ad hoc next door — a correction.**
The problem statement says new specifications have no "Alternatives
considered" and no "Risks and failure modes" section. In this corpus
that is exact: of 16 specification documents under `specs/features/`
and `specs/platform/`, **zero** carry a heading matching either. Across
the storefront corpus the same skeleton feeds, of 39 documents **one**
carries an "Alternatives considered" heading and **seven** carry some
"Risk" heading. So the content appears when an author happens to think
of it and never because anything asked — which is the defect, and a
stronger case than total absence, because it shows the sections are
wanted and unprompted rather than unwanted.

**Rejected alternatives do get written down, with no fixed home.** Three
of this corpus's 16 documents argue a rejected alternative in prose:
`specs/platform/GSP_CORPUS_LAYOUT_SPECIFICATION.md` (FR-011's three
reasons for the opt-in marker),
`specs/features/preflight-quota/GSP_PREFLIGHT_QUOTA_SPECIFICATION.md`
and
`specs/features/operator-skill/GSP_OPERATOR_SKILL_SPECIFICATION.md`.
Five of the corpus's 42 decision records do the same. None of the eight
is findable from a heading, and none names who rejected the option.

**The reviewer is explicitly told not to look.**
`recipes/spec-review.yaml:instructions`: "WHAT NOT TO REPORT: prose style,
section order, a rule you dislike that is consistent and satisfiable".
A speculative MUST with no consumer is consistent and satisfiable, so
nothing in the current check list reaches it. The checks run a..e
(`recipes/spec-review.yaml:instructions`, `recipes/spec-review.yaml:instructions`, `recipes/spec-review.yaml:instructions`, `recipes/spec-review.yaml:instructions`, `recipes/spec-review.yaml:instructions`); there
is no f.

**The `constitution` parameter is the pattern to copy, and it is one
function and five call sites.** `bin/gsp` defines
`constitution_text()`; `bin/gsp:constitution_text`, `bin/gsp:constitution_text`, `bin/gsp:constitution_text`, `bin/gsp:constitution_text` and
`:6539` pass its output as `--params constitution=`. The two call sites
this unit extends are `bin/gsp` (`gsp define` → `spec-write`) and
`bin/gsp:case_round_cap_reason` (`gsp specnew` → `spec-draft`).

**A new interpolation cannot go in `instructions:`.** ENS-GSP-HYG-001
FR-006 requires the `instructions:` block to be static, and
`libexec/gsp-recipe-lint` exempts only `impl.yaml`, `pr-fix.yaml`,
`retro.yaml`, `spec-author.yaml` and `ui-check-code-aware.yaml` —
neither `spec-draft.yaml` nor `spec-write.yaml`. The same check's second
half rejects an interpolation in `prompt:` only *before* a
`## This run` heading (`libexec/gsp-recipe-lint:check_static`); neither
recipe has such a heading, so their whole `prompt:` block already sits
outside the rule, which is why `{{ problem }}` and `{{ brief }}` lint
clean today. Measured: `gsp-recipe-lint --recipes recipes --registry
libexec/models.json` reports "29 recipe(s) clean".

**Nothing under `recipes/` that is not `*.yaml` is installed today.**
`libexec/gsp-recipe-sync:recipes_in` skips any name not ending `.yaml`, and
`sync-goose-config:sync_file` and `sync-goose-config` glob `*.yaml` on the export side.
Measured: `~/.config/goose/recipes` holds 87 files and **no
subdirectory**, while this repository's `recipes/` has one today
(`schemas/`) and two after this unit.
`recipes/schemas/review-response.schema.json` is the precedent — a
non-YAML file under `recipes/` read by `tests/verdicts` from the
repository and never installed. The skeleton cannot follow that
precedent, because `bin/gsp` reads recipes from `$RECIPES`
(`bin/gsp:incident`, `${GOOSE_RECIPE_PATH:-$HOME/.config/goose/recipes}`) at
run time, and the installed `gsp` at `~/.local/bin/gsp` has no
repository beside it.

**The manifest route has three places to touch, and one fails loudly if
missed.** `sync-goose-config` (`manifest_dest`) maps three
families and returns non-zero for anything else, so an unmapped
manifest line is silently skipped by both `--install`
(`sync-goose-config`) and `--check` (`sync-goose-config:manifest_mode`).
`sync-goose-config:manifest_dest` (`manifest_mode`) returns 755 under
`skills/*/scripts/`, 644 for `*.md` and `*.json`, 755 otherwise — so a
`*.md` line already gets the right mode with no change.
`tests/install` derives the expected `INSTALL.md` block from the
manifest by the same rules and **raises** on an unmapped line
(`tests/install`, `raise SystemExit("unmapped manifest line: %r")`).
A manifest line added without extending that checker therefore reds
`bash tests/run` at once rather than drifting quietly.

**The review budget this unit must fit inside — a correction.** The
problem statement attributes "8 findings, under 450 words" to
ENS-WORKFLOW-001 FR-013. FR-013 (v1.6.0) states at most eight findings
of at most five lines each, coverage as at most five one-line bullets
and unverified items as at most three lines; it states **no word
count**. The 450-word figure is the recipe's own, at
`recipes/spec-review.yaml:instructions`. Both bind; the citation does not.

**The gate already has the two shapes the new tests need.** An
80-column sweep over a tracked tree exists at `tests/skill`
(`awk 'length > 80'`); a YAML-parse loop over `recipes/*.yaml` exists at
`tests/hardening`. `tests/corpus` and `tests/corpus` assert
record and document counts as a floor and as a re-derived value, so a
new specification and its records do not red them. `gsp index check`
reports `ok: 18 docs, 42 records, 0 register rows, 0 warning(s)` at the
base commit.

**Nothing in the sequence asks whether a document says what the owner
meant; every recipe that reads one compares it against something
else.** `recipes/spec-review.yaml` is handed nine parameters
(`recipes/spec-review.yaml:parameters`) — the constitution, the reading
pack, the decisions register, the prior findings — and judges the
document against them. `recipes/spec-verify.yaml` takes two
(`recipes/spec-verify.yaml:parameters`) and checks the document's factual
claims against the code. `recipes/crosscheck.yaml` checks claims
against a source of truth. Each is a comparison. None asks for the
document restated in the reader's own words.

**The word `paraphrase` is already in four recipes, and in every one it
is forbidden.** `grep -rin paraphrase recipes/` matches five lines:
`recipes/intake.yaml:instructions`, `recipes/prbody.yaml:instructions` and `recipes/prbody.yaml:instructions`,
`recipes/spec-research.yaml:instructions`, `recipes/specscan.yaml:instructions`. Each tells
its role *not* to paraphrase — "quoted, not paraphrased", "Never
paraphrase it", "quote the document, do not paraphrase a regulation
from memory". Those rules are right, govern roles that must carry a
clause through verbatim, and this unit touches none of them. What
follows is that the corpus's only use for the word today is a
prohibition, so there is no existing rule a comprehension read could be
added to by widening: §6.8 is a separate role or it does not exist.

**Every checking role is handed a reading pack, which is the one piece
of context this read must not have.** `reading` is a parameter of
`recipes/spec-review.yaml:parameters`, `recipes/pr-review.yaml:parameters` and
`recipes/spec-review-amendment.yaml:parameters`; the lane resolves it at
`bin/gsp:stop_if_repeats` and passes it at `bin/gsp`. `tests/run`
asserts that seven *named* recipes each cite `gsp reading pack` —
`pr-review`, `spec-review`, `pr-fix`, `impl`, `spec-author`,
`spec-write`, `spec-verify` — as a closed literal list, so a recipe
that is deliberately packless neither joins that list nor contradicts
it.

**A cloud command whose whole output is one cache file and its path is
an existing shape, twice over.** `gsp research` writes
`$CACHE/brief-<slug>.md` and prints the path before and after the run
(`bin/gsp`), slugging its own name at `bin/gsp`.
`gsp verify` runs a read-only recipe and captures to
`$CACHE/verify-<doc>.md` (`bin/gsp`). `CACHE` is
`${GSP_CACHE:-$HOME/.cache/gsp}` (`bin/gsp`). Neither command posts
anything, and neither appears on any round or posting path.

**Only one route makes a round, and it is a GitHub write.**
`post_review` (`bin/gsp:post_review`) publishes through
`libexec/gsp-review-io` at `bin/gsp:classify_out`, stamped `GSP_MARK`
(`bin/gsp:classify_out`); `review_rounds_posted` counts reviews carrying that
mark (`bin/gsp:classify_out`) and `rounds_done` counts
`## Round <n> addressed` comments (`bin/gsp:classify_out`). The three
`gh pr comment` writes in `bin/gsp` are `bin/gsp` (the fixer's round
comment) and `:6424`/`:6596` (the two `--reopen` notices). A command
that calls none of these cannot be counted as a round by any of them.

**`_verdict_schema_recipe` is a closed list, so a new recipe is read as
prose.** `bin/gsp` names `pr-review`, `spec-review`,
`spec-verify` and `ready` and nothing else, so a recipe this unit adds
reaches none of ENS-GSP-VERD-001's extraction path and no verdict is
expected of it (FR-014).

**The economy rung on the checking vendor exists and is served.**
`libexec/models.json` carries `chatgpt_codex/gpt-5.6-luna` with
`"tier": "ECONOMY"` and `"served_on_plan": true`, which is what
`libexec/gsp-recipe-lint:check_description` (ENS-GSP-HYG-001 FR-005) requires of
a pin. `recipes/crosscheck.yaml:extensions` and `recipes/specscan.yaml:extensions` are
the two precedents for `extensions: []` — a recipe with no tools at
all, which is the strongest available form of "the document and
nothing else".

**Two existing gate checks constrain a new recipe before it is
written.** `tests/run` fails the gate on any recipe matching
`Open the exact range with`, `read line RANGES not whole files` or
`Read the specification end to end` — the third is the natural way to
word a comprehension read's own instruction, so FR-016 names it. And
`tests/run` fails any of six named recipes that interpolates a
multi-line parameter without `| indent(2)`, because goose renders
parameters into the recipe before parsing it as YAML; the list does not
reach a new recipe, but the failure mode does.

**`tests/prguard`'s command list is itself the completeness check.**
`tests/prguard` enumerates every PR-taking subcommand, and the
comment above it states that a missing one is the defect rather than an
omission in a test. A new command taking `<pr|spec>` therefore joins
it, and the suite's two assertions — `-h`/`--help` prints
`usage: gsp <cmd>`, and nothing is written under `$GSP_CACHE` — are
satisfiable by a command that validates its argument before it writes.

**The paragraphs below, added for §6.9, are measured 2026-11-19 against
this worktree's base commit (`24c4fc9`).**

**`resolve_spec`'s worktree loop matches a literal path, never a
document id.** `resolve_spec` (`bin/gsp:resolve_spec`) resolves an
`ENS-…` id through `spec_index path` (`:3966-3973`), which reads
$MAIN's own prebuilt index and nothing else, then falls through to a
loop over `git -C "$MAIN" worktree list --porcelain` (`:3981-3986`)
that tests `[[ -r $wt/$1 ]]` — the id joined to the worktree root as if
it were a relative path. An id is never a relative path, so that test
fails in every worktree, every time, and the loop finds nothing a
header match (`spec_id_of`, `:3877-3883`) would have. The final failure
message (`:3995-3996`) is unconditional on the argument's shape —
`tried it as given, under $ORIGPWD, under $MAIN$idx_tried, and every
registered worktree` prints whether the argument was an id or a path,
so a reader cannot tell which attempts were ever real. Where
`$ORIGPWD` equals `$MAIN` — the common case for a lane run from $MAIN
itself — the message still names them as two places, because the two
strings differ even when the directory does not.

**`gsp specpr` holds the branch before it resolves the spec, and does
not pass it on.** `bin/gsp`: `br=$2` is bound two lines
before `f=$(resolve_spec "$spec")`, so the one call site that already
knows which branch's worktree is the right one to check first passes
`resolve_spec` nothing about it. Evidence, 2026-11-19: `gsp specpr
ENS-GSP-FREEZE-001 spec/spec-freeze-guard-for-gsp-goose-config-i…` died
with "cannot read spec … tried … every registered worktree" although
the document was committed in that branch's own, already-registered
worktree.

**No incident is written when `resolve_spec` dies.** Neither `die`
call inside it (`:3989-3994`, `:3995-3996`) is preceded by a call to
`incident()` (`bin/gsp:incident`), unlike every other failure class the
comment at `bin/gsp` lists, or the three kinds later units
added to it (`round-cap`, `refusal`, `review`). A resolution failure is
therefore invisible to `gsp incidents` and to retro, however many times
it recurs.

**ENS-GSP-INDEP-001 is not in this corpus.** `grep -rn INDEP specs/`
matches nothing at the base commit; the document exists on the branch
`feat/gsp-reviewer-independence` (read there 2026-11-10) and is not
merged. Its FR-008 names five checking roles — `spec-review`,
`spec-verify`, `pr-review`, `spec-review-amendment`,
`pr-review-amendment` — as a **closed** list, and requires that for any
other recipe the rung filter be a no-op with no ledger or registry
lookup at all. That is the sentence FR-019 disagrees with, and FR-019
says so rather than assuming the list is open.

**The recipe count moves by one.** 29 `*.yaml` under `recipes/` at the
base commit, 30 after this unit. The YAML-parse sweep at
`tests/hardening` and
`gsp-recipe-lint --recipes recipes --registry libexec/models.json`
both iterate the directory, so the new recipe is covered by both with
no change to either. It needs no manifest line either:
`libexec/gsp-recipe-sync:recipes_in` installs every `*.yaml` under `recipes/`
and `sync-goose-config:sync_file`/`sync-goose-config` export them, which is exactly why
only the non-YAML skeleton needs the manifest route (FR-007).

**The paragraphs below, added for §6.11, are measured 2026-12-17
against this worktree's base commit.**

**The brief's own figure is close but not exact — a correction.** The
problem statement's "27 of 63 merged goose-config PRs in four weeks
were specs" is re-measured 2026-12-17 against `gh pr list --repo
agabuza/goose-config --state merged --search "merged:>=2026-11-19"`,
filtered to a `spec/*` head branch: 27 of **60**, not 63. The
numerator the brief named is exact; only the denominator moves. Either
figure puts spec PRs at roughly 45% of the merge volume this trial
means to make cheaper to review.

**The brief says "usage ledger"; that table carries no PR or round.**
ENS-GSP-TELE-001 §2 states plainly that "Goose's own `usage_ledger`...
[carries] no PR, a round number or a run id", so a mean rounds-to-READY
figure is not computable from it. What already carries both is the
source ENS-GSP-METRICS-001's Family C reads for its own `C1`, "rounds
to READY, distribution": `case/pr<N>.json` and the round files beside
it. FR-029 measures from there instead and says why, rather than
building a second reader of a table that cannot answer the question.

**`gsp specreview` already execs the one arm that would carry a new
step.** `bin/gsp` (`specreview)`): it sets
`GSP_SPEC_SIDE_REVIEW`, `GSP_REVIEW_RECIPE=spec-review` and the two
model overrides, then `exec "$0" review "$@"`. A step run before that
`exec`, inside the `specreview)` arm itself, sees the PR argument before
`review` does and can halt before any worktree, clone or round is
created — the same ordering FR-003 and ENS-GSP-QUOTA-001 FR-010 already
use for a halt that must precede setup.

**The one-call cap is already enforced by an existing file, for free.**
FR-017 item 2 already writes `$GSP_CACHE/paraphrase-<id>.md`, keyed to
the document (OD-GSP-SPECQ-001-005), and nothing today deletes it
between runs. A step that checks the file's existence before calling
`gsp paraphrase` therefore calls it at most once per document with no
new state of its own — the same file, read instead of written, is the
trial's whole budget enforcement.

**ENS-GSP-INDEP-001's checking-role list already names
`spec-paraphrase`.** `bin/gsp` (`INDEP_CHECKING_ROLES`)
includes it today, so the independence rung filter FR-019 made
conditional already applies to every `gsp paraphrase` call, including
the one §6.11 adds. §6.11 states no new conditional of its own: FR-019
already covers it.

## 3. Scope

In scope: one new file `recipes/templates/spec-skeleton.md`; in
`bin/gsp`, the skeleton resolver and the `--params skeleton=` addition
to the `define` and `specnew` lanes' two recipe invocations; in
`recipes/spec-draft.yaml` and `recipes/spec-write.yaml`, the `skeleton`
parameter, the deletion of the embedded block and the `version:` bump;
in `recipes/spec-research.yaml`, one new prompt heading, its supporting
paragraph and its `version:` bump; in `recipes/spec-review.yaml`, check
**f** and its `version:` bump; one line in `install-manifest.txt`; in
`sync-goose-config`, the manifest destination mapping alone; the
`INSTALL.md` command block and its `tests/install` checker; a new
`tests/specq` suite sourced by `tests/run`; and a one-paragraph
amendment to ENS-GSP-INSTALL-001 FR-001 and FR-008 with its change file.

Also in scope, from v1.0.2: one new file `recipes/spec-paraphrase.yaml`;
in `bin/gsp`, the `paraphrase` subcommand, its `SUBCMD_USAGE` row and
its `gsp help` row; one line in `README.md`'s `## Commands` block; one
row in `skills/gsp-operator/references/pointers.md`; `paraphrase` added
to `tests/prguard`'s `PG_CMDS` list; the paraphrase cases in
`tests/specq`; and, only if ENS-GSP-INDEP-001 is merged first, the
one-line amendment to its FR-008 list that FR-019 orders, with its
change file.

Also in scope, from v1.0.3: in `bin/gsp`, `resolve_spec`'s id
resolution across every registered worktree's own documents, its
optional branch-priority argument, the one call site (`gsp specpr`)
that passes it, the corrected failure message and the new
`incidents.log` row on a resolution failure (§6.9); and the
corresponding cases in `tests/specq`.

Also in scope, from v1.0.4: in `recipes/spec-review.yaml`'s check f,
dropping the retired OWNER-routing sentences that follow row 3
(FR-012), keeping the "never a finding, never graded" boundary
sentence word for word; and the corresponding case in `tests/specq`.
That edit is the implementing PR's, not this one's (below).

Also in scope, from v1.0.5: in `bin/gsp`'s `specreview)` arm, the one
pre-round-1 call to `gsp paraphrase`, gated by
`GSP_SPECQ_COMPREHENSION_FIRST` and by `$GSP_CACHE/paraphrase-<id>.md`
not already existing (§6.11); no change to `recipes/spec-paraphrase.yaml`
or to `gsp paraphrase` itself (FR-016–FR-021, unchanged); and the
corresponding cases in `tests/specq`.

Out of scope: `recipes/spec-author.yaml`,
`recipes/spec-review-amendment.yaml`, `recipes/spec-verify.yaml`,
`recipes/intake.yaml` and every other recipe; the review response schema
and every recipe's copy of it; `libexec/gsp-recipe-sync`;
`libexec/gsp-recipe-lint` and its exception list; the export direction
of `sync-goose-config`; the storefront repository's `specs/README.md`
(OD-GSP-SPECQ-001-001); every document that already exists in either
corpus; and every specification other than ENS-GSP-INSTALL-001 and the
one conditional amendment FR-019 names.

Also out of scope, from v1.0.2: any posting path for the paraphrase and
any change to `libexec/gsp-review-io`; ENS-WORKFLOW-001 FR-012 and
FR-013; `recipes/spec-review.yaml`'s and `recipes/spec-verify.yaml`'s
parameters; `SKILL.md`'s step list; and testing
ENS-GSP-INDEP-001's rung filter, which is that unit's own gate.

Also out of scope, from v1.0.3: `resolve_spec`'s path-argument search
order, which is unchanged (§6.9 FR-023); passing a branch argument from
any call site other than `gsp specpr`; and the index drift risk
`spec_index` already owns, which §6.9 does not touch.

Also out of scope, from v1.0.4: editing `recipes/spec-review.yaml`
itself. ENS-GSP-FREEZE-001 guard 1 refuses an implementing PR that
writes under `specs/`, so the recipe edit FR-012 now owes is a
follow-up implementing PR, built after this document merges, never a
line in this specification PR.

Also out of scope, from v1.0.5: `gsp paraphrase`'s own behaviour
(FR-016–FR-021); any change to its cache file's shape or key
(OD-GSP-SPECQ-001-005); `gsp specloop`, `gsp define`, `gsp specnew`,
`gsp feature` and `gsp loop`, none of which gain a step; and computing
FR-029's measure from `usage_ledger` directly, which ENS-GSP-TELE-001
§2 shows cannot carry it (§2, this unit).

## 4. Alternatives considered

The section this unit adds to the skeleton, written for this unit. Each
row names the option, why it was rejected, and who rejected it — an
`owner` rejection records a decision the requester stated, a
`drafter (proposed)` rejection is a delegated call the owner may
reverse (ENS-WORKFLOW-001 FR-020).

- **Add both sections to each embedded copy, leaving two skeletons.**
  Widens a drift that is already 10 of 21 rows (§2), and which copy a
  drafter sees would still depend on the entry point.
  *Rejected by owner.*
- **Put the skeleton in `skills/gsp-operator/references/`.** A writer
  sees a recipe and never a Claude skill; ENS-GSP-SKILL-001 §0.3 keeps
  every writer rule in its recipe. *Rejected by drafter (proposed).*
- **Install it by teaching `libexec/gsp-recipe-sync` to plan non-YAML
  files.** Cheaper — no manifest line, no `INSTALL.md` line, no
  ENS-GSP-INSTALL-001 amendment — but it yields no drift row, because
  that helper compares `version:` fields and a skeleton has none.
  *Rejected by owner*, who asked for manifest parity (§6.4).
- **Make `skeleton` optional with an embedded default.** That default is
  the second copy again, and a stale install would silently fall back to
  it. *Rejected by drafter (proposed).*
- **A new severity class for an unnecessary rule.** ENS-WORKFLOW-001
  §2.4 and FR-013 fix the classes and the report shape.
  *Rejected by owner.*
- **Make the duplication row advisory, so that no finding check f
  surfaces can block a round.** It would create a second, weaker class
  of contradiction — a rule two documents can disagree about, reported
  where nobody has to act on it — which is a new severity class in all
  but name. The ask was that the row be reported under check b; check b
  grades. *Rejected by owner* (OD-GSP-SPECQ-001-002: no new severity
  class; FR-011 row 2).
- **Grade "should this feature exist".**
  `recipes/spec-review.yaml:instructions` and
  `recipes/spec-research.yaml:instructions`: the owner's design choices are not
  defects. *Rejected by owner.*
- **Apply the two-section check to every document, not only to ones a
  PR creates.** It would open every legacy document in both corpora as
  a finding source. *Rejected by owner* (OD-GSP-SPECQ-001-001).
- **Fix the skeleton's stale `### 0.5 Version history` row here.** Not
  asked for, and it changes what documents in another repository's
  corpus look like; recorded as OD-GSP-SPECQ-001-003 (§0.4).
  *Rejected by drafter (proposed).*

The rows below belong to §6.8, added by v1.0.2.

- **Post the paraphrase to the PR as a comment.** It would be a review
  round in everything but name — a model's reading of the document,
  published on the review surface — so ENS-WORKFLOW-001 FR-012's round
  budget and FR-013's report shape would both have to move to admit it,
  and this unit changes neither (FR-014). *Rejected by owner*
  (OD-E06-1: off-PR, opt-in, manual).
- **Fold it into `spec-review` as a check g.** The reading pack is
  precisely what this read must not have, and
  `recipes/spec-review.yaml:parameters` declares it — a reviewer handed a pack
  cannot un-read it. It would also spend the eight-finding budget on
  prose that grades nothing. *Rejected by owner.*
- **Make it a step of `gsp specloop`.** Every round would pay for a
  paraphrase nobody asked for, and the owner's merge read happens once.
  *Rejected by owner* (OD-E06-1: opt-in and manual only).
- **Run it on a frontier rung.** A comprehension read is not a
  judgement, and a frontier rung spent here is a rung not spent on a
  review round. *Rejected by owner* (OD-E06-1 names the economy tier
  on the checking vendor).
- **Give the recipe the developer extension and an `outfile`
  parameter, the shape `gsp research` uses (`bin/gsp:asbuilt_lib`).** It would
  let the paraphraser read the repository, which is the one thing this
  read is defined by not doing, and it would give a read-only role a
  write capability. The wrapper writes the file instead (FR-017
  item 3). *Rejected by drafter (proposed).*
- **Hard-depend on ENS-GSP-INDEP-001's rung filter.** That unit is not
  in this corpus (§2), so a hard dependency would make this one
  unbuildable until it lands. FR-019 states the conditional and names
  the sentence it disagrees with instead.
  *Rejected by drafter (proposed).*
- **Key the output file to the PR number.** Recorded as
  OD-GSP-SPECQ-001-005 (§0.4); the call taken keys it to the document,
  so one document has one paraphrase.
  *Rejected by drafter (proposed).*

The rows below belong to §6.9, added by v1.0.3.

- **Give every `resolve_spec` caller a branch argument, not only `gsp
  specpr`.** Issue #166's evidence names one call site; `gsp spec`,
  `gsp verify`, `gsp paraphrase`, `gsp body`, `gsp build` and `gsp
  feature` resolve from $MAIN or from a worktree they already picked by
  another route, and widening all of them is a separate unit with its
  own evidence. *Rejected by drafter (proposed).*
- **Keep `spec_index` as the only id lookup and treat the worktree
  header scan as a fallback tried after it.** The index is built from
  $MAIN alone and does not learn an unmerged worktree's documents, so
  whether an id resolved would then depend on whether $MAIN's index
  happened to be stale — a fact the caller cannot see — rather than on
  the stated, deterministic order FR-022 gives it.
  *Rejected by drafter (proposed).*
- **Write one `incidents.log` row per place tried, not one per failed
  call.** It would turn a single unresolvable argument into a burst of
  rows proportional to the number of registered worktrees, drowning
  `gsp incidents summary`'s count for every other failure class.
  *Rejected by drafter (proposed).*

The rows below belong to §6.11, added by v1.0.5.

- **Make the comprehension-first step permanent, not a trial.** The
  owner's own confidence in it is low, and nothing in this corpus
  measures whether a paraphrase read actually shortens a round. *Rejected
  by owner* (OD-GSP-SPECQ-001-006: a trial, decided by the evidence
  FR-029 gathers, not assumed up front).
- **Add a second model call that diffs the paraphrase against the
  document.** The brief's own constraint is one extra call per spec PR
  at most, and §6.8's recipe already produces the mismatch signal in its
  third and fourth headings — a section it could not restate, a term it
  flagged — so a second call would buy nothing a deterministic read of
  the first call's own output does not already give. *Rejected by
  owner.*
- **Run the step inside `gsp specpr`'s own writer call.** The writer is
  the model that wrote the document; a self-paraphrase has the same
  independence problem FR-019 names for `gsp paraphrase` itself, and
  `specreview` is where ENS-WORKFLOW-001 already puts the first checking
  read. *Rejected by drafter (proposed).*
- **Give the step its own cache file instead of reusing
  `$GSP_CACHE/paraphrase-<id>.md`.** It would need its own one-call
  guard built from nothing; the existing file already proves the call
  happened, for the same document, for free. *Rejected by drafter
  (proposed)* — the cost this reuse accepts is recorded in §5.
- **Have the author-fix step re-invoke `gsp specpr` automatically on the
  paraphrase's output.** That is a second model call per spec PR,
  breaking the brief's own one-call constraint; the operator decides
  whether anything is worth a hand-typed `specpr` amendment instead.
  *Rejected by owner.*
- **Measure the trial from `usage_ledger` directly, as the brief first
  named it.** That table carries no PR or round column (§2), so the
  figure FR-029 needs is not in it. *Corrected, not rejected* — FR-029
  reads the case and round files ENS-GSP-METRICS-001's `C1` already
  reads instead.

## 5. Risks and failure modes

The section this unit adds to the skeleton, written for this unit. Each
row names what breaks, who or what notices, and either the mitigation or
the owner decision accepting the risk.

- **The installed skeleton is missing or behind the repository, so a
  drafter is handed nothing.** Noticed by: nobody, if the parameter may
  be empty. Mitigated: FR-003 halts the lane before the worktree,
  naming the path and `sync-goose-config --install`; FR-005 declares the
  parameter `required`; FR-007 makes `--check` print a drift row.
- **A manifest line is added without extending the `INSTALL.md`
  checker.** Noticed by: `bash tests/run`, at once —
  `tests/install` raises. Mitigated: FR-008 puts both in the same
  change and FR-015 asserts the pair.
- **Check f spends the eight-finding budget on necessity findings and
  misses a satisfiability defect.** Noticed by: the owner, reading a
  round that found nothing load-bearing. Mitigated: FR-013 folds the
  two-section check into check e's existing bundled record finding,
  FR-012 removes the OWNER question from check f entirely (since
  v1.0.4), and FR-014 forbids any budget or shape change.
- **Check f's duplication row blocks rounds over duplication that was
  not worth blocking.** Noticed by: the drafter, on a `NOT READY`
  round whose only blocking finding is row 2. **Accepted** — row 2 is
  an ordinary check-b contradiction and is graded by check b's existing
  rules (FR-011 row 2, FR-014), so the owner's severity test applies
  unchanged: it blocks only when an implementer following the document
  would produce the wrong thing. Bounding it any further would mean a
  weaker contradiction class, which OD-GSP-SPECQ-001-002 rules out
  (§4). Duplication that cannot be disagreed about stays MINOR under
  row 1.
- **The lens becomes "should this feature exist", re-argued across
  rounds.** Noticed by: the owner, re-deciding a settled call in rounds
  2 and 3. Mitigated, since v1.0.4: FR-012 removes the route rather
  than bounding it — `spec-review` raises the question in no form,
  OWNER entry included; it is ENS-GSP-SKEPTIC-001's, asked once per PR
  head and never re-raised for it (ENS-WORKFLOW-001 FR-014, FR-018).
- **`Alternatives considered: none credible - <why>` becomes the
  universal answer, so the section prompts nothing.** Noticed by: no
  test can grade sincerity; only the owner, in review. **Accepted** —
  FR-010 makes the research brief the alternatives' only source, so the
  line is checkable against a brief that listed candidates, and §8
  states this as the figure a specification cannot measure at merge
  time.
- **Every new document is told to write a `### 0.5 Version history`
  table its own corpus deletes.** Noticed by: the spec reviewer's check
  e, on each new document, every time. **Not mitigated here:**
  OD-GSP-SPECQ-001-003, awaiting the owner (§0.4). FR-002 forbids the
  implementing PR from fixing it unasked.
- **One skeleton serves two corpora, so a change to it changes
  storefront documents.** Noticed by: a storefront spec PR's reviewer.
  **Accepted by the owner's H-06 call** — the skeleton is goose-owned,
  it was already embedded in these recipes, and adding two sections does
  not redefine ENS-WORKFLOW-001 (§0.2).
- **The skeleton and `recipes/spec-research.yaml`'s headings drift
  apart again, somewhere new.** Noticed by: nothing today. Mitigated:
  FR-015 asserts the §3 heading and the research heading as literals in
  `tests/specq`, so a one-sided edit reds the gate.

The rows below belong to §6.8, added by v1.0.2.

- **The paraphrase is never run, because nothing runs it.** Noticed
  by: nobody — an opt-in command that is never called leaves no trace.
  **Accepted** — OD-E06-1 made it opt-in and manual, and §8's fourth
  figure counts that the read exists, not that the owner used it. A
  mandatory paraphrase is the alternative §4 records as rejected.
- **A later edit gives `gsp paraphrase` a posting path, and it becomes
  an unbudgeted review round.** Noticed by: `bash tests/run`, at once
  — FR-021 case 4 fails on any shimmed `gh` call other than
  `pr view`. Mitigated.
- **Until ENS-GSP-INDEP-001 lands, the paraphraser may be a sibling of
  the model that wrote the document.** Noticed by: nobody; the output
  carries no provenance line of its own. **Accepted, and bounded** —
  FR-019 applies the filter the moment that unit is present, and the
  paraphrase grades nothing (FR-018), so a self-read yields a weak
  paragraph rather than a wrong verdict. A provenance line for the
  paraphrase is ENS-GSP-INDEP-001 FR-014's surface, not this unit's.
- **The economy rung restates a dense document wrongly, and the owner
  reads the restatement as a finding.** Noticed by: the owner, who is
  holding the document the paraphrase is of. **Accepted** — nothing
  consumes the file, and no test can grade a paraphrase's fidelity
  (§8).
- **The file is overwritten, so an earlier read is lost.** Noticed by:
  the owner, finding one file where two reads happened. **Accepted** —
  OD-GSP-SPECQ-001-005 keys the file to the document and states this
  cost; keying it to `pr<N>` loses the property that one document has
  one paraphrase.
- **`recipes/spec-paraphrase.yaml` is written saying "Read the
  specification end to end" and reds the gate.** Noticed by:
  `bash tests/run`, at once — `tests/run` greps every recipe for
  that literal. Mitigated: FR-016 item 7 names all three forbidden
  phrases before the recipe is written.
- **The whole document is interpolated into one parameter and exceeds
  the pin's context.** Noticed by: the lane, as a context failure
  through the existing ladder classification. Mitigated: FR-017 item 4
  makes that halt non-zero and write no file, so a truncated
  paraphrase is never mistaken for a complete one.

The rows below belong to §6.9, added by v1.0.3.

- **Scanning every registered worktree's documents by header on every
  id lookup is slower than the stale $MAIN-only index.** Noticed by:
  nobody in the normal case; an operator with many registered
  worktrees, if a lookup feels slow. **Accepted** — correctness beats
  the index's speed here, and §2's evidence is a handful of registered
  worktrees on one contributor's machine, not hundreds.
- **A misspelled branch argument silently loses its priority instead
  of erroring.** Noticed by: nobody — a branch with no registered
  worktree simply contributes nothing to try first. **Accepted** — the
  general order (FR-022) is itself deterministic, so a wrong `$br`
  still finds the id if it exists in exactly one place, and resolves
  to the same place every other caller already would.
- **A new incident kind, `spec`, is not yet named in the comment at
  `bin/gsp`.** Noticed by: a reader of that comment, until it
  is extended. **Accepted** — the comment already says "plus the kinds
  later units added of their own" and names three; `tests/specq` is the
  gate on FR-025's row, not that comment.

The rows below belong to §6.11, added by v1.0.5.

- **The trial measures nothing, because rounds are driven by factual
  findings a paraphrase cannot see.** Noticed by: the owner, reading
  FR-029's comparison after the stated number of PRs and seeing no
  drop. **Accepted, and the point of the trial** — OD-GSP-SPECQ-001-006
  records the owner's own low confidence; FR-029's removal clause is
  what makes a null result actionable instead of ignored.
- **The marker file is satisfied by an owner's own manual `gsp
  paraphrase` run for an unrelated purpose, so round 1's step silently
  does not run for that PR.** Noticed by: nobody — the file looks the
  same either way. **Accepted** — both reads are of the same document
  and produce the same file; a second real paraphrase would be
  redundant, not wrong, and OD-GSP-SPECQ-001-005 already keys the file
  to the document for this reason.
- **The operator has to call `gsp specreview <pr>` twice on a PR's first
  round: once to trigger the comprehension step, once to run the real
  round after fixing what it found.** Noticed by: the operator, each
  time. **Accepted and bounded** — the second call's own gate is a local
  file-existence check, not a model call or a network request, so it
  costs seconds; FR-029 measures in rounds, which this does not change.
- **A false sense of thoroughness: the paraphrase says nothing is
  unclear, and the real round still finds comprehension gaps.** Noticed
  by: the reviewer, in round 1. **Accepted** — §6.8's own §5 already
  accepts that no test can grade a paraphrase's fidelity; this trial
  inherits that limit rather than adding a new one.
- **Scoping FR-029's measure to "spec PRs" by the `spec/` branch
  convention misses a spec PR opened under a different name.** Noticed
  by: nobody automated — the convention is followed everywhere in this
  corpus today (§1, §2) but is not enforced. **Accepted** — a retro
  measure, not a gate; a misnamed branch is a smaller error than the one
  the trial exists to detect.

## 6. Requirements

### 6.1 One skeleton file, merged from the two copies

| ID | Requirement |
|---|---|
| **FR-001** | `recipes/templates/spec-skeleton.md` is the only skeleton. |
| **FR-002** | It merges both copies, with three stated changes. |

**FR-001.** The repository gains exactly one new file under `recipes/`,
`recipes/templates/spec-skeleton.md`. It is the house skeleton every
drafting role is handed. No other file under `recipes/templates/` is
added by this unit, and no file outside it carries a second copy of the
skeleton (FR-006).

**FR-002.** The file's content is the merge of
`recipes/spec-draft.yaml:instructions` and `recipes/spec-write.yaml:instructions`
— the two embedded blocks without their `THE HOUSE SKELETON` lead-in
lines — resolved as follows and in no other way:

1. Where the two differ only in wording or column alignment (nine of
   the ten differing rows, §2), the `spec-write.yaml` form is taken: it
   is the shorter and the newer (`version: 1.0.2` against `1.0.1`).
2. §3's heading is `## 3. Current implementation assessment`, the
   `spec-write.yaml` form, which `recipes/spec-research.yaml:instructions`
   already names.
3. Two headings are added, and nothing else is added:
   `## N. Alternatives considered` immediately after the architecture
   section (`## 5. <architecture / model / journey …>`), and
   `## N. Risks and failure modes` immediately before
   `## N. Functional requirements`.

The file states, for each new section, what a row carries and nothing
about how to format it:

- **Alternatives considered** — one row per option, carrying the
  option, why it was rejected, and who rejected it. "Who" is
  `Rejected by owner` for a decision the requester stated, which is an
  accepted record, or `Rejected by drafter (proposed)` for a delegated
  call the owner may reverse (ENS-WORKFLOW-001 FR-020). A rejection is
  never attributed to a named person or a maintainer without citing the
  issue, comment or message in which they made it. A short document may
  carry the whole section as one line,
  `Alternatives considered: none credible - <why>`, and that line
  satisfies FR-011 row 3.
- **Risks and failure modes** — one row per risk, carrying what breaks,
  who or what notices it, and either the mitigation or the owner
  decision that accepts the risk. "Nobody notices" is a permitted and
  load-bearing answer; an empty third column is not.

The file carries no other normative text, no example document, and no
rule that belongs to a recipe: it is the shape, and the recipes keep
every judgement about how to fill it. The `### 0.5 Version history` row
and every other line not named above is carried through unchanged
(OD-GSP-SPECQ-001-003, §0.4); the implementing PR MUST NOT silently
correct one.
*Acceptance:* `tests/specq` asserts the file exists; that it contains
`## 3. Current implementation assessment` and neither
`## 3. Research basis` nor the string `Research basis`; that it contains
`Alternatives considered` and `Risks and failure modes`; that the
Alternatives heading appears after the `## 5.` line and the Risks
heading before `Functional requirements`; that it names
`Rejected by owner` and `Rejected by drafter (proposed)`; that it names
`none credible`; and that no line exceeds 80 columns (H-01).

### 6.2 `bin/gsp` resolves it and passes it in

| ID | Requirement |
|---|---|
| **FR-003** | A resolver reads it; an unreadable file halts the lane. |
| **FR-004** | `define` and `specnew` pass `--params skeleton=`. |

**FR-003.** `bin/gsp` resolves the skeleton from
`templates/spec-skeleton.md` inside the recipe directory
`GOOSE_RECIPE_PATH` selects (`bin/gsp:incident`), so the one override that
selects a recipe directory selects its skeleton too. Two properties of
that resolution are requirements; everything else about it — whether it
is a function, what it is called, where in the file it sits — is the
implementer's (ENS-WORKFLOW-001 §2.4).

1. **No fallback and no default.** There is no second path tried, and
   no built-in string substituted, when the file is unreadable. The
   observable form: with the file removed, no lane drafts anything.
2. **The lane halts, saying how to fix it.** `gsp define` and
   `gsp specnew` exit non-zero and print the resolved path, the current
   value of `GOOSE_RECIPE_PATH` and `sync-goose-config --install`.

A fallback would be a second copy of the skeleton living in `bin/gsp`
(§4), and an empty default would let a lane draft a shapeless document
— the failure this unit exists to remove. The halt happens **before**
the lane creates its worktree or makes any network call, the same
ordering ENS-GSP-QUOTA-001 FR-010 gives the quota gate and for the same
reason: a lane that cannot hand the drafter a shape must not pay for
setup it cannot use.
*Acceptance:* `tests/specq` asserts, with `gh` and `goose` shimmed to
fail, that `gsp define <text>` and `gsp specnew <id> <path> <subject>`
under a `GOOSE_RECIPE_PATH` whose `templates/` is absent exit non-zero,
print the resolved path and the string `sync-goose-config --install`,
and create no worktree; and that under a `GOOSE_RECIPE_PATH` holding
the file neither lane halts at that gate.

**FR-004.** The `gsp define` lane's `spec-write` invocation and the
`gsp specnew` lane's `spec-draft` invocation each carry one further
`--params skeleton="<the resolved text>"`, resolved once per lane. No
other recipe invocation in `bin/gsp` carries the parameter. At this
specification's base commit those two call sites are `bin/gsp` and
`bin/gsp:case_round_cap_reason`, beside the five that already pass
`--params constitution=`; the requirement is on the two lanes'
invocations, not on those line numbers.
*Acceptance:* `tests/specq` asserts, with `goose` replaced by a shim
that records its argv, that each of the two lanes invokes its recipe
with a `skeleton` parameter whose value contains
`## 3. Current implementation assessment`.

### 6.3 Both recipes declare it and drop their copies

| ID | Requirement |
|---|---|
| **FR-005** | Both declare `skeleton`, required, and interpolate it. |
| **FR-006** | Neither embeds a skeleton; both bump `version:`. |

**FR-005.** `recipes/spec-draft.yaml` and `recipes/spec-write.yaml` each
declare a `skeleton` parameter — `input_type: string`,
`requirement: required`, with a one-line `description` naming it as the
house skeleton `gsp` fills from
`recipes/templates/spec-skeleton.md`. It is `required` and not optional
with a default, because an optional parameter is a place for a second
copy of the skeleton to live (§4) and an empty default would let a lane
run shapeless (FR-003).

The interpolation sits in each recipe's `prompt:` block, never in
`instructions:`. ENS-GSP-HYG-001 FR-006 requires `instructions:` to be
static and `libexec/gsp-recipe-lint` exempts neither file, so
`{{ skeleton }}` in `instructions:` fails the lint and therefore the
gate; the same check reaches a `prompt:` only before a `## This run`
heading, which neither recipe has (§2). Each recipe's `instructions:`
keeps a static sentence saying that the shape to follow is the skeleton
carried in the prompt, and keeps every judgement it already carries
about how to fill the document.
*Acceptance:* `tests/specq` asserts that both files parse as YAML; that
`parameters[]` in each holds an entry with `key: skeleton` and
`requirement: required`; that `{{ skeleton }}` appears in each file's
`prompt:` value and in neither file's `instructions:` value; and that
`gsp-recipe-lint --recipes recipes --registry libexec/models.json`
exits 0 with neither file named.

**FR-006.** Neither recipe carries an embedded skeleton after the
change. Concretely, neither file contains the string
`## 0. Document control`, and neither contains `THE HOUSE SKELETON`
followed by an indented document outline. Each recipe's `version:` is
bumped (H-03): `recipes/spec-draft.yaml` to `1.0.2` and
`recipes/spec-write.yaml` to `1.0.3`.
*Acceptance:* `tests/specq` asserts neither file contains
`## 0. Document control`; that `recipes/templates/spec-skeleton.md`
does; and that each of the four recipes this unit touches carries a
`version:` greater than its value at this specification's base commit,
recorded in the test as a literal table.

### 6.4 Installed and drift-checked, like any manifest path

| ID | Requirement |
|---|---|
| **FR-007** | A fourth mechanical family: `recipes/<rest>`. |
| **FR-008** | `INSTALL.md` and its checker cover the new destination. |
| **FR-009** | ENS-GSP-INSTALL-001 FR-001/FR-008 are amended to match. |

**FR-007.** `install-manifest.txt` gains the line
`recipes/templates/spec-skeleton.md`, and `sync-goose-config --install`
installs every `recipes/<rest>` manifest line to
`$GOOSE_CONFIG_DIR/recipes/<rest>` — the installed recipes directory,
defaulting to `~/.config/goose/recipes`, the same tree `bin/gsp`
resolves the skeleton from (FR-003) — creating every intervening
directory. This is the first manifest family rooted at the Goose
configuration directory rather than at `$install_home`, and it is the
only family that changes: every `bin/`, `libexec/` and `skills/` line
installs to the destination and the mode it installs to today.

The installed skeleton is mode 644. `--install` backs up a differing
previous copy and records the skeleton in its provenance stamp the way
it does any other manifest path, and `--check` reports a missing or
hand-edited installed skeleton as a drift row and exits non-zero, under
ENS-GSP-INSTALL-001 FR-005's existing logic. Those are the behaviours
the implementing PR has to show. It should need no new code for them —
the existing `*.md` rule already yields 644 and the install loop, the
stamp and `--check` already treat any mapped path alike — but that is a
prediction about the cheapest implementation, not a constraint on it;
what is constrained is the mode and destination of every *other*
installed file, which must not move (ENS-WORKFLOW-001 §2.4).

The export direction is untouched (§0.5). `sync-goose-config:sync_file`
and `:213` copy and prune `*.yaml` only, so the installed copy can never
overwrite the authored one, and an installed-but-untracked template is
never deleted from the repository.
*Acceptance:* `tests/specq` asserts, against a fixture repository with
`GOOSE_CONFIG_DIR` and `GSP_INSTALL_HOME` both pointed into `$tmp` (the
seam `tests/install` already uses), that `sync-goose-config
--install` copies a manifest line `recipes/templates/x.md` to
`$GOOSE_CONFIG_DIR/recipes/templates/x.md` mode 644; that the same file
hand-edited in place makes `sync-goose-config --check` print a row
naming it and exit non-zero; that
`recipes/templates/spec-skeleton.md` appears in `install-manifest.txt`
and every `recipes/` manifest line names a file that exists; that a
plain export sync afterwards stages nothing for that path
(ENS-GSP-INSTALL-001 FR-009); and that the installed path and mode of
every `bin/`, `libexec/` and `skills/` manifest line are identical to
what the base commit's `sync-goose-config` produces from the same
fixture.

**FR-008.** `INSTALL.md`'s generated command block gains the
corresponding `install -Dm644 recipes/templates/spec-skeleton.md
~/.config/goose/recipes/templates/spec-skeleton.md` entry, wrapped the
way its `skills/` lines already are, and `tests/install`'s FR-008
checker learns the `recipes/` family, so that the block and the manifest
still cannot disagree: the checker accepts the new line, still rejects
it if its destination is wrong, and still accepts and rejects every
`bin/`, `libexec/` and `skills/` line exactly as it does today. This is
load-bearing rather than tidy-up: until the checker knows the family,
the new manifest line makes `tests/install` raise and the gate is
red (§2, §5). Which of the checker's derivations carries the new family
is the implementer's (ENS-WORKFLOW-001 §2.4).
*Acceptance:* `bash tests/run` passes with the extended checker, every
other `tests/install` case unchanged; and `tests/specq` asserts the
checker rejects a fixture `INSTALL.md` whose `recipes/` line names the
wrong destination.

**FR-009.** Because ENS-GSP-INSTALL-001 FR-001 states the destination
mapping as a closed list, and FR-008 states what `INSTALL.md` must
match, the implementing PR amends those two sentences in the same PR to
add this fourth family, bumps that document to `1.0.8`, and adds its
change file under `specs/changes/`. Its mode rule needs no amendment:
the existing `*.md` rule already yields the 644 this file wants
(FR-007). It adds no requirement there and changes no other sentence of
that document.
*Acceptance:* the amendment is in the implementing PR with its change
file; `gsp index check` reports `ok` with 0 warnings; and the diff to
ENS-GSP-INSTALL-001 touches only FR-001's family list, FR-008's covered
destinations, the `**Version:**` line and the `**History:**` line.

### 6.5 The research brief lists the simpler alternatives and the reuse

| ID | Requirement |
|---|---|
| **FR-010** | One new brief heading; it lists, it does not decide. |

**FR-010.** `recipes/spec-research.yaml`'s `prompt:` block gains one
heading, `## Simpler alternatives and reuse`, among the existing eight
(`recipes/spec-research.yaml:instructions`), and its `instructions:` block
gains a static paragraph saying what belongs under it. It carries three
lists and no verdict:

1. **Existing components, specifications or libraries that would carry
   most of the ask**, each with a `path:line` or a document id, and the
   part of the ask it would carry. This is the "search the codebase
   rather than reinvent" step, done once, with evidence, where the
   evidence is already being gathered.
2. **The do-nothing option and its cost** — what happens if nothing is
   built, stated as the cost currently being paid, not as an argument.
3. **Asks that name no consumer or observer** — each ask for which the
   research found no user, caller, test, report or reader that would
   notice the result. Listing one is not a recommendation to drop it.

The heading **lists; it does not decide.** The researcher does not
recommend an alternative, does not rank the three lists, and does not
reopen a decision the requester stated —
`recipes/spec-research.yaml:instructions` already forbids the last of these and
this heading does not weaken it. Where a list is empty the heading says
so in one line rather than being omitted, because an omitted heading and
an empty one are different facts and the drafter has to tell them apart.
This heading is the only source §6.1's `Alternatives considered` section
draws on: an alternative the brief did not name is not written into a
document by the drafter.

`recipes/spec-research.yaml`'s `version:` is bumped to `1.0.2` (H-03).
*Acceptance:* `tests/specq` asserts `recipes/spec-research.yaml` parses
as YAML; that its `prompt:` value contains the literal
`## Simpler alternatives and reuse`; that its `instructions:` value
names `do-nothing` and `consumer` or `observer`; that the phrase
`lists; it does not decide` appears; and that the heading sits inside
the `prompt:` block and not `instructions:`.

### 6.6 The reviewer's necessity-and-reuse check

| ID | Requirement |
|---|---|
| **FR-011** | A new check **f**, after check e, with three rows. |
| **FR-012** | "Should this exist" is not spec-review's to raise at all. |
| **FR-013** | The two sections are checked only on documents a PR adds. |
| **FR-014** | No new severity class, no budget change, no shape change. |

**FR-011.** `recipes/spec-review.yaml`'s `instructions:` block gains a
check **f. NECESSITY AND REUSE** immediately after check e
(`recipes/spec-review.yaml:instructions`), with these rows and no others:

1. **An added MUST that names no observer.** A new or changed MUST for
   which the document names no user, caller, test, report or reader
   that would notice whether it was obeyed is a **MINOR "remove"** — the
   same class and the same non-blocking effect as check d's
   unnecessary-detail finding. MINOR and not MAJOR because the document
   is not wrong, it is carrying something nobody consumes; and
   ENS-WORKFLOW-001 FR-004c keeps MINOR advisory, so this row can never
   buy a round or change a verdict. That reasoning is this document's:
   the recipe's row 1 states the class it produces and does not name the
   class it does not (FR-012).
2. **An added rule another specification or component already
   governs.** Reported under **check b, contradiction**, with both sides
   quoted one line each — the new clause and the existing clause or
   `path:line` — so the finding carries its own proof and the existing
   bundling rule (FR-004b, `recipes/spec-review.yaml:instructions`) applies
   unchanged. No new severity and no new finding class: duplication two
   documents can disagree about *is* a contradiction, and duplication
   they cannot is a MINOR "remove" under row 1. Because it is a check-b
   finding and check b's severity rules are untouched, this row **can**
   be graded BLOCKER or MAJOR and can therefore make a round `NOT
   READY` — the same effect the same evidence would have had before this
   unit existed, reached by the same rule. Row 2 is the one row of
   check f that can block; rows 1 and 3 cannot (FR-014).
3. **A document this PR creates that lacks either new section.** One
   line inside the single bundled record-keeping finding check e
   already produces, never a finding of its own. The line names which
   of the two sections is missing. A one-line
   `Alternatives considered: none credible - <why>` satisfies the
   Alternatives section and is not reported (FR-002).

`recipes/spec-review.yaml`'s `version:` is bumped to `2.5.0` (H-03): a
minor bump, because a check is added and none is removed or changed.
*Acceptance:* `tests/specq` asserts `recipes/spec-review.yaml` parses as
YAML; that its `instructions:` value holds a line beginning
`f. NECESSITY AND REUSE`; that `f.` appears after `e.` in the file; that
the block names `MINOR`, `remove` and `check b`; that checks `a.`
through `e.` are each still present with their text byte-identical to
this specification's base commit; and that `version:` reads `2.5.0`.

**FR-012.** Whether the feature should exist at all is no longer
`spec-review`'s to raise, in any form: not a `findings[]` entry, and —
this amendment's change — no longer an OWNER `decisions[]` entry
either. That question now belongs to ENS-GSP-SKEPTIC-001, the role run
once per PR head with the whole repository in view and none of the
review thread, so it is asked by a role not already persuaded by the
rounds that argued the PR to READY (ENS-GSP-SKEPTIC-001 §1, §2.3,
§5.3). Check f asks it no more.

**Before this amendment**, check f routed the question to at most one
OWNER `decisions[]` entry per round, conditioned on the research brief
having named a concrete alternative under §6.5's heading
(`recipes/spec-review.yaml:prompt`, the paragraph following row 3 at
this document's v1.0.3). **After it**, the implementing PR that carries
this amendment drops that routing — the `decisions[]` entry, the "at
most one per round" cap and the research-brief condition — from check
f entirely. It keeps, word for word, the one sentence every reader of
check f still needs: "Whether the feature should exist at all is never
a finding and is never graded." That sentence stays true on both sides
of the amendment — ENS-GSP-SKEPTIC-001 does not grade it either
(ENS-GSP-SKEPTIC-001 §5.12) — so it is the one clause this amendment
leaves standing rather than deletes.

Rows 1 through 3 of FR-011 are untouched by this amendment, and checks
a through e are untouched. This is a specification PR: it states what
the implementing PR drops; it does not itself edit
`recipes/spec-review.yaml` (ENS-GSP-FREEZE-001 guard 1).
*Acceptance:* `tests/specq` asserts that check f's block contains the
sentence "is never a finding and is never graded" (its exact wrap is
the implementer's) and contains none of `OWNER`, `decisions[]`,
`at most one` or `research brief` anywhere inside check f's own block;
that FR-011's three rows read byte-identical to this specification's
base commit; and that checks `a.` through `e.` are each still present
with their text byte-identical to this specification's base commit
(FR-011's existing assertion, unchanged).

**FR-013.** FR-011 row 3 applies to a document the PR under review
**creates** — a file the PR's own diff adds — and to no other. A
document that already existed in either corpus is never reported for
lacking either section, however it is amended
(OD-GSP-SPECQ-001-001). The storefront repository's `specs/README.md`
is not changed by this unit, and no document anywhere is required to be
back-filled.
*Acceptance:* `tests/specq` asserts the check-f block states the
distinction — that the check is on a document the PR creates, not on one
that already existed — and names `OD-GSP-SPECQ-001-001`.

**FR-014.** Check f adds no severity class, changes no budget and
changes no report shape. Specifically: the `response.json_schema` block
of `recipes/spec-review.yaml:response` is byte-identical before and after,
its `severity` enum included; the LENGTH BUDGET paragraph
(`recipes/spec-review.yaml:instructions`) is unchanged, so eight findings,
five lines each and 450 words still bound the round; the BUNDLING rule
is unchanged; and the ROUND BUDGET `- DECIDE` rule is unchanged.

What check f cannot do is introduce a *new* way for a finding to block.
Rows 1 and 3 can never change a verdict: row 1 is MINOR and row 3 rides
check e's record finding, both of which ENS-WORKFLOW-001 FR-004c keeps
advisory. Since FR-012's amendment check f produces no OWNER entry of
its own at all, so rows 1 through 3 are the whole of what it can
surface. Row 2 can change a verdict, because it is an
ordinary check-b contradiction and check b's severity rules are
untouched (FR-011 row 2) — the verdict rule that grades it is the
existing one, applied to evidence check f told the reviewer to look
for. This unit adds no severity class, no finding class and no verdict
value; it does not claim that nothing it surfaces can block.
*Acceptance:* `tests/specq` asserts the `response:` block of
`recipes/spec-review.yaml` is byte-identical to the base commit's and
still structurally matches
`recipes/schemas/review-response.schema.json` (the check
`tests/verdicts` already runs); and that the LENGTH BUDGET, BUNDLING and
ROUND BUDGET paragraphs are byte-identical to the base commit's.

### 6.7 The gate

| ID | Requirement |
|---|---|
| **FR-015** | A new `tests/specq`, offline, sourced by `tests/run`. |

**FR-015.** A new `tests/specq`, sourced by `tests/run` the way the
other suites are, so that `bash tests/run` runs it and a failure in it
fails the gate. It SHOULD sit beside `install` and `skill` in the run
order, the two suites that gate the same manifest and `INSTALL.md`
surfaces, but the gate's result does not depend on where it sits. It
runs offline: it makes no network request and no model call, and it
reaches the same result with `gh` and `goose` made to fail. How it is
kept offline is the implementer's (ENS-WORKFLOW-001 §2.4). It fails
when any of these is true:

1. `recipes/templates/spec-skeleton.md` is absent, or is not a line of
   `install-manifest.txt`, or a `recipes/` manifest line names a file
   that does not exist;
2. either of `recipes/spec-draft.yaml` and `recipes/spec-write.yaml`
   lacks a `skeleton` parameter declared `required`, or still contains
   `## 0. Document control`;
3. `recipes/spec-research.yaml`'s `prompt:` lacks
   `## Simpler alternatives and reuse`;
4. `recipes/spec-review.yaml`'s `instructions:` lacks a line beginning
   `f. NECESSITY AND REUSE`, or its `response:` block differs from the
   base commit's;
5. any of the four recipes fails to parse as YAML, or did not bump its
   `version:`;
6. any line of `recipes/templates/spec-skeleton.md` exceeds 80 columns
   (H-01) — the same sweep `tests/skill` already applies to the
   operator skill's files;
7. any of FR-021's six conditions holds. §6.8's cases live in this same
   suite and under this same offline rule; FR-021 lists them rather
   than restating them here.

A false positive has one escape hatch and it is not a suppression list:
the recipe or the skeleton is rewritten so it no longer carries the
thing the check names.
*Acceptance:* the cases above, each driven by a throwaway copy of
`recipes/` carrying exactly one injected fault and leaving the real tree
unmodified — a deleted skeleton, a manifest line naming a missing file,
a `skeleton` parameter marked optional, a re-embedded
`## 0. Document control` block, a `prompt:` with the research heading
removed, an `instructions:` with check f removed, an unbumped
`version:`, an 81-column line — and each asserted to fail; plus one case
asserting the real `recipes/` tree passes every check.

### 6.8 The owner-facing comprehension paraphrase

| ID | Requirement |
|---|---|
| **FR-016** | One recipe: the document alone, no tools, economy rung. |
| **FR-017** | `gsp paraphrase <pr\|spec>` writes one file, prints it. |
| **FR-018** | It makes no GitHub write, so it is never a round. |
| **FR-019** | The checking-role rung filter applies once it exists. |
| **FR-020** | Four discovery surfaces carry the command, one row each. |
| **FR-021** | `tests/specq` proves it packless, written and silent. |

**FR-016.** `recipes/spec-paraphrase.yaml` is added at `version: 1.0.0`,
and it is the only recipe this unit adds. These properties are
requirements; the recipe's prose is the implementer's
(ENS-WORKFLOW-001 §2.4).

1. **The document and nothing else.** Exactly one parameter,
   `document`, `input_type: string`, `requirement: required`, carrying
   the whole text of the document untruncated. It is interpolated in
   `prompt:` as `{{ document | indent(2) }}` and never in
   `instructions:` (ENS-GSP-HYG-001 FR-006; the indent because goose
   renders parameters before parsing the YAML, §2). The recipe declares
   no `reading` parameter, no `constitution`, no `decisions`, no
   `brief` and no `pr`; it does not cite `gsp reading pack`; and it is
   not added to `tests/run`'s closed list of recipes that must.
2. **No tools.** `extensions: []`, the form `recipes/crosscheck.yaml:extensions`
   and `recipes/specscan.yaml:extensions` already take. A paraphraser that can
   read the repository is no longer reading the document alone, and one
   that can write is not read-only; the empty list removes both
   capabilities instead of forbidding them in prose. A top-level
   `extensions:` key is present either way, which ENS-GSP-HYG-001
   FR-003 requires of every recipe.
3. **Economy tier on the checking vendor.**
   `goose_provider: chatgpt_codex`, `goose_model: gpt-5.6-luna`,
   `temperature: 0.0` — `"tier": "ECONOMY"` and
   `"served_on_plan": true` at `libexec/models.json`, which is
   what `libexec/gsp-recipe-lint:check_description` requires of a pin. The
   `description:` names no model or provider other than this pin
   (ENS-GSP-HYG-001 FR-004).
4. **Four output headings, in this order, and no verdict.**
   `What this requires`, `What it says exists today`,
   `Sections I could not paraphrase`, `Undefined project-specific
   terms`. The recipe carries no `response:` block: `bin/gsp:1419-1424`
   is a closed list of the four recipes whose output is parsed as
   verdict JSON, this is not one of them, and so the output is prose
   that reaches none of ENS-GSP-VERD-001's extraction path (FR-014).
5. **A section that cannot be paraphrased is the finding.** The third
   heading is not an apology. The recipe states that a section the
   reader cannot restate is reported there rather than skipped or
   guessed at, and that an empty heading is written as one line saying
   so rather than omitted — the same rule FR-010 gives the research
   brief, for the same reason: an omitted heading and an empty one are
   different facts.
6. **Only project-specific terms.** The recipe states that the reader
   knows software and does not know this project, so a term belongs
   under the fourth heading only when it is specific to this project —
   a document id, a path, a command, a role name, a repository noun —
   and never because it is a term of art the reader could look up.
7. **Three phrases it may not contain.** `tests/run` fails the gate
   on any recipe matching `Open the exact range with`,
   `read line RANGES not whole files` or
   `Read the specification end to end`. The third is the natural way to
   word this recipe's own instruction, so it is named here: the
   instruction is worded some other way.

The recipe needs no `install-manifest.txt` line. It is a `*.yaml` under
`recipes/`, so `libexec/gsp-recipe-sync:recipes_in` plans it and
`sync-goose-config:sync_file`/`sync-goose-config` export it, exactly as they do the other
29 (§2) — which is why only the non-YAML skeleton needs the manifest
route FR-007 builds.
*Acceptance:* `tests/specq` asserts the file parses as YAML; that
`parameters[]` holds exactly one entry, `key: document` with
`requirement: required`; that the file contains neither `key: reading`
nor a `response:` key; that `extensions:` is the empty list; that
`goose_provider` and `goose_model` read `chatgpt_codex` and
`gpt-5.6-luna`; that `{{ document | indent(2) }}` appears in the
`prompt:` value and `{{` appears nowhere in the `instructions:` value;
that the four headings of item 4 appear in the stated order; that the
file matches none of item 7's three phrases; that
`gsp-recipe-lint --recipes recipes --registry libexec/models.json`
exits 0 reporting 30 clean recipes; and that no line exceeds 80 columns
(H-01).

**FR-017.** `gsp paraphrase <pr|spec>` is a new top-level command of
`bin/gsp`, and the following are requirements of it.

1. **It resolves exactly one document.** A numeric argument is a PR:
   the document is `gh pr view <pr> --json files` filtered through
   `governing_specs` (`bin/gsp:governing_specs`), first match — the same
   resolution `bin/gsp` and `bin/gsp:skeptic_fix_round` already perform. A
   non-numeric argument is a path or a document id, resolved by
   `resolve_spec` (`bin/gsp:resolve_spec`). A PR whose diff touches no
   specification, and an argument that resolves to nothing, each exit
   non-zero saying which, before anything is written.
2. **It writes `$GSP_CACHE/paraphrase-<id>.md` and prints that path.**
   `<id>` is the document's own `**Specification ID:**` as
   `spec_id_of` reads it (`bin/gsp:spec_id_of`), lower-cased with every
   run of non-alphanumerics collapsed to a single `-` — the slug rule
   `bin/gsp` already uses — so the same document reached
   through its PR and through its path writes one file
   (OD-GSP-SPECQ-001-005). A document that states no id falls back to
   `pr<N>` for the PR form and to the file's base name for the other.
   `CACHE` is `${GSP_CACHE:-$HOME/.cache/gsp}` (`bin/gsp`).
3. **The wrapper writes the file; the agent cannot.** The lane captures
   the run's output to that path, the way `gsp verify` captures to
   `$CACHE/verify-<doc>.md` (`bin/gsp`). The recipe has no tools
   (FR-016 item 2) and therefore no `outfile` parameter: `gsp
   research`'s shape, where the model writes its own file
   (`bin/gsp:asbuilt_lib`), is neither available here nor wanted (§4). This is
   the house asymmetry `bin/gsp:classify_out` already states for reviews
   — the agent reports, the wrapper writes.
4. **A run that produces nothing fails loudly.** An empty or missing
   file exits non-zero naming the path, the way `bin/gsp:asbuilt_lib` already
   does for the research brief. A document too large for the pin's
   context fails as a context failure through the existing ladder
   classification and writes no file, so a truncated paraphrase is
   never left behind looking complete.
5. **Opt-in and manual.** Nothing in `bin/gsp` calls it. It is not a
   step of `define`, `specnew`, `specreview`, `specloop`, `feature`,
   `review` or `loop`; it is not a `gsp ready` condition; and no gate
   runs it.

*Acceptance:* `tests/specq` asserts, with `goose` replaced by a shim
that records its argv and answers with fixture prose and `gh` replaced
by a shim that logs every call, that `gsp paraphrase <spec>` on a
fixture document writes `$GSP_CACHE/paraphrase-<id>.md`, prints that
path on stdout, and passes `document` as a parameter whose value
contains a line of that document; that `gsp paraphrase <pr>` resolves
the same document from a shimmed `--json files` list and writes the
same path; that a PR whose file list names no specification exits
non-zero and writes nothing; and that an empty shim answer exits
non-zero naming the path.

**FR-018.** `gsp paraphrase` makes no GitHub write. It calls no
`gh pr comment`, no `gh pr review`, no writing `gh api`, and no
`libexec/gsp-review-io post`; the only `gh` call it may make at all is
FR-017 item 1's read-only `gh pr view --json files`.

It is therefore not a review round. A round is published by
`post_review` through `bin/gsp:post_review` under `GSP_MARK` (`bin/gsp:classify_out`)
and counted from the PR by `review_rounds_posted`
(`bin/gsp:classify_out`) and `rounds_done` (`bin/gsp:rounds_done`); a
command that writes nothing to the PR is invisible to all three.
ENS-WORKFLOW-001 FR-012's round budget is unchanged, FR-013's report
shape is unchanged, and no `findings[]`, `decisions[]`, severity or
verdict is produced (FR-014). The paraphrase is advice the owner reads
before merging: it grades nothing, it cannot make a PR `NOT READY`,
and nothing reads it back. This is also why the unit stays inside
H-06 — a command that never touches the review surface adds no
behaviour visible to ENS-WORKFLOW-001 and redefines none of it.
*Acceptance:* `tests/specq` asserts, with `gh` shimmed to log every
call (the `GH_CALLS` shape `tests/continuity` uses), that a
`gsp paraphrase` run logs no `gh` call other than `pr view`, and in
particular no `pr comment`, no `pr review` and no `api`; that the run
leaves no round file, case file or outbox entry under `$GSP_CACHE`,
only the paraphrase file; and that the document-argument form still
writes its file with `gh` made to fail entirely.

**FR-019.** Once ENS-GSP-INDEP-001 is present in this repository,
`spec-paraphrase` is one of its FR-008 checking roles, so FR-009's rung
filter applies to it and the paraphraser is never a model of the family
that authored the branch under work. Until that unit is merged,
`gsp paraphrase` runs on its recipe pin (FR-016 item 3) and no filter
is applied.

That conditional is stated rather than assumed, because the two
documents disagree today: ENS-GSP-INDEP-001 FR-008's checking-role list
is **closed**, does not name `spec-paraphrase`, and requires that for
any other recipe the filter be a no-op with no ledger or registry
lookup at all (§2). The reconciliation is ordered rather than argued —
whichever of the two implementing PRs lands second carries the one-line
amendment adding `spec-paraphrase` to that list, with its change file
and that document's own version bump. If ENS-GSP-INDEP-001 is not
merged when this unit's implementing PR is built, that PR carries no
such amendment, FR-019's first paragraph's second sentence is the whole
behaviour, and the disagreement is recorded here rather than resolved.
No other sentence of either document moves.
*Acceptance:* `tests/specq` asserts the conditional and never the
filter: that `gsp paraphrase` completes on its recipe pin, with no
ledger or registry lookup, in a tree whose `bin/gsp` carries no
checking-role filter. The implementing PR's body states which of the
two cases applied and links the amendment when one was owed. The
filter's own behaviour is ENS-GSP-INDEP-001's to test
(its FR-008..FR-011) and is never re-tested here.

**FR-020.** The command is discoverable on four surfaces, one row each,
and no surface gains anything else:

1. **`bin/gsp`'s usage table.** `SUBCMD_USAGE[paraphrase]`
   (`bin/gsp`), its first line beginning `usage: gsp paraphrase`,
   and `subcmd_help paraphrase "${1:-}"` as the subcommand's first
   statement — before any cache write, `gh` call or model call
   (`bin/gsp`).
2. **`gsp help`.** One row beside `gsp verify`'s (`bin/gsp:resolve_spec_by_id`),
   naming the `<pr|spec>` argument form, that the output is a file
   under `$GSP_CACHE`, and that nothing is posted.
3. **`docs/REFERENCE.md`.** One line in the `## Commands` block beside
   `gsp verify`'s (`docs/REFERENCE.md:#why-this-way-round-revised-2026-08-28`).
4. **The operator skill.** One row in
   `skills/gsp-operator/references/pointers.md`'s "Read it from"
   table, pointing the owner's plain-language read of a document at
   `gsp paraphrase <pr|spec>`. It carries no flag, default or value of
   its own (ENS-GSP-SKILL-001 FR-003), and `SKILL.md`'s step list
   gains nothing: the command is opt-in, and a step would make it
   procedure (§0.2).

*Acceptance:* `tests/specq` asserts each of the four surfaces by
literal; and `paraphrase` is added to `tests/prguard`'s `PG_CMDS`
(`tests/prguard`), whose own comment makes the list the
completeness check for a PR-taking subcommand — so `-h`/`--help`
printing `usage: gsp paraphrase` with nothing written under
`$GSP_CACHE`, and a non-numeric argument exiting non-zero having
written nothing, are both gated there. The non-numeric case passes
because FR-017 item 1 resolves the argument, and fails to, before
anything is written.

**FR-021.** `tests/specq` carries the paraphrase cases under the same
rule FR-015 sets for the rest of the suite: offline, no network request
and no model call, the same result with `gh` and `goose` made to fail.
It fails when any of these is true:

1. `recipes/spec-paraphrase.yaml` is absent; declares a `reading`
   parameter; declares any parameter other than `document`; carries a
   non-empty `extensions:`; carries a `response:` block; or pins
   anything other than `chatgpt_codex`/`gpt-5.6-luna`;
2. a `gsp paraphrase` run passes any `--params` other than `document`,
   or passes a `document` value that is not the resolved document's own
   text;
3. that run writes no file at `$GSP_CACHE/paraphrase-<id>.md`, or does
   not print that path;
4. that run's shimmed `gh` log carries any call other than `pr view` —
   in particular any `pr comment`, `pr review` or `api` call;
5. `recipes/spec-paraphrase.yaml` matches one of `tests/run`'s
   three forbidden phrases, or any of its lines exceeds 80 columns;
6. any of FR-020's four surfaces lacks its row.

*Acceptance:* the cases above, each driven by a throwaway copy of
`recipes/` and a throwaway `$GSP_CACHE` carrying exactly one injected
fault and leaving the real tree unmodified — a deleted recipe, an added
`reading` parameter, a non-empty `extensions:`, a `response:` block, a
foreign pin, a shim that records a `gh pr comment`, a usage table with
the row removed, an 81-column line — and each asserted to fail; plus
one case asserting the real tree passes every check.

### 6.9 `resolve_spec` finds an id across every worktree, honestly

| ID | Requirement |
|---|---|
| **FR-022** | An id is found by header in every worktree; branch first. |
| **FR-023** | A path's search order is unchanged; branch affects ids only. |
| **FR-024** | The failure message names only places searched, each once. |
| **FR-025** | A resolution failure writes exactly one `incidents.log` row. |

**FR-022.** `resolve_spec` takes an optional second argument, a branch
name: `resolve_spec <path|id> [branch]`. When the first argument is a
document id — the same shape the existing index lookup already tests,
`${1,,} == ens-*` (`bin/gsp:goose_run`) — resolution is no longer limited to
$MAIN's prebuilt index. For every git worktree `$MAIN` has registered
(`git -C "$MAIN" worktree list --porcelain`, which already lists $MAIN
itself as its own first entry), `resolve_spec` finds the specification
document under that worktree whose own header states the id — the
same header `spec_id_of` (`bin/gsp:spec_id_of`) already reads,
`**Specification ID:**` or `**Document ID:**` — and returns the first
such match in this order:

1. If a branch was named and a worktree is registered on it, that
   worktree is searched first.
2. Then every other registered worktree, in the order `git worktree
   list` reports them (which places $MAIN first, unless a named
   branch's worktree already took that slot).

The first id match in that order wins, deterministically: an id
present in two or more registered worktrees resolves to the same one
for the same arguments, every time. `gsp specpr <spec> <branch>
"<change>"` (`bin/gsp:7713-7722`) is the one call site that passes a
branch: it already binds `br=$2` before it resolves the spec, so it
passes that value straight through — `resolve_spec "$spec" "$br"` in
place of today's `resolve_spec "$spec"`. Every other call site (`gsp
spec`, `spec get`, `spec path`, `verify`, `paraphrase`, `body`,
`build`, `feature`) passes no second argument, and its resolution,
whether by id or by path, is unaffected (§4, "give every caller a
branch argument" rejected).
*Acceptance:* `tests/specq` asserts, against a fixture whose `$MAIN`
checkout holds no document stating a given id and whose one other
registered worktree does, that `resolve_spec <id>` with no branch
argument returns that worktree's path; against a second fixture where
two registered worktrees both hold a document stating the same id,
that `resolve_spec <id> <branch-of-the-second>` returns the second
worktree's path though `git worktree list` reports the first one
first, and that the same call with no branch argument returns the
first worktree's path on a repeated run.

**FR-023.** A path argument's search order is unchanged: as given,
under `$ORIGPWD`, under `$MAIN`, then every registered worktree joined
to the same relative path (`bin/gsp:goose_run`, `bin/gsp:goose_run`) — the
order FR-022 does not touch. A branch argument passed to
`resolve_spec` has no effect on a path argument's resolution or order;
it is consulted only when the first argument is read as a document id
(FR-022).
*Acceptance:* `tests/specq` asserts, against a fixture where
`$ORIGPWD`, `$MAIN` and a registered worktree each hold a different
file at the same relative path, that `resolve_spec <path>` returns the
`$ORIGPWD` copy both with and without a trailing branch argument.

**FR-024.** `resolve_spec`'s failure message names each place it
actually searched exactly once, and states whether the argument was
read as a document id or as a path, before the `it is not on
origin/$base either` observation it already carries (`bin/gsp:3989-3996`):

- For a path argument, the places are "as given", `$ORIGPWD`, `$MAIN`
  and "every registered worktree". `$ORIGPWD` and `$MAIN` are two
  places and both are named, each once, when they differ; when the
  operator runs from $MAIN itself they are the same directory, one
  place searched, not two, so only one of the two labels is named.
  The index is never tried for a path and is never named.
- For a document id, the places are the named branch's worktree, when
  one was given, then every registered worktree's own documents, in
  FR-022's order. "As given", `$ORIGPWD` and `$MAIN`-as-a-literal-path
  are never named, because they are never tried for an id.

Today's message names "as given, under $ORIGPWD, under $MAIN … and
every registered worktree" unconditionally on the argument's shape
(§2); that is the misreport this item corrects.
*Acceptance:* `tests/specq` asserts, against a fixture run with
`$ORIGPWD` equal to `$MAIN`, that an unresolvable path argument's
message never names both "$ORIGPWD" and "$MAIN" as separate places;
that an unresolvable id argument's message states it was read as a
document id and never claims "as given" or "$ORIGPWD" were tried; and
that an unresolvable path argument's message states it was read as a
path and never claims the id-only places were tried.

**FR-025.** Every exit `resolve_spec` takes through `die` — the
"exists on origin/$base but in no checkout" branch and the final
"cannot read spec" branch (`bin/gsp:goose_run`) — first writes exactly
one row to `incidents.log` through the existing `incident()` helper
(`bin/gsp`), the same tab-separated shape every other incident
uses: kind `spec`, subject the argument as given (with the branch name
appended when one was named), result `unresolved`, and a detail
carrying the same places FR-024's message names and whether the
argument was read as an id or a path. Exactly one row per failing
`resolve_spec` invocation, never one per place tried (§4), so a caller
that retries the same unresolvable argument is not disguised as a
storm of distinct incidents. The row is written before `die`'s own
`exit 1` (`bin/gsp`) ends the process.

This makes an unresolved spec a visible incident to `gsp incidents`
and to retro and metrics, the way a quota halt, a gate failure or a
round-cap override already are (§2), rather than a message only the
operator who triggered it ever reads.
*Acceptance:* `tests/specq` asserts, against a fixture call to
`resolve_spec` with an argument that resolves nowhere, that
`incidents.log` gains exactly one new row with kind `spec` and result
`unresolved`, that the row's detail distinguishes the id and the path
case per FR-024, and that the command's own exit status is non-zero.

### 6.11 A comprehension-first trial round, gated and measured

| ID | Requirement |
|---|---|
| **FR-026** | One variable, off by default; no second way to turn it on. |
| **FR-027** | `specreview`'s pre-round-1 call to `gsp paraphrase`. |
| **FR-028** | No GitHub write, no round, at most one call per document. |
| **FR-029** | The keep-or-remove measure, stated and sourced. |

**FR-026.** `GSP_SPECQ_COMPREHENSION_FIRST` is the one variable. Unset
or any value other than `1` is off, which is the default; `1` is on.
There is no flag, no profile default and no second variable that turns
the step on — a profile that wants it sets this one, the same way
every other `GSP_*` trial seam in this corpus is read (`GSP_SKEPTIC`,
`GSP_RETRO`). This unit sets no default for it anywhere, the same
omission ENS-WORKFLOW-001 §2.4's freeze guards state for themselves:
off is silence, not a value written here.
*Acceptance:* `tests/specq` asserts that `gsp specreview <pr>` with
the variable unset, and with it set to `0` or any non-`1` string,
never calls `gsp paraphrase` and behaves byte-identically to this
specification's base commit; and that setting it to `1` is the only
value that enables FR-027's step.

**FR-027.** The `specreview)` arm of `bin/gsp` (`bin/gsp` at
this specification's base commit), before its `exec "$0" review "$@"`,
calls `gsp paraphrase <pr>` exactly once when both are true:
`GSP_SPECQ_COMPREHENSION_FIRST=1`, and the document FR-017 item 1
resolves for this PR has no existing
`$GSP_CACHE/paraphrase-<id>.md` (FR-017 item 2; OD-GSP-SPECQ-001-005).
When it runs, `specreview` prints the paraphrase's path and a line
naming the next step — fix what it found with `gsp specpr`, or re-run
`gsp specreview <pr>` to proceed — and exits 0 without entering the
review arm. When either condition is false, `specreview` execs
`review` exactly as it does today, with no added call and no added
delay.

This is round 1's step and no other round's: by round 2 the file FR-027
checks for already exists from round 1's own write, so the check never
fires again for the same document. It is a call to the existing `gsp
paraphrase <pr>` command, not a second recipe and not a change to
`recipes/spec-paraphrase.yaml` — FR-016 through FR-021 govern the call
exactly as they govern an operator's own manual one (§3).
*Acceptance:* `tests/specq` asserts, with `goose` and `gh` shimmed,
that `gsp specreview <pr>` under `GSP_SPECQ_COMPREHENSION_FIRST=1` on a
PR whose document has no paraphrase file calls `gsp paraphrase <pr>`
once, writes the same `$GSP_CACHE/paraphrase-<id>.md` FR-017 defines,
prints its path, and makes no further `goose` call in that invocation;
that a second `gsp specreview <pr>` call against the same fixture,
paraphrase file now present, makes no `gsp paraphrase` call and reaches
the `review` exec; and that `review`'s own round-1 invocation runs with
no change to its arguments either way.

**FR-028.** The step FR-027 adds inherits FR-018's guarantees without
restating them: it is a call to `gsp paraphrase`, so it makes no
GitHub write beyond `gh pr view --json files`, publishes nothing
through `post_review`, and is counted as a round by neither
`review_rounds_posted` nor `rounds_done` (§0.2, FR-018). Combined with
FR-027's existence check, a single document receives at most one
`gsp paraphrase` call across its whole PR lifetime under this step,
regardless of how many times `gsp specreview` or `gsp specloop` is run
against it — the one-extra-call bound the owner's request states.
*Acceptance:* `tests/specq` asserts, with `gh` shimmed to log every
call, that a full `specreview` → fix → `specreview` cycle under the
flag logs no `gh` call from the comprehension step beyond `pr view`,
and that `GSP_CACHE` gains no round file, case file or outbox entry
from it — the same assertion FR-018 already makes, run again at this
new call site.

**FR-029.** The measure that decides whether this trial is kept is the
mean of `C1`, ENS-GSP-METRICS-001 Family C's "rounds to READY"
figure, computed separately over the 20 spec PRs (head branch
`spec/*`) that reached READY immediately before
`GSP_SPECQ_COMPREHENSION_FIRST=1` was first set in the operating
profile, and the 20 that reach READY after. Both are read from the
same source `C1` already is — `case/pr<N>.json` and the round files
beside it — never from `usage_ledger`, which ENS-GSP-TELE-001 §2 shows
cannot carry a per-PR round count. If the after-mean is not lower than
the before-mean, the variable, FR-027's call site and this section are
removed in a follow-up specpr; `recipes/spec-paraphrase.yaml` and `gsp
paraphrase` are not touched by that removal, because they are
§6.8's, not §6.11's. This figure is not asserted by `tests/specq`: like
§8's fourth figure, it is a retro measure, taken once the PRs exist, not
a fact the gate can check before they do.
*Acceptance:* the implementing PR's body names the before-window and
the after-window's first and last spec PR numbers once both are
available, or states that fewer than 20 had reached READY yet and gives
the count so far; no `tests/specq` case asserts this requirement, the
same distinction §5 already draws between a gate-checked fact and one
only a later retro can answer (§5, "no test can grade sincerity").

### 6.12 Implementing-PR hand-off

Every obligation this document places on the implementing PR's body:

| Requirement | PR-body evidence |
|---|---|
| §6.1 FR-002 | The merge resolution, line by differing line. |
| §6.1 FR-002 | That -003's row was carried through unchanged. |
| §6.3 FR-006 | The four `version:` values, before and after. |
| §6.4 FR-007 | No other installed file's destination or mode moved. |
| §6.4 FR-007 | The `--check` drift row for a hand-edited copy. |
| §6.4 FR-008 | That `tests/install`'s other cases pass, unchanged. |
| §6.4 FR-009 | The ENS-GSP-INSTALL-001 v1.0.8 amendment and its file. |
| §6.6 FR-014 | The `cmp` result for the `response:` block. |
| §6.6 FR-014 | The `cmp` result for the three budget paragraphs. |
| §6.7 FR-015 | The `tests/specq` check count; `tests/run` exits 0. |
| §6.8 FR-016 | The lint line, reading 30 recipe(s) clean. |
| §6.8 FR-017 | The printed path, and the file's four headings. |
| §6.8 FR-018 | The shimmed `gh` log for a paraphrase run. |
| §6.8 FR-019 | Which of the two cases applied; the amendment if owed. |
| §6.8 FR-020 | The four discovery rows, quoted. |
| §6.8 FR-021 | The `tests/specq` paraphrase case count. |
| §6.9 FR-022 | The fixture proving the named branch's worktree wins. |
| §6.9 FR-023 | That a branch argument leaves a path resolution unchanged. |
| §6.9 FR-024 | The id-case and path-case failure messages, quoted. |
| §6.9 FR-025 | The new `incidents.log` row, quoted. |
| §6.11 FR-026 | The off-by-default behaviour, unset and `0`. |
| §6.11 FR-027 | The pre-round-1 call and the round-2-skips-it fixture. |
| §6.11 FR-028 | The `gh` log showing at most one call per document. |
| §6.11 FR-029 | Which window is available yet, named by PR number. |
| §8 | The first five figures, on the PR's head; the sixth, later. |

## 7. Non-goals

- Any change to what `gsp` does: no lane, no verdict value, no round
  count, no severity class, no report shape, and no change to the rule
  that computes a verdict from the findings it is given (§0.2, FR-014).
  Check f can still surface a check-b contradiction that blocks, under
  the existing rule (FR-011 row 2).
- A second template, or a general include mechanism for recipes. One
  file, one parameter (§0.5).
- Back-filling `Alternatives considered` or `Risks and failure modes`
  into any existing document in either corpus (FR-013,
  OD-GSP-SPECQ-001-001).
- Changing the storefront repository's `specs/README.md`
  (OD-GSP-SPECQ-001-001).
- Teaching `libexec/gsp-recipe-sync` about non-YAML files (§3, §4).
- Teaching `sync-goose-config`'s export direction about
  `recipes/templates/` (§0.5, FR-007).
- Correcting the skeleton's `### 0.5 Version history` row
  (OD-GSP-SPECQ-001-003) or `recipes/spec-write.yaml:instructions`'s path
  rule (OD-GSP-SPECQ-001-004). Both are recorded in §0.4 and left to
  the owner.
- A skeleton for amendments. `recipes/spec-author.yaml` amends existing
  documents and carries no skeleton to merge (§3).
- Grading whether a feature should exist, in any round, under any
  severity (§0.3, FR-012).
- Any change to `libexec/gsp-recipe-lint` or its FR-006 exception list.
  FR-005 works inside the existing rule rather than widening it.
- Posting the paraphrase anywhere, or reading it back. It is never a
  review round, never a finding, never a `decisions[]` entry and never
  a verdict input (FR-018; ENS-WORKFLOW-001 FR-012, FR-013).
- Making the paraphrase mandatory outside the §6.11 trial: no step of
  `define`, `specnew`, `specloop`, `feature` or `loop`, no `gsp ready`
  condition, no gate that runs it (FR-017 item 5, FR-026, §4). Inside
  the trial it is exactly one `specreview` step, off by default.
- Amending ENS-GSP-INDEP-001 unconditionally, or testing its rung
  filter here. FR-019 states a conditional and an order, and nothing
  else (§3).
- Grading a paraphrase's fidelity, or deriving any number from it
  beyond §8's fourth figure, which counts that the read exists.
- Any change to `resolve_spec`'s behaviour for a path argument, or a
  branch argument on any call site other than `gsp specpr` (§6.9,
  FR-022, FR-023).
- Changing `gsp paraphrase` or `recipes/spec-paraphrase.yaml` themselves
  (FR-016–FR-021). §6.11 adds a new caller; it changes neither the
  command nor the recipe it calls.
- A second model call to compare the paraphrase against the document.
  The comparison FR-027 relies on is the paraphrase's own third and
  fourth headings, already produced by the one call FR-028 bounds (§4).

## 8. Success metric

Six countable figures, each measured on the implementing PR's head and
stated in its body — the sixth on the §6.11 trial's own schedule,
never on this PR's:

- **Copies of the skeleton in the repository.** Before: 2
  (`recipes/spec-draft.yaml:instructions`,
  `recipes/spec-write.yaml:instructions`), differing in 10 of 21 rows.
  Target: 1, with a gate that fails on a second (FR-006, FR-015).
- **Prompts in the drafting sequence that ask for a rejected
  alternative, a failure mode, or an existing component that would do
  the job.** Before: 0 across all 29 recipes (§2). Target: 3 — the
  research heading (FR-010) and the skeleton's two sections (FR-002) —
  each asserted by `tests/specq`.
- **New documents a PR creates that can lack either section without
  anything saying so.** Before: all of them; the reviewer is told not to
  look (`recipes/spec-review.yaml:instructions`). Target: 0, via one line in
  the record finding check e already produces (FR-011 row 3).
- **Steps in the sequence that read a finished document with no reading
  pack and no context beyond the document.** Before: 0 — every recipe
  that reads a document compares it against something else, and every
  checking role is handed a pack (§2). Target: 1, asserted by
  `tests/specq` as a recipe with exactly one `document` parameter, no
  `reading` parameter and `extensions: []` (FR-016, FR-021).
- **`resolve_spec` calls on a document id that exists only inside an
  unmerged, registered worktree.** Before: 0 resolve, because the
  worktree loop tests a literal path and an id never is one (§2).
  Target: resolves in FR-022's deterministic order, every time,
  asserted by `tests/specq`'s fixtures (FR-022, FR-025).
- **Mean rounds to READY for spec PRs, with the trial on against with
  it off.** Before: not measured as its own figure — ENS-GSP-METRICS-001
  `C1` exists but is not split by the flag's own before/after windows.
  Target: the after-mean (20 spec PRs) lower than the before-mean (20
  spec PRs), per FR-029; if it is not, FR-026 through FR-029 are removed
  (OD-GSP-SPECQ-001-006).

The first, third, fourth and fifth are exact and asserted by
`tests/specq`. The second counts prompts, not sincerity. The sixth is
read once 20 spec PRs exist on each side of the flag, never asserted by
`tests/specq` (§6.11 FR-029).

Deliberately not a metric: whether the alternatives a document records
are the real ones, and whether the risks it names are the ones that
materialise. A one-line `Alternatives considered: none credible - <why>`
is permitted by FR-002 and no test can grade whether it was earned (§5).
Nor is a paraphrase's fidelity a metric: the fourth figure counts that
the read exists, never that its restatement was right, and nothing
consumes the file to check (FR-018, §5).
The honest statement is that the gate measures whether the question was
*asked*; only a later retro — reading rounds in which a reviewer cited
an alternative the brief listed, and merges the owner made after
reading a paraphrase — can measure whether it was answered.

## 9. Acceptance

This specification is satisfied when:

1. Every requirement in §6 has a case in a new `tests/specq`, sourced
   by `tests/run` the way `install` and `skill` are, running offline —
   no network request, no model call, the same result with `gh` and
   `goose` made to fail (FR-015) — except FR-029, which §6.11 and §8
   both state is a retro measure, never a gate case.
2. `env -i HOME=<home> PATH=<path> bash tests/run` exits 0.
3. Every recipe under `recipes/` still parses as YAML, and
   `gsp-recipe-lint --recipes recipes --registry libexec/models.json`
   still reports every recipe clean — 30 after this unit, 29 today
   (§2).
4. No line added or modified exceeds 80 columns,
   `recipes/templates/spec-skeleton.md` and
   `recipes/spec-paraphrase.yaml` included (H-01, FR-015, FR-021).
5. No file's execute mode changes: this unit adds no executable script,
   and `recipes/templates/spec-skeleton.md` and
   `recipes/spec-paraphrase.yaml` are each added 644 (H-01).
6. All four recipes this unit touches have bumped `version:` (H-03;
   FR-006, FR-010, FR-011), and the fifth —
   `recipes/spec-paraphrase.yaml` — is added at `version: 1.0.0`
   (FR-016).
7. The PR carries no secret, key or token (H-04); `.gitignore` is
   unchanged or only extended.
8. `gsp index check` reports `ok` with 0 warnings and resolves
   ENS-GSP-SPECQ-001 to this path.
9. The ENS-GSP-INSTALL-001 v1.0.8 amendment of FR-009 is in the same
   PR, with its change file, and changes no sentence of that document
   other than FR-001's destination-family list and FR-008's covered
   destinations — its mode rule is unchanged, the existing `*.md` rule
   already yielding 644 (FR-007).
10. `sync-goose-config --check` reports a drift row for a hand-edited
    installed skeleton, and a plain export sync after `--install`
    stages nothing for that path (FR-007).
11. `gsp paraphrase` resolves a document from either a PR number or a
    path, writes `$GSP_CACHE/paraphrase-<id>.md`, prints that path, and
    makes no GitHub write other than `gh pr view --json files` —
    asserted offline with `gh` and `goose` shimmed (FR-017, FR-018,
    FR-021).
12. `recipes/spec-paraphrase.yaml` declares one `document` parameter,
    no `reading` parameter, `extensions: []` and no `response:` block,
    and pins `chatgpt_codex`/`gpt-5.6-luna`; and each of FR-020's four
    discovery surfaces carries its row (FR-016, FR-020).
13. The implementing PR states which of FR-019's two cases applied, and
    carries the ENS-GSP-INDEP-001 FR-008 amendment with its change file
    if and only if that unit was merged first (FR-019).
14. This specification PR and its implementing PR are never
    self-merged (H-05, ENS-WORKFLOW-001 §5).
15. `resolve_spec` resolves a document id through every registered
    worktree's own documents, preferring a named branch's worktree
    first, in a deterministic order; a path argument's order and a
    branch argument's effect on it are unchanged; an unresolvable
    argument's message names each place searched once and states
    whether it was read as an id or a path; and exactly one
    `incidents.log` row is written before `resolve_spec` exits
    non-zero (FR-022, FR-023, FR-024, FR-025).
16. `GSP_SPECQ_COMPREHENSION_FIRST` is off by default, and `gsp
    specreview` is byte-identical to this specification's base commit
    whenever it is unset or not `1` (FR-026).
17. When it is `1`, `gsp specreview`'s first call on a document calls
    `gsp paraphrase` exactly once, never again for the same document,
    makes no GitHub write beyond `gh pr view --json files`, and is
    counted as a round by neither `review_rounds_posted` nor
    `rounds_done` (FR-027, FR-028).
18. Neither `gsp paraphrase` nor `recipes/spec-paraphrase.yaml` changes
    behaviour (FR-016–FR-021 unchanged); §6.11 adds one new caller and
    nothing else.
19. The implementing PR's body names FR-029's before/after spec-PR
    windows where they exist yet, or the count so far, and states that
    no `tests/specq` case asserts FR-029 (§8, FR-029).

**History:** see specs/changes/, newest v1.0.6
