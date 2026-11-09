# GSP As-Built Sweep — Incremental Drift Detection Over a Spec Corpus

**Specification ID:** ENS-GSP-ASBUILT-001
**Status:** `Proposed` — ENS-GSP-ASBUILT-001-ADOPT is `proposed`, and it
gates the implementing PR, not this document. OD-GSP-ASBUILT-001-001 to
-003 are `proposed` at the defaults §4 is drafted to (§0.4); none of
them gates drafting, and §0.4 states what moves if an answer changes.
**Version:** 1.0.0
**Date:** 2026-11-09
**Owners:** the repository owner (adoption, and the three delegated
calls, all `proposed` as of 2026-11-09); no other approver.
**Related specifications:** ENS-GSP-QUOTA-001 (FR-001 the four verdicts,
FR-009 the per-attempt check, FR-010 the lane gate whose `soft` rule
§4.3 deliberately tightens for a sweep, OD-GSP-QUOTA-001-001),
ENS-GSP-VERD-001 (FR-001 the verdict schema, FR-010/FR-011 `extract`
and the invalid-verdict halt — the sweep reads that JSON, never the
model's prose), ENS-GSP-CORPUS-001 (FR-001 the corpus layout the
candidate rule in FR-001 reads, FR-008 the index), ENS-GSP-INSTALL-001
(FR-001 the manifest's mechanical mapping, FR-008 the INSTALL.md
agreement — this unit adds one manifest line and needs no amendment,
§4.5), ENS-GSP-SKILL-001 (FR-003 pointers never copies, FR-019 the
drift guard a new command and a new `GSP_*` name must survive),
ENS-GSP-GATES-001 (§4.6 FR-017, the env-documentation rule this
follows), ENS-WORKFLOW-001 §4.3/§4.5/§5 in
`agabuza/ensans-storefront` (where a drift finding goes, and the merge
gate), and the constitution's H-01, H-02, H-03, H-05 and H-06.

## 0. Scope notes and open questions

### 0.1 This unit reports; it never edits, opens or posts

The sweep is `gsp verify` run on a selection, with one report written
and one marker advanced. It does not edit a specification, does not
commit, does not open or push a PR, does not post a comment, and writes
nothing outside `$GSP_CACHE` (FR-009). That is not caution: a
cross-checker that repairs the document it is checking has destroyed
the independence that made it worth running, which `recipes/spec-verify.yaml`
already states as method ("Never repair the document", line 179) and
this unit raises to a requirement over the whole sweep.

What the sweep produces is therefore an input to a decision, not a
change: a drifted claim becomes an owner-chosen unit, and the two
routes are ENS-WORKFLOW-001 §4.3 (the code disagrees with a document
that needs no amendment) and a `gsp specpr` amendment (the document's
descriptive claim is the stale side). Which route applies is a
judgement about which side is wrong, and the report deliberately does
not make it.

### 0.2 Why `asbuilt`, and not `drift`

In this repository `drift` is taken, and it means something else:
`libexec/gsp-drift`, the command-start banner that calls it
(`bin/gsp:3692-3705`), `sync-goose-config --check`, and the whole of
ENS-GSP-INSTALL-001 use the word for *install* drift — the gap between
an installed `~/.local/bin/gsp` and `origin/main`. There is no `gsp
drift` subcommand today, and that is exactly why the name must not be
spent here: a reader who types `gsp drift` expecting the install
banner and gets a 39-document cloud sweep has been misled by the
vocabulary. `asbuilt` names the document side — the as-built
cross-check `gsp verify` already runs — and collides with nothing.

### 0.3 Selection is a filter; `--max` is the cost bound

The improvement over re-reading everything is real but it is smaller
than it looks, and it is not uniform across corpora. Measured
2026-11-09 (§2): in the storefront corpus a single merge to `dev`
selects 0–5 of 39 documents (median 0) for a dependency bump and 1–21
for a feature-sized merge, but a **7-day window selects 20–33 of 39** —
roughly four fifths of the corpus. In *this* repository the filter
barely filters at all: almost every document cites `bin/gsp` or
`tests/run`, so 6–16 of 16 candidates (median 15) are selected by every
merge.

Two consequences are written into §4 rather than hoped for. First, the
cost bound is `--max` (default 5), not the selection: a sweep spends at
most `--max` cloud calls whatever the window says (FR-005). Second,
because a truncated selection never advances the swept marker (FR-007,
as dictated), a sweep that always truncates would re-run the same first
`--max` documents for ever and never reach the rest. The order is
therefore least-recently-swept first, and the state file carries a
per-document marker to make that computable (FR-003, FR-005,
OD-GSP-ASBUILT-001-003). Without that rule this unit would, in this
corpus, verify documents 1–5 on every run and documents 6–16 never.

### 0.4 Four decision records, all `proposed`, none gating

| Record | Question | Default drafted |
|---|---|---|
| `ENS-GSP-ASBUILT-001-ADOPT` | Adopt this unit as drafted? | adopt |
| `OD-GSP-ASBUILT-001-001` | A cadence, or manual only? | manual only |
| `OD-GSP-ASBUILT-001-002` | Does `soft` quota stop a sweep? | yes |
| `OD-GSP-ASBUILT-001-003` | First when `--max` truncates? | oldest first |

**-001 is the owner's own call, recorded as dictated:** manual only, no
cron entry and no `/schedule` routine, until the owner chooses a cadence
(FR-004). Nothing in §4 reads a clock.

**-002 tightens ENS-GSP-QUOTA-001's `soft` for a sweep, and only for a
sweep.** OD-GSP-QUOTA-001-001 settled that a `soft` rung is deferred
behind rungs that still have quota and then *runs anyway* when nothing
better is free, because a lane the operator started must eventually
run. A sweep is the opposite kind of work: nobody is waiting for it,
and the whole reason it exists is to not compete with the review loop
that is waiting. So the sweep stops when no rung of the `spec-verify`
lane is `ok` or `unknown` — that is, when every rung is `soft`, `hard`
or circuit-parked — which is stricter than FR-010's lane gate and is
confined to this command (§4.3). If the owner answers the other way,
FR-008's one sentence changes to FR-010's rule and nothing else moves.

**-003 is §0.3's ordering rule.** If the owner prefers
most-changed-first, FR-005's sort key changes and the per-document
marker in FR-003 stays (the report needs it either way).

None of the four gates drafting this document. ADOPT gates building the
implementing PR, exactly as it did for ENS-GSP-SKILL-001.

### 0.5 What "Python unit tests with a fixture corpus" means here

The problem statement asks for Python unit tests. This repository has
no Python test runner, no pytest and no CI: H-01 makes `bash tests/run`
the whole gate, and every Python helper under `libexec/` is unit-tested
by driving its CLI from a bash suite against a fixture on disk
(`tests/quota` for `gsp-quota`, `tests/run` for `gsp-spec-index`). The
ask is carried in that form (FR-014): a fixture corpus in a temp
directory with a real `git` history, and one case per `select`,
`unanchored` and `state` behaviour, invoked as
`python3 libexec/gsp-asbuilt …` and asserted on stdout and the exit
code. Adding a second test framework is a non-goal (§5); if one is ever
added, these cases move into it unchanged in meaning.

### 0.6 H-06: sweeping the storefront's corpus is report-only

The corpus the sweep is for is the storefront's, read through
`$GSP_MAIN`. H-06 puts storefront-visible behaviour out of scope for a
specification written here, and the problem statement states the same
boundary ("H-06: in scope (report only)"). This unit stays inside it:
it adds no obligation to any ENS-WORKFLOW-001 role, changes no recipe,
writes no file inside the storefront checkout, and produces a file in
`$GSP_CACHE` that a human reads. A storefront document is amended, if
at all, by a later unit that a human opens.

### 0.7 What the implementing PR may not quietly widen

- No new recipe, and no change to `recipes/spec-verify.yaml` (H-03
  therefore bumps nothing): the sweep runs the existing `verify` arm.
- No change to `gsp verify`'s own behaviour, output paths or exit
  codes. If the sweep needs something `verify` does not give it, that
  is a finding against this document, not a quiet edit to a shared arm.
- No parallelism, no retry loop, no second model call per document.
- No new cloud dependency: the helper is standard-library Python (H-02).
- Nothing written under `$GSP_MAIN`, including no `git fetch`.

## 1. Purpose

`gsp verify` cross-checks one document's factual claims against the
code, and it is the check that has paid for itself here:
`recipes/spec-verify.yaml` records that ENS-BOOKING-002's §0.6
reconciliation found thirteen conflicts, three of which changed what
would have been built, and states why — "a specification's descriptive
claims rot faster than its normative ones, and they rot silently,
because a stale sentence still reads like a true one" (lines 137–142).

It runs on demand, on one document, and nothing remembers that it ran.
So the corpus is checked where someone happens to look. A full sweep of
the 39 candidate documents in the storefront corpus is 39 Codex calls
on the same subscription every review round needs, which is why nobody
runs one.

This unit makes the sweep affordable by making it incremental and
bounded: select only documents whose cited code actually moved since
the last completed sweep, run them sequentially behind the quota
preflight, write one dated report that carries only the differences,
and advance a marker only when the whole selection finished. The
technique is borrowed from EGM's `skills/egm-drift-report/SKILL.md`
(differences only, sequential processing, one dated report, prompt for
missing links); what this unit adds is the selection, the reuse of
`spec-verify`'s claim discipline instead of a second prompt, and the
quota gate. That skill is in neither this repository nor any repository
reachable from this machine, so the attribution is the problem
statement's and is not evidence: no requirement in §4 depends on its
wording.

## 2. Evidence

Measured 2026-11-09. The storefront figures are from the Linux
checkout `~/work/ens-linux` at `b5211fb` (its `dev` tip), the
goose-config figures from this worktree. Documents were enumerated with
`gsp-spec-index --root <dir> docs`; cited paths were extracted with
FR-001's rule (single-backtick tokens, split at the first `:`,
resolving to an existing *file*).

| Item | Storefront | This repo |
|---|---|---|
| Documents indexed | 41 | 18 |
| Candidates (§4.1) | 39 | 16 |
| Candidates whose Status says superseded | 0 | 0 |
| Resolvable cited file paths, total | 451 | 195 |
| Cited files per document: min / median / max | 2 / 11 / 33 | 6 / 12 / 20 |
| Candidates with zero resolvable path | 0 | 0 |
| Selected per first-parent merge, last 10 | 0–5, median 0 | 6–16, median 15 |
| Selected by a 7-day window (three weeks sampled) | 20, 31, 33 | n/a |

**The filter works per merge and fails per week.** The four
feature-sized merges (≥ 10 files) in the storefront's last 30
first-parent commits selected 1, 18, 20 and 21 documents of 39; the ten
most recent merges, all dependency bumps, selected 0–5. A weekly sweep
— the cadence the problem statement names as today's unaffordable
option — selects four fifths of the corpus, so it is not meaningfully
cheaper than a full one. This is why §0.3 puts the cost bound in
`--max` and not in the selection, and why OD-GSP-ASBUILT-001-001's
"manual only" costs nothing: there is no cadence that the selection
alone makes cheap.

**High-fanout files are why.** A 2-file dependabot merge selected 4
documents, because `package.json` and the lockfile are cited by many.
No allow-list or deny-list is specified for that (§5): a list of
"uninteresting" paths would rot exactly like the claims this unit
exists to catch, and `--max` already bounds the consequence.

**Nothing is unanchored today.** Both corpora have zero candidates with
no resolvable path, so FR-002's list is expected to be empty on this
evidence. It is specified anyway because a *new* document is written
before its code exists and can easily cite none, and because the
EGM technique's cheapest improvement is to ask for the missing link
once rather than silently skip the document for ever.

**`gsp verify` today.** One document per invocation
(`bin/gsp:5581-5610`): it resolves the path, runs `spec-verify` with
`GOOSE_SUBAGENT_MAX_TURNS=4`, extracts the schema'd JSON through
`libexec/gsp-verdict extract`, halts with `die5` if there is none
(ENS-GSP-VERD-001 FR-011), and renders
`$GSP_CACHE/verify-<basename>.md` beside `…json` and `…raw.log`. There
is no state, no aggregation and no second document.

**The `spec-verify` lane has no preflight today.** `quota_lane_gate` is
called from eight arms — `review`, `fix`, `spec-draft`, `spec-author`
(×3), `impl`, `spec-review` (`bin/gsp:4366, 4925, 5169, 5328, 5778,
5828, 6040, 6071`) — and ENS-GSP-QUOTA-001 FR-010's table lists the
same eight. `verify` is in neither, so today a `gsp verify` only meets
the per-attempt check inside `goose_run` (FR-009). The lane itself is
two vendors (`reviewer_pair`, `bin/gsp:472`): `chatgpt_codex
gpt-5.6-terra` and `dashscope deepseek-v4-pro-0813`, which is the "two
vendors" the problem statement names.

## 3. Scope

In scope: a new `libexec/gsp-asbuilt`; a new `asbuilt` arm in `bin/gsp`
with its `SUBCMD_USAGE` entry, its `gsp help` row and its env-block
line; one new `tests/asbuilt` suite sourced by `tests/run`; one line in
`install-manifest.txt` and the matching `INSTALL.md` line; one row in
`skills/gsp-operator/references/pointers.md`; one section and one
command-table row in the root `README.md`.

Out of scope: `gsp verify` itself, `recipes/spec-verify.yaml`, every
other recipe, `libexec/gsp-quota`, `libexec/gsp-verdict`,
`libexec/gsp-spec-index`, `config.yaml`, `permission.yaml`, every other
arm of `bin/gsp`, and every file inside `$GSP_MAIN`.

This document's own PR is specification-only: the new document, its
four decision records, the `specs/README.md` §2 map row, the v1.0.0
change file and a regenerated `specs/state/`. No code.

## 4. Requirements

### 4.1 The helper: selection, anchoring, state

| ID | Requirement |
|---|---|
| **FR-001** | `gsp-asbuilt select` lists the documents a window touched. |
| **FR-002** | `gsp-asbuilt unanchored` lists documents with no cited path. |
| **FR-003** | `$GSP_CACHE/asbuilt.state` records what was swept. |

**FR-001.** A new `libexec/gsp-asbuilt`, mode 755, standard library
only and no new dependency (H-02), implements

```text
gsp-asbuilt select --main <dir> --base <ref> --since <sha|none>
```

and prints one tab-separated line per selected document, nothing else
on stdout:

```text
<doc-id>\t<repo-relative path>\t<changed>\t<cited>\t<last-swept|never>
```

sorted by FR-005's order. `<changed>` is how many of that document's
cited paths are in the window, `<cited>` how many it cites in total.
Every subcommand also takes `--cache <path>` (default
`$GSP_CACHE/asbuilt.state`), so the order and the `<last-swept>` column
are inputs a test supplies rather than ambient facts, exactly as
`--file` is for `libexec/gsp-circuit`.

The **candidate set** is every document the index at `--main` lists
(`gsp-spec-index --root <dir> build`, the `docs` array) except:

1. the two files that sit directly in `specs/` — `README.md` and
   `constitution.md` — which ENS-GSP-CORPUS-001 FR-001 makes the map
   and the house rules, neither of which is a specification; and
2. any document whose `**Status:**` line's state word resolves to
   `superseded` or reads `deprecated`, read with the index's own
   `state_map` so one vocabulary governs both (`libexec/gsp-spec-index:62`).

A **cited path** is a single-backtick token in the document that
resolves to an existing file under `--main`, by exactly these rules: the
token is taken up to its first `:`, so `bin/gsp:1574` yields `bin/gsp`;
a token containing whitespace is not a path; a token that is absolute,
or that resolves outside `--main`, is discarded; the target must be a
file, never a directory, because a directory would anchor the document
to everything beneath it; and tokens inside a fenced code block are
skipped, because a fence here is example input rather than a citation.
No path is excluded for being uninteresting (§2).

A candidate is **selected** when any of its cited paths appears in
`git -C <main> diff --name-only <since>..<base>`. With `--since none`
every candidate is selected and no `git diff` is run. When `<since>` is
not a commit `--main` can resolve — a rebased branch, or a marker
another checkout wrote — `select` says so on stderr and behaves as
`--since none`: a sweep that cannot tell what changed must consider
everything, never nothing.
*Acceptance:* `tests/asbuilt` drives `select` over FR-014's fixture
corpus and asserts the selected set for a window that touches one cited
file, for `--since none`, for an unresolvable `--since` (full set, one
stderr line, rc 0), for a superseded document (never selected), and
that `specs/README.md` and `specs/constitution.md` are never listed.

**FR-002.** `gsp-asbuilt unanchored --main <dir>` prints one
`<doc-id>\t<path>` line per candidate with zero cited paths, in index
path order, and nothing else. It makes no `git` call.
*Acceptance:* `tests/asbuilt` asserts the fixture's one unanchored
document is listed and that an anchored one is not.

**FR-003.** The helper owns `$GSP_CACHE/asbuilt.state`, a
tab-separated line-based file with a leading kind word, the shape
`bin/gsp` already uses for `fallback.log` and `incidents.log`:

```text
sweep\t<main-abs-path>\t<base-sha>\t<iso8601>
doc\t<main-abs-path>\t<doc-id>\t<base-sha>\t<iso8601>
```

The `sweep` line is the last **fully** swept sha for that checkout —
the dictated content of the file — and each `doc` line is when that
document was last swept to completion, which is what FR-005's order
reads. Every record is keyed by the absolute `--main` path because one
`$GSP_CACHE` serves every checkout on the machine, and a storefront sha
must never be read as a goose-config one. The helper exposes
`state show --main <dir>` (the current `sweep` sha or `none`, then the
`doc` lines) and `state advance --main <dir> --sha <sha> --docs <file>`
(rewrite that checkout's records, leaving every other checkout's bytes
untouched); both read `--cache` as FR-001 defines it. A malformed or
unreadable file is reported and treated as empty, never repaired in
place: losing a marker costs one wider sweep, and guessing at a
half-written one costs a false "no drift".
*Acceptance:* `tests/asbuilt` asserts a round trip, that `advance` for
one `--main` leaves another `--main`'s lines byte-identical, that a
truncated file reads as empty with a message, and that `state show`
makes no network and no `git` call.

### 4.2 The command: `gsp asbuilt`

| ID | Requirement |
|---|---|
| **FR-004** | `gsp asbuilt [--all] [--max N]`, sequential, manual only. |
| **FR-005** | `--max` bounds the run; the order is oldest-swept first. |
| **FR-006** | One dated report, carrying only the differences. |
| **FR-007** | The swept sha advances only on a complete, clean sweep. |

**FR-004.** A new `asbuilt` arm in `bin/gsp` runs, for `--main`
defaulting to `$MAIN`:

1. `--base` = `git -C $MAIN rev-parse HEAD`, because the tree
   `gsp verify` reads is that checkout's working tree, so the sha the
   state file records must be the one the claims were checked against.
2. `--since` = the `sweep` sha FR-003 holds for `$MAIN`, or `none` when
   there is none; `--all` forces `none`.
3. `gsp-asbuilt select` with those three values.
4. For each selected document, in FR-005's order, up to `--max`: the
   FR-008 quota preflight, then `gsp verify <repo-relative path>`,
   **one at a time**. No two runs overlap, ever: a sweep exists to not
   compete for the subscription, each run's output is bounded by being
   read before the next starts, and `$GSP_CACHE/verify-*` paths are
   derived from the document's basename and would collide.
5. `gsp-asbuilt unanchored`, and the FR-006 report.

There is no cron entry, no `/schedule` routine and no clock anywhere in
the arm (OD-GSP-ASBUILT-001-001): the command runs when a human runs
it.
*Acceptance:* `tests/asbuilt` drives the arm with a `goose` shim that
appends a start and an end line per invocation and asserts the lines
strictly alternate (no start follows a start), that the `--params
spec=` values are the selected documents in FR-005's order, and that
the arm's own text carries no line-final `&`, no `wait`, no
`xargs -P`, no `setsid` and no second `goose_run`. A further case
asserts it names no crontab, no `systemd` timer and no `schedule`.

**FR-005.** `--max N` (N ≥ 1) bounds how many documents are verified in
one run; the default is 5 and `GSP_ASBUILT_MAX` overrides that default.
The order is, in this precedence: documents never swept before, oldest
`doc` marker first; then the larger `<changed>` count; then index path
order, so the order is total and deterministic
(OD-GSP-ASBUILT-001-003). When the selection is longer than `--max`,
the run is a **partial** sweep: the report says how many were left, and
FR-007 does not advance the `sweep` sha. Each document that completed
still gets its own `doc` marker, which is what lets the next run reach
the rest (§0.3).
*Acceptance:* `tests/asbuilt` seeds a fixture whose selection is 4 with
`--max 2`, asserts exactly two `goose` invocations, asserts the report
names the two that were skipped, asserts no `sweep` line was written
and that both completed documents got a `doc` line; a second run then
verifies the other two and only then writes the `sweep` line.

**FR-006.** The run writes `$GSP_CACHE/asbuilt/<YYYY-MM-DD>.md`. A
second run on the same date **appends** a `## Sweep <HH:MM:SSZ>` block;
the file is never truncated, because a report is evidence and the
cheapest way to lose a finding is to overwrite it. One sweep's block
holds, in this order:

1. A header line naming `--main`, the base sha, the `--since` sha or
   `none`, the counts (candidates, selected, run, skipped), `--max`,
   and whether the tree was clean.
2. Per document, `### <doc-id> — <path>` and then **only the
   differences**: the `DRIFTED`, `UNSUPPORTED` and `UNCHECKABLE`
   entries of that run's `coverage[]`, grouped under those three words,
   each as its claim and its `evidence` string. When every claim is
   `MATCHES`, the body is exactly `No drift detected.` A `MATCHES`
   claim is never listed individually; one line states the counts
   (`claims: 24 — matches 24, drifted 0, unsupported 0, uncheckable 0`).
3. `### Unanchored documents` — FR-002's list, under one sentence
   asking for the missing link: a backticked path in the document makes
   the next sweep able to select it. Empty is written as `None.`
4. `### Not swept` — every selected document that did not run, with its
   reason (`--max`, `quota`, `no valid verdict`) and, for a quota stop,
   each rung and its reset. A document the report does not place in one
   of these two lists was verified; the point of the list is that the
   report can never imply a check that did not happen.

Every per-claim value comes from the JSON `gsp verify` already wrote
(`$GSP_CACHE/verify-<basename>.json`, ENS-GSP-VERD-001 FR-010), read
after each run and never from the model's rendered prose. When that
file is missing, or its modification time predates the run, the
document counts as `no valid verdict` and FR-007 applies.
*Acceptance:* `tests/asbuilt` stubs the verdict JSON for three fixture
documents — one all-`MATCHES`, one with a `DRIFTED` and an
`UNCHECKABLE`, one whose JSON the shim does not write — and asserts
the report carries `No drift detected.` for the first, both entries and
neither `MATCHES` line for the second, the third under `Not swept`, and
the unanchored list and header counts literally. A second case runs
twice on one date and asserts two `## Sweep` blocks and that the first
block's bytes are unchanged.

**FR-007.** The `sweep` sha advances only when all three hold: every
selected document ran and produced a parsed verdict; `--max` did not
truncate the selection; and `git -C <main> status --porcelain` was
empty at the start of the run. The third is not pedantry — a sweep of a
dirty tree checked claims against bytes that no sha names, so recording
that sha would make the next sweep skip real changes. A run that fails
any of the three still writes its report and its per-document `doc`
markers. The arm's exit codes are: `0` the selection completed or was
bounded by `--max`; `3` stopped at the quota preflight (the code
`quota_lane_gate` already exits with); `5` stopped because a run
produced no valid verdict (the code `die5` already uses); `2` a usage
error.
*Acceptance:* `tests/asbuilt` asserts no `sweep` line after a truncated
run, after a quota stop, after a missing-verdict run, and after a run
in a dirty fixture tree (with the reason in the report in each case),
and exactly one correct `sweep` line after a complete run in a clean
tree; and asserts each exit code.

### 4.3 The quota preflight, tightened for a sweep

| ID | Requirement |
|---|---|
| **FR-008** | Before each document, the `spec-verify` lane must have quota. |

**FR-008.** Before each `gsp verify`, the arm resolves the
`spec-verify` lane's rungs exactly as `quota_lane_gate` does — the
recipe's own pin, then `ladder_for`, de-duplicated — and calls
`quota_check` per rung. It proceeds while **some** rung is `ok` or
`unknown`; when every rung is `soft`, `hard` or circuit-parked it
**stops the sweep** before that document, lists it and every document
after it under `Not swept` with each rung's verdict and reset, does not
advance the `sweep` sha (FR-007), and exits 3. This is a gate before
the lane, exactly where FR-010's is; FR-009's per-attempt check inside
`goose_run` stays as it is and is not reached when this one stops.

This is stricter than ENS-GSP-QUOTA-001 FR-010, which halts a lane only
when every rung is `hard` and lets a `soft` rung run when nothing
better is free (OD-GSP-QUOTA-001-001). The difference is deliberate and
scoped to this command (OD-GSP-ASBUILT-001-002): a lane an operator
started must eventually run, while a sweep nobody is waiting for must
yield a window at the cap to the review loop that is. `GSP_QUOTA=off`
turns the check off exactly as it does everywhere else
(ENS-GSP-QUOTA-001 FR-018), and an `unknown` verdict is fail-open, so a
missing adapter or credential never stops a sweep.

The check is made **per document**, not once per run: a sweep of five
documents spans the time five cloud cross-checks take, and the window
that was open at document one can be spent by a review round by
document four. FR-017's cache in ENS-GSP-QUOTA-001 makes the repeat
cheap.
*Acceptance:* `tests/asbuilt` points `GSP_LIBEXEC_DIR` at a directory
holding the real `gsp-asbuilt` and a fixture `gsp-quota` that exits
with the code the case wants — no HTTP anywhere, the seam
`tests/quota` already uses — and asserts: all rungs `ok` runs
every document; all rungs `soft` stops before the first document with
rc 3, no `goose` call, no `sweep` line and the reason in the report;
one rung `ok` with the rest `hard` runs; all rungs `unknown` runs;
`GSP_QUOTA=off` runs with the fixture `gsp-quota` never executed; and
a mid-sweep flip to `soft` stops after the documents already done,
keeping their `doc` markers.

### 4.4 What the sweep never does

| ID | Requirement |
|---|---|
| **FR-009** | The sweep writes only under `$GSP_CACHE`. |

**FR-009.** The arm never edits a specification, never runs `git
commit`, `git push`, `git fetch` or any other write against `--main`,
never calls `gh` at all — no PR, no comment, no label — and creates no
file outside `$GSP_CACHE`. A drifted claim leaves this command as a
line in a report and nothing else (§0.1).
*Acceptance:* `tests/asbuilt` runs a full sweep over a fixture
checkout with `gh` shimmed to append to a file and fail, and asserts
that file is empty; asserts `git -C <main> status --porcelain` and
`git -C <main> rev-parse HEAD` are unchanged and `diff -r` finds the
fixture `specs/` tree byte-identical to a pre-run copy; and asserts the
arm's own text contains no `gh `, `git commit`, `git push`, `git
fetch` or redirection into `$MAIN`.

### 4.5 The five documentation surfaces

| ID | Requirement |
|---|---|
| **FR-010** | `subcmd_help asbuilt` and a `gsp help` row and env line. |
| **FR-011** | One root `README.md` section and one command-table row. |
| **FR-012** | One `references/pointers.md` row, and no default in it. |
| **FR-013** | One `install-manifest.txt` line and its `INSTALL.md` line. |

**FR-010.** `SUBCMD_USAGE[asbuilt]` carries the usage text, and
`subcmd_help asbuilt "${1:-}"` is the arm's first statement, so
`gsp asbuilt --help` prints and exits 0 before anything runs
(`bin/gsp:167-174`). `gsp help` gains one `gsp asbuilt` row beside the
`gsp verify` row it depends on (`bin/gsp:6731`), marked `(cloud,
read-only)`, and the env block gains `GSP_ASBUILT_MAX` with its
default, in the form ENS-GSP-GATES-001 FR-017 requires of every new
variable.
*Acceptance:* `tests/asbuilt` asserts `gsp asbuilt --help` exits 0 and
prints the usage with no model call and no `git` call, that `gsp help`
names `gsp asbuilt` and `GSP_ASBUILT_MAX`, and that the row says
`cloud`.

**FR-011.** The root `README.md` gains one section — placed with the
other operator sections, titled so it cannot be confused with install
drift (§0.2) — stating what the sweep selects, that `--max` is the cost
bound, that it never edits or posts, and where the report lands; and
one `gsp asbuilt` line in the command table that already carries
`gsp verify` (`README.md:450`). Nothing else in that file is touched:
ENS-GSP-CORPUS-001 §0.3 reserves its restructuring for a later unit,
and documenting a new command is not that restructuring.
*Acceptance:* `tests/asbuilt` asserts the file names `gsp asbuilt` in
both places, and that the diff against `origin/main` touches no other
`README.md` heading.

**FR-012.** `skills/gsp-operator/references/pointers.md` gains one row
in its fact table — what has drifted since the last sweep, read from
the newest `$GSP_CACHE/asbuilt/<date>.md`. It carries no default value,
no flag list and no `GSP_*` value, because ENS-GSP-SKILL-001 FR-003
forbids exactly that; `--max`'s default is read from `gsp help`, like
every other number the skill needs.
*Acceptance:* `tests/skill`'s existing drift guard (FR-019) passes
unchanged — which it only does once `gsp asbuilt` is a real
subcommand and `GSP_ASBUILT_MAX` is read by `bin/gsp` — and
`tests/asbuilt` asserts the row exists and that it names neither a
flag nor a number.

**FR-013.** `install-manifest.txt` gains `libexec/gsp-asbuilt` in its
sorted position and `INSTALL.md` the matching
`install -Dm755 libexec/gsp-asbuilt ~/.local/libexec/gsp-asbuilt` line.
ENS-GSP-INSTALL-001 needs **no** amendment: its mapping is already
mechanical over `libexec/<name>` and its mode rule already yields 755
for a non-`.md`, non-`.json` path, unlike the new destination family
ENS-GSP-SKILL-001 FR-016 had to add.
*Acceptance:* `tests/install`'s FR-008 checker (`tests/install:442-507`)
passes unchanged, and `tests/asbuilt` asserts the installed helper
resolves the way `bin/gsp` resolves `gsp-quota` — `$GSP_LIBEXEC_DIR`
first, then `~/.local/libexec` — and that a missing helper is a clean
error naming the install step, never a silent empty selection.

### 4.6 Tests

| ID | Requirement |
|---|---|
| **FR-014** | A fixture corpus and one case per helper behaviour. |
| **FR-015** | `tests/asbuilt`, offline, sourced by `tests/run`. |

**FR-014.** The fixture corpus is built in a temp directory as a real
git repository, in ENS-GSP-CORPUS-001's layout: `specs/README.md`,
`specs/constitution.md`, and at least five candidate documents — one
citing a file the window changed, one citing only files it did not, one
citing a directory and a `path:line` token and an absolute path (so the
discards in FR-001 are exercised), one superseded, one with no
resolvable path at all — plus the code files they cite and at least two
commits so `git diff --name-only` has a real window. The helper's cases
drive `python3 libexec/gsp-asbuilt` directly against it (§0.5) and
assert stdout and exit codes, not log text.
*Acceptance:* `tests/asbuilt` carries one case per document kind above,
and asserts `select`'s output for the fixture literally — the whole
line, not a count.

**FR-015.** `tests/asbuilt` is a new suite, mode 644, sourced by
`tests/run` ahead of the corpus cases for the reason the suites above
it are: a red case elsewhere must not hide this gate. Every case is
offline — `goose` and `gh` are shims, `gsp-quota` is a fixture that
exits with a chosen code, `$GSP_CACHE` and `$GSP_MAIN` are temp
directories, and no case reads the live corpus or the live cache. The
suite also asserts `libexec/gsp-asbuilt` is mode 755 and parses under
`python3 -m py_compile`, as `tests/quota` does for `gsp-quota`
(`tests/quota:19-22`).
*Acceptance:* `bash tests/run` exits 0 with the suite sourced, and the
suite makes no network call: the `gh` and `goose` shims record every
invocation and the quota fixture never opens a socket.

### 4.7 Implementing-PR hand-off

Every obligation this document places on the implementing PR's body:

| Requirement | PR-body evidence |
|---|---|
| §4.1 FR-001 | A real `select`: the window, selected, candidates. |
| §4.2 FR-006 | One real report's header block, with the counts. |
| §4.3 FR-008 | That `GSP_QUOTA=off` was unset, and the verdict. |
| §4.5 FR-011 | The `README.md` diff's heading list. |
| §4.6 FR-015 | `bash tests/run`'s check count and failure count. |
| §6 | The cloud-call count of the demonstrated sweep. |

## 5. Non-goals

- Any cadence: no cron entry, no `/schedule` routine, no "run it after
  every merge" hook (OD-GSP-ASBUILT-001-001).
- Editing a specification, opening a PR, posting a comment, or
  proposing a fix for a drifted claim (FR-009, §0.1).
- A second prompt or recipe for drift. The claim discipline is
  `recipes/spec-verify.yaml`'s and stays there; this unit selects
  documents and aggregates results.
- Parallel verification, a retry of a failed run, or any change to
  `gsp verify`.
- An allow-list or deny-list of "uninteresting" paths, and any
  weighting of a cited path by how central it looks (§2).
- Semantic anchoring — resolving a document to code by meaning rather
  than by a backticked path. The cheap version is to ask for the link
  (FR-002).
- A second test framework for the Python cases (§0.5).
- Any change inside `$GSP_MAIN`, including its `specs/` (H-06, §0.6).
- Reporting `MATCHES` claims individually (FR-006).

## 6. Success metric

Three figures, each countable from the report file and the ladder log,
none estimated:

| Metric | Today | Target |
|---|---|---|
| Cloud calls per sweep | 39 for a full pass | ≤ `--max` (5) |
| Candidates reached | 0 sweeps are run | all 39 within 8 sweeps |
| Sweeps that spent a review round's window | not measurable | 0 |

The second is the one that matters and the one §0.3's ordering rule
exists for: with a per-document marker and oldest-first order, eight
bounded sweeps reach all 39 storefront documents even when every
selection truncates — which, measured in *this* corpus, every selection
does. Without it the figure is 5 documents, for ever.

Not claimed as a metric: that selection reduces the corpus. §2 measures
that it does so per merge (median 0 of 39) and barely at all per week
(20–33 of 39), and the document states that rather than targeting it.

## 7. Acceptance

This specification is satisfied when:

1. Every requirement in §4 has a case in `tests/asbuilt`, sourced by
   `tests/run` the way `install`, `quota` and `skill` are, every case
   offline (FR-015).
2. `bash tests/run` exits 0.
3. Every recipe under `recipes/` still parses as YAML, and none is
   touched, so no `version:` field needs bumping (H-03, §0.7).
4. No line added or modified exceeds 80 columns (H-01).
5. No file's execute mode changes except the one new executable this
   unit adds: `libexec/gsp-asbuilt` at 755, with `tests/asbuilt` at 644
   like every other suite (H-01).
6. The PR carries no secret, key or token; `.gitignore` is unchanged or
   only extended (H-04). The report under `$GSP_CACHE` lies outside
   every checkout, so no new ignore rule is needed.
7. A real sweep against the storefront checkout is demonstrated in the
   implementing PR body, with the §4.7 evidence.
8. `python3 libexec/gsp-spec-index --root . check` reports `ok` with 0
   warnings, and `specs/state/` is regenerated by `gsp state write`,
   never by hand (ENS-GSP-CORPUS-001 FR-007).
9. Neither this specification's PR nor its implementing PR is ever
   self-merged (H-05, M-01).
10. `tests/install`'s FR-008 case and `tests/skill`'s FR-019 drift
    guard pass unmodified (FR-012, FR-013).

**History:** see specs/changes/, newest v1.0.0
