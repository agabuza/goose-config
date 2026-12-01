# GSP Telemetry — Model Registry and Decision-Grade `gsp usage`

**Specification ID:** ENS-GSP-TELE-001
**Status:** `Proposed` — binds drafting nothing: building the implementing PR
MAY begin once this specification reaches Ready, per the owner's standing
2026-10-01 instruction not to wait on merge for the high-impact backlog.
OD-GSP-TELE-001-001 is accepted; merge of the implementing PR is no longer
blocked by it. v1.0.5 adds §4.4-§4.9, the telemetry foundations §1's second
paragraph names; OD-GSP-TELE-001-002 is `proposed` — the one default this
amendment changes (a run ledger is archived whatever `GSP_RETRO` says),
recorded for owner ratification and gating nothing. v1.0.6 answers round
1: FR-017 now states a rule rather than a closed list of commands, so it
can no longer disagree with FR-015, and §2 enumerates the cap record's
keys in full. v1.0.7 answers round 2: FR-017's third bullet no longer
claims a delegating command writes no row under its own name, which
contradicted its own acceptance case and the tree. v1.0.8 answers
issue #230 (empty retro response): FR-024 adds an `empty` outcome
that is not retried, keeps the deterministic report on disk under
`$RETRO_DIR`, and bounds it to what granite-agent's context window
can read. OD-GSP-TELE-001-003 records the byte cap, accepted on
merge (H-07).
**Version:** 1.0.8

## 1. Purpose

`gsp usage` cannot steer routing or cost decisions today. Issue #27 (R11,
P1, sev:high, milestone "Phase 1 - Trustworthy signals & owner flow") found
that costs are missing for over a third of calls, tiers are misclassified
for a majority of them, and the table itself is visually corrupt. This unit
gives `bin/gsp` one registry of model facts and makes `gsp usage` honest
about what it does and does not know, without touching which provider or
model actually gets called.

v1.0.5 extends the same rule from one command to the telemetry it reads.
`gsp` records a great deal and can join none of it to the work it paid
for: no row it writes carries a PR, a round or a run id (§2). Three logs
grow without limit and are reported all-time, so dead regimes skew
today's rates. The archive of per-command ledgers is gated behind a
retrospective nobody asked for, so it has not run in five weeks. And two
figures in `gsp usage` are still stated more confidently than they are
known — a missing cache-read count printed as `0%`, and two
incompatible token bases added together. §4.4 to §4.8 fix those four
things and nothing else.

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
- **claude-acp rows under-report tokens; every other model's
  `total_tokens` exactly equals `input_tokens+output_tokens`.** The usage
  query (bin/gsp:2374-2377) sums `input_tokens`/`output_tokens` only.
  Measured against the live ledger, grouped by model: `claude-sonnet-5[1m]`
  sums `input_tokens+output_tokens` = 4,436,746 across 221 calls while its
  `total_tokens` sums to 527,434,716; `claude-opus-5[1m]` sums 2,340,813
  vs. 320,902,317 across 109 calls. Every other model in the ledger
  (`gpt-5.6-terra`, `gpt-5.6-sol`, `gpt-5.6-luna`, `deepseek-v4-pro-0813`,
  `muse-spark-1.3-contributor`, `granite-agent`, `deepseek-v4.1-flash`,
  `qwen3.8-max`, `glm-5.2`, `deepseek-v4-pro`, `deepseek-v4-flash`,
  `qwen2.5-coder:14b`, `granite-agent:latest`, `ornith:9b`,
  `granite4.1:8b`, `qwen3.8-flash`, `qwen3.7-plus`, `qwen3.6-flash`) has
  `sum(total_tokens) - sum(input_tokens+output_tokens) = 0` exactly. The
  driver is `claude-acp` (config.yaml:54): only its rows populate
  `total_tokens` independently of `input_tokens`/`output_tokens`, and only
  there does `total_tokens` exceed their sum — the discriminator FR-013
  must use is that inequality, not whether `input_tokens`/`output_tokens`
  happen to be zero.
- **A `usage_ledger` row carries no provider column; only its parent
  session does.** `usage_ledger`'s live schema (`sqlite_master`) has
  `model`, the token columns, `cost` and `session_id` — no `provider`.
  `sessions.provider_name` is the only provider identity available, and
  it is reachable only by joining `usage_ledger.session_id = sessions.id`.
  Keying or grouping by `model` alone — as `tier()`'s fallback does today,
  and as FR-005 originally specified for ledger rows — cannot distinguish
  two providers that happen to serve a same-named model at different
  tiers or cost (e.g. a `muse-spark-1.3-contributor` model offered by both
  a `muse-high` and a `muse-low` provider).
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

- **Nothing `gsp` writes can be joined to the work it paid for.**
  Measured on this host, 2026-11-13. A `fallback.log` row is six
  tab-separated fields — timestamp, recipe, rung, result, exit status,
  recipe version — written at bin/gsp:936, :1742, :2148 and :2342; a
  `run-<id>.ledger` row is the same six with seconds in place of the
  version (:2348); `incidents.log` is timestamp, pid, kind, a free-text
  subject, result and detail (`incident()`, :218);
  `cap-invocations.jsonl`'s last record carries ten keys — `session_id`,
  `recipe`, `title`, `effective_cap`, `source`, `provider`, `status`,
  `turns`, `working_dir` and `recorded_at` — every one of them written
  by the `append_history` call at libexec/gsp-calibration:722. Not one
  of the four carries a
  PR number, a round number or a run id, and Goose's own `usage_ledger`
  — the only token data there is — is keyed by session alone. Cost per
  PR, per round or per command is therefore not computable from what is
  recorded; `gsp retro <hours>` windows by time and attributes nothing.
- **The three logs are never pruned.** On this host, 2026-11-13:
  `fallback.log` holds 2,565 rows back to 2026-09-02, `incidents.log`
  1,602 rows back to 2026-09-03, `cap-invocations.jsonl` 696 records
  back to 2026-10-06. No code path trims any of them: `gsp clean`
  (ENS-GSP-PROV-001 FR-011..FR-013) sweeps whole files — locks, states,
  run ledgers, gate temporaries, attempt logs — and none of these three
  is among them.
- **All-time tallies misreport today's ladder.** `gsp fallbacks` tallies
  the whole file (bin/gsp:4797-4802). Of the 2,565 rows, 878 (34%) fall
  in the last 30 days. `chatgpt_codex`'s rung reads 518 `ok` of 864 rows
  (60%) all-time but 145 of 350 (41%) over the last 30 days, with
  `skip-cooldown` 80 all-time against 79 in that window — the all-time
  figure is two thirds history. `muse-high` and `muse-low` contribute 49
  rows all-time and 0 in the last 30 days, and `dashscope` 345 against
  91: dead and shrinking regimes are counted into today's rate.
- **The archive of run ledgers is gated behind a flag every profile sets
  to 0, so it stopped running five weeks ago.** `gsp_exit_retro`
  (bin/gsp:4340-4358) returns at `[[ ${GSP_RETRO:-0} == 1 ]] || exit $st`
  (:4347) before `retro_ledger_append` (:4169) is ever reached. On this
  host, `$CACHE/retro/ledger.tsv` was last written 2026-10-06 15:43 and
  holds 1,252 rows, while 737 orphan `run-*.ledger` files holding 1,008
  rows span 2026-10-06 to 2026-11-13. Worse, 360 of those 1,252 archived
  rows (29%) carry `clean-sweep` in the command column, because the only
  archiver still running is ENS-GSP-PROV-001 FR-012's janitor, which
  stamps its own name where the command that spent the rows belongs.
- **`claude-acp` reports one row per session, with no cache-read figure
  and no cost.** Live `sessions.db`, last 14 days, 2026-11-13:
  `claude-acp` wrote 120 `usage_ledger` rows across 120 distinct
  sessions — exactly one each — and all 120 have `cache_read_tokens`
  `NULL` and `cost` `NULL`. Per row, the medians are 84 input tokens,
  26,294 output and 3,368,335 `total_tokens`. `chatgpt_codex` over the
  same window wrote 1,962 rows across 120 sessions with zero `NULL` in
  either column, and its `sum(total_tokens)` equals
  `sum(input_tokens+output_tokens)` exactly (41,650,157) while
  15,489,792 cache-read tokens sit outside that sum.
- **A `NULL` cache read is printed as `0%` — a false figure, not an
  unknown one.** `libexec/gsp-usage:238` computes
  `float(cache_read or 0) / total` per row. Over the same 14 days, every
  row of three roles served only by `claude-acp` — Spec Author (18
  rows), PR Fixer (25), Implementer (first push) (13) — and of three
  served only by `ollama` — Workflow Compliance Check (28), Delegated
  Task (3), Test Failure Digest (1) — has `cache_read_tokens` `NULL`,
  and `gsp usage` prints each of those roles a cache-read share of
  `0%`. Mixed roles are dragged rather than falsified: PR Reviewer
  prints 36% where the 909 rows that carry the field median 37%, Spec
  Reviewer 29% against 31%.
- **Two token bases are added together without a warning.** FR-013's
  effective count takes `total_tokens` for a `claude-acp` row and
  `input_tokens + output_tokens` for a Codex one. Over the last 14 days
  that is 957,595,229 tokens against 41,650,157 — a 23:1 ratio between
  quantities that do not measure the same thing, since the Codex figure
  excludes the 15,489,792 cache reads recorded beside it while the
  `claude-acp` figure is the only place that vendor's cached input
  appears at all. Any frontier share, any per-model comparison and the
  grand total mix the two silently.

## 3. Scope

In scope: a new registry file, `libexec/models.json`; the `tier()`
function and rendering inside `gsp usage`'s embedded Python
(bin/gsp:2357-2426); a new `libexec/` loader/lint module for the registry
(constitution H-02 — new data-structure logic in Python under `libexec/`, with
a test under `tests/`); a lint case in `tests/run` (or a file it sources)
cross-checking `ladder_for`'s rungs against the registry. Out of scope:
`ladder_for`'s rung selection, ordering, or fallback algorithm itself (§5);
`config.yaml`; `custom_providers/dashscope.json`; any requirement of
ENS-GSP-HARD-001, which this unit does not modify; ENS-WORKFLOW-001 and
`agabuza/ensans-storefront` (specs/README.md §1, constitution H-06). The gate is
`bash tests/run`, per constitution H-01 — this repo has no pnpm/Node
project and `gsp gates` does not apply.

Added at v1.0.5, in scope: the correlation fields of §4.4 on the four
files `bin/gsp` already writes (`fallback.log`, `run-<id>.ledger`,
`incidents.log`, `cap-invocations.jsonl`) and the readers of those
files (`gsp fallbacks`, `gsp retro`, `gsp incidents`,
`libexec/gsp-calibration`, `libexec/gsp-usage`); a new `libexec/`
Python module for §4.5's retention, with a test under `tests/`
(constitution H-02); the exit-path archive of `gsp_exit_retro`
(§4.6); `gsp fallbacks`'s tally window (§4.7); and `gsp usage`'s
cache-read reporting and token basis (§4.8). Out of scope, added at
v1.0.5: the metrics snapshot and threshold command, which is
ENS-GSP-METRICS-001, drafted in PR #149 against this same base — §4.4
makes the join possible and computes nothing from it; CI; model routing;
and Goose itself — `usage_ledger` and `sessions` are read, never written, and no
column of either is added, so nothing here depends on a Goose change.

**The sibling unit and this one agree, checked.**
ENS-GSP-METRICS-001 (PR #149) was written while this amendment did not
exist and says so: its §2.5 records that the correlation key "is not
here yet", specifies it as used when present and never required
(FR-012), and states that if this amendment lands naming the token
basis `total_incl_cache`, its stamped basis string follows
ENS-GSP-TELE-001. §4.4 FR-015 supplies that key and §4.8 FR-022 names
that basis, so neither document needs a change to the other. Its
FR-027 bounds `$GSP_CACHE/metrics/`, the files it writes itself, and
its own open retention record leaves the retention of files it did not
write — this amendment's §4.5 — outside its scope. (That record is
named in PR #149 and not cited by id here: its file is not in this
corpus until that PR merges, and an unresolvable id is a corpus
warning.) The two retention rules touch no file in common.

**One disagreement, named rather than resolved here.**
ENS-GSP-HARD-001 FR-021's acceptance sentence reads "run a stubbed
command with `GSP_RETRO` unset and assert no file appears under
`$GSP_CACHE/retro/`". §4.6 FR-019 writes `$GSP_CACHE/retro/ledger.tsv`
on every exit, so that sentence as written and FR-019 cannot both hold.
The substance of FR-021 — the retrospective is opt-in, no model call
fires without `GSP_RETRO=1` — is untouched by FR-019, and HARD-001's
own implemented case already tests the narrower property (`ls
"$c"/retro/*.md`, tests/hardening:751-752). Reconciling the sentence is
ENS-GSP-HARD-001's to do, under P-01; this document does not amend
another unit's requirement. The implementing PR raises it (§4.9).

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
declares); `rate_known` (bool); `cost_per_1m_input`,
`cost_per_1m_output`, `cost_per_1m_cache_read` (number or `null`, `null`
iff `rate_known` is `false`); `served_on_plan` (bool); `cost_source` (a
citation string — vendor pricing page and date, or the fixed string
`"subscription"` for a flat-rate plan model — `null` iff `rate_known` is
`false`).
*Acceptance:* a unit test loads `libexec/models.json`, asserts it parses
as JSON, and asserts every entry carries all seven fields with the types
above; a second assertion seeds an entry with `rate_known: true` and a
`null` cost field and asserts the loader rejects it; a third does the
same for `rate_known: false` paired with a non-null cost field.

**FR-002.** `tier()` and every model classification inside `gsp usage`
read `libexec/models.json` exclusively, keyed by the
`"<provider>/<model>"` pair FR-001 defines — never by `model` alone. A
ledger row's provider is `sessions.provider_name` for that row's
`session_id` (FR-005 defines the outcome when that value is missing or
blank). The hardcoded `TIER` dict and the `"granite"`/`"qwen"`/`"ornith"`
substring heuristic (bin/gsp:2369-2372) are removed; no second,
uncoordinated copy of tier/cost classification remains anywhere in
`bin/gsp`.
*Acceptance:* `grep -c 'TIER = {' bin/gsp` is 0 after the change; a unit
test seeds a fixture registry classifying `qwen3.8-max` as `FRONTIER`
and `qwen2.5-coder:14b` as `LOCAL`, points the loader at it, and asserts
`gsp usage`'s tier lookup returns those tiers verbatim — proving the
classification is registry-driven, not substring-driven. A second test
seeds a fixture registry with `provider-a/shared-model` as `FRONTIER`
and `provider-b/shared-model` as `ECONOMY`, seeds two fixture sessions
(one per provider) each with a `usage_ledger` row naming `shared-model`,
and asserts the two rows resolve to their providers' distinct tiers —
proving `model` alone cannot be, and is not, the lookup key.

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

**FR-005.** Every `usage_ledger` row's registry key is
`"<provider>/<model>"`, where `<provider>` is joined from
`sessions.provider_name` via `usage_ledger.session_id = sessions.id` —
`gsp usage` never keys a lookup by `model` alone. There are three
outcomes: (a) the joined `"<provider>/<model>"` key exists in
`libexec/models.json`: reported with that entry's tier and cost; (b) the
join resolves a real provider but the key is absent from the registry:
reported with tier `unregistered` and cost `unknown`; (c) `provider_name`
is `NULL`, empty, or the row's `session_id` matches no row in `sessions`
(an unresolvable provider): reported with tier `unregistered (no
provider)` and cost `unknown`, tallied separately from (b) so a human can
tell a naming gap in the registry apart from a data gap in `sessions`.
None of the three outcomes raises, crashes, or silently renders as bare
`"?"`; a row in outcome (b) or (c) counts its calls and tokens toward the
"unknown" side of the FR-008 coverage line, distinctly from the "lint
failure" path of FR-003/FR-004 (which governs the static ladder, not
historical ledger rows a human may have produced by calling `goose run`
directly).
*Acceptance:* seed a fixture `usage_ledger`/`sessions` pair covering all
three outcomes: (a) a row whose session's `provider_name` and model both
match a fixture registry entry; (b) a row whose session has a real
`provider_name` not paired with that model in the fixture registry; (c) a
row whose session has `provider_name = NULL`. Run the usage renderer (via
`GOOSE_SESSIONS_DB` pointed at the fixture); assert exit 0, correct
tier/cost for (a), tier `unregistered` for (b), tier `unregistered (no
provider)` for (c), and that both (b) and (c) count toward the coverage
line's unknown total.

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
(per provider/model rows, cost-coverage, per-role, delegation health) has
a corresponding JSON key; `--json` never silently drops a section the
text mode shows.
*Acceptance:* `gsp usage --json` and `gsp usage 14 --json` both exit 0
against a fixture `GOOSE_SESSIONS_DB` and produce valid JSON
(`python3 -c "import json,sys; json.load(sys.stdin)"`); a test asserts
the top-level keys `rows`, `cost_coverage`, `roles`, `delegation_health`
and `window_days` are all present, and that each element of `rows`
carries both a `provider` and a `model` field (FR-005); `gsp usage
nonsense` still exits non-zero as today.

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
here means each row's **effective token count**, defined exactly once in
FR-013 and used identically everywhere in §4.2; this line does not
restate that definition.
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
within the `[days]` window, computed by linear interpolation between
closest ranks: for a role's turn counts sorted ascending into
`x[0..n-1]` and a target percentile `p` in `[0, 100]`, let
`r = (p / 100) * (n - 1)`, `lo = floor(r)`, `hi = ceil(r)`,
`frac = r - lo`; the percentile is `x[lo] + frac * (x[hi] - x[lo])` (the
same method `numpy.percentile`'s default `interpolation="linear"` and
Excel's `PERCENTILE.INC` use). A role with `n = 1` reports that single
value for both p50 and p90. The computed value is displayed rounded to
the nearest whole turn (round-half-up: exactly `.5` rounds away from
zero); the value is not truncated before rounding.
*Acceptance:* a fixture ledger with three sessions under one role
(3, 7, 10 rows respectively) and the recipe titles resolved from fixture
`recipe_json`; under the algorithm above `[3, 7, 10]` yields p50 = 7
(`r=1.0`, no interpolation needed) and p90 = 9.4 (`r=1.8`,
`7 + 0.8*(10-7)`), displayed rounded as `9`; assert the printed p50/p90
for that role are exactly `7` and `9` — not `7`/`7`, `7`/`9.4`, or
`7`/`10`.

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

**FR-013.** Every `usage_ledger` row has exactly one **effective token
count**: `total_tokens` (treating `NULL` as 0) if it is strictly greater
than `input_tokens + output_tokens` (treating either `NULL` as 0);
otherwise `input_tokens + output_tokens`. This one predicate covers both
a row whose `input_tokens`/`output_tokens` are both zero or `NULL` while
`total_tokens` is positive, and a `claude-acp` row whose
`input_tokens`/`output_tokens` are both non-zero but far smaller than an
independently-populated `total_tokens` — grounded in the live ledger
(§2), where every non-`claude-acp` model's `sum(total_tokens)` equals its
`sum(input_tokens+output_tokens)` exactly, so the predicate changes
nothing for them. Every figure `gsp usage` derives from a row's tokens
(its printed output-column figure, the grand total, and the tokens side
of FR-008's coverage line) uses this effective count, never
`input_tokens + output_tokens` computed separately. A row whose effective
count came from the `total_tokens` branch has its rendered output cell
carry a marker (e.g. a trailing `*`) and, the first time any row needs
it, a legend line explains the marker; the JSON form carries an explicit
boolean, `"tokens_from_total_tokens": true`, on that row instead of a
marker. A row using the `input_tokens + output_tokens` branch carries no
marker, and in JSON that boolean is `false`.
*Acceptance:* a fixture `claude-acp` row with `input_tokens=0,
output_tokens=0, total_tokens=500000`: the grand total includes 500,000,
the row is marked, and its JSON boolean is `true`. A second fixture
`claude-acp` row with `input_tokens=1000000, output_tokens=1000000,
total_tokens=300000000` (non-zero input/output but `total_tokens` far
larger): assert this row *also* uses 300,000,000 as its effective count,
is marked, and its JSON boolean is `true` — proving the predicate does
not stop applying once `input_tokens`/`output_tokens` are non-zero. A
third fixture row for a non-`claude-acp` model with `input_tokens=100,
output_tokens=50, total_tokens=150`: assert the effective count is 150,
the row is unmarked, and its JSON boolean is `false`.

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
OD-GSP-TELE-001-001, accepted by the owner on
2026-10-01.
*Acceptance:* a fixture ledger row for a model with a fully-populated,
`rate_known: true` registry entry but `usage_ledger.cost = NULL`; assert
`gsp usage` still reports that row's cost as unknown and excludes it from
the coverage numerator.

### 4.4 One correlation record on every row `gsp` writes

| ID | Requirement |
|---|---|
| **FR-015** | One correlation record on every telemetry row `gsp` writes. |
| **FR-016** | The fields are appended; a pre-change row stays valid. |
| **FR-017** | PR, round and session when the invocation has them. |

**FR-015.** Every telemetry row `bin/gsp` writes carries the same six
facts: the run id (`GSP_RUN_ID`, bin/gsp:91), the top-level command
(`$cmd`), the role/recipe, the PR number, the round number and the Goose
session id. Four files carry it, and each appends, after its existing
columns and in this order, exactly the facts it does not already hold:

- `$CACHE/fallback.log` (bin/gsp:936, :1742, :2148, :2342), six TSV
  columns with the recipe in column 2, appends: 7 run id, 8 command,
  9 PR, 10 round, 11 session.
- `$CACHE/run-<id>.ledger` (bin/gsp:2348), the same six columns,
  appends the same five in the same order.
- `$CACHE/incidents.log` (`incident()`, bin/gsp:218), six TSV columns
  and no recipe among them, appends: 7 run id, 8 command, 9 recipe,
  10 PR, 11 round, 12 session.
- `$CACHE/cap-invocations.jsonl` (libexec/gsp-calibration:722), a JSON
  object already carrying the ten keys §2 enumerates — among them
  `session_id`, `recipe` and `title` — gains the keys `run_id`, `cmd`,
  `pr` and `round`.

The run ledger carries the run id in its rows as well as in its file
name, so an archived row (FR-019) still names its run once the file is
gone. No new telemetry file is created and no row is added: this
requirement is about fields on rows that already exist.
*Acceptance:* a fixture `gsp` run under the goose shim that writes to
all four files; assert the TSV rows hold exactly 11, 11 and 12
tab-separated fields respectively, that the run id in each equals
`$GSP_RUN_ID` for that run, that the command column holds the top-level
command, and that the JSONL record carries all four new keys with
`run_id` equal to the same value.

**FR-016.** The fields are appended, never inserted or reordered:
columns 1 to 6 of all three TSV files keep the meaning and the position
they have today, and the JSONL record keeps every key ENS-GSP-CALIB-001
FR-005 writes. A row written before this change — six fields, or a cap
record without the four keys — stays valid input for every reader:
`gsp fallbacks` (bin/gsp:4789-4802), `gsp retro` (:4361),
`gsp incidents` (:4855), `libexec/gsp-calibration` and
`libexec/gsp-usage`. Each reader fills a field the row does not carry
with the same unknown marker a post-change row uses (`-`, or JSON
`null`) and reports it as unknown — never as empty-string data, and
never by failing. One trap is named because today's code has it:
`while IFS=$'\t' read -r ts rec rung cls st ver` (bin/gsp:4790-4791)
assigns every trailing field to its last variable, so `ver` would read
`2.3.0<TAB>...` the moment column 7 exists. Every reader of a widened
file is given one variable per column it reads plus a trailing
catch-all it ignores.
*Acceptance:* one fixture `fallback.log` holding a pre-change 6-field
row and a post-change 11-field row, and one fixture `incidents.log`
and `cap-invocations.jsonl` shaped the same way; run `gsp fallbacks`,
`gsp incidents` and the calibration and usage readers over them; assert
each exits 0, that the pre-change row's recipe version renders in the
version cell as a bare version string (not a tab-joined one), that the
pre-change row reports its PR as unknown, and that the post-change row
reports its PR. A reader given only pre-change rows produces the same
six rendered cells it produces for a post-change row's first six.

**FR-017.** PR, round and session are governed by a rule, not by a list
of commands: at the moment an invocation writes a telemetry row — at a
`goose_run` call, or at an `incident()` that is not one — the row
carries each of the three the invocation already holds, and `-` for
each one it does not. The value is the one that invocation already
resolved — never re-derived for the log and never fetched from GitHub
again. The rule is stated this way because a closed list of commands
cannot stay true as commands are added, and a list that disagrees with
the tree would contradict FR-015's guarantee that a row carries the PR
whenever its invocation has one. Three consequences follow; each was
checked against the tree at v1.0.7.

- **The direct call sites that hold a resolved `$pr`** are `review)`
  (bin/gsp:5001, its `goose_run` at :5347, including the amendment
  rounds it runs at :5209 — ENS-GSP-AMEND-001's `pr-review-amendment`
  and `spec-review-amendment`), `fix)` (:5634, call at :5676),
  `wfcheck)` (:5626, :5631), `define)` (:5867, :5953), `specnew)`
  (:6678, :6840), `feature)` (:6880, :6978), `specloop)` (:7427,
  :7628) and `ready)` (:7235, :7281). Every one already passes that
  `$pr` to the recipe as `--params pr=`, so the fact is in scope at the
  call and costs nothing to log.
- **The direct call sites that hold no PR** write `-` for PR and round.
  `specpr)`'s author call (:7137) and `impl)`'s implementer call
  (:6874) take a spec path and a branch and never resolve a PR number —
  `specpr)` is the command whose author run opens the PR. `build)`'s
  implementer call (:6181) runs before the implementation PR exists;
  its `source_spec_pr` is the merged specification PR it builds from,
  which is provenance for the unit and not the PR the row belongs to,
  and it is not written to the PR column.
- **Delegation moves no row and suppresses none: a row is written under
  the name of the command whose process made the call.** The two
  delegation shapes differ, and only one of them suppresses a name.
  `build-pr)` execs `build` (:6026) and `specreview)` execs `review`
  (:7165): the process *becomes* the other command, so no row is ever
  written under `build-pr` or `specreview`, and the row carries the
  command the process became. The rest delegate by subprocess — `loop)`
  runs `"$0" review` (:7706) and `"$0" fix` (:7718), and `build)`,
  `define)`, `specnew)`, `feature)` and `specloop)` run `"$0" review`
  or `"$0" specreview` the same way (:6224, :6254, :5930, :6822, :6966,
  :7574). A subprocess driver writes a row for each `goose_run` call of
  its own and none for its child's, so it does appear under its own
  name whenever it makes one: `specloop)` (:7628), `define)` (:5953),
  `specnew)` (:6840) and `feature)` (:6978) by the first bullet,
  carrying their `$pr`, and `build)` (:6181) by the second, carrying
  `-`. `loop)` is the one driver that calls `goose_run` nowhere, so it
  alone contributes no `fallback.log`, run-ledger or
  `cap-invocations.jsonl` row under its own name — which does not
  silence it in `incidents.log`, whose rows are not model calls:
  `case_round_cap` files `incident round-cap "${cmd:-gsp} pr#$pr"`
  under `$cmd` (:3244), and that is `loop` when `loop)` drove the
  rounds. Each child is a separate top-level invocation and mints its
  own run id: `GSP_RUN_ID` honours an inherited value but `bin/gsp`
  never exports it (:91), which is exactly what the comment at :88
  means by one id per top-level invocation. The PR column is therefore
  what joins a driver's own rows to its children's — the join FR-015
  exists to make possible — and it is available because every call site
  named here is a first- or second-bullet one.

The round written is the one the invocation already has on hand, by the
single idiom already in the tree. `review)` has `next_round`'s return
(:2906), which is also the number in the findings filename it writes
(:5271). Any command that has just read a findings file takes the round
out of that name, as `fix)` already does at :5658
(`r=$(basename "$ff" .md); r=${r##*round}`): that is the round the
reviewer posted, and it is deliberately not the driver's own loop
counter `$i`, which can differ from it on a PR that already carried
rounds before the driver started. `wfcheck)` and `ready)` hold no
findings file and no round, and write `-` for it while still writing
their PR. The session id is the one `cap_history_write` resolved for
that attempt (:1144, ENS-GSP-CALIB-001 FR-005), `-` when it resolved
none; nothing new is queried from `sessions.db` to fill it, so a
telemetry write still costs no database read. The facts reach
`goose_run` as exported variables, one per fact, because the call runs
inside a subshell that inherits exported values and cannot export back
— `review)` at :5338-5347, and the same shape at :5953, :6840, :6978,
:7628, :7137 and :6874. Every write stays best-effort exactly as it is
today (`2>/dev/null || true`): a correlation field that cannot be
resolved changes no classification, no return code and no path.
*Acceptance:* a fixture `review` run on PR 7 at round 2, with `gh`
stubbed and `goose` shimmed: assert the `fallback.log` row and the
run-ledger row both carry `7` in the PR column and `2` in the round
column, and that the `incidents.log` row the same run files carries the
same run id as both. A second fixture run asserts the second bullet on
a command the first bullet excludes — `impl`, which resolves no PR —
and finds `-` in the PR and round columns of its rows with a non-`-`
run id and command in the same rows. A third asserts the third bullet
on a driver rather than a leaf, in both its shapes: a stubbed
`specloop` on PR 7 whose newest findings file is `pr7-round2.md` writes
one row under `specloop` for its own spec-author call (:7628), carrying
`7` and `2`; the `specreview` child it spawns writes its own row,
carrying `7` under a different run id and — because `specreview)` execs
`review` — under the command name `review`, with no row anywhere under
`specreview`. A fourth asserts the one driver that makes no model call:
a stubbed `loop` on PR 7 adds no `fallback.log`, run-ledger or
`cap-invocations.jsonl` row under the command `loop`, while the
`review` and `fix` children it spawns each add their own; raising
`GSP_CASE_ROUND_CAP` with a reason in that same run asserts the
exception, one `incidents.log` row of kind `round-cap` under `loop`
carrying `7`.

### 4.5 A retention window for the three unbounded logs

| ID | Requirement |
|---|---|
| **FR-018** | A retention window for the three logs nothing prunes. |

**FR-018.** `$CACHE/fallback.log`, `$CACHE/incidents.log` and
`$CACHE/cap-invocations.jsonl` are pruned to a retention window: a row
whose column-1 timestamp (TSV) or `recorded_at` (JSONL) is older than
`GSP_TELEMETRY_RETAIN_DAYS` days — default 90 — is dropped. Five
properties bound it:

- **At most once per day.** The prune runs only when
  `$CACHE/telemetry-prune.stamp` names an earlier day, and only while
  holding `flock` on `$CACHE/telemetry-prune.lock`, so two concurrent
  `gsp` invocations prune once between them and the stamp is written
  inside the lock.
- **Never inside the calibration window.** A `cap-invocations.jsonl`
  record newer than `GSP_CAL_WINDOW_DAYS` days (default 14,
  libexec/gsp-calibration:70, :780-781) is retained whatever the
  retention window says, so lowering the retention below the
  calibration window cannot starve ENS-GSP-CALIB-001's sample.
- **An undatable row is kept.** A row whose timestamp does not parse is
  retained; a prune never destroys what it cannot date.
- **Atomic.** Each file is rewritten to a sibling temporary and renamed
  over the original inside the lock, so a reader sees the whole old
  file or the whole new one. An append that lands between the read and
  the rename is lost — the same best-effort contract every write to
  these files already has (FR-017), stated rather than engineered away.
- **At exit, never during a read.** It runs from the exit path, on no
  read-only reporting command (`retro`, `probe`, `usage`, `status`,
  `fallbacks`, `incidents`, `outbox` — the list bin/gsp:4350 already
  exempts), and is non-fatal: a prune that cannot run leaves every file
  untouched and changes no exit status.

Those three files are the whole list. Nothing else under `$GSP_CACHE`
is pruned by this requirement — in particular the round files
`$CACHE/pr<N>-round<R>.md`, which ENS-GSP-METRICS-001's family C reads
(§3) and which no rule here protects or sweeps; widening the window to
reach them is a change to that unit's inputs and belongs with it.

The row logic is Python under `libexec/`, with a test under `tests/`
(constitution H-02). This prunes ROWS INSIDE three files; `gsp clean`
(ENS-GSP-PROV-001 FR-011..FR-013) sweeps whole files — locks, states,
run ledgers, gate temporaries, attempt logs — and touches none of these
three. The two rules do not overlap, and neither changes the other.
*Acceptance:* a fixture cache holding all three files, each with one row
dated 200 days ago and one dated today, plus cap records dated 20 and 5
days ago; run the prune with `GSP_TELEMETRY_RETAIN_DAYS=90` and assert
every 200-day row is gone, every current row remains, the 20-day cap
record is gone and the 5-day one remains. Run it again immediately and
assert nothing changed (the stamp suppressed it). A third run at
`GSP_TELEMETRY_RETAIN_DAYS=3` asserts the 5-day cap record survives (the
calibration window wins) while a 5-day-old `fallback.log` row does not.
A fourth asserts a row whose timestamp does not parse survives every
window. No case reads the real `$GSP_CACHE`.

### 4.6 Archiving a run ledger no longer depends on `GSP_RETRO`

| ID | Requirement |
|---|---|
| **FR-019** | Archive always; `GSP_RETRO` gates only the model retro. |
| **FR-024** | Empty retro response: no retry; report bounded and kept. |

**FR-019.** `gsp_exit_retro` (bin/gsp:4340-4358) archives the run
ledger and removes it on every exit, whatever `GSP_RETRO` says. Only
`do_retro` — the model call that writes `$CACHE/retro/<label>.md` —
stays behind `[[ ${GSP_RETRO:-0} == 1 ]]` (:4347). The archived rows
carry the command that spent them in `retro_ledger_append`'s column 2
(:4169-4184) and the correlation fields FR-015 appends, and the per-run
file is removed only after the archive returns 0, so no row is archived
twice and none is lost. ENS-GSP-HARD-001 FR-021 is unchanged in
substance: the retrospective is still opt-in and still fires only at
`GSP_RETRO=1`; what stops being opt-in is KEEPING THE ROWS, which cost
no model call in the first place. ENS-GSP-PROV-001 FR-012's
`clean-sweep` archive stays as the backstop for a ledger whose process
died before its trap ran, and should see a small fraction of what it
sees today (§2: 360 of 1,252 archived rows). This is
OD-GSP-TELE-001-002: a default changed, recorded `proposed` for owner
ratification; §4.6 is written to the new default and that record gates
nothing.
*Acceptance:* a stubbed command that calls `goose_run` once with
`GSP_RETRO` unset: assert `$GSP_CACHE/retro/ledger.tsv` gained that
run's row carrying the command name (not `clean-sweep`) and the run id,
that `$GSP_CACHE/run-<id>.ledger` is gone, that no
`$GSP_CACHE/retro/*.md` was written, and that the goose shim's call log
names no `retro` recipe — ENS-GSP-HARD-001 FR-021's property, asserted
again here. A second run with `GSP_RETRO=1` asserts both the archive row
and the retro report. A third, with the archive helper made to fail,
asserts the run ledger is left in place.

**FR-024.** `do_retro`'s own call classifies Goose's literal "Please
resend your message" as `empty`, not `transient` - no same-rung
retry, and no further retro model call this run. Every other
recipe's identical text still classifies `transient`
(`classify_out`, ENS-GSP-LADR-001 FR-011, unchanged for them).
`do_retro` always writes `retro_report`'s own output under
`$RETRO_DIR` and prints its path, summarised or not, and the report
handed to the model is capped at 20000 bytes - measured against
granite-agent's `num_ctx 16384`: `gsp retro 720`'s report ran
166228 bytes, about 50000 tokens, three times that window.
*Acceptance:* a stubbed goose answering empty text: `do_retro` makes
one call, classifies it `empty`, sleeps 0s, and
`$RETRO_DIR/<label>.report` exists and is printed on that path. A
report built past 20000 bytes is truncated before the call is made.

### 4.7 `gsp fallbacks` totals over a window

| ID | Requirement |
|---|---|
| **FR-020** | `gsp fallbacks` totals over a window, 30 days by default. |

**FR-020.** `gsp fallbacks [n] [--days D | --all]`: the two tallies —
"by result" and "by rung" (bin/gsp:4797-4802) — count only rows whose
column-1 timestamp falls within the last `D` days, default 30; `--all`
restores the all-time count. Each tally prints its window and the row
count it covers above itself, e.g.
`-- by result (last 30 day(s), 878 of 2,565 rows) --`, so a reader can
never mistake one for the other. The row listing keeps its `[n]` tail
semantics unchanged. A row whose timestamp does not parse is counted
under `--all` only, and reported once as a count of undated rows.
*Acceptance:* a fixture `fallback.log` with three `fail` rows dated 60
days ago and two `ok` rows dated today: `gsp fallbacks` prints `ok 2`,
prints no `fail` line, and names the window and both counts;
`gsp fallbacks --all` prints `fail 3` and `ok 2`; `gsp fallbacks
--days 90` prints both; `gsp fallbacks 1` still lists exactly one row.

### 4.8 `gsp usage` says unknown, and says which basis

| ID | Requirement |
|---|---|
| **FR-021** | A `NULL` cache read is unknown, never `0%`. |
| **FR-022** | Every row and model carries its token basis. |
| **FR-023** | A figure that mixes bases says so, or is per basis. |

**FR-021.** A `NULL` `cache_read_tokens` means the provider reported no
figure, and `libexec/gsp-usage:238` counts such a row as `0.0` in the
per-role median today. Instead: a row with `cache_read_tokens IS NULL`
is excluded from that median exactly as a row with `total_tokens` 0 or
`NULL` already is (FR-012), and each role reports, in JSON,
`cache_read_share_pct` (the median over the rows that carried the
field, `null` when none did), `cache_read_rows` and
`cache_read_unknown_rows`. The text table prints `-` for a role with no
figure at all and marks a partial one (e.g. `37%` with a marker) when
`cache_read_unknown_rows` is non-zero, with one legend line naming the
two counts. No role prints `0%` over a population that reported
nothing: `0%` means measured zero.
*Acceptance:* a fixture ledger with one role whose three rows all have
`cache_read_tokens` `NULL` and positive `total_tokens`: assert the text
cell is `-`, the JSON `cache_read_share_pct` is `null`,
`cache_read_rows` is 0, `cache_read_unknown_rows` is 3, and `0%`
appears nowhere in that role's row. A second role with ratios 0.40 and
0.90 plus one `NULL` row asserts the printed share is 65% — the median
over the two rows that have the figure — the row is marked partial, and
`cache_read_unknown_rows` is 1. FR-012's own fixture (0.40, 0.90, 0.95,
no `NULL`) still asserts 90%.

**FR-022.** Every row of `gsp usage`'s model table, and every element
of `--json`'s `rows`, carries a token basis: `"io"` when its effective
count is `input_tokens + output_tokens`, `"total_incl_cache"` when it
is `total_tokens` — FR-013's two branches, named. The JSON key is
`token_basis`, and `token_basis == "total_incl_cache"` exactly when
FR-013's `tokens_from_total_tokens` is `true`; that boolean stays, so
FR-013's reader and its test keep working unchanged. The text table
gains no column: FR-013's marker IS the basis, and its legend line
names both bases and what each leaves out — an `io` figure excludes the
row's cache reads, which are recorded separately in `cache_read_tokens`
(15,489,792 of them over the 14 days §2 measures), while a
`total_incl_cache` figure is the vendor's own total, which for
`claude-acp` is about 127 times its row's input plus output and is the
only place that row's cached input is counted at all. These are the two
basis names ENS-GSP-METRICS-001 §2.5 says its own snapshot will stamp.
*Acceptance:* FR-013's three fixtures, re-asserted: each `claude-acp`
row carries `"token_basis": "total_incl_cache"` with
`tokens_from_total_tokens` `true`; the non-`claude-acp` row carries
`"io"` with `false`; the legend line prints once and names both bases.

**FR-023.** A figure that adds effective counts across rows of
different bases says so. `totals` gains `token_basis` — one of `"io"`,
`"total_incl_cache"`, `"mixed"` — and `tokens_by_basis`, an object with
one subtotal per basis present. When the basis is `"mixed"`, the text
total line names it and prints the subtotals as well as their sum, and
FR-008's token-coverage share, which is a share of that same total,
carries the same statement. Any further figure `gsp usage` computes
from tokens across models is either computed per basis or carries the
statement; nothing is suppressed, because a labelled sum is more useful
than a missing one and FR-009's withholding is about cost, not tokens.
*Acceptance:* a fixture ledger with one `io` row and one
`total_incl_cache` row: assert `totals.token_basis` is `"mixed"`, that
`tokens_by_basis` holds both subtotals and that they sum to
`totals.effective_tokens`, and that the printed total line and the
cost-coverage token line both name the mixed basis. A second fixture
whose rows are all `io` asserts `totals.token_basis` is `"io"` and that
no mixed-basis line prints.

### 4.9 Implementing-PR hand-off

Every obligation this document places on the implementing PR's body:

| Requirement | PR-body evidence |
|---|---|
| §4.4 FR-015 | One row from each of the four files, fields numbered. |
| §4.4 FR-016 | A pre-change 6-field row as `gsp fallbacks` renders it. |
| §4.4 FR-017 | A `review` row's PR and round; a driver row and its child's. |
| §4.5 FR-018 | Row counts before and after a prune, and the stamp file. |
| §4.6 FR-019 | `retro/ledger.tsv` gaining a row with `GSP_RETRO` unset. |
| §4.6 FR-024 | A stubbed empty response: one call, `empty`, report on disk. |
| §4.7 FR-020 | Both `gsp fallbacks` tally headers: windowed and `--all`. |
| §4.8 FR-021 | The role table's `-` cell for a role with no figure. |
| §4.8 FR-022 | The `--json` `token_basis` of two rows, one per basis. |
| §4.8 FR-023 | The `--json` `tokens_by_basis` of a mixed-basis window. |
| §3 | The ENS-GSP-HARD-001 FR-021 sentence, raised as §3 names it. |
| §6 | The two counted figures, from the commands §6 names. |
| §7 item 2 | `bash tests/run` exit status, from a fresh checkout. |
| §7 item 4 | `awk 'length>80'` over the diff: no line. |
| §7 item 13 | OD-GSP-TELE-001-002, named as a default awaiting ratification. |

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

Added at v1.0.5: no cost per PR, per round or per command is computed
here — §4.4 makes the join possible and stops there; the unit that
consumes it is ENS-GSP-METRICS-001, PR #149 (§3). No snapshot, threshold or
alert command. No new telemetry file and no new row: §4.4 adds fields
to rows that already exist. No backfill — a row written before the
implementing change carries no correlation record and never gains one,
and every reader reports it as unknown rather than guessing (FR-016).
No change to `gsp clean`'s sweep (ENS-GSP-PROV-001), to the circuit, to
`ladder_for`, or to any recipe's prompt. No change to Goose, to
`usage_ledger` or to `sessions`. FR-014 stands unchanged: no cost is
ever computed from a registry rate, and nothing in §4.8 prices a row.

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

**Secondary metric (v1.0.5): correlation coverage** — the share of
telemetry rows `gsp` writes that carry a run id, and, among rows
written by the eight PR-bearing invocations FR-017 names, the share
carrying a PR number.

**Baseline** (this host, 2026-11-13): 0 of 2,565 `fallback.log` rows, 0
of 1,602 `incidents.log` rows and 0 of 696 `cap-invocations.jsonl`
records — the fields do not exist yet, so coverage is 0% by
construction.

**Target:** 100% of rows written after the implementing change carry a
run id and a command; every row written by a PR-bearing invocation
carries a non-`-` PR.

**Re-measure command** (local, no network, no model call):

    awk -F'\t' 'NF>=7 && $7 != "-" {k++} END {print k"/"NR}' \
      "${GSP_CACHE:-$HOME/.cache/gsp}/fallback.log"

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
   marked `rate_known: true`, and no non-null cost field on an entry
   marked `rate_known: false` (FR-001).
9. The owner has reviewed and accepted OD-GSP-TELE-001-001 before the
   implementing PR is merged (FR-014); the PR MAY be opened and iterated
   on beforehand. This specification PR itself is never self-merged.
10. A test proves FR-016 both ways: one pre-change row and one
    post-change row in the same file, both read without error by every
    reader §4.4 names, with the pre-change row's missing fields
    reported as unknown.
11. The retention of FR-018 runs at most once a day, never prunes
    inside the calibration window and never drops an undatable row,
    proven by the fixtures FR-018 names; no case reads the real
    `$GSP_CACHE`.
12. `$GSP_CACHE/retro/ledger.tsv` gains a run's rows with `GSP_RETRO`
    unset, and no `$GSP_CACHE/retro/*.md` appears and no retro model
    call is made (FR-019) — ENS-GSP-HARD-001 FR-021's substance holds
    at its implemented test.
13. OD-GSP-TELE-001-002 is recorded `proposed` before the implementing
    PR opens, and that PR's body names it as a changed default awaiting
    owner ratification. Merging stays the owner's act (constitution
    H-05); the record gates nothing.
14. A test proves FR-017's third bullet in both shapes: a driver that
    makes its own `goose_run` call appears under its own name beside
    its child's separately-run-id'd row, and a command reached by
    `exec` appears only under the name its process became — nothing
    under `build-pr` or `specreview`.
15. `do_retro`'s own call: an empty response classifies `empty`, not
    `transient`, is never retried, and the deterministic report is
    always on disk with its path printed (FR-024).

**History:** see specs/changes/, newest v1.0.8
