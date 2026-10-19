# GSP Review-Loop Continuity — Per-PR Case File and a Fresh Review Base

**Specification ID:** ENS-GSP-CONT-001
**Status:** `Proposed` — binds drafting nothing; owner-directed.
OD-GSP-CONT-001-001, OD-GSP-CONT-001-002 and OD-GSP-CONT-001-003 are
accepted, so no open decision blocks merging the implementing PR.
**Version:** 1.0.2

## 0. Decisions

Three policy choices this unit depends on are the owner's call, not the
spec author's. The first two carried an interim default so drafting and
building were not blocked; the third fixes the round cap itself. All
three are accepted, and each is registered as a decision record.

### 0.1 Does a new-scope finding count toward the round cap?

Recorded in `decisions/OD-GSP-CONT-001-001.md`.

### 0.2 Can a reviewer-agent alone close a disputed BLOCKER/MAJOR as `wontfix`?

Recorded in `decisions/OD-GSP-CONT-001-002.md`.

### 0.3 What is the default round cap, and when may it be raised?

Recorded in `decisions/OD-GSP-CONT-001-003.md`.

## 1. Purpose

Every `goose run` this orchestrator makes is `--no-session`; nothing is
resumed, and nothing a prior round decided has a name a later round can
reuse. A review loop's only persistent memory today is prose — a findings
markdown file per round, and a round comment replying to round-local `F<n>`
numbers that get reassigned from scratch every time (issue #33). The review
clone, separately, only picks up the base branch's remote state at the
moment it was first created, not on each subsequent round (issue #38). The
owner's baseline for the week of 2026-09-23..30 found 6 of 89 PRs needing
more than 3 rounds (one needing 7); this unit's job is to give the loop a
single, stable, locally-computed record of what has already been decided, so
a later round scopes itself to what changed, and a loop that cannot converge
says so instead of running again.

## 2. Evidence

- **Every round is a cold start.** `goose run --no-session` at bin/gsp:806,
  985, 991 (the review and fix invocations); zero occurrences of `--resume`
  anywhere in `bin/gsp`.
- **Findings have no identity that survives a round.** `recipes/pr-review.yaml`
  numbers findings `### F<n> - ...` (line 203) fresh every round; nothing
  maps round 3's `F2` to round 1's `F2` even when they are the same
  complaint. `libexec/gsp-review-io:cmd_fetch` (lines 112-143) actively
  **re-synthesizes** `F<n>` numbers from GitHub inline-comment order on every
  call (`n += 1` at line 140) — proof the numbering is not even stable
  within one PR's own history, only within one rendered view of it.
- **The fixer gets the full findings text, verbatim, every round, with no
  stable-id alternative.** `recipes/pr-fix.yaml`'s `findings` parameter
  (`requirement: required`, line 22-25) is filled at bin/gsp:2631 with
  `--params findings="$(cat "$ff")"` — the whole round's markdown, every
  round.
- **The per-PR case file the recipes already expect does not exist.**
  `recipes/pr-review.yaml:43-47` and `recipes/pr-fix.yaml:36-40` both declare
  a `case_file` parameter (pr-fix.yaml even carries a "CONTINUATION
  CONTRACT" instruction block for it, lines 51-56); bin/gsp:2503 reads
  `$CACHE/pr$pr.case` for the reviewer call only — `[[ -r $case_file ]] ||
  case_file="none"` — but no function, command, or test anywhere in this
  repo ever writes that file. **The fixer invocation (bin/gsp:2629-2631)
  does not pass `--params case_file=...` at all**, despite the recipe
  declaring and depending on it. `gsp clean <pr>` (bin/gsp:3685-3689) deletes
  round files and the review lock but has no knowledge of a case file either.
- **The round cap that exists today is per-invocation, not per-PR.** Four
  separate loop drivers (`build`, `define`, `specpr`/`specnew` family,
  `loop`) each default a local `max=${n:-3}` (bin/gsp:2795, 2884, 2935,
  3202, 3382, 3956) and, on exhausting it, only print "hit the $max-round
  cap" and `break`/exit 0 (bin/gsp:3118, 3998) — nothing records that the
  cap was ever hit. Re-running the same command (or a different one against
  the same PR) resets the local counter to zero and tries `max` more rounds,
  which is consistent with the baseline PRs that reached 4-7 rounds despite
  every loop driver defaulting to 3. `specloop` is the one loop in this
  codebase that already checkpoints to a per-PR file
  (`$CACHE/specloop-pr$pr.state`) and supports an explicit unlimited budget
  (`GSP_SPECLOOP_MAX=0`) — proof a persistent, authoritative per-PR counter
  is an accepted pattern here, just not one the PR-review loop uses yet.
- **The cap that shipped is higher than the workflow's own budget, and
  the rounds above it are the expensive ones.** `bin/gsp:1823`
  (`cap=${GSP_CASE_ROUND_CAP:-5}`) and `libexec/gsp-case:70`
  (`DEFAULT_ROUND_CAP = 5`) both default to 5, while ENS-WORKFLOW-001
  §2.3 budgets three rounds per PR and `bin/gsp:1484`'s own comment
  already says so ("three rounds per PR ... instead of running a fourth
  round"). Operator wrappers then raise the environment cap further, to
  6-11 (`cap = reviews + 5`) — reported by the 2026-10-18 retro (C31);
  those wrappers live outside this repository and cannot be verified
  from it. What *is* verifiable here, measured live on this host
  2026-10-19 against `$GSP_CACHE/pr*-round*.md` mtimes from 2026-10-04
  00:00 +02:00 onward: 222 round files, **58 of them round 4 or later**
  (28 at round 4, 15 at 5, 8 at 6, 5 at 7, 2 at 8). The retro cites 65
  of 245 for the same window; the live count is the lower figure and is
  the one this document relies on. The retro further attributes ~45M
  tokens to round-4-and-later reviews, each preceded by a ~3.5-4.3M fix
  cycle — a per-round cost this corpus has no local source for, carried
  here as the retro's figure, not as a verified one.
- **The review clone only inherits the base ref once, at creation.**
  bin/gsp:2418-2432: `git clone --no-hardlinks "$MAIN" "$REVIEW"` runs only
  `if [[ ! -d $REVIEW/.git ]]`; every subsequent round's only fetch into
  `$REVIEW` is `git -C "$REVIEW" fetch --force origin "pull/$pr/head"`
  (line 2430). `$REVIEW`'s own `origin/dev` is never independently fetched
  again after that first clone, and `$MAIN`'s copy of it is only refreshed
  by unrelated commands (`gsp integrate`, bin/gsp:2752) that the review path
  never calls. Confirmed by issue #38 (R29): "Review clones take origin/dev
  from the local dev branch; when it is stale, reviewers flag already-merged
  work or miss sibling changes, which adds rounds."
- **A proven, deterministic text-matching heuristic for "is this the same
  finding" already exists and is unused for identity.** `stop_if_repeats()`
  (bin/gsp:1350-1379) parses `### F<n> - SEVERITY - title` lines, builds a
  stop-word-filtered token set per title, and treats two findings as the
  same when their Jaccard overlap is `>= 0.4` (bin/gsp:1357-1372) — today
  only to decide whether a whole round found "nothing new," never to assign
  a persistent id to one finding.
- **The fixer's round-comment disposition format is already a four-value
  enum, ready to be read structurally.** `recipes/pr-fix.yaml:159-169`:
  `F<n> - taken - ...` / `refused - ...` / `accepted - ...` / `owner - ...`.
  `gsp coverage` (bin/gsp:1955-2004) already fetches this comment from
  GitHub (`gh pr view --json comments`) and checks every `F<n>` is
  *mentioned*, but it never extracts *which* disposition word a finding
  got — the information exists on the PR, nothing local persists it.
- **Baseline, verified live against `$GSP_CACHE/pr*-round*.md` file mtimes**
  (2026-10-01, window 2026-09-23 00:00 to 2026-09-30 00:00 +02:00, the same
  files and window issue #33's baseline cites): 89 distinct PRs, mean 1.989
  rounds/PR, 6 of 89 (6.7%) needed more than 3 rounds — `#209` (7), `#105`
  (6), `#196`/`#210`/`#215` (5 each), and `#138` (4), the sixth PR the
  problem statement's own list of five names did not spell out by number.
- **Issue #38's known-issues list also names a second staleness failure**
  ("gsp spec branch goes stale vs dev — 29 commits behind regressed a
  decided OD row") — the same class of bug on the spec-authoring path,
  evidence this is not a one-off.

## 3. Scope

In scope: a new `libexec/gsp-case` module (schema, builder, matching
algorithm, CLI) and the `$GSP_CACHE/case/pr<N>.json` file it produces; the
`review)`, `fix)`, `loop)`, `build)` and `clean)` case blocks in `bin/gsp`
(wiring the module in, passing `case_file` to the fixer, centralising round-
cap enforcement, freshening the review clone's base ref every round); the
round>=2 input contract in `recipes/pr-review.yaml` (step 2's source of
prior-round context) and the already-declared-but-unwired `case_file`
parameter in `recipes/pr-fix.yaml`; a new `gsp case <pr> [--json]` read
command. Out of scope is listed in full in §5. The gate is `bash tests/run`
(constitution H-01); new matching-algorithm logic is Python under
`libexec/` with tests under `tests/`, following `tests/hardening` and
`tests/telemetry`'s pattern (e.g. `tests/continuity`).

## 4. Requirements

### 4.1 Case file and stable finding IDs

| ID | Requirement |
|---|---|
| **FR-001** | `$GSP_CACHE/case/pr<N>.json`: findings, decisions, last SHA. |
| **FR-002** | Built deterministically from round files; no model call. |
| **FR-003** | A finding's `id` is stable across rounds by a matching rule. |
| **FR-004** | Status lifecycle: `open`/`fixed`/`refused`/`wontfix`. |
| **FR-005** | `new_scope: true` when a finding's `first_round` is > 2. |
| **FR-006** | OWNER-severity items tracked as `decisions`, not `findings`. |
| **FR-007** | `last_reviewed_sha` mirrors `reviewed_head()`; cleaned up. |

**FR-001.** `libexec/gsp-case` writes and reads one JSON file per PR,
`$GSP_CACHE/case/pr<N>.json`:

    {
      "pr": 123,
      "last_reviewed_sha": "abc1234...",
      "findings": [
        {"id": "F-a1b2c3", "severity": "BLOCKER", "status": "open",
         "first_round": 1, "last_seen": 3, "new_scope": false,
         "clause": "FR-009", "where": "bin/gsp:2503", "what": "..."}
      ],
      "decisions": [
        {"id": "D-d4e5f6", "first_round": 2, "last_seen": 2,
         "new_scope": false, "question": "...", "where": "bin/gsp:91"}
      ]
    }

Fields match the problem statement's named set exactly: a finding carries
`id`, `severity`, `status`, `first_round`, `last_seen` and `clause`;
`where`/`what` ride along so the compact reading FR-008 hands the reviewer
needs no second lookup. A `decisions` entry (FR-006) carries the same
identity fields minus `status` and `severity` — it has neither, by
definition (§4.1 FR-006).
*Acceptance:* a unit test builds a case file from two fixture round files and
asserts the JSON parses, every finding carries all seven fields, and every
decision carries its reduced field set.

**FR-002.** `libexec/gsp-case build <pr>` reads only local files already on
disk for findings (`$GSP_CACHE/pr<N>-round<R>.md`) and one `gh` call for the
fixer's posted round-comment disposition (the same call `gsp coverage`
already makes, bin/gsp:1975-1992) — no `goose run`, no model, same
"deterministic... no model calls" bar `libexec/gsp-spec-index` and
`libexec/gsp-circuit` already hold themselves to. `bin/gsp`'s `review)` and
`fix)` blocks each call it once at the end of a successful round (replacing
the dangling read-only reference at bin/gsp:2503).
*Acceptance:* a unit test runs the builder twice against the same fixture
round files and fixture `gh` responses and asserts byte-identical output
(determinism); a test with `gh` mocked to fail asserts the builder still
writes a valid case file from the local round files alone, with the
fixer-disposition step simply absent for that run.

**FR-003.** Two findings (one from round N's file, one already tracked from
an earlier round, any status but `wontfix`) are the **same finding**, and
keep the earlier one's `id`, when their `**Where:**` paths match exactly
*and* their title-plus-`**Rule:**` token sets (stop-word-filtered, as
`stop_if_repeats()` already does at bin/gsp:1357-1372) have a Jaccard overlap
`>= 0.4` — the exact constant and tokenisation `stop_if_repeats` already
uses in production, applied to id assignment instead of round-level
"nothing new" detection. Where one round's candidates could match more than
one tracked finding under the same path, assign greedily by descending
Jaccard score, ties broken by the tracked finding's ascending `id` (both
deterministic, no ambiguity). An unmatched round-N candidate mints a fresh
`id`; a tracked finding unmatched this round is left exactly as it was — the
matcher never marks anything fixed (FR-004 governs that, from the fixer's
disposition, not from a finding's absence). Once assigned, an `id` never
changes; `severity`, `where`, `what` and `clause` are overwritten each round
from the newest match, since a reviewer may rephrase or re-grade the same
underlying problem.
*Acceptance:* a fixture round-2 file reworded a round-1 BLOCKER's title and
moved its `path:line` by 11 lines but kept the same `**Rule:**` clause;
assert the builder reuses round 1's `id`. A second fixture introduces a
genuinely different finding on the same file and clause with no meaningful
title overlap (Jaccard `< 0.4`); assert it gets a new `id`. A third fixture
gives round 2 two candidates under one tracked finding's path; assert the
higher-Jaccard one wins the reuse and the other gets a fresh `id`.

**FR-004.** A finding's `status` starts `open` at `first_round`. It
transitions only from the fixer's posted round-comment line for its
round-local `F<n>` (recipes/pr-fix.yaml:162-165), mapped onto FR-003's
stable `id` for that round: `taken` -> `fixed`; `refused` (BLOCKER/MAJOR) ->
`refused`; `accepted` (MINOR/QUESTION/the one RECORD finding) -> `wontfix`
directly, because "advisory findings never justify a round of their own"
already (pr-fix.yaml:140) and this unit adds no new round just to confirm
one. A `refused` or `fixed` finding that the *next* review round's output
explicitly re-raises (FR-003 matches it) goes back to `open`, `last_seen`
bumped; one the next round's reviewer explicitly disposes of as settled
(accepting the refusal, or confirming the fix held) goes to `wontfix` or
stays `fixed` respectively — per OD-GSP-CONT-001-002 (§0.2), this reviewer-
agent confirmation is sufficient on its own for every severity, matching
today's unwritten practice exactly; this unit adds no new human checkpoint.
A tracked finding a round simply does not mention keeps its prior status and
its prior `last_seen` — silence is never read as resolution.
*Acceptance:* a fixture round-1 BLOCKER, a round-1 fixer comment marking its
`F1` `taken`, and a round-2 findings file that does not re-raise it: assert
status `fixed`, `last_seen` still 1. A second fixture where round 2 *does*
re-raise the same `id`: assert status `open`, `last_seen` 2. A third
fixture with a `refused` BLOCKER whose round-2 reviewer output states the
refusal is accepted: assert `wontfix`. A fourth with a MINOR finding whose
fixer comment says `accepted`: assert `wontfix` immediately, no second round
needed.

**FR-005.** A finding (or decision) whose `first_round` is greater than 2
carries `new_scope: true`; one raised in round 1 or 2 carries `new_scope:
false`. The value is derived, never independently set, and never changes
once computed (a finding's `first_round` cannot change under FR-003).
*Acceptance:* fixture findings first seen in rounds 1, 2 and 3 respectively;
assert `new_scope` is `false, false, true`.

**FR-006.** A round's `### F<n> - OWNER - ...` findings (pr-review.yaml:
147-152) are never written into `findings`; they become `decisions` entries,
matched and id-stabilised by the same FR-003 rule applied to their
`**Where:**` and question text, carrying `first_round`/`last_seen`/
`new_scope` like any other tracked item. They carry no `status` and no
`severity` field, because OWNER findings "never change the verdict"
(pr-review.yaml:151) and this unit does not add a resolution mechanism for
them (§5 non-goals — that is issue #26's owner-state machine).
*Acceptance:* a fixture round file with one OWNER finding and one BLOCKER;
assert the case file's `decisions` array holds exactly the former and
`findings` holds exactly the latter.

**FR-007.** `last_reviewed_sha` is set, each time a review round completes,
to that round's reviewed head (the same value `reviewed_head()`
(bin/gsp:1190-1193) already computes from the posted review) — the case
file becomes a second reader of an existing fact, not a new source of it.
`gsp clean <pr>` (bin/gsp:3685-3689) additionally removes
`$CACHE/case/pr$pr.json`.
*Acceptance:* a fixture where `reviewed_head` resolves to a known SHA;
assert the builder's output carries that exact value. `gsp clean 123` against
a fixture cache containing `case/pr123.json` asserts the file is gone
afterward.

### 4.2 Delta review rounds and the round cap

| ID | Requirement |
|---|---|
| **FR-008** | Round >= 2: reviewer gets open IDs + diff, not full history. |
| **FR-009** | The fixer invocation finally receives `--params case_file=`. |
| **FR-010** | One authoritative, persistent round cap (default 3). |
| **FR-011** | Hitting the cap escalates locally; it does not keep looping. |
| **FR-012** | New-scope findings count toward the cap (OD-GSP-CONT-001-001). |

**FR-008.** For round >= 2, `bin/gsp`'s `review)` block replaces step 2's
unconditional `gh api .../comments --paginate` fetch of the PR's entire
inline-comment history (pr-review.yaml:93-98) with the case file's current
`findings`/`decisions` whose `status` is not `wontfix`, rendered compactly
(`id`, `severity`, `clause`, `where`, `new_scope`, no historical prose), and
falls back to today's full paginated fetch only when no case file is
readable. The already-working code-diff delta (previous_reviewed_sha,
pr-review.yaml:38-42, 99-105) is unchanged — this requirement is about the
findings-history input, not the diff. Round 1 is unaffected: there is no
case file yet, so step 2 runs exactly as today.
*Acceptance:* a fixture case file with 2 open and 3 `wontfix` findings; a
round-2 invocation with the fixture `case_file` path; assert the rendered
reviewer input names exactly the 2 open ids and does not call the
paginated-comments path. A round-1 invocation (no case file yet) asserts
the existing full-fetch behaviour is unchanged.

**FR-009.** `bin/gsp:2629-2631`'s `goose_run pr-fix` call adds
`--params case_file="$case_file"`, filled the same way the reviewer call
already fills it (bin/gsp:2503) — closing the exact gap in §2's evidence
where the recipe declares and depends on the parameter but never receives
it.
*Acceptance:* a test stubs `goose_run` and asserts the captured argument
list for a `fix` invocation includes a `--params case_file=...` entry
whenever `$CACHE/case/pr<N>.json` exists, and `case_file=none` when it does
not — matching the reviewer call's existing convention exactly.

**FR-010.** One function (`case_round_cap` or equivalent, under
`libexec/gsp-case` or `bin/gsp`) is the single place that counts a PR's
total rounds (via `next_round()`'s existing counting, bin/gsp:1300-1339) and
compares it against a cap whose default is **3**, matching
ENS-WORKFLOW-001 §2.3's three rounds per PR — "no fourth round" —
exactly. A cap above the default is reachable only through FR-015's
reasoned override; `GSP_CASE_ROUND_CAP` stays a non-negative integer and
`0` still means unlimited (matching `GSP_SPECLOOP_MAX`'s existing
convention at bin/gsp:3758), but the number alone is no longer enough to
raise it. Every call site that currently re-implements its own local
`max=${n:-3}` loop-exhaustion check (`build`, `loop`, and any other case
block driving multiple rounds) calls this one function instead of
comparing its own local iteration counter; a direct, manual
`gsp review <pr>` invocation — not run through any looping command — is
checked too, so the cap holds regardless of how rounds are driven.
This still changes neither ENS-WORKFLOW-001 §2.3's round-3 `DECIDE` tag
nor ENS-GSP-HARD-001's turn/wall-clock budgets (§5): both are unchanged.
What changes is that the cap no longer sits *above* §2.3. At 3 it
coincides with it, so a loop that would have started a fourth round now
stops where §2.3 already said it should, and the round-3 `DECIDE` packet
`is_decide` already builds (bin/gsp:1484-1496, 1553) is the signal that
gets read instead of a fourth review.
*Acceptance:* a fixture case file at round 2 (cap 3, GSP_CASE_ROUND_CAP
unset) asserts the next `gsp review` call proceeds; at round 3 it refuses
before invoking `goose_run` at all (FR-011) and exits non-zero. The
round-4 fixture, which proceeded under the old default of 5, now reads
cap 3 and refuses. A second
test drives two separate `gsp loop` invocations against the same fixture
PR, each with its own local default `max`, and asserts the SECOND
invocation still refuses once the cumulative round count (read from the
case file, not either invocation's own loop variable) reaches the cap —
proving the cap is per-PR, not per-invocation, closing the gap in §2's
evidence about `build`/`loop`/etc. each resetting a local counter to zero.

**FR-011.** Hitting the cap with any `open` or `refused` finding still
outstanding (FR-012 also folds in `new_scope` ones) halts further
automatic rounds: it does not start another `goose run`, writes a local
summary of the surviving open findings/decisions to
`$CACHE/case/pr<N>-escalation.md` (mirroring `decide_packet`'s existing
local-artifact style, bin/gsp:1240-1258 — no new PR-posting behaviour is
introduced), and the calling command exits a distinct non-zero code (4,
chosen to not collide with `die`'s 1, `gsp coverage`'s 2, or `is_decide`'s
3) with a message naming that file. No label is set (non-goal — issue #26).
*Acceptance:* the FR-010 cap-reached fixture asserts exit code 4, the
escalation file exists, and it lists every surviving open/refused/new-scope
finding by `id` and `clause`.

**FR-012.** A `new_scope: true` finding or decision counts toward FR-010's
round total exactly like any other open item (OD-GSP-CONT-001-001's interim
default, §0.1) — it is tracked and tallied no differently once it exists,
only its own `first_round` on the record differs.
*Acceptance:* a fixture reaching the cap where one of the surviving open
findings has `new_scope: true`: assert the cap still fires (escalation,
not a silent extra round) — proving the exemption is not applied without an
owner decision to that effect.

### 4.3 Fresh review base

| ID | Requirement |
|---|---|
| **FR-013** | `$REVIEW` fetches `origin/<base>` directly, every round. |
| **FR-014** | > N commits behind: fail fast with a rebase hint (default 20). |

**FR-013.** The `review)` block's existing single fetch into `$REVIEW`
(`git -C "$REVIEW" fetch --force origin "pull/$pr/head"`, bin/gsp:2430)
gains a second ref in the same fetch: the base branch name derived from
`$BASELINE_REF` (stripping its `<remote>/` prefix, e.g. `dev` from
`origin/dev`) — `git -C "$REVIEW" fetch --quiet origin "$base_branch"
"pull/$pr/head"`. This runs every round, including when `$REVIEW` already
existed from a prior round (the existing `if [[ ! -d $REVIEW/.git ]]`
guard at bin/gsp:2418 only gates the one-time `clone`, never this fetch).
`$REVIEW`'s `origin/<base>` is current from the real remote directly; it no
longer depends on `$MAIN`'s own last fetch at all.
*Acceptance:* a fixture bare remote with a `dev` branch advanced after
`$REVIEW` was first cloned; a second round's `review)` run asserts
`git -C "$REVIEW" rev-parse origin/dev` matches the remote's current tip,
not the tip at clone time.

**FR-014.** After FR-013's fetch, `review)` computes commits-behind as
`git -C "$REVIEW" rev-list --count HEAD.."origin/$base_branch"` (the PR's
checked-out head against the freshly-fetched base) and fails fast — before
any `goose_run` call, on every round including round 1 — with a rebase hint
when that count exceeds a cap, default 20, overridable by
`GSP_REVIEW_BEHIND_LIMIT`. The hint names the exact commands to run in the
PR's own writable worktree (`gsp checkout <pr>`'s checkout, never `$REVIEW`,
which cannot push — bin/gsp:2428): `git fetch origin <base> && git rebase
origin/<base>`. No automatic rebase is attempted; this stays the PR author's
action, consistent with the working agreement against rewriting history
without being asked.
*Acceptance:* a fixture PR branch 25 commits behind a fixture `dev`
(cap 20): assert `review)` exits non-zero before any `goose_run` call and
the message names the exact rebase command. A second fixture at 15 commits
behind (same cap) asserts the round proceeds normally.

### 4.4 A cap above the default carries a reason (v1.0.2)

| ID | Requirement |
|---|---|
| **FR-015** | Raising the cap needs a stated reason, and is logged. |

**FR-015.** Raising FR-010's cap above its default MUST carry a reason
in the same invocation that raises it: `GSP_CASE_ROUND_CAP=<n>` together
with a non-empty `GSP_CASE_ROUND_CAP_REASON="<text>"`, or the equivalent
CLI pair (`--round-cap <n> --round-cap-reason "<text>"`) on a command
that drives rounds. The two forms carry identical weight; where both are
given the flag wins, exactly as a flag already wins over the environment
in `libexec/gsp-case`'s own cap resolution (`args.cap if args.cap is not
None else os.environ.get(...)`, libexec/gsp-case:604-614).

A raise given without a reason MUST be refused: the command exits
non-zero *before* any `goose_run` call, with a message naming
ENS-WORKFLOW-001 §2.3 and the three-round budget it sets, and stating
that a higher cap needs a stated reason. A missing reason is a
configuration error, handled exactly as a non-numeric cap already is
(bin/gsp:1827) — never a silent fall back to the default, which would
discard the operator's intent without saying so, and never a silent
"cap reached", which would be indistinguishable from a loop that had
honestly run out of budget.

`0` (unlimited) is the largest possible raise and is not exempt: it MUST
carry a reason too. A value at or below the default needs none —
lowering a ceiling needs no justification.

Every accepted raise MUST write exactly one `incidents.log` row, through
the existing `incident()` helper (bin/gsp:115-119), once per invocation
and not once per round: `incident round-cap "<role> pr#<pr>" override
"cap=<n> reason=<text>"`. Kind `round-cap`, subject carrying the role
and the PR, result `override`, detail carrying the cap and the reason —
the same tab-separated shape every other incident uses, and the same way
ENS-GSP-CALIB-001 FR-009 already added a kind of its own (`review`) to
the five `bin/gsp:114` names. A PR whose cap is raised again and again
then shows up as a group in `gsp incidents summary` instead of as lost
scrollback. The reason is recorded as given, subject only to
`incident()`'s existing 400-column cut, never reworded or summarised.

A post-READY AMENDMENT round (ENS-GSP-AMEND-001) on a PR that already
spent three rounds is the case this override exists for, not an
exception to it: AMEND-001 §0.4 keeps an amendment round consuming one
of §2.3's sequence numbers like any other round, so at cap 3 it needs a
reasoned raise. Giving amendment rounds a budget of their own remains
what AMEND-001 §0.4 already calls it — a process change against
ENS-WORKFLOW-001, not this unit's (§5).
*Acceptance:* `GSP_CASE_ROUND_CAP=6` with no reason, against FR-010's
round-4 fixture, asserts a non-zero exit before any `goose_run` call and
a message containing `§2.3`. The same cap with
`GSP_CASE_ROUND_CAP_REASON="owner: release blocker"` asserts the round
proceeds and `incidents.log` gains exactly one row whose kind is
`round-cap`, whose result is `override`, and whose detail contains both
`cap=6` and the reason text; a second round inside that same invocation
asserts no second row. `GSP_CASE_ROUND_CAP=0` with no reason asserts
the same refusal as `6`. `GSP_CASE_ROUND_CAP=2` with no reason asserts
the round is governed by 2 and no row is written. The flag pair asserts
identically to the environment pair, and the two together assert the
flag's value is the one logged.

## 5. Non-goals

No named Goose sessions and no `--resume` — every round stays
`--no-session`; this unit's continuity is in the case file, read back in
by the next cold invocation, not in process/session state (explicit
non-goal in the problem statement; may be revisited later). No owner-state
labels, digest, or resolution workflow for `decisions` entries (FR-006) —
that full machine is issue #26, deliberately out of scope here; this unit
only tracks and surfaces them. No automatic rebase, merge, or history
rewrite when FR-014's commits-behind check fails — it fails fast and hints,
nothing more. No change to `gsp coverage`'s existing text-reparsing
behaviour — it keeps working exactly as today; a future unit may point it
at the case file instead, this one does not require it. No change to
ENS-WORKFLOW-001 §2.3's round-3 `DECIDE` tag, to `stop_if_repeats`'s
existing "nothing new" aggregate check, or to any ENS-GSP-HARD-001 budget
(turn/wall-clock/circuit breaker) — FR-010's cap, now 3, coincides with
§2.3's budget instead of sitting above it, and still replaces none of
them. No automatic raise of that cap, and no raise at all without a
stated reason (FR-015) — nothing in this unit decides on its own that a
PR deserves a fourth round. No separate round budget for post-READY
AMENDMENT rounds: FR-015's reasoned override is the only route past cap
3 for one, and a budget of their own stays a process change against
ENS-WORKFLOW-001 (ENS-GSP-AMEND-001 §0.4). No change to `specloop` or the
spec-authoring loop it drives — this unit is scoped to the PR-
implementation review/fix loop only. No change to `ladder_for`, model
routing, `config.yaml`, `custom_providers/dashscope.json`,
ENS-GSP-TELE-001, or `agabuza/ensans-storefront`'s own workflow definition
(specs/README.md §1, constitution H-06).

## 6. Success metric

**Primary metric: share of PRs needing more than 3 review rounds**, in a
7-day window — issue #33's own stated target, and the one figure the
problem statement's own baseline line names directly.

**Baseline** (window 2026-09-23 00:00 to 2026-09-30 00:00 +02:00, the same
window and source the standing instructions require): verified live against
`$GSP_CACHE/pr*-round*.md` file mtimes on 2026-10-01 — 89 distinct PRs, mean
1.99 rounds/PR, **6 of 89 (6.7%)** needed more than 3 rounds.

**Target:** <= 3% of PRs needing more than 3 rounds, measured the same way,
over a comparable 7-day window after rollout.

**Re-measure command** (reads only `$GSP_CACHE`, no network, no model call;
argument is the window's local-date start, default shown reproduces the
baseline above exactly):

    python3 -c "
    import glob, os, re, sys, datetime
    tz = datetime.timezone(datetime.timedelta(hours=2))
    y, m, d = (int(x) for x in (sys.argv[1] if len(sys.argv) > 1
                                 else '2026-09-23').split('-'))
    start = datetime.datetime(y, m, d, 0, 0, tzinfo=tz).timestamp()
    end = start + 7 * 24 * 3600
    pat = re.compile(r'pr(\d+)-round(\d+)\.md$')
    cache = os.path.expanduser('~/.cache/gsp')
    by_pr = {}
    for f in glob.glob(os.path.join(cache, 'pr*-round*.md')):
        mm = pat.search(f)
        if not mm:
            continue
        mt = os.path.getmtime(f)
        if not (start <= mt < end):
            continue
        pr, r = int(mm.group(1)), int(mm.group(2))
        by_pr[pr] = max(by_pr.get(pr, 0), r)
    n = len(by_pr)
    mean_r = sum(by_pr.values()) / n if n else 0
    over3 = sum(1 for v in by_pr.values() if v > 3)
    pct = 100 * over3 / n if n else 0
    print(f'{n} PRs, mean {mean_r:.2f} rounds/PR, '
          f'{over3}/{n} ({pct:.1f}%) needed >3 rounds')
    " 2026-09-23

Run with no argument (or `2026-09-23`) against the live cache on this host,
this reproduces 89 PRs, mean 1.99, 6/89 (6.7%) exactly, confirming the
source and window before relying on it for the target comparison.

## 7. Acceptance

This specification is satisfied when:

1. Every requirement in §4 has a corresponding case in `tests/continuity`
   (sourced by `tests/run`) exercising the acceptance criterion stated
   above, using fixture caches and fixture `gh` responses — no network
   call that reaches GitHub, no live model call, no dependency on the real
   `$GSP_CACHE`.
2. `bash tests/run` exits 0.
3. Every recipe under `recipes/` still parses as YAML.
4. No line added or modified by the implementing change exceeds 80
   columns.
5. No file's execute mode changes relative to `main` except where a
   requirement explicitly adds a new executable script (`libexec/gsp-case`).
6. `recipes/pr-review.yaml` and `recipes/pr-fix.yaml` have their `version:`
   bumped from the value on `main`.
7. The PR carries no secret, key or token, and `.gitignore` is unchanged or
   only extended, never narrowed.
8. `$GSP_CACHE/case/pr<N>.json` validates against FR-001's schema for every
   fixture in `tests/continuity`, and `gsp clean <pr>` removes it (FR-007).
9. FR-010's round cap fires identically whether driven by `gsp loop`,
   `gsp build`, or two independent manual `gsp review` invocations against
   the same PR (FR-010's second acceptance test) — the cap is per-PR state,
   never per-invocation.
10. The owner has reviewed and accepted, changed, or rejected
    OD-GSP-CONT-001-001, OD-GSP-CONT-001-002 and OD-GSP-CONT-001-003
    before the implementing PR is merged (§0); the PR MAY be opened and
    iterated on beforehand. This specification PR itself is never
    self-merged.
11. A cap raised without a reason is refused before any `goose_run`
    call, with a message naming ENS-WORKFLOW-001 §2.3, and every
    accepted raise leaves exactly one `round-cap`/`override` row in
    `$CACHE/incidents.log` carrying the role, the PR, the cap and the
    reason as given (FR-015).

**History:** see specs/changes/, newest v1.0.2
