# GSP Calibrated Per-Role Turn Caps

**Specification ID:** ENS-GSP-CALIB-001
**Status:** Proposed — binds drafting nothing. OD-GSP-CALIB-001-001 is
accepted, so no open decision blocks merging the implementing PR.
**Version:** 1.0.5

## 0. Scope notes and open questions

Recorded here so a reviewer can see what was resolved by evidence and
what still needs the owner, without hunting through §2/§4 prose.

**0.1 "Implementer" names two different things.** Issue #66 writes
"Implementer 0/4" for readability. The actual `sessions.recipe_json.title`
for that role, verified live (§2), is `"Implementer (first push)"`
(`recipes/impl.yaml:2`) — `role_of()` (`libexec/gsp-usage:175-193`) keys
on that exact string, trailing whitespace stripped, nothing abbreviated.
This specification uses the real title everywhere a role is named in a
requirement; issue #66's shorthand is not a second, looser key.

**0.2 This does not redefine ENS-WORKFLOW-001.** constitution
H-06 puts behaviour visible to the storefront workflow out of scope for
a hardening change here, reserving only "a change here may harden how
`gsp` runs that workflow." §4.4 forces a capped round's verdict away from
`READY` and off the three-round `DECIDE` escalation path
(`is_decide()`, `bin/gsp:4111-4121`) — it does not touch round counting,
`GSP_SPECLOOP_MAX`/`GSP_LOOP_MAX`, the `DECIDE` packet itself, or the
owner merge gate (ENS-WORKFLOW-001 §5). Preventing a technically
incomplete round from being read as a complete one is the harden side of
that line, not the redefine side, for the same reason FR-014..017 of
ENS-GSP-HARD-001 (the READY-ack mechanism) needed no OD to touch
`READY` handling.

**0.3 Calibration input is scoped by working directory, not by repo
name.** `max_turns_for` (`bin/gsp:1880-1882`) runs for every repo `gsp`
orchestrates, present or future — scoping its calibration to one
hard-coded repo name would silently stop calibrating the day a second
project adopts it. The one exclusion this unit makes is `goose-config`'s
own working directory, because sessions run from inside this checkout
are the orchestrator's self-development traffic, not the workflow
`ENS-GSP-HARD-001`'s floors were calibrated against (specs/README.md §1:
"this corpus does not feed `bin/gsp`'s... constitution_text()"). §2
verifies this exclusion against the live database: 68 sessions in the
storefront-loop window ran with a `goose-config` working directory and
would otherwise have polluted every role's sample.

**0.4 Decided: the success-metric target.** Recorded in
`decisions/OD-GSP-CALIB-001-001.md`.

**0.5 Two of v1.0.3's premises needed checking, and one was half-true.**
The 2026-10-18 retrospective's candidate C23 (sources TOK-8, TOK-3)
asserted that marking cap-reached sessions right-censored "can be
computed today". It cannot. `cap_history_write` (`bin/gsp:1701`) is
reached from exactly one place — `goose_run`'s `ok)` case arm
(`bin/gsp:1279`) — so a session the cap actually stopped classifies
`action_limit` (`classify_out`, `bin/gsp:1942`), never reaches that arm,
and leaves no record to censor. §2 verifies this against the live
history: all three measured `impl` runaways are unlinked, and in no role
does a single in-window session have a record whose turns reach its own
recorded cap. FR-012 is therefore a PRECONDITION of FR-013, not an
enrichment of it, and FR-013 stays latent until FR-012 has accumulated
records. The second premise — that `claude-acp` rows "drag other roles
down" — is correct, but §2 shows its consequence runs opposite to C23's
token claim: excluding `claude-acp` RAISES three of the four measured
caps and lowers only `impl`'s. The saving is `impl`'s alone, and the
other three roles' ceilings go up by 1 to 10 turns.

**0.6 For `impl`, FR-015's guard becomes the whole cap.**
`recipes/impl.yaml:10` pins `goose_provider: claude-acp`, and a
`claude-acp` session writes one `usage_ledger` row for an entire run
(§2) — so `impl`'s turn sample is only ever the ladder's fallback rungs.
FR-014 cuts its 14-day sample from 26 sessions to 7, below FR-002's
minimum of 8, and it stays there while that pin holds. `impl`'s cap is
then set by FR-015's observed-maximum guard on every resolution, with
FR-002's p95 never reached. That is intended, not a degraded path: the
largest run that actually finished is a better ceiling than a p95 over a
sample the cap itself truncated. It is recorded here because a reviewer
reading FR-002 alone would expect `impl` to be calibrated, and it will
not be.

**0.7 FR-015's guard is scoped to the fallback branch, and that leaves
one gap.** C23's wording is "never fall back below the observed ok
maximum", so FR-015 guards FR-002's small-sample fallback only. At or
above `--min-sessions` a role whose uncensored sample is skewed can
still have `ceil(p95 * 1.2)` land below a run that demonstrably
finished, and FR-015 will not raise it. One role is already in that
state by one turn: Spec Reviewer's uncensored maximum is 48 against a
cap of 47 (§2). Extending the guard to both branches is a one-line
change in the same function, and it is left to the owner rather than
taken here because it would move caps C23 does not name. §4.5 makes the
implementing PR report any role in this state from its own run, so the
gap is measured every time rather than assumed to stay one turn wide.

## 1. Purpose

ENS-GSP-HARD-001 FR-007 (merged, not yet installed) gave every role a
static `--max-turns` ceiling calibrated once, on 2026-09-23..30 traffic.
Issue #66 found that applying those same static numbers to the very next
week of the real storefront loop (2026-09-28 -> 10-05) would have cut
short 4 of 10 Spec Author sessions, 5 of 14 Spec Reviewer sessions, and
6 of 20 PR Reviewer sessions — and that the reviewer roles are exactly
where load shifted to (PR Reviewer's per-session median rose from 4
turns to 14 in that same week). A capped reviewer is not merely slow: it
is forced into a final turn that may be a partial read of the diff, on
the one gate (`READY`) that decides whether a PR is handed back to the
owner to merge. This unit makes each role's cap track its own recent
traffic, while leaving ENS-GSP-HARD-001's floors themselves untouched,
and makes a capped review say so instead of claiming to be finished.

## 2. Evidence

All figures below are freshly measured against the live
`~/.local/share/goose/sessions/sessions.db` (queried 2026-10-05, read-only,
no network, no model call), windowed 2026-09-28 00:00 -> 2026-10-05
00:00 (+02:00) = `[1790546400, 1791151200)` UTC epoch, excluding any
session whose `working_dir` contains `goose-config` (§0.3). The epoch
pair published in v1.0.0–v1.0.2, `[1759002000, 1759608000)`, was off by
365 days and selects no row in this database; the corrected pair
reproduces every figure below exactly, and no stated figure changes:

- **The static floors bind exactly where issue #66 says.**
  `max_turns_for` (`bin/gsp:1795-1821`): spec-author 20, {spec-review,
  spec-verify, spec-draft} 25, pr-review 25, pr-fix 30, impl 60, other 8.
  Grouped by `sessions.recipe_json.title` (`role_of()`,
  `libexec/gsp-usage:175-193`) and counting one `usage_ledger` row per
  turn: Spec Author n=10, turns sorted
  `[1,1,1,1,10,14,21,24,25,34]` — 4 sessions (21,24,25,34) >= 20. Spec
  Reviewer n=14, `[1,4,4,4,8,12,15,18,19,28,32,32,33,35]` — 5 sessions
  (28,32,32,33,35) >= 25. PR Reviewer n=20,
  `[1,1,4,4,4,4,4,6,7,14,14,21,22,24,31,32,35,41,47,74]` — 6 sessions
  (31,32,35,41,47,74) >= 25. PR Fixer n=8, max=2, 0 >= 30. Implementer
  (first push) n=4, max=18, 0 >= 60. Every count matches issue #66's
  "4/10", "5/14", "6/20", "0/8", "0/4" exactly.
- **The load shift is real and reproducible, not asserted.** The same
  per-session grouping over the prior calibration window (2026-09-23
  00:00 -> 09-30 00:00 +02:00, the window ENS-GSP-HARD-001 itself used)
  gives PR Reviewer n=25, p50 (linear-interpolation method, FR-010 of
  ENS-GSP-TELE-001) = 4.0 turns. The storefront-loop window above gives
  PR Reviewer p50 = 14.0 turns (`r=9.5` into the 20-length sorted list,
  `x[9]=x[10]=14`). Issue #66's "p50 4 -> 14 turns" is confirmed, not
  approximate.
- **A per-role calibration overlay would, on this one week's data, have
  raised three of the five named caps and left two unchanged** — computed
  with this unit's own formula, `ceil(p95 * 1.2)`, `n>=8`:
  Spec Author: p95=29.95 -> 36 (> floor 20) -> effective 36. Spec
  Reviewer: p95=33.70 -> 41 (> floor 25) -> effective 41. PR Reviewer:
  p95=48.35 -> 59 (> floor 25) -> effective 59. PR Fixer: n=8, p95=1.65
  -> 2 (< floor 30) -> effective stays 30. Implementer (first push): n=4
  < 8 -> static floor, effective stays 60. This is illustrative only —
  §4.1 computes over a rolling 14-day window, not this fixed 7-day one 
  — but it is a real run of the real formula against real traffic, not a
  hypothetical.
- **`max_turns_for`'s grouping and `role_of()`'s grouping disagree, and
  calibration has to follow the finer one.** `max_turns_for`
  (`bin/gsp:1798`) gives spec-review, spec-verify and spec-draft the SAME
  static floor (25). Their recipe titles are three different strings —
  `"Spec Reviewer"` (`recipes/spec-review.yaml:2`), `"Spec As-Built
  Cross-Check"` (`recipes/spec-verify.yaml:2`), `"Spec Drafter"`
  (`recipes/spec-draft.yaml:2`) — and `role_of()` buckets sessions by
  that title, not by which case-arm of `max_turns_for` produced their
  floor. Calibrating "the 25-turn group" as one pool would mix three
  unrelated workloads; §4.1 calibrates per RECIPE (resolving each
  recipe's own title first), so spec-verify and spec-draft keep
  independent samples even though they currently share a floor.
- **Session rows survive `--no-session` and are attributable by working
  directory.** `goose_run` (`bin/gsp:862-877` onward) always passes
  `goose run --no-session`; ENS-GSP-TELE-001's own evidence already
  established that `usage_ledger`/`sessions` rows are still written per
  invocation (its max-turns-150 reproduction). Querying the live
  database directly: `sessions.id` is a sortable string
  (`"20261005_147"` style, newest-last), `sessions.working_dir` is
  `NOT NULL` and holds the exact directory `goose run` was invoked from
  (confirmed against five of the newest rows, including this very
  checkout's own working directory). A review round's own session is
  therefore identifiable, with no new instrumentation, as the newest
  `sessions` row whose `working_dir` equals `$REVIEW`
  (`bin/gsp:7534`, set once per PR) and whose `created_at` is at or
  after the round's own start — and nothing else needs to be true for
  that match to be exclusive, because `review)`'s own per-PR
  `flock` (`bin/gsp:7544`) already serialises every round against that
  same directory.
- **The verdict line is the only place `READY` is decided, and every
  downstream reader shares one file.** `review)` extracts the findings
  into `$out` = `$CACHE/pr$pr-round$r.md` at `bin/gsp:9065-9184`, from
  the first non-blank line after `## Verdict`
  (`last_verdict`/`is_decide`, `bin/gsp:4111-4121`, `5703-5723`). Six
  call sites independently `grep -qE '^[[:space:]]*`?READY'` against
  that same file (reached via `latest_findings`/`fetch_findings`, never
  a second copy): `bin/gsp:2837`, `3104`, `3311`, `3445`, `3515`, `3892`.
  Rewriting the verdict line once, before `post_review` publishes it at
  `bin/gsp:9204`, is therefore sufficient for all six — no call site
  needs its own patch.

Re-measured 2026-10-19 against the same live database (read-only, no
network, no model call) over `gsp-calibration`'s own rolling 14-day
window, joined to the live `$GSP_CACHE/cap-invocations.jsonl` (376
records, 373 distinct sessions):

- **The ratchet is directly observable in the cap history.** `impl`'s
  recorded `effective_cap`, ordered by `recorded_at`, runs 140, 138,
  152, 150, 149, 177, 179 — and the three runaway sessions' turn counts
  are 138 (`20261006_30`), 149 (`20261007_2`) and 149 (`20261007_3`),
  each exactly a cap that was in force on its own day. A session the cap
  stopped raised the p95 that set the next cap. `calibration.json` now
  holds `impl` n=24, p95=147.35, calibrated 177.
- **Censoring off cap-invocations.jsonl is a no-op today (§0.5).**
  Across the 14-day window, zero sessions in any role have a cap-history
  record whose turns reach that record's own `effective_cap`. All three
  `impl` runaways, and the 100-turn `20261016_130`, have no record at
  all: they stopped at the cap, classified `action_limit`, and never
  reached `goose_run`'s `ok)` arm. Linkage overall is partial —
  `impl` 20 of 26 in-window sessions, PR Reviewer 75 of 102, Spec
  Reviewer 101 of 149, PR Fixer 28 of 63.
- **`claude-acp` records one turn per session whatever the run's size.**
  All 19 `claude-acp` `impl` sessions in the window have exactly one
  `usage_ledger` row, for 1.1M to 44.5M tokens each; `pr-fix` has 31
  such rows, one of them 62.7M tokens on its single turn. A
  `--max-turns` of any value can never bind on such a session, and
  putting it in a p95 counts a run of unknown length as a run of
  length one.
- **Excluding `claude-acp` raises three caps and lowers one.** Same
  window, same `ceil(p95 * 1.2)`, floors unchanged: PR Reviewer 59 -> 65
  (n 102 -> 81, p95 48.95 -> 54.00), Spec Reviewer 44 -> 47 (n 149 ->
  119, p95 36.60 -> 39.00), PR Fixer 86 -> 96 (n 63 -> 32, p95 71.40 ->
  80.00), `impl` 176 -> small sample (n 26 -> 7). FR-015's guard is what
  then sets `impl` (§0.6).
- **FR-015's guard is load-bearing from the first resolution.** `impl`'s
  non-`claude-acp` sample is `[31, 47, 85, 100, 138, 149, 149]`. Censor
  the three cap-reached runs, once FR-012 records them, and
  `[31, 47, 85, 100]` remains at n=4: FR-002 falls back to the floor of
  60, which would cut off both the 85-turn and the 100-turn run that
  finished. The guard lifts that fallback to 100, the largest observed
  uncensored run. Only 2 of those 4 are linked at all (`20261006_32` at
  85 turns, `20261014_6` at 47), which is why FR-016's ok-only p95
  cannot be grounded yet — C23's "only 2 linked ok" is confirmed.
- **The measured exposure, and the limit of the estimate.** The three
  runaways cost 16.4M, 14.7M and 16.6M tokens (47.7M total) for 138, 149
  and 149 turns. Stopping them at FR-015's 100 rather than ~149 is the
  saving this version claims; spend per turn is not flat across a run,
  so the token figure is an estimate and the turn figure is not.
- **One role is already exposed to §0.7's gap, by one turn.** Observed
  maximum against `ceil(p95 * 1.2)` on the uncensored, non-`claude-acp`
  sample: PR Reviewer 64 vs 65, Spec Reviewer 48 vs 47, PR Fixer 80 vs
  96. Only Spec Reviewer's maximum exceeds its cap. That session may
  itself be censored once FR-012 records a status for it, which would
  close the gap without FR-015 changing — or may not, which is why §4.5
  has the implementing PR report the figure rather than this document
  assuming it.
- **Three sessions already carry two cap-history records each.**
  `20261006_118`, `20261014_79` and `20261014_81` each hold records for
  two different recipes (e.g. `testdigest` cap 8 and `pr-fix` cap 30 on
  one session id), which FR-011 already refuses to average over. FR-013
  therefore has to say what an ambiguous session means for censoring
  rather than assume one record per session.

## 3. Scope

In scope: a new `libexec/gsp-calibration` Python module (constitution H-02);
`bin/gsp`'s `max_turns_for` (`bin/gsp:1880-1882`), `cap_history_write`
(`bin/gsp:1701-1712`) and the `classify_out` result arms of `goose_run`
that reach it (`bin/gsp:3682-3852`, FR-012); the `usage)` command
(`bin/gsp:8615-8673`); the `review)` command's round-completion path
(`bin/gsp:9054-9212`), which both `gsp review`/`gsp loop` (PR Reviewer)
and `gsp specreview`/`gsp specloop` (Spec Reviewer) run through
(`bin/gsp:11383-11465`); `libexec/gsp-usage`'s per-role rendering
(`collect()`/`render()`, `libexec/gsp-usage:236-409`, `487-658`); a new
`tests/calibration` file sourced by `tests/run`, alongside `hardening`
and `telemetry`. Out of scope: `ladder_for`'s rung selection
(ENS-GSP-TELE-001 §5); the static floor VALUES themselves
(non-goal, §5); `custom_providers/dashscope.json`;
`agabuza/ensans-storefront` and ENS-WORKFLOW-001's own round/merge
mechanics (§0.2); any requirement of ENS-GSP-HARD-001 or
ENS-GSP-TELE-001, neither of whose own specification text this unit
edits; `classify_out`'s own classification scheme (`bin/gsp:1942-2078`),
which FR-012 reads and never changes; `recipes/impl.yaml`'s
`goose_provider` pin (§0.6). The gate is `bash tests/run` (constitution H-01).

## 4. Requirements

### 4.1 Calibration computation

| ID | Requirement |
|---|---|
| **FR-001** | Per-role turn samples from `sessions.db`, storefront scope. |
| **FR-002** | `ceil(p95 * 1.2)`, static floor, small-sample fallback. |
| **FR-003** | Single-recipe CLI entry point; result cached. |
| **FR-013** | Cap-reached sessions are right-censored, not sampled. |
| **FR-014** | Provider `claude-acp` is excluded from every sample. |
| **FR-015** | The small-sample fallback never cuts off a finished run. |
| **FR-016** | Ok-only p95 once a role has 8 linked `ok` sessions. |

**FR-001.** `libexec/gsp-calibration` exposes a function that, given an
open read-only `sessions.db` connection and a window in days, returns one
list of per-session turn counts per role title: one `usage_ledger` row
per turn, grouped by `session_id`, rolled up to the session's
`recipe_json.title` exactly as `role_of()` does
(`libexec/gsp-usage:175-193`). The calibration reader and `gsp usage`
MUST use the same role-title mapping and percentile definition; sharing
an implementation is permitted but not required. Sessions whose
`working_dir` contains the literal substring `goose-config` are excluded
before grouping (§0.3), as are sessions on provider `claude-acp`
(FR-014). Both exclusions are the calibration reader's alone: they MUST
NOT change what `gsp usage` reports as observed traffic, which exists to
show spend that happened, not spend that can be calibrated against. The
window is measured on `usage_ledger.created_timestamp`, matching
`gsp-usage`'s own `LEDGER_SQL` windowing convention.
*Acceptance:* a fixture `sessions.db` (schema matching the live
`sessions`/`usage_ledger` tables) seeded with two roles, one session per
role inside a `goose-config` working directory and one outside it;
assert the returned turn lists include only the non-`goose-config`
session for each role. A second fixture seeds sessions both inside and
outside a 14-day window; assert only the in-window turns are returned.

**FR-002.** A pure function takes one role's turn-count list, its
recipe's static floor (ENS-GSP-HARD-001 FR-007, unchanged — passed in by
the caller, never duplicated inside this module), and a minimum sample
size (default 8, `GSP_CAL_MIN_SESSIONS` overrides it). When the sample
has fewer sessions than the minimum, the result is the floor, full
stop — the calibrated figure is still computed and reported for
visibility, but it never raises the effective cap on a small sample. At
or above the minimum, the effective cap is
`max(floor, ceil(percentile(turns, 95) * 1.2))`, using the same
linear-interpolation percentile method ENS-GSP-TELE-001 FR-010 defines
(reused from `gsp-usage`, not reimplemented). The turn-count list this
function receives is the sample FR-013 and FR-014 have already reduced,
and FR-016 may reduce further; the small-sample result it returns is
subject to FR-015's guard. The function itself stays pure and unaware of
all four — it is handed a list and a floor, exactly as before.
*Acceptance:* a fixture turn list of exactly 7 sessions (`n < 8`) whose
`p95 * 1.2` would exceed the floor; assert the result equals the floor
exactly, and that the function's reported sample size is 7 (the
fallback is visible, not silent). A second fixture of exactly 8 sessions
reproducing §2's Spec Reviewer figures (`p95=33.70`); assert the
calibrated value is 41 and the effective cap is `max(25, 41) = 41`. A
third fixture whose `p95 * 1.2` is below the floor (PR Fixer's shape in
§2); assert the effective cap stays at the floor.

**FR-003.** `libexec/gsp-calibration` is callable as
`python3 libexec/gsp-calibration --db <path> --recipe <name> --title
<title> --floor <n> [--window-days 14] [--min-sessions 8] --cache
<path>`: it computes FR-001/FR-002 for that one role, merges the result
(keyed by recipe name) into the JSON at `--cache` — preserving any other
recipe's previously-cached entry rather than overwriting the whole
file — and prints only the resolved effective cap (an integer) to
stdout. Each cache entry records `n`, `window_days`, `min_sessions`,
`p95`, `calibrated`, `floor`, `effective`, `fallback` (bool) and
`computed_at`. It additionally records `censored` (FR-013),
`provider_excluded` (FR-014), `ok_sessions` and `unknown_status`
(FR-016), `observed_max` and `guard` (bool, FR-015), and `rule`
(`uncensored` or `ok-only`, FR-016). `n` continues to mean the size of
the sample the percentile was actually computed over, so a reader
comparing `n` against `min_sessions` still sees why a fallback fired;
the four new counts are what that `n` was reduced FROM, recorded so
every reduction is visible rather than silent. Every invocation
recomputes from the live database; the cache is an audit artefact for
`gsp usage` and tests to read, never a staleness-avoidance layer a
caller must think about.
*Acceptance:* run the CLI twice against the same fixture database with
two different `--recipe`/`--title`/`--floor` triples and the same
`--cache` path; assert the cache file, parsed as JSON, holds both
recipes' entries after the second run (the first call's entry survived).
Assert stdout on each call is exactly the effective cap as a bare
integer, nothing else.

**FR-013.** `libexec/gsp-calibration` MUST treat a session as
right-censored and keep it out of FR-002's percentile sample when its
cap-history record (FR-005, FR-012) shows the run stopped at its cap:
either that record's `status` is `action_limit`, or its turns are at or
above its own recorded `effective_cap`. Either condition alone is
sufficient — they are one event seen from two sides, and a run the cap
stopped carries no information about how long it would have taken. The
cap compared against is always the one in that session's own record,
never a current cache value (FR-011's rule, for FR-011's reason). A
session with no record, or with more than one record for the role title
being calibrated (§2), has an unknown status: it is NOT censored and NOT
counted `ok` (FR-016), and the count of such sessions is reported. A
review round FR-009 recorded as `capped` is censored by this rule
through its own record; FR-013 adds no second mechanism and reads no
other file.
*Acceptance:* a fixture of 10 sessions with cap-history records, 3 of
them at or above their own recorded caps; assert the percentile is
computed over the remaining 7 and that the result reports `censored` 3
against an `n` of 7. A second fixture whose record says `status`
`action_limit` with turns BELOW its cap asserts that session is censored
anyway. A third fixture whose session reaches a DIFFERENT, higher
session's cap but not its own asserts it is not censored. A fourth
fixture with two records for one session and title asserts that session
is neither censored nor counted `ok`, and that `unknown_status` counts
it. A fifth fixture, reproducing §2's live shape where no record reaches
its own cap, asserts `censored` is 0 and the sample is unchanged — the
no-op case §0.5 names must be a passing test, not an assumption.

**FR-014.** Every sample `libexec/gsp-calibration` builds — FR-001's
per-role turn lists, FR-013's censoring input, and FR-011's
capped-rate numerator and denominator — MUST exclude sessions whose
provider is `claude-acp`. One `claude-acp` session writes a single
`usage_ledger` row for an entire run (§2), so its turn count is not a
turn count and no `--max-turns` value can ever bind on it; leaving it in
a p95 counts a run of unknown length as a run of length one. The
provider is read from each session's own `sessions.provider_name`
column, which §2 verifies is populated for every row this unit samples;
FR-012's recorded `provider` is used only where a cap-history record is
read without its session row. The exclusion is applied before grouping,
alongside §0.3's working-directory exclusion, and the excluded count is
reported (FR-003). `claude-acp` sessions are still capped by FR-005 and
still recorded by FR-012 — only the calibration sample drops them.
*Acceptance:* a fixture database seeded with one role's sessions on
`claude-acp` and on one other provider; assert the returned turn list
holds only the non-`claude-acp` sessions and that `provider_excluded`
equals the number of `claude-acp` sessions. A second fixture
reproducing §2's `impl` shape (19 `claude-acp` sessions at 1 turn, 7
others) asserts the sample is those 7 and that FR-002 therefore takes
its small-sample branch. A third case asserts `gsp usage`'s own
per-role turn and token figures over the same fixture are byte-identical
with and without this requirement's filter (FR-001's last sentence). A
fourth case asserts a `claude-acp` invocation still gets an FR-012
record and a resolved FR-005 cap.

**FR-015.** When FR-002 falls back to the static floor on a small
sample, the result MUST NOT be below the largest turn count among that
role's own sessions that are known to have finished: the fallback is
`max(floor, observed_max)`. `observed_max` is taken over the role's
`ok`-status sessions when FR-016's threshold is met for that role, and
over FR-013/FR-014's uncensored set otherwise — in both cases a run the
cap stopped can never raise it. With no such session in the window the
guard contributes nothing and the floor stands alone. The guard can
only raise a cap, never lower one, and it applies to the small-sample
fallback only (§0.7 states the gap this leaves and why it is not closed
here). `source` (FR-005) MUST distinguish a floor the guard raised from
one it did not: `floor:small-sample` becomes `floor:observed-max` when
the guard wins.
*Acceptance:* a fixture of 4 uncensored sessions `[31, 47, 85, 100]`
against `impl`'s floor of 60 — §2's live shape after FR-013 and
FR-014 — asserts the effective cap is 100, not 60, that `guard` is
true, that `observed_max` is 100, and that FR-005's `source` reads
`floor:observed-max`. A second fixture whose uncensored maximum is below
the floor asserts the cap is the floor and `source` stays
`floor:small-sample`. A third fixture in which every in-window session
is censored asserts the cap is the floor exactly, with `guard` false. A
fourth fixture at or above `--min-sessions` whose observed maximum
exceeds `ceil(p95 * 1.2)` asserts the guard does NOT apply and the cap
is FR-002's value — §0.7's gap is asserted as specified behaviour so a
later change to it is a visible test change.

**FR-016.** `libexec/gsp-calibration` MUST compute FR-002's percentile
over `ok`-status sessions alone once a role's in-window sample holds at
least 8 sessions whose cap-history record (FR-012) carries `status`
`ok`; that threshold is 8 by default and shares
`GSP_CAL_MIN_SESSIONS`'s override, so a single knob moves both. Below
the threshold the sample stays FR-013/FR-014's uncensored set, which is
all the present data supports (§2: `impl` has 2 linked `ok` sessions).
Which rule produced a number MUST be recorded in the FR-003 cache entry
as `rule` and never inferred from the value. The switch is per role, so
one role may be on the ok-only rule in the same run in which another is
not. The correlation ids the 2026-10-18 retrospective carries as its own
round-1 item 5 would make this `ok` linkage exact rather than
best-effort — FR-012's record is attributed by working directory and
timestamp (FR-005), which §2 shows leaves holes and, three times
already, collisions. FR-016 neither depends on those ids nor waits for
them: until they exist, an unattributable session is unknown-status, and
unknown-status never counts toward the threshold.
*Acceptance:* a fixture whose role has 7 `ok`-status records and 4
unknown-status sessions; assert the percentile is computed over the
uncensored set, that `rule` reads `uncensored`, and that `ok_sessions`
is 7. A second fixture with 8 `ok` records asserts the percentile is
computed over those 8 alone, that `rule` reads `ok-only`, and that an
unknown-status session in the same window is absent from the sample. A
third fixture asserts a role below the threshold and a role at it
resolve independently within one `--caps` run, each with its own `rule`.

### 4.2 Effective cap resolution in `bin/gsp`

| ID | Requirement |
|---|---|
| **FR-004** | `recipe_title()`: read a recipe's `title:` field. |
| **FR-005** | Resolve and durably record each invocation's actual cap. |
| **FR-012** | Record provider and outcome on every `goose_run` result. |

**FR-004.** `bin/gsp` resolves a recipe's `title:` field to the
non-empty title used by `role_of()`, with surrounding YAML double quotes
and incidental whitespace absent from the result. It MUST apply this
normalisation consistently for cap calibration and cap-history records.
*Acceptance:* a unit test calls `recipe_title` for `spec-author`,
`spec-review`, `spec-verify`, `spec-draft`, `pr-review`, `pr-fix`,
`impl`, and one quoted-title recipe, asserting each returns exactly the
string from §2's table, with no surrounding quotes or whitespace.

**FR-005.** `max_turns_for` retains ENS-GSP-HARD-001 FR-007's static
floors and override semantics. An applicable environment override wins
before calibration, without requiring a calibration or cache read.
Otherwise the effective cap is FR-003's result for the recipe title and
floor. A missing database or calibration failure uses the static floor,
logs a `note`, and never fails `goose_run`.

For every `goose_run` that creates an attributable session, `bin/gsp`
MUST append exactly one durable JSON record under `$GSP_CACHE` associating
that session's id with `recipe`, normalised `title`, `effective_cap`, and
`source`. `source` MUST distinguish the winning environment variable
(`env:<name>`), a calibration result, a small-sample floor, a
small-sample floor FR-015's guard raised (`floor:observed-max`), and a
calibration-error floor. This cap-history record is the authoritative
record of the cap actually applied to that session; it is written after
session attribution and does not permit an override to be inferred from
the calibration cache.
*Acceptance:* with `GSP_MAX_TURNS_PR_FIX=99` set, assert `max_turns_for
pr-fix` returns `99` while an unavailable calibration database does not
prevent resolution. With the override unset and a fixture database
reproducing §2's Spec Reviewer figures, assert `max_turns_for
spec-review` returns `41`; an unavailable database returns `25`. For
one session from each path, assert the history record has its session id,
actual cap, and the required source, including the override's variable.
A fixture whose sample is small and whose uncensored maximum exceeds the
floor asserts the recorded source is `floor:observed-max` and the
recorded cap is that maximum (FR-015).

**FR-012.** `bin/gsp` MUST write FR-005's cap-history record on every
`classify_out` outcome, not on `ok` alone, and every record MUST carry
the `provider` the winning rung actually ran on and the `status`
`classify_out` returned for that attempt. Today the record is written
from one place, `goose_run`'s `ok)` arm (`bin/gsp:1279`), so a session
the cap stopped — `action_limit`, the very population FR-013 has to
censor — leaves no record at all (§0.5, §2). FR-013 cannot be satisfied
without this requirement, and the two MUST install together: FR-013
alone is a no-op, and FR-012 alone changes no cap.

It stays one record per attributable session, written after attribution,
and a session that cannot be attributed still leaves none — a record
keyed to the wrong session is worse than the hole FR-011 refuses to
average over. Each rung of the ladder is its own `goose run` and so its
own session, so a laddered invocation writes one record per rung that
produced an attributable session — the quota-killed rung with its
`provider` and `status` `quota`, the rung that finished with its own —
and never one record standing for several. A same-rung retry that
produced a session records that session too. FR-005's existing fields
keep their names and meanings, so a reader written against FR-005 keeps
working; `provider` and `status` are additions.
A non-`ok` session is recorded WITH the cap it ran under, because that
record is the only place the cap a stopped run hit is ever written down.
*Acceptance:* drive `goose_run` with `goose` stubbed to emit Goose's
action-limit text and exit 0, against a fixture database holding one
attributable session; assert exactly one record is appended and that it
carries `status` `action_limit`, the rung's `provider`, the session's
turn count and the FR-005 cap that invocation resolved. Repeat with a
stub that succeeds and assert `status` `ok`. Repeat with a stub whose
output classifies `quota` and assert one record with `status` `quota`.
Assert that on all three paths an unattributable session appends nothing
and the command's own exit status is unchanged from the same run without
this requirement. A fourth case stubs a ladder that classifies `quota`
on rung 1 and `ok` on rung 2, each with its own session; assert two
records, with the two rungs' own providers and statuses. A fifth case
feeds the resulting history to FR-013 and asserts the `action_limit`
session is censored — the end-to-end link §0.5 says is missing today.

### 4.3 `gsp usage` visibility

| ID | Requirement |
|---|---|
| **FR-006** | Per-role table gains effective cap and capped-session count. |
| **FR-007** | `--json` exposes cap counts and cap-history coverage. |
| **FR-011** | Windowed capped-rate uses each session's recorded cap. |

**FR-006.** `gsp usage`'s per-role section gains `cap` (the current
effective cap from FR-001/FR-002 over its own 14-day/min-8 window) and
`capped` (sessions in its reporting window whose own cap-history record
shows turns at or above the cap actually applied). It also displays the
number of sessions with cap-history records. If that coverage is not the
role's complete reporting-window population, the command MUST label the
capped count incomplete rather than present it as a rate. The floor input
for this calculation is the same source FR-005 uses.
*Acceptance:* a fixture database and cap history reproducing §2's Spec
Reviewer and PR Fixer shapes; run `gsp usage 7`; assert the rendered
rows show Spec Reviewer `cap` 41 and `capped` 5, and PR Fixer `cap` 30
and `capped` 0, with complete history coverage.

**FR-007.** `gsp usage --json`'s `roles` array carries `effective_cap`,
`capped_sessions`, and `cap_recorded_sessions` for every role, computed
as FR-006 specifies. It also carries `censored_sessions` and
`provider_excluded_sessions` (FR-013, FR-014) and the `rule` FR-016
resolved, so the sample a cap was built from is readable without opening
the FR-003 cache. These are reported counts over the command's own
reporting window; they do not filter any other field, and the role's
`sessions` and token figures stay the observed totals (FR-001).
*Acceptance:* the same fixture, run with `--json`; assert the Spec
Reviewer object has `effective_cap` 41, `capped_sessions` 5, and full
recorded-session coverage. With a fixture carrying one censored and one
`claude-acp` Spec Reviewer session, assert `censored_sessions` 1,
`provider_excluded_sessions` 1, `rule` `uncensored`, and that the
role's `sessions` total still counts both.

**FR-011.** `libexec/gsp-calibration --capped-rate` accepts a read-only
database, cap-history path, explicit start and end timestamps, and role
titles. Eligible sessions are those in that window for the supplied
titles whose working directory does not contain `goose-config` and whose
provider is not `claude-acp` (FR-014). The provider exclusion changes
the denominator, so §6 restates its baseline on both bases rather than
comparing across them. It
reports the capped numerator, eligible-session denominator, and
percentage by joining each eligible session to its one cap-history record
and comparing turns to that record's `effective_cap`. It MUST exit
non-zero when any eligible session has zero or multiple records, so §6
cannot silently substitute a current cache value for a historical cap.
*Acceptance:* a fixture with an override record and a calibrated record
asserts the reported numerator uses both recorded caps. Removing or
duplicating either record asserts a non-zero exit. A fixture adding one
`claude-acp` session at 1 turn asserts the denominator does not grow and
the reported percentage is unchanged — a session no cap can bind on must
not be able to dilute the rate.

### 4.4 Capped-round detection and marking

| ID | Requirement |
|---|---|
| **FR-008** | Resolve a just-finished review round's own turn count. |
| **FR-009** | `incident review ... capped` when turns >= effective cap. |
| **FR-010** | Capped PARTIAL only if incomplete; empty one skips the writer. |

**FR-008.** Immediately after `goose_run` returns successfully for the
`review)` command's reviewer call (`bin/gsp:9054-9063`, which both PR
Reviewer and, via `specreview`, Spec Reviewer run through), `bin/gsp`
resolves that round's own turn count: the single newest `sessions` row
whose `working_dir` equals `$REVIEW` and whose `created_at` is at or
after a timestamp captured immediately before the `goose_run` call, read
via a second `libexec/gsp-calibration` entry point
(`--last-session-turns --db <path> --working-dir <dir> --since
<epoch>`), which counts that session's own `usage_ledger` rows. A lookup
that matches nothing (database unreadable, no matching row) resolves to
"turn count unknown" and is treated as NOT capped — this signal is
best-effort and must never turn a successful review into a halted
command (consistent with `ensure_round_comment ... || true`,
`bin/gsp:2930`-style tolerance elsewhere in the same command).
*Acceptance:* a fixture database with one session at a known
`working_dir` and a known turn count, created after a given timestamp;
assert the lookup returns that exact count. A second fixture with no
session at that `working_dir` at all; assert the lookup returns "unknown"
rather than raising. A third case points `--db` at an unreadable path;
assert the caller proceeds as not-capped rather than halting the round.

**FR-009.** When FR-008 resolves a known turn count and it is at or
above the effective cap FR-005 resolved for that same call (not
recomputed a second time — the number `goose_run` already used to build
`--max-turns`), `bin/gsp` records `incident review "<recipe> round <r>
pr#<pr>" capped "turns=<n> cap=<eff>"` via the existing `incident()`
helper (`bin/gsp:390-398`) — producing an `incidents.log` row whose kind
is `review` and whose result is `capped`, in the same tab-separated
shape every other incident uses.
*Acceptance:* drive the `review)` command with `goose` stubbed to
succeed and a fixture database whose matching session has turns equal
to the resolved cap; assert `incidents.log` gains a row with kind
`review` and result `capped`, and that its detail contains both the
turn count and the cap. A second run whose matching session has turns
strictly below the cap asserts no such row is added.

**FR-010.** When FR-009 fires, before publication, `bin/gsp` marks the
round verdict `PARTIAL`, including its observed turns and applied cap,
UNLESS both of the following already hold for that round's own
published findings file: its verdict line already matches one of the
recognized forms `verdict_is_ready` and `is_decide` parse
(`bin/gsp:4274-4282`, `4197-4207`), or the bare `ISSUES: <n>` form
`_human_verdict_line` renders for a NOT READY verdict
(`libexec/gsp-verdict:389-400`) — a complete, parseable verdict value,
not a `## Verdict` heading with nothing recognizable beneath it — and
this round's own head is confirmable: `current_head` (`bin/gsp:4124`)
resolves a non-empty value for this round, the same signal that gates
the reviewed-marker write (`bin/gsp:9571-9573`). Head-confirmed is
defined by `current_head` resolving for this round, not by the marker
line already being present in the findings file at the moment this
check runs — the cap check (`bin/gsp:9496-9508`) MAY run before the
marker write (`bin/gsp:9571-9573`) in the existing control flow, and
is not required to be reordered after it. When both hold, the
round's own verdict is published unchanged in
BOTH the findings file and its JSON sidecar — neither
`mark_verdict_partial` nor `verdict_force_not_ready`
(`bin/gsp:9508-9512`) runs for that round — and FR-009's `incident
review ... capped` row still records that it ran at its cap: the cap
stays noted even though the verdict is not demoted. When either
is missing — the capture produced no recognized verdict value, or
the round's head could not be confirmed — `bin/gsp` marks the
round verdict `PARTIAL` exactly as before, including its observed
turns and applied cap. It preserves the findings body verbatim in
either case. A round still marked `PARTIAL`
by this rule MUST NOT be interpreted as `READY`, trigger a READY
acknowledgement, or enter the `DECIDE` escalation path; uncapped
verdict handling is unchanged. The published findings file and its
JSON sidecar state the same verdict, which is what every downstream
reader gets: the sidecar is consulted first (`bin/gsp:4274-4278`,
`4197-4202`) and can never outvote the published line.

A `PARTIAL` round whose findings section rendered empty — `## Findings`
followed by `None.`, from an empty `findings` array and an empty
`decisions` array in the JSON sidecar (`libexec/gsp-verdict:433-449`)
— has nothing for a writer to resolve. `gsp loop`
(`bin/gsp:13267-13306`) MUST NOT call `gsp fix` on such a round, and
`gsp specloop` (`bin/gsp:13176-13199`) MUST NOT call its spec-author
on one either. Each instead re-runs its own reviewer once on the same
branch — `gsp loop` runs `gsp review "$pr"` again; `gsp specloop` runs
`gsp specreview "$pr"` again. This re-run is an ordinary round and is
counted against ENS-GSP-CONT-001 FR-010's per-PR cap; when that cap
refuses it, the cap's own exit 4 stands and this paragraph's stop
does not apply. If that re-run's round is again
`PARTIAL` with an empty findings section, the loop stops without
calling its writer and without exiting through either command's own
no-push halt — `gsp loop`'s fixer no-push guard
(`bin/gsp:13298-13305`, "the fixer made no commit") for `gsp loop`,
`gsp specloop`'s own no-push halt (`bin/gsp:13176-13199`, "the spec
author made no commit") for `gsp specloop` — it reports the PR as left
on a partial review and exits non-zero for that reason alone, never
either halt's own absent-push reason. If the re-run instead resolves
to `READY`, a `DECIDE` packet, or a `PARTIAL`/`NOT READY` round
carrying at least one finding, the loop continues exactly as it
already does for that verdict. A `PARTIAL` round carrying one or more
findings is unchanged by this paragraph: it is handed to the writer
exactly as before. This paragraph governs `gsp loop`/`gsp fix` and
`gsp specloop`/its spec-author call only, as named above; no other
command's no-push halt is affected.
*Acceptance:* with FR-009's fixture (a capped round whose model output
said `` `READY` `` with an empty findings section, a recognized
verdict line, and a confirmed head), assert the published `$out`
verdict line stays `` `READY` ``, that `incidents.log` still gains the
FR-009 `capped` row, and that the findings body beneath it is
byte-identical to what the model produced. Assert also that the
sidecar's `verdict` field is still `READY`, so `verdict_is_ready`
returns true and the round reaches `ready_ack_write`. A second
fixture, identical except the capture is the bare `ISSUES: <n>` NOT READY form
`_human_verdict_line` renders, asserts the same: the verdict line is
published unchanged and the `capped` row is still recorded. A third
fixture, identical except the capture is a `DECIDE` packet `is_decide`
parses, asserts the same: the verdict is published unchanged and
`decide_packet` still runs on it. A fourth fixture whose capped
round's capture produced a `## Verdict` heading with no recognized
value beneath it asserts the verdict line is rewritten to `PARTIAL`
exactly as today. A fifth fixture whose capped round produced a
recognized verdict but whose head could not be confirmed
(`current_head` fails, `$rh` empty) asserts the verdict line is
likewise rewritten to `PARTIAL`. A sixth fixture — a `PARTIAL` round,
from either gap above, whose rendered findings section is `None.` —
drives `gsp loop` with `goose`/`gh` stubbed to fail the test if `gsp
fix` is invoked; assert the loop instead re-runs `gsp review` once,
and that a second such `PARTIAL`-with-no-findings round makes the loop
stop without ever calling `gsp fix` and without reaching the fixer's
no-push guard. A seventh fixture, identical to the sixth except the
re-run round comes back `READY`, asserts the loop reaches
`ready_ack_write` exactly as any other READY round would. An eighth
fixture, matching the sixth but driving `gsp specloop` with `goose`
stubbed to fail the test if the spec-author call runs, asserts `gsp
specloop` instead re-runs `gsp specreview` once, and that a second
such `PARTIAL`-with-no-findings round makes it stop without ever
calling the spec author and without reaching its own no-push halt. A
ninth fixture, matching the eighth except the re-run round comes back
`READY`, asserts `gsp specloop` reaches its own hand-off exactly as
any other READY round would. A tenth fixture whose `PARTIAL` round
carries at least one finding asserts `gsp loop` calls `gsp fix`
exactly as before. An eleventh fixture whose round was NOT capped and
said `` `READY` `` asserts the verdict line is untouched and the loop
does reach `ready_ack_write`.

### 4.5 Implementing-PR hand-off

Each row is an obligation on the implementing PR's body that no test can
assert, because it compares the change against live traffic rather than
a fixture.

| Requirement | PR-body evidence |
|---|---|
| FR-012 coverage | Linked-session counts per role, before and after. |
| FR-014 direction | Each role's cap before and after the exclusion. |
| FR-015 guard | Roles in the small-sample branch, and `observed_max`. |
| FR-016 readiness | Each role's `ok` count against the threshold of 8. |
| §6 basis | The re-measure command's output, or the FR-011 failure and why. |
| §0.7 gap | Any role whose `observed_max` exceeds `ceil(p95 * 1.2)`. |

The §2 figures above are this specification's own measurement, taken
2026-10-19 on the drafting machine. The implementing PR restates each
row from its OWN run, because a cap resolved from a rolling window is
not reproducible from a date.

## 5. Non-goals

No per-PR adaptive caps derived from diff size — this unit calibrates by
role and recent traffic only, never by the PR under review (issue #66's
own non-goal). No change to the static floor VALUES
ENS-GSP-HARD-001 FR-007 set (20/25/25/25/30/60/8) — FR-005 only adds a
ceiling that can exceed them, never a change to the numbers themselves,
and never a value below them. No change to `ladder_for`, any provider/
model selection, or `custom_providers/dashscope.json`. No change to
ENS-WORKFLOW-001's round budgets, its `DECIDE` escalation, or the owner
merge gate (§0.2) — only whether a capped round's verdict can read
`READY`. No backfill or retroactive reclassification of historical
`sessions.db` rows or already-posted review rounds — and, specifically,
no backfill of cap-history records for the sessions already unlinked.
The 6 unlinked `impl` sessions and the 150-odd unlinked sessions in the
other three roles (§2) stay unlinked; their token exposure stays
unquantified, exactly as C23 states, and FR-013 treats every one of
them as unknown-status rather than guessing. No exemption of
`claude-acp` sessions from being capped (FR-005) or recorded (FR-012):
FR-014 removes them from the SAMPLE only. No change to `classify_out`'s
classification scheme or to the set of statuses it returns — FR-012
records the status it already produces. No change to
`recipes/impl.yaml`'s `goose_provider` pin, which is what puts `impl`
permanently in the small-sample branch (§0.6). No extension of FR-015's
guard to the at-or-above-minimum branch (§0.7). No TTL, background
refresh, or other staleness-avoidance machinery for the calibration
cache (§4.1 FR-003) — it recomputes fresh on every resolution; "cached
under `$GSP_CACHE`" is an audit record, not a performance layer. No
edit to ENS-GSP-HARD-001's or ENS-GSP-TELE-001's own specification
text (this unit is stacked on, not a revision of, either).

## 6. Success metric

**Primary metric: reviewer capped-rate** — the share of Spec Reviewer
and PR Reviewer sessions, combined, whose turn count reaches or exceeds
the cap actually in force for them at measurement time (today: the
ENS-GSP-HARD-001 static floor; after this unit installs: the FR-005
effective cap). This is the harm issue #66 names directly: a capped
reviewer forced into a partial final turn on the PR merge gate.

**Baseline** (verified live in §2, storefront-loop window 2026-09-28
00:00 -> 2026-10-05 00:00 +02:00 = `[1790546400, 1791151200)`,
`sessions.db`, excluding any `goose-config` working directory): Spec
Reviewer 5/14 capped (35.7%) plus PR Reviewer 6/20 capped (30.0%) =
**11/34 sessions capped (32.4%)**, measured against the static floor
(the only cap that existed in that window). This is the figure
OD-GSP-CALIB-001-001 was accepted against; it is kept exactly as
published, and the paragraph below adds a second basis beside it rather
than replacing it.

**The same baseline on FR-014's denominator** is **11/31 (35.5%)**:
that window holds 1 `claude-acp` Spec Reviewer session and 2
`claude-acp` PR Reviewer sessions, all at 1 turn, none of them
cappable, each of which counted as a free "not capped" in the 32.4%
figure. Re-measured 2026-10-19 on the live database, the 11 capped
sessions are unchanged. After FR-014 installs, the re-measure command
below reports on the 31-session basis, so **35.5% is the number the
target is approached from**; the 32.4% figure stays recorded because it
is what the accepted decision names. The target is a ceiling, not a
delta, so it is unaffected by which denominator the baseline is read on
and OD-GSP-CALIB-001-001 needs no revisit for this change (its
`revisit_when` is a missed post-install measurement).

**FR-013 changes the numerator's meaning, not its value, for this
metric.** A capped reviewer session is precisely a censored one, so the
rate counts the same event FR-013 excludes from calibration. The two
must not be confused: FR-013 removes censored sessions from the p95
SAMPLE and §6 counts them as the metric's NUMERATOR. A fall in this rate
is the goal; a fall caused by sessions going unrecorded is not, which is
why FR-011 fails rather than reports on incomplete coverage.

**Target:** <=10% combined capped-rate for Spec Reviewer + PR Reviewer,
measured the same way, over a comparable 7-day window after this unit
is installed — **ACCEPTED by the owner on 2026-10-05,
OD-GSP-CALIB-001-001** (§0.4).

**Re-measure command** (run after installation with `<start-epoch>` and
`<end-epoch>` bounding the comparable seven-day UTC window; it uses the
installed database and durable cap history, no network or model call):

    python3 libexec/gsp-calibration --capped-rate \
      --db ~/.local/share/goose/sessions/sessions.db \
      --cap-history "$GSP_CACHE/cap-invocations.jsonl" \
      --start <start-epoch> --end <end-epoch> \
      --title "Spec Reviewer" --title "PR Reviewer"

The command MUST fail rather than report a rate if history coverage is
incomplete (FR-011). This makes overridden sessions measurable by their
recorded override, not a later cache value. On the live history today it
WOULD fail: §2 measures 75 of 102 PR Reviewer and 101 of 149 Spec
Reviewer in-window sessions linked, and three sessions carrying two
records each. FR-012 is what closes that coverage gap going forward; the
command is not expected to report a rate until a full window has run
with FR-012 installed.

Once implemented, `gsp usage <days> --json`'s per-role `capped_sessions`
/ `sessions` fields (FR-007) report the same shape windowed by
`<days>`, for day-to-day monitoring between full re-measurements.

## 7. Acceptance

This specification is satisfied when:

1. Every requirement in §4 has a corresponding case in `tests/run` (via
   a new `tests/calibration`, sourced the same way as `hardening` and
   `telemetry`) exercising the acceptance criterion stated above, using
   a fixture `sessions.db` and fixture recipes — no network, no live
   model call, no dependency on the real `$GSP_CACHE` or the real
   `sessions.db`.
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
8. The static floor values ENS-GSP-HARD-001 FR-007 set are byte-for-byte
   unchanged in `bin/gsp` (§5).
9. FR-012 and FR-013 install in the same change. A `tests/calibration`
   case asserts a cap-history record is written on an `action_limit`
   outcome and that FR-013 then censors that session; FR-013 landing
   without FR-012 would pass its own cases and change nothing (§0.5).
10. No sample `libexec/gsp-calibration` builds contains a `claude-acp`
   session: a case seeds one into every sampled path — `role_turns`,
   the censoring input, and `--capped-rate`'s denominator — and asserts
   its absence from each, while asserting `gsp usage`'s observed-traffic
   figures over the same fixture are unchanged (FR-014).
11. FR-015's guard can only raise: a case asserts that for every fixture
   in `tests/calibration`, the resolved cap is greater than or equal to
   the cap the same fixture resolves to with the guard disabled.
12. `classify_out`'s returned status set is byte-for-byte unchanged in
   `bin/gsp` (§5), as is `recipes/impl.yaml`'s `goose_provider` line.
13. The owner has reviewed and decided OD-GSP-CALIB-001-001 (§0.4) before
   the implementing PR is merged; the PR MAY be opened and iterated on
   beforehand. This specification PR itself is never self-merged.

**History:** see specs/changes/, newest v1.0.5
