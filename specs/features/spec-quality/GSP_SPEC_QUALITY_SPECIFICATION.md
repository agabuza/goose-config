# GSP Spec Quality — One Skeleton, Alternatives, Risks, Necessity

**Specification ID:** ENS-GSP-SPECQ-001
**Status:** `Proposed` — drafting is complete; building the implementing
PR MUST NOT begin until `ENS-GSP-SPECQ-001-ADOPT` is accepted by the
owner, and merging it is the owner's act alone (constitution H-05,
ENS-WORKFLOW-001 §5). Nothing else in this document is open:
`OD-GSP-SPECQ-001-002` is `accepted`, and `OD-GSP-SPECQ-001-001`, `-003`
and `-004` are `proposed` delegated calls at the defaults §6 is drafted
to (§0.4), gating nothing.
**Version:** 1.0.0
**History:** see specs/changes/, newest v1.0.0
**Date:** 2026-11-09
**Owners:** the repository owner (adoption, the one accepted record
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
FR-003 follows), ENS-WORKFLOW-001 §2.4,
FR-004c, FR-013, FR-014, FR-018 and FR-020 (the review budget and the
owner-decision rules this unit works inside), and the constitution's
H-01, H-02, H-03, H-05 and H-06.

## 0. Scope notes and open questions

### 0.1 Normative language

MUST, MUST NOT, SHOULD and MAY carry their usual normative force. Every
normative requirement this document introduces is numbered in §6; no
sentence outside §6 creates an obligation §6 does not repeat. Inside
this document a requirement is abbreviated `FR-nnn` and addressed in
full as `ENS-GSP-SPECQ-001-FR-nnn`.

### 0.2 This unit changes what a drafter is handed, not what `gsp` does

No lane gains a step, no verdict gains a value, no severity class is
added and no report changes shape. What changes is the text four
recipes carry, and one new file `bin/gsp` reads and passes in — exactly
as it already reads and passes `specs/constitution.md`
(`bin/gsp:2316`, `constitution_text()`). A reviewer who finds this unit
changing how a round is counted, how a verdict is computed, or what a
report looks like has found a defect in the implementing change, not a
design choice.

### 0.3 The lens targets unowned MUSTs and duplication

Two existing rules bound the new reviewer check, and neither is
negotiable here. `recipes/spec-research.yaml:76-80` states that a
decision the requester stated is settled and is not reopened — "do not
research whether they should have made it".
`recipes/spec-review.yaml:252-254` lists, under WHAT NOT TO REPORT, "a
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
never a graded finding; it is at most one OWNER `decisions[]` entry per
round, and only when the research brief has already named a concrete
alternative (FR-012). A round that argues the owner out of their own
feature has produced an opinion, not a review.

### 0.4 What is decided, and what awaits the owner's acceptance

**Accepted, the owner's own (`decided_by: owner`).**

- **OD-GSP-SPECQ-001-002** — the constraints the problem statement
  stated: one goose-owned skeleton file passed in like `constitution`,
  §3's heading, manifest-and-`sync-goose-config` parity with
  ENS-GSP-INSTALL-001, the one-line `none credible` escape, no new
  severity class and no report-shape change, the lens never grading
  whether a feature should exist, and H-06 in scope. Each is carried as
  a requirement in §6 and none is reopened here.

**Delegated, recorded `proposed`, awaiting the owner's acceptance
(ENS-WORKFLOW-001 FR-020).** Each is a call taken at the default §6 is
drafted to, so accepting any of the three moves no requirement; none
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
  `recipes/spec-write.yaml:146-148` tells the writer to choose "a
  `SCREAMING_SNAKE_SPECIFICATION.md` filename under `specs/`", and both
  corpora now place documents under `specs/features/<slug>/` or
  `specs/platform/` (§2). That sentence sits outside the skeleton block
  in one recipe and has no counterpart in the other, so merging the
  skeleton does not reach it. The call taken is to leave it and name it
  here; correcting it is a separate unit.

**Open, needing a fact, an account or a sign-off only the owner holds:
none.** Every question this unit raised is either a requirement in §6 or
one of the four records above.

### 0.5 What the implementing PR may not quietly widen

- One new file under `recipes/`, and it is the skeleton. No second
  template, no `templates/` sibling, no shared-fragment mechanism.
- No change to `recipes/spec-author.yaml` (the amendment writer), which
  carries no skeleton and is not in scope (§3).
- No change to the review response schema
  (`recipes/schemas/review-response.schema.json`) and none to the
  finding budget: ENS-WORKFLOW-001 FR-013 and
  `recipes/spec-review.yaml:256-258` stand as they are (FR-014).
- No change to `sync-goose-config`'s export direction. The skeleton is
  authored in this repository and the installed copy is the derivative,
  the same asymmetry ENS-GSP-SKILL-001 §3 states for `skills/`.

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

## 2. Evidence

Measured 2026-11-09 against this worktree's base commit (`8383dd3`), the
installed `~/.config/goose` on this host, and the newest storefront
corpus copy available offline (its
`specs/platform/DELIVERY_WORKFLOW_SPECIFICATION.md` reads v1.6.0).
Figures the problem statement stated and this section corrects are
marked.

**The skeleton exists twice, and the copies already differ in ten of
their twenty-one rows.** `recipes/spec-draft.yaml:96-122` and
`recipes/spec-write.yaml:150-173` each embed a `THE HOUSE SKELETON`
block: a lead-in of three lines against two, then a twenty-one-row
document outline in each. Diffed as text, the outlines differ in ten
rows — twelve lines of the drafter's copy against ten of the writer's,
two rows wrapping to two lines in one copy and one in the other. One
difference is semantic and is the one the problem statement names:
`recipes/spec-draft.yaml:119` reads `## 3. Research basis`,
`recipes/spec-write.yaml:170` reads
`## 3. Current implementation assessment`. The other nine are wording
and column alignment — `**Owners:** <from the brief>` against
`**Owners:** <who must approve>`, and five `### 0.x` rows whose comment
columns were re-aligned in one copy and not the other.

**`spec-research.yaml` already agrees with `spec-write.yaml`, so the
drafter's copy is the outlier.** `recipes/spec-research.yaml:58` tells
the researcher that current state "becomes the specification's 'current
implementation assessment' section". A document drafted through
`gsp specnew` is therefore handed a brief written for a section heading
its own skeleton does not name.

**Neither copy has either new section, and no recipe asks for either.**
Searching all 29 recipes for `alternativ`, `risks`, `failure mode`,
`already does`, `duplicat` and `reinvent` yields five lines, none of
them a prompt for any of the three: `recipes/docs.yaml:34`,
`recipes/spec-author.yaml:104`, `recipes/spec-author.yaml:126`,
`recipes/spec-write.yaml:146` and `recipes/intake.yaml:28`.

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
`recipes/spec-review.yaml:252-254`: "WHAT NOT TO REPORT: prose style,
section order, a rule you dislike that is consistent and satisfiable".
A speculative MUST with no consumer is consistent and satisfiable, so
nothing in the current check list reaches it. The checks run a..e
(`recipes/spec-review.yaml:216`, `:219`, `:221`, `:224`, `:229`); there
is no f.

**The `constitution` parameter is the pattern to copy, and it is one
function and five call sites.** `bin/gsp:2316` defines
`constitution_text()`; `bin/gsp:4646`, `:4958`, `:5796`, `:6057` and
`:6539` pass its output as `--params constitution=`. The two call sites
this unit extends are `bin/gsp:5192` (`gsp define` → `spec-write`) and
`bin/gsp:5702` (`gsp specnew` → `spec-draft`).

**A new interpolation cannot go in `instructions:`.** ENS-GSP-HYG-001
FR-006 requires the `instructions:` block to be static, and
`libexec/gsp-recipe-lint:36-42` exempts only `impl.yaml`, `pr-fix.yaml`,
`retro.yaml`, `spec-author.yaml` and `ui-check-code-aware.yaml` —
neither `spec-draft.yaml` nor `spec-write.yaml`. The same check's second
half rejects an interpolation in `prompt:` only *before* a
`## This run` heading (`libexec/gsp-recipe-lint:273-286`); neither
recipe has such a heading, so their whole `prompt:` block already sits
outside the rule, which is why `{{ problem }}` and `{{ brief }}` lint
clean today. Measured: `gsp-recipe-lint --recipes recipes --registry
libexec/models.json` reports "29 recipe(s) clean".

**Nothing under `recipes/` that is not `*.yaml` is installed today.**
`libexec/gsp-recipe-sync:86` skips any name not ending `.yaml`, and
`sync-goose-config:206` and `:213` glob `*.yaml` on the export side.
Measured: `~/.config/goose/recipes` holds 87 files and **no
subdirectory**, while this repository's `recipes/` has one today
(`schemas/`) and two after this unit.
`recipes/schemas/review-response.schema.json` is the precedent — a
non-YAML file under `recipes/` read by `tests/verdicts:19` from the
repository and never installed. The skeleton cannot follow that
precedent, because `bin/gsp` reads recipes from `$RECIPES`
(`bin/gsp:398`, `${GOOSE_RECIPE_PATH:-$HOME/.config/goose/recipes}`) at
run time, and the installed `gsp` at `~/.local/bin/gsp` has no
repository beside it.

**The manifest route has three places to touch, and one fails loudly if
missed.** `sync-goose-config:60-70` (`manifest_dest`) maps three
families and returns non-zero for anything else, so an unmapped
manifest line is silently skipped by both `--install`
(`sync-goose-config:159`) and `--check` (`sync-goose-config:95`).
`sync-goose-config:71-78` (`manifest_mode`) returns 755 under
`skills/*/scripts/`, 644 for `*.md` and `*.json`, 755 otherwise — so a
`*.md` line already gets the right mode with no change.
`tests/install:447-506` derives the expected `INSTALL.md` block from the
manifest by the same rules and **raises** on an unmapped line
(`tests/install:461`, `raise SystemExit("unmapped manifest line: %r")`).
A manifest line added without extending that checker therefore reds
`bash tests/run` at once rather than drifting quietly.

**The review budget this unit must fit inside — a correction.** The
problem statement attributes "8 findings, under 450 words" to
ENS-WORKFLOW-001 FR-013. FR-013 (v1.6.0) states at most eight findings
of at most five lines each, coverage as at most five one-line bullets
and unverified items as at most three lines; it states **no word
count**. The 450-word figure is the recipe's own, at
`recipes/spec-review.yaml:256-258`. Both bind; the citation does not.

**The gate already has the two shapes the new tests need.** An
80-column sweep over a tracked tree exists at `tests/skill:348-351`
(`awk 'length > 80'`); a YAML-parse loop over `recipes/*.yaml` exists at
`tests/hardening:935-937`. `tests/corpus:107-108` and `:301` assert
record and document counts as a floor and as a re-derived value, so a
new specification and its records do not red them. `gsp index check`
reports `ok: 18 docs, 42 records, 0 register rows, 0 warning(s)` at the
base commit.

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

Out of scope: `recipes/spec-author.yaml`,
`recipes/spec-review-amendment.yaml`, `recipes/spec-verify.yaml`,
`recipes/intake.yaml` and every other recipe; the review response schema
and every recipe's copy of it; `libexec/gsp-recipe-sync`;
`libexec/gsp-recipe-lint` and its exception list; the export direction
of `sync-goose-config`; the storefront repository's `specs/README.md`
(OD-GSP-SPECQ-001-001); every document that already exists in either
corpus; and every specification other than ENS-GSP-INSTALL-001.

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
  `recipes/spec-review.yaml:252` and
  `recipes/spec-research.yaml:76-80`: the owner's design choices are not
  defects. *Rejected by owner.*
- **Apply the two-section check to every document, not only to ones a
  PR creates.** It would open every legacy document in both corpora as
  a finding source. *Rejected by owner* (OD-GSP-SPECQ-001-001).
- **Fix the skeleton's stale `### 0.5 Version history` row here.** Not
  asked for, and it changes what documents in another repository's
  corpus look like; recorded as OD-GSP-SPECQ-001-003 (§0.4).
  *Rejected by drafter (proposed).*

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
  `tests/install:461` raises. Mitigated: FR-008 puts both in the same
  change and FR-015 asserts the pair.
- **Check f spends the eight-finding budget on necessity findings and
  misses a satisfiability defect.** Noticed by: the owner, reading a
  round that found nothing load-bearing. Mitigated: FR-013 folds the
  two-section check into check e's existing bundled record finding,
  FR-012 caps the OWNER question at one per round, FR-014 forbids any
  budget or shape change.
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
  2 and 3. Mitigated: FR-012 — never graded, at most one `decisions[]`
  entry, and only when the research brief already names a concrete
  alternative (ENS-WORKFLOW-001 FR-014, FR-018).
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
`recipes/spec-draft.yaml:99-122` and `recipes/spec-write.yaml:152-173`
— the two embedded blocks without their `THE HOUSE SKELETON` lead-in
lines — resolved as follows and in no other way:

1. Where the two differ only in wording or column alignment (nine of
   the ten differing rows, §2), the `spec-write.yaml` form is taken: it
   is the shorter and the newer (`version: 1.0.2` against `1.0.1`).
2. §3's heading is `## 3. Current implementation assessment`, the
   `spec-write.yaml` form, which `recipes/spec-research.yaml:58`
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
`GOOSE_RECIPE_PATH` selects (`bin/gsp:398`), so the one override that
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
specification's base commit those two call sites are `bin/gsp:5192` and
`bin/gsp:5702`, beside the five that already pass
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
static and `libexec/gsp-recipe-lint:36-42` exempts neither file, so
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

The export direction is untouched (§0.5). `sync-goose-config:206`
and `:213` copy and prune `*.yaml` only, so the installed copy can never
overwrite the authored one, and an installed-but-untracked template is
never deleted from the repository.
*Acceptance:* `tests/specq` asserts, against a fixture repository with
`GOOSE_CONFIG_DIR` and `GSP_INSTALL_HOME` both pointed into `$tmp` (the
seam `tests/install:67` already uses), that `sync-goose-config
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
the new manifest line makes `tests/install:461` raise and the gate is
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
(`recipes/spec-research.yaml:124-152`), and its `instructions:` block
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
`recipes/spec-research.yaml:76-80` already forbids the last of these and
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
| **FR-012** | "Should this exist" is at most one OWNER entry per round. |
| **FR-013** | The two sections are checked only on documents a PR adds. |
| **FR-014** | No new severity class, no budget change, no shape change. |

**FR-011.** `recipes/spec-review.yaml`'s `instructions:` block gains a
check **f. NECESSITY AND REUSE** immediately after check e
(`recipes/spec-review.yaml:229-230`), with these rows and no others:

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
   bundling rule (FR-004b, `recipes/spec-review.yaml:243`) applies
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

**FR-012.** Whether the feature should exist at all is reported as at
most **one** OWNER `decisions[]` entry per round, and only when the
research brief named a concrete alternative under §6.5's heading. It is
never a `findings[]` entry, never graded, and never re-raised in a later
round. Its `options` name the concrete alternative the brief named and
the PR's own approach; its `default_taken` is the PR's approach; its
`where` points at the brief heading. Absent a named concrete
alternative the question is not asked at all — "this might not be
needed" with nothing behind it is the opinion §0.3 exists to keep out.

This is the existing OWNER route, not a new one:
`recipes/spec-review.yaml:238-240` already defines OWNER as never
graded and never blocking, and the prompt already routes an OWNER item
to `decisions[]` rather than `findings[]`
(`recipes/spec-review.yaml:280-281` and `:287-289`).
ENS-WORKFLOW-001 FR-014 requires
such an item to be recorded where the owner answers the register, which
in this corpus is `specs/state/decisions.md` — this corpus's
`specs/README.md` has no §8, ENS-GSP-CORPUS-001 FR-006 having deleted
it — and in the storefront corpus is that repository's own register.
*Acceptance:* `tests/specq` asserts the check-f block names `OWNER`,
`decisions[]`, `at most one` and `research brief`; that the sentences
naming `OWNER` also name `never graded`; and that, splitting the block
at its three row markers, rows 1 and 3 and the OWNER sentences name
neither `BLOCKER` nor `MAJOR`, while row 2 names `check b` — so the
only blocking route check f has is row 2's, and a later edit that grades
the OWNER question or row 1 reds the gate. The assertion is per row and
not per line: where a row's prose wraps is the implementer's.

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
of `recipes/spec-review.yaml:16-122` is byte-identical before and after,
its `severity` enum included; the LENGTH BUDGET paragraph
(`recipes/spec-review.yaml:256-258`) is unchanged, so eight findings,
five lines each and 450 words still bound the round; the BUNDLING rule
is unchanged; and the ROUND BUDGET `- DECIDE` rule is unchanged.

What check f cannot do is introduce a *new* way for a finding to block.
Rows 1 and 3 and the FR-012 OWNER entry can never change a verdict:
row 1 is MINOR and row 3 rides check e's record finding, both of which
ENS-WORKFLOW-001 FR-004c keeps advisory, and an OWNER `decisions[]`
entry is never graded. Row 2 can change a verdict, because it is an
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
   operator skill's files.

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

### 6.8 Implementing-PR hand-off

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
| §8 | The three success figures, measured on the PR's head. |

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
  (OD-GSP-SPECQ-001-003) or `recipes/spec-write.yaml:146-148`'s path
  rule (OD-GSP-SPECQ-001-004). Both are recorded in §0.4 and left to
  the owner.
- A skeleton for amendments. `recipes/spec-author.yaml` amends existing
  documents and carries no skeleton to merge (§3).
- Grading whether a feature should exist, in any round, under any
  severity (§0.3, FR-012).
- Any change to `libexec/gsp-recipe-lint` or its FR-006 exception list.
  FR-005 works inside the existing rule rather than widening it.

## 8. Success metric

Three countable figures, each measured on the implementing PR's head and
stated in its body:

- **Copies of the skeleton in the repository.** Before: 2
  (`recipes/spec-draft.yaml:99-122`,
  `recipes/spec-write.yaml:152-173`), differing in 10 of 21 rows.
  Target: 1, with a gate that fails on a second (FR-006, FR-015).
- **Prompts in the drafting sequence that ask for a rejected
  alternative, a failure mode, or an existing component that would do
  the job.** Before: 0 across all 29 recipes (§2). Target: 3 — the
  research heading (FR-010) and the skeleton's two sections (FR-002) —
  each asserted by `tests/specq`.
- **New documents a PR creates that can lack either section without
  anything saying so.** Before: all of them; the reviewer is told not to
  look (`recipes/spec-review.yaml:252-254`). Target: 0, via one line in
  the record finding check e already produces (FR-011 row 3).

The first and third are exact and asserted by `tests/specq`. The second
counts prompts, not sincerity.

Deliberately not a metric: whether the alternatives a document records
are the real ones, and whether the risks it names are the ones that
materialise. A one-line `Alternatives considered: none credible - <why>`
is permitted by FR-002 and no test can grade whether it was earned (§5).
The honest statement is that the gate measures whether the question was
*asked*; only a later retro — reading rounds in which a reviewer cited
an alternative the brief listed — can measure whether it was answered.

## 9. Acceptance

This specification is satisfied when:

1. Every requirement in §6 has a case in a new `tests/specq`, sourced
   by `tests/run` the way `install` and `skill` are, running offline —
   no network request, no model call, the same result with `gh` and
   `goose` made to fail (FR-015).
2. `env -i HOME=<home> PATH=<path> bash tests/run` exits 0.
3. Every recipe under `recipes/` still parses as YAML, and
   `gsp-recipe-lint --recipes recipes --registry libexec/models.json`
   still reports every recipe clean (29 today, §2).
4. No line added or modified exceeds 80 columns,
   `recipes/templates/spec-skeleton.md` included (H-01, FR-015).
5. No file's execute mode changes: this unit adds no executable script,
   and `recipes/templates/spec-skeleton.md` is added 644 (H-01).
6. All four recipes this unit touches have bumped `version:` (H-03;
   FR-006, FR-010, FR-011).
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
11. This specification PR and its implementing PR are never
    self-merged (H-05, ENS-WORKFLOW-001 §5).

**History:** see specs/changes/, newest v1.0.0
