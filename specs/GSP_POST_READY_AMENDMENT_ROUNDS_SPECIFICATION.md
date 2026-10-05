# GSP Post-READY Amendment Rounds

**Specification ID:** ENS-GSP-AMEND-001
**Status:** Proposed — binds drafting nothing: building the implementing PR
MAY begin once this specification reaches Ready, per the owner's standing
2026-10-01/2026-10-05 instructions not to wait on merge for the high-impact
backlog. This unit opens no owner decision (§0.6) — the single thing that
still blocks MERGE of the implementing PR is the universal one, specs/
README.md house rule 5 (nothing merges without the owner).
**Version:** 1.0.4

## 0. Scope notes and open questions

Recorded here so a reviewer can see what was resolved by evidence and what
is a deliberate specification choice, without hunting through §2/§4 prose.

**0.1 "The last READY head" already has a name and a file: it is issue
#67's own instruction to reuse it.** `ready_ack_write`/`ready_ack_sha`/
`ready_ack_current` (`bin/gsp:201-220`, ENS-GSP-HARD-001 FR-014/FR-015/
FR-017, merged) already record exactly this: `specloop` and `loop` call
`ready_ack_write "$pr" READY "$(head_of ...)"` the moment a round returns
`READY` (`bin/gsp:4348`, `4442`), and both loops already check
`ready_ack_current` before spending anything (`bin/gsp:4268`, `4423`).
This unit adds **no new checkpoint file** — it reads the one checkpoint
#52 already writes, from the one place both loops already read it: the
`review)` command itself (`bin/gsp:2692` onward), which `gsp review`,
`gsp loop` (via `"$0" review "$pr"`, `bin/gsp:4438`) and — because
`specreview)` (`bin/gsp:4055-4063`) is `exec "$0" review "$@"` with
`GSP_REVIEW_RECIPE=spec-review` — `gsp specreview`/`gsp specloop` all run
through without exception.

**0.2 Both recipes are in scope, and the evidence says spec-review is the
larger offender, not an afterthought.** Issue #67 names PR #209 and PR
#225 as its two worst cases. Checked live (§2): PR #209's branch is
`spec/ens-remind-001` and PR #225's is `spec/confirm-email-qa-format` —
both are spec-only PRs, reviewed through `gsp specreview`/`gsp specloop`
on the `spec-review` recipe, not `pr-review`. A design that only touched
`pr-review` would miss the two PRs issue #67 leads with. §3/§4 therefore
scope both `pr-review` and `spec-review`, and the mechanism is written
once, generically, keyed off whichever recipe name `review)` is already
running (§4.2) rather than hard-coded to either.

**0.3 "The diff since that head" and "the previously reviewed set" are
defined against the READY head, not the immediately preceding round.**
`review)` already computes `prev_sha=$(reviewed_head "$pr")`
(`bin/gsp:2854`) — the head the single most recent POSTED round saw —
and hands it to the recipe as `previous_reviewed_sha` for the model's own
delta read (recipes/pr-review.yaml step 3, recipes/spec-review.yaml step
3). That stays exactly as it is (§4.2 FR-005 does not touch it): it is
the right scope for what the model re-reads. It is the WRONG scope for
the eligibility check, because `reviewed_head` advances on every POSTED
round, READY or not. If an amendment round returns `ISSUES` and a second
small commit lands, `reviewed_head` would already equal that amendment
round's own head — checking eligibility against it would always see a
tiny delta and never escalate, no matter how much had accumulated since
the PR was actually last acknowledged READY. §4.1's eligibility check is
therefore computed against `ready_ack_sha` cumulatively — every time,
regardless of how many ISSUES-amendment rounds ran in between — so a
sequence of small post-READY commits cannot each individually clear the
line/file budget while together exceeding it. "The previously reviewed
set" (the files the delta must stay inside) is defined the same way: the
files touched between the PR's merge-base and `ready_ack_sha`, i.e. every
file the PR contained the moment it was last acknowledged READY — not
just the files the single most recent round happened to read.

**0.4 This does not redefine ENS-WORKFLOW-001, by the same reasoning
ENS-GSP-CALIB-001 §0.2 and ENS-GSP-HARD-001's READY-ack mechanism used.**
specs/README.md house rule 6 puts behaviour visible to the storefront
workflow out of scope for a change here, reserving "a change here may
harden how `gsp` runs that workflow." Per the problem statement's own
non-goal, this unit does not touch how ENS-WORKFLOW-001 §2.3 counts
rounds: an amendment round still calls `next_round` (`bin/gsp:1483`)
exactly as a full round does, still consumes one of the sequence numbers
`is_decide` (`bin/gsp:1392`) and the recipes' own round-budget
instruction read against, and still gains ` - DECIDE` at round >= 3 with
a BLOCKER/MAJOR surviving, unchanged. What this unit changes is only
WHAT a round reads, WHICH recipe and tier runs it, and HOW it is
labelled — never whether it counts, and never the three-round budget or
the owner-merge gate (ENS-WORKFLOW-001 §5). Counting amendment rounds on
a separate budget, or outside §2.3 entirely, is the process change the
problem statement names as a follow-up: it needs its own spec PR against
`agabuza/ensans-storefront`'s ENS-WORKFLOW-001, is not implemented here,
and is not implied by anything in §4.

**0.5 Owner-state labels (issue #26) are untouched.** Nothing in §4 adds,
renames or reads a label on the PR itself; "amendment" is a word in the
findings file and `fallback.log`'s own `recipe` column (§4.2 FR-006),
never a GitHub label.

**0.6 Open: none — and why this unit opens no owner decision.** Every
number this unit needs is already fixed by the problem statement itself:
the escalation threshold (200 lines, overridable), the tier (STANDARD,
already a named tier in `libexec/models.json`), and the success-metric
target (§6, stated by the owner's own issue, not left blank the way issue
#66 left ENS-GSP-CALIB-001's target blank — that is why that unit needed
OD-GSP-CALIB-001-001 and this one does not). The remaining choices — the
cumulative-since-`ready_ack_sha` scope (§0.3), two light recipes instead
of one generic one (§3), and `gsp decide`'s per-finding filenames
carrying the round number (§4.4 FR-011, closing a collision this unit
found in the existing `decide_packet`, §2) — are specification-level
engineering judgement, the same kind ENS-GSP-CALIB-001 §4 made for its
percentile formula without an OD. `GSP_AMEND_DISABLE=1` (§4.2 FR-007) is
the escape hatch if the owner later wants the mandatory default made
opt-in instead, mirroring `GSP_NO_FALLBACK`'s precedent; nothing here
needs that decision made before merge.

## 1. Purpose

Issue #67 measured the storefront loop 2026-09-28 → 10-05 and found about
27% of review rounds (10 of 37) were full re-reviews of a PR that had
already reached READY — triggered by new commits landing one at a time
after the owner or QA pushed a decision or correction into an already-
acknowledged PR. #52's `ready_ack` already records exactly the head that
was acknowledged; nothing currently asks whether a NEW round is reviewing
a tree that is a small, already-scoped step past that head, or a whole
PR for the first time. Every round pays the same price either way: a
full frontier read of the whole diff. This unit makes `gsp` ask that
question once, cheaply, before spending a full round on an answer the
PR has already earned once.

## 2. Evidence

All figures below were checked live against `agabuza/ensans-storefront`
on GitHub (`gh pr view`/`gh api`, read-only, 2026-10-05) and against
`~/.local/share/goose/sessions/sessions.db` (read-only, same date), not
assumed from the problem statement.

- **The local findings cache the problem statement's own re-measure line
  points at is not durable, and the re-measure command must not use
  it.** `bin/gsp` says so of itself: "GitHub is the review surface...
  The local cache is a mirror, not the source of truth" (`bin/gsp`,
  comment above `GSP_MARK`). Checked: `~/.cache/gsp/pr*-round*.md`
  currently holds 27 round files across 10 PRs, several with mtimes
  inside the 2026-09-28→10-05 window, even though those same PRs'
  GitHub-posted review history (below) shows more rounds than survive
  locally — e.g. PR #209 has 7 `gsp:review` entries on GitHub; the local
  cache's copy of round 1-4 for that PR no longer matches what was
  posted. §6's re-measure command reads GitHub, not the cache.
- **The two PRs issue #67 names by number are both spec-review PRs, not
  pr-review PRs.** `gh pr view 209 --json headRefName,title` →
  `spec/ens-remind-001` / "spec: add Booking Reminders Specification
  (ENS-REMIND-001)". `gh pr view 225` → `spec/confirm-email-qa-format` /
  "spec+impl(confirm): ... owner QA: dual-part HTML email...". Both run
  through `gsp specreview`/`gsp specloop`, which force
  `GSP_REVIEW_RECIPE=spec-review` (`bin/gsp:4060`) — confirming §0.2.
- **The post-READY re-review pattern is real and reproducible from
  GitHub's own posted review history**, read via
  `gh pr view <pr> --repo agabuza/ensans-storefront --json reviews
  -q '.reviews[] | select(.body | test("gsp:review")) | [.submittedAt,
  .body] | @tsv'`, verdict line extracted from each body:
  - **PR #209** (`spec-review`): round 1 `READY` (09-26 23:28), round 2
    `ISSUES: 1`, round 3 `READY` (09-27 07:51), round 4 `READY` (09-27
    22:16) — then three MORE full rounds, each re-confirming `READY`,
    at 09-28 19:19, 21:16 and 21:36 (rounds 5-7, all ` - DECIDE` per the
    existing round>=3 instruction). Three full reviews of an
    already-twice-READY PR within roughly two hours of each other.
  - **PR #225** (`spec-review`): round 1 `ISSUES: 1` (10-04 21:27),
    round 2 `READY` (21:30) — then rounds 3-6 (21:41-22:34), alternating
    real `ISSUES` findings (round 3: `ISSUES:2`, round 5: `ISSUES:6`,
    both with genuine MAJOR findings — not every post-READY round is
    pure waste) and `READY` again (rounds 4, 6), all within about an
    hour, as each of several QA/implementation commits landed on the
    same already-READY PR.
  - **PR #210** (`pr-review`, `feat/booking-reminders`): round 3 `READY
    - DECIDE` (09-27 01:38), then round 4 `ISSUES: 1 - DECIDE` a day
    later (09-28 04:30) and round 5 `READY - DECIDE` (09-28 07:36) —
    confirming the pattern is not spec-review-only.
  - **PR #222** (`spec-review`, `spec/confirm-owner-decisions`): round 2
    `READY` (10-02 17:14), round 3 `READY` again six minutes later
    (17:30) over one MINOR finding.
  Summed over just these four named PRs: 21 posted rounds, 10 of them
  after that PR's own first `READY` — the same numerator issue #67
  reports (10), over a narrower, independently-checked denominator (21
  vs. its reported 37 across the full week). The direction and the two
  leading examples are independently confirmed; the exact 10/37 is
  carried as issue #67's own count, not re-derived to every PR in the
  window here (§6 states the baseline accordingly).
- **The real token cost of a post-READY round matches or exceeds the
  problem statement's ~0.5M estimate.** Sessions are attributable by
  `working_dir` (ENS-GSP-CALIB-001 §2 established this; `review)` fetches
  a dedicated clone per PR at `$REVIEWS/review-pr<N>`). Joining
  `sessions`/`usage_ledger` for `working_dir LIKE '%review-pr209%'`:
  PR #209's three post-READY rounds (09-28) each attributed 913,937 /
  1,110,220 / 474,610 input tokens to their primary session (plus a
  smaller paired session each, 143,840 / 60,344 / 23,253 — consistent
  with the recipe's permitted `delegate` subagent). Two of the three
  post-READY rounds cost MORE than the problem statement's ~0.5M
  estimate, not less: this unit's cost case is, if anything,
  understated by that estimate.
- **`max_turns_floor`/`timeout_for` key on the recipe name by an explicit
  case arm, and a new recipe name with no arm falls to their silent
  default.** `max_turns_floor` (`bin/gsp:787-796`) and `timeout_for`
  (`bin/gsp:765-776`) both switch on `$1` (the recipe) with named cases
  for `spec-author`, `spec-review|spec-verify|spec-draft`, `pr-review`,
  `pr-fix`, `impl`, and a catch-all `*` of floor 8 / 600s. A brand-new
  recipe named, say, `pr-review-amendment` would fall straight into that
  catch-all — floor 8 turns is not enough to read even a 200-line diff
  and would route every amendment round into ENS-GSP-CALIB-001 FR-010's
  `PARTIAL` marking, defeating this unit's own point. §4.2 FR-008 closes
  this.
- **`gsp decide`'s raw material already exists, but collides on itself
  across rounds.** `decide_packet` (`bin/gsp:1423-1442`) already writes
  one proposed decision record per `### F<n> - OWNER` finding to
  `$CACHE/decisions/pr$pr-$n.md` — keyed on the finding number `F<n>`
  alone, with no round number in the filename. An OWNER finding
  re-raised as `F1` in a later round (the problem statement's own "owner
  decisions... landing one at a time" scenario) silently overwrites the
  earlier round's record at the same path. The round>=3 `DECIDE` branch
  is reached from six commands: `define`, `build`, `specnew`, `feature`,
  `loop`, and `specloop`. `decide_packet`'s own `pr$pr-$n.md` collision
  stays open: §4.4 adds a differently named `gsp decide` record set and
  does not change that existing branch. `$CACHE/decisions` is otherwise
  read by nothing in `bin/gsp` or `libexec/` — a write-only side effect
  today.

## 3. Scope

In scope: a new `libexec/gsp-amendment` Python module (house rule 2) for
the ancestor/delta/file-set/escalation computation; `bin/gsp`'s
`review)` command (`bin/gsp:2692` onward, specifically the recipe/tier
selection immediately after `r=$(next_round "$pr")` at `bin/gsp:2810`
and ahead of the existing `GSP_REVIEW_AUTOTIER` block at `bin/gsp:2812-
2838`); `max_turns_floor` (`bin/gsp:787-796`) and `timeout_for`
(`bin/gsp:765-776`); two new light recipes, `recipes/pr-review-
amendment.yaml` and `recipes/spec-review-amendment.yaml`; a new top-level
`gsp decide <pr>` command built on `decide_packet`'s existing per-finding
record shape (`bin/gsp:1423-1442`); a new `tests/amendment` file sourced
by `tests/run` alongside `hardening`, `telemetry` and `calibration`. Out
of scope: ENS-WORKFLOW-001's round-counting/`DECIDE`-escalation mechanics
and the owner merge gate (§0.4, non-goal per the problem statement);
owner-state labels, issue #26 (§0.5); the `ready_ack` checkpoint's own
file format (ENS-GSP-HARD-001 FR-014, reused verbatim, §0.1); the
calibration formula or static floor VALUES (ENS-GSP-CALIB-001 §4/§5,
unedited — only the two floor CASE ARMS this unit's own new recipe names
need, §4.2 FR-008); `GSP_REVIEW_AUTOTIER`'s own opt-in tiering of round
>= 2 (unchanged; §4.2 FR-005 documents how the two mechanisms share
`REVIEW_OVERRIDE` without conflicting); any requirement of
ENS-GSP-HARD-001, ENS-GSP-TELE-001 or ENS-GSP-CALIB-001, none of whose
own specification text this unit edits. The gate is `bash tests/run`
(specs/README.md §3).

## 4. Requirements

### 4.1 Ancestor/delta/escalation computation

| ID | Requirement |
|---|---|
| **FR-001** | Pure plan function: ancestor, cumulative delta, file superset. |
| **FR-002** | Escalation decision from FR-001's plan and a line threshold. |
| **FR-003** | CLI entry point; JSON result; no mutation, no network. |

**FR-001.** `libexec/gsp-amendment` exposes a function that, given a git
working tree readable from the current process, a base ref, a
`ready_sha` and a `head_sha`, returns: whether `ready_sha` is an ancestor
of `head_sha` and not equal to it (`git merge-base --is-ancestor`,
treating a missing or equal `ready_sha` as "not eligible" rather than an
error); the combined added+deleted line count between `ready_sha` and
`head_sha` (`git diff --shortstat`); and the set of file paths touched
between `ready_sha` and `head_sha` that were NOT already touched between
`merge-base(base, ready_sha)` and `ready_sha` (§0.3's "previously
reviewed set" — computed fresh each call, never cached, consistent with
ENS-GSP-CALIB-001 §4.1 FR-003's own "audit artefact, not a staleness
layer" stance on its cache).
*Acceptance:* a fixture git repository with a base commit, a `ready_sha`
three commits later touching files A and B, and a `head_sha` two commits
past that touching only A; assert ancestor=true, the reported line count
matches `git diff --shortstat ready_sha..head_sha`, and the new-files set
is empty. A second fixture whose last commit adds file C; assert the
new-files set is exactly `{C}`. A third fixture where `ready_sha` is NOT
an ancestor of `head_sha` (a force-push/rebase case — the branch's own
history was replaced); assert ancestor=false and no delta is computed.

**FR-002.** A pure function takes FR-001's plan and a line threshold
(default 200, `GSP_AMEND_MAX_LINES` overrides it — the problem
statement's own stated default) and returns `amendment` when ancestor is
true, the line count is at or below the threshold, AND the new-files set
is empty; otherwise `escalate`, carrying a one-line reason (`not an
ancestor`, `N lines > threshold`, or the specific new file path(s)) for
`bin/gsp` to log.
*Acceptance:* a fixture plan with ancestor=true, lines=150, no new files,
threshold=200 → `amendment`. A second with lines=250 → `escalate`, reason
names 250 and 200. A third with lines=10 but one new file → `escalate`,
reason names the file. A fourth with ancestor=false → `escalate`, reason
`not an ancestor`, regardless of line count.

**FR-003.** `libexec/gsp-amendment` is callable as `python3 libexec/
gsp-amendment --plan --repo-dir <path> --base <ref> --ready-sha <sha>
--head-sha <sha> [--max-lines N]`: `--max-lines` itself defaults to
`${GSP_AMEND_MAX_LINES:-200}` when the flag is omitted — never a bare
argparse default of `200` that would make FR-002's documented env-var
override dead on every call `review)` makes, since FR-004 never passes
`--max-lines` explicitly. It runs FR-001 and FR-002 against
that one repository and prints a single JSON object
(`{"ancestor": bool, "lines": int, "new_files": [...], "decision":
"amendment"|"escalate", "reason": str}`) to stdout, nothing else. It
performs no network call and no write of any kind — a read-only query
over an already-checked-out tree, matching `review)`'s existing
read-only review clone.
*Acceptance:* run the CLI against a fixture repository reproducing
FR-002's `amendment` case; assert stdout parses as JSON with
`decision == "amendment"`. A second run reproducing the `escalate` case
for a new file; assert `decision == "escalate"` and `reason` names that
path. A third run against a path that is not a git repository; assert a
non-zero exit and a message on stderr, never malformed JSON on stdout.
A fourth run sets `GSP_AMEND_MAX_LINES=50`, omits `--max-lines`, and
reproduces a 75-line delta; assert `decision == "escalate"` with reason
naming `75` and `50` — proving the env var, not a hidden `200`, is the
effective threshold when the flag is absent.

### 4.2 Amendment round selection inside `review)`

| ID | Requirement |
|---|---|
| **FR-004** | Call FR-003 when a `ready_ack` exists; log the decision. |
| **FR-005** | On `amendment`: light recipe name, STANDARD tier override. |
| **FR-006** | Findings file carries an AMENDMENT header; escalation as-is. |
| **FR-007** | `GSP_AMEND_DISABLE=1` forces every round onto the full path. |
| **FR-008** | `max_turns_floor`/`timeout_for` gain arms for the new recipes. |

**FR-004.** Immediately after `r=$(next_round "$pr")` (`bin/gsp:2810`)
and before the existing `GSP_REVIEW_AUTOTIER` block (`bin/gsp:2812-
2838`), `review)` first hoists
`review_recipe=${GSP_REVIEW_RECIPE:-pr-review}` from its current later
assignment, then reads `ready_ack_sha "$pr"` (`bin/gsp:208`, already
called by `loop`/`specloop` before this point, §0.1). When it is
non-empty, it calls FR-003 in the already-fetched `$REVIEW` clone
against `refs/remotes/origin/$base_branch` — the SAME ref and the SAME
`$base_branch` variable `review)` itself already resolved with `gh pr
view` and freshly fetched into `$REVIEW` earlier in this same
invocation, on every round, not only at clone creation
(ENS-GSP-CONT-001 FR-013, `bin/gsp:2750-2759`) — with `--repo-dir
"$REVIEW" --base "refs/remotes/origin/$base_branch" --ready-sha
"$ack_sha" --head-sha "$(current_head "$pr")"`. This reuses
`$base_branch` rather than calling `gh pr view` a second time, and it
means FR-003's merge-base is never computed against a base ref frozen
at whatever commit `$REVIEW` happened to hold when the clone was first
made: ENS-GSP-CONT-001 FR-013 already fetches `$base_branch` fresh on
every `review)` invocation, specifically so a reviewer (and now this
unit's own eligibility check) never judges against a stale base. It
MUST NOT pass the global `$BASELINE_REF`. Its `decision` and `reason`
are logged via `note` either way (`note "amendment: ..."` or
`note "escalating to a full round: <reason>"`), so a `gsp loop` run
shows which path every round took without reading a findings file. A
non-zero FR-003 exit, or a `head_sha` absent from `$REVIEW`, is treated
as `escalate`, logged via `note`, and is never fatal. When
`ready_ack_sha` is empty (no PR has ever reached READY), §4.1 is not
called and the existing full-round path is unchanged — this is the
common case today and stays exactly as fast.
*Acceptance:* drive `review)` against a fixture PR with no `ready_ack`
file; assert FR-003 is never invoked (stub records zero calls) and the
existing recipe/tier selection is unchanged. A second, stacked fixture
PR has a base distinct from `$BASELINE_REF`; assert
`refs/remotes/origin/$base_branch` (not `$BASELINE_REF`, and not a
second `gh pr view` call) is passed to FR-003 as `--base`. A third
fixture advances `$base_branch` between the PR reaching `ready_ack`
and this round's own invocation; assert FR-003 is called against the
post-advance sha, never the sha `$base_branch` pointed to when
`$REVIEW` was first cloned. With a seeded `ready_ack` and a fixture
`$REVIEW` clone reproducing FR-002's `amendment` case, assert a `note`
line names "amendment". A fourth with the `escalate` case asserts a
`note` line names "escalating" and the reason.

**FR-005.** With `review_recipe` assigned by FR-004 before this selection,
when FR-004's call returns `amendment`, `review)` resolves
`amend_recipe="${review_recipe}-amendment"` and uses it in place of
`review_recipe` for the rest of the round ONLY when
`recipes/${amend_recipe}.yaml` exists; a missing file is not an error —
it logs a `note` and falls back to the full recipe, so a future caller
that sets `GSP_REVIEW_RECIPE` to some third recipe with no amendment
counterpart degrades safely rather than failing. When an amendment
recipe is selected, `review)` sets `REVIEW_OVERRIDE=(--provider
"${GSP_AMEND_PROVIDER:-chatgpt_codex}" --model "${GSP_AMEND_MODEL:-gpt-
5.6-terra}")` (STANDARD tier in `libexec/models.json`) UNLESS
`REVIEW_OVERRIDE` is already non-empty — the same guard
`GSP_REVIEW_AUTOTIER`'s own tiering already uses
(`${#REVIEW_OVERRIDE[@]} -eq 0`, `bin/gsp:2825`) — so an explicit
`--provider`/`--model` pin from the caller still wins outright. When an
amendment recipe IS selected for this round, the existing
`GSP_REVIEW_AUTOTIER` block (`bin/gsp:2812-2838`) is skipped entirely
for that round: both mechanisms write `REVIEW_OVERRIDE`, and running
both would make autotier's own re-evaluation silently clobber the
tier this FR just set. When FR-004 returned `escalate` (or found no
`ready_ack`), `GSP_REVIEW_AUTOTIER`'s existing behaviour is reached
exactly as it is today, completely unmodified.
*Acceptance:* with a fixture asserting `recipes/pr-review-amendment.yaml`
exists and FR-004 returns `amendment`, assert `goose_run` is invoked
with that recipe name and with `--provider chatgpt_codex --model
gpt-5.6-terra`. A second run with `GSP_REVIEW_PROVIDER`/`_MODEL` already
set (non-empty `REVIEW_OVERRIDE`) asserts that pin survives unchanged.
A third run with `GSP_REVIEW_AUTOTIER=1`, round >= 2 and an `amendment`
decision asserts autotier's own file/line probe (`gh pr view ... --json
files`) is never called for that round. A fourth run against
`GSP_REVIEW_RECIPE=spec-review` and a fixture asserting `recipes/spec-
review-amendment.yaml` exists reproduces the same selection for the spec
path.

**FR-006.** Before `post_review` publishes the findings file (the
existing extraction at `bin/gsp:2894-2896`, ahead of the `<!-- gsp:
reviewed ... -->` trailer already appended at `bin/gsp:2924`), an
amendment round's `$out` gains one line strictly below the `## Verdict`
value. The line is appended only AFTER `mark_verdict_partial`
(ENS-GSP-CALIB-001 FR-010, `bin/gsp:1411-1421`) has run, so it can never
occupy the first non-blank line that function replaces:
`AMENDMENT round: cumulative delta since <ready_sha> (<C> lines) — light
review (decision conformance, contradictions, gates).` The recipe passed
to `goose_run` remains the selected `*-amendment` name, so its existing
fallback ladder writes that amendment name to `fallback.log`'s `recipe`
column (`bin/gsp:1111`, `1163`). An escalated round's findings carry no
such line and are byte-identical to today's full-round output —
escalation is defined as "behaves exactly like a full round," not "a full
round that mentions it almost wasn't." A round with no `ready_ack` at
all (the common case) is likewise untouched.
*Acceptance:* FR-005's first fixture (amendment selected, lines=150,
2 files); assert `$out` contains the `AMENDMENT round:` line with the
actual `ready_ack_sha`, cumulative 150-line budget and an
`*-amendment` fallback recipe value, with the findings body beneath it
byte-identical to what the model produced. A partial fixture asserts the
`PARTIAL` replacement is the verdict value and the AMENDMENT line remains
strictly below it. A third fixture (escalated) asserts `$out` contains no
such line and is identical to a full round's output on the same input. A
fourth fixture (no `ready_ack`) makes the same assertion as the third.

**FR-007.** `GSP_AMEND_DISABLE=1` short-circuits FR-004 before any call
into FR-003: every round proceeds exactly as it does today, regardless
of `ready_ack` state, mirroring `GSP_NO_FALLBACK`'s existing "one
deliberate escape hatch, one env var" precedent.
*Acceptance:* with `GSP_AMEND_DISABLE=1` and a seeded `ready_ack`
reproducing FR-002's `amendment` case, assert FR-003's CLI is never
invoked and the round runs the full recipe at the full tier.

**FR-008.** `max_turns_floor` (`bin/gsp:787-796`) gains two case arms:
`pr-review-amendment` returns the same floor as `pr-review` (25), and
`spec-review-amendment` returns the same floor as `spec-review|spec-
verify|spec-draft` (25); neither existing arm or its value changes.
`timeout_for` (`bin/gsp:765-776`) gains the
matching two arms, each returning the same timeout as its full
counterpart (1500s for both). Both new recipe names are left to
ENS-GSP-CALIB-001's existing calibration machinery exactly as every
other recipe is (`recipe_title`/`max_turns_resolve`, unmodified) — they
are calibrated as their own, independent cohort once traffic exists,
and use these floors as the small-sample fallback (ENS-GSP-CALIB-001
FR-002) until then, never the `*` catch-all's floor of 8.
*Acceptance:* unit tests call `max_turns_floor pr-review-amendment` and
`max_turns_floor spec-review-amendment`, asserting `25` for both, and
`timeout_for` for both, asserting `1500` for both. A regression test
calls both functions for every EXISTING case arm's recipe name and
asserts their values are byte-identical to `main` (no existing floor or
timeout moves).

### 4.3 Light recipe content

| ID | Requirement |
|---|---|
| **FR-009** | Two new recipes: decision conformance, contradiction, gates. |
| **FR-010** | Verdict vocabulary and round-budget instruction unchanged. |

**FR-009.** `recipes/pr-review-amendment.yaml` and `recipes/spec-
review-amendment.yaml` are new recipe files (house rule 3: a new file's
`version:` starts at its own value; no existing recipe's version moves
for this FR). Their `title:` values are respectively `PR Reviewer
(amendment)` and `Specification Reviewer (amendment)`, distinct from
those of their full counterparts, so ENS-GSP-CALIB-001's title-keyed
calibration and `gsp usage` report each as an independent cohort. Each
accepts the same `pr`/`repo`/`round`/`reading`/`focus`/
`previous_reviewed_sha`/`case_file`/`constitution`/`decisions`/
`prior_findings` parameters its full counterpart does (so `review)`'s existing
argument-building code at `bin/gsp:2883-2890` needs no branch on which
recipe is running), but its `reading` default and its instructions are
narrowed: it reads ONLY the diff `previous_reviewed_sha..HEAD` (never
the whole PR) and ONLY the clauses `{{ decisions }}` names plus
whatever `reading_for_body` resolved for THIS round's PR body
(unchanged mechanism, `bin/gsp:2870`) — never a cold read of the full
specification or the full original diff. Its four checks, in order,
are: (a) DECISION CONFORMANCE — does the delta do what every decision
named in `{{ decisions }}` with state `accepted`/`resolved` actually
requires, with the same OWNER-finding exemption `pr-review.yaml`'s
existing "A finding that questions a decision recorded as accepted...
is OWNER by definition" rule already uses; (b) CONTRADICTION — does
the delta contradict a clause the reading pack names or a decision it
does not name; (c) GATES — does the PR body's own §3.2 gates block
still match what actually ran (reusing `wfcheck`'s existing section
3.2 check, never re-running the gate itself); (d) ADDED-LINE
MECHANICS — the mechanical rules `{{ constitution }}` itself states
for changed lines (in this corpus that is the 80-column limit, the
`recipes/` `version:`-bump rule and the execute-mode rule, §3 house
rules 1 and 3; in a repository whose `{{ constitution }}` is a
different document — the storefront's own ENS-WORKFLOW-001, when
`review)` runs against `$GSP_MAIN`, §0.4 — (d) checks whatever THAT
constitution states instead, never these three fixed checks by name).
These are line checks on the delta, not a frontier re-read. It
explicitly does NOT re-run the remaining full house-rule/style sweep
(section b of `pr-review.yaml`'s "WHAT TO CHECK") or the RECORD
finding (`pr-review.yaml`'s finding (d)) — those were already cleared
by the full round that reached `ready_ack_sha`, and the delta is too
small and too file-contained to have reopened them.
*Acceptance:* both recipe files parse as YAML, carry their distinct titles
and declare every parameter `review)` passes. A lint check (new, alongside
the existing "every recipe parses as YAML" gate) asserts each instructions
block's (d) names `{{ constitution }}` as the source of its mechanical
rules — never a hard-coded column count, file pattern or check name —
and contains neither literal strings used by the full recipes' remaining
house-rule or RECORD-finding sections, so a future edit cannot silently
widen the light recipe back into a full one, or hard-code a rule this
repository's constitution does not state, without that change being
visible in a diff of this check's expected strings.

**FR-010.** Both new recipes emit the identical `## Verdict` /
`## Findings` / `## Coverage` / `## Not verified` shape `pr-review.yaml`/
`spec-review.yaml` already define, with the identical verdict
vocabulary (`READY` or `ISSUES: <count>`, ` - DECIDE` appended at round
>= 3 with a BLOCKER/MAJOR surviving) — so every existing downstream
reader (`is_decide`, the seven `READY`-grep call sites (`bin/gsp:3271,
3543, 3757, 3891, 3962, 4345, 4440`, re-verified against this branch —
ENS-GSP-CALIB-001 §2's own count is inherited from an earlier line
count and is not re-derived here), `decide_packet`) needs no change to
understand an amendment round's output.
*Acceptance:* a fixture amendment-round output using each vocabulary
form (`` `READY` ``, `` `ISSUES: 2` ``, `` `ISSUES: 1 - DECIDE` ``)
is correctly read by the existing `is_decide` and the existing `grep -qE
'^[[:space:]]*`?READY'` pattern, unmodified.

### 4.4 `gsp decide <pr>`

| ID | Requirement |
|---|---|
| **FR-011** | Gather every open OWNER/OD/DEC item for a PR; write one packet. |
| **FR-012** | "Open" definition, shared with the spec index's own states. |
| **FR-013** | Read-only, zero model calls, like `gsp findings`/`gsp wfcheck`. |

**FR-011.** `gsp decide <pr>` is a new top-level command. It reads every
`### F<n> - OWNER` finding from EVERY round posted on the PR — not only
the round that triggered a `DECIDE` escalation — from `gh api repos/
<repo>/pulls/<pr>/comments --paginate`, `gh pr view <pr> --comments`, and
from each `gsp:review` review body's `Findings not anchorable to the diff`
section fetched through `gh api repos/<repo>/pulls/<pr>/reviews --paginate`.
The latter is required because `gsp-review-io post` puts a finding whose
`path:line` is outside the diff into that review body rather than either
comment endpoint. It also reads every `OD-*`/`DEC-*` id the PR body names.
It maps each comment's `pull_request_review_id`, and each directly read
non-anchorable finding, to that review body's `gsp:review round=N` marker
before naming the record, then reuses `pr_body_file`/`decisions_for_body`
(`bin/gsp:1460-1471`, unmodified). It
writes one proposed decision record per still-open OWNER finding to
`$CACHE/decisions/pr$pr-round$r-$n.md` — the round number included in
the filename, closing the collision §2 found in `decide_packet`'s
existing `pr$pr-$n.md` naming, so an `F1` raised in round 2 and again in
round 5 keeps two records, not one overwriting the other — reusing
`decide_packet`'s existing record fields (`id`, `title`, `status`,
`decided_by`, `date`, `scope`, `supersedes`, `enforced_by`,
`revisit_when`) verbatim. It then prints ONE consolidated list to
stdout: every gathered OWNER finding (round, id, title, the PR's own
default) and every PR-body-named `OD-*`/`DEC-*` id with its current
registered state (via `spec_index decision`, `bin/gsp:1460` pattern),
grouped so the owner can read every open item for this one PR in a
single sitting and land their decisions as one commit — directly
answering the problem statement's "owner decisions... landing one at a
time" complaint. `decide_packet`'s own call sites (the round>=3 `DECIDE`
branch inside `loop`/`specloop`) are unchanged; `gsp decide` is an
additional, on-demand, whole-PR-history view, not a replacement for the
per-round packet printed at escalation time.
*Acceptance:* a fixture PR with OWNER findings in rounds 2 and 5 under
the same `F1` label, each comment linked by `pull_request_review_id` to a
review body carrying its `gsp:review round=N` marker, plus one OWNER
finding in that body's `Findings not anchorable to the diff` section; run
`gsp decide <pr>`; assert three record files exist (round-numbered,
none overwriting another) and stdout lists all three. A second fixture PR
body naming one `OD-*` id in `accepted` state and one in `proposed`
state; assert the printed
list shows both with
their correct states. A third fixture PR with no OWNER findings and no
named decision ids; assert `gsp decide` reports "nothing open" and
writes no new file, rather than an empty packet.

**FR-012.** "Open" means `gsp-spec-index`'s existing `STATUS_MAP` does
NOT resolve the row to `accepted` or `superseded`; this reuses its
`STATE_RE`/`BARE_STATE_RE` vocabulary rather than creating a second,
hand-written state list. A record with no determinable state (`unstated`)
counts as open — the same "ambiguous reads as needing the owner's
attention, never as settled" bias `decide_packet` already applies to a
fresh OWNER finding.
*Acceptance:* a fixture decision register row in each of `accepted`,
`closed`, `adopted`, `proposed`, `superseded` and no recognisable state;
assert `gsp decide`'s open-filter includes exactly `proposed` and the
unstated row.

**FR-013.** `gsp decide <pr>` makes no `goose run` call and no write to
the PR itself (no comment, no review, no label) — it is read-only
against GitHub and the local decisions cache, exactly as `gsp findings`/
`gsp wfcheck` already are, and costs nothing to run as often as the
owner wants.
*Acceptance:* drive `gsp decide <pr>` with `goose` stubbed to fail the
test if invoked at all; assert the command still completes and no `gh
pr comment`/`gh pr review` call was stubbed-recorded.

## 5. Non-goals

No change to how ENS-WORKFLOW-001 §2.3 counts rounds, budgets the
three-round limit, or escalates to `DECIDE` (§0.4) — an amendment round
still consumes one of those three numbers. That is a process change to
the storefront workflow itself and needs its own specification PR
against `agabuza/ensans-storefront`'s ENS-WORKFLOW-001; it is named here
as a follow-up and is not implemented by anything in §4. No owner-state
label of any kind (issue #26, §0.5). No change to `ready_ack`'s own file
format, write conditions, or `--reopen` semantics (ENS-GSP-HARD-001
FR-014/FR-016/FR-017, reused read-only, §0.1). No change to
`GSP_REVIEW_AUTOTIER`'s existing opt-in behaviour, its own file/line
thresholds, or when it is reached (§4.2 FR-005 only adds a precondition
under which it is skipped for a round this unit already tiered down).
No change to the calibration formula or the static turn-cap floor VALUES
ENS-GSP-HARD-001 FR-007 set for any EXISTING recipe (§4.2 FR-008 adds two
new named floors for two new recipe names; it changes none of the six
existing case arms). No retroactive reclassification of rounds already
posted before this unit installs. No change to `decide_packet`'s own
call site, `pr$pr-$n.md` filename collision, or trigger condition (still
the round>=3 `DECIDE` branch reached from `define`, `build`, `specnew`,
`feature`, `loop`, and `specloop`) — `gsp decide` is additive. No
model-call-based judgement inside `gsp decide` itself (FR-013) — it is
arithmetic and GitHub reads over material a human or a prior round already
produced.

## 6. Success metric

**Primary metric: post-READY round share** — of every review round
posted on a PR (code or spec, `pr-review` or `spec-review`) in the
window, the share posted AFTER that same PR's own first `READY` verdict.
This is the exact harm issue #67 names: a full round spent re-confirming
a tree that had already passed.

**Baseline** (issue #67, storefront loop 2026-09-28 00:00 → 10-05 00:00
+02:00, the same window the 2026-10-05 standing instruction requires):
**10 of 37 posted rounds (27%)**. Independently spot-checked live in §2
against GitHub's posted review history for the four PRs issue #67 names
by number or count (#209, #210, #222, #225): 10 of 21 rounds on just
those four PRs were post-first-READY — the same numerator, a narrower
denominator (this unit did not re-enumerate every PR touched in the
full week to reproduce 37 independently; §2 explains why the issue's own
suggested re-measure source, the local findings cache, cannot be used to
do so reliably).

**Target:** <= 10% post-READY round share, measured the same way, over
a comparable 7-day window after this unit is installed — stated
directly by issue #67's own "Success metric" section (not left for the
owner to fill in the way issue #66 left ENS-GSP-CALIB-001's target
blank, §0.6; no OD opens here).

**Re-measure command** (GitHub-sourced, not the local cache — §2; run
with `$START`/`$END` as ISO-8601 bounds of a comparable post-install
7-day window, and `$PRS` as the space-separated PR numbers touched in
that window):

    for pr in $PRS; do
      gh pr view "$pr" --repo agabuza/ensans-storefront --json reviews \
        -q '.reviews[] |
            select(.body != null and (.body | test("gsp:review"))) |
            select(.submittedAt >= "'"$START"'"
                   and .submittedAt < "'"$END"'") |
            ["'"$pr"'", .submittedAt, .body] | @tsv'
    done | python3 -c '
import sys, re
rounds = {}
for line in sys.stdin:
    pr, ts, body = line.rstrip("\n").split("\t", 2)
    # Anchored to the start of the verdict section, not searched anywhere
    # in the body: a capped round posts PARTIAL\'s literal "... - not
    # READY" into this same body, and an unanchored search over the whole
    # text matches the substring "READY" inside "not READY".
    tail = body.split("### Verdict", 1)[-1].strip()
    verdict = re.search(r"^`?(READY|ISSUES: ?[0-9]+|PARTIAL)`?", tail)
    if verdict:
        rounds.setdefault(pr, []).append((ts, verdict.group(1)))
post_ready = total = 0
for pr, history in rounds.items():
    ready = False
    for _, verdict in sorted(history):
        total += 1
        if ready:
            post_ready += 1
        if verdict == "READY":
            ready = True
print(f"post-READY rounds={post_ready} total-rounds={total} "
      f"share={post_ready / total:.1%}" if total else
      "post-READY rounds=0 total-rounds=0 share=n/a")
'

reads, per PR, the exact same `gsp:review` markers and verdict line
`post_review`/`fetch_findings` already use (`bin/gsp:1298-1302`,
`GSP_MARK`), counts rounds after each PR's own first `READY`, and sums
numerator/denominator across `$PRS` — never substituting a current
`ready_ack` file (which only ever holds the LATEST acknowledgement) for
the historical sequence of verdicts a rate needs.

Secondary, for day-to-day monitoring between full re-measurements:
`gsp usage <days> --json`'s per-recipe-title rows for `PR Reviewer
(amendment)` and `Specification Reviewer (amendment)`
(ENS-GSP-TELE-001's existing per-role reporting, which groups by recipe
title with no change needed here) show the volume and cost of amendment
rounds directly, once they exist.

## 7. Acceptance

This specification is satisfied when:

1. Every requirement in §4 has a corresponding case in `tests/run` (via
   a new `tests/amendment`, sourced the same way as `hardening`,
   `telemetry` and `calibration`) exercising the acceptance criterion
   stated above, using fixture git repositories, fixture recipes and
   fixture `gh`/`goose` stubs — no network, no live model call, no
   dependency on the real `$GSP_CACHE`, `sessions.db` or
   `agabuza/ensans-storefront`.
2. `bash tests/run` exits 0.
3. Every recipe under `recipes/`, including the two new ones, still
   parses as YAML.
4. No line added or modified by the implementing change exceeds 80
   columns.
5. No file's execute mode changes relative to `main` except where a
   requirement explicitly adds a new executable script.
6. The two new recipes carry their own `version:`; no existing recipe's
   `version:` changes unless a requirement above explicitly touches its
   content.
7. The PR carries no secret, key or token, and `.gitignore` is unchanged
   or only extended, never narrowed.
8. The six existing `max_turns_floor`/`timeout_for` case arms and the six
   static floor values ENS-GSP-HARD-001 FR-007 set are byte-for-byte
   unchanged (§4.2 FR-008, §5).
9. `GSP_REVIEW_AUTOTIER`'s existing behaviour, reached whenever this
   unit's own check returns `escalate` or finds no `ready_ack`, is
   unmodified (§4.2 FR-005, §5).
10. This specification PR itself is never self-merged (specs/README.md
    house rule 5); no owner decision blocks it beyond that universal
    gate (§0.6).

## 8. Version history

| Version | Date | Change |
|---|---|---|
| 1.0.0 | 2026-10-05 | Initial specification. |
| 1.0.1 | 2026-10-05 | Correct §4.2–4.4 amendment defects. |
| 1.0.2 | 2026-10-05 | Correct §2–§6 amendment review gaps. |
| 1.0.3 | 2026-10-06 | r4-owner fixes; re-verify all `bin/gsp` cites. |
| 1.0.4 | 2026-10-06 | r5-owner: fix §6 verdict regex, FR-009 params. |
