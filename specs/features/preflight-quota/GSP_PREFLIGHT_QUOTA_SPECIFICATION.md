# GSP Pre-Flight Quota Check — Ask the Platform Before Every Iteration

**Specification ID:** ENS-GSP-QUOTA-001
**Status:** `Proposed` — ENS-GSP-QUOTA-001-ADOPT is `proposed` in
`decisions/`, so nothing here may be built until the owner accepts it.
OD-GSP-QUOTA-001-001 is `accepted` (the owner's soft/hard model of
2026-10-21) and, per P-01, binds §4 ahead of this document.
OD-GSP-QUOTA-001-002 to -004 are `proposed`, each at the default §4
already makes binding (fail-open on unknown, the two undocumented
endpoints, the no-reset fallback); each is the owner's to change, and no
requirement below waits on one.
**Version:** 1.0.2
**Date:** 2026-10-21
**Owners:** the repository owner (adoption, and the four decisions); no
other approver.
**Related specifications:** ENS-GSP-HARD-001 (FR-001..FR-004 the
circuit, FR-005 the per-role wall clock), ENS-GSP-LADR-001 (FR-001
`classify_out`, FR-006..FR-008 `provider_ready` and `gsp probe`),
ENS-GSP-GATES-001 (§4.6, the env-documentation rule this follows),
ENS-GSP-CORPUS-001 (this corpus's layout), and the constitution's H-01,
H-02 and H-04.

## 0. Scope notes and open questions

### 0.1 What this unit changes, and what it must not

Today `gsp` learns that a subscription is spent by spending it: a rung
runs, the upstream refuses, `classify_out` reads the refusal as `quota`
and `record_quota` parks the rung (`bin/gsp:1647-1652`). Everything
before that point — the clone sync, the worktree, the gates, the context
the recipe assembles — has already been paid for. This unit adds one
question, asked before the spend: *does this platform still have quota
for this rung?*

What it must not change: the ladder's shape, the rung order, the
balanced reviewer pair, `classify_out`'s classes, the circuit's JSON
schema, and what any role is asked to do.

The question has two negative answers, and they are not the same answer
(OD-GSP-QUOTA-001-001, `accepted` 2026-10-21). A `hard` verdict — the
platform says it will refuse this rung now — takes the path a refusal
already takes: the same circuit record, the same `GSP_ON_LIMIT` arm, the
same `fallback.log` row shape, so a run that would have swapped
providers after a refusal swaps before one, and nothing downstream can
tell the difference except that no tokens were spent. A `soft` verdict —
a window at or above the cap, while the platform still says yes — stops
nothing: it moves this rung behind the rungs that still have quota, and
when none of them has any, the soft rung runs. Only a hard verdict ever
stops a start.

A reviewer who finds a new `classify_out` class, a new ladder order or a
changed recipe has found a defect in the implementing change, not a
design choice.

### 0.2 Normative language

MUST, MUST NOT, SHOULD and MAY carry their ENS-SDS-001 meanings. Every
MUST in this document is numbered `FR-nnn` in §4; a sentence in §0 to §3
describes or motivates, and binds nothing on its own.

### 0.3 Scope of authority, and this corpus's register

This document owns one new file, `libexec/gsp-quota`, and in `bin/gsp`
exactly: the pre-flight call inside `goose_run`'s attempt loop
(`bin/gsp:1458`), the lane gate the arms in FR-010's table call,
`wait_for_provider` (`bin/gsp:1151`) and therefore the behaviour of the
`wait` arm that calls it (`bin/gsp:3809`), a new `quota` dispatch arm,
and the `gsp --help` env block. It owns one new suite, `tests/quota`.

It owns no recipe, no ladder order, no verdict arithmetic, and not
`classify_out` (ENS-GSP-LADR-001 FR-001/FR-011) nor the circuit's own
parsing and escalation (ENS-GSP-HARD-001 FR-001/FR-002,
`libexec/gsp-circuit`), both of which it calls and neither of which it
changes.

Per the constitution's P-01, an accepted decision record outranks this
document. Registration follows ENS-GSP-CORPUS-001 FR-004 and FR-006, not
a prose register: this unit's five records live in
`specs/features/preflight-quota/decisions/`, and the generated rows in
`specs/state/decisions.md` are where their state is read from.

H-06 (boundary) holds: nothing here redefines ENS-WORKFLOW-001. A
storefront review round still runs the same recipe on the same ladder;
what changes is that a rung with no quota left is skipped before it is
asked rather than after it refuses.

### 0.4 Adoption gate, and the four decisions the owner must settle

**Not accepted.** ENS-GSP-QUOTA-001-ADOPT is `proposed`: this unit may
be drafted and reviewed, and may not be built, until the owner accepts
it. OD-GSP-QUOTA-001-001 is `accepted`, and §4 is written to it. The
three records under it are `proposed` at the defaults §4 makes binding;
each record states the proposal, its cost and how to reverse it. None of
them blocks drafting, and none has to be settled before the implementing
PR opens — each is a value or a fallback this document already fixes, so
acceptance confirms or edits a default rather than unblocking a
requirement.

- **ENS-GSP-QUOTA-001-ADOPT** — that this unit may be built, once this
  specification PR merges.
- **OD-GSP-QUOTA-001-001** (`accepted` 2026-10-21) — the soft/hard
  model. `GSP_QUOTA_MAX_PCT` (95) is a SOFT threshold: a rung at or
  above it is tried after the rungs that still have quota, and runs
  anyway when none of them does. Only a hard limit the platform states —
  `limit_reached`, `allowed` false, or a window at 100 % — stops a
  start. This supersedes the problem statement's "exhausted = ≥ 95 % →
  do not start" and, per P-01, outranks this document.
- **OD-GSP-QUOTA-001-002** — an `unknown` verdict is fail-OPEN: the run
  proceeds exactly as today, with the circuit and the probe as the
  safety net.
- **OD-GSP-QUOTA-001-003** — that two undocumented endpoints
  (`api.anthropic.com/api/oauth/usage`,
  `chatgpt.com/backend-api/wham/usage`) may be depended on at all.
- **OD-GSP-QUOTA-001-004** — a hard verdict that carries no reset time
  falls back to the circuit's existing cooldown ladder, which escalates;
  only a stated reset is written as `source: reset`.

**What only the owner can supply:** nothing this unit needs to be built.
The soft threshold's value (95), the 60 s cache TTL, the 10 s HTTP
timeout, the fail-open rule and the two endpoints are settled defaults,
not open questions: the last four are the problem statement's own values
(2026-10-21), and the first is OD-GSP-QUOTA-001-001's.
OD-GSP-HARD-001-001 is `accepted` and governs `goose_run`'s per-role
timeouts; it does not govern `GSP_QUOTA_TIMEOUT`, which bounds one HTTP
call rather than a model call.

### 0.5 Six corrections to the problem statement

Recorded here because a false premise that reaches §4 becomes invisible.
Each is re-stated with its evidence in §2; none changes what §4 requires.

1. **A pre-flight check already exists — it just asks the wrong
   source.** `goose_run` checks `circuit_cooling` before every rung
   (`bin/gsp:1428`) and logs `skip-cooldown` without spending anything;
   100 such rows were written in the week to 2026-10-21. What is missing
   is not a pre-flight hook but a pre-flight *fact*: the circuit can
   only replay a refusal gsp has already paid for. This unit adds the
   platform as a second source, ahead of the first call rather than
   after it.
2. **`provider_ready` has three callers, not one.** Besides
   `wait_for_provider` (`bin/gsp:1158`) it is called by `gsp probe`
   (`bin/gsp:3753`) and `gsp wait` (`bin/gsp:3809`). FR-013 changes
   `wait_for_provider`, so BOTH of its callers — `goose_run`'s park and
   the `wait` arm — poll the quota check instead of the probe, which is
   why §3 puts `gsp wait` in scope rather than out of it. What stays a
   probe is the liveness question: `gsp probe` keeps its ~50-token
   answer, and so does the `wait` arm's own pre-park check
   (`bin/gsp:3808`), because "is this rung answering at all" and "has
   this platform quota left" are different questions and the operator
   commands that exist to answer the first must keep answering it.
3. **Terra was not already exhausted when Sol refused.** Sol's three
   `quota` rows are stamped 2026-10-19T01:18:22..31; Terra's first is
   01:35:14, seventeen minutes later, and its `skip-cooldown` rows start
   01:44:31. The account-wide reading still holds — both rungs are the
   same ChatGPT account and Terra refused on its first use after Sol —
   but the log does not show Terra spent first, and FR-003 does not
   depend on it.
4. **The recorded park is Codex on 10-19, not Sonnet on 10-20.** The one
   run on this machine that printed `still limited` is
   `$GSP_CACHE/specloop-pr95.log:527-556`: a `spec-review` parked on
   `chatgpt_codex`, 27 polls, 135 minutes of a 270-minute budget, each
   poll one ~50-token probe. `claude-acp/claude-sonnet-5[1m]` did record
   a `quota` row on 2026-10-20T11:46:09, but with no park beside it:
   `GSP_WAIT_MAX` is 0 for one-shot commands, so the ladder swapped
   instead of waiting. The mechanism and its cost are confirmed; the
   date, the provider and the duration in the problem statement are not.
5. **`GSP_ON_LIMIT` takes `swap`, `wait` or `fail`.** The problem
   statement's "wait / skip / next rung" names two values and one
   behaviour: `swap` (the default) is what steps to the next rung, and
   `fail` is the third value (`bin/gsp:1358`). FR-012 is written against
   the three real values.
6. **`gsp-circuit record` has no `--until` flag.** It takes `--text` and
   parses a reset out of it (`libexec/gsp-circuit:243-267`), so "writing
   a reset record it already supports" is true only through that parser:
   FR-011 passes the platform's reset as an ISO8601 string in `--text`,
   which `_ISO` matches, and the record is written with
   `source: "reset"`. No flag and no schema is added. The parser also
   refuses a reset in the past or more than 366 days out, and a `hard`
   verdict with no reset at all leaves nothing for it to parse — which
   is why FR-011 needs OD-GSP-QUOTA-001-004's fallback.

## 1. Purpose

Between 2026-10-14 and 2026-10-21 the two subscription platforms
refused 68 model calls across the two caches on this machine. Each
refusal is a full lane's setup already spent: a review clone synced, a
worktree made, a recipe's context assembled, a frontier request sent.
Three of those refusals landed mid-`impl` (2026-10-20T02:50:51 and
04:08:02, `chatgpt_codex/gpt-5.6-sol`; 2026-10-19T11:32:14,
`claude-acp/claude-opus-5[1m]`), where a run that stops part-way leaves
its edits uncommitted in the worktree — the same shape of damage
`bin/gsp:1687` already documents for Goose's action limit.

Both platforms will say, for free and in advance, how much of each
window is gone. Nothing in `gsp` asks. This unit asks once per rung per
minute, before the spend, and turns a mid-run refusal into either a
skipped rung or a rung the ladder tries second — both things the ladder
already knows how to handle.

## 2. Evidence

Measured 2026-10-21 against `origin/main` at `51ec6bc`, this machine's
two caches (`~/.cache/gsp`, `~/.cache/gsp-goose-config`) and the
credential files named below. No endpoint was called to write this
document (§0.5 item 4, §5).

| Item | Measured |
|---|---|
| `quota` rows, 2026-10-14..21, both caches | 68 (53 + 15) |
| Of those, rungs that have an adapter in FR-005/FR-006 | 68 of 68 |
| `skip-cooldown` rows in the same window (free) | 100 |
| All ladder rows in the same window | 690 |
| Sol's run of 2026-10-18T23:50..10-19T01:10 | 9 `ok`, then 3 `quota` |
| Terra's first refusal after it | 01:35:14 (+17 min) |
| The one recorded park | 27 polls, 135 min (`specloop-pr95.log`) |
| Cost of one poll | ~50 tokens (`recipes/probe.yaml:4`) |
| `provider_ready` callers | 3 (`bin/gsp:1158`, `:3753`, `:3809`) |
| Pre-rung checks today | 1, the circuit (`bin/gsp:1428`) |
| Providers configured | 4 (`config.yaml:47-62`) |
| Of those, with a quota adapter here | 2 |
| `GSP_QUOTA*` names already in use | 0 |
| `gsp index check` | ok, 0 warnings |

**The two credential files exist, with the keys the adapters need**
(verified 2026-10-21 by key presence only; no value was read, printed or
sent anywhere): `~/.claude/.credentials.json` carries
`claudeAiOauth.accessToken` and `claudeAiOauth.expiresAt`;
`~/.codex/auth.json` carries `tokens.access_token` and
`tokens.account_id`, and also an `OPENAI_API_KEY` field and an
`auth_mode` field — so an installation authenticated by API key rather
than by a ChatGPT subscription can present a file with no usable
subscription token in it, which FR-006 answers with `unknown` and no
HTTP call.

**What the two response shapes are claimed to be** (problem statement,
2026-10-21; HTTP 200 both, unverified here — §0.5, §5): Anthropic
returns `five_hour` and `seven_day` objects of
`{utilization, resets_at}` plus `seven_day_*` per-model objects that may
be null; ChatGPT returns `rate_limit` with `allowed`, `limit_reached`
and `primary_window`/`secondary_window` objects of
`{used_percent, limit_window_seconds, reset_after_seconds, reset_at}`.
Both are undocumented. FR-004 and FR-015 are written so that a shape
that moves degrades to `unknown` rather than to a wrong verdict.

**What the circuit already supports.** `cmd_record` writes
`source: "reset"` whenever `parse_reset` finds a future time in the text
it is handed, and `"cooldown"` otherwise, escalating 15 m / 1 h / 4 h on
consecutive refusals (`libexec/gsp-circuit:243-267`, `:46`). A `reset`
record never escalates. `cmd_check` prints
`<until>\t<source>\t<seconds-left>` and exits 0 only while the rung is
parked (`libexec/gsp-circuit:281-294`). Nothing in this unit needs more
than that.

## 3. Scope

In scope: a new `libexec/gsp-quota`; in `bin/gsp` the pre-flight call in
`goose_run`'s attempt loop, the lane gate and its call sites (FR-010's
table), `wait_for_provider` and therefore `gsp wait`, which parks
through it (FR-013), a new `quota` dispatch arm and its usage line, and
the `gsp --help` env block; one new `tests/quota` suite sourced by
`tests/run`, and the one line in `tests/run` that keeps every other
suite from making an HTTP call (FR-018).

`gsp wait` is in scope for its park only: FR-013 states what that park
must do, and no line of the arm itself changes — in particular its
pre-park `provider_ready` call stays the probe it is today (§0.5 item
2).

Out of scope: `classify_out`, `libexec/gsp-circuit`, every recipe,
`config.yaml`, the ladder tables (`ladder_for`, `reviewer_pair`,
`balanced_rungs`), `gsp probe`, and the root `README.md`
(ENS-GSP-CORPUS-001 §0.3 holds it for a later unit; §5 names the gap).

## 4. Requirements

### 4.1 One helper, one question, four answers

| ID | Requirement |
|---|---|
| **FR-001** | `libexec/gsp-quota check` answers rc 0 / 2 / 3 / 4. |
| **FR-002** | One line of output per verdict, in a fixed format. |
| **FR-003** | Hard is the platform's word; soft is a window ≥ the cap. |
| **FR-004** | Every HTTP call is bounded, and there is one per check. |

**FR-001.** A new `libexec/gsp-quota`, run as `python3 -I` with the
standard library only and no new dependency (H-02), implements
`check --provider <P> --model <M>` and exits:

| rc | Verdict | Meaning |
|---|---|---|
| 0 | `ok` | the platform has quota for this rung |
| 2 | `soft` | a window is at the cap; the platform still says yes |
| 3 | `hard` | the platform says it will refuse this rung now |
| 4 | `unknown` | the question could not be answered |

Only rc 3 stops a start. rc 2 reorders the ladder and runs the rung
anyway when nothing better is free (FR-009, FR-012), and rc 4 changes
nothing at all (FR-015). The four codes are the helper's whole contract;
`gsp quota` reuses three of them as its own exit codes (FR-021).

`unknown` covers, each with its own printed reason: no adapter for the
provider, the credential file missing or unreadable, a credential whose
stated expiry has passed, a non-200 HTTP status, a connection error or
timeout, and a body that is not JSON or does not carry the fields the
adapter reads. `--now <epoch>` and `--file <path>` are accepted as they
are by `libexec/gsp-circuit`, so a test drives the clock and the cache
as inputs rather than as ambient facts.
*Acceptance:* `tests/quota` asserts each of the four rcs against a stub
for both adapters, and asserts rc 4 for an unknown provider with no HTTP
call made at all (the stub records every request it receives).

**FR-002.** `check` prints exactly one line on stdout, tab-separated,
and nothing else:

```text
<verdict>\t<provider>/<model>\t<windows>\t<reset|->
```

`<verdict>` is one of the four words in FR-001's table.
`<windows>` is a comma-separated `<name>=<n>%` list in the order the
adapter read them (`five_hour=12%,seven_day=63%`), or `-` when none was
read; `<reset>` is an ISO8601 UTC instant or `-`, and on `soft` and
`hard` it is the earliest reset among the windows that produced the
verdict (FR-005/FR-006). On `unknown` the third
field is `-` and the fourth is the reason, lower-case and hyphenated
(`no-adapter`, `no-credentials`, `credentials-expired`, `http-401`,
`http-500`, `timeout`, `unparsable`). Diagnostics go to stderr. No
field, on any path, may contain a credential (FR-019).
*Acceptance:* `tests/quota` asserts all four shapes literally, and that
stdout is one line in every case.

**FR-003.** `check` reads the platform's own answer and every window its
adapter reads, and reports the worst of them:

1. **`hard`** — the platform says it will refuse: ChatGPT's
   `rate_limit.limit_reached` is true, or `rate_limit.allowed` is false,
   or any window the adapter read reports 100 % or more used.
2. **`soft`** — no hard condition holds, and any window the adapter read
   reports a used percentage at or above `GSP_QUOTA_MAX_PCT` (default
   95, OD-GSP-QUOTA-001-001).
3. **`ok`** — neither holds.

A percentage that is absent, null or not a number is not a window and is
ignored — never read as 0, never as 100.

The cap is soft because of what a hard cap would cost. A window at 97 %
will serve the first turns of a review and refuse the rest, which is the
expensive failure this unit exists to avoid — so a rung in that state
goes behind any rung that still has quota. But a rung that is skipped
when every alternative is spent is a round that does not happen at all,
which is worse than a round that may end early: so when there is no
alternative, the soft rung runs (OD-GSP-QUOTA-001-001, `accepted`
2026-10-21). §4.3 to §4.5 are where that difference is spent.
*Acceptance:* `tests/quota` drives, per adapter, a body under the
threshold (rc 0), a body at exactly the threshold (rc 2), a body above
it but under 100 % (rc 2), a body with a window at 100 % (rc 3), a
`limit_reached` body with every percentage low (rc 3), and a body whose
percentages are null (rc 0 when no window and no platform word says
otherwise, and the window absent from FR-002's list).

**FR-004.** Each HTTP call is bounded by `GSP_QUOTA_TIMEOUT` seconds
(default 10) and a check makes at most one call: one provider, one
endpoint, no retry, no redirect followed to another host (FR-019). What
that costs one rung check: nothing at all on a cache hit (FR-017); at
most `GSP_QUOTA_TIMEOUT` seconds on a miss that takes FR-017's
single-flight lock; and, when that lock is held past its own bound, at
most `2 x GSP_QUOTA_TIMEOUT + 2` seconds — the lock wait
(`GSP_QUOTA_TIMEOUT + 2`) plus the one call the wait then fails open
into. The last of those, 22 s at the defaults, is the whole delay this
unit adds to one rung attempt, and it is the figure every other
statement of the bound in this document uses.
*Acceptance:* `tests/quota` points an adapter at a loopback stub that
sleeps past the timeout with `GSP_QUOTA_TIMEOUT=1` and asserts rc 4
`timeout` inside 3 s; a second case asserts the stub logged exactly one
request for one check; a third holds the lock past its bound with
`GSP_QUOTA_TIMEOUT=1` and asserts the check answers inside
`2 x GSP_QUOTA_TIMEOUT + 2` seconds.

### 4.2 Two adapters, and everything else is unknown

| ID | Requirement |
|---|---|
| **FR-005** | The `claude-acp` adapter and the fields it reads. |
| **FR-006** | The `chatgpt_codex` adapter and the fields it reads. |
| **FR-007** | A provider with no adapter is `unknown`, and costs nothing. |
| **FR-008** | The test seam is loopback-only, and switches credentials. |

**FR-005.** The `claude-acp` adapter reads
`claudeAiOauth.accessToken` from `~/.claude/.credentials.json` at call
time and issues `GET https://api.anthropic.com/api/oauth/usage` with
`Authorization: Bearer <token>` and `anthropic-beta: oauth-2025-04-20`.
It evaluates, as windows: `five_hour.utilization` and
`seven_day.utilization` (percentages), plus at most one per-model
window — the non-null `seven_day_<tag>` whose `<tag>` occurs in the
rung's model id once the id is lower-cased and stripped of everything
but letters and digits (`claude-opus-5[1m]` → `claudeopus51m`, so
`seven_day_opus` binds and `seven_day_sonnet` does not). A null or
absent per-model window is ignored (FR-003). When
`claudeAiOauth.expiresAt` is present and already past, the verdict is
`unknown` / `credentials-expired` and no call is made.

**FR-006.** The `chatgpt_codex` adapter reads `tokens.access_token` and
`tokens.account_id` from `~/.codex/auth.json` at call time and issues
`GET https://chatgpt.com/backend-api/wham/usage` with
`Authorization: Bearer <token>` and
`ChatGPT-Account-Id: <account-id>`. It reads `rate_limit.allowed` and
`rate_limit.limit_reached` (FR-003's hard rule) and, as windows,
`rate_limit.primary_window.used_percent` and
`rate_limit.secondary_window.used_percent`. The reset is
`reset_at` (epoch seconds) when present, else now plus
`reset_after_seconds`, taken from the earliest window that produced the
verdict. With either credential field absent — the API-key-only
`auth.json` shape §2 names — the verdict is `unknown` /
`no-credentials` and no call is made.

Both adapters, on `soft` and on a `hard` caused by a window rather than
by the platform's word, report the earliest reset among the windows that
produced the verdict, so the rung is re-tried as soon as the binding
window reopens rather than at the latest one.
*Acceptance (FR-005/FR-006):* `tests/quota` serves, per adapter, a
recorded-shape body from a loopback stub and asserts the verdict, the
window list, the chosen reset, the request path and every request
header; a case per adapter asserts the per-model and the
missing-credential rules above.

**FR-007.** A provider with no adapter — `dashscope`, `ollama`, and any
provider added later — answers `unknown` / `no-adapter` with no file
read and no HTTP call, and every path in §4.3 to §4.5 then behaves
exactly as it does today (FR-015). Adding a provider to `gsp` therefore
needs no change here, and a local `ollama` rung costs nothing.
*Acceptance:* `tests/quota` asserts rc 4 `no-adapter` for `dashscope`,
`ollama` and a made-up provider name, with the stub recording zero
requests; a `goose_run` case on an `ollama` rung makes the same calls it
makes on `main`.

**FR-008.** The one test seam is a per-adapter base-URL override,
`GSP_QUOTA_BASE_CLAUDE` and `GSP_QUOTA_BASE_CODEX`. It is honoured only
when the URL's host is a loopback literal (`127.0.0.1`, `[::1]`) or
`localhost`; any other host is refused outright, and the real endpoint
is used. While an override is in force the adapter reads its credential
from `GSP_QUOTA_CRED_CLAUDE` / `GSP_QUOTA_CRED_CODEX` and MUST NOT open
the real credential file. That is what makes the seam safe: a redirected
adapter can only ever send a fixture token to a loopback port.
*Acceptance:* `tests/quota` asserts that a non-loopback override is
refused (and that the real host is what the adapter would have used),
and that with an override in force the real credential paths are never
opened — asserted by pointing `HOME` at a temp dir whose
`.claude/.credentials.json` holds a sentinel the stub would reject.

### 4.3 Every iteration asks first

| ID | Requirement |
|---|---|
| **FR-009** | `goose_run` checks before every attempt on a rung. |
| **FR-010** | A lane checks before it builds a clone or a worktree. |

**FR-009.** Inside `goose_run`'s attempt loop (`bin/gsp:1458`), before
the `goose run` invocation and after the circuit's own skip
(`bin/gsp:1428`), `gsp` calls the check for the rung that attempt would
use (`${prov:-$r0_p}` / `${mdl:-$r0_m}`), and acts on the verdict:

| Verdict | What this attempt does |
|---|---|
| `ok` | runs, exactly as today |
| `soft` | is deferred; the ladder steps to the next rung |
| `hard` | writes FR-011's record, then takes FR-012's path |
| `unknown` | runs, exactly as today (FR-015) |

A deferred rung is remembered, not dropped. When the ladder reaches its
end with no attempt having succeeded and at least one rung deferred,
`goose_run` makes a second pass over the deferred rungs in their
original ladder order and tries each in turn, without asking the check
again: the soft rung still runs (OD-GSP-QUOTA-001-001). The pass is
conditioned on the absence of a success rather than on the absence of an
attempt, so a ladder whose alternative rung ran and then failed for some
reason of its own still tries every rung it would have tried on `main` —
this unit may reorder the ladder, never shorten it. A rung deferred and
then run is therefore not a skip: FR-012 logs the deferral, and the run
that follows is logged exactly as it is today.

Because the hook is in `goose_run`, it covers every agent iteration
without a second call site: `pr-review`, `spec-review`, `spec-verify`,
`impl`, `pr-fix`, `spec-author`, `spec-write`, `spec-draft`, the two
amendment recipes, and every local recipe (free, by FR-007). The circuit
stays first so a parked rung still costs no HTTP call, and a same-rung
retry after a transient error re-reads the cache rather than the
endpoint (FR-017).
*Acceptance:* `tests/quota` runs `goose_run` with a stubbed `goose` and
asserts: with every rung `hard`, the stub was never invoked; with a
`soft` leading rung and an `ok` second rung, the second ran and the
first never did; with a `soft` leading rung whose every alternative is
`soft`, `hard` or circuit-parked, the leading rung ran on the second
pass; with a `hard` leading rung and an `ok` alternative, the
alternative ran. A further case asserts the check is made once per
attempt and that the ordering circuit → quota → `goose run` holds, from
the order of the lines each stub appends to one log.

**FR-010.** A lane asks once before it creates setup, through one
helper, called at the top of each arm below with the recipe that lane
runs first:

| Dispatch arm | Recipe asked about |
|---|---|
| `review` | `pr-review` |
| `fix` | `pr-fix` |
| `impl` | `impl` |
| `define` | `spec-draft` |
| `build` | `spec-author` |
| `feature` | `spec-author` |
| `specpr` | `spec-author` |
| `specreview` | `spec-review` |

The helper halts the lane only when EVERY rung of that recipe's ladder
is `hard` or circuit-parked, because any other rung is a lane whose
setup is not wasted: an `ok` or `unknown` rung runs, and a `soft` rung
runs too once the ladder finds nothing better (FR-009). On that verdict
the helper names each rung and its reset and stops before the first
`git clone` or `git worktree add` — unless `GSP_ON_LIMIT=wait` and
`GSP_WAIT_MAX` is non-zero, in which case it parks on the leading rung
through `wait_for_provider` (FR-013) and proceeds when that returns.
`loop` and `specloop` add no call of their own: they drive the arms
above, which gate themselves, and FR-017's cache makes the repeat free.
*Acceptance:* `tests/quota` asserts, per arm in the table, that the gate
call precedes that arm's first clone or worktree command in `bin/gsp`;
a behavioural case drives `review` with every `pr-review` rung `hard`
and asserts no clone was made, no `goose` call was made, and the message
named each rung's reset; a second behavioural case makes one rung `soft`
and the rest `hard` and asserts the lane builds its setup and runs.

### 4.4 A hard verdict writes the circuit, then takes the refusal path

| ID | Requirement |
|---|---|
| **FR-011** | The record carries the platform's reset, `source: reset`. |
| **FR-012** | After the record, the rung follows today's quota path. |

**FR-011.** On `hard`, `gsp` writes the circuit for that rung
before anything else, by handing `gsp-circuit record` the reset as an
ISO8601 string in `--text` (§0.5 item 6), so the entry reads
`source: "reset"` and never escalates. When the platform states no
reset — or states one the circuit's parser refuses as past or more than
366 days out — the same call is made with no reset text, and the
circuit's own cooldown ladder answers instead
(OD-GSP-QUOTA-001-004): an invented deadline would be worse than a
15-minute guess, and the cooldown is the answer `record_quota` already
gives for an unparsable refusal.

A `soft` verdict writes NOTHING to the circuit. Nothing has refused, the
rung may still be the one that runs (FR-009), and a record would park a
rung the ladder is about to need — which is the one way this unit could
make a run worse than it is today.
*Acceptance:* `tests/quota` asserts, against a temp `providers.json`,
that a `hard` verdict with a reset writes `source: "reset"` and that
exact `until`; that one without a reset writes `source: "cooldown"`;
that `consecutive` is left to the circuit in both cases; and that a
`soft` verdict leaves `providers.json` byte-identical.

**FR-012.** After the record, the attempt continues down the path a
`quota` classification already takes (`bin/gsp:1647-1660`), with two
differences: no `goose run` is invoked, so there is no capture to
classify; and the wait is the last resort rather than the first, because
a rung that has quota is always better than a wait for one that has none
(OD-GSP-QUOTA-001-001). Specifically:

- one `fallback.log` row is appended for the rung: `skip-quota` on a
  `hard` verdict, written here, after the record; and `defer-quota` on a
  `soft` one, written at FR-009's deferral instead, with no record
  before it. Two new result words, so neither is ever counted as a
  refusal the platform made, and a ladder that skipped or reordered a
  rung is readable afterwards rather than silent;
- `gsp` steps to the next rung the check does not call `hard`, on every
  `GSP_ON_LIMIT` value, for as long as such a rung exists — including
  under `GSP_ON_LIMIT=wait`, which no longer parks on the leading rung
  while an alternative has quota;
- when no such rung exists, `GSP_ON_LIMIT` decides on its real values:
  `swap` and `wait` park through FR-013 when `GSP_WAIT_MAX` is non-zero,
  and give up as they do today when it is 0; `fail` returns 1 without
  waiting;
- `GSP_NO_FALLBACK=1` still means the one rung only, so there is no
  alternative to step to: a `soft` rung runs at once (FR-009's second
  pass over a ladder of one), and a `hard` rung goes straight to the
  `GSP_ON_LIMIT` arm above;
- an incident is filed exactly as the `quota` arm files one;
- no `cap_history_write` record is written, because no session was
  created.

A refusal that still arrives mid-call is untouched by this unit: the
`quota` arm `classify_out` feeds keeps today's behaviour, its wait
included, because both are out of scope (§3).
*Acceptance:* `tests/quota` asserts, per `GSP_ON_LIMIT` value, that a
`hard` leading rung with no alternative produces the same next action as
a stubbed `quota` refusal does on `main`; that a `hard` leading rung
with an `ok` alternative runs the alternative even under
`GSP_ON_LIMIT=wait`; that the `fallback.log` row reads `skip-quota` for
`hard` and `defer-quota` for `soft`; and that `GSP_NO_FALLBACK=1` tries
exactly one rung, which runs when it is `soft`.

### 4.5 Waiting stops spending probes

| ID | Requirement |
|---|---|
| **FR-013** | A park polls the quota check, not a model probe. |
| **FR-014** | A known reset replaces the fixed poll interval. |

**FR-013.** `wait_for_provider` asks the check first, on every poll. On
`ok` or `soft` it returns 0 and the rung resumes — a park is only ever
entered because nothing better was free (FR-012), so a window back under
100 % is reason enough to go. On `hard` it keeps waiting. On `unknown`
it falls back to `provider_ready`'s ~50-token probe, exactly as today;
so does a call with no model, which `gsp wait <provider>` may make,
since a check needs a rung and half a rung is not one. The 27 probes of
§2's recorded park become 0 for an adapter provider and stay 27 for one
without an adapter.

`gsp wait` is in scope for exactly this reason (§3, §0.5 item 2): it
calls `wait_for_provider` directly, so its park polls the quota check
too and sleeps to the reported reset under FR-014 when one is known,
rather than spending a probe every 5 minutes. No line of the `wait` arm
changes: its pre-park `provider_ready` call still answers "is this
provider answering already" with a probe, which is the question that arm
asks before it parks, and its budget is still its third argument in
minutes.
*Acceptance:* `tests/quota` asserts that a park on an adapter rung whose
stub says `hard`, then `ok`, makes no `goose` call and returns 0; that
one whose stub says `hard`, then `soft`, also returns 0; that a park on
`dashscope` still calls the probe; that `gsp wait` on an adapter rung
with a model parks on the check with no `goose` call after its pre-park
probe; and that `gsp wait` with no model argument polls the probe.

**FR-014.** When the verdict carries a reset, the sleep is until that
reset plus 5 s, capped by the remaining budget, instead of
`GSP_WAIT_POLL`; with no reset known, `GSP_WAIT_POLL` is unchanged. This
holds for both of `wait_for_provider`'s callers, `goose_run`'s park and
`gsp wait`'s, because it is the one function that sleeps. Each
poll still prints the existing `still limited` line with the budget
remaining, so a parked run reads the same way it does today.
*Acceptance:* `tests/quota` drives a park with `--now` and a stub reset
90 s out and asserts one poll rather than the fixed 300 s one, with the
sleep bounded by the budget.

### 4.6 Unknown is fail-open, and says why once

| ID | Requirement |
|---|---|
| **FR-015** | `unknown` proceeds exactly as today. |
| **FR-016** | One `note` per process per provider, with the reason. |

**FR-015.** On `unknown`, every path above behaves as it does on `main`:
the attempt runs, the circuit and `classify_out` remain the safety net,
the lane builds its setup, the park probes. An outage, a shape change or
a revoked token on an undocumented endpoint MUST NOT stop the loop
(OD-GSP-QUOTA-001-002). Any failure inside the helper — a traceback, a
non-zero rc the contract does not define, a timeout of the helper
process itself — is read as `unknown` by the caller, which is why
`bin/gsp` tests the rc rather than the output.
*Acceptance:* `tests/quota` asserts that `goose_run` with a stub
returning HTTP 500, a garbage body, no credential file, and a helper
that is missing entirely each produce the same calls as `main`; and that
a helper killed by a timeout leaves the run proceeding.

**FR-016.** An `unknown` verdict prints one `note` line per process per
PROVIDER — `gsp: quota unknown for <provider>/<model> (<reason>) -
proceeding` — deduplicated in process memory on the provider key alone,
not on the rung. So a run that walks 40 rungs of a provider with no
adapter prints one line, not forty, and a run that walks three models of
one provider prints one, not three. The line names the rung and the
reason of the first `unknown` seen for that provider; a later `unknown`
on the same provider, whatever its model or reason, adds nothing. Two
providers print one line each. `ok`, `soft` and `hard` print no note of
their own: `soft` and `hard` are already announced by FR-009's and
FR-012's paths.
*Acceptance:* `tests/quota` asserts exactly one such line for three
attempts on the same rung; exactly one for two different models of the
same provider; one line each for rungs of two different providers; and
none at all on `ok`.

### 4.7 The cache, and the off switch

| ID | Requirement |
|---|---|
| **FR-017** | A verdict is cached per rung for `GSP_QUOTA_TTL` seconds. |
| **FR-018** | `GSP_QUOTA` takes `on` (the default) and `off`. |

**FR-017.** Each verdict is cached under
`$GSP_CACHE/quota/<key>.json`, written by the atomic replace
`libexec/gsp-circuit:60` already uses, mode 600, and re-read while it
is younger than `GSP_QUOTA_TTL` seconds (default 60). The key is
`<sanitised-provider>__<digest>`: the provider with every character
outside `[A-Za-z0-9._-]` replaced by `_`, then two underscores, then
the first 16 hex characters of `sha256("<provider>/<model>")` taken
over the unsanitised names. The sanitised half is for the human reading
`ls $GSP_CACHE/quota/` and carries no meaning the helper relies on; the
digest is what makes the key injective in practice, so
`claude-opus-5[1m]` and a future `claude-opus-5(1m)` get two distinct
entries and neither can reuse the other's verdict. Sanitising the model
into the name instead would have mapped both to one file. An
unreadable, truncated or stale entry is a cache miss, never an error.

A cache miss takes a single-flight advisory lock before it calls, so
parallel lanes do not each pay for the same miss — an atomic replace
alone cannot prevent that, because both lanes read the absent or stale
entry before either writes. The helper opens the entry's own
`<path>.lock`, mode 600, takes an exclusive `flock(2)` on it
(`fcntl.flock` with `LOCK_EX | LOCK_NB`, retried on a short sleep) and
waits at most `GSP_QUOTA_TIMEOUT + 2` seconds for it — one HTTP timeout
and slack, 12 s at the defaults, and no seventh variable. Having taken
the lock it RE-READS the cache entry, because the lane it waited on has
by then written one, and returns that entry if it is now fresh; only
then does it call, write the entry by the atomic replace above, and
release the lock. On lock timeout it makes the call anyway and writes
its own entry: a wedged lock, or a filesystem whose `flock` does not
work, must cost one extra HTTP call and never a stalled rung — the same
fail-open reading FR-015 gives every other failure inside the helper.

The guarantee is therefore: at most one call per rung per TTL window per
machine while the lock works, and at most one call per lane per TTL
window when it does not. The delay this path may cost is FR-004's
`2 x GSP_QUOTA_TIMEOUT + 2` seconds — the lock wait above plus that one
fallback call — and no more.
*Acceptance:* `tests/quota` asserts that three checks inside the TTL
make one request, that one after it makes a second, that the file is
mode 600, and that a corrupt file is re-fetched rather than fatal; that
`claude-opus-5[1m]` and `claude-opus-5(1m)` on one provider write two
entries, each reading back its own verdict; that eight checks for one
rung started in parallel against a stub that sleeps 1 s make exactly
one request and all eight print the same verdict; and that with the
lock held by another process past the bound the check still answers,
within FR-004's `2 x GSP_QUOTA_TIMEOUT + 2` seconds, having made its
own request.

**FR-018.** `GSP_QUOTA` takes exactly two values: `on`, which is also
what an unset or an empty variable means, and `off`. Pre-flight checking
is mandatory while it is `on`, on every path §4.3 to §4.5 names; there
is no third state and no partial enablement. Any other value is read as
`on` and prints one `note` line per process —
`gsp: GSP_QUOTA=<value> is not on or off - treating it as on` — so a
typo cannot quietly disable the feature; that note is its own, separate
from FR-016's, and is printed once however many rungs are checked.

With `GSP_QUOTA=off`, no check is made, no file is read, no cache entry
is written, no lock is taken and no note is printed, on every path in
§4.3 to §4.5 and in `gsp quota` (FR-021), which prints one line saying
the feature is off and exits 0. `tests/run` sets `GSP_QUOTA=off` for
every suite but `tests/quota` — after the loop that unsets inherited
`GSP_*` — so the gate can make no HTTP call from any other suite, and
`tests/quota` sets its own loopback seam explicitly (FR-008).
*Acceptance:* `tests/quota` asserts that with `GSP_QUOTA=off` a stub
that fails on any request is never reached; that `GSP_QUOTA` unset,
empty and `on` each make the same one request; that `GSP_QUOTA=yes`
makes it too and prints the warning exactly once; and that every other
suite still passes unmodified.

### 4.8 What may be read, sent, logged and kept

| ID | Requirement |
|---|---|
| **FR-019** | A token goes to its own host and nowhere else. |
| **FR-020** | The cache holds six fields and no identity. |

**FR-019.** A credential is read at call time, from the file FR-005 or
FR-006 names, and used only as a header on the request to that
adapter's own host — `api.anthropic.com` for the Claude adapter,
`chatgpt.com` for the Codex one, or a loopback host under FR-008's seam
with the fixture credential. It MUST NOT be written to any log, the
cache, a note, an incident, a `fallback.log` row or stderr; MUST NOT
appear in any process's argv or environment, which is why `gsp-quota`
reads the file itself and `bin/gsp` never sees a token and the helper's
CLI has no token argument at all; and the request MUST NOT follow a
redirect to another host (a 3xx is `unknown` / `http-3xx`). H-04 holds
as always: nothing is committed.
*Acceptance:* `tests/quota` seeds both fixture credentials with the
sentinel `TOKENSENTINEL`, exercises every verdict and every failure
path, and then greps the whole temp `$GSP_CACHE`, every log the run
wrote, the captured stdout and stderr, and `/proc/<pid>/cmdline` and
`environ` snapshots of the helper for that sentinel; one hit fails the
case. A second case asserts a 302 to another host is `unknown` and that
the stub's second host was never contacted.

**FR-020.** A cache entry holds exactly: the provider, the model, the
window percentages, the reset times, the verdict (one of FR-001's four
words), and the epoch it was checked at. It MUST NOT hold any other
field from the response — no email, no user id, no account id, no
organisation, no plan name — and the adapters MUST read only the fields
FR-005 and FR-006 name, so a field added upstream is never copied
anywhere.
*Acceptance:* `tests/quota` serves a body carrying `email`, `user_id`,
`account_id` and `plan` beside the real fields, and asserts the cache
file's key set is exactly the six above and that none of the four
decoy values appears anywhere under `$GSP_CACHE`.

### 4.9 The operator can see quota before launching lanes

| ID | Requirement |
|---|---|
| **FR-021** | `gsp quota` prints one line per configured rung. |

**FR-021.** A new `gsp quota` arm prints one line per rung of the same
fixed list `gsp probe` uses (`bin/gsp:3739-3744`), in that order:
provider, model, verdict, the window percentages, and the reset. It
makes no model call, honours FR-017's cache, and exits with the same
three codes the helper uses (FR-001): 3 when every rung it asked about
is `hard`; 2 when no rung is `ok` or `unknown` and at least one is
`soft`; 0 otherwise. So `gsp quota || sleep` is still usable in a launch
script, and it now tells a spent ladder from a tight one. Rungs without
an adapter print `unknown no-adapter`, which is the honest row for
them.
Its usage line is added to `gsp --help`'s command table beside
`gsp probe`'s, marked `(local, no model call)`.
*Acceptance:* `tests/quota` asserts one line per rung against both
stubs, the column order, exit 3 when every rung is `hard`, exit 2 when
every rung is `soft`, exit 0 when one rung is `ok` and 0 again when one
is `unknown`, and that `gsp --help` carries the usage line (the existing
`tests/run` usage-table case covers the pattern).

### 4.10 The variables are documented where they are read

| ID | Requirement |
|---|---|
| **FR-022** | Six variables, in `gsp --help`'s env block. |

**FR-022.** `gsp --help`'s env block documents, with its default and
one sentence each: `GSP_QUOTA` (`on` by default, including when it is
unset or empty; `off` disables the feature; any other value reads as
`on` with a warning — FR-018), `GSP_QUOTA_MAX_PCT` (95, and soft:
FR-003), `GSP_QUOTA_TTL` (60), `GSP_QUOTA_TIMEOUT` (10, which also
bounds FR-017's lock wait, at +2 s, for FR-004's worst case of
`2 x GSP_QUOTA_TIMEOUT + 2` s), and the two loopback-only test
seams `GSP_QUOTA_BASE_*` and
`GSP_QUOTA_CRED_*` named as test seams, not as operator knobs. This
follows ENS-GSP-GATES-001 §4.6: a variable that is read and not
documented where the operator looks is a variable nobody can use.
*Acceptance:* `tests/quota` asserts each name appears in
`gsp --help`'s env block with its default, and that every `GSP_QUOTA*`
name the implementation reads is one of the six.

## 5. Non-goals

- Estimating what one iteration will cost, or reserving quota for it.
  This unit asks whether there is any, never how much is enough.
- DashScope's, Ollama's or any third platform's quota API (FR-007 makes
  them `unknown` by construction, which is the whole answer here).
- Any change to the circuit's JSON schema, its parser or its escalation
  ladder (§2, §0.5 item 6). The one entry this unit writes is a record
  the circuit already supports.
- Replacing `gsp probe` with a quota check, or replacing the `wait`
  arm's own pre-park liveness check with one: liveness and quota are
  different questions (§0.5 item 2). What `gsp wait` does inherit is the
  park itself, which is `wait_for_provider`'s and therefore FR-013's.
- Verifying the two endpoints from this document. Confirming them means
  sending the account's own OAuth token to a third-party host, which
  FR-019 confines to a run that needs it; the shapes in §2 are the
  problem statement's, and FR-015 is what makes a wrong shape harmless.
- A row in the root `README.md` command table for `gsp quota`.
  ENS-GSP-CORPUS-001 §0.3 holds that file for a later unit, and
  ENS-GSP-GATES-001 §3 set the precedent of documenting a new surface in
  `gsp --help` only. Named, not fixed: until phase 2 lands, the manual's
  table will not list `gsp quota` (nor `gsp decide` or `gsp waiting`,
  which are already in the same position).
- Caching a verdict across machines, or committing one. The cache is
  per-machine state under `$GSP_CACHE`, like every other cache gsp keeps.
- Teaching `gsp usage` about quota windows. It reports spend from the
  sessions database; this reports headroom from a platform. Adjacent,
  and its own unit if the operator wants them in one table.

## 6. Success metric

Both figures are counted from files this repository already writes, over
the 7 days after the implementing merge, against the 7 days to
2026-10-21 as the baseline (§2):

1. **`quota` rows on an adapter rung fall from 68 to at most 7**, with
   `skip-quota` and `defer-quota` rows taking their place. Read as
   `awk -F'\t' '$4=="quota"' $GSP_CACHE/fallback.log` over both caches,
   counting only `claude-acp` and `chatgpt_codex` rungs. The target is
   not 0, and under the soft cap it cannot be: a window that crosses the
   threshold during a run still refuses mid-call, and so can a soft rung
   the ladder had to come back to because nothing better was free
   (OD-GSP-QUOTA-001-001). Both refusals are correct behaviour, not
   misses. One `quota` row per adapter per day is the allowance.
2. **0 probe polls while parked on an adapter rung.** Read as
   `grep -c 'still limited' $GSP_CACHE/*.log` on logs written after the
   merge, cross-checked against the `fallback.log` rung: every remaining
   line must belong to a rung with no adapter (FR-013).

A third figure is reported, not targeted, because this unit cannot
control it: the count of `impl` and `pr-fix` runs that classified
`quota` (3 in the baseline window), which is the one FR-009 exists to
drive to zero but which a mid-run crossing can still produce.

## 7. Acceptance

This specification is satisfied when:

1. Every requirement in §4 has a case in a new `tests/quota`, sourced by
   `tests/run` the way `hardening` and `gates` are, running offline:
   every HTTP call goes to a loopback stub started by the suite
   (FR-008), no real endpoint is reachable from it, and no model call is
   made.
2. `env -i HOME="$HOME" PATH=/usr/local/bin:/usr/bin:/bin bash tests/run`
   exits 0, with `tests/quota` sourced ahead of the corpus cases for the
   reason every other suite is (a red case elsewhere must not hide it).
3. Every recipe under `recipes/` still parses as YAML; none is touched,
   so no `version:` needs bumping (H-03).
4. No line added or modified exceeds 80 columns (H-01).
5. `libexec/gsp-quota` is added 755, like the other `libexec/` helpers;
   `tests/quota` is added 644, like every other suite `tests/run`
   sources; no other file's execute mode changes (H-01).
6. The implementing PR body states the result of FR-019's sentinel
   search, run against a full `tests/quota` pass: the commands and the
   count of hits, which must be 0.
7. The implementing PR body states that `tests/run`'s existing suites
   are unchanged except for the one `GSP_QUOTA=off` line FR-018 adds,
   and that they pass.
8. The PR carries no secret, key or token; `.gitignore` is unchanged or
   only extended (H-04). `$GSP_CACHE/quota/` lies outside every
   checkout, so no new rule is needed.
9. OD-GSP-QUOTA-001-001 is `accepted` and §4 is written to it; this
   specification's three remaining `proposed` records are still
   `proposed`, or carry the owner's acceptance; the implementing PR body
   names each one's state at merge.
10. Neither this PR nor the implementing PR is self-merged (H-05, M-01).

**History:** see specs/changes/, newest v1.0.2
