# GSP Prose Economy — Say Each Fact Once, in Every Writing Role

**Specification ID:** ENS-GSP-PROSE-001
**Status:** `Accepted` — `ENS-GSP-PROSE-001-ADOPT` is `accepted`
(2026-11-28, `decisions/`); implementation may begin. The merge of
this specification PR remains the owner's act alone (constitution
H-05, ENS-WORKFLOW-001 §5). `OD-GSP-PROSE-001-001` and `-003` stay
delegated, `proposed` at their drafted defaults, not reopened here;
`-002` is now `accepted` (owner, 2026-11-30, its own record).
**Version:** 1.1.2
**Date:** 2026-12-01
**Owners:** the repository owner — adoption, and §0.4's three
delegated calls should they wish to reverse any; no other approver.
**Map:** How much text a writing role produces and what shape a review
finding takes — the prose rule, the spec size caps, the writer rule, the
MAJOR bar, the finding format, the PR-body section list and the
per-recipe line ceiling. Read it before adding prose to a `spec-*`,
`pr-*`, `impl` or `prbody` recipe, or before changing how a finding
renders.
**Governing and related specifications:** ENS-SDS-001 (normative
language, §0.1); ENS-WORKFLOW-001 (§2.6 records, §3.2 the PR body, §5
the merge gate, FR-020 delegated calls) — applied, never redefined;
the constitution's H-01, H-02, H-03, H-05, H-06, P-01;
ENS-GSP-VERD-001 (FR-001 the schema left whole, FR-002 the shape
FR-009 narrows); ENS-GSP-SPECQ-001 (§3, §0.3's duplication lens);
ENS-GSP-HYG-001 (FR-003 the recipe lint, FR-010's home);
ENS-GSP-AMEND-001 (`GSP_AMEND_MAX_LINES`, not FR-003's budget);
ENS-GSP-CORPUS-001 (FR-003 to FR-006); ENS-GSP-SKEPTIC-001 (§4).
**History:** see specs/changes/, newest v1.1.2

## 0. Document control and precedence

### 0.1 Normative language

MUST, MUST NOT, SHOULD and MAY are ENS-SDS-001's. Every MUST here
carries an `ENS-GSP-PROSE-001-FR-nnn` id in §8, cited `FR-nnn`.

### 0.2 Scope of authority

This document owns how much text a `gsp` writing role produces and
what shape a review finding takes: the prose rule, the two spec size
caps, the writer rule, the MAJOR bar, the finding format, the PR-body
section list and the per-recipe line ceiling. It leaves to others the
verdict vocabulary and the schema's required keys (ENS-GSP-VERD-001
FR-001), the skeleton and check **f** (ENS-GSP-SPECQ-001 §3), the
merge gate (H-05) and all the storefront sees (H-06).

### 0.3 Relationship to the documents this touches

ENS-GSP-VERD-001 FR-002's acceptance text fixed the rendered finding at five
fields, `**What:**` among them; FR-010 amends that text here, to the four-field
shape (ENS-GSP-VERD-001 v1.0.6) — already done, so FR-009 MUST NOT be
implemented before now (OD-GSP-PROSE-001-003). ENS-GSP-SPECQ-001 §3 holds
`recipes/spec-write.yaml` and `recipes/spec-review.yaml` in scope for the
skeleton parameter and check **f**; this document adds prose to both, touching
neither mechanism, so the scopes overlap without colliding.

### 0.4 Adoption gate

Adoption is accepted (header, above). `OD-GSP-PROSE-001-001` and
`-003` stay delegated and open; `-002` is `accepted` (owner,
2026-11-30, its own record).

### 0.5 Where the version history lives

`specs/changes/`, one file per version, newest named by the header's
`**History:**` pointer (ENS-GSP-CORPUS-001 FR-003).

## 1. Executive decision

The owner decided, 2026-11-28, that `gsp`'s writing roles produce too much
text, and adopted six changes: a prose rule for every writing role, two spec
size caps, a writer rule for the two code roles, a higher MAJOR bar, a shorter
finding format, a thinner PR body and a line ceiling on the recipes
themselves. §8 specifies them; whether to make them is not reopened. This
document obeys them: at most 250 lines, no narrative of its own making, every
number once. The metric: the next comparable spec PR reaches READY in under 15
rounds, no round turning only on an internal mismatch.

## 2. Problem and evidence

Measured 2026-11-28, in this repository:

- `specs/features/skeptic-lane/GSP_SKEPTIC_LANE_SPECIFICATION.md` is 3,504
  lines, 1,253 of them from PR #192 alone, for one feature.
- #192 took 15 review rounds ("Review round 1" to "15"); rounds 11 to 14 each
  turned on a count or a label disagreeing with another sentence in the same
  document ("Round 11 F1" to "Round 14 F1").
- Both review recipes already cap length (`pr-review.yaml:322`,
  `spec-review.yaml:294`) and the bloat stayed.

Two corrections, neither changing a rule below: the comment over
`skeptic_gate` is 14 lines over a 12-line function, not 13 over 10
(`bin/gsp:goose_run`, `bin/gsp:goose_run`); and the ~150-word finding cited as "#192
round 12 F2" is round 6 F1 (round 12 carried one, F3, of 55 words). PR #211
replaced `skeptic_answered` with `skeptic_resolve`, so §5's example keeps
the owner's shape and names the condition now in the code.

## 3. Current implementation assessment

- No recipe states a prose rule. `recipes/prbody.yaml:instructions` requires the
  opposite ("not silent omission"); `spec-author.yaml:238-253` wants a §0.4
  gate table, then five narrative lines about three PRs that once omitted it.
- `recipes/impl.yaml:instructions` and `recipes/pr-fix.yaml:instructions` reach the gates
  through a `METHOD` block and state no minimality rule.
- `recipes/pr-review.yaml:prompt` tests severity by what an implementer would
  build; `spec-review.yaml:273` grades MAJOR "yes under the natural reading;
  a sentence fixes it". Neither calls a clean round good.
- `libexec/gsp-verdict:_extract` renders `summary` twice (`libexec/gsp-verdict:_extract`, `libexec/gsp-verdict:_extract`); only
  `**Where:**` is parsed downstream (`gsp-review-io:101`, `gsp-case:138`),
  `**What:**` surviving in fixtures alone (`tests/verdicts`).
- `libexec/gsp-verdict` (`envelope_problems`) is a verdict's one mechanical
  check and counts no words; `gsp-recipe-lint:290` sizes nothing.

## 4. Scope and non-goals

In scope: `recipes/PROSE_RULE.md`, injected into §5's ten recipes, each bumping
its `version:` (H-03); the comment rewrite at `bin/gsp:goose_run`; three checks, in
`libexec/gsp-verdict`, `libexec/gsp-amendment` and `libexec/gsp-recipe-lint`;
the fixtures the dropped field touches; a new `tests/prose` suite sourced by
`tests/run`; the 23rd row and count `tests/freeze` FR-015 owes a new document
(its own comment names that tripwire); and the PR-body obligation FR-004 and
FR-010 add — `spec-author.yaml`'s five kept items, FR-004's `Why:` line among
them — carried into every spec-amendment PR body, not only the recipe text.

Out of scope: the verdict vocabulary and the schema's required keys; the
house skeleton; every recipe not named in §5; `_render_decision`'s repeat of
`question` (`gsp-verdict:258`, `:260` — the owner named the renderer,
`gsp-case` round-trips that shape); the Skeptic's own criteria; the
storefront workflow (H-06); and every specification but ENS-GSP-VERD-001.

## 5. The model: one rule set, two carriers

Carrier one, `recipes/PROSE_RULE.md`, owns the rule and example once, by
injection (FR-002), reaching `spec-write`, `spec-draft`, `spec-author`,
`pr-review`, `spec-review`, `pr-review-amendment`, `spec-review-amendment`,
`impl`, `pr-fix`, `prbody`. Not `specs/constitution.md`: per repository, it
misses `pr-review`/`prbody`'s storefront runs (H-06), and ENS-GSP-CORPUS-001
FR-002 adds no rule unamended — owner, 2026-11-29, chose this file (§6).

The block's one worked example, which FR-002 applies at `bin/gsp:goose_run`:
"FR-022: one call site for all seven arms, after the READY ack. A run that
produced no record leaves nothing to resolve, so the stop fires too. A refusal
does not clear the ack (§5.9)."

The six changes map to §8 in order: the prose rule, FR-001 and FR-002; spec
size, FR-003 and FR-004; the writer rule, FR-005; the reviewer bar, FR-006; the
finding format, FR-007 to FR-009; the PR body, FR-010; the recipe trim, FR-011.

## 6. Alternatives considered

- Tighten the existing length caps again — they cap length already and the
  bloat stayed (§2). Rejected by owner.
- Reopen the six changes, or cover the Skeptic's own criteria — "do not
  re-open whether to do them"; out of scope. Rejected by owner.
- Recipe text only, no Python — a mechanical check is preferred wherever one
  line does it. Rejected by owner.
- `maxLength` on `summary` in the schema, or a fatal check instead of a
  warning — the schema is inlined by every recipe, and a wording cap must
  not fail a round. Rejected by drafter (proposed).
- Ten per-recipe `PROSE` copies (Skeptic SLIMMER) — owner, 2026-11-29 (§5).

## 7. Risks and failure modes

- A trimmed recipe loses an instruction a model did need. Noticed by the next
  round's findings; FR-011 trims only what a model follows untold, and no
  schema or verdict rule.
- A real mismatch merges because it is now MINOR. Nobody notices until a later
  reader hits it — accepted by the owner, whose test is what an implementer
  would build.
- Dropping `**What:**` breaks a reader of the rendered text; `tests/verdicts`
  catches it, and FR-009 waits on FR-010 (§3).
- The 60-word cap pushes content into an Acceptance, or this 250-line cap
  hides a clause. FR-003's one-place rule limits it; residual accepted.
- A shared rule may draw less attention than text; FR-004/008 still catch it.

## 8. Functional requirements

**FR-001.** The universal prose rule — each fact once; no history of the text;
no restating a rule for every PR; a ≤3-line comment cites one FR id — and
the worked example (§5) MUST live once, in `recipes/PROSE_RULE.md`, copied
nowhere.
*Acceptance:* `tests/prose` asserts the rule's four clauses and example
exist once there, duplicated in no `recipes/*.yaml`.

**FR-002.** A new `prose_rule_text()` MUST hand that file's text to
§5's ten recipes as the optional `prose_rule` parameter, `constitution`'s
pattern; `bin/gsp:goose_run`'s rewrite stays the example's application.
*Acceptance:* `tests/prose` asserts all ten declare and use `prose_rule`,
and `skeptic_gate()`'s comment cites an FR in three lines.

**FR-003.** `recipes/spec-write.yaml` and `recipes/spec-author.yaml` MUST
state that a requirement is at most 60 words and its Acceptance at most 40,
and that a count or a list lives in one place and is referenced elsewhere.
*Acceptance:* `tests/prose` asserts both numbers and the one-place rule in
both.

**FR-004.** A spec amendment adding more than 150 lines MUST carry a line
starting `Why:` in its PR body, the reason filling the rest of that line.
A warning naming the count fires when the body carries no such line; it
never stops a lane and it is not `GSP_AMEND_MAX_LINES`.
*Acceptance:* a 151-line delta with no `Why:` line warns and exits 0; one
anywhere in the body silences it; 150 lines is silent either way.

**FR-005.** `recipes/impl.yaml` and `recipes/pr-fix.yaml` MUST each carry a
three-line writer rule: the minimum code that meets the acceptance criteria;
touch only what the task needs; no new state, record, flag or option the
specification does not require.
*Acceptance:* `tests/prose` asserts the three clauses and, only when changed
from main's copy, a risen `version:` (H-03); identical skips, unmoved fails.

**FR-006.** `recipes/spec-review.yaml` MUST grade MAJOR only when an
implementer would build the wrong thing, grade a sentence mismatch that
changes nothing built as MINOR, and state that zero findings is a valid,
good result. `recipes/pr-review.yaml` already carries the first test (§3)
and stays untouched: it is also the storefront's own review recipe, and a
severity change there is ENS-WORKFLOW-001's to make (H-06).
*Acceptance:* `tests/prose` asserts the wording change in `spec-review.yaml`
alone; `pr-review.yaml`'s text is asserted unchanged.

**FR-007.** The two review recipes and the two amendment review recipes MUST
state that `fix` is the exact replacement text or the exact change, never a
scenario, and that the "Cannot be obeyed when:" / "Fails when:" sentence
stays required for BLOCKER and MAJOR, unchanged from each recipe's current
rule.
*Acceptance:* `tests/prose` asserts the BLOCKER-and-MAJOR wording in all
four.

**FR-008.** `libexec/gsp-verdict` MUST warn on stderr when a finding's
`summary` exceeds 15 words, naming its id and the count, without changing
the verdict or the exit status. A RECORD finding's enumeration belongs in
`fix`, which is not counted.
*Acceptance:* `tests/verdicts` asserts 16 words warn, exit 0; 15 are silent.

**FR-009.** A rendered finding MUST NOT show `summary` twice: the
`**What:**` line goes and the heading keeps it. The other four fields and
the `### F<n> - SEVERITY - summary` heading are unchanged.
*Acceptance:* `tests/verdicts` asserts a rendered finding has no `**What:**`
line and that `gsp-review-io` still reads its `**Where:**`.

**FR-010.** `recipes/spec-author.yaml` MUST require a PR body of what
changed, the gate result, the decisions made, the receipt lines and FR-004's
`Why:` marker, and MUST NOT require a section true of every PR — including
the narrative under its own gate table. `recipes/prbody.yaml` stays
untouched for the same H-06 reason as FR-006: it is the storefront's own
PR-body recipe (ENS-WORKFLOW-001's to change, not this document's).
*Acceptance:* `tests/prose` asserts the five kept items, gate table intact,
narrative gone in `spec-author.yaml`; `prbody.yaml` is unchanged.

**FR-011.** `libexec/gsp-recipe-lint` MUST warn, naming the file and
count, when `pr-review.yaml`, `spec-review.yaml` or `spec-author.yaml`
(all three 300) is over its ceiling, and MUST exit 0 — the ceiling
never fails a PR. Trimming removes only instructions a model follows
untold, changing no schema, verdict rule or `parameters:` key.
*Acceptance:* `tests/prose` asserts the three ceilings, a fixture one
line over warns and exits 0, and the schema file is unchanged.
