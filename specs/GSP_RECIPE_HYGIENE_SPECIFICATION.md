# GSP Recipe Hygiene — Delete Dead Forks, Lint, Cache Order, One Fallback

**Specification ID:** ENS-GSP-HYG-001
**Status:** `Proposed` — the owner accepted OD-GSP-HYG-001-001 through
OD-GSP-HYG-001-004 (specs/README.md §8) on 2026-10-06, each at its interim
default; the implementing PR (#76) was merged by the owner that day.
**Version:** 1.0.4

## 0. Decisions (accepted 2026-10-06)

Four choices this unit depends on are the owner's call, not the spec
author's. Each carried an interim default so drafting and building were not
blocked; the owner accepted all four defaults on 2026-10-06, and each is
registered in specs/README.md §8.

### 0.1 Does "review/author recipes" reach beyond pr-review and spec-review?

The problem statement asks to "reorder review/author recipes." The only
baseline evidence naming specific roles is the #48 snapshot (comment
5920608121): PR Reviewer 72%, Spec Reviewer 78%, Spec Author 91%. Spec
Author already clears the 85% bar issue #29 sets, and no cache-read figure
exists for PR Fixer in that snapshot at all. Reordering spec-author.yaml or
pr-fix.yaml now would touch recipes this unit has no baseline number to
judge against. **Interim default (§3, FR-009/FR-010): scope the reorder to
`recipes/pr-review.yaml` and `recipes/spec-review.yaml` only** — the two
recipes the baseline table and the success metric (§6) actually name.
spec-author.yaml and pr-fix.yaml are left for a future unit if their own
profiling later shows the same problem. This is OD-GSP-HYG-001-001,
accepted by the owner on 2026-10-06.

### 0.2 How much of the "no `{{ }}` before the final section" rule applies?

Checked against every non-dashscope recipe (`instructions:` block only,
before any `prompt:`/`activities:` boundary): `impl.yaml:94`,
`pr-fix.yaml:55,84,160`, `retro.yaml:40,43,48`, `spec-author.yaml:185`, and
`ui-check-code-aware.yaml:84,86` all interpolate a parameter inside static
instruction prose today, same as `pr-review.yaml` and `spec-review.yaml`
before this unit's reorder. A lint that fails on first introduction would
force an unplanned rewrite of five recipes this unit was never asked to
touch (0.1), on top of the two it was. **Interim default (FR-006): the lint
carries a fixed, named exception list** — `impl.yaml`, `pr-fix.yaml`,
`retro.yaml`, `spec-author.yaml`, `ui-check-code-aware.yaml` — exempted from
this one rule only, until a future unit migrates each and removes it from
the list one at a time. `pr-review.yaml` and `spec-review.yaml` are NOT on
the list; this unit must bring them to zero violations (§4.3). This is
OD-GSP-HYG-001-002, accepted by the owner on 2026-10-06.

### 0.3 What counts as "naming a model other than the pinned one"?

Checked against every recipe's `description:` field against its pinned
`goose_model:`: `docs.yaml:3` (pins glm-5.2, names "gpt-5.6-sol"),
`pr-fix.yaml:3` (pins claude-sonnet-5[1m], names "Opus"),
`spec-write.yaml:3` (pins claude-sonnet-5[1m], names "Opus"), and
`spec-draft.yaml:3` (pins gpt-5.6-terra, names "Sonnet") all name a second
model today, deliberately — each is documenting its own escalation path
("escalates to Opus on demand"), not an error. A lint that flags any second
model name, unqualified, would fail all four on introduction for
intentional, correct text. **Interim default (FR-004): a second model name
is permitted only when one of** `escalate`, `escalates`, `escalating`,
`fallback`, `override`, `overrides` **precedes it anywhere earlier in the
same sentence (case-insensitive); unqualified otherwise.** This exempts the
four recipes above as currently written and still catches a stray or stale
mismatch with no such lead-in. This is OD-GSP-HYG-001-003, accepted by
the owner on 2026-10-06.

### 0.4 Does `ui-check-code-aware.yaml` belong in this unit's deletion list?

`ui-check-code-aware.yaml` has zero references anywhere in `bin/gsp`
(`grep -c ui-check-code-aware bin/gsp` = 0) — unreachable from gsp exactly
like the six named recipes, confirmed by the same test issue #31 applied to
them. It is not named in the problem statement or issue #31, because its
name does not match the `*-dashscope` pattern both cite, even though it IS
a DashScope recipe (`goose_provider: dashscope`, `goose_model:
qwen3.8-flash`) and is, on the "Done when: No recipe is unreachable from
gsp" bar, exactly the same kind of dead file. Deleting it now would satisfy
that bar fully; leaving it keeps the literal six-item list the requester
gave. **Interim default: leave it.** It is new scope this unit was not
asked for, and issue #31's own title and "Proposed fix" list both stop at
six names. This is OD-GSP-HYG-001-004, accepted by the owner on
2026-10-06.

## 1. Purpose

The 2026-09-23..30 retrospective found three independent costs in how
`recipes/` is maintained: six recipe files nobody's code path ever opens
(issue #31), two review recipes whose static role/rules text is diluted by
per-run values spliced in early, which shortens the cacheable prompt prefix
every round (issue #29), and two independent places deciding what model
runs next after a quota hit, which can disagree (issue #34). This unit
removes the dead files, adds a lint so a new one cannot reappear unnoticed,
reorders the two under-performing review recipes to match the pattern the
best-performing one (`spec-author.yaml`, 91% cache-read) already uses, and
leaves `gsp`'s own fallback ladder as config.yaml's only routing authority.

## 2. Evidence

- **Zero reachability, confirmed per file.** `grep -c -- '-dashscope'
  bin/gsp` = 0 (issue #31's own figure); re-checked individually for all
  six — `impl-dashscope`, `review-dashscope`, `spec-code-dashscope`,
  `spec-draft-dashscope`, `spec-research-dashscope`, `ui-check-dashscope` —
  each returns 0. The fallback path that does exist swaps
  `--provider`/`--model` flags on the SAME recipe call (`bin/gsp:390`
  `reviewer_pair()`, `bin/gsp:474-592` `ladder_for()`); it never names a
  different recipe file.
- **No unique rule survives a diff against each pair's current base.**
  `impl-dashscope.yaml` vs `impl.yaml`: adds a hardcoded house-rules block
  where the base now uses `{{ constitution | indent(2) }}` (drift, not a
  new rule) and an "escalation path back to claude-acp" sentence that is
  moot once the file is deleted. `review-dashscope.yaml` vs `pr-review.yaml`
  (the DashScope rung is already `pr-review.yaml`'s own `settings:`
  default, line 10-11 — `goose_provider: dashscope`): same pattern, no
  unique rule. `spec-code-dashscope.yaml`'s nearest functional analogue is
  `spec-verify.yaml` (both: "Verify factual claims... claim by claim"; no
  `spec-code.yaml` exists); `spec-draft-dashscope.yaml` vs `spec-draft.yaml`
  and `spec-research-dashscope.yaml` vs `spec-research.yaml`: same pattern
  in all three — a hardcoded, staler copy of text the base already carries
  in templated form, and an escalation note. Nothing found worth folding
  forward (§4.1 FR-002 still requires the implementing PR to repeat this
  check against whatever the tree looks like by then).
- **Three of the six have no same-stem base recipe** —
  `review-dashscope.yaml` (paired with `pr-review.yaml`),
  `spec-code-dashscope.yaml` (closest analogue `spec-verify.yaml`) and
  `ui-check-dashscope.yaml` (closest analogue `ui-check-code-aware.yaml`,
  itself also unreachable from `bin/gsp` — §0.4). These forks are orphaned
  from a base that was renamed or replaced, evidence of longer drift than
  the ones with a same-stem base file.
- **tests/run already names four of the six by file stem and will break on
  their deletion if left unchanged**: `tests/run:538` (`spec-draft-dashscope`
  in the delegated-decision-rule loop) and `tests/run:549`
  (`impl-dashscope`, `review-dashscope`, `spec-code-dashscope` in the
  "reads specs through `gsp reading pack`" loop) — both loops `grep` a file
  by exact name and `fail` if the grep's exit status is read as absence,
  so removing the files without removing these two list entries breaks
  `bash tests/run` on an unrelated assertion, not a new one this unit adds.
- **Cache-read share, verified against the cited source.** Issue #48
  comment
  https://github.com/agabuza/goose-config/issues/48#issuecomment-5920608121
  (2026-10-01 metrics-baseline table): PR Reviewer 72%, Spec Reviewer 78%,
  Spec Author 91%, PR Fixer 91%. The problem statement's "72% / 78% ...
  91%" triple matches this table exactly for the three roles it names.
- **The volatile-before-static pattern, confirmed by line.**
  `pr-review.yaml` interpolates `{{ round }}` at line 79 and 171,
  `{{ prior_findings }}` at line 104, `{{ previous_reviewed_sha }}` at line
  117-119, and `{{ case_file }}` at line 121 — all inside `instructions:`
  (lines 69-188), which should be pure static role/rules text. Its
  `prompt:` block (189-250) then puts the per-run values (`pr`, `repo`,
  `round`, `decisions`, `constitution`, `reading`, `focus`,
  `previous_reviewed_sha`, `case_file`, `prior_findings`) at lines 190-210,
  BEFORE the static output-format spec (Verdict/Findings/Prior
  findings/Coverage/Not verified) at lines 212-250 — backwards from a
  cache-friendly order, where the output format is itself static and
  belongs ahead of anything interpolated. `spec-review.yaml` repeats the
  identical shape: `{{ round }}` at line 68, `{{ previous_reviewed_sha }}`
  at 97, `{{ case_file }}` at 101, then the same parameters-before-format
  ordering in `prompt:` (147-164 before 166-188).
- **A static prefix in the already-high cache-read recipe.**
  `spec-author.yaml` lines 50-184 are an uninterrupted 135-line static
  prefix before the first interpolation (`{{ constitution | indent(2) }}`
  at line 185). Its `instructions:` block continues through line 233;
  `prompt:` begins at line 234 and carries the other per-run values at
  lines 235-258. The 91% cache-read figure is evidence for profiling, not
  evidence that this recipe already has FR-009/FR-010's required shape.
- **`config.yaml`'s second fallback owner, confirmed by line.**
  `config.yaml:52-53` (`chatgpt_codex`) and `config.yaml:58-59`
  (`claude-acp`) both set `fallback_provider: dashscope` /
  `fallback_model: qwen3.8-max`. `gsp`'s own ladder
  (`bin/gsp:474-592 ladder_for()`, `bin/gsp:977-` `goose_run()`) computes
  an independent, ordered rung list and always passes the chosen rung as an
  explicit CLI flag — `bin/gsp:1138-1139,1144-1145`:
  `${prov:+--provider "$prov"} ${mdl:+--model "$mdl"}` — on every single
  `goose run` call, never relying on `config.yaml`'s provider-level default
  to redirect anything. `README.md:74` already documents the rule this
  relies on: "An explicit `GSP_*_PROVIDER`/`_MODEL` still wins outright."
  `README.md:78-125` ("Redirection to Alibaba when Codex or Claude hit
  quota") is the one place in this repository that currently documents
  `config.yaml`'s `fallback_provider`/`fallback_model` keys as a second,
  independent routing layer; no other file references either key
  (`grep -rl fallback_provider .` -> `config.yaml`, `README.md` only).
- **The `extensions:` key risk, confirmed.** `config.yaml`'s global
  `extensions:` block enables exactly 10 extensions
  (`developer, summarize, analyze, summon, chatrecall, skills, todo,
  scheduler, extensionmanager, tom`) — matches issue #31's "10 extensions
  are enabled globally" exactly. Every current `recipes/*.yaml` already
  declares its own `extensions:` key (no file is missing one today); the
  lint's job (FR-003) is to keep that true for the next recipe someone
  adds, not to fix an existing gap.
- **The model-registry lint has a false-positive risk already resolved.**
  `spec-author.yaml:8-9` and `docs.yaml:10-11` both pin
  `goose_provider: dashscope` / `goose_model: glm-5.2`; `libexec/models.json`
  lists `dashscope/glm-5.2` as a valid, served entry — the pairing is
  correct. The separate, stale "`spec-author.yaml` describes GLM-5.2 while
  pinning Terra" drift issue #31 cites is between this repo's copy and an
  INSTALLED copy at a different machine; it is not reproducible from this
  repo's own files and is therefore out of this unit's reach (no sync-drift
  fix is in scope here — ENS-GSP-HARD-001 FR-024 and `gsp-recipe-sync`
  already own that problem).
- **No `*.bak*` file is currently tracked.** `.gitignore:5` already ignores
  `*.bak.*`; `find recipes -iname '*.bak*'` and `git ls-files | grep
  '\.bak'` both return nothing. The lint's `*.bak*`-glob skip (FR-007) is
  forward cover for the "many `.bak.*` generations" issue #40 describes
  existing untracked on disk, not a fix for a committed file.

## 3. Scope

In scope: deleting the six named recipe files; a new `libexec/` lint module
and its `tests/` case file, wired into `bash tests/run`; removing the two
`tests/run` list entries that name four of the six deleted files (§2);
reordering `recipes/pr-review.yaml` and `recipes/spec-review.yaml` only
(OD-GSP-HYG-001-001, §0.1); removing `fallback_provider`/`fallback_model`
from `config.yaml`'s `chatgpt_codex` and `claude-acp` blocks; rewriting
`README.md:78-125` to document the resulting single-owner routing. Version
bumps on every recipe this unit's changes touch (house rule 3). Out of
scope is listed in full in §5. The gate is `bash tests/run`
(specs/README.md §3); the lint's description/model/interpolation checks are
real parsing over recipe text, so they are Python under `libexec/`, with a
test under `tests/` (e.g. `tests/hygiene`), following `tests/hardening`,
`tests/telemetry` and `tests/continuity`'s pattern.

## 4. Requirements

### 4.1 Delete the dead provider forks

| ID | Requirement |
|---|---|
| **FR-001** | Delete the six named `*-dashscope.yaml` recipes. |
| **FR-002** | Re-run the unique-rule audit against the tree at PR time. |

**FR-001.** `recipes/impl-dashscope.yaml`, `recipes/review-dashscope.yaml`,
`recipes/spec-code-dashscope.yaml`, `recipes/spec-draft-dashscope.yaml`,
`recipes/spec-research-dashscope.yaml` and `recipes/ui-check-dashscope.yaml`
are deleted. `tests/run:538`'s loop drops `spec-draft-dashscope` from its
list and `tests/run:549`'s loop drops `impl-dashscope`, `review-dashscope`
and `spec-code-dashscope` from its list (§2); both loops' remaining entries
are unchanged.
*Acceptance:* none of the six paths exist on the branch; `bash tests/run`
passes with no change to what either surviving loop asserts about the
recipes it still names.

**FR-002.** Before deleting, the implementing PR's description records a
diff of each of the six against its nearest base recipe (§2's pairing:
`review-dashscope.yaml` against `pr-review.yaml`,
`spec-code-dashscope.yaml` against `spec-verify.yaml`,
`ui-check-dashscope.yaml` against `ui-check-code-aware.yaml`, and the other
three against their same-stem base) and states explicitly whether anything
beyond stale/hardcoded duplication or a now-moot escalation note was found.
This specification's own audit (§2) found nothing to fold forward; FR-002
exists so a change landing between this spec and the implementing PR is not
silently lost.
*Acceptance:* the PR description contains this diff summary for all six
files, one line each, before the deletion commit.

### 4.2 `tests/run` recipe lint

| ID | Requirement |
|---|---|
| **FR-003** | Every non-`*.bak*` recipe file declares `extensions:`. |
| **FR-004** | A description names another model only via an escalation word. |
| **FR-005** | Every `goose_model` exists, served, under its `goose_provider`. |
| **FR-006** | No `{{ }}` in `instructions:`; `This run` is final if declared. |
| **FR-007** | `*.bak*`-glob files are never opened by the lint. |
| **FR-008** | Wired into `bash tests/run` as a gate. |

**FR-003.** A new `libexec/gsp-recipe-lint` reads every regular file under
`recipes/` except one matching the glob `*.bak*` (FR-007). It considers only
files ending in `.yaml` recipe candidates and fails, naming the file, if it
has no top-level `extensions:` key — the exact failure mode issue #31 names
(a recipe with no `extensions:` inherits all 10 globally-enabled ones,
`config.yaml`'s `extensions:` block, §2).
*Acceptance:* a fixture recipe with no `extensions:` key fails the lint by
name; every file currently under `recipes/` (post FR-001) passes.

**FR-004.** The lint reads each recipe's `description:` field (a scalar or
a folded `>-` block) and its own pinned `goose_provider:`/`goose_model:`
under `settings:`. Any OTHER known model or provider name found in the
description (matched against `libexec/models.json`'s registered model and
provider identifiers, plus their common short forms — "Opus", "Sonnet",
"Terra", "Sol", "Luna") fails the lint UNLESS EITHER the match equals the
recipe's own pinned `goose_provider:` or `goose_model:` (naming the rung
you are already on is never a violation, regardless of wording), OR one
of `escalate`, `escalates`, `escalating`, `fallback`, `override`,
`overrides` precedes that mention anywhere earlier in the same sentence
(case-insensitive) — OD-GSP-HYG-001-003's interim rule (§0.3). A sentence
boundary is a period followed by whitespace or end of field, so a
version's internal period (`gpt-5.6-sol`) never splits one.
*Acceptance:* `docs.yaml`, `pr-fix.yaml`, `spec-write.yaml` and
`spec-draft.yaml`, as they read today, all pass (their second mention is
escalation-qualified). `pr-review.yaml` and `spec-author.yaml`, which each
name their own pinned provider ("DashScope") with no escalation word
anywhere, also pass (self-pin exemption). A fixture description naming a
second model with no such lead-in and no match to its own pin fails,
naming the file and the unqualified mention.

**FR-005.** For every recipe with a `settings.goose_model`, the lint
confirms `"<goose_provider>/<goose_model>"` is a key in
`libexec/models.json` with `served_on_plan: true`, reusing
`libexec/gsp-models`'s existing registry-lookup logic (the same check
`gsp-models ladder-lint` already applies to ladder rungs, ENS-GSP-TELE-001)
rather than re-implementing model-name matching a second time.
*Acceptance:* every recipe under `recipes/` (post FR-001) passes against
the committed `libexec/models.json`. A fixture recipe pinning an
unregistered or `served_on_plan: false` model fails, naming the file and
the `provider/model` pair.

**FR-006.** The lint treats a recipe's `instructions:` block as STATIC. For
a recipe that declares a literal `## This run` heading — matched against
each line of `prompt:` with its YAML block-scalar indentation stripped,
since the heading lives inside a `prompt: |` block and is never at column
0 — it also treats each part of `prompt:` before that heading as STATIC
and everything from the heading to end of file as FINAL. For a recipe
with no such heading, it does not classify `prompt:` text. It fails,
naming the file and line, on any `{{ ... }}` token in a static region —
EXCEPT for a file on OD-GSP-HYG-001-002's exception list (§0.2):
`impl.yaml`, `pr-fix.yaml`,
`retro.yaml`, `spec-author.yaml`, `ui-check-code-aware.yaml`. A recipe not
on the list has no `instructions:` interpolation, whether or not it declares
`## This run`.
*Acceptance:* `pr-review.yaml` and `spec-review.yaml`, after FR-009/FR-010,
pass with zero static-region matches. A fixture recipe with a `{{ p }}` in
its `instructions:` block before its `## This run` heading, not on the
exception list, fails by name and line. A fixture with that heading and a
`{{ p }}` in `prompt:` before it also fails by name and line. A fixture
matching an exception-list name with the first violation passes (proving the
allowlist, not a universal pass, is what lets it through). Removing a name
from the list and re-running against its unmodified recipe fails — proving
the list is the only reason it passes today, not a bug in the detector.

**FR-007.** While enumerating regular files under `recipes/`, the lint
skips any filename matching `*.bak*` (e.g.
`recipes/impl.yaml.bak.2026-09-30`) entirely — never opened, never reported
missing an `extensions:` key or anything else.
*Acceptance:* a fixture directory with one valid recipe and one
`*.bak.1*`-suffixed copy of an invalid one: the lint passes, reporting
nothing about the `.bak` file.

**FR-008.** `tests/hygiene` (new, sourced by `tests/run` ahead of the
corpus cases, matching `tests/hardening`/`tests/telemetry`/
`tests/continuity`'s existing placement and rationale) runs
`libexec/gsp-recipe-lint` against this repository's own `recipes/`
directory as its final case, in addition to the fixture-based unit cases
for FR-003 through FR-007.
*Acceptance:* `bash tests/run` exits 0 on this branch; reverting any one of
FR-001, FR-009 or FR-010 and re-running `bash tests/run` fails on this
case, naming the regressed file.

### 4.3 Cache-friendly layout

| ID | Requirement |
|---|---|
| **FR-009** | `pr-review.yaml`: static text first, one final run section. |
| **FR-010** | `spec-review.yaml`: same reorder. |

**FR-009.** `recipes/pr-review.yaml` is restructured so that: (a) every
sentence in `instructions:` that today interpolates `{{ round }}`
(lines 79, 171), `{{ prior_findings }}` (104), `{{ previous_reviewed_sha }}`
(117-119) or `{{ case_file }}` (121) is reworded to refer to the concept
(e.g. "this round", "the round number given below") without interpolating
the live value there — the value itself is read once, in the final
section; `prompt:`'s "the unsettled block above" (line 230) is also
reworded to name that block directly (e.g. "the UNSETTLED FROM EARLIER
ROUNDS block below"), since (b) moves it out of the spatial relationship
"above" assumes; (b) the static output-format spec currently at the tail
of `prompt:` (lines 212-250: Verdict, Findings, Prior findings, Coverage,
Not verified) moves ahead of every interpolated value; (c) a single `##
This run` heading, placed last, carries every parameter this recipe
declares (`pr`, `repo`, `round`, `decisions`, `constitution`, `reading`,
`focus`, `previous_reviewed_sha`, `case_file`, `prior_findings`) and
nothing else. No requirement's observable behaviour changes: the same
inputs still produce a reviewer run with the same ORDER OF WORK, severity
rules, round budget, bundling rule, owner-decision handling and output
shape — this is a reordering and rewording of where a value is read and
named, not a change to what the reviewer is told to do. `version:` is
bumped from `2.2.0`.
*Acceptance:* FR-006's lint passes on this file with the exception list
NOT applied to it (proving it earned a real pass, not an allowlisted one).
`tests/run:532-533` (parameter keys), `tests/run:542-543` (delegated-
decision OWNER grading), `tests/run:549-552` (`gsp reading pack` /
cite-range rules) and `tests/run:557` (indent-filter check) all still pass
unmodified — proving the content these assertions check survived the
reorder, not just the lint. A reviewer invocation's rendered prompt for
round 1 and round 3 (fixture `goose_run`, no real model call) is diffed
against its pre-change text and asserted to carry the same set of
sentences, only reordered, with the reworded spots confirmed to contain no
`{{ }}` any more, and the former "above" reference confirmed to name its
block directly instead.

**FR-010.** `recipes/spec-review.yaml` gets the identical treatment:
`{{ round }}` (line 68), `{{ previous_reviewed_sha }}` (97) and
`{{ case_file }}` (101) in `instructions:` are reworded to not interpolate
there; the static output-format spec (lines 166-188) moves ahead of the
interpolated block (147-164) into a single trailing `## This run` section
carrying `pr`, `repo`, `round`, `decisions`, `constitution`, `reading`,
`focus`, `previous_reviewed_sha`, `case_file`. No behaviour change, same
bar as FR-009. `version:` is bumped from `2.1.2`.
*Acceptance:* same shape as FR-009's: lint passes unallowlisted;
`tests/run:532` (reading/constitution/decisions keys, this file is not in
that specific loop but shares the pattern), `tests/run:542-543`,
`tests/run:549-552` and `tests/run:557` all still pass for this file's
name where they already name it; a before/after rendered-prompt diff shows
reordering only.

### 4.4 Single fallback owner

| ID | Requirement |
|---|---|
| **FR-011** | Remove `fallback_provider`/`fallback_model` from `config.yaml`. |
| **FR-012** | README documents gsp's ladder as the sole routing authority. |

**FR-011.** `config.yaml:52-53` (under `providers.chatgpt_codex`) and
`config.yaml:58-59` (under `providers.claude-acp`) — the `fallback_provider:
dashscope` / `fallback_model: qwen3.8-max` pairs — are deleted. No other
key in either provider block changes. `providers.dashscope` (`config.yaml`
around line 60) is unaffected; it carries no `fallback_*` keys of its own
to remove.
*Acceptance:* `config.yaml` parses as YAML; `grep -c fallback_ config.yaml`
is 0; `chatgpt_codex.enabled`, `.model`, `.configured` and the equivalent
`claude-acp` fields are unchanged.

**FR-012.** `README.md:78-125` ("Redirection to Alibaba when Codex or
Claude hit quota") is rewritten to state, as a decision rather than an open
question: Goose's provider-level fallback is removed from `config.yaml`
(FR-011) because `gsp`'s own ladder already names the next rung
deterministically and always passes it as an explicit `--provider`/
`--model` CLI flag on every `goose run` call (`bin/gsp:1138-1139`,
`:1144-1145`, cited in §2) — the two layers could disagree (issue #34's
problem statement) and the provider-level layer was never the one actually
redirecting a run, since an explicit flag always wins (`README.md:74`'s
existing rule). The surrounding subsections this change does not affect —
"Duplicate rungs are now collapsed," "A missing key is now decided once,"
the caveat about a
wrong key at rung 1 — are left in place; they describe `gsp`'s ladder
behaviour, which is unchanged by this unit.
*Acceptance:* `README.md` no longer describes `config.yaml`'s
`fallback_provider`/`fallback_model` as an active, independent layer; it
states plainly that `gsp`'s ladder is now the only one. No other README
section referencing the ladder, the balanced-rotation table, or the
specification model ladder is altered.

### 4.5 Implementing-PR hand-off

| Requirement | PR-body evidence |
|---|---|
| §4.1 audit | One nearest-base diff summary for each deleted file. |

## 5. Non-goals

No recipe generation from manifests, no `roles/<role>.yaml` compiler, no
shared-fragment composition and no retiring `.bak.*` files beyond what
`.gitignore` already does — all of issue #40, explicitly deferred by the
problem statement's own non-goals line. No change to
`recipes/ui-check-code-aware.yaml` (OD-GSP-HYG-001-004, §0.4) — it stays
(accepted by the owner 2026-10-06). No reorder of `recipes/spec-author.yaml` or
`recipes/pr-fix.yaml` (OD-GSP-HYG-001-001, §0.1) — left for a future unit.
No migration of the five recipes on FR-006's exception list
(OD-GSP-HYG-001-002, §0.2) off that list — a future unit's job, one at a
time. No change to `ladder_for`, `reviewer_pair`, `balanced_rungs`,
`dashscope_configured`, or any other part of `gsp`'s own ladder logic in
`bin/gsp` — FR-011/FR-012 remove a second, independent routing layer; they
do not touch the one that remains. No change to `libexec/models.json`'s
schema or contents, and no change to `libexec/gsp-models`'s existing
`lint`/`ladder-lint` commands beyond FR-005 calling into the latter's
lookup. No fix for the cross-machine "installed `spec-author.yaml` pins
Terra while describing GLM-5.2" drift issue #31 also names (§2) — that is
a sync-drift problem for `gsp-recipe-sync` (ENS-GSP-HARD-001 FR-024), not a
lint over this repo's own files. No change to ENS-GSP-CONT-001's case file,
round cap, or review-base freshness, and no change to ENS-GSP-TELE-001's
`gsp usage` beyond reading its already-shipped per-role `cache_read_share_pct`
field for §6's re-measure command.

## 6. Success metric

**Primary metric: PR Reviewer cache-read share**, the figure issue #29's
own "Done when" names and the one unit this work is tracked under in the
owner's overnight plan (#48, comment 5920633924, "D · recipe hygiene ...
PR Reviewer cache-read 72% -> >= 85%").

**Baseline** (issue #48, comment
https://github.com/agabuza/goose-config/issues/48#issuecomment-5920608121,
snapshot taken 2026-10-01 before any overnight change): **PR Reviewer
cache-read share 72%** (Spec Reviewer 78% and Spec Author 91% are secondary
context from the same table, not this unit's primary figure).

**Target:** >= 85%, measured the same way, over a comparable 7-day window
after rollout (the `--days 7` trailing window `gsp usage` already computes;
not an all-time figure).

**Re-measure command** (reads only
`~/.local/share/goose/sessions/sessions.db` via the existing, shipped `gsp
usage` report; no network, no model call):

    gsp usage 7 --json | python3 -c "
    import json, sys
    rep = json.load(sys.stdin)
    row = next((r for r in rep['roles'] if r['role'] == 'PR Reviewer'), None)
    print('PR Reviewer cache-read share:',
          'no data' if row is None else '%s%%' % row['cache_read_share_pct'])
    "

Run a few days after the implementing PR merges and `pr-review.yaml`'s new
version has handled enough real rounds to be representative; compare the
printed share against the 72% baseline and the 85% target above.

## 7. Acceptance

This specification is satisfied when:

1. Every requirement in §4 has a corresponding case in `tests/hygiene`
   (sourced by `tests/run`) exercising its stated acceptance criterion,
   using fixture recipe files — no network call, no model call, no
   dependency on a live `$GSP_CACHE`.
2. `bash tests/run` exits 0. (The `tests/run:261` `bin/gsp` execute-mode
   failure earlier rounds carved out here no longer reproduces on this
   unit's base branch — PR #61 fixed the repo's execute bits — so no
   carve-out applies.)
3. Every file under `recipes/` still parses as YAML.
4. No line added or modified by the implementing change exceeds 80
   columns.
5. No file's execute mode changes relative to this unit's base branch,
   except where a requirement explicitly adds a new executable script
   (`libexec/gsp-recipe-lint`).
6. `recipes/pr-review.yaml` and `recipes/spec-review.yaml` each have their
   `version:` bumped from this unit's base branch — `pr-review.yaml` from
   `2.2.0`, `spec-review.yaml` from `2.1.2`; no other recipe's `version:`
   changes as part of this unit (§0.1, §5).
7. The PR carries no secret, key or token, and `.gitignore` is unchanged or
   only extended, never narrowed.
8. The six files named in FR-001 are absent from the tree, and
   `tests/run:538`/`tests/run:549`'s lists no longer name any of them
   (§2, §4.1).
9. `config.yaml` carries no `fallback_provider`/`fallback_model` key
   (FR-011) and `README.md:78-125` documents why (FR-012).
10. The owner has reviewed and accepted, changed or rejected
    OD-GSP-HYG-001-001 through -004 before the implementing PR is merged
    (§0); the PR MAY be opened and iterated on beforehand. This
    specification PR itself is never self-merged.

## 8. Version history

| Version | Date | Change |
|---|---|---|
| 1.0.4 | 2026-10-06 | Owner accepted OD-GSP-HYG-001-001 through -004. |
| 1.0.3 | 2026-10-06 | FR-004 self-pin, FR-009 reword, §7 gate, re-cite lines. |
| 1.0.2 | 2026-10-01 | §§2, 4, 7 fix lint scope, pairing, gate, version base. |
| 1.0.1 | 2026-10-01 | Clarified lint scope, exceptions, gate, and hand-off. |
| 1.0.0 | 2026-10-01 | Initial specification. |
