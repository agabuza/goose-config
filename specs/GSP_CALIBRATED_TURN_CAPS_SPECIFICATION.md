# GSP Calibrated Per-Role Turn Caps

**Specification ID:** ENS-GSP-CALIB-001
**Status:** Proposed — binds drafting nothing: building the implementing PR
MAY begin once this specification reaches Ready, per the owner's standing
2026-10-01/2026-10-05 instructions not to wait on merge for the high-impact
backlog. OD-GSP-CALIB-001-001 (`specs/README.md` §8) blocks MERGE of the
implementing PR only, never its drafting.
**Version:** 1.0.0

## 0. Scope notes and open questions

Recorded here so a reviewer can see what was resolved by evidence and
what still needs the owner, without hunting through §2/§4 prose.

**0.1 "Implementer" names two different things.** Issue #66 writes
"Implementer 0/4" for readability. The actual `sessions.recipe_json.title`
for that role, verified live (§2), is `"Implementer (first push)"`
(`recipes/impl.yaml:2`) — `role_of()` (`libexec/gsp-usage:137-155`) keys
on that exact string, trailing whitespace stripped, nothing abbreviated.
This specification uses the real title everywhere a role is named in a
requirement; issue #66's shorthand is not a second, looser key.

**0.2 This does not redefine ENS-WORKFLOW-001.** specs/README.md house
rule 6 puts behaviour visible to the storefront workflow out of scope for
a hardening change here, reserving only "a change here may harden how
`gsp` runs that workflow." §4.4 forces a capped round's verdict away from
`READY` and off the three-round `DECIDE` escalation path
(`is_decide()`, `bin/gsp:1233-1237`) — it does not touch round counting,
`GSP_SPECLOOP_MAX`/`GSP_LOOP_MAX`, the `DECIDE` packet itself, or the
owner merge gate (ENS-WORKFLOW-001 §5). Preventing a technically
incomplete round from being read as a complete one is the harden side of
that line, not the redefine side, for the same reason FR-014..017 of
ENS-GSP-HARD-001 (the READY-ack mechanism) needed no OD to touch
`READY` handling.

**0.3 Calibration input is scoped by working directory, not by repo
name.** `max_turns_for` (`bin/gsp:694-705`) runs for every repo `gsp`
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

**0.4 Open: the success-metric target is a proposal, not a given
number.** Unlike ENS-GSP-TELE-001's ">=90%" (issue #27's own "Done when"
line), issue #66 states no numeric target for how low the capped-round
rate should fall after this change installs — only that it should fall.
§6 proposes <=10%, carried as **OD-GSP-CALIB-001-001**
(`specs/README.md` §8). Per the owner's 2026-10-05 standing instruction,
this blocks MERGE of the implementing PR, never its drafting.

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
00:00 (+02:00) = `[1759002000, 1759608000)` UTC epoch, excluding any
session whose `working_dir` contains `goose-config` (§0.3):

- **The static floors bind exactly where issue #66 says.**
  `max_turns_for` (`bin/gsp:694-705`): spec-author 20, {spec-review,
  spec-verify, spec-draft} 25, pr-review 25, pr-fix 30, impl 60, other 8.
  Grouped by `sessions.recipe_json.title` (`role_of()`,
  `libexec/gsp-usage:137-155`) and counting one `usage_ledger` row per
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
  (`bin/gsp:699`) gives spec-review, spec-verify and spec-draft the SAME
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
  (`bin/gsp:2393`, set once per PR) and whose `created_at` is at or
  after the round's own start — and nothing else needs to be true for
  that match to be exclusive, because `review)`'s own per-PR
  `flock` (`bin/gsp:2397`) already serialises every round against that
  same directory.
- **The verdict line is the only place `READY` is decided, and every
  downstream reader shares one file.** `review)` extracts the findings
  into `$out` = `$CACHE/pr$pr-round$r.md` at `bin/gsp:2521-2538`, from
  the first non-blank line after `## Verdict`
  (`last_verdict`/`is_decide`, `bin/gsp:1233-1237`, `1395-1405`). Six
  call sites independently `grep -qE '^[[:space:]]*`?READY'` against
  that same file (reached via `latest_findings`/`fetch_findings`, never
  a second copy): `bin/gsp:2837`, `3104`, `3311`, `3445`, `3515`, `3892`.
  Rewriting the verdict line once, before `post_review` publishes it at
  `bin/gsp:2543`, is therefore sufficient for all six — no call site
  needs its own patch.

## 3. Scope

In scope: a new `libexec/gsp-calibration` Python module (house rule 2);
`bin/gsp`'s `max_turns_for` (`bin/gsp:694-705`) and the `usage)` command
(`bin/gsp:2359-2388`); the `review)` command's round-completion path
(`bin/gsp:2513-2549`), which both `gsp review`/`gsp loop` (PR Reviewer)
and `gsp specreview`/`gsp specloop` (Spec Reviewer) run through
(`bin/gsp:3606-3615`); `libexec/gsp-usage`'s per-role rendering
(`collect()`/`render()`, `libexec/gsp-usage:174-287`, `357-455`); a new
`tests/calibration` file sourced by `tests/run`, alongside `hardening`
and `telemetry`. Out of scope: `ladder_for`'s rung selection
(ENS-GSP-TELE-001 §5); the static floor VALUES themselves
(non-goal, §5); `custom_providers/dashscope.json`;
`agabuza/ensans-storefront` and ENS-WORKFLOW-001's own round/merge
mechanics (§0.2); any requirement of ENS-GSP-HARD-001 or
ENS-GSP-TELE-001, neither of whose own specification text this unit
edits. The gate is `bash tests/run` (specs/README.md §3).

## 4. Requirements

### 4.1 Calibration computation

| ID | Requirement |
|---|---|
| **FR-001** | Per-role turn samples from `sessions.db`, storefront scope. |
| **FR-002** | `ceil(p95 * 1.2)`, static floor, small-sample fallback. |
| **FR-003** | Single-recipe CLI entry point; result cached. |

**FR-001.** `libexec/gsp-calibration` exposes a function that, given an
open read-only `sessions.db` connection and a window in days, returns one
list of per-session turn counts per role title: one `usage_ledger` row
per turn, grouped by `session_id`, rolled up to the session's
`recipe_json.title` exactly as `role_of()` does
(`libexec/gsp-usage:137-155`, imported from `gsp-usage` via the same
`SourceFileLoader` pattern `gsp-usage` already uses for `gsp-models`,
house rule 2's "reuse" read as "do not fork a second copy"). Sessions
whose `working_dir` contains the literal substring `goose-config` are
excluded before grouping (§0.3). The window is measured on
`usage_ledger.created_timestamp`, matching `gsp-usage`'s own `LEDGER_SQL`
windowing convention.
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
(reused from `gsp-usage`, not reimplemented).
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
`computed_at`. Every invocation recomputes from the live database; the
cache is an audit artefact for `gsp usage` and tests to read, never a
staleness-avoidance layer a caller must think about.
*Acceptance:* run the CLI twice against the same fixture database with
two different `--recipe`/`--title`/`--floor` triples and the same
`--cache` path; assert the cache file, parsed as JSON, holds both
recipes' entries after the second run (the first call's entry survived).
Assert stdout on each call is exactly the effective cap as a bare
integer, nothing else.

### 4.2 Effective cap resolution in `bin/gsp`

| ID | Requirement |
|---|---|
| **FR-004** | `recipe_title()`: read a recipe's `title:` field. |
| **FR-005** | `max_turns_for`: override, then calibrated, then floor. |

**FR-004.** A new `recipe_title()` function, alongside
`recipe_provider`/`recipe_model`/`recipe_version`
(`bin/gsp:594-603`), reads a recipe's `title:` field the same way: one
`sed -n` extraction, stripping a surrounding pair of double quotes if
present (`recipes/spec-research-dashscope.yaml:2` and
`recipes/ui-check-code-aware.yaml:2` quote their titles; most recipes
do not).
*Acceptance:* a unit test calls `recipe_title` for `spec-author`,
`spec-review`, `spec-verify`, `spec-draft`, `pr-review`, `pr-fix`,
`impl`, and one quoted-title recipe, asserting each returns exactly the
string from §2's table, with no surrounding quotes or whitespace.

**FR-005.** `max_turns_for` keeps its existing case-statement body as
the static floor (renamed `static_max_turns_for`, identical values,
identical env-override check — ENS-GSP-HARD-001's FR-007 override
semantics are unchanged) and wraps it: `role_env MAX_TURNS <recipe>`
(`bin/gsp:666-671`) still wins outright when set — "env overrides, as
#52 defines them, still win," checked first, with no database lookup at
all when it fires. Otherwise, `max_turns_for` resolves the recipe's
title via `recipe_title` and invokes FR-003's CLI against
`$GSP_SESSIONS_DB` (default as `gsp usage` already resolves it,
`bin/gsp:2370`) with that title and the static floor, returning
whatever it prints. A database error, a missing database, or any
non-zero exit from the calibration CLI falls back to the static floor
and logs a `note`, never fails the calling `goose_run`.
*Acceptance:* with `GSP_MAX_TURNS_PR_FIX=99` set, assert `max_turns_for
pr-fix` returns `99` with no database read (verified by pointing
`GSP_SESSIONS_DB` at a path that does not exist and confirming no
failure). With the override unset and a fixture database reproducing
§2's Spec Reviewer figures, assert `max_turns_for spec-review` returns
`41`. With the override unset and `GSP_SESSIONS_DB` pointed at a
nonexistent path, assert `max_turns_for spec-review` returns `25` (the
static floor) rather than failing.

### 4.3 `gsp usage` visibility

| ID | Requirement |
|---|---|
| **FR-006** | Per-role table gains effective cap and capped-session count. |
| **FR-007** | `--json` carries the same two fields per role. |

**FR-006.** `gsp usage`'s per-role section
(`libexec/gsp-usage:432-442`) gains two columns: `cap` (the role's
current effective cap, FR-001/FR-002's computation over its own
14-day/min-8 window, independent of `gsp usage`'s own `[days]`
argument) and `capped` (how many of that role's sessions, within `gsp
usage`'s own reporting window, had turns at or above that cap). `bin/gsp`
passes the same static floor table FR-005 uses (recipe name, title,
floor — one shared source, never a second copy) to `gsp-usage` so it can
compute `cap` without guessing a floor; `gsp-usage` imports
`gsp-calibration`'s FR-001/FR-002 functions directly (in-process,
reusing the connection `collect()` already opened) rather than
shelling out.
*Acceptance:* a fixture database reproducing §2's Spec Reviewer and PR
Fixer shapes; run `gsp usage 7`; assert the rendered per-role table's
Spec Reviewer row shows `cap` 41 and `capped` 5, and the PR Fixer row
shows `cap` 30 and `capped` 0 — matching §2 exactly.

**FR-007.** `gsp usage --json`'s `roles` array carries `effective_cap`
and `capped_sessions` on every role object, computed identically to
FR-006.
*Acceptance:* the same fixture, run with `--json`; parse the output and
assert the Spec Reviewer object's `effective_cap` is `41` and
`capped_sessions` is `5`.

### 4.4 Capped-round detection and marking

| ID | Requirement |
|---|---|
| **FR-008** | Resolve a just-finished review round's own turn count. |
| **FR-009** | `incident review ... capped` when turns >= effective cap. |
| **FR-010** | Capped round: findings marked PARTIAL, verdict never READY. |

**FR-008.** Immediately after `goose_run` returns successfully for the
`review)` command's reviewer call (`bin/gsp:2513-2518`, which both PR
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
helper (`bin/gsp:115-119`) — producing an `incidents.log` row whose kind
is `review` and whose result is `capped`, in the same tab-separated
shape every other incident uses.
*Acceptance:* drive the `review)` command with `goose` stubbed to
succeed and a fixture database whose matching session has turns equal
to the resolved cap; assert `incidents.log` gains a row with kind
`review` and result `capped`, and that its detail contains both the
turn count and the cap. A second run whose matching session has turns
strictly below the cap asserts no such row is added.

**FR-010.** When FR-009 fires, before `$tmp` is moved to `$out`
(`bin/gsp:2534`) and before `post_review` publishes it
(`bin/gsp:2543`), the first non-blank line after `## Verdict` is
rewritten: if it matches `^[[:space:]]*`?READY`, the `READY` token is
replaced with `PARTIAL (round capped at <n>/<cap> turns)`; otherwise
(an `ISSUES: N` verdict that was itself capped) ` - PARTIAL (capped at
<n>/<cap> turns)` is appended to that line. The findings body already
produced is kept verbatim — this marks the round, it does not discard
what the reviewer found before running out of turns (ENS-GSP-WORKFLOW-
001's three-round budget and `DECIDE` escalation, §0.2, are untouched:
a `PARTIAL`-prefixed line matches none of `is_decide()`'s `READY`/
`ISSUES: N` patterns, so a capped round is never eligible to force a
`DECIDE` packet on an incomplete read). No code path reads `READY` from
a capped round's file: all six grep sites named in §2 read this same
rewritten file via `latest_findings`/`fetch_findings`.
*Acceptance:* with FR-009's fixture (a capped round whose model output
said `` `READY` ``), assert the published `$out` content's verdict line
no longer matches `^[[:space:]]*`?READY` anywhere, that it contains
`PARTIAL`, and that the findings body beneath it is byte-identical to
what the model produced. Drive `gsp loop`/`gsp specloop` against that
same fixture file with `goose`/`gh` stubbed to fail the test if asked
for another model call; assert the loop does NOT call `ready_ack_write`
and does NOT print "clean"/"READY" — it proceeds to another author
iteration exactly as an `ISSUES: N` round would. A second fixture whose
round was NOT capped and said `` `READY` `` asserts the verdict line is
untouched and the loop does reach `ready_ack_write`.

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
`sessions.db` rows or already-posted review rounds. No TTL, background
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
00:00 -> 2026-10-05 00:00 +02:00, `sessions.db`, excluding any
`goose-config` working directory): Spec Reviewer 5/14 capped (35.7%)
plus PR Reviewer 6/20 capped (30.0%) = **11/34 sessions capped
(32.4%)**, measured against the static floor (the only cap that existed
in that window).

**Target:** <=10% combined capped-rate for Spec Reviewer + PR Reviewer,
measured the same way, over a comparable 7-day window after this unit
is installed — **PROPOSED, OD-GSP-CALIB-001-001** (§0.4,
`specs/README.md` §8); the owner confirms, raises, or lowers this
number before the implementing PR is merged, never before it is opened
or iterated on.

**Re-measure command** (run against
`~/.local/share/goose/sessions/sessions.db` and `$GSP_CACHE`, no
network, no model call; `<start>`/`<end>` are the 7-day window's UTC
bounds after install):

    python3 -c "
    import sqlite3, json, os
    db = os.path.expanduser('~/.local/share/goose/sessions/sessions.db')
    cache = os.path.expanduser('~/.cache/gsp/calibration.json')
    c = sqlite3.connect(f'file:{db}?mode=ro', uri=True)
    start, end = '<start-epoch>', '<end-epoch>'
    rows = c.execute('''
      select s.id, s.working_dir, s.recipe_json, count(u.id)
      from sessions s join usage_ledger u on u.session_id = s.id
      where u.created_timestamp >= ? and u.created_timestamp < ?
      group by s.id
    ''', (start, end)).fetchall()
    caps = json.load(open(cache))['by_title'] if os.path.exists(cache) \
        else {}
    def title_of(rj):
        try:
            t = json.loads(rj or '{}').get('title')
            return t.strip() if isinstance(t, str) and t.strip() else None
        except Exception:
            return None
    capped = total = 0
    for sid, wd, rj, turns in rows:
        if 'goose-config' in (wd or ''):
            continue
        t = title_of(rj)
        if t not in ('Spec Reviewer', 'PR Reviewer'):
            continue
        total += 1
        eff = caps.get(t, {}).get('effective')
        if eff is not None and turns >= eff:
            capped += 1
    pct = 100 * capped / total if total else 0.0
    print(f'{capped}/{total} = {pct:.1f}%')
    "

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
9. The owner has reviewed and decided OD-GSP-CALIB-001-001 (§0.4) before
   the implementing PR is merged; the PR MAY be opened and iterated on
   beforehand. This specification PR itself is never self-merged.

## 8. Version history

| Version | Date | Change |
|---|---|---|
| 1.0.0 | 2026-10-05 | Initial specification. |
