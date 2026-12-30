# GSP Review-Loop Continuity — Per-PR Case File and a Fresh Review Base

**Specification ID:** ENS-GSP-CONT-001
**Status:** `Proposed` — binds drafting nothing; owner-directed.
OD-GSP-CONT-001-001 to OD-GSP-CONT-001-004 are accepted; -004 (§0.4,
owner 2026-11-10) keeps `gsp coverage` warning and exiting 0 by default
(FR-019), strict only under `GSP_REFUSAL_STRICT=1`. No §7 item 10
obligation remains outstanding.
**Version:** 1.0.38

## 0. Decisions

Eight policy choices this unit depends on are the owner's call, not the
spec author's. The first two carried an interim default so drafting and
building were not blocked; the third fixes the round cap itself; the
fourth fixes how hard an unevidenced refusal fails; the fifth sizes
FR-022's retry count against the Skeptic's SLIMMER push-back on PR
#263; the sixth narrows the third at the point §4.7's convergence rule
stops a loop, so FR-015's general reasoned-raise and FR-033's own
narrow grant are not two live authorities over the same ground; the
seventh marks FR-030's churn cap and FR-026's scoped-diff limit
provisional, against the Skeptic's SLIMMER ask on this amendment; the
eighth, like the first two, carries an interim default of its own so
that §4.9's delayed-rerun requirements were not blocked on a baseline
they do not yet have. The first seven are accepted: the fourth since
§0.4's 2026-11-10 owner ratification, the fifth as a delegated decision
taking effect on PR #263's own merge (H-07), and the sixth and seventh
the same way, taking effect on this PR's own merge. The eighth is
recorded `proposed` — a drafter's interim default, not yet put to the
owner — and §4.9's own defaults carry it as provisional until the owner
accepts, changes or rejects it. Each is registered as a decision record.

### 0.1 Does a new-scope finding count toward the round cap?

Recorded in `decisions/OD-GSP-CONT-001-001.md`.

### 0.2 Can a reviewer-agent alone close a disputed BLOCKER/MAJOR as `wontfix`?

Recorded in `decisions/OD-GSP-CONT-001-002.md`.

### 0.3 What is the default round cap, and when may it be raised?

Recorded in `decisions/OD-GSP-CONT-001-003.md`.

### 0.4 Does an unevidenced refusal fail `gsp coverage`, or only warn?

Recorded in `decisions/OD-GSP-CONT-001-004.md`.

### 0.5 How often does FR-022 retry, and does `quota` retry at zero wait?

Recorded in `decisions/OD-GSP-CONT-001-005.md`.

### 0.6 Does FR-015's general raise stay available at the convergence stop?

Recorded in `decisions/OD-GSP-CONT-001-006.md`, which supersedes
`OD-GSP-CONT-001-003` in part (H-07).

### 0.7 Are the churn-cap and scoped-diff-limit defaults right?

Recorded in `decisions/OD-GSP-CONT-001-007.md`.

### 0.8 Are GSP_NOTRUN_BACKOFF_BASE/BUDGET's defaults right?

Recorded in `decisions/OD-GSP-CONT-001-008.md`.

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

v1.0.3 adds the other half of that record. A round comment already says
what was taken and what was refused; what it does not say is why anyone
should believe a refusal. ENS-WORKFLOW-001 FR-004a closes a finding only
when it was "explicitly rejected with evidence", so a refusal that cites
nothing leaves the next reviewer with no way to tell a settled finding
from an asserted one — and the rounds that ambiguity costs are the rounds
§4.2's cap is there to ration. §4.5 makes a refusal cite something the
next reviewer can open, and routes the one it cannot to the owner.

## 2. Evidence

- **Every round is a cold start.** `goose run --no-session` at bin/gsp:3444,
  3456, 3463 (the review and fix invocations); zero occurrences of `--resume`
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
  (`requirement: required`, line 22-25) is filled at bin/gsp:9620 with
  `--params findings="$(cat "$ff")"` — the whole round's markdown, every
  round.
- **The per-PR case file the recipes already expect does not exist.**
  `recipes/pr-review.yaml:153-157` and `recipes/pr-fix.yaml:36-44` both declare
  a `case_file` parameter (pr-fix.yaml even carries a "CONTINUATION
  CONTRACT" instruction block for it, lines 67-76); bin/gsp:2503 reads
  `$CACHE/pr$pr.case` for the reviewer call only — `[[ -r $case_file ]] ||
  case_file="none"` — but no function, command, or test anywhere in this
  repo ever writes that file. **The fixer invocation (bin/gsp:2629-2631)
  does not pass `--params case_file=...` at all**, despite the recipe
  declaring and depending on it. `gsp clean <pr>` (bin/gsp:12262-12342) deletes
  round files and the review lock but has no knowledge of a case file either.
- **The round cap that exists today is per-invocation, not per-PR.** Four
  separate loop drivers (`build`, `define`, `specpr`/`specnew` family,
  `loop`) each default a local `max=${n:-3}` (bin/gsp:9825, 9949, 10034,
  10830, 11101, 12733) and, on exhausting it, only print "hit the $max-round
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
  §2.3 budgets three rounds per PR and `bin/gsp:4092`'s own comment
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
  by unrelated commands (`gsp integrate`, bin/gsp:9782) that the review path
  never calls. Confirmed by issue #38 (R29): "Review clones take origin/dev
  from the local dev branch; when it is stale, reviewers flag already-merged
  work or miss sibling changes, which adds rounds."
- **A proven, deterministic text-matching heuristic for "is this the same
  finding" already exists and is unused for identity.** `stop_if_repeats()`
  (bin/gsp:4482-4511) parses `### F<n> - SEVERITY - title` lines, builds a
  stop-word-filtered token set per title, and treats two findings as the
  same when their Jaccard overlap is `>= 0.4` (bin/gsp:4489-4504) — today
  only to decide whether a whole round found "nothing new," never to assign
  a persistent id to one finding.
- **The fixer's round-comment disposition format is already a four-value
  enum, ready to be read structurally.** `recipes/pr-fix.yaml:228-238`:
  `F<n> - taken - ...` / `refused - ...` / `accepted - ...` / `owner - ...`.
  `gsp coverage` (bin/gsp:1955-2004) already fetches this comment from
  GitHub (`gh pr view --json comments`) and checks every `F<n>` is
  *mentioned*, but it never extracts *which* disposition word a finding
  got — the information exists on the PR, nothing local persists it.
- **A refusal's reason is unconstrained prose, and the next reviewer is
  told to read it as settled.** `recipes/pr-fix.yaml:171` accepts
  `F<n> - refused - <one-sentence reason>` with no further condition on
  the reason, and `recipes/spec-author.yaml:165`'s one-line form
  (`F<n> - taken|refused|accepted|owner - <one clause>`) accepts the
  same. Both recipes do ask for evidence one step earlier, in prose —
  pr-fix.yaml:173 ("BLOCKER / MAJOR: fix, or refuse with evidence"),
  spec-author.yaml:140-141 ("BLOCKER/MAJOR - take or refuse with
  evidence") — and nothing anywhere checks that the posted line
  delivered any. The reviewer side then reads the word alone as a
  closed finding: `recipes/pr-review.yaml:239-240` ("A finding already
  answered, or refused with evidence, is not a new finding. Reopening
  one requires naming the round and why its answer fails") and
  `recipes/spec-review.yaml:191-192` ("Answered or
  refused-with-evidence findings are closed"). Neither says what an
  *unevidenced* refusal is, so a reviewer who cannot find the evidence
  chooses between re-raising a finding the rules may call closed and
  dropping one nobody answered — and the rounds that choice costs are
  the rounds §4.2's cap exists to ration. ENS-WORKFLOW-001 FR-004a is
  the clause both reviewer sentences implement, and it conditions
  closure on evidence, not on the word.
- **Both readers of a disposition stop at the word.** `gsp coverage`,
  now at bin/gsp:8048-8144 (the bullet above cites its
  pre-implementation location), extracts ids with
  `grep -oE '\bF[0-9]+\b'` (bin/gsp:8074) and checks only that each
  raised id appears; its own failure note already says "Each must be
  taken or refused WITH A REASON" (bin/gsp:8127) while the code reads
  no reason at all. `libexec/gsp-case`'s `RE_DISPOSITION`
  (libexec/gsp-case:106-108) captures the id and the disposition word and
  discards the rest of the line; `apply_dispositions`
  (libexec/gsp-case:605-620) turns `refused` into `status: "refused"`
  on that word alone. `unsettled()` (libexec/gsp-case:771-784) then
  keeps every status but `wontfix`, so a refused id is handed to the
  next round's reviewer (FR-008) and escalated at the cap (FR-011)
  carrying no record of why it was refused. The machinery this unit
  already shipped widens the gap this amendment closes.
- **A checkable form for this exists, in use outside this repository.**
  The EGM corpus's `skills/egm-resolve/SKILL.md` Step 2 conditions a
  contest on evidence the reviewer could read ("A contest must be
  checkable. 'This was intentional' is not evidence"), routes the
  uncheckable case to the user rather than to a fix, and carries four
  further rules FR-016 borrows: "You wrote the document under review. A
  wish to contest is not evidence that the reviewer is wrong", "Do not
  contest a comprehension gap", "Do not change a severity", "Do not add
  context only to satisfy a reviewer". That corpus is not installed
  here and is not a dependency of anything in it; only the technique
  travels, into `recipes/` instruction text, with this workflow's
  `owner` disposition in the role EGM's ESCALATE category plays.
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
- **Re-measured, not re-typed: the no-verdict rate has no post-#260 sample
  yet (v1.0.6).** #258 and #260 merged 2026-12-15T22:50:06Z
  (`gh pr view 260 --repo agabuza/goose-config --json mergedAt`). Filtering
  this host's own `$GSP_CACHE/fallback.log` for `pr-review` rows after that
  instant, measured 2026-12-16 ~23:50 +01:00:

      python3 -c "
      import datetime
      cutoff = datetime.datetime.fromisoformat('2026-12-15T22:50:06+01:00')
      n = ok = 0
      with open('$GSP_CACHE/fallback.log') as f:
          for line in f:
              p = line.rstrip('\n').split('\t')
              if len(p) < 4 or p[1] != 'pr-review':
                  continue
              try:
                  t = datetime.datetime.fromisoformat(p[0])
              except ValueError:
                  continue
              if t <= cutoff:
                  continue
              n += 1
              ok += p[3] == 'ok'
      print(f'{n} pr-review call(s) since #260, {ok} ok')
      "

  finds **0 pr-review calls since #260** — the only lane activity in that
  window is three `skeptic` runs. The pre-fix baseline this amendment's own
  brief states (63%/48% `ok` on goose-config/storefront, 45/111 no-verdict
  failures, 50 timeouts on goose-config, 47 of the last 400 captures
  rejected only for a missing `schema_version`, four weeks to 2026-12-15)
  is therefore still the only figure there is; it is carried forward
  un-re-verified, as the point of comparison for the re-measure command
  above once review traffic resumes, not as a number this unit re-proves.
  This also bounds this unit's own scope (§3): with no fresh no-verdict
  sample to characterise, the work below consolidates and names the
  machinery that already exists rather than widening to chase a number
  that cannot yet be measured.
- **`classify_out`'s nine terminal classes already exist and are already
  discarded at the one boundary that matters.** `classify_out`
  (bin/gsp:1942-2078) returns exactly one of `ok`, `timeout`,
  `action_limit`, `quota`, `context`, `auth`, `transient`, `local`, `fail`
  for every attempt, and every attempt's class is already written to
  `fallback.log` (confirmed live above). But `goose_run`'s own return
  value, once every rung in the ladder is exhausted, collapses all of
  that but two classes into one bare `return 1` ("every rung for
  '$recipe' failed", bin/gsp:3882-3883) — only `local` and the
  answered-nothing case get their own sentinel (`GOOSE_LOCAL_RC=126`,
  `GOOSE_EMPTY_RC=125`, bin/gsp:2717/2724). The class survives in the log
  a human can `grep`; it does not survive to the caller that would need
  it to decide anything automatically.
- **The one no-verdict exit code that exists is wired to one of its three
  call sites, not all three.** ENS-GSP-VERD-001 FR-011's `die5`
  (exit 5, bin/gsp:166) names "the reviewer produced no valid verdict
  JSON" when `pr-review`'s schema-validated capture has no JSON matching
  the schema (bin/gsp:9079-9086). Two screens later, the textually
  identical condition on the markdown-only verdict path (the amendment
  recipes, which carry no `response.json_schema`) exits through the
  generic `die` — exit 1 — instead (bin/gsp:9116-9124): the same failure,
  two different codes, because only one of the two call sites was ever
  given FR-011's own one. `fix)`'s `goose_run pr-fix --post-ref`
  (bin/gsp:9615) has neither: when every rung fails LADR-001 FR-004's
  `push` post-condition, `goose_run` returns its bare `1` and `fix)` exits
  through it under `set -euo pipefail` with no distinct code at all - a
  spent ladder on the fixer is, by exit code alone, indistinguishable from
  a bad PR number.
- **The round-counting floor already excludes a no-verdict attempt from the
  cap, for the one call site that reaches it.** `next_round`
  (bin/gsp:4432-4451) counts only `$CACHE/pr<N>-round<R>.md` files and
  GitHub-posted rounds; both no-verdict paths above write `.failed.log`
  instead of `.md` and post nothing, so `case_rounds_done` never sees
  them and FR-010's cap is not spent by one. What is missing is not the
  non-counting (it already happens) but everything downstream of it: both
  messages end "Re-run the same command when the upstream recovers"
  (bin/gsp:9086, 9124) — a manual instruction, never an automatic bounded
  retry, and `fix)`'s push-post-condition gap above is not even recorded
  this well.
- **That manual instruction already costs real rounds on an ordinary
  working day, on every command that reaches it.** Issue #382's own
  account, carried here as the issue's own figure and not independently
  re-verified against this host's `incidents.log` (the same "carried
  forward, not re-proven" treatment this document already gives an
  imported figure it cannot re-measure itself, e.g. the 2026-10-18
  retro's token estimate above): on 2026-12-27 the incident log of one
  working day carried 17 `timeout` rows and 10 `not-run` rounds, each of
  those chains staying stopped — on `gsp loop`, `gsp specloop` and `gsp
  build` alike, every one of which "ends the same way" as a bare
  `review`/`fix` does, since none of the three calls `review`/`fix`
  through anything but this same exit — until it was restarted by hand
  with the same command. FR-021 and FR-022 already bound and automate
  the in-round, same-rung side of a transient failure; nothing today
  bounds or automates the chain-level side once those in-round attempts
  are themselves spent.
- **No stage of a review round checks, before posting, whether the PR's
  head moved while the round was running.** `review)`'s only read of the
  PR's head after the model call (`current_head "$pr"`, bin/gsp:9168)
  happens after `goose_run` has already returned, and is used to label
  the posted marker (`<!-- gsp:reviewed round=%s head=%s -->`,
  bin/gsp:9169) and to gate the READY ack - never to compare against the
  head the review clone was actually synced to before the model ran. A
  push landing on the PR while a multi-minute round is in flight is
  posted, and acknowledged, as if it reviewed the new head, when the
  model only ever read the old tree. `stale_review_guard`
  (bin/gsp:4069-4090) catches the *symmetric* case — a stale POSTED
  review being consumed later by `fix`/`ready`/`skeptic` — and has no
  counterpart that protects the posting moment itself.
- **A named-phase checkpoint is already an accepted pattern on this exact
  loop family, just not a shared one.** `specloop` persists a two-value
  `phase` (`author`/`review`) in `$CACHE/specloop-pr$pr.state`
  (bin/gsp:12500-12508) across invocations, and both of its own "no
  artifact" failures — "the reviewer died mid-run" and "the spec author
  made no commit" (bin/gsp:12624, 12692) — route through the same
  `halt()` (exit 2) that its setup failures (a busy lock, a bad
  checkpoint, the wrong PR) already use. `specloop` is kept out of this
  document's review/fix mechanics by its own existing scope line (§5);
  its two halts are named directly in FR-025's table as existing
  behaviour this unit documents, not changes.
- **`specloop`'s own CLI never reaches `round_cap_args`, though FR-015
  already says it should (v1.0.25, issue #179).** `specloop)`'s own
  argument loop (bin/gsp:12996-13006) recognises only `--reopen`; every
  other token, including `--round-cap` and `--round-cap-grant`, falls
  through to its catch-all (`*) sl_args+=("$1"); shift ;;`,
  bin/gsp:13003) and reaches the `[[ $# -eq 1 ]] || die "usage: ..."`
  check two lines later (bin/gsp:13008) before `case_round_cap`
  (bin/gsp:5939-5990) — the function that enforces the cap, and whose
  `case_round_cap_grant` (bin/gsp:5914-5937) reads
  `GSP_CASE_ROUND_CAP_GRANT` — ever runs, exactly the usage error issue
  #179 reports. The only route that reaches it
  today is exporting the environment pair around the `specloop` launch.
  `specloop`'s own usage text, both the top-level map entry
  (bin/gsp:200-201) and the arm's own `die` message
  (bin/gsp:13008-13014), also never names the flag pair `loop`'s own
  usage text does (bin/gsp:197-199), so an operator reading either
  finds no hint the pair exists for this command.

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

Also in scope, added by v1.0.3 (§4.5): a `refusals` subcommand on
`libexec/gsp-case`, the `coverage)` case block in `bin/gsp` that calls
it, and the refusal instructions in `recipes/pr-fix.yaml`,
`recipes/spec-author.yaml`, `recipes/pr-review.yaml` and
`recipes/spec-review.yaml`. The clause applied is ENS-WORKFLOW-001
FR-004a, which already conditions a finding's closure on evidence; its
§3.2 round-comment grammar (`F<n> - taken|refused|accepted|owner`) is
unchanged, no fifth disposition word is added, and no obligation of
ENS-WORKFLOW-001 is redefined — H-06 holds and no amendment to that
document is proposed here. The embedded verdict schema
(ENS-GSP-VERD-001) is untouched in both reviewer recipes, and the case
file's FR-001 schema gains no field.

Also in scope, added by v1.0.6 (§4.6): naming the run states a
`review`/`fix` round already passes through, implicitly, as one
vocabulary (QUEUED/RUNNING/VERDICT/NOT_RUN/SUPERSEDED); `goose_run`'s
return path at its ladder-exhaustion branch (bin/gsp:3882-3883), which
gains one new sentinel alongside `GOOSE_LOCAL_RC`/`GOOSE_EMPTY_RC`; the
two no-verdict call sites in `review)` (bin/gsp:9079-9086,
9116-9124) and the equivalent gap in `fix)` (bin/gsp:9615), unified
onto one exit code; a supersession check in `review)` immediately
before `post_review` is called; and a documented exit-code table for
`loop`, `specloop`, `review` and `fix`. Reused without change: the nine
`classify_out` classes themselves (ENS-GSP-LADR-001's own), the verdict
schema (ENS-GSP-VERD-001's own), and FR-010's round cap and its
default. `specloop`'s own `goose_run` calls and its `halt()`
convention are out of scope, consistent with this document's existing
line keeping the spec-authoring loop out of these mechanics (§5); its
two no-artifact halts are documented, not changed, by FR-025's table.

Also in scope, added by v1.0.8 (§4.7): one new top-level `deferred`
array on the FR-001 case file; the round>=2 input contract's own
extension in `recipes/pr-review.yaml` to carry the fix diff and an
ADDRESSED/NOT-ADDRESSED instruction; a severity-contest instruction
(reusing FR-018's four evidence forms) in `recipes/pr-fix.yaml` and
`recipes/spec-author.yaml`; churn detection and the churn-round cap in
`libexec/gsp-case`; the `gsp case <pr>` rendering and the READY
comment's own text, both already this unit's surfaces (FR-032); and
FR-025's code-4 row, extended to name the churn cap alongside the
round cap. This is the data half of the deferred ledger. Where the
ledger is also shown is a question of two specifications, not one:
`gsp case`'s own CLI rendering and the PR's READY comment are
ENS-GSP-CONT-001's (this document's) existing surfaces and are touched
here; the cockpit's mission-control display of a PR's case state is
ENS-GSP-COCKPIT-001's own (v1.2.0, 44-row surface) and is **not**
touched, required, or assumed by this amendment — showing the ledger
there, if wanted, is a COCKPIT-001 change the owner would order
separately. The disposition grammar (ENS-WORKFLOW-001 §3.2) gains no
new word, the verdict schema (ENS-GSP-VERD-001) is untouched, and no
file under `agabuza/ensans-storefront` is touched (H-06).

Also in scope, added by v1.0.29 (§4.9): a delayed, bounded,
growing-interval re-run of a round that would otherwise resolve NOT_RUN
(FR-020, FR-024) on the `timeout` or `transient` class alone, hooked
at the review) arm's ladder-exhaustion round_not_run call and the
fix) arm's own — the two call sites where classify_out's own class is
ever the live value each receives — immediately before the exit
FR-025's code 5 would otherwise take; three new
`GSP_NOTRUN_BACKOFF_*` variables in the `gsp --help` env block,
alongside `GSP_NOTRUN_RETRIES` (§4.6). `loop`, `specloop` and `build` gain no
call of their own — they drive `review`/`fix`, which gate themselves,
the same pattern FR-010's lane gate and FR-015's cap check already
follow (§4.2, §4.4). Out of
scope, named directly because the brief's own "What happens today"
section names it as a sibling behaviour a separate specification owns:
`wait_for_provider`'s existing wait for quota (ENS-GSP-QUOTA-001's own)
and FR-022's own in-round, same-rung immediate retry — both unchanged; a
`quota`-classed NOT_RUN exhaustion is never retried by §4.9 under any
`GSP_WAIT_MAX` value, only by the mechanism that already owns it
(FR-037). Detecting a hung stream earlier and a dispatcher that
restarts dead lanes are issues #334 and #383, left untouched. In-round
retry counts (FR-022's own `GSP_NOTRUN_RETRIES`) and the quota wait are
not changed; no existing requirement is reworded beyond the
cross-references FR-037 and FR-039 add.

Also in scope, added by v1.0.36 (§4.10): no new module and no new CLI surface.
`review)`'s own existing refusal path (FR-010/FR-011) defers refusal for the one
case FR-040 states: it syncs the review clone and calls ENS-GSP-AMEND-001's own
plan (`libexec/gsp-amendment --plan --repo-dir`, the same call that document's
own FR-004 integration already makes, not a second one) before deciding;
`gsp-case build`'s output gains one new top-level array, `uncounted_rounds`
(FR-040); the convergence-stop park check (FR-011/FR-031) gains the one
READY-scoped, deferred-alone narrowing FR-041 states. No change to
ENS-GSP-AMEND-001 itself (its FR-001 to FR-008 are cited, never amended) and no
companion amendment to it — this unit only reads `decision` and `lines`, the
plan's own existing output, and writes nothing back into AMEND-001's own
incident row or case data. No new `GSP_*` variable and no new owner decision
record: FR-043's own bound on consecutive uncounted rounds reuses FR-010's
existing round-cap value exactly, rather than a second limit of its own.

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
         "new_scope": false, "question": "...", "where": "bin/gsp:95"}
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
already makes, bin/gsp:8066-8083) — no `goose run`, no model, same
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
`stop_if_repeats()` already does at bin/gsp:4489-4504) have a Jaccard overlap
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
round-local `F<n>` (recipes/pr-fix.yaml:231-234), mapped onto FR-003's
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
(bin/gsp:4033-4036) already computes from the posted review) — the case
file becomes a second reader of an existing fact, not a new source of it.
`gsp clean <pr>` (bin/gsp:12262-12342) additionally removes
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

**FR-009.** `bin/gsp:9615-9618`'s `goose_run pr-fix` call adds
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
total rounds (via `next_round()`'s existing counting, bin/gsp:4432-4471) and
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
`is_decide` already builds (bin/gsp:4092-4122, 4209) is the signal that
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
local-artifact style, bin/gsp:4209-4233 — no new PR-posting behaviour is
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
guard at bin/gsp:7567 only gates the one-time `clone`, never this fetch).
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
which cannot push — bin/gsp:7587): `git fetch origin <base> && git rebase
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
that drives rounds — `specloop` included, through the same
`round_cap_args`
`review`/`build`/`build-pr`/`feature`/`loop` already call
(bin/gsp:9050, 10431, 10512, 11582, 13281; issue #179). The two forms
carry identical weight; where both are given the flag wins, exactly as a
flag already wins over the environment in `libexec/gsp-case`'s own cap
resolution (`args.cap if args.cap is not None else
os.environ.get(...)`, libexec/gsp-case:604-614).

**Closed by v1.0.25, for `specloop`'s own CLI (issue #179).** The flag
pair reaches `specloop` through the same `round_cap_args` function
this requirement already names (bin/gsp:5825-5847): `specloop`'s own
argument loop (bin/gsp:12996-13006) is followed by the call, after its
`--reopen` pass and before its `need_pr`/usage check, exactly as
`loop)` orders the two (bin/gsp:13279-13281), so `--round-cap`/
`--round-cap-reason` are stripped and exported the same way for every
caller rather than reaching `specloop`'s own catch-all. `specloop`'s
own usage text — the top-level usage map entry (bin/gsp:200-201) and
the arm's own usage-error text (bin/gsp:13008-13014) alike — names the
pair exactly as `loop`'s own usage text already does (bin/gsp:197-199),
so an operator reading either one, not only this specification, finds
the flag documented.

**Narrowed by v1.0.8, at one specific point only.** This general path
stays available for a raise requested *before* FR-010's cap (or
FR-030's churn cap) is actually reached. Once a PR is AT that stop —
the moment §4.7's convergence rule parks it (FR-031) — this general,
any-stated-reason path is retired for that PR's round cap; the only
raise available there is FR-033's own narrow grant. OD-GSP-CONT-001-006
(§0.6) supersedes OD-GSP-CONT-001-003 in part to record this; FR-010's
default of 3 and this paragraph's reason-and-incident-row mechanism
are otherwise unchanged by it, including for a raise requested ahead of
the stop.

A raise given without a reason MUST be refused: the command exits
non-zero *before* any `goose_run` call, with a message naming
ENS-WORKFLOW-001 §2.3 and the three-round budget it sets, and stating
that a higher cap needs a stated reason. A missing reason is a
configuration error, handled exactly as a non-numeric cap already is
(bin/gsp:5649) — never a silent fall back to the default, which would
discard the operator's intent without saying so, and never a silent
"cap reached", which would be indistinguishable from a loop that had
honestly run out of budget.

`0` (unlimited) is the largest possible raise and is not exempt: it MUST
carry a reason too. A value at or below the default needs none —
lowering a ceiling needs no justification.

Every accepted raise MUST write exactly one `incidents.log` row, through
the existing `incident()` helper (bin/gsp:390-398), once per invocation
and not once per round: `incident round-cap "<role> pr#<pr>" override
"cap=<n> reason=<text>"`. "Invocation" here binds to whichever process
actually calls `case_round_cap` and holds the exported sentinel
(`GSP_ROUND_CAP_LOGGED`, bin/gsp:5892-5901): for `review`, `build`,
`build-pr`, `feature` and `loop`, that process is the command the
operator typed, so the rule is one row for the whole command.
`specloop` never calls `case_round_cap` itself (§5) and instead spawns
a fresh `review` grandchild each iteration (bin/gsp:13160 ->
bin/gsp:11986 -> bin/gsp:9089), so for `specloop` the rule binds per
grandchild invocation instead: a multi-round `specloop` run
legitimately writes one row per round, each filed under `review
pr#<pr>` — the grandchild's own subject — not under `specloop pr#<pr>`.
Kind `round-cap`, subject carrying the role
and the PR, result `override`, detail carrying the cap and the reason —
the same tab-separated shape every other incident uses, and the same way
ENS-GSP-CALIB-001 FR-009 already added a kind of its own (`review`) to
the five `bin/gsp:386` names. A PR whose cap is raised again and again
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

**Narrowed by v1.0.36, for the `lines=0` case only.** FR-040 (§4.10)
takes one round out of this paragraph's own rule: a post-READY
AMENDMENT round whose own plan reports `lines=0` is not a round this
override exists for, because it is not counted against the cap at all.
Every amendment round whose plan reports `lines` above 0 is unaffected
and still needs this paragraph's reasoned raise (or FR-033's own grant,
once FR-031's stop is reached) exactly as stated above.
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
flag's value is the one logged. `specloop --round-cap 6` with no
`--round-cap-reason` asserts the same refusal, before any `goose_run`
call — `round_cap_args`'s own validation runs in `specloop`'s own
process, ahead of any `review` grandchild. `specloop --round-cap 6
--round-cap-reason "owner: release blocker"` against a fixture that
runs two author iterations inside one invocation asserts both rounds
proceed and `incidents.log` gains two `round-cap`/`override` rows —
one per `review` grandchild round, each filed under `review pr#<pr>`,
not the single `specloop pr#<pr>` row the `loop` case above leaves —
proving `round_cap_args` governs `specloop`'s success path
identically, not only its refusal path, at the per-grandchild-
invocation scope this requirement now states. A `gsp specloop --help`
fixture (`subcmd_help`, bin/gsp:12984, which prints the map entry at
bin/gsp:200-201) and a `gsp specloop <valid-pr> <extra-arg>` fixture
(which reaches the arm's own `die` at bin/gsp:13008, where an invalid
PR argument would stop one line earlier at `need_pr`, bin/gsp:13007)
each assert the printed text names `--round-cap <n>
--round-cap-reason "<text>"` and `--round-cap-grant <n>
--round-cap-grant-reason "<text>"`, the two pairs §5 requires on both
surfaces.

### 4.5 A refusal cites evidence (v1.0.3)

| ID | Requirement |
|---|---|
| **FR-016** | A refused line carries evidence, or it is an `owner` line. |
| **FR-017** | An unevidenced refusal reopens once, naming the round. |
| **FR-018** | `gsp-case refusals` splits refused ids by evidence. |
| **FR-019** | `gsp coverage` names them: warn by default, strict on ask. |

**FR-016.** `recipes/pr-fix.yaml` (METHOD step 1's severity
instructions, lines 141-150, and step 6's line shapes, lines 167-177)
and `recipes/spec-author.yaml` (the round >= 2 block, lines 148-161)
MUST instruct that a `refused` line's reason carries at least one piece
of evidence the next reviewer can open, in one of FR-018's four forms: a
`path:line`, a requirement id (`<DOC-ID> FR-nnn` or a bare `FR-nnn`), a
decision id (`OD-...`, `DEC-...`), or a section reference
(`<doc-id> §x.y`, or a bare `§x.y` in the document the PR body names).
A refusal that cannot carry one MUST be written as
`F<n> - owner - <question> - default kept` instead — the disposition
that already exists for a question neither role may settle
(pr-fix.yaml:183-184, spec-author.yaml:147-149) — never as an
unevidenced `refused`, and never as silence.

Five rules borrowed from EGM's `egm-resolve` Step 2 (§2) are added as
instructions to both recipes, in the fixer's and the author's own terms:

1. A refusal must be checkable. "It was intentional" is not evidence.
   Cite a file and symbol, or a recorded decision. Where the evidence is
   real but lives outside every file the reviewer can open, that is an
   `owner` line, not a refusal.
2. You wrote the work under review. A wish to refuse is not evidence
   that the reviewer is wrong.
3. Do not refuse a comprehension gap. If a fresh reader could not follow
   the document or the code, what is missing is context, and the finding
   is taken.
4. Do not change a severity by refusing. A refusal disposes of a finding
   at the severity the reviewer gave it; re-grading a BLOCKER as
   advisory is not a refusal. How a BLOCKER/MAJOR reaches `wontfix` is
   OD-GSP-CONT-001-002's answer (§0.2) and only the next reviewer's
   acceptance does it.
5. Do not add context only to satisfy a reviewer. Add it when a human
   reader needs it; where only a zero-context reviewer would, record an
   `owner` line, not a document edit.

Instructions only: no recipe parameter is added or removed, no schema
field changes, no disposition word is added, and both recipes bump their
`version:` (H-03).
*Acceptance:* a `tests/continuity` case greps both recipes for the
evidence condition, for the `owner`-instead-of-refusal fallback, and for
all five rules, and asserts both files' `version:` differs from the
value on `main`.

**FR-017.** `recipes/pr-review.yaml:239-240` and
`recipes/spec-review.yaml:191-192` — the two places a reviewer is told a
refused finding is closed — MUST add that a refusal with no evidence is
not "rejected with evidence" in ENS-WORKFLOW-001 FR-004a's sense, and
that the reviewer MAY reopen it once, naming the round it was refused in
and the fact that the refusal cited nothing openable. A reopened finding
is an ordinary finding of the same severity in that round's output: no
new severity, no new field, no entry outside `findings[]`, and FR-003's
matcher reuses its existing stable id as it does for any re-raise.
Reopening the same id a second time on this ground is not permitted — a
refusal answered the second time with evidence is closed, and one
answered again without it is what FR-019's strict mode, FR-011's
escalation and the owner are for, not a third round of the same
argument.

The embedded verdict schema (ENS-GSP-VERD-001) is untouched: a reopened
finding travels in the `findings[]` array that schema already defines,
with the clause and location every finding already carries.
*Acceptance:* a `tests/continuity` case greps both reviewer recipes for
the FR-004a sentence and the reopen-once limit, asserts each file's
`version:` moved off the value on `main`, and asserts each file's
`response.json_schema` block is byte-identical to the one on `main`.

**FR-018.** `libexec/gsp-case refusals <file|->` reads one round comment
(a path, or `-` for stdin), parses its disposition lines with the
`RE_DISPOSITION` pattern the module already carries
(libexec/gsp-case:106-108), and prints every `refused` id split into two
sets: the ids whose line carries evidence, and the ids whose line does
not. H-02: the detection is Python, in the module that already parses
this comment; `bin/gsp` plumbs the text in and reads the ids out.

A refused line carries evidence when the text after its disposition word
matches at least one of:

| Form | Example |
|---|---|
| `path:line` | `bin/gsp:4538`, `libexec/gsp-case:73` |
| requirement id | `FR-004a`, `ENS-WORKFLOW-001 FR-004a` |
| decision id | `OD-GSP-CONT-001-002`, any `DEC-<id>` |
| section ref | `§2.3`, `ENS-GSP-CONT-001 §4.2` |

A `path:line` is a path bearing a `/` or a dotted extension, then `:`
and a line number — the exact shape `pr-review.yaml`'s own "anything
without a `path:line`" rule (recipes/pr-review.yaml:247) already makes
every finding carry, so a refusal is held to the standard the finding it
answers was. A requirement id is `FR-` and digits with an optional
trailing letter, so FR-004a matches. A decision id is `OD-` or `DEC-`
followed by the record's own characters. A section reference is `§` and
a digit, with or without a preceding document id, because a round
comment sits on a PR whose body already names the document under review.

Lines whose disposition is `taken`, `accepted` or `owner` are never
examined and never reported: a `taken` line's `path:line` records where
the fix landed rather than an argument, `accepted` is already terminal
for advisory findings (FR-004), and `owner` is precisely the outcome
FR-016 directs an unevidenced refusal to. Output is one line per set,
ids in ascending numeric order; the exit status is 0 whenever the
comment parsed at all, so the policy choice stays with FR-019's caller
and OD-GSP-CONT-001-004, not with this command.

The check is syntactic, and that is why FR-019's default warns rather
than fails: this command can tell that a refusal cites something
openable, never that the citation supports the refusal. Judging that
stays the next reviewer's job (FR-017).
*Acceptance:* one case per row of the table above asserts the id lands
in the evidenced set — `F1 - refused - already handled at
bin/gsp:4538`, `F2 - refused - FR-004a reads the comment, not the
commit`, `F3 - refused - settled by OD-GSP-CONT-001-002`,
`F4 - refused - §2.3 budgets three rounds`. A prose-only line
(`F5 - refused - this was intentional and the reviewer misread it`)
asserts the id lands in the unevidenced set. A comment whose lines are
all `taken`, `accepted` or `owner` asserts both sets are empty, and a
`taken` line carrying a `path:line` asserts it is not reported at all.
Reading the same comment from a file and from stdin asserts identical
output.

**FR-019.** `gsp coverage <pr> [round]` (bin/gsp:8048-8144), which
already holds the round comment in `$body`, pipes it to FR-018's command
and, when any refused id comes back unevidenced, prints
`UNEVIDENCED REFUSAL(S): F<n> ...` followed by one line naming
ENS-WORKFLOW-001 FR-004a and the two ways out: add evidence, or change
the line to `owner`. The existing unaccounted-finding check runs first
and keeps its exit 2 (bin/gsp:3854-3863) — a finding nobody answered at
all is the more serious failure — and a comment that fails both reports
both but exits for the first.

By default, which is OD-GSP-CONT-001-004's drafted default (§0.4), the
report is a warning and `gsp coverage` still exits 0, so no loop, gate,
recipe or operator wrapper changes behaviour on the day this ships. With
`GSP_REFUSAL_STRICT=1`, an unevidenced refusal exits 2 exactly as an
unaccounted finding does; the message is the same either way. The
variable is read once, in `coverage)`, and any value other than `1`
leaves the default in force.

Every invocation that reports at least one unevidenced refusal writes
exactly one `incidents.log` row through the existing `incident()` helper
(bin/gsp:390-398): `incident refusal "pr#<pr> round <r>" <warn|strict>
"F<n> F<n> ..."`. Kind `refusal` joins `review` (ENS-GSP-CALIB-001
FR-009) and `round-cap` (FR-015) as a kind a later unit added of its
own, and bin/gsp:386-388's comment naming that set is extended with it.
Without that row OD-GSP-CONT-001-004's revisit condition — two weeks of
real round comments with no false positive — has nothing to read; with
it the owner reads `gsp incidents`, and flips the default or does not
(§6).
*Acceptance:* a fixture round file and a fixture `gh` round comment
whose `F2` is refused with prose only: `gsp coverage` prints
`UNEVIDENCED REFUSAL(S): F2`, exits 0, and leaves exactly one
`refusal`/`warn` row in `$CACHE/incidents.log` naming `F2`. The same
fixture with `GSP_REFUSAL_STRICT=1` exits 2 and writes a `strict` row. A
fixture whose every refusal is evidenced prints no such line, writes no
row, and exits 0 under both settings. A fixture that is both missing a
finding and carrying an unevidenced refusal exits 2 with the
unaccounted-finding message present.

### 4.6 Review-run states and exit codes (v1.0.6)

| ID | Requirement |
|---|---|
| **FR-020** | Five named run states; each phase carries a stated bound. |
| **FR-021** | `goose_run`'s return distinguishes a NOT_RUN-eligible class. |
| **FR-022** | A bounded automatic retry; never a round of FR-010's cap. |
| **FR-023** | A round whose head moved while it ran is SUPERSEDED. |
| **FR-024** | One shared NOT_RUN disposition, `review` and `fix` alike. |
| **FR-025** | One exit-code list for `loop`/`specloop`/`review`/`fix`. |

**FR-020.** A `review`/`fix` round is, at every instant, in exactly one of
five named states — naming what §2's evidence shows already exists,
not a new state machine:

- **QUEUED.** A round number is reserved (`case_round_cap` passed,
  FR-010) but no `goose_run` attempt for it has yet started, including
  any time spent parked in `wait_for_provider` waiting out a quota
  window. Bound: `GSP_WAIT_MAX` for the park — unchanged, and
  unchanged includes its two different effective defaults: 1800s
  under `loop`/`specloop`, which export it (bin/gsp:12717, 12453),
  and 0 (no park at all) under a bare `review`/`fix`, which do not,
  so `goose_run` resolves `${GSP_WAIT_MAX:-0}` (bin/gsp:3168, `gsp
  help`:11554). The cap check itself is instant, never a wait.
- **RUNNING.** `goose_run` has started at least one rung and has not
  yet returned. Bound: each rung's own `timeout_for` budget (unchanged)
  times `GSP_RETRIES` same-rung attempts (default 2, unchanged) times
  the number of rungs in the ladder — the existing bound, named here
  rather than re-derived.
- **VERDICT.** `goose_run` returned `ok` and the round's capture carries
  a schema-valid (or, on the markdown-only path, a `## Verdict`-headed)
  verdict; `$out` is written. The only state `post_review` is ever
  called for and the only state FR-010's cap counts (unchanged — this
  is `next_round`'s existing `.md`-file count, §2).
- **NOT_RUN.** `goose_run` exhausted its ladder on a class FR-022 marks
  retryable, or returned `ok` but the capture carried no verdict, and
  FR-022's bounded retry is also exhausted. Carries the failure class
  by name (one of `classify_out`'s nine, unchanged). Never posted,
  never counted toward FR-010's cap (already true today for the one
  call site that reaches it, §2; FR-024 makes it true for all three).
  Bound: FR-022's own retry count, each attempt itself bounded by
  RUNNING's bound above — no phase in this list is unbounded.
- **SUPERSEDED.** The round reached VERDICT or NOT_RUN, but the PR's
  head at that moment differs from the head the review clone was
  synced to before `goose_run` ran (FR-023). Never posted, never
  counted — the same non-counting convention VERDICT and NOT_RUN
  already follow, extended to a third case files on disk do not yet
  distinguish.

Nothing here changes what counts as `ok` inside `classify_out`
(ENS-GSP-LADR-001's own), what the verdict schema requires
(ENS-GSP-VERD-001's own), or FR-010's cap or its default — this FR
only names the five outcomes those existing mechanisms already produce
and states, for each, the bound it already runs under or the one
FR-022 adds.
*Acceptance:* a `tests/continuity` case walks one fixture round through
each state in order (QUEUED, parked on a fixture quota response, then
RUNNING, then VERDICT) and asserts the state implied by the files on
disk (`.served` present then absent, `.md` present) matches this list
at each step; a second fixture walks NOT_RUN (ladder exhausted on
`quota`, retries exhausted); a third walks SUPERSEDED (§FR-023's own
fixture). No fixture reaches a sixth outcome.

**FR-021.** `goose_run`'s ladder-exhaustion branch (bin/gsp:3882-3883)
gains one new sentinel, `GOOSE_NOTRUN_RC`, alongside the existing
`GOOSE_LOCAL_RC`/`GOOSE_EMPTY_RC` (bin/gsp:2717/2724) — the same
reuse-a-numeric-sentinel convention, a value that collides with
neither. It is returned, instead of the bare `1` every other case in
that `case` statement already falls through to, when the LAST rung
attempted classified as one of `quota`, `timeout`, `context`,
`action_limit`, or `transient` — every class `classify_out` reports
except `ok`, `auth`, `fail` and `local`. `local` keeps its own
existing `GOOSE_LOCAL_RC` (bin/gsp:3818), returned from inside the
ladder walk and never from the exhaustion branch this FR changes, and
FR-022 treats it as retryable at the call site on that sentinel
instead. `auth` keeps its own existing `return 1` INSIDE `goose_run`
(bin/gsp:3797); its CALLER maps that 1 onto FR-024's NOT_RUN
disposition rather than exiting through it. A rejected credential is
not a condition a retry can fix, and FR-022's retry exists for
exactly the cases a wait or a fresh session can. `fail` — reached
only once none of the eight other phrase sets matched anything,
`classify_out`'s own catch-all — is deliberately left on the generic
`1` too, INSIDE `goose_run`; its CALLER maps that 1 onto FR-024's
NOT_RUN disposition rather than exiting through it the same way. It
is the one class this amendment does not have evidence is
retry-worthy, and guessing that it is would be the second kind of
silent default FR-015's own text already warns against (§4.4). The
class itself needs no new log: it is already the last row this call
wrote to `fallback.log` before returning, which the caller (FR-022)
reads back from there, never from a new side channel. The row is
identified by the correlation fields
ENS-GSP-TELE-001 FR-015 already writes into columns 7-11
(`corr_fields`, bin/gsp:150-154) — this invocation's own `GSP_RUN_ID`,
PR and round — never by position alone, so a concurrent lane on
another PR cannot be mistaken for this call's last attempt.
*Acceptance:* a table-driven test runs `goose_run` against a fixture
ladder of one rung, stubbed to exit with each of the nine
`classify_out` outcomes in turn, and asserts the function's own return
value is `GOOSE_NOTRUN_RC` for the five named classes, unchanged (`1`)
for `auth` and `fail`, and unchanged (`GOOSE_LOCAL_RC`/`GOOSE_EMPTY_RC`)
for the two cases that already had a sentinel.

**FR-022.** The two callers that can receive `GOOSE_NOTRUN_RC`, or,
for a `local`-classed exhaustion, `GOOSE_LOCAL_RC` (FR-021) —
`review)`'s `goose_run "$review_recipe"` call and `fix)`'s
`goose_run pr-fix --post-ref` call — retry it, same round number, up
to `GSP_NOTRUN_RETRIES` additional times (default **1**, provisional —
OD-GSP-CONT-001-005 — not `GSP_RETRIES`'s same-rung default of 2: that
is a different layer of the same convention, and no post-#260 sample
exists yet (§2) to size this one against it). The retried call reads
the same case file, findings file and branch as the first, and
appends its capture rather than replacing it: `$raw` accumulates
every attempt of the round, so the NOT_RUN trace FR-024 preserves
names all `1 + GSP_NOTRUN_RETRIES` of them, not only the last. It is
not a new round, so `next_round` is never asked again mid-retry and
FR-010's cap is never touched by one.

A `quota`-classed exhaustion retries only where `GSP_WAIT_MAX` is
non-zero, preceded by the existing `wait_for_provider` park (FR-020's
QUEUED bound); where `GSP_WAIT_MAX` is 0 — the bare `review`/`fix`
default (FR-020's QUEUED bound) — the retry is skipped entirely and
the round resolves NOT_RUN on the first exhaustion, the same no-retry
treatment `auth` and `fail` already get (FR-021). A retry fired with
no wait would spend an attempt repeating the identical rejection the
same quota window just gave, which is no retry at all. The other four
retryable classes (`transient`/`timeout`/`context`/`action_limit`)
retry immediately regardless of `GSP_WAIT_MAX`, matching how
`classify_out`'s own cases already step rungs with no added wait
(§2).
Exhausting the retry count — or, for a zero-wait `quota` exhaustion,
the single attempt — resolves the round NOT_RUN (FR-020) and proceeds
to FR-024's shared disposition, naming the class and the number of
attempts spent, exactly as `fallback.log` already recorded them —
never a second, silent definition of how many attempts a round gets
beside what this FR states.
*Acceptance:* a fixture where every attempt returns `GOOSE_NOTRUN_RC`
classed `timeout`: assert exactly `1 + GSP_NOTRUN_RETRIES` total
`goose_run` attempts, no `next_round` call between them, the round
resolves NOT_RUN naming `timeout` and the attempt count, and the
surviving `.failed.log` contains output from both attempts. A second
fixture where attempt 2 of 2 returns `ok` with a valid verdict: assert
the round resolves VERDICT and makes no further attempt. A third
fixture classed `quota` with `GSP_WAIT_MAX` non-zero: assert
`wait_for_provider` is invoked between attempts and not for a
`timeout`-classed fixture run the same way. A fourth fixture classed
`quota` with `GSP_WAIT_MAX=0`: assert exactly one `goose_run` attempt
total, `wait_for_provider` is never invoked, and the round resolves
NOT_RUN naming `quota` and an attempt count of 1.

**FR-023.** Before `review)` calls `post_review` (the call this guards,
bin/gsp:9204), it reads the PR's
current head (`current_head "$pr"`) and compares it against the head
the review clone was synced to for this round — `git -C "$REVIEW"
rev-parse HEAD` immediately after `review_clone_sync`'s `checkout -f
--detach "refs/gsp/pr$pr"` (bin/gsp:7615), which is where FR-013's
per-round fetch (§4.3) actually lands HEAD on the PR head — captured
once there, exported to this arm's scope, and carried to this
comparison, not refetched. A mismatch resolves the round SUPERSEDED
(FR-020): `post_review` is never called, `case_build` is never
called for this round, the findings file this round already wrote
(`$CACHE/pr$pr-round$r.md`, bin/gsp:8892) is RENAMED to
`$CACHE/pr$pr-round$r.superseded`, which both preserves it and takes
it out of `next_round`'s `.md` glob (bin/gsp:4441-4446) — the same
non-counting convention a `.failed.log` already gets — and both heads
are named in it, and the command exits with FR-025's SUPERSEDED code
naming `gsp review $pr` as the next action — the findings are never
silently discarded, the file on disk says exactly why nothing was
posted.
A match changes nothing: VERDICT proceeds exactly as today. This is the
posting-time counterpart to `stale_review_guard`'s existing
consumption-time check (§2); it adds no new guard to `fix`, `ready` or
`skeptic`, which `stale_review_guard` already covers. `specreview`
inherits this unchanged, since it `exec`s into `review)`'s own code
(§2).
*Acceptance:* a fixture where the review clone is synced to SHA `A`,
the fixture `goose_run` stub produces a valid verdict, and the fixture
PR's head is advanced to SHA `B` (a push mid-round) before the posting
check runs: assert `post_review` is never called, `$CACHE/pr$pr-
round$r.md` does NOT exist, `$CACHE/pr$pr-round$r.superseded` exists
and names both `A` and `B`, and the command exits with SUPERSEDED's
code. A second fixture where the head is still
`A` at the same point: assert `post_review` IS called and the round
resolves VERDICT exactly as before this FR.

**FR-024.** The schema-path `die5` call (bin/gsp:9079-9086), the
markdown-path generic `die` call for the textually identical condition
(bin/gsp:9116-9124), and `fix)`'s push-post-condition gap (bin/gsp:9615,
currently no distinct handling at all) are unified onto one shared
NOT_RUN disposition and one shared exit code (FR-025 names it): each
writes its round's `$CACHE/pr$pr-round$r.failed.log`-equivalent (`fix`
gains one; the markdown path keeps using the file it already writes),
names the failure class (FR-021/FR-022, or "no verdict in an otherwise
`ok` capture" for the extraction-level case ENS-GSP-VERD-001 FR-011
already classifies), and exits through the one code. A `goose_run`
return of bare `1` for the `auth` or `fail` class (FR-021) is also a
round that reached `goose_run`, so `review)` and `fix)` map it onto
the same NOT_RUN disposition and the same code (FR-025's 5), naming
the class — the retry of FR-022 is what those two classes do not get,
not the record. This is the literal content of this unit's own
"ends in a verdict file or in not-run; nothing in between": today
a round can also end through
`exit 1` (two of the three paths) with no record distinguishing it from
a usage error, which is itself a fourth, unintended outcome this FR
removes rather than documents.
*Acceptance:* three fixtures — the existing schema-path no-verdict case,
a markdown-path no-verdict case, and a `fix)` case where every rung
fails the `push` post-condition — each assert the same exit code
(FR-025) and a NOT_RUN artifact naming the failure class; a `tests/
continuity` case asserts no code path in `review)` or `fix)` can exit
`1` for a round that reached `goose_run` at all (usage/argument errors,
which exit before any round number or `goose_run` call, are unaffected
and keep exit 1).

**FR-025.** One list, in this specification and in `gsp help`'s own
text for `loop`/`specloop`/`review`/`fix`, names every exit code those
four subcommands can return:

- **0** — VERDICT reached and, on `review`/`fix`, posted or pushed; on
  `loop`/`specloop`, READY or nothing left open to act on. All four.
- **1** — Usage/argument error, before any round or push is
  attempted. All four.
- **2** — A `gsp coverage` refusal (§4.5); on `specloop` alone, also
  its own existing setup `halt()` (busy lock, bad checkpoint, wrong
  PR), documented here unchanged and not unified with the coverage
  meaning. `specloop` only.
- **3** — On `loop`/`specloop`, a round-3 `DECIDE` packet: open OWNER
  findings at the cap. On `review`/`fix`, `quota_lane_gate`'s existing
  spent-ladder refusal (bin/gsp:1598) — current behaviour, documented
  here, not changed by this unit. The two meanings are disjoint by
  command, and nothing may add a third.
- **4** — FR-010's round cap, or FR-030's churn-round cap, is spent
  (v1.0.8 extends this row to the second cap; the code and the
  escalation mechanism FR-011 already defines are unchanged).
  `review`, `fix`-driving `loop`, `specloop`.
- **5** — NOT_RUN: no verdict (or, on `fix`, no confirmed push) after
  FR-022's retry is spent (FR-024). `review`, `fix`, `loop` (by
  propagation).
- **6** — ENS-GSP-FREEZE-001 guard 1 or guard 2 refusal. `review`,
  `fix`, `specloop` (guard 1 exempted on the spec side, §3).
- **7** — The Skeptic's own unresolved-verdict code
  (ENS-GSP-SKEPTIC-001 §5.7). `loop` (via `skeptic_gate`).
- **8** — SUPERSEDED: the round's head moved while it ran (FR-023).
  `review`, `loop` (by propagation); `specreview` inherits it.
- **9** — The lane-nest refusal (bin/gsp:7677): `GSP_LANE` is already
  set. All four, before any round or push. Unchanged.
- **125** — `goose_run`'s `GOOSE_EMPTY_RC` sentinel, propagated under
  `set -euo pipefail` from the round's own pipeline. `review`, `fix`,
  and `loop` by propagation. Preserved unchanged by FR-021.
- **126** — `goose_run`'s `GOOSE_LOCAL_RC` sentinel. FR-022 (FR-021)
  retries it at the call site on that sentinel, so it never reaches
  `review`'s or `fix`'s own exit: a retry that succeeds resolves
  VERDICT (code 0), and exhausting it resolves NOT_RUN (code 5,
  FR-024). Not reachable from either command's own block.

`specloop`'s own two no-artifact halts ("the reviewer died mid-run",
"the spec author made no commit", bin/gsp:12624, 12692) keep
exiting `2` through its existing `halt()` — named in this list as
current behaviour, not changed by this unit, consistent with `specloop`
staying out of scope (§3, §5). Codes 1, 5 and 126 are the three this
amendment actually moves: before FR-021/FR-024, a ladder exhausted on
a retryable class and a usage error were both bare `1`, and a
no-verdict round was `5` on one path and `1` on another; after, `1`
means only the latter for these four commands and `5` means every
no-verdict shape identically, and 126 — reachable from `review`'s and
`fix`'s own exit by propagation before FR-022's retry — is no longer
reachable from either, per that same retry; the sentinel's value is
unchanged, its reachability is not. Codes 3, 9 and 125 are documented
here as current behaviour, unchanged by this unit.
*Acceptance:* a `tests/continuity` case asserts this list's own
entries against the code: for each of `review`/`fix`/`loop`/
`specloop`, every literal `exit <n>` and every `return <n>` reachable
from that subcommand's block is one of the codes the list names for
it, by static grep over `bin/gsp`'s case block for that subcommand
name — a new exit code introduced anywhere in these four blocks
without a matching list entry fails this test.

### 4.7 Convergence-scoped re-review and the deferred findings ledger (v1.0.8)

| ID | Requirement |
|---|---|
| **FR-026** | Round >= 2: ADDRESSED/NOT ADDRESSED, under a size cap. |
| **FR-027** | An out-of-diff finding is deferred unless BLOCKER/MAJOR. |
| **FR-028** | A settled finding is never re-handed to the scoped reviewer. |
| **FR-029** | Severity is reviewer-fixed; a contest is an evidenced refusal. |
| **FR-030** | A finding at an already-fixed site is churn; capped. |
| **FR-031** | Non-convergence parks the PR, via FR-011, plus the ledger. |
| **FR-032** | The deferred ledger shows in `gsp case` and the READY comment. |
| **FR-033** | The owner's narrow grant: <= 2 rounds, a stated small fix. |

**FR-026.** For round >= 2, in addition to FR-008's existing compact
open-findings/decisions feed, `bin/gsp`'s `review)` block also computes
and passes the fix diff since `last_reviewed_sha` (the same range
FR-008's own delta already names, pr-review.yaml:38-42) and instructs
the reviewer to mark each open id ADDRESSED or NOT ADDRESSED against
that diff rather than writing a fresh finding for it — an instruction
to `recipes/pr-review.yaml`'s own step 2/3 text, carried in the same
markdown verdict the reviewer already writes (ENS-GSP-VERD-001
untouched), never a new disposition word. When the fix diff's own line
count (additions + deletions, `git diff --shortstat`) exceeds
`GSP_CASE_SCOPED_DIFF_LIMIT` (default 150, provisional —
OD-GSP-CONT-001-007, §0.7), the reviewer instead gets today's full
round — the diff is read as a size signal that the fixer
changed enough of the PR that a narrow check cannot be trusted, not a
judgement on any one finding. ENS-GSP-GATES-001 FR-030's
completed-gate guarantee (one judged `bash tests/run` result per
head, shared by both roles, re-run only when a cached log never
finished) is what a narrow check leans on for regressions outside the
findings themselves; this requirement adds no second gate run and
takes no credit for guarding anything FR-030 does not already cover. Two
consecutive clean rounds before READY, considered and rejected: it adds
a round to every PR, including the common case this requirement already
shortens (§5).
*Acceptance:* a fixture fix diff of 40 changed lines against two open
ids: assert the rendered reviewer input carries the ADDRESSED/NOT-
ADDRESSED instruction and the diff, and does not fall back to a full
round. A second fixture at 200 changed lines (cap 150): assert the
full-round path runs instead, unchanged from today's round>=2
behaviour. Round 1 is unaffected, exactly as FR-008 already states.

**FR-027.** A finding the round-2+ reviewer raises whose `where` falls
outside the fix diff FR-026 just supplied is written to the case
file's new `deferred` array (§3) rather than into `findings`, UNLESS
its severity is BLOCKER or MAJOR — neither is ever deferred, matching
the hard rule the requirement's own rationale cites: a BLOCKER or
MAJOR is never overruled by an agent (the conservative reading; the
operator rule of the same name, "a BLOCKER or MAJOR finding is never
overruled by an operator," is unchanged by this).
A `deferred` entry carries the same identity fields `findings` does
(`id`, `severity`, `first_round`, `last_seen`, `new_scope`, `clause`,
`where`, `what`), stabilised by FR-003's own matcher, plus one new
field, `reason`, fixed to the literal string `"outside this fix's
scope"` — it needs no prose beyond naming why it landed here rather
than in `findings`, and `status` is absent: a deferred entry is
neither open, fixed, refused nor wontfix until a later round's fix
diff actually reaches its `where`, at which point FR-003's matcher
promotes it back into `findings` as an ordinary open item.
*Acceptance:* a fixture round-2 reviewer output with one in-diff MAJOR
and one out-of-diff MINOR: assert the case file's `findings` holds only
the former and `deferred` holds the latter with `reason` set. A second
fixture with an out-of-diff BLOCKER, and a third with an out-of-diff
MAJOR: assert both land in `findings`, not `deferred`.

**FR-028.** A tracked finding whose `status` is `fixed` or `wontfix`
(FR-004) is never included in the compact feed FR-008 renders for the
scoped reviewer, and a round-2+ reviewer id that names one is discarded
by `gsp-case build`, not written back onto the record — FR-008 already
excludes `wontfix`; this requirement extends the same exclusion to
`fixed` for the scoped round specifically, closing the one gap where a
settled finding could otherwise be re-litigated through the new
ADDRESSED/NOT-ADDRESSED channel FR-026 adds. FR-017's reopen-once path
(on an unevidenced refusal, naming the round) remains the sole route
back to `open` for a settled finding; nothing here adds a second one.
*Acceptance:* a fixture with one `fixed` id and one `wontfix` id: assert
neither appears in the compact feed FR-026 sends, and a fixture
reviewer output that still names the `fixed` id is parsed with that
line discarded, not applied to the record. A fixture exercising FR-017's
reopen path on the same id continues to succeed, unchanged.

**FR-029.** A finding's `severity` is fixed by the round that raised it
(FR-003 already states this field is "overwritten each round from the
newest match" by the *reviewer*, never the author). The fixer MAY
contest a severity it believes is wrong, but only as an evidenced
`refused` line under FR-016 — reusing FR-018's four evidence forms, now
also accepted when the evidence argues the grade itself rather than the
finding's existence — and never by writing a different severity
anywhere a round comment or the case file reads one. A contest is
recorded exactly as any other evidenced refusal is (FR-016's line,
`incidents.log` if FR-019 applies) and is settled only by the next
round's reviewer, under OD-GSP-CONT-001-002's existing rule that
reviewer-agent acceptance is sufficient (§0.2): accepting it moves the
finding to `wontfix` at its original severity (FR-004); nothing
re-grades a BLOCKER to MINOR by a contest succeeding — FR-016 rule 4
("do not change a severity by refusing") already forbids that, and a
contest is not an exception to it.
*Acceptance:* a fixture `refused` line citing a decision id as evidence
that a BLOCKER's premise does not hold: assert it is accepted as a
valid FR-016 evidence form and recorded. A fixture that instead writes
a bare severity change with no evidenced line: assert `gsp coverage`
treats it exactly as an unevidenced refusal would (FR-019) — a contest
is not a parallel channel around FR-016's own evidence bar.

**FR-030.** A round-2+ finding whose `where` matches (FR-003's own
matching rule) a finding this case file already marked `fixed` in an
earlier round is a **churn** finding: the fix did not hold at the exact
site it claimed to fix. Each round contributing at least one churn
finding counts toward a churn-round total, separate from and typically
reached sooner than FR-010's total-round cap; at `GSP_CASE_CHURN_CAP`
(default 2, provisional — OD-GSP-CONT-001-007, §0.7) churn rounds, the
loop stops exactly as FR-011 already stops it at the round cap
(FR-031) — the two caps share one stopping
mechanism, counted independently. A finding that churns is itself an
ordinary `open` finding (FR-004); nothing about being churn changes its
severity, its id, or its place in `findings`.
*Acceptance:* a fixture where round 1 raises F1 (BLOCKER), round 1's fix
marks it `taken`, and round 2's reviewer raises a new finding at F1's
own `where`: assert the case file's churn-round count is 1 for this PR.
A second fixture repeating the pattern into round 3 (two churn rounds
at cap 2): assert the loop stops before a fourth `goose_run` call, by
the churn cap, not the round cap (round total only 3, same as the
default — the fixture is built so the two caps are distinguishable).

**FR-031.** Reaching FR-030's churn cap is folded into FR-011's existing
cap-reached handling: no further automatic round starts, the local
escalation file is still written, and the command still exits FR-025's
code 4 (now naming either cap, per that row's own v1.0.8 note). FR-011's
escalation file additionally lists every entry in the case file's
`deferred` array (FR-027) by `id`, `clause` and `reason`, alongside the
open/refused findings it already lists — the deferred ledger is part of
what "parked" means, not a second artifact. This is the "cap is not
raised by anyone" default the problem statement asks for: reaching
either cap with open, refused or deferred work outstanding is final
unless FR-033's own narrow grant is invoked for this PR, which is the
only path past it (§0.6, OD-GSP-CONT-001-006).

**Narrowed by v1.0.36, for the deferred-alone case only.** FR-041
(§4.10) takes one case out of "deferred work outstanding" above: a PR
whose last counted round resolved READY, with no `open` or `refused`
finding of any severity on file, is not parked on its `deferred`
entries alone. An `open` or `refused` BLOCKER/MAJOR finding still parks
it exactly as this paragraph already states, with or without a
deferred entry alongside it.
*Acceptance:* the FR-030 churn-cap fixture's escalation file is asserted
to list the deferred entries from that fixture's case file by id,
clause and reason, in addition to the open/refused findings FR-011's
own existing acceptance already checks for a round-cap-reached fixture.

**FR-032.** `gsp case <pr>` (the read command §3 already adds) renders
the case file's `deferred` array as its own labelled section, and
`post_review`'s READY comment — on a PR whose case file carries at
least one `deferred` entry — appends one line per entry naming its
`id`, `clause` and `reason`, the same compact style FR-008 already
renders findings in. Both are this unit's own existing surfaces (§3);
no change reaches the cockpit's mission-control display
(ENS-GSP-COCKPIT-001's own, untouched, §3). A MINOR or QUESTION entry
in the ledger is advisory only, exactly as an `accepted` MINOR already
is (FR-004): nothing in the ledger blocks READY, and ENS-WORKFLOW-001
§3.3's own READY conditions (out of this corpus's reach, H-06) are not
redefined by this requirement — the ledger is additional information
on a PR that was going to reach READY (or FR-031's park) under §3.3's
existing rule regardless.
*Acceptance:* a fixture case file with two `deferred` entries: assert
`gsp case 123`'s output names both by id, and a fixture READY-comment
render for the same PR includes both lines. A fixture case file with no
`deferred` entries: assert neither surface renders the section at all.

**FR-033.** The owner's own narrow exception to FR-031's "not raised by
anyone": a human-invoked raise of at most 2 rounds above whatever cap
FR-031 just stopped the PR at, given only for a fix the owner states, in
the same invocation, is small and clear (the same free-text condition
the problem statement names; this requirement adds no further test of
"small" beyond requiring the word be there). The cap raised is whichever
one FR-031 actually stopped the PR at: FR-010's round cap, ordinarily,
or FR-030's churn cap when the churn cap is the one that reached its
limit. When both are spent in the same round — the round that pushes
the churn-round count to its cap is also, by construction, a round, so
it can exhaust the round-cap total at the same moment — FR-031 parks
the PR once, not twice, and the single grant raises both caps by `n`;
no second `--round-cap-grant` invocation is needed or accepted for the
other cap. The CLI form is
`--round-cap-grant <n> --round-cap-grant-reason "<text>"`, `n` bounded
to 2, distinct from FR-015's own `--round-cap`/`--round-cap-reason`
pair so the two are never confused in `incidents.log`: this grant's row
is `incident round-cap "<role> pr#<pr>" convergence-grant "cap=+<n>
reason=<text>"` — kind `round-cap` (unchanged), result
`convergence-grant` (new, alongside FR-015's `override`), written once
per invocation regardless of whether one or both caps were raised by
it, matching FR-015's own one-row-per-invocation convention (§4.4), so
`gsp incidents summary` can read the two apart. That convention binds
per invocation of whichever process calls `case_round_cap_grant`
itself (§4.4): for `specloop`, whose own process never calls it, the
row is written once per `review` grandchild round, filed under
`review pr#<pr>`, exactly as FR-015's own row is. `n` above 2, or a raise
given through this pair with no reason, is refused exactly as FR-015's
own validation already refuses its equivalents. This is the sole path
past FR-031's stop (OD-GSP-CONT-001-006, §0.6); FR-015's general pair
stays live for every raise requested before the stop, unchanged.

**Closed by v1.0.25, for `specloop`'s own CLI (issue #179).** This pair
is parsed by the same `round_cap_args` function FR-015's pair is
(bin/gsp:5825-5847), on every command that function governs —
`specloop` included, once FR-015's own v1.0.25 closure (§4.4) routes
`specloop`'s argument loop through it. A `specloop` whose case file is
parked at FR-031's stop accepts `--round-cap-grant <n>
--round-cap-grant-reason "<text>"` exactly as `loop` does, with the
same validation and the same single `convergence-grant` row;
`specloop`'s own usage text (FR-015, §4.4) names this pair alongside
FR-015's. As with FR-015's own row (§4.4), the "single row" below binds
per `review` grandchild invocation, not per `specloop` invocation, so a
multi-round `specloop` run writes one `convergence-grant` row per
grandchild round, filed under `review pr#<pr>`.
*Acceptance:* a fixture PR parked at FR-031's stop: `--round-cap-grant 2
--round-cap-grant-reason "single-line typo fix"` asserts the round
proceeds and `incidents.log` gains one `round-cap`/`convergence-grant`
row naming `cap=+2` and the reason. `--round-cap-grant 3` on the same
fixture asserts refusal. The fixture's own `GSP_CASE_ROUND_CAP=6` with
a reason (FR-015's general pair) asserts refusal too, once the PR is at
FR-031's stop — proving FR-015 no longer reaches this specific PR at
this specific point. A second fixture parks a PR by both caps at once
(round-cap total and churn-round total both at their respective caps in
the same round): the same single `--round-cap-grant 2
--round-cap-grant-reason "..."` call asserts both the round cap and the
churn cap are raised by 2, the round proceeds, and exactly one
`round-cap`/`convergence-grant` row is written, not two. A third
fixture runs the same `--round-cap-grant 2 --round-cap-grant-reason
"single-line typo fix"` call through `specloop` instead of `loop`,
against a `specloop` PR parked at FR-031's stop for two author
iterations inside one invocation: asserts both rounds proceed and
`incidents.log` gains two `round-cap`/`convergence-grant` rows, one
per `review` grandchild round, each filed under `review pr#<pr>` — not
the single `specloop pr#<pr>` row `loop` leaves — proving the grant
pair governs `specloop` at the same per-grandchild-invocation scope
FR-015's own pair does.

### 4.8 The READY report reads the PR's own checks (v1.0.11)

| ID | Requirement |
|---|---|
| **FR-034** | One shared function gates every clean READY. |

**FR-034.** One function — `checks_gate(pr, head)` or equivalent,
living in `bin/gsp` or `libexec/gsp-case`, never inside
`libexec/gsp-observe` itself — is the single place that reads a pull
request's checks and decides whether a clean READY may be declared for
the head it is given. It never derives its own head: every call site
below hands it one — four of the six from a capture they already
make, `build)` and `feature)` from a capture this requirement adds —
so the checks read and whatever READY action follows it are always
about one head, never two.

`checks_gate` extends the one field `current_head` (bin/gsp:4038)
already requests — `gh pr view <pr> --repo "$REPO" --json
headRefOid,statusCheckRollup` — and reduces the returned rollup
through `libexec/gsp-observe`'s own `checks_of` (ENS-GSP-OBS-001's
per-check `conclusion`-or-`status` count) in one unmodified call: the
raw rollup goes in, the counts come back, and `checks_gate` restates no
part of that reduction — including the legacy-commit-status fold named
below, which moves into `checks_of` itself rather than living a second
time at this call site. Taken as a shared helper for that reduction
alone, not written a second time: the shape of `statusCheckRollup` is
now interpreted in exactly one place. OBS-001's own FR-009 ("nothing
it does can change the lane") is unchanged by this reuse: the gating
decision below is `checks_gate`'s own, taken on top of the reused
reducer, never inside OBS-001's `observe` arm. `checks_gate` also
compares the call's own returned `headRefOid` against the head it was
given; a mismatch folds into the fourth outcome below — a rollup for
a commit none of these call sites actually reviewed is never trusted.

**Required companion amendment to ENS-GSP-OBS-001.** `checks_of`
(`libexec/gsp-observe:198-213`) MUST fold each rollup entry carrying
neither a `conclusion` nor a `status` key — a legacy commit-status
entry, identified only by its own `state` — into a `conclusion` or a
`status` by the mapping below, before it builds `by_conclusion`:
`state: SUCCESS` to `conclusion: SUCCESS`; `state: ERROR` or
`state: FAILURE` to `conclusion: FAILURE`; `state: PENDING` or
`state: EXPECTED` to `status: QUEUED` — the same in-progress
placeholder `PENDING` already uses, since `EXPECTED` is itself
GitHub's own not-yet-started legacy state. An entry carrying none of
`conclusion`, `status` or `state` stays counted under `unknown`,
unchanged. `checks_of` MUST also return `pending`: the count of
rollup entries left carrying no `conclusion` after the fold, whatever
their `status` word. The fold also corrects `observed.json`'s own
`checks` field, which reads `checks_of` too (ENS-GSP-OBS-001 §5.2);
that document's amendment states the effect on its record. Every
fixture FR-034's own acceptance already runs against a legacy
commit-status entry (its items 5, 7 and 8 below) asserts the identical
outcome before and after, because the four-outcome table below is
unchanged and only ever reads `checks_of`'s output. Until
ENS-GSP-OBS-001 states this, `checks_of`'s own `UNKNOWN` bucket still
swallows a legacy commit-status entry regardless of its `state` — so
`fold_legacy` and its call site (`libexec/gsp-case:422-446` and
`:488`) stay exactly as they are until that OBS-001 amendment has
landed on `main`, and are removed only by a PR whose branch already
carries that landed amendment — never by one that does not.

Four outcomes, from the counts' own keys:
- A `by_conclusion` key naming `FAILURE`, `CANCELLED`, `TIMED_OUT`,
  `ACTION_REQUIRED` or `STARTUP_FAILURE`: **refuse**, naming the
  failing conclusion and its count (e.g. `FAILURE: 2`) — `checks_of`'s
  own counts carry no per-check name. An `unknown` key is **refuse**
  too, never **pending** — once `checks_of`'s own fold (the companion
  amendment above) has run, it holds only an entry with neither
  `conclusion`, `status` nor `state`, a shape this reduction cannot
  otherwise place.
- No key above fires, but `checks_of`'s own `pending` count is
  non-zero — an entry with no `conclusion` yet, whatever in-progress
  `status` it carries, including a legacy `PENDING`/`EXPECTED` entry
  the fold placed: **pending**.
- Neither outcome above fires, for a non-empty `statusCheckRollup`:
  **clear**, the fall-through once refuse and pending are both ruled
  out — every entry resolved to a concluded, non-failing
  `conclusion`/`status` (e.g. all `SUCCESS`). `statusCheckRollup`
  empty or absent (no checks configured) is **clear** too, by that
  same outcome, covering that sub-case alone.
- The `gh pr view` call itself fails (non-zero exit, timeout,
  unparseable JSON), or its `headRefOid` does not match the head it
  was given (a push landed between the capture and the read):
  **unknown**.

Every call site acts on `checks_gate`'s outcome the same way, in its
own render or printed line: `refuse` refuses the clean READY and
writes no READY declaration or acknowledgement; `pending` reports
the literal string "READY, checks pending" in place of the clean
READY and skips that round's READY declaration or acknowledgement
entirely, so a later call still sees the PR as open, not already
acknowledged; `clear` changes nothing — the clean READY proceeds
exactly as it does today; `unknown` reports the literal string
"checks unknown" — never "READY, checks pending" and never a clean
READY. "checks unknown" is deliberately not `READY`-prefixed, unlike
the pending outcome's own string, so the owner reading any one of
these call sites' output cannot mistake "still running" for "could
not tell." `feature)` has no READY declaration of its own to gate —
it hands off to `ready)` as a subprocess — so for it these same four
outcomes gate its own completion line instead: `refuse`/`pending`/
`unknown` replace that line with the same outcome text named above,
and only `clear` leaves it printed as today.

Six call sites declare or acknowledge READY, or — for `feature)`
alone — report completion. Each already captures a head for a purpose
it already has, and each calls `checks_gate` with that head before
acting:

- `ready)`, before it renders a clean READY (bin/gsp:12190-12271),
  against the head `current_head` captures immediately after
  `stale_review_guard` — that capture runs unconditionally, not only
  inside the `skeptic_on` branch that captures it today
  (bin/gsp:12221-12222).
- `review)`, before its own unconditional `ready_ack_write ... READY`
  call (bin/gsp:9192-9194) — reached every round `build)`
  (bin/gsp:10271) and `loop)` (bin/gsp:12783) make internally via
  `"$0" review "$pr"`, before either command's own call below ever
  runs — against the head its post-round block already captures
  (bin/gsp:9180).
- `build)`, before its own READY declaration (bin/gsp:10285-10294),
  against a head captured for this call — that block holds no
  `head_of` call and no acknowledgement of its own today, so this is
  the one call site whose capture this requirement adds.
- `loop)`, before its own READY declaration (bin/gsp:12787-12792),
  against `head_of "$lp_br"` — today a fresh inline call at the
  `ready_ack_write` argument (bin/gsp:12787: `ready_ack_write "$pr"
  READY "$(head_of "$lp_br")"`), never stored; this requirement
  captures it once into a variable and reuses it for both this read
  and that argument, so the two are never about different heads.
- `specloop)`, before it calls `ready_ack_write ... READY` and prints
  it (bin/gsp:12668-12682), against `head_of "$br"` — today a fresh
  inline call at the `ready_ack_write` argument (bin/gsp:12670:
  `ready_ack_write "$pr" READY "$(head_of "$br")"`), never stored;
  this requirement captures it once into a variable and reuses it the
  same way, for this read and that argument.
- `feature)`, before it reports completion for the implementation PR
  it opened (bin/gsp:11284-11286), against a head captured for this
  call — that block holds no head capture of its own today (issue
  #181). It already runs `"$0" ready "$ipr"` as a subprocess one line
  above (bin/gsp:11282), which reaches the `ready)` site above in its
  own right, but discards that subprocess's exit code (`|| true`) and
  prints its own completion line regardless of what it found; this
  requirement's capture and `checks_gate` call are `feature`'s own,
  gating that completion line directly rather than inferring an
  outcome from the subprocess's text.

This list names the places; it does not re-describe the capture-head,
read-checks, branch sequence for each one, and a citation of today's
line numbers above is a location to change, never a claim that the
gating already happens there.

This holds whether `GSP_SKEPTIC` is `on` or `off`: every capture named
above runs from its site's own unconditional flow, never from inside a
Skeptic-only branch, and `checks_gate` itself takes no Skeptic
argument — a PR reviewed with the Skeptic switched off is gated
identically to one reviewed with it on.
*Acceptance:* one set of fixtures exercises `checks_gate` itself,
stubbing the `gh pr view ... --json headRefOid,statusCheckRollup`
call: (1) a rollup with one `FAILURE` conclusion returns refuse,
naming `FAILURE: 1`; (2) a rollup with one entry carrying `status:
IN_PROGRESS` and no `conclusion` returns pending; (3) an empty
`statusCheckRollup` array returns clear; (4) a non-empty rollup
whose every entry carries a concluded `conclusion` of `SUCCESS`
returns clear too, distinct from (3)'s empty-array case; (5) a
rollup with one legacy commit-status entry carrying `state:
EXPECTED` and no other entry returns pending, folded the same as a
`PENDING` status; (6) the stub exits non-zero, or returns a
`headRefOid` differing from the given head, returns unknown —
distinct from (2)'s and (5)'s outcome; (7) a rollup with one legacy
commit-status entry carrying `state: SUCCESS` and no other entry
returns clear, folded the same as a concluded `SUCCESS` conclusion;
(8) a rollup with one legacy commit-status entry carrying `state:
ERROR` and no other entry returns refuse, naming `FAILURE: 1`,
folded the same as a `FAILURE` conclusion. Fixtures (5), (7) and (8)
exercise `checks_gate`'s call into the real `checks_of`, never a
second, `checks_gate`-local copy of the fold. A second set, one
fixture per call site (`ready`, `review`, `build`, `loop`, `specloop`), asserts
each of the five: calls `checks_gate` with the head that site
captures for this call; on refuse, writes no READY declaration
or acknowledgement and prints no "READY" text; on pending, prints
"READY, checks pending" and writes no `ready_ack_write`; on clear,
runs the clean READY path byte-for-byte as today; on unknown, prints
"checks unknown" and writes no `ready_ack_write`. A sixth fixture runs
`ready)` twice, once with `GSP_SKEPTIC=on` and once `=off`, both
against the same refuse-outcome stub, and asserts both runs refuse
identically. A seventh fixture is `feature)`'s own: against the head
it captures for its completion line, a failing check (the same
refuse-outcome stub as fixture (1)) asserts `feature` prints no
`=== done ===` line at all, naming `FAILURE: 1` in its place, per
FR-034's own outcome text — the gate acting on `feature`'s completion
text the same way it acts on a READY declaration at the other five
sites, closing issue #181's gap directly rather than by a bare
assertion that `checks_gate` was called somewhere in `feature`'s
path. An eighth fixture covers `feature)`'s other three outcomes
against the same stubs fixtures (2), (4) and (6) use: on pending and
on unknown, FR-034's own outcome text for that outcome replaces
`feature`'s `=== done ===` line; on clear, that line prints as today
— each read off `feature`'s own printed line, rather than inferred
from `ready`'s subprocess output.

### 4.9 A delayed re-run after a transient outage (v1.0.29)

| ID | Requirement |
|---|---|
| **FR-035** | Off by default; on, a bounded, growing-delay round re-run. |
| **FR-036** | A delayed re-run is never counted against FR-010's cap. |
| **FR-037** | Only `timeout`/`transient`; every other class stops as today. |
| **FR-038** | Each delayed re-run writes one incident row of its own. |
| **FR-039** | The total wait is bounded; spending it exits as today. |

**FR-035.** `GSP_NOTRUN_BACKOFF_RETRIES` (default **0**, the same
"0 means off" convention `GSP_WAIT_MAX` already carries at FR-020's
QUEUED bound, §4.6) governs a second, outer retry layer wrapped around
the two call sites FR-022 already names — `review)`'s
`goose_run "$review_recipe"` call and `fix)`'s
`goose_run pr-fix --post-ref` call. Once FR-022's own same-rung,
immediate retries are exhausted and the round would resolve NOT_RUN
(FR-020) on a class FR-037 marks eligible, and
`GSP_NOTRUN_BACKOFF_RETRIES` is non-zero, `gsp` waits (FR-039's delay)
and makes one further whole attempt of the same round, instead of
taking FR-025's code-5 exit — the same round number, the same case
file, the same findings file. By the time the hook is reached,
`review)`'s `$raw` has already been renamed to
`pr<pr>-round<r>.failed.log` (bin/gsp:9901) and `fix)`'s `$fix_raw` to
`pr<pr>-round<r>.fix.failed.log` (bin/gsp:10588) — both paths keyed
by pr and round only (bin/gsp:9700, 10565), not by attempt — and
`notrun_loop` truncates the capture file at the head of every
invocation (bin/gsp:4866), the same truncation an in-round FR-022
retry already causes, so a delayed attempt shares that same path and
the same truncation. The hook this amendment adds copies nothing of
its own: the shared `.failed.log` keeps being overwritten exactly as
it is today, and the record of what an earlier attempt did is
FR-038's own incident row for it, not a kept trace. This repeats,
FR-039's own growing delay apart each time, until an attempt
resolves VERDICT (the round proceeds from there exactly as today),
the class stops being eligible (FR-037), `GSP_NOTRUN_BACKOFF_RETRIES`
attempts have been spent, or FR-039's total budget runs out —
whichever comes first. Default 0 means a bare `review`/`fix`
invocation, and every `loop`/`specloop`/`build` invocation that does
not export the variable, behaves exactly as today (§2's own evidence:
"Re-run the same command when the upstream recovers"); only an
operator who sets it opts an unattended chain into retrying its own
outage.
*Acceptance:* a fixture with `GSP_NOTRUN_BACKOFF_RETRIES` unset, and a
second with it set to `0`, each against a `timeout`-classed exhaustion:
both resolve NOT_RUN and exit FR-025's code 5 on the first exhaustion
after FR-022's own retries, unchanged from `main`. A third fixture with
`GSP_NOTRUN_BACKOFF_RETRIES=2` and a stub ladder that returns
`GOOSE_NOTRUN_RC` classed `timeout` through FR-022's own retries on
attempts 1-2 and a valid verdict on attempt 3: asserts exactly one
delayed re-run's wait is taken between attempts 2 and 3, the round
resolves VERDICT, and `next_round` is never called between any of the
three attempts.

**FR-036.** A delayed re-run FR-035 makes is never counted against
FR-010's round cap: `next_round` is not called again, no new round
number is reserved, and `case_round_cap` reads no different a total
than it would if the chain had simply exited NOT_RUN on the first
exhaustion — the exact non-counting convention FR-020 already states
for NOT_RUN itself ("Never posted, never counted toward FR-010's cap"),
extended without amendment to however many delayed attempts FR-035
spends inside it. A PR whose chain needed four delayed re-runs to clear
a ninety-minute outage shows the same round total in `gsp case <pr>` as
one that cleared on the first attempt.
*Acceptance:* the FR-035 three-attempt fixture (one delayed re-run)
reuses FR-010's own round-cap fixture harness and asserts the case
file's round total is identical to a one-attempt VERDICT fixture run
against the same cap — no new counter, the existing one unmoved.

**FR-037.** FR-035's delayed re-run fires only when the round's last
attempt classified (`classify_out`, unchanged) as `timeout` or
`transient` — the two classes the brief's own "timeout, overloaded,
stream lost" wording names: `timeout`'s own SIGTERM/SIGKILL class
(bin/gsp:1996-2001), and `transient`'s `overloaded_error`/
`server_is_overloaded`/`connection closed`/`stream error` phrases
(bin/gsp:2087-2091), both already matched by the existing function with
no change to either. `auth` and `fail` are never retried this way, for
the same reason FR-021 already gives them no immediate retry: a
rejected credential or an unclassified refusal is not fixed by elapsed
time, and the command stops exactly as today, naming the class and what
the operator must do (FR-024's existing NOT_RUN message) — the class
"a refused model" or "an expired sign-in" names is `auth`, and neither
is retried here on any setting. `local` — the ninth class, named from
`GOOSE_LOCAL_RC` rather than from the attempt row (bin/gsp:9824) — is
excluded for the same reason, though FR-022 retries it in-round: a
local-side failure is not an upstream outage waiting to clear.
`context` and `action_limit` are also excluded: FR-022 already
retries both, inside the same round, with no wait, because what
clears them is a fresh session's budget, not time for an upstream
to recover — adding a delay there would only slow down
a retry that already works at zero cost. A `quota`-classed exhaustion
is excluded regardless of `GSP_WAIT_MAX`: FR-022 already gives it its
own wait, through `wait_for_provider` and (once ENS-GSP-QUOTA-001
ships) a platform-stated reset, and this section adds no second,
competing wait for the one class that already has one (§3).
*Acceptance:* six fixtures, one per excluded class (`auth`, `fail`,
`local`, a `context`-classed exhaustion already retried once by
FR-022, an `action_limit`-classed exhaustion already retried once by
FR-022, and a `quota`-classed exhaustion with `GSP_WAIT_MAX=0`), each
with `GSP_NOTRUN_BACKOFF_RETRIES=3` set: assert none takes FR-035's
delayed path — each resolves NOT_RUN or exits exactly as it does on
`main` today, with no sleep taken and no `notrun-delay` row FR-038
would otherwise write. A seventh fixture asserts a `transient`-classed
exhaustion (the `connection closed` phrase) takes the delayed path
identically to a `timeout`-classed one.

**FR-038.** Each delayed re-run FR-035 writes exactly one
`incidents.log` row, through the existing `incident()` helper
(bin/gsp:402) — no new log file and no new row shape, joining
`refusal` (FR-019) and `round-cap` (FR-015) as a kind this same
document adds of its own to the set bin/gsp:398-400 already names —
`convergence-grant` (FR-033) stays `round-cap`'s own result value, not
a second kind: `incident notrun-delay "<role> pr#<pr>
round <r>" retry "attempt=<n> delay=<s>s class=<timeout|transient>"`.
One row per delayed attempt, not one per invocation — unlike FR-015's
and FR-033's own one-row-per-invocation convention (§4.4) — because
here every attempt is itself the event an operator reading `gsp
incidents` needs to count, the same per-occurrence counting `gsp
incidents summary` already gives `refusal` and `round-cap` rows.
*Acceptance:* the FR-035 three-attempt fixture (one delayed re-run)
asserts exactly one `notrun-delay`/`retry` row naming `attempt=1` and
the delay FR-039 computed for it. A fixture with
`GSP_NOTRUN_BACKOFF_RETRIES=3` and every attempt `timeout`-classed
(FR-039's budget never reached) asserts three rows, `attempt=1`,
`attempt=2`, `attempt=3`, each naming its own growing delay and the
same PR and round.

**FR-039.** Each delayed re-run's wait grows from
`GSP_NOTRUN_BACKOFF_BASE` seconds (default 60, provisional —
OD-GSP-CONT-001-008, §0.8): attempt `n`'s delay is
`GSP_NOTRUN_BACKOFF_BASE * 2^(n-1)` seconds, the conventional doubling
shape a retry backoff already takes, bounded by whatever remains of
`GSP_NOTRUN_BACKOFF_BUDGET` seconds (default 1800 — the same figure
`GSP_WAIT_MAX`'s own default already uses, §2, reused rather than
invented; provisional for the same reason, OD-GSP-CONT-001-008) counted
across every delayed attempt of one round. Before taking a delay, `gsp`
checks whether that delay still fits inside the budget remaining; when
it does not, no further delayed re-run is attempted and the round
resolves NOT_RUN and exits FR-025's code 5 exactly as it would with the
feature off — a truncated, shorter-than-scheduled wait is never taken,
so a delay named in `incidents.log` (FR-038) is always the delay that
was actually honoured. Both variables are read once per round, and are
the two seams the acceptance criteria below drive directly with no
real multi-minute wait: a test setting `GSP_NOTRUN_BACKOFF_BASE=1`
exercises the identical doubling and budget logic a production value of
60 does, only faster — the same injectable-delay seam `--now` already
gives `tests/quota` (ENS-GSP-QUOTA-001 FR-001), read here from an env
var instead because the delay is `gsp`'s own sleep, not a platform's
stated reset.
*Acceptance:* a fixture with `GSP_NOTRUN_BACKOFF_BASE=1` and
`GSP_NOTRUN_BACKOFF_RETRIES=3` asserts the three delays taken are 1s, 2s,
4s in order. A second fixture with the same base and
`GSP_NOTRUN_BACKOFF_BUDGET=5` asserts only two delayed re-runs happen
(1s + 2s = 3s spent; the third attempt's 4s would exceed the 5s budget
remaining) and the round then resolves NOT_RUN and exits code 5, never
a truncated third wait. A third fixture asserts `GSP_NOTRUN_BACKOFF_BASE`
and `GSP_NOTRUN_BACKOFF_BUDGET` unset read as 60 and 1800 respectively.

### 4.10 Merge-only rounds are not counted (v1.0.36)

| ID | Requirement |
|---|---|
| **FR-040** | A merge-only round (plan `lines=0`) is not counted. |
| **FR-041** | READY-then-deferred-only is not parked by FR-031 alone. |
| **FR-042** | A BLOCKER/MAJOR found there stands; later rounds count again. |
| **FR-043** | Consecutive uncounted rounds are bounded by FR-010's own cap. |

**FR-040.** When `case_round_cap` (FR-010) is asked to admit a round for
a PR carrying a `ready_ack` (ENS-GSP-AMEND-001 §0.1), and the PR's
counted round total (FR-010's own total, this section's own
`uncounted_rounds` excluded) has already reached whatever cap FR-011
would otherwise refuse at, `review)` defers that refusal: it syncs the
review clone and calls AMEND-001 FR-004's own plan
(`libexec/gsp-amendment --plan --repo-dir`, the same function
bin/gsp:9744 already calls, not a second implementation of it) before
deciding, reading its `decision` and `lines`. A `decision` of `amendment` with
`lines == 0` — the head moved only by merging the base branch, with no
own commit since the PR's own last READY head — is a **merge-only
round**: it proceeds through the amendment-light recipe exactly as
AMEND-001 §4.2 already runs it, `case_round_cap` does not refuse it,
and FR-010's own total is left unmoved — `gsp-case build` records the
round number in a new top-level `uncounted_rounds` array
(`{"round": <r>, "lines": 0}`) instead of counting it, the same
non-counting convention FR-020 already gives a NOT_RUN round, extended
here to a round that DID reach VERDICT. Any other outcome — `lines`
above 0, `decision == escalate`, no `ready_ack`, or FR-004's own check
erroring — is refused exactly as today, with no further attempt made.
This is the one point this section touches `case_round_cap`'s own
refusal; AMEND-001's own eligibility threshold (FR-001-FR-003), its
light-recipe selection (FR-005) and its findings-file header (FR-006)
are read here, never redefined.

**Relationship to ENS-GSP-AMEND-001.** AMEND-001 owns the question "is
this round's own delta small enough to earn a light review" (§4.1-§4.2,
`lines` against `GSP_AMEND_MAX_LINES`), and it already counts every
amendment round — `lines=0` included — against ENS-WORKFLOW-001 §2.3's
own sequence (AMEND-001 §0.4: "an amendment round still calls
`next_round` ... still consumes one of the sequence numbers"). This
section narrows only FR-010's round-cap COMPARISON and FR-031's
convergence-stop CONDITION — mechanics this document alone defines —
for the one case where AMEND-001's own plan reports literally nothing
of the PR's own left to review. Giving amendment rounds a budget of
their own, raised generally, stays the process change against
ENS-WORKFLOW-001 that FR-015's own closing paragraph and AMEND-001
§0.4 both already name as out of either document's reach; FR-040's
exemption is narrower than that and does not revisit it. `next_round`'s
own numbering is unchanged: a merge-only round still consumes the next
sequential round number, so the findings file, the posted comment and
`gsp-case build`'s per-round records keep exactly one number per round
regardless of whether that round counts.
*Acceptance:* a fixture PR at its round cap (3 of 3), one deferred
MINOR on file, with a `ready_ack` and a fixture `gsp-amendment --plan`
returning `{"decision": "amendment", "lines": 0}`: assert
`case_round_cap` admits a fourth round, the round resolves VERDICT
through the amendment recipe, FR-010's own total still reads 3, and
`uncounted_rounds` gains `{"round": 4, "lines": 0}`. A second fixture,
same cap state, with the plan returning `lines: 40` (within AMEND-001's
own budget but not zero): assert `case_round_cap` refuses exactly as it
does on `main` today — the exemption is `lines=0` only. A third fixture
with no `ready_ack` at all asserts the same refusal, with FR-004's plan
call never made.

**FR-041.** FR-011's park check (extended by FR-031 to the churn cap
and the deferred ledger) treats a case file's `deferred` entries
(FR-027) as outstanding work that keeps a capped-or-churned PR parked.
This is narrowed once: when the PR's last COUNTED round (FR-010's own
total, `uncounted_rounds` excluded) resolved READY, and the case
file's only outstanding items are `deferred` entries — no `open` or
`refused` finding of any severity on file — the park check does not
fire on their account alone; whatever round FR-040 is already admitting
(or, once FR-043's own bound is spent, an ordinarily counted round)
proceeds. An `open` or `refused` BLOCKER/MAJOR finding parks the PR
exactly as FR-011 already states, with or without a deferred entry
alongside it; this requirement narrows only the deferred-alone branch
of that check, and only for a PR whose last counted round was READY. A
PR whose last counted round was anything else (`ISSUES`, `PARTIAL`, a
DECIDE packet) is unaffected — FR-011/FR-031's existing rule still
parks it on a deferred entry alone, exactly as today.
*Acceptance:* the FR-040 fixture (round cap spent, last counted round
READY, one deferred MINOR, no open/refused finding): assert the park
check does not fire and the merge-only round FR-040 admits actually
runs — the scenario §2's own PR #388 and PR #379 observations describe.
A second fixture identical except the case file also carries one
`open` MAJOR finding: assert the park check still fires, FR-011's
escalation file is written, and FR-040's own admission (which only
answers "is this round's plan `lines=0`", never "is the PR parked") is
never reached. A third fixture where the last counted round's own
verdict was `ISSUES`, not `READY`, with the same single deferred MINOR
and no open/refused finding: assert the park check still fires exactly
as it does on `main` today — the narrowing is READY-scoped only.

**FR-042.** A BLOCKER or MAJOR finding an uncounted merge-only round's
reviewer raises is written into `findings` exactly as any other round's
finding is (FR-003/FR-004, unchanged) — FR-040 exempts the round's own
place in FR-010's total, never the findings it raises, and a severity
this document already treats as never overruled (FR-016, FR-027,
FR-029) is not overruled by this section either. The round itself stays
in `uncounted_rounds` (its own plan still reported `lines=0`; what
changed is what the merge exposed, not the PR's own delta), but
FR-040's exemption ends for this PR's current READY cycle the moment
such a finding exists on file: the round that fixes it, and the round
that re-reviews that fix, are ordinarily counted rounds under FR-010,
with no renewed `case_round_cap` attempt at admitting a further
merge-only round until the PR next reaches READY. This is the brief's
own case — "the merge broke something" — and it is deliberately not
treated as a reason to keep granting free rounds: a merge that broke
something is, from here on, the PR's own work to finish.
*Acceptance:* the FR-040 fixture, with the fixture reviewer output for
round 4 raising one new MAJOR finding at a site the merge touched:
assert the finding lands in `findings` with `status: open`, round 4
stays recorded in `uncounted_rounds`, and FR-010's own total is still
3. A fixture round 5 (the fix's own re-review), with no further
`ready_ack` having been written between rounds 4 and 5: assert
`case_round_cap` does NOT attempt FR-040's admission path for round 5
and instead counts it normally against the cap, exactly as a round
would with no `ready_ack` on file at all.

**FR-043.** `case_round_cap` bounds how many merge-only rounds in a row
one PR may run uncounted: the limit is whatever FR-010's own round cap
currently is for this PR — its default of 3, or a cap FR-015 or FR-033
has raised for it — read once, never a second number of its own. Once
that many CONSECUTIVE entries sit in `uncounted_rounds` with no counted
round between them, the next round `case_round_cap` is asked to admit
for this PR is counted normally, whatever AMEND-001's own plan reports
for it: `lines=0` no longer earns FR-040's exemption until a counted
round has intervened. This keeps a branch from being re-reviewed
without end (the brief's own "the number of consecutive uncounted
merge-only rounds is bounded by a stated limit") without a second,
independently-tuned constant alongside FR-010's own cap — one number,
read from the same place FR-011 already reads it, governs both how many
rounds a PR gets and how many of them it may spend for free in a row.
*Acceptance:* a fixture PR at cap 3 (unraised) with three fixture
rounds already in `uncounted_rounds` (none counted, each driven by a
fresh merge landing between rounds): assert a fourth would-be
merge-only round is counted normally against FR-010's total instead of
taking FR-040's path, even though its own fixture plan still reports
`lines=0`. A second fixture with `GSP_CASE_ROUND_CAP=5` and a reason
(FR-015): assert the bound is 5 for that PR, not 3 — the fourth and
fifth consecutive merge-only round both still take FR-040's path, and
the sixth does not. A third fixture interleaves one counted round
between two merge-only ones: assert the consecutive count resets and
both merge-only rounds take FR-040's path.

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
*approach* — it still reads the findings file and the posted round
comment as text, never the case file, and a future unit may point it at
the case file instead; this one does not require it. **Narrowed in
v1.0.3:** this sentence read "it keeps working exactly as today" until
FR-019 added one check to that same text (does a refused line cite
evidence) and one `incidents.log` row. The id-accounting check, its
message and its exit 2 are untouched, the case file is still not read,
and the default exit code for every comment that accounts for its
findings is still 0 (OD-GSP-CONT-001-004). No change to
ENS-WORKFLOW-001 §2.3's round-3 `DECIDE` tag, to `stop_if_repeats`'s
existing "nothing new" aggregate check, or to any ENS-GSP-HARD-001 budget
(turn/wall-clock/circuit breaker) — FR-010's cap, now 3, coincides with
§2.3's budget instead of sitting above it, and still replaces none of
them. No automatic raise of that cap, and no raise at all without a
stated reason (FR-015) — nothing in this unit decides on its own that a
PR deserves a fourth round. No separate round budget for post-READY
AMENDMENT rounds: FR-015's reasoned override is the only route past cap
3 for one, and a budget of their own stays a process change against
ENS-WORKFLOW-001 (ENS-GSP-AMEND-001 §0.4). No change to the
spec-authoring loop `specloop` drives, and no change to FR-013/FR-014/
FR-016/FR-017 for it — those stay scoped to the PR-implementation
review/fix loop. FR-015's flag pair, and — from v1.0.25 — FR-033's own
grant pair and both pairs' presence in `specloop`'s own usage text,
alone now also govern `specloop` (issue #179), narrowed from the
blanket exclusion this sentence read before v1.0.5; v1.0.25 touches
only `specloop`'s argument loop and usage text, nothing past it. No
change to `ladder_for`, model
routing, `config.yaml`, `custom_providers/dashscope.json`,
ENS-GSP-TELE-001, or `agabuza/ensans-storefront`'s own workflow definition
(specs/README.md §1, constitution H-06).

Added by v1.0.3, for §4.5: no change to ENS-WORKFLOW-001 §3.2's
round-comment grammar and no fifth disposition word — a refusal that
cannot cite evidence becomes an `owner` line, which that grammar
already has (FR-016). No amendment to ENS-WORKFLOW-001 itself: FR-004a
is cited as the clause applied, never restated or widened, and H-06
puts any change to it out of this corpus's reach. No change to the
shared verdict schema (ENS-GSP-VERD-001) and no new case-file field
(FR-001) — FR-017's reopened finding is an ordinary `findings[]` entry,
and FR-018's two sets are printed, never persisted. No judgement of
whether a cited piece of evidence actually supports the refusal: the
check is syntactic and the next reviewer keeps that call (FR-018). No
automatic reopening, no automatic re-grading, and no label — the
reviewer reopens or does not. No new status: an unevidenced refusal is
still `refused` in the case file, not a severity downgrade and not a
silent `open`. No strict mode by default, and no change to `gsp
coverage`'s exit code for anything but an unevidenced refusal with
`GSP_REFUSAL_STRICT=1` set (OD-GSP-CONT-001-004). No evidence check on
`taken`, `accepted` or `owner` lines, and none on the findings file
itself — this unit reads the round comment only.

Added by v1.0.6, for §4.6: no change to the nine `classify_out` classes
themselves, to the verdict schema (ENS-GSP-VERD-001), or to FR-010's
round cap or its default — FR-022's bounded retry is a retry of the
SAME round, never a round of its own, and is never folded into or
allowed to compete with FR-015's reasoned-raise machinery for the cap
itself. No automatic retry for the `auth` or `fail` classes (FR-021) —
a rejected credential needs re-authentication, not a wait, and `fail`
is the one class this amendment has no evidence is retry-worthy. No
change to `specloop`'s own `goose_run` calls, its `halt()` convention,
or its two existing no-artifact exit-2 halts (§2, §3) — FR-025's table
documents them, it does not alter them. No new supersession guard on
`fix`, `ready` or `skeptic` — `stale_review_guard` already covers the
symmetric consumption-time case for those three (§2); FR-023 is the
posting-time counterpart for `review`/`specreview` alone. No change to
`post_review`'s own posting mechanics, to `case_build`, or to how a
disposition word is read (§4.5) — a SUPERSEDED or NOT_RUN round simply
never reaches either. No retry, demotion or rung change inside
`goose_run`'s own ladder walk beyond the one new return sentinel
(FR-021) — the retry FR-022 adds is a second, whole-ladder attempt at
the call site, never a change to how a single ladder walk behaves.

Added by v1.0.8, for §4.7: no "two consecutive clean rounds" gate
before READY — considered and rejected per the owner's own constraint,
because it adds a round to every PR, the opposite of this unit's goal
(FR-026 already states this). No severity-definition work — a MINOR,
MAJOR or BLOCKER still means what ENS-GSP-VERD-001's severity rubric
(ENS-GSP-VERD-001, FR-019..FR-022) already says; this unit reads a
severity, it does not define one. No auto-merge of any kind, by any
role, at any cap or grant — FR-033's grant raises a round cap, nothing
about who merges (H-05, M-01). No new disposition word and no change to
ENS-WORKFLOW-001's §3.2 grammar or §3.3 READY conditions (H-06) — the
deferred ledger and the ADDRESSED/NOT-ADDRESSED instruction both ride
inside the existing verdict markdown and round-comment grammar. No
cockpit display of the deferred ledger (ENS-GSP-COCKPIT-001's own, §3).
No change to FR-010's round-cap default, to FR-015's mechanism for a
raise requested before FR-031's stop, or to any severity's own
closure path (FR-004) beyond the contest FR-029 adds.

Added by v1.0.29, for §4.9: no change to ENS-GSP-QUOTA-001's own wait
for a platform-stated quota reset, or to FR-022's own in-round,
same-rung immediate retry (§4.6) — §4.9 adds a third, outer layer that
fires only once both have already exhausted themselves on an eligible
class, never a redefinition of either. No retry of any kind for `auth`,
`fail`, `context` or `action_limit`, and no retry of a `quota`
exhaustion under any `GSP_WAIT_MAX` value (FR-037) — a rejected
credential, an unclassified refusal, and the two classes FR-022
already clears with a fresh session stay exactly as retryable, or not,
as they are today. No automatic raise of `GSP_NOTRUN_BACKOFF_RETRIES`,
`GSP_NOTRUN_BACKOFF_BASE` or `GSP_NOTRUN_BACKOFF_BUDGET` — all three are
read once per round and nothing in this unit decides on its own that a
chain deserves a bigger budget than an operator gave it. No change to
FR-021's sentinel, FR-024's unified NOT_RUN disposition, or FR-025's
exit-code table — a delayed re-run that exhausts still exits through
the same code 5 NOT_RUN already uses, unconditionally. No change to
`gsp loop`, `gsp specloop` or `gsp build`'s own code: each inherits
§4.9 by calling `review`/`fix`, which gate themselves (§3).

Added by v1.0.36, for §4.10: no change to ENS-GSP-AMEND-001's own
eligibility threshold, light-recipe selection, or findings-file header
(FR-001 to FR-008) — this unit reads one plan call's existing output
and defines nothing of its own about when a delta counts as "light."
No second, independently-configured cap for consecutive uncounted
rounds — FR-043 reuses FR-010's own cap value, never a `GSP_*` variable
of its own. No change to FR-010's round-cap default, to FR-015's or
FR-033's own raise mechanisms, or to FR-030's churn cap — a merge-only
round is counted toward neither, and a churn finding inside one is
still an ordinary churn finding under FR-030, unchanged. No change to
the deferred ledger's own fields (FR-027) or to `gsp case`'s rendering
of it (FR-032) — FR-041 changes only whether a deferred-alone park
fires, never what the ledger holds or shows. No new owner decision
record (§0) — the one number this unit needs is FR-010's own, already
decided.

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

**Secondary observation, for OD-GSP-CONT-001-004 only** (v1.0.3): the
`refusal` rows FR-019 writes over the 14 days after §4.5 ships are the
record the owner reads before flipping FR-019's default to strict. It is
not a success metric for this unit — nothing in §4.5 targets a number of
refusals, and a round comment that cites evidence every time is the
outcome, not a count to drive down:

    gsp incidents summary 14
    gsp incidents recent 200 | grep -w refusal

`summary` groups the window by kind and result (the `refusal`/`warn`
count is the whole measure); `recent` lists the rows themselves, with
the PR, the round and the ids FR-019 recorded, so a suspected false
positive is read back against its own round comment.

A row the owner judges a false positive — a refusal whose reason an
opener could follow but FR-018's grammar did not match — is the reason
to amend FR-018's forms rather than to flip the default.

**Secondary metric, for §4.7 only (v1.0.8): token cost of a round 2+
review against round 1's.** The problem statement's own figure — a
re-review costs 72% of a first review, 0.82M tokens for rounds 2+
against 1.14M for round 1 — is an **October study**, measured before
FR-026's scoped feed, FR-027's deferred ledger or FR-030's churn cap
existed. It is carried forward here as the interim point of comparison
only, not as a saving this unit claims: the tool that would measure a
round's own per-call token cost directly, ENS-GSP-TELE-001's per-call
ledger (FR-025..FR-030), is still open as of this amendment (PR #267,
spec, and PR #276, implementation, both `OPEN`, unmerged — checked
live via `gh pr view 267 276 --repo agabuza/goose-config --json
state`), so no post-FR-026 figure exists yet to compare against it.
Until PR #276 merges, the October figure stands in; once it does, the
re-measure is `gsp metrics` (or the ledger's own report) read for
round>=2 `pr-review` calls before and after this unit's own rollout
date, the same before/after shape §6's primary metric already uses.
This unit's own token saving is therefore not claimed by this document
— it is named as a re-measurement to run once the ledger exists, per
the brief's own constraint that an older figure is re-measured, not
re-typed, once the tool to do so is in the tree.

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
6. `recipes/pr-review.yaml`, `recipes/pr-fix.yaml` and — from v1.0.3 —
   `recipes/spec-author.yaml` and `recipes/spec-review.yaml` have their
   `version:` bumped from the value on `main` (H-03).
7. The PR carries no secret, key or token, and `.gitignore` is unchanged or
   only extended, never narrowed.
8. `$GSP_CACHE/case/pr<N>.json` validates against FR-001's schema for every
   fixture in `tests/continuity`, and `gsp clean <pr>` removes it (FR-007).
9. FR-010's round cap fires identically whether driven by `gsp loop`,
   `gsp build`, or two independent manual `gsp review` invocations against
   the same PR (FR-010's second acceptance test) — the cap is per-PR state,
   never per-invocation.
10. The owner has reviewed and accepted, changed, or rejected
    OD-GSP-CONT-001-001, OD-GSP-CONT-001-002, OD-GSP-CONT-001-003 and
    OD-GSP-CONT-001-004 before the implementing PR is merged (§0); the
    PR MAY be opened and iterated on beforehand. This specification PR
    itself is never self-merged.
11. A cap raised without a reason is refused before any `goose_run`
    call, with a message naming ENS-WORKFLOW-001 §2.3, and every
    accepted raise leaves exactly one `round-cap`/`override` row in
    `$CACHE/incidents.log` carrying the role, the PR, the cap and the
    reason as given (FR-015).
12. Every refusal-evidence form in FR-018's table is exercised by a
    `tests/continuity` case, a prose-only refusal is reported as
    unevidenced, no `taken`/`accepted`/`owner` line is ever reported,
    `gsp coverage` warns and exits 0 by default, and exits 2 under
    `GSP_REFUSAL_STRICT=1` (FR-018, FR-019, OD-GSP-CONT-001-004).
13. Each of the four recipes §4.5 touches carries whichever of
    FR-016's or FR-017's instructions applies to it: `recipes/pr-fix.yaml`
    and `recipes/spec-author.yaml` carry FR-016's, and
    `recipes/pr-review.yaml` and `recipes/spec-review.yaml` carry
    FR-017's. Both reviewer recipes' `response.json_schema` blocks are
    byte-identical to `main`'s (ENS-GSP-VERD-001 is untouched).
14. ENS-WORKFLOW-001 is unchanged: no file under
    `agabuza/ensans-storefront` is touched by the implementing PR, and
    its §3.2 grammar is cited, never edited (H-06).
15. Every round a fixture drives through `review`/`fix` lands in exactly
    one of QUEUED, RUNNING, VERDICT, NOT_RUN or SUPERSEDED, by the files
    and exit code it leaves on disk — no fixture reaches a sixth outcome
    or exits `1` after a round or push was attempted (FR-020, FR-024).
16. A `GOOSE_NOTRUN_RC`-classed failure retries the same round number up
    to `GSP_NOTRUN_RETRIES` (default 1, provisional — OD-GSP-CONT-001-005)
    times without any call to `next_round`, and exhausting it resolves
    NOT_RUN naming the failure class and the attempt count; `auth` and
    `fail` are never retried, and a `quota`-classed exhaustion is never
    retried either when `GSP_WAIT_MAX=0` (FR-021, FR-022).
17. A round whose head moved between the review clone's sync and the
    posting check resolves SUPERSEDED, calls neither `post_review` nor
    `case_build`, and names both heads in
    `$CACHE/pr<N>-round<R>.superseded` (FR-023), and leaves no
    `pr<N>-round<R>.md` for `next_round` to count.
18. FR-025's exit-code list matches every `exit`/`return` reachable
    from `loop`, `specloop`, `review` and `fix`'s own blocks in
    `bin/gsp`, verified by one `tests/continuity` static-grep case; no
    code path in `review` or `fix` can exit `1` for a round that reached
    `goose_run` at all (FR-024, FR-025).
19. A round>=2 fixture under FR-026's diff-size cap receives the
    ADDRESSED/NOT-ADDRESSED instruction and the fix diff, not a full
    round; over the cap it receives today's full round unchanged
    (FR-026).
20. An out-of-diff finding lands in the case file's `deferred` array
    with a `reason`, never in `findings`, unless it is a BLOCKER or
    MAJOR; a settled (`fixed`/`wontfix`) id is never re-handed to a scoped
    reviewer and a reviewer output naming one is discarded (FR-027,
    FR-028).
21. A churn pattern (a new finding at an already-`fixed` finding's own
    `where`) is counted on its own total, separate from FR-010's round
    total, and reaching `GSP_CASE_CHURN_CAP` stops the loop through
    FR-011's existing mechanism, exit code 4, with the escalation file
    additionally naming every `deferred` entry (FR-030, FR-031).
22. `gsp case <pr>` and the READY comment both render the `deferred`
    array when it is non-empty and render neither section when it is
    empty; no cockpit file is touched (FR-032).
23. Once FR-031's stop is reached for a PR, FR-015's general
    `--round-cap`/`--round-cap-reason` pair is refused for that PR, and
    only FR-033's `--round-cap-grant <n>`/`--round-cap-grant-reason`
    pair (`n` <= 2) can raise it, writing a `round-cap`/
    `convergence-grant` incident row distinct from FR-015's `override`
    row (FR-033, OD-GSP-CONT-001-006).
24. One shared `checks_gate` fixture set covers all five original call
    sites (`ready`, `review`, `build`, `loop`, `specloop`): a failing
    check at the reviewed head refuses the clean READY from every one
    of them alike, per FR-034's own outcome text; a check
    still running reports "READY, checks pending" and writes no
    ready-ack from any of them; no checks configured leaves all five
    unaffected; a `gh` read that fails, or returns a head other than
    the one captured, reports "checks unknown" from any of them,
    never "READY, checks pending" and never a clean READY; and the
    same four outcomes hold whether `GSP_SKEPTIC` is `on` or `off`. A
    sixth call site, `feature)`, is added by this amendment (issue
    #181): two fixtures assert all four outcomes at the head
    `feature` captures, read off `feature`'s own completion line
    rather than a READY declaration — refuse, pending and unknown
    each replace that line with FR-034's own outcome text, and clear
    leaves it printed as today (FR-034).
25. A `timeout` or `transient` NOT_RUN exhaustion with
    `GSP_NOTRUN_BACKOFF_RETRIES` non-zero takes a delayed re-run instead
    of FR-025's code-5 exit, waiting the growing, budget-bounded delay
    FR-039 computes; with it unset or `0`, the chain exits exactly as
    it does on `main` (FR-035, FR-039).
26. A delayed re-run never changes the case file's round total and
    never calls `next_round` (FR-036).
27. `auth`, `fail`, `context`, `action_limit` and a `quota` exhaustion
    under any `GSP_WAIT_MAX` value never take the delayed path,
    whatever `GSP_NOTRUN_BACKOFF_RETRIES` is set to (FR-037).
28. Every delayed re-run writes exactly one `notrun-delay`/`retry`
    `incidents.log` row naming its own attempt number and delay,
    through the existing `incident()` helper (FR-038).
29. `GSP_NOTRUN_BACKOFF_BASE` and `GSP_NOTRUN_BACKOFF_BUDGET` default to 60
    and 1800 respectively when unset, and spending the budget resolves
    NOT_RUN and exits code 5 rather than taking a truncated wait
    (FR-039).
30. A PR at its round cap with a `ready_ack` on file and a fixture
    amendment plan reporting `lines=0` is admitted one further round
    through FR-040's path, that round's own number lands in
    `uncounted_rounds`, and FR-010's own total is unmoved; the same PR
    with the plan reporting any `lines` above 0 is refused exactly as
    `main` today (FR-040).
31. A PR whose last counted round was READY, carrying only `deferred`
    entries with no open or refused finding, is not parked by
    FR-011/FR-031 on their account alone; the same case file with one
    open or refused BLOCKER/MAJOR finding added is still parked
    (FR-041).
32. A BLOCKER/MAJOR finding raised inside an uncounted merge-only round
    lands in `findings` as an ordinary open item, and the next round for
    that PR is counted normally rather than attempting FR-040's path
    again (FR-042).
33. A PR with FR-010's own round cap worth of consecutive entries
    already in `uncounted_rounds` has its next would-be merge-only round
    counted normally even when the amendment plan still reports
    `lines=0`; a counted round between two merge-only ones resets the
    consecutive count (FR-043).

**History:** see specs/changes/, newest v1.0.38
