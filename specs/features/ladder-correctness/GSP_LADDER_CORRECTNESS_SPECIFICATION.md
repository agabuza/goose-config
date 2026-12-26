# GSP Ladder Correctness — An Error-Only Goose Run Must Never Count As OK

**Specification ID:** ENS-GSP-LADR-001
**Status:** `Proposed` — ENS-GSP-LADR-001-ADOPT is accepted, so
implementation may begin once this specification merges.
**Version:** 1.0.9
**History:** see specs/changes/, newest v1.0.9
**Date:** 2026-10-01
**Owners:** agabuza (adoption and implementation-PR merge)
**Governing and related specifications:** ENS-SDS-001; ENS-WORKFLOW-001;
ENS-GSP-HARD-001 §4.2; ENS-GSP-TELE-001 §7; ENS-GSP-CONT-001 §4;
ENS-GSP-PROV-001 §4.3; ENS-GSP-VERD-001 FR-011.

## 0. Document control and precedence

### 0.1 Normative language

The terms MUST, SHOULD and MAY have the meanings assigned by ENS-SDS-001.
Every normative requirement this document introduces is numbered in §6.

### 0.2 Scope of authority

This document owns correctness of `goose_run`'s success classification,
post-conditions for the named artifact-producing roles, and bounded parallel
provider probing. It does not select providers, define a structured verdict,
or change the review-loop case-file protocol.

### 0.3 Relationship to governing and related specifications

ENS-SDS-001 governs this document's normative form and precedence.
ENS-WORKFLOW-001 governs implementation readiness, review, and human merge.
ENS-GSP-HARD-001 §4.2 remains the authority for `goose_run` invocation
timeouts and its `timeout` classification; this document supplements it only
for `provider_ready` and does not alter that classification. The `local`
class FR-011 adds is new and terminal, and is tested only after every
phrase set ENS-GSP-HARD-001's own handling depends on has already been
tested: no existing class is renamed, reordered or re-scoped, and the
circuit state ENS-GSP-HARD-001 FR-001-FR-003 owns is neither read nor
written for it (§6.5). One consequence is left open on purpose:
`gsp incidents summary`/`digest`'s worst-offender arithmetic
(ENS-GSP-HARD-001 FR-020) excludes only `baseline` today, so a `local`
incident will still be listed under its rung's subject until that
specification adds `local` to the same exclusion list. §7 names that as an
open hand-off to ENS-GSP-HARD-001; it is not a requirement of this
document and nothing here changes that arithmetic. ENS-GSP-TELE-001 §7
remains the authority for telemetry and its success-metric conventions.
ENS-GSP-CONT-001 §4 remains the authority for review-loop continuity and case
files; the per-rung verdict check here only prevents a false-success return
before that loop's existing post-hoc check. ENS-GSP-PROV-001 §4.3 remains
the authority for `gsp clean`'s sweep: FR-010 here adds a fourth artifact
class alongside the three that specification defines, and reuses its
stale-hours rule (FR-011), its dead-pid rule (FR-012) and its
one-note-per-removal rule (FR-013) unchanged. `--locks`, `--states` and
`--ledgers` keep their exact present meaning, including `--ledgers`'
archive-then-remove step, which the new class does not use. The attempt
log's own name and its matching rule (`RE_ATTEMPT`) stay this document's
own, FR-009/FR-010's invention from the start, reusing only PROV-001's
generic stale-hours/dead-pid test — FR-015 (§6.6) adds a field to that
name and leaves the matching rule unchanged, for the reason stated there.
ENS-GSP-VERD-001 FR-011 remains the authority for explaining a rejected
verdict; FR-014 (§6.6) only calls the `reasons` command `libexec/gsp-verdict`
already implements in support of FR-011's incident text, against the same
capture FR-004's existing `extract` call already reads.

### 0.4 Adoption gate

**ENS-GSP-LADR-001-ADOPT — owner: agabuza.** The owner accepted this gate on
2026-10-06, so implementation may be built once this
specification merges. There are no unresolved design parameters: the requested
provider phrases, role artifacts, probe bounds, test fixtures, primary metric,
and non-goals are specified in §§4-8. The 2026-10-18 retrospective's two
additions (§6.4's attempt-log retention, §6.5's `local` class) carry their
own stated defaults — an 8 KB cap, a 5-second ceiling, and the ready-banner
test — so they open no new design parameter and the accepted gate stands.
Issue #231's three fixes (§6.6) carry the same kind of stated default —
`GSP_NOVERDICT_RETRIES` defaults to 1 — so they likewise open no new
design parameter.
The ADOPT record's `revisit_when` ("the implementing PR finds a requirement
it cannot meet") is not triggered by an amendment that only adds
requirements. The standing 2026-10-01 owner
instruction permitted this draft specification PR without waiting for a merge;
the ordinary ENS-WORKFLOW-001 §5 human-merge gate remains separate.

## 1. Executive decision

`goose_run`'s ladder (bin/gsp:570-723, `classify_out` at bin/gsp:1942-2078)
exists to try the next provider when one fails. It only works if "failed" is
classified correctly. Issue #57 (PR #56, review round 1, 2026-10-01 02:52):
`fallback.log` recorded `pr-review chatgpt_codex/gpt-5.6-terra ok`, but the
session's only output was a rate-limit refusal and a network error, twice.
Goose exited 0, `classify_out` had no marker to match, so it took the
`st == 0` shortcut straight to `ok` — the healthy `claude-acp` rung was never
tried, and the loop died with "the reviewer produced no verdict" (the exact
hard-stop this specification closes). The same bug independently killed two
spec-review rounds inside this repo's own baseline window (§2) with the
identical symptom. `gsp probe` separately hung past 6 minutes during the
outage, for a different but related reason (§2): its own `timeout` call
cannot actually kill a hung stream. This unit makes an error-only exit 0
reclassify the same as a non-zero exit, gives artifact-producing roles a
post-condition so an empty success cannot be mistaken for one, and bounds
`gsp probe` so one hung provider cannot block the whole table.

The 2026-10-18 retrospective (C28) found two further ways this same ladder
misreports itself, both downstream of the classification fix above. First,
nothing survives a failed attempt: the attempt's only capture is a
`mktemp` file removed by `goose_run`'s own `RETURN` trap
(bin/gsp:3203,3219), so an attempt that printed no "Ran into this error"
block leaves an incident with an empty detail and no retrievable output —
44% of the `model` incidents in the retrospective's own window, and every
instant failure by construction. Second, a failure that never reached a
provider at all — an unparsable recipe, a missing binary, a bad argument —
is classified `fail` exactly like a provider failure, so it walks the
entire ladder and charges each rung a loss no provider caused. This
amendment keeps a capped copy of every non-`ok` attempt, and gives that
second shape its own terminal class, `local`, which stops the ladder the
way `auth` already does.

## 2. Problem and evidence

- **The `ok` shortcut fires on text alone, before any phrase check.**
  `classify_out` (bin/gsp:1942-2078): when the "Ran into this error" marker is
  absent, line 897-900 is `if [[ -z $err ]]; then (( st == 0 )) && { echo ok;
  return; }; err=$t`. A provider refusal that Goose's own transcript relays
  as plain assistant text — never wrapped in Goose's "Ran into this error"
  block — never reaches the quota/transient `case` arms below it
  (bin/gsp:2021-2056) at all once `st` is 0. This is precisely PR #56's
  failure: "Rate limit exceeded: The usage limit has been reached." and
  "Network error: Could not connect to chatgpt.com", with goose exiting 0.
- **The same bug, confirmed live in this repo's own cache, twice, in the
  baseline window.** `$GSP_CACHE/pr140-round3.failed.log` (mtime
  2026-09-24T09:26:48+02:00) and `$GSP_CACHE/pr142-round2.failed.log` (mtime
  2026-09-24T10:08:05+02:00) both end in exactly "Network error: Stream
  decode error: error decoding response body" / "Please resend your message
  to try again." — and `$GSP_CACHE/fallback.log` has a `spec-review
  dashscope/qwen3.8-max ok 0` row at each identical timestamp. Both rounds
  died at bin/gsp:9122's `die "the reviewer produced no verdict..."` despite
  `goose_run` having reported the rung `ok`. (A third window file,
  `pr138-round4.failed.log`, is a recipe-YAML parse error with no provider
  phrasing at all — a different bug, excluded from this unit's scope and
  from its success metric; see §7 and §8.)
- **The ladder already treats `quota`/`transient` identically regardless of
  exit status — no new branch is needed once classification is fixed.**
  goose_run's per-rung `case "$cls" in ... esac` (bin/gsp:3682-3852) switches
  purely on the string `classify_out` returned; `$st` is consulted only for
  the 124/137 timeout backstop (bin/gsp:1962) and the default failure message
  (bin/gsp:3845). A `quota` or `transient` classification already retries
  the same rung (bin/gsp:3748-3754) or swaps to the next one
  (bin/gsp:3775-3790) exactly the same way whether `st` was 0 or not. Fixing
  `classify_out`'s return value is therefore sufficient by itself to make
  "the ladder proceeds exactly as for a non-zero exit" true; no second
  mechanism is needed for that half of the requirement
  (ENS-GSP-LADR-001-FR-001).
- **A role that must leave an artifact already has an ad hoc, hard-stop
  version of a post-condition — not a reclassify-and-fall-back one.** The
  reviewer path already dies outright when no `## Verdict` survives
  (bin/gsp:9117-9122: `die "the reviewer produced no verdict..."`), instead
  of treating the rung as failed and trying the next one. Push-producing
  roles have the equivalent ad hoc check, duplicated four times, always
  **after** `goose_run` has already returned 0 and always a hard `halt`/
  `die`, never a same-call fallback: spec-author in `define`
  (bin/gsp:9919-9930), spec-author in `specloop` (bin/gsp:12688-12692),
  pr-fix in `build-pr` (bin/gsp:10296-10303), and pr-fix in `loop`
  (bin/gsp:12787-12793). Three of the four — `define`, `specloop`,
  `build-pr` — share the same shape:
  `before=$(head_of "$br")` / `after=$(head_of "$br")`, then halt if
  unchanged. `loop` (bin/gsp:12785-12793) instead calls `remote_head_or_die`
  for each read, which dies immediately on any empty result rather than
  comparing before/after — a materially different failure mode: it cannot
  silently tolerate the empty-vs-empty read the other three sites' plain
  `head_of` comparison allows.
- **A per-role registry function already exists for exactly this shape of
  rule.** `timeout_for` (bin/gsp:1763-1784) and `max_turns_floor`
  (bin/gsp:1795-1824), whose env override now lives in `max_turns_resolve`
  (bin/gsp:1847-1875), already map a recipe name to a per-role value with a
  `case` statement and an env-var override, read once before `goose_run`'s
  rung loop begins.
  `post_condition_for` (§6.2) follows the identical pattern.
- **`gsp probe`'s own timeout cannot actually kill a hung stream.**
  `provider_ready` (bin/gsp:2082-2097) runs `timeout
  "${GSP_PROBE_TIMEOUT:-120}" goose run ...` with no `--kill-after`.
  `goose_run`'s own invocation of the same `goose run` binary
  (bin/gsp:3455,3456) already learned this lesson — `timeout --kill-after=30s`
  — specifically because a stream that ignores SIGTERM otherwise just hangs
  until the process eventually exits on its own (bin/gsp:3421-3423's own
  comment: "the hung-socket case this exists for"). `provider_ready` never
  received the same fix, which is the direct mechanical cause of "`gsp probe`
  also hung > 6 min during the outage."
- **`gsp probe` is sequential, not parallel, compounding the same bug.** The
  `probe)` block (bin/gsp:8297-8366) runs a `for rung in ...; do ...; done`
  loop over nine fixed provider/model pairs (bin/gsp:8324-8329), calling
  `provider_ready` once per rung, one at a time. With the per-probe default
  of 120s and no `--kill-after`, a single hung rung can block the whole
  table indefinitely; today's 9-rung loop already multiplies ordinary
  (non-hung) per-probe latency by up to 9x before printing a single row.
- **Reviewer recipes can be selected at run time.** `gsp review` resolves
  `review_recipe=${GSP_REVIEW_RECIPE:-pr-review}` (bin/gsp:8796) and invokes
  `goose_run "$review_recipe"` (bin/gsp:9056); `GSP_REVIEW_RECIPE=<name>` is
  a supported knob (bin/gsp:13571). Thus
  `review-dashscope`, which declares `## Verdict`, can reach `goose_run`.
  The verdict post-condition in §6.2 covers it; this unit does not change
  provider order or wire any otherwise-unused recipe into a command.
- **A failed attempt leaves no error text, because the only copy of its
  output is deleted on return.** `goose_run` captures every attempt into
  `raw=$(mktemp ...)` (bin/gsp:3203) and installs
  `trap "command rm -f '$raw'" RETURN` on the very next line
  (bin/gsp:3219). `classify_out` is handed only `tail -c 8000 "$raw"`
  (bin/gsp:3498), and the incident record keeps only what
  `grep -a -m1 -A2 'Ran into this error'` finds (bin/gsp:3665-3666), itself
  truncated to 400 characters by `incident` (bin/gsp:393). An attempt with
  no "Ran into this error" block therefore records an empty detail, and the
  output that would have explained it is gone the moment `goose_run`
  returns. Verified live 2026-10-19 against `$GSP_CACHE/incidents.log` for
  the retrospective's own 14-day window (rows at or after 2026-10-05):
  **67 of 152** `model` incidents (44.1%) carry an empty detail field —
  and of the 19 whose result is `fail`, **19 of 19** do.
- **An instant local failure walks the whole ladder, and every rung on it
  is charged for the walk.** `classify_out` has no class for "this attempt
  never reached a provider". A run that dies before Goose's own
  `goose is ready` banner (the banner bin/gsp:3469 already greps for)
  matches no phrase set, so it falls through to `echo fail`
  (bin/gsp:2076-2077), and `fail` lands in the per-rung `case`'s default arm
  (bin/gsp:3834-3851), which notes the failure and steps to the next rung.
  Verified live 2026-10-19 over the same window: `$GSP_CACHE/fallback.log`
  holds **19** `fail` rows and, cross-referenced against
  `$GSP_CACHE/run-*.ledger`'s own duration column, **16 of the 19 ran 0 or
  1 second** and form **6 complete ladder walks** — two four-rung
  `pr-review` ladders (2026-10-06T01:52:09, 2026-10-06T06:43:56) and four
  two-rung `spec-review` ladders (2026-10-15T11:04:43, 11:04:46, 11:04:52,
  11:05:36) — every rung of each exhausted inside one second. The other 3
  are genuine mid-run failures (exit 15 after 440 s, 141 s and 73 s).
  Recomputing per-rung ok-rate over the same window with only those 16 rows
  excluded moves every affected rung by about three points:
  `chatgpt_codex/gpt-5.6-terra` 60.8% -> 63.2%,
  `claude-acp/claude-opus-5[1m]` 83.9% -> 87.0%,
  `claude-acp/claude-sonnet-5[1m]` 81.5% -> 84.6%,
  `dashscope/deepseek-v4-pro-0813` 73.7% -> 75.3%,
  `dashscope/deepseek-v4.1-flash` 26.7% -> 30.8%. The ladder's own health
  record is being moved by failures no provider caused.
- **The ladder already has a terminal, non-provider class to copy.** The
  `auth)` arm (bin/gsp:3791-3797) is the shape `local` needs: it notes the
  cause, returns 1, and never swaps — "swapping would just hide it," as its
  own message says. A local failure is the same kind of thing: the next
  rung can no more fix an unparsable recipe than it can fix a rejected
  credential. No new control-flow mechanism is needed, only a second arm
  of a kind the switch already has.
- **The attempt log has an existing naming and sweep convention to
  inherit.** `GSP_RUN_ID` (bin/gsp:95) keys one top-level `gsp` invocation
  as `<timestamp>-<pid>`, and `RUN_LEDGER` (bin/gsp:97) already names a
  per-run cache file from it. `gsp clean --ledgers` sweeps those by parsing
  that embedded pid (`libexec/gsp-clean`'s `RE_LEDGER`, ENS-GSP-PROV-001
  FR-012). A per-attempt capture named from the same run id is swept by
  the same rule, with no new liveness concept to invent.

## 3. Current implementation assessment

`classify_out` has an exit-zero shortcut before it reaches its existing
quota/transient phrase taxonomy (bin/gsp:1942-2078). `goose_run` then acts only
on that classification (bin/gsp:3682-3852). The reviewer and push-role paths
perform their artifact checks after `goose_run` returns, where failure stops
rather than falls back (bin/gsp:9117-9122, 9919-9930, 10296-10303,
12688-12692, 12787-12793). `provider_ready` has an unbounded-after-SIGTERM
`timeout`, and `probe)` invokes it serially for nine rungs
(bin/gsp:2082-2097, 8297-8366). Each attempt's capture is a `mktemp` file
destroyed by `goose_run`'s own `RETURN` trap (bin/gsp:3203,3219), so no
non-`ok` attempt's output outlives the call; and `classify_out` has no
class for a run that failed before it reached a provider, so such a run is
`fail` and walks every remaining rung (bin/gsp:2076-2077, 3834-3851). §2
provides the observed evidence.

## 4. Scope and non-goals

In scope: `classify_out` (bin/gsp:1942-2078); a new `post_condition_for`
registry function and the per-rung enforcement it drives inside `goose_run`
(bin/gsp:2813-3884); every push-role `goose_run` call site named in FR-005
(six sites, not only the four existing ad hoc before/after checks named in
§2): `pr-fix` in `fix` (bin/gsp:9615); `spec-author` in `define`
(bin/gsp:9913), `specnew` (bin/gsp:10994), `feature` (bin/gsp:11175),
`specpr` (bin/gsp:11364), and `specloop` (bin/gsp:12682) — an added
`--post-ref` argument to each `goose_run` call, nothing else about their
control flow;
`provider_ready` (bin/gsp:2082-2097) and the `probe)` command block
(bin/gsp:8297-8366). Added by this amendment: `classify_out`'s argument
list (bin/gsp:1942), which gains the two per-attempt facts the `local` test
needs; the attempt-capture write inside `goose_run`'s attempt loop
(bin/gsp:3320-3854), beside the `fallback.log` and `$RUN_LEDGER` rows it
already writes (bin/gsp:3613-3629); one new `local)` arm in the per-rung
`case` (bin/gsp:3682-3852); and the fourth artifact class in the
`clean)` case arm's `--locks|--states|--ledgers` flag branch with its
selection rule in
`libexec/gsp-clean`. Added by issue #231 (§6.6): the `transient)` arm's
same-rung retry bound (bin/gsp:3807-3821), which reads a second env var,
`GSP_NOVERDICT_RETRIES`, for one cause; the `verdict`-kind post-condition
check's diagnostic call (bin/gsp:3579-3592); and the attempt-capture
path (bin/gsp:3700), which gains the recipe field. The gate is `bash tests/run`
(constitution H-01); new classification and concurrency-bookkeeping logic
beyond plain string matching goes under `libexec/` with tests under
`tests/ladder` (mirroring `tests/hardening`, `tests/telemetry`,
`tests/continuity`), per constitution H-02. Out of scope is listed in §7.

## 5. Correctness architecture

The ladder has five correctness boundaries. First, it classifies each captured
provider result before it declares a rung successful. Second, it verifies the
artifact a role is required to leave before returning success from that rung.
Third, it bounds each independent provider-health observation and the whole
probe command. Fourth, it keeps the evidence for every attempt it rejected,
for exactly as long as that evidence is worth keeping. Fifth, it
distinguishes a failure of its own making from a failure of the provider's,
and declines to spend the ladder — or the ladder's health record — on the
former. The following functional requirements define those boundaries.

## 6. Functional requirements

### 6.1 `classify_out` closes the ok-with-error-text gap

| ID | Requirement |
|---|---|
| **FR-001** | Tail-of-output phrase match before the `st==0` ok shortcut. |
| **FR-002** | No second mechanism needed; regression-test the switch. |

**ENS-GSP-LADR-001-FR-001.** Before `classify_out`'s
`(( st == 0 )) && { echo ok; return; }` shortcut (bin/gsp:1999) fires, it
first checks the last four non-blank, non-separator lines of `$t` (the same
input it already receives — the run's captured output) against four phrase
sets, in this order:

1. Quota phrases — the identical set already matched at bin/gsp:2022-2027
   (`"usage limit has been reached"`, `"Rate limit exceeded"`,
   `"rate_limit_exceeded"`, `"quota exceeded"`, etc.). A match: `echo quota;
   return`.
2. Context phrases — the existing set at bin/gsp:2042-2043. A match:
   `echo context; return`.
3. Auth phrases — the existing set at bin/gsp:2046-2047. A match: `echo auth;
   return`.
4. Transient/network phrases — the existing overload set (bin/gsp:2050-2055)
   plus four new ones named directly in issue #57: `"Network error"`,
   `"Could not connect"`, `"Please retry"`, `"Please resend"`. A match:
   `echo transient; return`.

Only after none of the four sets matches, and after FR-011's `local` test
has also declined the attempt, does the existing `st==0` `ok`
shortcut run unchanged. FR-011 inserts itself immediately before that
shortcut and leaves all four phrase sets above it, and their order,
exactly as this requirement states them. A non-zero `st` with no
marker is unaffected — it
already falls through to `err=$t` and the full existing `case` chain
(bin/gsp:2021-2056), which this requirement does not touch. "The last four
non-blank, non-separator lines" (blank lines and a `───`-only line stripped)
is deliberately narrow: it matches the real shape of every confirmed
instance in §2 (a short refusal, alone, at the very end of the transcript)
without inspecting earlier tool-call output, which the existing "Ran into
this error" marker search also never does.
*Acceptance:* a fixture built from `pr142-round2.failed.log`'s own tail
("Network error: Stream decode error..." / "Please resend your message to
try again.", status 0): asserts `transient`, not `ok`. A second fixture
using PR #56's own text (rate-limit plus a network line, status 0): asserts
`quota` (quota phrase set checked first). A third, negative-control fixture
ending in real assistant prose or a `## Verdict` heading, status 0, with one
of the four new phrases appearing only in **earlier** tool-call output (not
in the last four lines): asserts `ok` — proving the narrow tail window does
not turn a real success into a false failure.

**ENS-GSP-LADR-001-FR-002.** No new branching is required in `goose_run`'s
per-rung `case "$cls" in ... esac` (bin/gsp:3682-3852): it already drives
the identical retry-then-swap behaviour for `quota` and `transient`,
regardless of `$st` (§2). This requirement is a regression guarantee, not new
code: once FR-001 reclassifies an error-only exit-0 run, the existing switch
must still route
it through the same `quota`/`transient` handling a genuine non-zero exit
gets, with no exit-status-conditioned special case anywhere in that switch.
FR-012 adds one new arm, `local)`, to the same switch. That does not
weaken this guarantee: it is a guarantee about the `quota` and `transient`
arms specifically — they must keep routing an error-only exit-0 run
exactly as they route a non-zero exit — and an added arm for a class
neither arm can ever receive leaves both untouched.
*Acceptance:* a fixture ladder of two rungs where rung 0 is stubbed to exit
0 with PR #56's own error-only text and rung 1 is stubbed to exit 0 with a
real result: asserts `goose_run` returns 0, the result is rung 1's, and
`fallback.log` shows rung 0 classified `quota` (not `ok`) immediately
followed by rung 1 classified `ok` — the complete "fallback to next rung"
path end to end.

### 6.2 A post-condition for roles that must leave an artifact

| ID | Requirement |
|---|---|
| **FR-003** | `post_condition_for(recipe)`: `verdict` \| `push` \| none. |
| **FR-004** | `ok` that fails its post-condition reclassifies `transient`. |
| **FR-005** | The four push call sites pass the ref the push lands on. |

**ENS-GSP-LADR-001-FR-003.** A new function, same shape and placement as
`timeout_for`
(bin/gsp:1763-1784), maps a recipe name to a post-condition kind:

    post_condition_for() {   # post_condition_for <recipe> -> kind, or empty
      case "$1" in
        pr-review|spec-review|spec-verify|review-dashscope|\
        spec-code-dashscope)               printf 'verdict' ;;
        spec-author|pr-fix)                printf 'push' ;;
      esac
    }

Every other recipe `gsp` invokes (`impl`, `docs`, `intake`, etc.) gets no
post-condition — an unlisted recipe keeps today's behaviour exactly, the
same convention `context_limit_for` already uses for an unlisted role
(bin/gsp:1896-1902). This is deliberately scoped to the two artifact shapes
the problem statement itself names ("review findings file, author/fixer
push"); `impl`'s own completion signal (an opened PR, checked separately by
`no_open_pr`) is a different shape and stays out of this unit (§7).
`review-dashscope` and `spec-code-dashscope` declare `## Verdict` and are
explicit verdict entries, including when the former is selected through
`GSP_REVIEW_RECIPE` (§2).
*Acceptance:* a table-driven test asserts `post_condition_for` returns
`verdict` for `pr-review`, `spec-review`, `spec-verify`, `review-dashscope`,
and `spec-code-dashscope`; `push` for `spec-author`, `pr-fix`; and empty for
`impl` and one made-up recipe name.

**ENS-GSP-LADR-001-FR-004.** Inside `goose_run`'s per-rung attempt loop,
immediately after
`cls=$(classify_out ...)` (bin/gsp:3498) and before that classification is
written to `fallback.log` (bin/gsp:3613-3616), a `cls == ok` result for a
recipe with a non-empty `post_condition_for` is checked against that
post-condition:

- `verdict`: `grep -q '## Verdict' "$raw"` against the **full** raw capture
  for this rung (not the `tail -c 8000` slice `classify_out` receives) — the
  same full-file check the reviewer path's own existing post-hoc code
  already performs at bin/gsp:2895/2900, just run here, per rung, instead of
  once after `goose_run` has already returned.
- `push`: `--post-ref` is required. Before entering the rung loop and again
  after each otherwise-`ok` attempt, `goose_run` reads the named remote ref.
  Each read MUST distinguish a git failure from a successfully-queried
  absent ref — unlike `remote_head_or_die` (bin/gsp:6471-6478), which dies on
  either case alike: an `ls-remote` command failure is a git failure that
  stops the command without changing `cls`, writing a provider-ladder row,
  or spending another rung. A successfully queried absent ref is represented
  as empty, so an empty before value followed by a non-empty after value
  passes; equal values, including two successfully read empty values, mean
  unmet. If a `push`
  recipe reaches `goose_run` without `--post-ref`, it MUST fail invocation
  before the rung loop rather than compare an empty ref or classify a rung.

A post-condition that fails overrides `cls` to `transient` **before** the
`fallback.log` line is written, so the log records what actually happened
(an empty `ok` never appears in `fallback.log` for these recipes again) and
falls into the exact `transient` handling FR-002 already guarantees:
same-rung retry up to `GSP_RETRIES`, then the next rung. Its fallback note
and incident record MUST identify `post-condition unmet`, not attribute the
failure to upstream overload; `transient` remains solely the control-flow
classification. A post-condition that passes changes nothing; `cls` stays
`ok` and `goose_run` returns 0 as today. This closes the gap named directly
in the problem statement: "an ok exit that fails it is reclassified transient
for that rung and the next rung runs." The four existing caller-side
before/after halts (§2) are left in place unchanged as a defensive backstop
— they are expected to stop firing for this failure class once FR-004 ships
(§6.2), not removed, since `goose_run` returning 0 for a `push` recipe now
already proves the push happened.
*Acceptance:* a fixture where rung 0's stub exits 0, prints ordinary
(non-error) assistant text, but makes no commit on the fixture branch, and
rung 1's stub actually commits: asserts `goose_run` returns 0, `fallback.log`
shows rung 0 as `transient` (not `ok`) immediately followed by rung 1 as
`ok`, and the fixture branch head matches rung 1's commit. A second fixture
where every rung fails its post-condition: asserts `goose_run` returns 1 and
every `fallback.log` row for the call is `transient`, none `ok`, and each
row identifies `post-condition unmet`. A third fixture (the reviewer
`verdict` kind) mirrors the first, using a raw capture with no `## Verdict`
heading for rung 0 and a real verdict for rung 1. A fourth simulates an
`ls-remote` command failure: asserts `goose_run` fails as a git error, leaves
`cls` unmodified, and writes no `transient` fallback or provider incident.

**ENS-GSP-LADR-001-FR-005.** `goose_run` gains a new leading flag, stripped
from `args` the same way `--provider`/`--model` already are
(bin/gsp:2824-2830):
`--post-ref <ref>`, consumed only when `post_condition_for` returns `push`.
Every push-role call site MUST pass it: `pr-fix` in `fix` (bin/gsp:9615), and
`spec-author` in `define` (bin/gsp:9913), `specnew` (bin/gsp:10994),
`feature` (bin/gsp:11175), `specpr` (bin/gsp:11364), and `specloop`
(bin/gsp:12682). Each
passes the branch it instructed the author or fixer to push (`"$(pr_branch
"$pr")"` for `fix`; `"$br"` for `define` and `specloop`; and the command's
specification branch for `specnew`, `feature`, and `specpr`). A `push` call
without `--post-ref` fails as FR-004 requires. A recipe whose
`post_condition_for` is `verdict` or empty ignores `--post-ref` if one is
passed, and needs none.
*Acceptance:* a test stubs `goose_run` for all six call sites and asserts the
captured argument list includes a `--post-ref` entry naming the branch that
each command instructs its author or fixer to push. A separate direct
`goose_run spec-author` fixture without `--post-ref` asserts invocation fails
before it starts a rung.

### 6.3 `gsp probe`: parallel, individually bounded, overall-capped

| ID | Requirement |
|---|---|
| **FR-006** | `provider_ready`'s `timeout` actually kills a hung stream. |
| **FR-007** | `gsp probe` runs its rungs concurrently, not sequentially. |
| **FR-008** | An overall cap; a still-running rung reports `TIMEOUT`. |

**ENS-GSP-LADR-001-FR-006.** `provider_ready` (bin/gsp:2082-2097) adds
`--kill-after=10s` to
its existing `timeout "${GSP_PROBE_TIMEOUT:-120}"` call — the identical
pattern `goose_run`'s own invocation already uses (bin/gsp:3455,3456,
`--kill-after=30s`) for the identical reason: a `timeout` with no
`--kill-after` only sends SIGTERM once and then waits for the child to
actually exit, which a hung socket never does on its own. This alone closes
the direct mechanical cause of "`gsp probe` also hung > 6 min" (§2); FR-007
and FR-008 close the compounding sequential-loop problem.
*Acceptance:* a stub `goose run` that traps and ignores SIGTERM and sleeps
far longer than `GSP_PROBE_TIMEOUT`: asserts `provider_ready` returns
(failing, since no `ok` was produced) within `GSP_PROBE_TIMEOUT` plus the
10s kill grace, not after the stub's full sleep.

**ENS-GSP-LADR-001-FR-007.** The `probe)` block's
`for rung in ...; do ...; done` loop
(bin/gsp:2471-2483) launches each rung's `provider_ready` check as a
background job (each job's one row of output — provider, model, status,
circuit — written to its own temp file, following the same per-PR-file
bookkeeping convention `libexec/gsp-case` already uses, specs/
GSP_REVIEW_LOOP_CONTINUITY_SPECIFICATION.md FR-001), then waits on all nine
jobs instead of iterating them serially. The printed table's row order is
unchanged (the fixed nine-rung list, bin/gsp:8324-8329, in its existing
order), only the probing itself runs concurrently.
*Acceptance:* a fixture with nine stubbed rungs each sleeping
`GSP_PROBE_TIMEOUT - 1` seconds: asserts total wall-clock for `gsp probe`
stays within roughly one rung's worth of time (one `GSP_PROBE_TIMEOUT`
window plus fixed overhead), not nine times that; all nine rows report a
completed status (`ok` or `UNAVAILABLE`), and none reports `TIMEOUT` —
proving concurrency, not just a cap that stops sequential work.

**ENS-GSP-LADR-001-FR-008.** A new overall cap, `GSP_PROBE_CAP` (default:
`GSP_PROBE_TIMEOUT` plus 30 seconds, overridable independently), bounds the
whole `probe)` command's wall-clock regardless of how many rungs are still
outstanding. A background job (FR-007) still running when the cap elapses
is not waited on further: its row prints `TIMEOUT` in the STATUS column
(distinct from `ok` and today's `UNAVAILABLE`, which both mean the probe
actually completed), and the command still prints every other row and exits
0 — `gsp probe` is an advisory, read-only check (§1's "cheap enough to run
before committing to an unattended build"); it must never itself become the
thing that hangs an operator's terminal.
*Acceptance:* a fixture sets `GSP_PROBE_CAP` below `GSP_PROBE_TIMEOUT`, then
uses eight ordinary stubbed rungs (fast `ok`/`UNAVAILABLE`) and one stubbed
to sleep well past the cap: asserts the command returns at or just after
`GSP_PROBE_CAP`, exits 0, prints all nine rows, and the slow rung's row reads
`TIMEOUT`. This makes the overall cap, rather than FR-006's timeout and
10-second kill grace, the binding limit.

### 6.4 Every non-`ok` attempt's output outlives the attempt

| ID | Requirement |
|---|---|
| **FR-009** | Keep a capped copy of every non-`ok` attempt's capture. |
| **FR-010** | `gsp clean --attempts` prunes them on the existing rule. |

**ENS-GSP-LADR-001-FR-009.** After the `fallback.log` and `$RUN_LEDGER`
rows for an attempt are written (bin/gsp:3613-3629) — by which point `cls`
is final, FR-004's post-condition override included — and before the
incident record that names the file (bin/gsp:3649-3666), `goose_run` MUST
retain the attempt's captured output whenever `cls` is anything other
than `ok`:

    tail -c "${GSP_ATTEMPT_LOG_BYTES:-8192}" "$raw" \
      > "$CACHE/attempt-$GSP_RUN_ID-<k>.log"

- The cap is 8 KB (8192 bytes), overridable with
  `GSP_ATTEMPT_LOG_BYTES`. The retained bytes are the **tail** of the
  capture: the end is where a failure's own words are, and it is the same
  end `classify_out` already reads. The existing `tail -c 8000`
  (bin/gsp:3498) is a separate, unchanged slice feeding classification;
  this one is the artifact.
- `<k>` is a per-invocation attempt counter, starting at 1 and
  incremented once for every `goose run` this invocation actually makes.
  It is **not** the rung index `n`: a same-rung `transient` retry
  (bin/gsp:3320) reuses `n` and would overwrite the first attempt's
  evidence, which is precisely the evidence a repeated failure needs. A
  rung the breaker parked (bin/gsp:3279-3294) runs no `goose run`, so it
  neither increments `<k>` nor writes a file.
- `$GSP_RUN_ID` (bin/gsp:95) keys the file to one top-level `gsp`
  invocation and carries that invocation's pid, which is what makes
  FR-010's sweep possible without a new liveness concept.
- The file MUST be created mode 600, as the `mktemp` capture it copies
  already is (bin/gsp:3203): a failed attempt's output can contain
  whatever the provider echoed back, and this requirement must not widen
  who can read it.
- The write is best-effort, like the `fallback.log` and `$RUN_LEDGER`
  rows beside it (bin/gsp:3613-3629): a failure to write MUST NOT change
  `cls`, the ladder's path, or `goose_run`'s return value.
- An `ok` attempt retains nothing. The `RETURN` trap (bin/gsp:3219) stays
  exactly as it is — `$raw` is still removed when `goose_run` returns;
  this requirement adds a copy, it does not extend the original's life.

*Acceptance:* a fixture whose rung-0 stub exits 1 printing three lines and
no "Ran into this error" block, and whose rung-1 stub succeeds: asserts
exactly one `attempt-<recipe>-<run>-1.log` exists under the fixture
`$CACHE` (the recipe field FR-015, §6.6, adds), that
its content is the stub's own output, that its mode is 600, that no file
is written for rung 1's `ok` attempt, and that the capture `$raw` itself
is gone after the call. A second fixture sets `GSP_ATTEMPT_LOG_BYTES=64`
against a stub printing 10 KB: asserts the retained file is 64 bytes and
holds the **last** 64 bytes. A third fixture makes `$CACHE` unwritable:
asserts `goose_run`'s classification, fallback rows and return value are
byte-for-byte what they are without the failure. A fourth fixture forces
two `transient` attempts on one rung (`GSP_RETRIES=1`): asserts two
distinct files, `attempt-<recipe>-<run>-1.log` and
`attempt-<recipe>-<run>-2.log`, each
holding its own attempt's output.

**ENS-GSP-LADR-001-FR-010.** `gsp clean` gains a fourth artifact class,
`--attempts`, alongside the three ENS-GSP-PROV-001 §4.3 defines. It parses
and combines exactly as they do (the `clean)` case arm's flag
parser), honours `--dry-run`
identically, is a usage error when combined with a bare PR number, and
emits one `note()` line per removal (or per would-be removal) naming the
path — ENS-GSP-PROV-001 FR-013, unchanged. Selection lives in
`libexec/gsp-clean` with the others: an `attempt-*.log` file qualifies for
removal when its mtime is older than `GSP_CLEAN_STALE_HOURS` (default 48,
the same env var and default as ENS-GSP-PROV-001 FR-011/FR-012) **and**
the pid embedded in its name is dead (`kill -0` fails) — the identical
two-condition rule FR-012 applies to `run-*.ledger`, and for the identical
reason: the filename carries the pid that wrote it and there is no owning
PR. A filename yielding no `^[0-9]+$` pid is skipped and named once on
stderr, mirroring FR-011's and FR-012's own skip rules, since
`GSP_RUN_ID` is env-overridable (bin/gsp:95). There is no archive step:
the file is already a capped copy of transient output, not a ledger of
rows, so a qualifying attempt log is removed outright and nothing is
appended to `retro/ledger.tsv`. `--locks`, `--states` and `--ledgers` are
not changed in any way, nor are bare `gsp clean` and `gsp clean <pr>` —
an attempt log is run-keyed, never PR-keyed.
*Acceptance:* fixture `attempt-20260101-000000-999999-1.log` (a pid chosen
not to exist on the test host), mtime 72 hours old: `gsp clean --attempts`
asserts it is removed, with one `note()` line naming it, and that
`retro/ledger.tsv` is untouched. Fixture with a real backgrounded `sleep`
pid in the name, mtime 72 hours old: asserts kept. Fixture with a dead pid
but mtime 1 hour old: asserts kept. `--dry-run` over the first fixture
asserts the file still exists and the line says `would remove`.
`attempt-bogus.log` asserts it is skipped and named once on stderr. A
fixture running `gsp clean --attempts --ledgers` over one qualifying file
of each class asserts both are removed and only the ledger's rows are
archived.

### 6.5 A failure `gsp` caused is not a failure of the provider's

| ID | Requirement |
|---|---|
| **FR-011** | A new terminal class, `local`, checked last of all. |
| **FR-012** | `local` stops the ladder and spares the provider's record. |

**ENS-GSP-LADR-001-FR-011.** `classify_out` (bin/gsp:1942) gains a new
terminal classification, `local`, added to the return set its own header
comment states (bin/gsp:888-889), and two further optional positional
arguments after `<exit-status>`:

    classify_out <text> <exit-status> [<elapsed-seconds>] [<banner-seen>]

`<banner-seen>` is `1` when Goose's own `goose is ready` banner appeared
in this attempt's output and `0` when it did not. Both MUST be computed by
the caller from facts `classify_out` cannot see: the banner is printed at
the **start** of a run, so it MUST be tested against the **full** capture
(`grep -qa 'goose is ready' "$raw"`), never the `tail -c 8000` slice
(bin/gsp:3498) that would miss it on any long output; and the elapsed
value MUST be the same number the `$RUN_LEDGER` row records
(bin/gsp:3626-3629), which means computing it before `classify_out` is
called — today `_dur` is computed after it (bin/gsp:3493) — and reusing
the one value, so classification and telemetry can never disagree about
how long an attempt took.

When either argument is absent or empty, the `local` test is skipped
entirely and `classify_out` behaves exactly as it does today. That is how
`provider_ready`'s existing two-argument call (bin/gsp:2096) keeps its
present behaviour with no change: a ~50-token probe is not a ladder and
has nothing to stop.

The test runs **after** the quota, context, auth and transient `case` arms
(bin/gsp:2021-2056) and immediately **before** the `(( allow_ok )) && { echo
ok; return; }` shortcut (bin/gsp:2076). An attempt is `local` when all
three hold:

1. No arm above it has already classified the attempt — including the
   124/137 `timeout` backstop (bin/gsp:1962), which still decides first.
2. Its elapsed time is at or below `GSP_LOCAL_MAX_SECONDS` (default 5).
3. `<banner-seen>` is `0`: Goose never printed `goose is ready`.

A match is `echo local; return`. Checking last is what makes the class
safe: a provider refusal that arrives in under five seconds before the
banner — a rejected credential, a spent quota, a refused connection — has
already been classified by the arm that owns it, so an auth error before
the banner is still `auth`, a quota refusal before the banner is still
`quota`, and a network error before the banner is still `transient`. Only
a failure that said nothing any provider says, in under five seconds,
without Goose ever becoming ready, is `local`. A run that printed the
banner is never `local` however fast it then failed: it reached a
provider, which is the whole distinction.
*Acceptance:* a stub that exits 1 instantly printing nothing, called with
elapsed 0 and banner 0: asserts `local`. The same stub's text with an auth
phrase ("Unauthorized"), elapsed 0, banner 0: asserts `auth`, not `local`.
A quota phrase, elapsed 0, banner 0: asserts `quota`. A network phrase,
elapsed 0, banner 0: asserts `transient`. Ordinary assistant text, elapsed
0, banner **1**: asserts `ok` — the banner alone takes the attempt out of
the class. The same unmatched text with elapsed 6 and banner 0: asserts
`fail`, the present behaviour, and with `GSP_LOCAL_MAX_SECONDS=10`:
asserts `local`. Status 124 with elapsed 0 and banner 0: asserts
`timeout`. The two-argument form of every case above: asserts no call ever
returns `local`.

**ENS-GSP-LADR-001-FR-012.** `goose_run`'s per-rung `case "$cls" in ...
esac` (bin/gsp:3682-3852) gains one new arm, `local)`, beside the other
terminal arm it already has, `auth)` (bin/gsp:3791-3797). For a `local`
classification:

- The `fallback.log` and `$RUN_LEDGER` rows are written by the existing
  lines (bin/gsp:3613-3629) with no change at all: they already print
  `$cls`, so the row records `local`. One attempt, one row.
- An incident MUST be written whose result is `local` and whose detail is
  the attempt's **last 20 non-blank lines**, newline-collapsed, together
  with the path of FR-009's retained attempt log. `incident`'s existing
  400-character single-line truncation (bin/gsp:393) applies unchanged, so
  the recorded detail is that pointer plus as much of the 20 lines as
  fits; the untruncated 20 lines are in the FR-009 file, which is the
  artifact that preserves them. Nothing about `incident` changes. This
  replaces, for this class, the empty detail today's
  `grep -a -m1 -A2 'Ran into this error'` produces (bin/gsp:3665-3666) for
  an attempt that has no such block — which is every `local` failure.
- Provider circuit state MUST NOT be touched: no `record_quota` /
  `circuit record` (bin/gsp:1042-1045) and no `circuit_reset`
  (bin/gsp:1091-1093). A failure `gsp` caused neither parks a rung nor
  clears a rung's persisted consecutive-failure count. `providers.json`
  MUST be byte-identical across a `local` failure.
- The ladder MUST stop. No same-rung retry and no next rung:
  `goose_run` returns non-zero (1) from the arm, exactly as `auth)` does.
  The "every rung for '$recipe' failed" message (bin/gsp:3882) is
  therefore never reached for a `local` failure, because no ladder was
  walked. The arm's own `note()` names the local cause and the retained
  attempt-log path, so the operator has somewhere to look — the same
  courtesy `auth)` extends with "Re-authenticate that provider".

A `local` row is not an observation of a provider, so per-rung ok-rate
arithmetic over `fallback.log` MUST exclude `local` rows, exactly as it
already excludes the `skip-cooldown` rows a parked rung writes
(bin/gsp:3290-3292): neither is an attempt a provider answered. `gsp
fallbacks` itself needs no change — its by-result and by-rung summaries
count each class separately, so `local` appears as itself
(bin/gsp:2771-2775).
*Acceptance:* a fixture ladder of two rungs whose rung-0 stub exits 1
before the ready banner: asserts `goose_run` returns non-zero, that
`fallback.log` holds exactly **one** row for the call and its class is
`local`, that **no** row exists for rung 1 and rung 1's stub was never
invoked, that `providers.json` is byte-identical before and after, and
that `incidents.log` holds one row whose result is `local` and whose
detail names the `attempt-<recipe>-<run>-1.log` path (FR-015, §6.6). A
second fixture whose
rung-0 stub prints an auth error before the banner and exits 1: asserts
one `auth` row, not `local`, and the same single-rung stop — the class
boundary, asserted at the ladder and not only in `classify_out`. A third
fixture whose rung-0 stub prints a transient phrase before the banner and
exits 1: asserts rung 1 **is** tried and its `ok` row follows rung 0's
`transient` row, proving `local` did not swallow the provider case the
ladder exists for. A fourth fixture asserts a `local` failure writes no
`skip-cooldown`, no retry row, and leaves `GSP_RETRIES` unspent.

### 6.6 Issue #231: a same-rung retry limit, the extractor's own reason,
and a role-safe log name

| ID | Requirement |
|---|---|
| **FR-013** | A no-verdict `transient` retries once, not `GSP_RETRIES`. |
| **FR-014** | The extractor's stated reason lands in the incident row. |
| **FR-015** | The attempt log's name carries the recipe; FR-010 is unchanged. |

Ninety-two incidents in one month (issue #231), each about six minutes
and 360k tokens, share one shape: FR-004's `verdict` post-condition
(bin/gsp:3579-3592) finds no `## Verdict` heading and no extractable
envelope, overrides `cls` to `transient`, and the `transient)` arm
(bin/gsp:3807-3821) then retries the identical, unproductive question on
the identical rung up to `GSP_RETRIES` (default 2) times — three attempts
total — before the ladder finally swaps providers. A rung that cannot
produce a verdict on the first retry is not showing new evidence it might
produce one on the second; nothing about the prompt, the recipe or the
provider changed between attempts.

**ENS-GSP-LADR-001-FR-013.** Inside the `transient)` arm (bin/gsp:3808,
`if (( attempt <= tries )); then`), the attempt counter is compared
against `${GSP_NOVERDICT_RETRIES:-1}` instead of `tries`
(`${GSP_RETRIES:-2}`, bin/gsp:3226) when, and only when, a new
per-attempt flag, `post_verdict_demoted`, is `1`. The `verdict`-kind
post-condition check (bin/gsp:3579-3592) sets `post_verdict_demoted=1`
in the same branch, and at the same point, it already sets `post_detail`
(bin/gsp:3591) — carrying the fact that it was *this* check, not any
phrase in the text it wrote, that turned an `ok` classification into
`transient`. The flag MUST be reset to `0` at the top of every attempt,
immediately after `classify_out` returns — the same per-attempt point
`post_detail`'s own reset (bin/gsp:3578) already uses, not before
`classify_out` itself runs (bin/gsp:3557) — so a value left over from a
previous attempt, or from a
different rung's recipe, can never misapply the tighter bound to an
attempt the verdict check did not just demote. No other path to a
`transient` classification ever sets it, so it stays `0` for all of
them: a generic transient phrase `classify_out` itself matches directly
(FR-001's phrase sets, checked before the post-condition check ever
runs, since that check only runs on a `cls == ok` result, FR-004); and
the `push`-kind post-condition's own unmet check (bin/gsp:3635), which
this requirement does not touch. This also covers a `verdict`-role
recipe (`post_condition_for` returns `verdict`) whose attempt is
classified `transient` for a reason other than the post-condition — a
network error on a `pr-review` attempt, say: `classify_out` returns
`transient` directly, the post-condition check never runs because `cls`
was never `ok`, and `post_verdict_demoted` stays `0`, so that attempt
still reads `tries`, `GSP_RETRIES` unchanged. The recipe's role alone
therefore decides nothing; only the fact that *this* attempt was just
demoted by the verdict check does. The same `attempt` counter FR-002
already uses decides both bounds; this requirement changes only which
bound an attempt is compared against, and does so by reading a fact the
demotion already holds rather than re-deriving it from `post_detail`'s
own text — FR-014 remains free to reword that text, or its `$reasons`
suffix, without this requirement ever needing a matching edit, since
nothing here inspects the string. The retry message and the
circuit-record call already in that arm (bin/gsp:3809-3821) are
unchanged in every other respect except that the message's own attempt
count (`$((tries+1))`, bin/gsp:3812,3816) reads the same bound the
comparison just used — never a mix of the two — so a no-verdict message
never claims a 3-attempt budget it was not given. This narrows nothing about
ENS-GSP-CONT-001 FR-021/FR-022's own whole-ladder retry, one layer above
this one (§7): that requirement still reads `GOOSE_NOTRUN_RC` off
whatever this rung-local arm ultimately returns, and `GSP_NOTRUN_RETRIES`
remains its own, separately-sized bound.
*Acceptance:* a fixture ladder of two rungs with `GSP_RETRIES` at its
default 2: rung 0's stub exits 0 every attempt with ordinary text and no
`## Verdict` heading (the markdown path), rung 1's stub succeeds with one.
Asserts exactly 2 attempts against rung 0 — both classified `transient`
with `post_verdict_demoted=1`, the first retried and the second not —
before rung 1 is tried once and returns `ok`; never the 3 attempts a
generic transient cause still gets. This fixture is re-run once with
`VERDICT_LIB` unset (`post_detail` the fixed phrase) and once with it
pointed at a stub `reasons` command that prints arbitrary text (FR-014's
suffix): both runs assert the identical 2-attempt bound, proving the
gate does not depend on the wording `post_detail` carries. A second
fixture, same ladder and the same `verdict`-role recipe (`pr-review`),
whose rung-0 stub instead prints `Network error: Could not connect`
every attempt (status 0): `classify_out` returns `transient` directly,
so the post-condition check never runs. Asserts the unchanged 3-attempt
behaviour before falling to rung 1, and `post_verdict_demoted` unset
(`0`) on every attempt — proving a `verdict`-role recipe that is
transient for a reason other than the post-condition still gets the
full `GSP_RETRIES` budget. A third fixture: rung 0, same recipe, whose
stub prints a quota phrase every attempt (status 0) — classified
`quota` by FR-001, so neither the post-condition check nor the
`transient)` arm is ever reached: asserts the existing `quota`-arm
behaviour, unaffected by this requirement.

**ENS-GSP-LADR-001-FR-014.** When the `verdict`-kind post-condition
(bin/gsp:3579-3592) finds the post-condition unmet, and only when
`$VERDICT_LIB` is set and readable (the identical guard the existing
check already applies, bin/gsp:3588), `goose_run` runs
`python3 "$VERDICT_LIB" reasons "$raw"` — the `libexec/gsp-verdict`
diagnostic command §0.3 already credits in support of FR-011's incident
text, which exists for exactly this purpose ("so it can
explain what was wrong, not just that nothing valid was found") but is
never called from `goose_run` today — against the same `$raw` the
existing `extract` call already reads (bin/gsp:3589; the separate defect
in which capture the extractor should read is open in another pull
request and untouched here). Its stdout, one reason per line, is joined
with `"; "` and appended: `post_detail="post-condition unmet: no
verdict: $reasons"`. When `VERDICT_LIB` is unset or unreadable, or the
command's stdout is empty, `post_detail` stays exactly today's fixed
phrase, `post-condition unmet: no verdict` — a best-effort diagnostic
call introduces no new failure mode. This changes only the text
`incident model ... "$post_detail"` (bin/gsp:3709-3711) writes for this
one case; `incident()`'s shape and its 400-character truncation
(ENS-GSP-TELE-001 FR-015/FR-016) are unchanged, and `fallback.log` and
the run ledger, which never carried `post_detail`, are unaffected.
*Acceptance:* a fixture whose rung-0 stub exits 0 printing a JSON object
missing a field `envelope_problems` checks (no `## Verdict` heading),
with `VERDICT_LIB` pointed at the real `libexec/gsp-verdict`: asserts the
`incidents.log` row's detail field reads `post-condition unmet: no
verdict: ` followed by the exact text `gsp-verdict reasons` prints for
that fixture's own JSON, not the fixed phrase alone. A second fixture
with `VERDICT_LIB` unset: asserts the detail field is exactly the
unchanged fixed phrase.

**ENS-GSP-LADR-001-FR-015.** FR-009's retained attempt-log path
(bin/gsp:3700, `"$CACHE/attempt-$GSP_RUN_ID-$_att.log"`) gains one new
field, the recipe this attempt ran:
`"$CACHE/attempt-$recipe-$GSP_RUN_ID-$_att.log"` — `$recipe`, the exact
string `goose_run`'s own first argument already is, the same value
`post_condition_for`, `fallback.log`'s column 2 and `incident model
"$recipe ..."`'s subject already carry, inserted as a new field
immediately after the literal `attempt-` prefix and before the existing
`$GSP_RUN_ID` field. A later `goose_run` call for a different recipe
inside the same top-level invocation — same `$GSP_RUN_ID`, its own
`$_att` restarting at 1 (FR-009, unchanged) — therefore never names the
path a different recipe's call already wrote, closing the exact overwrite
the problem statement names: a later role's log overwriting an earlier
role's. FR-010's matching rule, `RE_ATTEMPT = r'^attempt-.*-(\d+)-\d+\.log$'`
(`libexec/gsp-clean`), needs no change: its greedy `.*` already matches
everything between the literal `attempt-` prefix and the rightmost two
numeric, dash-separated fields, so it continues to land group 1 on the
embedded pid and the final `\d+` on the attempt counter exactly as it
does today, whatever recipe name — none of which (§6.2 FR-003's full
list) is itself purely numeric — now sits ahead of them. FR-010's
stale-hours rule, its dead-pid rule and its one-note-per-removal
convention are otherwise unchanged.
*Acceptance:* a fixture that calls `goose_run` twice inside one top-level
invocation sharing one `$GSP_RUN_ID` — once for `spec-author`, once for
`pr-fix`, each stubbed to fail its first attempt: asserts two distinct
files, `attempt-spec-author-$GSP_RUN_ID-1.log` and
`attempt-pr-fix-$GSP_RUN_ID-1.log`, each holding only its own call's
output. A second fixture runs `gsp clean --attempts` over both, each
with a dead embedded pid and a stale mtime: asserts both are removed,
each named once on stderr, exactly as FR-010's own fixture already
asserts for the unamended name.

## 7. Non-goals

No change to which providers lead or follow any ladder (explicit non-goal
in the problem statement; `ladder_for`, `reviewer_pair`, `config.yaml` and
`custom_providers/dashscope.json` are untouched). No structured verdict
format (issue #28, explicit non-goal in the problem statement) — `verdict`
in FR-003/FR-004 means exactly what it means today, "a `## Verdict` heading
is present," nothing richer. No post-condition for `impl` — its completion
signal (an opened PR via `no_open_pr`) is a different shape from "a push
landed on a known ref" and is left for a future unit if ever needed. No
change to provider order or to wiring an otherwise-unused `*-dashscope`
recipe into a command; FR-003 only verifies the existing verdict artifact
when `review-dashscope` is selected through `GSP_REVIEW_RECIPE` (§2). No
change to the four existing caller-side "made no commit"/"no verdict" halt
messages themselves (§2, §6.2 FR-004) — they stay as written,
expected to fire far less often, not removed or restructured. No change to
`GSP_RETRIES`, `GSP_ON_LIMIT`, `GSP_WAIT_MAX`, `record_quota`,
`circuit_cooling` or any other part of the already-working quota/transient
handling machinery (ENS-GSP-HARD-001) — FR-001 only changes what
`classify_out` returns for one previously-misclassified input shape; it
does not touch what happens once that return value is correct. No change
to `gsp probe clear`, the `providers.json` circuit-breaker state it reads,
or the fixed nine-rung list `probe)` iterates (bin/gsp:8324-8329) — FR-007/
FR-008 change how those nine checks run, never which nine they are.

Added by this amendment. No change to `incident` itself (bin/gsp:390-398):
its tab-separated shape and its 400-character detail truncation stand, and
FR-012 works within them by pointing at FR-009's retained file rather than
widening the log line. **No change to `gsp incidents
summary`/`digest`'s worst-offender arithmetic
(ENS-GSP-HARD-001 FR-020), which excludes only `baseline` today** — so a
`local` incident will still be listed under its rung's
`<recipe> <provider>/<model>` subject there, attributing to a provider a
failure FR-012 deliberately refuses to attribute to it anywhere else.
That exclusion belongs to ENS-GSP-HARD-001 and is named here as an open
hand-off to it (§0.3), not fixed here; this document changes neither that
command nor the subject format, so nothing regresses, and the gap is
visible rather than silently closed in someone else's document. No change
to the `RETURN` trap that removes `$raw` (bin/gsp:3219) — FR-009 keeps a
capped copy, it does not keep the original alive. No retention of an `ok`
attempt's output: the problem is unexplained failure, and an `ok` capture
is the one output a caller already has. No retroactive reclassification of
historical `fallback.log`, `$RUN_LEDGER` or `incidents.log` rows: the
`fail` rows §2 counts stay `fail`, and FR-012's class applies from
rollout forward only. No change to `classify_out`'s existing phrase sets,
their order, or the `timeout` backstop above them — FR-011 adds one test
below all of them and nothing else. No change to the `goose is ready`
startup filter (bin/gsp:3461-3478): FR-011 reads the banner that filter
already looks for; it does not alter what is printed. No new provider
circuit behaviour of any kind — FR-012's whole contribution to the
circuit is to leave it alone. No change to `--locks`, `--states`,
`--ledgers`, bare `gsp clean`, or `gsp clean <pr>` (ENS-GSP-PROV-001
§4.3): FR-010 adds a fourth class beside them.

Added by issue #231 (§6.6). No change to ENS-GSP-CONT-001 FR-021/
FR-022's own whole-ladder retry, the separate, higher layer that retries
an exhausted ladder up to `GSP_NOTRUN_RETRIES` additional times once
every rung has failed: FR-013 narrows only the same-rung bound one layer
below it, and a ladder FR-013 exhausts faster still returns through
exactly the same `GOOSE_NOTRUN_RC` path that layer already reads. No
change to the `push`-kind post-condition's own retry count, its message,
or its ref-read logic (§6.2 FR-004) — FR-013 names it explicitly as a
cause this amendment does not touch. No change to `libexec/gsp-verdict`'s
`reasons` command itself (§0.3) — FR-014 only calls
it from a new site; its output and the capture it reads are unchanged.
No change to FR-010's `RE_ATTEMPT` regex or to `--locks`, `--states` and
`--ledgers` — FR-015 adds a field to the attempt log's own name that the
existing regex already tolerates, named explicitly there so no edit to
`libexec/gsp-clean` is implied.

## 8. Success metric

**Primary metric: no-verdict reviewer rounds caused by a provider-error-only
`ok` classification**, in a 7-day window — the exact symptom issue #57
names ("the reviewer produced no verdict" after `goose_run` reported `ok`),
counted the same way for both the single publicly-cited incident (PR #56)
and the two independently-confirmed live occurrences this specification's
own research found (§2).

**Baseline** (window 2026-09-23 00:00 to 2026-09-30 00:00 +02:00 — the same
window and source ENS-GSP-CONT-001's own baseline uses): verified live
2026-10-01 against `$GSP_CACHE/pr*-round*.failed.log` mtimes and content —
**2** such rounds (`pr140-round3.failed.log`,
2026-09-24T09:26:48+02:00; `pr142-round2.failed.log`, 2026-09-24T10:08:05+
02:00; both confirmed against the identical-timestamp `ok` row each left in
`$GSP_CACHE/fallback.log`). A third window file, `pr138-round4.failed.log`,
is excluded: its content is a recipe-YAML parse error with no provider-error
phrasing, a different bug this unit does not address.

**Target:** 0 in a comparable 7-day window after rollout — this exact
failure shape should not recur at all once FR-001 stops it from ever
reaching `ok`, and FR-004 gives any artifact-producing role that somehow
still reaches `ok` empty a second, independent chance to fall back instead
of dying.

**Re-measure command** (reads only `$GSP_CACHE`, no network, no model call;
argument is the window's local-date start, default shown reproduces the
baseline above exactly):

    python3 -c "
    import glob, os, sys, datetime
    tz = datetime.timezone(datetime.timedelta(hours=2))
    y, m, d = (int(x) for x in (sys.argv[1] if len(sys.argv) > 1
                                 else '2026-09-23').split('-'))
    start = datetime.datetime(y, m, d, 0, 0, tzinfo=tz).timestamp()
    end = start + 7 * 24 * 3600
    cache = os.path.expanduser('~/.cache/gsp')
    phrases = ('rate limit', 'usage limit', 'quota', 'network error',
               'could not connect', 'please retry', 'please resend')
    n = 0; hits = []
    for f in sorted(glob.glob(os.path.join(cache, 'pr*-round*.failed.log'))):
        mt = os.path.getmtime(f)
        if not (start <= mt < end):
            continue
        text = open(f, errors='replace').read().lower()
        if any(p in text for p in phrases):
            n += 1; hits.append(os.path.basename(f))
    print(f'{n} no-verdict round(s) with provider-error phrasing in window')
    for h in hits:
        print(' ', h)
    " 2026-09-23

Run with no argument (or `2026-09-23`) against the live cache on this host,
this reproduces exactly 2 (`pr140-round3.failed.log`,
`pr142-round2.failed.log`), confirming the source and window before relying
on it for the post-rollout target comparison.

**Secondary metric A (FR-009): non-`ok` attempts with no retrievable error
text.** Of the `model` incidents recorded in a window, the share whose
detail field is empty *and* for which no `attempt-*.log` file exists —
i.e. the failures that still cannot be explained after the fact.
**Baseline** (window 2026-10-05 00:00 to 2026-10-19 00:00 +02:00, the
14-day window the 2026-10-18 retrospective itself used): verified live
2026-10-19 against `$GSP_CACHE/incidents.log` — **67 of 152** (44.1%), and
**19 of 19** of the `fail`-result rows, with no `attempt-*.log` files in
existence at all. **Target:** 0% — FR-009 writes a file for every non-`ok`
attempt, so an unexplained failure becomes a missing file rather than a
missing sentence. Re-measure (local, free, reads only `$GSP_CACHE`):

    awk -F'\t' -v s=2026-10-05 -v e=2026-10-19 '
      $3=="model" && $1>=s && $1<e { t++
        if ($6 ~ /^[[:space:]]*$/) n++ }
      END { printf "%d/%d model incidents with an empty detail\n", n, t }
    ' ~/.cache/gsp/incidents.log
    ls ~/.cache/gsp/attempt-*.log 2>/dev/null | wc -l

Run on this host 2026-10-19 this prints `67/152 model incidents with an
empty detail` and `0`, reproducing the baseline exactly.

**Secondary metric B (FR-011/FR-012): ladder walks spent on a local
failure.** The number of ladder walks in a window in which every attempt
for a recipe failed, and every one of them in a second or less — a ladder
spent on a failure no provider caused, and the source of the per-rung
ok-rate pollution §2 measures. Grouping is by `$CACHE/run-<id>.ledger`
file and recipe, because the per-run ledger is the only artifact that
records which attempts belonged to one `gsp` invocation (`fallback.log`
has no run id, and a walk can straddle a second boundary, so grouping its
rows by timestamp splits one walk into two).
**Baseline** (same 14-day window): verified live 2026-10-19 against
`$GSP_CACHE/run-*.ledger` — **6** walks over **16** rows (of the 19 `fail`
rows `fallback.log` holds for the window), moving four rungs' ok-rates by
1.6 to 4.1 points (§2). **Target:** 0 walks, and at most one `local` row
per such failure — FR-012 stops the ladder at its first rung, so those 16
rows become 6 and none of the 6 is attributed to a provider. Re-measure:

    python3 -c "
    import glob, os, collections
    start, end = '2026-10-05', '2026-10-19'
    cache = os.path.expanduser('~/.cache/gsp')
    walks = rows = 0
    for f in sorted(glob.glob(os.path.join(cache, 'run-*.ledger'))):
        g = collections.defaultdict(list)
        for line in open(f, errors='replace'):
            c = line.rstrip('\n').split('\t')
            if len(c) < 6 or not (start <= c[0] < end):
                continue
            g[c[1]].append((c[3], c[5]))
        for recipe, attempts in g.items():
            if all(cls == 'fail' and d.isdigit() and int(d) <= 1
                   for cls, d in attempts):
                walks += 1; rows += len(attempts)
    print(f'{walks} instant-failure ladder walk(s), {rows} row(s)')
    "

Run on this host 2026-10-19 this prints `6 instant-failure ladder walk(s),
16 row(s)`, reproducing the baseline exactly. It reads the live per-run
ledgers, so it must be run before `gsp clean --ledgers`
(ENS-GSP-PROV-001 FR-012) retires the window's files; after a sweep the
same rows are in `$GSP_CACHE/retro/ledger.tsv` under that requirement's
own archive layout, which prefixes two columns.

Both baselines are stated against the retrospective's own 14-day window
rather than the primary metric's 7-day one, because that is the window the
2026-10-18 retrospective measured and the only one in which the counts
above are reproducible. The primary metric's window and target are
unchanged.

## 9. Acceptance

This specification is satisfied when:

1. Every requirement in §6 has a corresponding case in `tests/ladder`
   (sourced by `tests/run`, following `tests/continuity`'s placement
   convention) exercising the acceptance criterion stated above, using
   stubbed `goose run` output and stubbed branch refs — no network call, no
   live model call, no dependency on the real `$GSP_CACHE`.
2. `bash tests/run` exits 0.
3. Every recipe under `recipes/` still parses as YAML.
4. No line added or modified by the implementing change exceeds 80
   columns.
5. No file's execute mode changes relative to `main` except where a
   requirement explicitly adds a new executable script.
6. No secret, key or token is committed; `.gitignore` is unchanged or only
   extended, never narrowed.
7. `fallback.log` never records `ok` for the exact text fixtures in FR-001's
   and FR-004's acceptance tests; it records `quota`/`transient` instead,
   immediately followed by the next rung's own row.
8. `gsp probe` against FR-008's fixture (one hung rung among nine) returns
   at or just after `GSP_PROBE_CAP`, not after the hung rung's own sleep
   duration, with the fixture setting the cap below the per-probe timeout —
   proving the overall cap, not just the per-rung one, binds.
9. For every fixture in FR-009's acceptance, exactly one
   `attempt-<recipe>-<run>-<k>.log` exists per non-`ok` attempt
   (FR-015, §6.6) and none for an
   `ok` attempt; each is at most `GSP_ATTEMPT_LOG_BYTES` and mode 600;
   and `$raw` is still gone once `goose_run` has returned.
10. A `local` classification produces exactly one `fallback.log` row for
   the whole call, `providers.json` byte-identical before and after, and
   a non-zero `goose_run` return — asserted against FR-012's two-rung
   fixture, with rung 1's stub never invoked.
11. An auth, quota or transient phrase in an attempt that failed before
   the ready banner still classifies as `auth`, `quota` or `transient`
   respectively, never `local` (FR-011, FR-012 acceptance).
12. `gsp clean --attempts` removes only a stale attempt log with a dead
   pid, leaves `retro/ledger.tsv` untouched, and leaves `--locks`,
   `--states` and `--ledgers` behaving exactly as ENS-GSP-PROV-001 §4.3
   specifies (its own `tests/provenance` cases still pass unchanged).
13. This specification PR is not self-merged (ENS-WORKFLOW-001 §5).
14. A `verdict`-kind post-condition failure retries at most once on the
   same rung (FR-013's two-attempt fixture), while a generic transient
   cause and the `push`-kind post-condition failure still retry up to
   `GSP_RETRIES` (FR-013's second fixture).
15. The `incidents.log` detail field for a no-verdict post-condition
   failure carries `gsp-verdict reasons`' own stated reason when
   `VERDICT_LIB` is readable, and the unchanged fixed phrase when it is
   not (FR-014 acceptance).
16. An attempt log's name carries the recipe that produced it, two
   different recipes sharing one `$GSP_RUN_ID` never collide, and
   `gsp clean --attempts` still sweeps the amended name on FR-010's
   unchanged rule (FR-015 acceptance).
