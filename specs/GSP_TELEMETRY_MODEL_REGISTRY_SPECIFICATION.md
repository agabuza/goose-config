# GSP Telemetry — Model Registry and Decision-Grade `gsp usage`

**Specification ID:** ENS-GSP-TELE-001
**Status:** `Proposed` — binds drafting nothing: building the implementing PR
MAY begin once this specification reaches Ready, per the owner's standing
2026-10-01 instruction not to wait on merge for the high-impact backlog.
Merging that PR MUST NOT happen until OD-GSP-TELE-001-001 (`specs/README.md`
§8) is accepted, changed or rejected by the owner.
**Version:** 1.0.0

## 1. Purpose

`gsp usage` cannot steer routing or cost decisions today. Issue #27 (R11,
P1, sev:high, milestone "Phase 1 - Trustworthy signals & owner flow") found
that costs are missing for over a third of calls, tiers are misclassified
for a majority of them, and the table itself is visually corrupt. This unit
gives `bin/gsp` one registry of model facts and makes `gsp usage` honest
about what it does and does not know, without touching which provider or
model actually gets called.

## 2. Evidence

- **`tier()` mislabels most non-FRONTIER/STANDARD/ECONOMY traffic as `?`.**
  `TIER` (bin/gsp:2369-2371) names six models across three tiers only; it
  has no `HEAVY` entry despite config.yaml:3-7 declaring five tiers
  including `HEAVY -> DeepSeek-V4-Pro`. `deepseek-v4-pro-0813`,
  `deepseek-v4-pro`, `deepseek-v4-flash`, `deepseek-v4.1-flash` and
  `glm-5.2` all fall through to `tier()`'s `"?"` default (bin/gsp:2372).
  Measured against the live `~/.local/share/goose/sessions/sessions.db`
  (2026-10-01): those five model names alone account for 5,503 of 27,600
  `usage_ledger` rows (20% all-time; the retrospective window cited by
  issue #27 measured 50%).
- **The `qwen` substring heuristic mislabels paid models LOCAL.** The same
  line, `tier()`'s fallback `"LOCAL" if m and ("granite" in m or "qwen" in
  m or "ornith" in m)`, classifies `qwen3.8-max` (977 live calls),
  `qwen3.8-flash`, `qwen3.7-plus` and `qwen3.6-flash` as LOCAL purely on
  the substring, alongside the genuinely-local `qwen2.5-coder:14b`.
- **claude-acp rows under-report tokens.** The usage query
  (bin/gsp:2374-2377) sums `input_tokens`/`output_tokens` only. Measured
  against the live ledger: `claude-sonnet-5[1m]` shows
  `input_tokens+output_tokens` = 4,379,424 across 220 calls, while its
  `total_tokens` column sums to 521,950,675 — two orders of magnitude
  higher. `claude-opus-5[1m]` shows the same pattern: 2,340,813 summed vs.
  320,902,317 in `total_tokens` across 109 calls. The driver is
  `claude-acp` (config.yaml:54); every claude-acp row is undercounted this
  way.
- **Fixed-width columns overflow and merge.** The table formatter
  (bin/gsp:2384, 2388-2389) writes adjacent numeric fields as
  `f"{...:>12,}{...:>9,}"` with no literal separator between them. A
  Python format width is a floor, not a cap: once a comma-formatted value
  is wider than its column's stated minimum, it runs straight into the
  next field with no gap, which is how issue #27 got
  `142,268,0511,757,550` out of what should have been two numbers.
- **No registry exists anywhere in this repo.** `usage_ledger.cost_source`
  is `NULL` or `'estimated'` for every live row (no `sqlite3` binary on
  this host; queried via `python3`'s `sqlite3` module); no pricing table
  exists under `libexec/`, `custom_providers/`, or `config.yaml`.
- **A ladder naming an unserved model has already cost real time.**
  config.yaml:27-31: on 2026-09-15, three model names present in the
  ladder — `qwen3-coder-plus`, `qwen3-coder-flash`, `deepseek-v4-flash` —
  returned `404 model_not_found` on every call, because none exists on
  the token plan actually configured. The served set lives in
  `custom_providers/dashscope.json`; nothing today cross-checks the
  ladder against it.
- **Owner baseline, issue #48 comment 2026-10-01**
  (`#48#issuecomment-5920608121`): ledger turns 8,598; turns with a
  recorded cost 5,736 (67%); compaction turns 0 (confirmed live: all
  27,600 `usage_ledger` rows have `is_compaction = 0`); per-role turns
  p50/p90/max and cache-read % given for Spec Author, Spec Reviewer, PR
  Reviewer, PR Fixer, Implementer.
- **Per-role metric definitions, verified against the live ledger, not
  assumed.** Role is `sessions.recipe_json` parsed as JSON, its `title`
  key (e.g. `recipes/spec-author.yaml:2` sets `title: Spec Author`,
  matching the #48 table's role names exactly). A turn is one
  `usage_ledger` row. Grouping live rows by session → role this way and
  taking the max per-session row count for "Spec Author" yields exactly
  150 — the pre-hardening `GOOSE_MAX_TURNS` ceiling (config.yaml, pre
  ENS-GSP-HARD-001 FR-009) — confirming the grouping is right, not
  guessed. Cache-read share as median-per-turn
  `cache_read_tokens/total_tokens` reproduces the #48 snapshot's Spec
  Author figure (91%) exactly against the live ledger; the other roles
  differ from their #48 figures only by the amount of traffic recorded
  since the snapshot was taken.

## 3. Scope

In scope: a new registry file, `libexec/models.json`; the `tier()`
function and rendering inside `gsp usage`'s embedded Python
(bin/gsp:2357-2426); a new `libexec/` loader/lint module for the registry
(house rule 2 — new data-structure logic in Python under `libexec/`, with
a test under `tests/`); a lint case in `tests/run` (or a file it sources)
cross-checking `ladder_for`'s rungs against the registry. Out of scope:
`ladder_for`'s rung selection, ordering, or fallback algorithm itself (§5);
`config.yaml`; `custom_providers/dashscope.json`; any requirement of
ENS-GSP-HARD-001, which this unit does not modify; ENS-WORKFLOW-001 and
`agabuza/ensans-storefront` (specs/README.md §1, house rule 6). The gate is
`bash tests/run`, per specs/README.md §3 — this repo has no pnpm/Node
project and `gsp gates` does not apply.

## 4. Requirements

### 4.1 Model registry

| ID | Requirement |
|---|---|
| **FR-001** | `libexec/models.json`: one entry per `provider/model`. |
| **FR-002** | Registry is the only source `tier()`/`usage` consult. |
| **FR-003** | A ladder rung naming an unregistered model: lint failure. |
| **FR-004** | A ladder rung naming a not-served-on-plan model: lint failure. |
| **FR-005** | A ledger model absent from the registry: reported, not guessed. |

**FR-001.** `libexec/models.json` holds one object per model, keyed
`"<provider>/<model>"` (matching `gsp-circuit`'s `key_of` convention,
`libexec/gsp-circuit:167-168`), each carrying: `tier` (one of `FRONTIER`,
`HEAVY`, `STANDARD`, `ECONOMY`, `LOCAL` — the five config.yaml:3-7
declares); `cost_known` (bool); `cost_per_1m_input`,
`cost_per_1m_output`, `cost_per_1m_cache_read` (number or `null`, `null`
iff `cost_known` is `false`); `served_on_plan` (bool); `cost_source` (a
citation string — vendor pricing page and date, or the fixed string
`"subscription"` for a flat-rate plan model — `null` iff `cost_known` is
`false`).
*Acceptance:* a unit test loads `libexec/models.json`, asserts it parses
as JSON, and asserts every entry carries all seven fields with the types
above; a second assertion seeds an entry with `cost_known: true` and a
`null` cost field and asserts the loader rejects it; a third does the
same for `cost_known: false` paired with a non-null cost field.

**FR-002.** `tier()` and every model classification inside `gsp usage`
read `libexec/models.json` exclusively. The hardcoded `TIER` dict and the
`"granite"`/`"qwen"`/`"ornith"` substring heuristic (bin/gsp:2369-2372)
are removed; no second, uncoordinated copy of tier/cost classification
remains anywhere in `bin/gsp`.
*Acceptance:* `grep -c 'TIER = {' bin/gsp` is 0 after the change; a unit
test seeds a fixture registry classifying `qwen3.8-max` as `FRONTIER`
and `qwen2.5-coder:14b` as `LOCAL`, points the loader at it, and asserts
`gsp usage`'s tier lookup returns those tiers verbatim — proving the
classification is registry-driven, not substring-driven.

**FR-003.** A test walks every `"provider model"` rung `ladder_for`
yields, across every recipe `ladder_for` names (bin/gsp:474 onward), and
asserts each rung's model has a matching `"<provider>/<model>"` entry in
`libexec/models.json`; the test fails, naming every missing pair, if any
does not.
*Acceptance:* run that test against the current `ladder_for` and the
implementation's populated registry; it passes. A second run against a
deliberately incomplete fixture registry (one rung's model removed)
fails and names that rung.

**FR-004.** The same test asserts every rung's registry entry has
`served_on_plan: true`; a rung naming a model whose entry is
`served_on_plan: false`, or whose entry is missing (already caught by
FR-003), fails the test — the class of incident config.yaml:27-31
describes, caught before merge instead of after a live 404.
*Acceptance:* seed a fixture registry entry with `served_on_plan: false`
for a model a fixture ladder rung names; run the test; assert it fails
and names that rung. A registry with all rungs `served_on_plan: true`
passes.

**FR-005.** A model name found in `usage_ledger` at report time but
absent from `libexec/models.json` does not raise, crash, or silently
render as `"?"`; `gsp usage` reports it with tier `unregistered` and cost
`unknown`, and both its calls and its tokens count toward the "unknown"
side of the FR-008 coverage line, distinctly from the "lint failure" path
of FR-003/FR-004 (which governs the static ladder, not historical
ledger rows a human may have produced by calling `goose run` directly).
*Acceptance:* seed a fixture `usage_ledger` row naming a model absent
from a fixture registry; run the usage renderer against it (via
`GOOSE_SESSIONS_DB` pointed at the fixture); assert exit 0, a row
printing tier `unregistered`, and that row's call counted in the
coverage line's unknown total.

### 4.2 Decision-grade `gsp usage`

| ID | Requirement |
|---|---|
| **FR-006** | `gsp usage [days] [--json]`. |
| **FR-007** | Width-safe table: columns never merge. |
| **FR-008** | Cost-coverage line: share of calls and of tokens known. |
| **FR-009** | Refuse spend percentages below 90% coverage; say why. |
| **FR-010** | Per role: turns p50/p90. |
| **FR-011** | Per role: compaction count. |
| **FR-012** | Per role: cache-read share. |
| **FR-013** | claude-acp rows: use `total_tokens` when under-reported. |

**FR-006.** `gsp usage` accepts an optional positional `[days]` (default
7, unchanged from today) and an optional `--json` flag, in either order.
With `--json`, it prints one JSON document to stdout instead of the text
report, structurally complete — every section the text report carries
(per-model rows, cost-coverage, per-role, delegation health) has a
corresponding JSON key; `--json` never silently drops a section the text
mode shows.
*Acceptance:* `gsp usage --json` and `gsp usage 14 --json` both exit 0
against a fixture `GOOSE_SESSIONS_DB` and produce valid JSON
(`python3 -c "import json,sys; json.load(sys.stdin)"`); a test asserts
the top-level keys `rows`, `cost_coverage`, `roles`, `delegation_health`
and `window_days` are all present; `gsp usage nonsense` still exits
non-zero as today.

**FR-007.** The table's numeric columns are sized so that no two adjacent
values can render without at least one literal space between them,
regardless of magnitude — column width tracks the longest formatted
value actually being printed that run, not a fixed guess.
*Acceptance:* seed a fixture row whose token counts are large enough to
overflow the old 12/9-character fields (e.g. a 13-digit token count);
render the table; assert, by splitting each data row on runs of
whitespace, that the expected number of distinct fields is recovered
(nothing merged). A second fixture with today's typical magnitudes
renders unchanged in column count.

**FR-008.** `gsp usage` prints one cost-coverage line: the share of calls
with a known cost (FR-014 defines "known") and, separately, the share of
tokens with a known cost, each as `<known>/<total> (<pct>%)`. "Tokens"
here means each row's effective token count per FR-013 (input+output
when either is non-zero, else `total_tokens`).
*Acceptance:* a fixture ledger with a mix of known- and unknown-cost rows
of varying token sizes; assert the printed line's two fractions and
percentages match a hand-computed value from the fixture.

**FR-009.** When the calls-coverage share from FR-008 is below 90%, `gsp
usage` omits every spend-percentage figure it would otherwise print (the
per-row `%cost` column, the frontier-tier spend percentage, any other
percentage computed from `cost`) and instead prints one line stating the
coverage percentage and that spend percentages are withheld because of
it. At or above 90%, percentages print as today.
*Acceptance:* a fixture ledger engineered to 80% calls-coverage asserts
the withholding line appears and no `%cost`-style figure appears anywhere
in the output; a second fixture at 95% asserts percentages appear and the
withholding line does not.

**FR-010.** `gsp usage` prints, per role (role = a session's
`recipe_json.title`; sessions with no `recipe_json` or no `title` group
under a literal `(no recipe)` role, never dropped), the p50 and p90 of
that role's per-session turn count (one `usage_ledger` row = one turn)
within the `[days]` window.
*Acceptance:* a fixture ledger with three sessions under one role
(3, 7, 10 rows respectively) and the recipe titles resolved from fixture
`recipe_json`; assert the printed p50/p90 for that role match a
hand-computed percentile of `[3, 7, 10]`.

**FR-011.** `gsp usage` prints, per role, the count of that role's
`usage_ledger` rows with `is_compaction = 1` within the window.
*Acceptance:* a fixture ledger with two roles, one carrying a row with
`is_compaction = 1`; assert that role's printed compaction count is 1 and
the other role's is 0.

**FR-012.** `gsp usage` prints, per role, the median across that role's
turns of `cache_read_tokens / total_tokens` (rows with `total_tokens = 0`
or `NULL` excluded from the median), as a percentage.
*Acceptance:* a fixture ledger for one role with three rows whose
`cache_read_tokens/total_tokens` ratios are 0.40, 0.90, 0.95; assert the
printed cache-read share is the median, 90%, not the mean.

**FR-013.** For any `usage_ledger` row where `input_tokens` and
`output_tokens` are both zero or `NULL` and `total_tokens` is positive,
every figure `gsp usage` derives from that row's tokens (its printed
output-column figure, the grand total, and the tokens side of FR-008's
coverage line) uses `total_tokens` instead of silently contributing zero.
The row's rendered output cell carries a marker (e.g. a trailing `*`)
and, the first time any row needs it, a legend line explains the marker;
the JSON form carries an explicit boolean,
`"tokens_from_total_tokens": true`, on that row instead of a marker.
*Acceptance:* a fixture `claude-acp` row with `input_tokens=0,
output_tokens=0, total_tokens=500000`; render the table and assert the
grand total includes 500,000 and the row is marked; render `--json` and
assert that row's `tokens_from_total_tokens` is `true`.

### 4.3 Never guess a price

| ID | Requirement |
|---|---|
| **FR-014** | "Known cost" means Goose recorded one — never computed. |

**FR-014.** A call's cost is "known" for every purpose in §4.2
(coverage share, per-row cost/`%cost`, grand total) if and only if
`usage_ledger.cost` is non-`NULL` for that row. `libexec/models.json`'s
`cost_per_1m_*` fields are never multiplied against a row's tokens to
manufacture a cost figure for a row `usage_ledger.cost` left `NULL`; the
registry's marginal costs serve lint (FR-003/FR-004) and any future
rate-shopping a human does by eye, not `gsp usage`'s arithmetic. A row
stays "unknown" exactly when Goose itself did not price it, matching the
"never guess a price" requirement literally rather than softening it
into a catalog-rate estimate the registry cannot verify against what was
actually billed (caching discounts, plan specifics). This is
OD-GSP-TELE-001-001 (specs/README.md §8): proposed by this specification
under the orchestrator's 2026-10-01 standing build instruction, not yet
accepted by the owner.
*Acceptance:* a fixture ledger row for a model with a fully-populated,
`cost_known: true` registry entry but `usage_ledger.cost = NULL`; assert
`gsp usage` still reports that row's cost as unknown and excludes it from
the coverage numerator.

## 5. Non-goals

No provider or model re-selection: `ladder_for`'s rung set, order, and
fallback algorithm are unchanged; FR-003/FR-004 add a lint gate, never a
runtime skip. No pricing API calls over the network — every cost figure
in `libexec/models.json` is a static value a human populated, dated and
cited, and `gsp usage` reads it, it never fetches it. No cost alerts or
thresholds beyond FR-009's print-time withholding. No backfill of
historical `NULL` costs already in `sessions.db`. No change to
`ladder_for`'s served-on-plan *routing* behaviour — FR-004 only lints the
ladder against the registry; whether a not-served rung should be skipped
at runtime instead of merely failing a lint check is exactly the kind of
provider re-selection this unit excludes. No change to any requirement
of ENS-GSP-HARD-001, `config.yaml`, `custom_providers/dashscope.json`,
ENS-WORKFLOW-001, or `agabuza/ensans-storefront`.

## 6. Success metric

**Primary metric: cost coverage** — the share of `usage_ledger` calls
with a known cost (FR-014: `cost IS NOT NULL`), matching issue #27's
"Done when: Cost coverage >= 90%" and this specification's own FR-009
threshold.

**Baseline** (issue #48 comment, `#48#issuecomment-5920608121`, snapshot
taken 2026-10-01 before any overnight change): turns with a recorded
cost 5,736 of 8,598 ledger turns = **66.7%**.

**Target:** >= 90%, all-ledger, measured the same way as the baseline
(a whole-table count, not windowed by day — the #48 snapshot did not
window this figure).

**Re-measure command** (run against
`~/.local/share/goose/sessions/sessions.db`, no network, no model call):

    python3 -c "
    import sqlite3, os
    db = os.path.expanduser('~/.local/share/goose/sessions/sessions.db')
    c = sqlite3.connect(f'file:{db}?mode=ro', uri=True)
    tot = c.execute('select count(*) from usage_ledger').fetchone()[0]
    known = c.execute(
        'select count(*) from usage_ledger where cost is not null'
    ).fetchone()[0]
    print(f'{known}/{tot} = {100*known/tot:.1f}%')
    "

Once implemented, `gsp usage <days> --json`'s `cost_coverage.calls`
field (FR-008) reports the same figure windowed by `<days>`, for
day-to-day monitoring between full re-measurements.

## 7. Acceptance

This specification is satisfied when:

1. Every requirement in §4 has a corresponding case in `tests/run` (or a
   file it sources) exercising the acceptance criterion stated above,
   using fixture databases and a fixture `libexec/models.json` — no
   network, no live model call, no dependency on the real `$GSP_CACHE`
   or the real `sessions.db`.
2. `bash tests/run` exits 0.
3. Every recipe under `recipes/` still parses as YAML.
4. No line added or modified by the implementing change exceeds 80
   columns.
5. No file's execute mode changes relative to `main` except where a
   requirement explicitly adds a new executable script.
6. Every recipe touched by the implementing change has its `version:`
   bumped from the value on `main`.
7. The PR carries no secret, key or token, and `.gitignore` is unchanged
   or only extended, never narrowed.
8. `libexec/models.json` contains no `null` cost field on an entry
   marked `cost_known: true`, and no non-null cost field on an entry
   marked `cost_known: false` (FR-001).
9. The owner has reviewed and accepted OD-GSP-TELE-001-001 before the
   implementing PR is merged (FR-014); the PR MAY be opened and iterated
   on beforehand. This specification PR itself is never self-merged.

## 8. Version history

| Version | Date | Change |
|---|---|---|
| 1.0.0 | 2026-10-01 | Initial specification. |
