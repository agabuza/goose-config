# GSP As-Built Sweep — Incremental Drift Detection Over a Spec Corpus

**Specification ID:** ENS-GSP-ASBUILT-001
**Status:** `Accepted` — ENS-GSP-ASBUILT-001-ADOPT is `accepted` (owner,
2026-11-10), and so is OD-GSP-ASBUILT-001-001 (owner, 2026-11-10: the
sweep runs automatically when it is due, §4.7). OD-GSP-ASBUILT-001-002
and -003 remain `proposed` at the defaults §4 is drafted to (§0.4).
**Version:** 1.0.6
**Date:** 2026-11-10
**Owners:** the repository owner (adoption and -001, both `accepted`
2026-11-10; -002 and -003 still `proposed`); no other approver.
**Map:** An incremental, bounded as-built drift sweep over a spec
corpus; `gsp asbuilt`, report only.
**Related specifications:** ENS-GSP-QUOTA-001 (FR-001 the four verdicts,
FR-009 the per-attempt check, FR-010 the lane gate whose `soft` rule
§4.3 deliberately tightens for a sweep, OD-GSP-QUOTA-001-001),
ENS-GSP-VERD-001 (FR-001 the verdict schema, FR-010/FR-011 `extract`
and the invalid-verdict halt — the sweep reads that JSON, never the
model's prose), ENS-GSP-CORPUS-001 (FR-001 the corpus layout the
candidate rule in FR-001 reads, FR-008 the index), ENS-GSP-INSTALL-001
(FR-001 the manifest's mechanical mapping, FR-007 the best-effort
command-start banner whose discipline §4.7's trigger copies, FR-008 the
INSTALL.md agreement — this unit adds one manifest line and needs no
amendment, §4.5), ENS-GSP-SKILL-001 (FR-003 pointers never copies,
FR-019 the drift guard a new command and a new `GSP_*` name must
survive),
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
(`bin/gsp:goose_run`), `sync-goose-config --check`, and the whole of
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

### 0.4 Four decision records: ADOPT and -001 are accepted

| Record | Question | Answer |
|---|---|---|
| `ENS-GSP-ASBUILT-001-ADOPT` | Adopt this unit as drafted? | adopted |
| `OD-GSP-ASBUILT-001-001` | A cadence, or manual only? | due-based |
| `OD-GSP-ASBUILT-001-002` | Does `soft` quota stop a sweep? | yes |
| `OD-GSP-ASBUILT-001-003` | First when `--max` truncates? | oldest first |

ADOPT and -001 are `accepted` (owner, 2026-11-10). -002 and -003 are
still `proposed` at the defaults §4 is drafted to, and the paragraphs
below state what moves if either answer changes.

**-001 was answered against its own drafted default (v1.0.2).** It was
`proposed` at "manual only"; the owner's binding answer of 2026-11-10 is
that the sweep runs automatically when it is due — a check at the start
of a primary command (`gsp define`, `gsp build`, `gsp build-pr`, and no
machinery command and not `gsp asbuilt` itself), and a detached
`gsp asbuilt --max 5` when the last completed sweep is more than
`GSP_ASBUILT_EVERY_DAYS` (14) days old. §4.7 carries it: FR-016 the due
test, FR-017 the detach, FR-018 the lock, FR-019 the two new variables.
The `asbuilt` arm itself still reads no clock and still verifies one
document at a time (FR-004); what changed is that something other than
a human may start it, and that §5's non-goal is now a scheduler rather
than a cadence.

v1.0.3 settled the one question the dictation left open: the owner
bounded *automatic* sweeps to one at a time, and v1.0.2 read that as
exempting a manual run from the lock. It cannot be read that way. Both
sweeps write `$GSP_CACHE/verify-<basename>.*`, one dated report and
one state file, and §0.7 holds `gsp verify`'s output paths out of
scope, so there is no per-sweep version of them to give a second run.
FR-018's lock is therefore the one lock every sweep takes, and
FR-004's `--auto` is the one flag that tells an operator's run from
the trigger's — which is strictly stronger than the dictation, not a
departure from it.

The evidence §2 recorded against a cadence is unchanged, and it is now
the reason the trigger is bounded rather than the reason there is none:
a 7-day window selects 20–33 of 39 storefront documents, so an
automatic sweep is affordable only because `--max` (5) bounds its
spend, FR-008's preflight yields the subscription to a live review
loop, and the interval bounds how often one starts at all.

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
- No second concurrent sweep, manual or automatic. Every sweep holds
  FR-018's one lock for its whole life — never a pool, never a second
  sweep while one is still live, and no exemption for a run an
  operator started.
- No new cloud dependency: the helper is standard-library Python (H-02).
- Nothing written under `$GSP_MAIN`, including no `git fetch`.

### 0.8 The two shapes this document draws, and what binds in them

The fenced shapes below are the drafted interface between the helper
and the arm. They sit here, outside §4, because what the requirements
bind is the *content* FR-001 and FR-003 name — the ordering inputs, the
per-document marker, the `auto` outcome and the count §6's fourth
metric is read from — and not the byte layout. An implementing PR may
choose another layout provided every field named in §4 survives,
`tests/asbuilt` asserts whichever it chose literally (FR-014), and both
stay greppable line-based text a reader can open with `sed`.

`gsp-asbuilt select` prints one tab-separated line per selected
document, nothing else on stdout:

```text
<doc-id>\t<repo-relative path>\t<changed>\t<cited>\t<last-swept|never>
```

`$GSP_CACHE/asbuilt.state` holds three kinds of record, each a kind
word and then its fields, the shape `bin/gsp` already uses for
`fallback.log` and `incidents.log`:

```text
sweep\t<main-abs-path>\t<base-sha>\t<iso8601>
doc\t<main-abs-path>\t<doc-id>\t<base-sha>\t<iso8601>
auto\t<main-abs-path>\t<outcome>\t<docs-verified>\t<iso8601>
```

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
`--max` and not in the selection, and it is why the automatic trigger
OD-GSP-ASBUILT-001-001 chose (§4.7) had to be bounded on the other
three axes instead: there is no cadence that the selection alone makes
cheap, so what keeps an automatic sweep affordable is `--max`, the
per-document quota preflight, and the interval that gates how often one
starts.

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
(`bin/gsp`): it resolves the path, runs `spec-verify` with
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
two vendors (`reviewer_pair`, `bin/gsp:reviewer_pair`): `chatgpt_codex
gpt-5.6-terra` and `dashscope deepseek-v4-pro-0813`, which is the "two
vendors" the problem statement names.

## 3. Scope

In scope: a new `libexec/gsp-asbuilt`; a new `asbuilt` arm in `bin/gsp`
with its `SUBCMD_USAGE` entry, its `gsp help` row and its three
env-block lines; one command-start trigger block in `bin/gsp` (§4.7);
one new `tests/asbuilt` suite sourced by `tests/run`; one line in
`install-manifest.txt` and the matching `INSTALL.md` line; one row in
`skills/gsp-operator/references/pointers.md`; one section and one
command-table row in the root `docs/REFERENCE.md`.

Out of scope: `gsp verify` itself, `recipes/spec-verify.yaml`, every
other recipe, `libexec/gsp-quota`, `libexec/gsp-verdict`,
`libexec/gsp-spec-index`, `config.yaml`, `permission.yaml`, every other
arm of `bin/gsp`, and every file inside `$GSP_MAIN`.

This document's own PR is specification-only: the new document, its
four decision records, the `specs/README.md` §2 map row, its change
file and a regenerated `specs/state/`. No code, in this version or any
later one.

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

and prints, on stdout and nothing else, one line per selected document
in FR-005's order, carrying its doc id, its repo-relative path, how
many of its cited paths the window touched, how many it cites in total,
and when it was last swept or that it never was (§0.8). Every
subcommand also takes `--cache <path>` (default
`$GSP_CACHE/asbuilt.state`), so the order and the last-swept column are
inputs a test supplies rather than ambient facts.

The **candidate set** is every document the index at `--main` lists
(`gsp-spec-index --root <dir> build`, the `docs` array) except:

1. the two files that sit directly in `specs/` — `README.md` and
   `constitution.md` — which ENS-GSP-CORPUS-001 FR-001 makes the map
   and the house rules, neither of which is a specification; and
2. any document whose `**Status:**` line's state word resolves to
   `superseded` or reads `deprecated`, read with the index's own
   `state_map` so one vocabulary governs both
   (`libexec/gsp-spec-index:state_map`).

A **cited path** is a single-backtick token in the document that
resolves to an existing file under `--main`, by exactly these rules: the
token is taken up to its first `:`, so `bin/gsp` yields `bin/gsp`;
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

**FR-003.** The helper owns `$GSP_CACHE/asbuilt.state`, a line-based
file of three kinds of record — `sweep`, `doc` and `auto` — whose
fields §0.8 draws.

The `sweep` line is the last **fully** swept sha for that checkout —
the dictated content of the file — and each `doc` line is when that
document was last swept to completion, which is what FR-005's order
reads. Every record is keyed by the absolute `--main` path because one
`$GSP_CACHE` serves every checkout on the machine, and a storefront sha
must never be read as a goose-config one. The helper exposes
`state show --main <dir>` (the current `sweep` sha or `none`, then the
`doc` lines) and `state advance --main <dir> --sha <sha> --docs <file>`
(rewrite that checkout's records, leaving every other checkout's bytes
untouched).

The `auto` line and two further subcommands were added in v1.0.2 for
§4.7's trigger. An `auto` line is what an *automatic* sweep wrote as its
last act — its `<outcome>` is one of `complete`, `partial`, `quota`,
`no-verdict` or `error`, and `<docs-verified>` is how many documents it
got a parsed verdict for — and a sweep run without FR-004's `--auto`
writes none, so the record says how the trigger has been behaving and
nothing else.
`state auto --main <dir> --outcome <word> --docs <n>` writes it, and
`state due --main <dir> --days <n>` is FR-016's due predicate itself: it
prints one word (`due` or `fresh`), exits 0 when a sweep is due, 1 when
it is not, and 2 on a usage error, so the date arithmetic lives in
Python rather than in `bin/gsp` (H-02). Every subcommand reads
`--cache` as FR-001 defines it. A malformed or
unreadable file is reported and treated as empty, never repaired in
place: losing a marker costs one wider sweep, and guessing at a
half-written one costs a false "no drift".
*Acceptance:* `tests/asbuilt` asserts a round trip, that `advance` for
one `--main` leaves another `--main`'s lines byte-identical, that a
truncated file reads as empty with a message, that `state auto` round
trips and leaves another `--main`'s lines byte-identical, that
`state due` answers from the seeded file alone for every case FR-016
enumerates and exits 0, 1 and 2 as specified, and that `state show`,
`state auto` and `state due` each make no network and no `git` call.

### 4.2 The command: `gsp asbuilt`

| ID | Requirement |
|---|---|
| **FR-004** | `gsp asbuilt [--all] [--max N] [--auto]`, behind one lock. |
| **FR-005** | `--max` bounds the run; the order is oldest-swept first. |
| **FR-006** | One dated report, carrying only the differences. |
| **FR-007** | The swept sha advances only on a complete, clean sweep. |

**FR-004.** A new `asbuilt` arm in `bin/gsp` runs, for `--main`
defaulting to `$MAIN`:

1. FR-018's lock, taken before any state file is read and held for the
   whole run. A sweep that cannot take it stops here: it verifies
   nothing, writes no report and advances no marker, and FR-018 states
   what it prints and FR-007 the code it exits.
2. `--base` = `git -C $MAIN rev-parse HEAD`, because the tree
   `gsp verify` reads is that checkout's working tree, so the sha the
   state file records must be the one the claims were checked against.
3. `--since` = the `sweep` sha FR-003 holds for `$MAIN`, or `none` when
   there is none; `--all` forces `none`.
4. `gsp-asbuilt select` with those three values.
5. For each selected document, in FR-005's order, up to `--max`: the
   FR-008 quota preflight, then `gsp verify <repo-relative path>`,
   **one at a time**. No two `gsp verify` runs inside one sweep
   overlap: a sweep exists to not compete for the subscription, and
   each run's output is bounded by being read before the next starts.
   Two *sweeps* do not overlap either, and that is step 1's lock
   rather than this rule — `$GSP_CACHE/verify-*` paths are derived
   from the document's basename, so two sweeps that reach the same
   document collide in files §0.7 keeps outside this unit's scope.
6. `gsp-asbuilt unanchored`, and the FR-006 report.

`--auto` is the only difference between a sweep a human started and
one FR-017's trigger detached, and it changes exactly two things: the
run writes FR-003's `auto` record as its last act, and a lock it
cannot take is silent rather than reported (FR-018). The selection,
the order, the bound, the report and the advance rule are identical,
which is what keeps the trigger a launcher rather than a second mode.

There is no cron entry, no `systemd` timer, no `/schedule` routine and
no clock anywhere in **the arm**: the arm sweeps the selection it is
given and reads no date to decide whether to sweep at all. The clock
that decides *when* a sweep starts lives in the command-start trigger
(§4.7 FR-016), outside this arm, so `gsp asbuilt` behaves identically
whether a human or FR-017's detach invoked it — which is what makes the
trigger a small addition rather than a second mode
(OD-GSP-ASBUILT-001-001).
*Acceptance:* `tests/asbuilt` drives the arm with a `goose` shim that
appends a start and an end line per invocation and asserts the lines
strictly alternate (no start follows a start), and that the `--params
spec=` values are the selected documents in FR-005's order. A further
case runs one fixture twice under two system dates a month apart and
asserts the two reports and the two state files agree once their own
timestamps are elided: the arm reads no clock, and the §4.7 trigger
that does carries its own cases (FR-016).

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
produced no valid verdict (the code `die5` already uses); `4` a sweep
was already running, so this one did nothing (FR-018); `2` a usage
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
*Acceptance:* `tests/asbuilt` supplies every rung's verdict from the
test itself, offline and with no HTTP anywhere (FR-015), and asserts:
all rungs `ok` runs every document; all rungs `soft` stops before the
first document with rc 3, no `goose` call, no `sweep` line and the
reason in the report; one rung `ok` with the rest `hard` runs; all
rungs `unknown` runs; `GSP_QUOTA=off` runs with no rung's verdict read
at all; and a mid-sweep flip to `soft` stops after the documents
already done, keeping their `doc` markers.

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
fixture `specs/` tree byte-identical to a pre-run copy; and compares
an inventory of the fixture checkout and of `$GSP_CACHE`'s parent
taken before and after the run, asserting every path that was created
or modified lies under `$GSP_CACHE`.

### 4.5 The five documentation surfaces

| ID | Requirement |
|---|---|
| **FR-010** | `subcmd_help asbuilt` and a `gsp help` row and env line. |
| **FR-011** | One root `docs/REFERENCE.md` section and one command-table row. |
| **FR-012** | One `references/pointers.md` row, and no default in it. |
| **FR-013** | One `install-manifest.txt` line and its `INSTALL.md` line. |

**FR-010.** `SUBCMD_USAGE[asbuilt]` carries the usage text, and
`subcmd_help asbuilt "${1:-}"` is the arm's first statement, so
`gsp asbuilt --help` prints and exits 0 before anything runs
(`bin/gsp`). `gsp help` gains one `gsp asbuilt` row beside the
`gsp verify` row it depends on (`bin/gsp:resolve_spec_by_id`), marked `(cloud,
read-only)`, and the env block gains `GSP_ASBUILT_MAX` with its
default, in the form ENS-GSP-GATES-001 FR-017 requires of every new
variable (FR-019 adds the two the trigger needs, in the same form and
beside it).
*Acceptance:* `tests/asbuilt` asserts `gsp asbuilt --help` exits 0 and
prints the usage, naming `--all`, `--max` and `--auto`, with no model
call and no `git` call; that `gsp help` names `gsp asbuilt` and
`GSP_ASBUILT_MAX`; and that the row says `cloud`.

**FR-011.** The root `docs/REFERENCE.md` gains one section — placed with the
other operator sections, titled so it cannot be confused with install
drift (§0.2) — stating what the sweep selects, that `--max` is the cost
bound, that it never edits or posts, and where the report lands; and
one `gsp asbuilt` line in the command table that already carries
`gsp verify` (`docs/REFERENCE.md:#why-this-way-round-revised-2026-08-28`).
Nothing else in that file is touched:
ENS-GSP-CORPUS-001 §0.3 reserves its restructuring for a later unit,
and documenting a new command is not that restructuring.
*Acceptance:* `tests/asbuilt` asserts the file names `gsp asbuilt` in
both places, and that the diff against `origin/main` touches no other
`docs/REFERENCE.md` heading.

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
*Acceptance:* `tests/install`'s FR-008 checker (`tests/install`)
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
suite also asserts `libexec/gsp-asbuilt` is mode 755.
*Acceptance:* `bash tests/run` exits 0 with the suite sourced, and the
suite makes no network call: the `gh` and `goose` shims record every
invocation and the quota fixture never opens a socket.

### 4.7 The automatic trigger (v1.0.2)

| ID | Requirement |
|---|---|
| **FR-016** | A primary command start checks whether a sweep is due. |
| **FR-017** | A due sweep is detached and the command is unaffected. |
| **FR-018** | At most one sweep at a time, behind one shared lock. |
| **FR-019** | `GSP_ASBUILT_AUTO` and `GSP_ASBUILT_EVERY_DAYS`, documented. |

**FR-016.** `bin/gsp` gains one trigger block in its command-start
section, beside ENS-GSP-INSTALL-001 FR-007's drift banner
(`bin/gsp:goose_run`), which asks one question — is a sweep due for
`$MAIN`? — and does nothing else. It runs for exactly the three
commands `gsp help` presents as primary (`bin/gsp:head_of`):
`define`, `build` (including `build continue`) and `build-pr`. It runs
for no machinery command, and it must not run for `asbuilt` itself,
which would make every sweep trigger the next one.

A sweep is **due** for a checkout when both of these hold:

1. that checkout has no `sweep` record in `$GSP_CACHE/asbuilt.state`
   (FR-003), or its timestamp is more than `GSP_ASBUILT_EVERY_DAYS`
   days old; **and**
2. the state file holds no later advance for that checkout — no `doc`
   line and no counting `auto` line newer than the same interval.

Clause 1 is the owner's rule as dictated: "last completed" is the
`sweep` line FR-007 advances, and no state file at all counts as due.

Clause 2 is what stops the rule from running continuously, and it is
not optional. Measured in §2, every selection in this repository
truncates at `--max 5`, so FR-007 never advances the `sweep` line here
and clause 1 alone would be true at every primary command start for
ever — one sweep launched per command, five cloud calls a time, which
is precisely the review-loop starvation this unit exists to prevent.
An `auto` line **counts** for clause 2 unless its `<outcome>` is
`quota` and its `<docs-verified>` is 0: a sweep that was stopped at the
preflight before it verified anything spent nothing and is retried on a
later command start, exactly as the owner's answer says, while a sweep
that made even one cloud call has had its interval. A `doc` line counts
because a truncated sweep did its bounded share of the work; the rest
of the selection is reached by the next interval or by a manual
`gsp asbuilt`, which is the cost of bounding the trigger and is stated
here rather than discovered later.

The trigger reads the answer from `gsp-asbuilt state due` (FR-003) and
reimplements none of it. `GSP_ASBUILT_AUTO=0` skips the whole block
before it reads anything (FR-019). Every failure inside the block — an
unreadable state file, a missing helper, an unparseable date, a
`state due` that exits 2 — is swallowed and the block then does
nothing, which is FR-007's banner discipline and is what makes the
trigger unable to break a command that would otherwise have worked.
*Acceptance:* `tests/asbuilt` seeds `$GSP_CACHE/asbuilt.state` and runs
each primary command with a `goose` shim and a stubbed `gsp asbuilt`
that records its invocations, asserting: a `sweep` record 20 days old
triggers exactly one sweep; one 2 days old triggers none; no state file
at all triggers one; a 20-day `sweep` record with a 2-day `doc` line
triggers none; a 20-day `sweep` record with a 2-day `auto` line of
outcome `quota` and 0 documents triggers one; the same line with
outcome `partial` triggers none; `GSP_ASBUILT_AUTO=0` triggers none;
and that `gsp status`, `gsp quota` and `gsp asbuilt` itself trigger
none with the same due cache.

**FR-017.** When FR-016 says a sweep is due, the trigger launches

```text
gsp asbuilt --auto --max <GSP_ASBUILT_MAX, default 5>
```

**detached**: its own session (`setsid`, falling back to `nohup`),
stdin from `/dev/null`, stdout and stderr both redirected to
`$GSP_CACHE/asbuilt/auto-<YYYY-MM-DD>-<HHMMSS>Z.log`, and no `wait`
anywhere. The trigger then returns and the command the operator ran
continues as though the block were not there.

Three properties are required, and each is a distinct failure the
implementing PR may not ship:

1. **It never blocks.** The trigger adds no step that waits on the
   sweep, and the launch itself is bounded work: resolve the helper,
   read the state file, start one process. No model call, no `gh` call,
   no `git fetch`.
2. **It never changes the outcome.** The primary command's exit code,
   stdout and stderr are identical to the same command run with
   `GSP_ASBUILT_AUTO=0`, except for at most one `note` line naming the
   log path. The parent discards the detached sweep's exit code. Its
   `auto` record keeps only the outcome *category* (FR-003: `0` ->
   `complete` or `partial`, `3` -> `quota`, `5` -> `no-verdict`,
   anything else -> `error`). The exact code is not kept anywhere: the
   record holds the category and nothing more, and the run's
   `auto-*.log` is its stdout and stderr only. So a sweep that exits 3
   at the quota preflight never turns a green `gsp build` red.
3. **It never shares the parent's streams or ledger.** The sweep writes
   only under `$GSP_CACHE` (FR-009) and does not inherit the parent's
   `RUN_LEDGER`, so the parent's retrospective counts the parent's
   calls and the sweep's spend is attributed to the sweep.

The sweep so launched is an ordinary `gsp asbuilt` but for `--auto`:
FR-004's sequence — its lock included — FR-005's bound and order,
FR-006's report, FR-007's advance rule and FR-008's per-document quota
preflight all apply unchanged, which is the whole reason the trigger
needs no second code path. A sweep stopped at the preflight exits 3
into its own log, writes an `auto` record of outcome `quota`, advances
no `sweep` sha, and is therefore due again at the next primary command
start (FR-016).
*Acceptance:* `tests/asbuilt` runs the same due primary command twice —
once as it is, once with `GSP_ASBUILT_AUTO=0` — with a `goose` shim,
and asserts the two exit codes are equal and the two stdouts identical
once the log-path line is removed; asserts the parent returns before a
stubbed sweep that sleeps has finished; asserts exactly one file
appeared under `$GSP_CACHE/asbuilt/` matching `auto-*.log`, that the
sweep's output is in it and in neither the parent's stdout nor its
stderr.

**FR-018.** Every sweep takes an exclusive non-blocking `flock` on
`$GSP_CACHE/asbuilt.lock` as FR-004's first step and holds it for its
whole life — a sweep a human started and a sweep FR-017 detached
alike, on the one lock, in the form `bin/gsp` already uses for a spec
loop (`bin/gsp:spec_freeze_guard`). The process doing the sweeping holds it,
never the primary command that launched it, so a `gsp build` that
detached a sweep holds no lock of its own.

One at a time is not a nicety here. Two concurrent sweeps would write
the same `$GSP_CACHE/verify-<basename>.*` paths (FR-004), interleave
blocks inside one dated report (FR-006) and race each other's
`state advance` (FR-003) — and two primary commands starting a minute
apart is the ordinary case, not the unlucky one. Those collisions
cannot be engineered away by this unit: the `verify-*` paths are
`gsp verify`'s own and §0.7 holds that command out of scope, so
serialising whole sweeps is the only fix available. That is why there
is no exemption for a run an operator started — an exemption would
leave exactly the race this requirement exists to remove, in shared
state neither sweep owns.

A sweep that cannot take the lock does nothing: no `gsp verify`, no
cloud call, no report, no `doc` marker and no `sweep` sha. It never
waits and never queues — the blocking wait `gsp review` uses
(`bin/gsp`) is deliberately not copied, because a sweep is
unattended work nobody is waiting on, and a refusal the operator can
re-run costs less than a terminal held open for up to half an hour.
What it says depends on who asked for it:

- **manual** (no `--auto`): one line on stderr naming the lock, and
  the newest `$GSP_CACHE/asbuilt/auto-*.log` when there is one — the
  live sweep may be another manual run, which writes no such log —
  and exit 4 (FR-007). The operator asked for a sweep and must never
  be told one happened.
- **automatic** (`--auto`): nothing beyond its own log, exit 4 — which
  FR-017 discards — and **no `auto` record**, because a run that spent
  nothing must not consume FR-016's interval.

FR-016's trigger makes the same non-blocking check before it launches,
so the ordinary busy case starts no process at all, and a trigger
whose check fails does nothing: it is not an error, it prints nothing,
and it never queues. That check is an economy and not the guarantee —
between it and the detached sweep's own `flock` another sweep can take
the lock, and then the detached sweep exits 4 having spent nothing. A
lock left by a killed sweep needs no reaper: the descriptor dies with
the process, so the next sweep takes it.
*Acceptance:* `tests/asbuilt` holds the lock from the test itself and
asserts a due primary command launches no sweep, exits with its own
unchanged code and prints no error; that a manual `gsp asbuilt` with
the lock held exits 4, names the lock on stderr, makes no `goose`
call, writes no report and leaves the state file byte-identical; that
an `--auto` sweep with the lock held exits 4, prints nothing outside
its log and writes no `auto` record; releases the lock and asserts the
next due command launches exactly one sweep and the next manual run
completes; and asserts two due commands started back to back produce
exactly one sweep and exactly one `auto` record.

**FR-019.** `gsp help`'s env block gains two variables, beside
`GSP_ASBUILT_MAX` (FR-010) and in the form ENS-GSP-GATES-001 FR-017
requires of every new name:

| Variable | Default | Effect |
|---|---|---|
| `GSP_ASBUILT_AUTO` | `1` | `0` skips FR-016's trigger entirely. |
| `GSP_ASBUILT_EVERY_DAYS` | `14` | The interval FR-016's due test reads. |

`GSP_ASBUILT_AUTO=0` is the single off switch, and it is what a test, a
CI run and an operator who wants a quiet terminal all reach for; it has
to skip the block *before* the state file is read, so that an
unreadable cache cannot make the switch itself fail. A
`GSP_ASBUILT_EVERY_DAYS` that is not a positive integer is a usage
error for `state due` (rc 2) and makes the trigger do nothing — never a
silent fall back to a hidden default that disagrees with the documented
one.

These two names are why ENS-GSP-SKILL-001 FR-019's drift guard is named
in FR-012: a `GSP_*` name any file under `skills/` mentions must be read
somewhere in `bin/gsp` or `libexec/`, and FR-012's pointer row may
describe what the sweep reports but still may not carry either variable
or its value (ENS-GSP-SKILL-001 FR-003).
*Acceptance:* `tests/asbuilt` asserts `gsp help` names both variables
with their defaults; that `GSP_ASBUILT_AUTO=0` makes a due primary
command launch nothing and read no state file, with the file made
unreadable for the case; and that `GSP_ASBUILT_EVERY_DAYS=0` and `=x`
each make `state due` exit 2 and the trigger launch nothing.

### 4.8 Implementing-PR hand-off

Every obligation this document places on the implementing PR's body:

| Requirement | PR-body evidence |
|---|---|
| §4.1 FR-001 | A real `select`: the window, selected, candidates. |
| §4.2 FR-006 | One real report's header block, with the counts. |
| §4.3 FR-008 | That `GSP_QUOTA=off` was unset, and the verdict. |
| §4.5 FR-011 | The `docs/REFERENCE.md` diff's heading list. |
| §4.6 FR-015 | `bash tests/run`'s check count and failure count. |
| §4.7 FR-016 | One real `state due`: the record, the interval, the answer. |
| §4.7 FR-017 | One primary command's rc and stdout, trigger on and off. |
| §4.7 FR-018 | One sweep from two due commands; a refusal's rc and line. |
| §6 | The cloud-call count of the demonstrated sweep. |

## 5. Non-goals

- A scheduler. No cron entry, no `systemd` timer, no `/schedule`
  routine and no post-merge hook: the automatic sweep
  OD-GSP-ASBUILT-001-001 chose is a due test at the start of a primary
  command the operator ran anyway (§4.7 FR-016), so a machine on which
  nobody runs `gsp` sweeps nothing.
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
| Automatic sweeps started per interval | 0 | 1 per checkout |

The second is the one that matters and the one §0.3's ordering rule
exists for: with a per-document marker and oldest-first order, eight
bounded sweeps reach all 39 storefront documents even when every
selection truncates — which, measured in *this* corpus, every selection
does. Without it the figure is 5 documents, for ever.

The fourth is the trigger's own bound, and the figure FR-016's clause 2
exists to hold: with `GSP_ASBUILT_EVERY_DAYS` at 14 one checkout starts
at most one automatic sweep a fortnight however many primary commands
run in it, countable from the `auto` records in
`$GSP_CACHE/asbuilt.state`. A figure above 1 means clause 2 is not
holding — which in this corpus, where FR-007 never advances the `sweep`
line (§2), is the failure to watch for.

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
4. No line added or modified exceeds 80 columns (H-01), except the
   rows `gsp state write` generates in `specs/state/*.md`. That
   generator emits table rows that cannot wrap, `tests/corpus` asserts
   the files it wrote are the committed ones, and the carve-out is the
   constitution's to grant, not this unit's: it is PR #139's
   v1.0.1 amendment of H-01 (owner, 2026-11-10). Named here,
   unreconciled here.
5. No file's execute mode changes except the one new executable this
   unit adds: `libexec/gsp-asbuilt` at 755, with `tests/asbuilt` at 644
   like every other suite (H-01).
6. The PR carries no secret, key or token; `.gitignore` is unchanged or
   only extended (H-04). The report under `$GSP_CACHE` lies outside
   every checkout, so no new ignore rule is needed.
7. A real sweep against the storefront checkout is demonstrated in the
   implementing PR body, with the §4.8 evidence.
8. `python3 libexec/gsp-spec-index --root . check` reports `ok` with 0
   warnings, and `specs/state/` is regenerated by `gsp state write`,
   never by hand (ENS-GSP-CORPUS-001 FR-007).
9. Neither this specification's PR nor its implementing PR is ever
   self-merged (H-05, M-01).
10. `tests/install`'s FR-008 case and `tests/skill`'s FR-019 drift
    guard pass unmodified (FR-012, FR-013).
11. No primary command's exit code or stdout is changed by the trigger,
    beyond the one `note` line FR-017 allows; `GSP_ASBUILT_AUTO=0` is
    the switch that demonstrates it (FR-017, FR-019).
12. No two sweeps run at once, manual or automatic: every sweep holds
    `$GSP_CACHE/asbuilt.lock` for its whole life, and one that cannot
    take it verifies nothing and exits 4 (FR-004, FR-018).

**History:** see specs/changes/, newest v1.0.6
