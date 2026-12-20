# GSP Cockpit — Mission Control Over The Lanes gsp Already Runs

**Specification ID:** ENS-GSP-COCKPIT-001
**Status:** `Proposed` — the implementing PRs MAY begin once this
specification reaches Ready, per the owner's 2026-12-02 instruction that a
working mission control is wanted as a set of PRs.
`ENS-GSP-COCKPIT-001-ADOPT` is `proposed`: adopting the document as
drafted is the owner's act and gates nothing here. The seven records
`-001` to `-007` are `accepted`, being the owner's own words of
2026-12-02. The seven delegated records `-008` to `-014` and
`OD-GSP-COCKPIT-001-015`'s five answers are now `accepted` too, by the
same 2026-12-02 overnight-run delegation, effective on the owner's
merge of PR #241 under H-07 (§0.4).
**Version:** 1.2.0
**Date:** 2026-12-02
**Owners:** the repository owner — adoption; the seven delegated
records `-008` to `-014` and `OD-GSP-COCKPIT-001-015`'s five answers,
each accepted by delegation on merge; no other approver.
**Map:** One read model over the lane files `gsp` already writes,
rendered as a `curses` terminal UI and a JSON CLI under `gsp cockpit` —
lifecycle, health and progress with the evidence for each, plus a
read-only `ping` and a gated `wake`. Read it before changing what a lane
records, or before adding a view over `$LAUNCH_DIR`.
**Governing and related specifications:** ENS-SDS-001 (normative
language, §0.1); the constitution's H-01, H-02, H-03, H-05, H-06, H-07
and P-01; ENS-GSP-SKILL-001 (FR-014 the lane launcher this unit extends
and whose amendment it owes, §0.3; FR-016 the install mode rule; FR-019
the drift guard a new command must survive); ENS-GSP-CONT-001 (FR-001
the per-PR case file this unit reads and never writes); ENS-GSP-TELE-001
(FR-015 the five correlation columns this unit joins on, FR-016 the
append-only widening that makes a six-column row still readable, FR-019
the run-ledger archive that bounds what this unit can read);
ENS-GSP-HARD-001 (FR-005 `timeout_for`, the per-role budget §5.6 reads
as its stall threshold); ENS-GSP-QUOTA-001 (the `$GSP_CACHE/quota/`
snapshots §5.5 reads as a wait reason); ENS-GSP-METRICS-001 (§0.2 the
weekly window this unit does not duplicate, which §2.5 measures);
ENS-GSP-SKEPTIC-001 (FR-043 the `GSP_*` namespace freeze §3.4 honours);
ENS-GSP-FREEZE-001 (§5.4 Guard 2, which the `Status:` block above is
written to pass, and Guard 1, which decides where FR-040 lands);
ENS-GSP-PROSE-001 (FR-001 the prose rule, FR-003's requirement word
caps, FR-004's `Why:` line); ENS-GSP-INSTALL-001 (FR-001 the manifest's
mechanical mapping); ENS-GSP-CORPUS-001 (FR-003 the `**History:**`
pointer, FR-006 registration); ENS-GSP-OWNER-001 (`Deprecated`, read in
§2.5 and implemented nowhere).
**History:** see specs/changes/, newest v1.2.0

## 0. Document control and precedence

### 0.1 Normative language

MUST, MUST NOT, SHOULD and MAY carry their ENS-SDS-001 meanings. Every
MUST in this document is numbered `ENS-GSP-COCKPIT-001-FR-nnn` in §10
and written there as a bare `FR-nnn`. A sentence in §0 to §9 describes,
motivates or measures; it binds nothing on its own. Where §5 to §7 and
§10 disagree, §10 governs.

### 0.2 Scope of authority

This document owns five new paths and nothing else:

- `libexec/gsp-cockpit` — the read model, the renderer and the two
  actions, in Python (H-02);
- `tests/cockpit` — the offline suite, with its fixtures under `tests/`;
- `$GSP_CACHE/cockpit-audit.log` — the append-only action log (§7.3);
- `<lanes-root>/<tag>/launch.json` — the launch record (§5.2);
- `install-manifest.txt` — the one new row for `libexec/gsp-cockpit`
  (FR-039).

In `bin/gsp` it owns exactly: one new `cockpit)` arm and the
`gsp --help` rows for the command. In `skills/gsp-operator/` it owns
the launch record's write in `scripts/launch` (§5.2), the `SKILL.md`
pointer to the new command, and the reference text §7 names.

**It owns no existing report and no existing state.** `gsp status`,
`gsp usage`, `gsp retro`, `gsp incidents`, `gsp metrics` and `gsp case`
print byte-identically after this change. No file this unit reads gains
a field, a column or a row because of this unit. The two writes it makes
are its own: the audit log, and the launch record inside the lane's own
run directory. A reviewer who finds an existing output line moved has
found a defect in the implementing change, not a design choice.

**One lane behaviour changes, and only one.** `scripts/launch` writes
one more file before it starts the lane. It does not change what it
resolves, what it refuses, what it prints, its exit codes, or the three
header lines it writes into the lane log. A failure to write the record
starts the lane anyway (§5.2).

H-06 holds. Nothing here is visible to the storefront workflow: this
unit reads how `gsp` ran and never what a round was asked to do. A
storefront round runs byte-identically after this change, and §4 keeps
the storefront's own cache out of a cockpit the owner did not point at
it.

### 0.3 Relationship to the documents this touches

**ENS-GSP-SKILL-001 FR-014 is amended, by this same PR.** FR-014 read
"writes two files under a per-run directory keyed by `<tag>`"; this PR
amends it to name the third, `launch.json` (§5.2), under the owner's
delegated answer to §0.4 item 4 (`OD-GSP-COCKPIT-001-015`). Under
ENS-GSP-FREEZE-001 Guard 1 a spec edit and a code edit may not share a
commit, so the amendment still cannot ride the PR that changes
`launch` itself; FR-040 sequences that PR after this one instead.
SKILL-001 FR-014 is **reconciled** as of this PR.

**ENS-GSP-TELE-001 is the correlation authority and stays so.** This
unit defines no new column, no new run id and no new session id. It
joins on FR-015's five fields exactly as they are written, and it
honours FR-016 by reading a row's leading columns by position and
treating the trailing five as absent where a row is narrower — which
§2.2 measures as the majority case on the owner's own disk.

**ENS-GSP-CONT-001 FR-001's case file is read and never written.**
§5.5 takes `last_reviewed_sha` and the `findings[]` statuses from it as
progress evidence. It adds no field, mints no finding id, and calls
`gsp case build` never — a `gh` call is forbidden in the refresh path
(§5.9).

**ENS-GSP-HARD-001 FR-005 supplies the stall threshold.** §5.6 reads
`timeout_for(<recipe>)`, the per-role budget already in production, and
defines no second table of seconds that could disagree with it.

**ENS-GSP-METRICS-001 is not duplicated.** §0.2 of that document owns a
weekly window, a threshold and a diff over `$GSP_CACHE`; this document
owns a live, per-stream view with no window, no threshold and no diff.
§2.5 records why its output cannot feed this one.

**ENS-GSP-OWNER-001 is `Deprecated` and is implemented nowhere.** §2.5
records what it would have classified and why that is not this.

**Constitution H-06 keeps storefront-workflow behaviour out of scope.**
Nothing here redefines ENS-WORKFLOW-001.

### 0.4 Adoption gate

The owner named the direction, the technology, the command surface and
the design baseline in the 2026-12-02 problem statement; those are
`-001` to `-007`, `accepted`, and §5 to §7 are written to them. Five
further choices were the owner's alone. Round on PR #241 answers all
five by delegation, under the owner's 2026-12-02 overnight-run
instruction ("unblock yourself by making decisions rather than waiting
on me"): each is `accepted`, `decided_by: owner (by merge of PR
#241)`, per H-07, recorded in `decisions/OD-GSP-COCKPIT-001-015.md`.
That record is the one place the five answers live; §0.3, §4, §5.6 and
§7.3 point to it rather than restating an answer.

Adoption itself is `ENS-GSP-COCKPIT-001-ADOPT`, `proposed`. The
`Status:` block states what MAY begin without it.

## 1. Executive decision

`gsp` ships a cockpit: one read model over the files it already writes,
rendered two ways — a `curses` terminal UI and a JSON CLI — under one new
subcommand, `gsp cockpit`. It separates five states an operator cannot
tell apart today: running, waiting on purpose, suspected stall, finished
and needing the owner, and failed. It is independent of Agent Deck, takes
only that project's visual conventions, and adds no dependency: Python 3
with stdlib `curses`, which the machine already has (§3.2).

It is read-only in the refresh path — no model call, no `gh` call, no
network — and it carries exactly two actions: `ping`, a local liveness
probe that mutates nothing, and `wake`, which re-launches a finished or
dead lane through the launcher that already refuses a running tag. Both
are confirmed, revalidated at execution and logged append-only.

One lane behaviour changes: the launcher records what it was started
with. Today it records the arguments and not the environment, and that
gap is not only wake's problem — it is why a lane cannot name which
project it belongs to (§2.4).

## 2. Problem and evidence

### 2.1 What a lane records, and what it does not

`skills/gsp-operator/scripts/launch` is the one file in this repository
that starts a lane; there is no top-level `scripts/` directory. It
creates `<lanes-root>/<tag>/` and writes three files
(`skills/gsp-operator/scripts/launch`):

| File | Written by | Content |
|---|---|---|
| `log` | launch, then the lane | three `launch:` lines, then the output |
| `status` | the supervisor, once | `exit=<rc>[ SIG<name>]`, then `DONE` |
| `pid` | the lane, then removed | the leader's pid, deleted at the end |

The three header lines are `launch: gsp=<abs path>`,
`launch: args=<shell-quoted argv>` and `launch: started=<ISO>`. The
lanes root is `$LAUNCH_DIR`, default `~/.cache/gsp-lanes`
(`scripts/launch`). `LAUNCH_DIR` and `LAUNCH_GSP` are deliberately
not `GSP_*`-named, so the drift guard's "every `GSP_*` the skill names
is read by the code" check stays meaningful (`scripts/launch`).

What is **not** recorded is the environment. `GSP_CACHE`, `GSP_REPO`,
`GSP_MAIN` and every role pin are whatever the launching shell exported,
and nothing in the run directory names them. §2.4 is the consequence.

### 2.2 The lane corpus, counted

Read on 2026-12-02 from the owner's own `~/.cache/gsp-lanes`:

| Fact | Count |
|---|---|
| lane directories | 575 |
| with a `DONE` line | 550 |
| of those, `exit=0` | 363 |
| of those, `exit!=0` | 187 |
| with a `pid` file and no `DONE` | 23 |
| with neither | 2 |
| logs carrying a `launch: args=` line | 573 |

The exit codes under `exit!=0` are 84×1, 41×7, 26×2, 13×5, 11×6, 5×3,
4×4 and 3×143. `gsp` spends those codes distinctly — 1 is `die`, 2
`halt`, 3 a DECIDE packet, 4 a spent round cap, 5 an invalid verdict, 6 a
freeze refusal (`bin/gsp:die`) and 7 an unresolved Skeptic verdict
(`bin/gsp`) — so **41 lanes ended holding a question for the
owner** and nothing distinguishes them in the tree from the 84 that
simply died. That distinction is the fourth state this document exists
to show.

Three of those 187 read `exit=143`, and exactly one of the three carries
the signal name as `exit=143 SIGTERM`. The second field is therefore
optional in the data, whatever ENS-GSP-SKILL-001 FR-014's acceptance
expects, and a reader tolerates both forms, per FR-008.

The 23 lanes with a live-looking `pid` file are the ambiguity itself. On
2026-12-02, 22 of their 23 pids were dead and one was alive; the dead
ones' logs were last touched between 2,547 and 19,064 minutes earlier.
A `pid` file is removed by the supervisor on a clean end
(`scripts/launch`), so a surviving one means the supervisor itself
was killed — and from outside, that is indistinguishable by file
inspection alone from a lane still working.

Two further measurements bound what a reader may assume. Of 2,540 rows
in the goose-config cache's `incidents.log`, 1,619 carry six columns and
921 carry twelve: ENS-GSP-TELE-001 FR-016's append-only widening is not
a corner case but the majority shape. And of the 764
`$GSP_CACHE/run-*.ledger` files present, the newest is dated
2026-11-25, because FR-019 archives them — so a per-run ledger is not a
source a live view can rely on, and `$GSP_CACHE/retro/ledger.tsv` (735
rows, carrying the same columns plus the correlation five) is.

### 2.3 Eight hours of `exit=1`, on #235

The problem statement's #235 is reconstructible from the tree. Five
lanes targeted it:

| Tag | Command | Status | Started | Ended |
|---|---|---|---|---|
| `rc-i235` | `loop 235` | `exit=1` | 08:41 | 09:06 |
| `rd-i235` | `loop 235` | `exit=1` | 11:00 | 11:04 |
| `cfx-p235` | `fix 235 …` | `exit=0` | 11:19 | 12:34 |
| `lp-p235` | `loop 235` | `exit=1` | 12:35 | 20:55 |
| `fin-i235` | `loop 235` | `exit=0` | 20:56 | 21:01 |

`lp-p235` ran **eight hours and twenty minutes** and ended `exit=1`. Its
log's last two lines name the cause — `pr-fix on claude-acp:
post-condition unmet: no push`, then `every rung for 'pr-fix' failed` —
and three lines above them the lane states that the round's reviewer had
posted `## Findings: None` at its turn cap, so the PR read clean and was
not READY. The PR opened 2026-12-01T00:51Z and merged
2026-12-01T21:26Z: 20.6 hours.

Nothing was hidden. Every fact above is in a file the operator could
have opened, in a directory holding 575 of them, with no index and no
view that puts a lane's command, its state and the age of its last
progress on one line.

### 2.4 A lane cannot name its own project

The owner runs two projects out of one lanes root. The operator skill's
own env profiles separate their caches —
`skills/gsp-operator/references/env-goose-config.md:#a-cache-of-its-own-so-a-storefront-run-cannot-read-this-one-s-rows` sets
`GSP_CACHE=$HOME/.cache/gsp-goose-config` and
`references/env-storefront.md:32` sets `GSP_CACHE=$HOME/.cache/gsp` —
and `$LAUNCH_DIR` has no such split: both projects' lanes sit together
under `~/.cache/gsp-lanes`.

The two caches' PR numbers are disjoint today (goose-config 162–239,
storefront 388–434, read from each `retro/ledger.tsv`), but nothing
makes them so, and a lane tagged `loop 235` names a number that both
repositories can mint. So the brief's first identity level — "project,
one per `GSP_CACHE` / `GSP_REPO`" — is **not resolvable from a lane
directory today**, and neither is the cache a lane's evidence lives in.
The launch record (§5.2) is what makes it resolvable, which is why it
lands in the first PR and not with `wake`.

### 2.5 Why the two existing owner-facing reports cannot feed this

**ENS-GSP-OWNER-001** would have classified **open pull requests** into
derived owner states and projected them onto GitHub labels. It is
`Deprecated` — "retired by the owner on 2026-11-18 without being
adopted … It binds nothing and MUST NOT be implemented" — and both its
records are `deprecated`. It also never had a lane in its model: its
unit of classification is a PR, and this document's is a stream. A lane
`gsp` ran that opened no PR has no row in it at all.

**ENS-GSP-METRICS-001** is `Accepted` and implemented, and it computes
something else. Its §0.2 owns "a weekly `gsp metrics` snapshot with
checked-in thresholds, a diff against last week and a baseline": one
file per ISO week under `$GSP_CACHE/metrics/`, aggregated over a window.
`libexec/gsp-metrics` reads no path under the lanes root — the string
`gsp-lanes` appears in exactly one file in this repository,
`skills/gsp-operator/scripts/launch` — so it cannot know a lane exists,
let alone whether one is alive. A weekly aggregate with a threshold is
the wrong shape for "is this lane stalled right now", and reusing its
output would mean reading last week's rate to answer a question about
the last ninety seconds.

**`gsp status`** makes one `gh pr list --state all` call
(`bin/gsp`, rendered by `libexec/gsp-status-prs`) and so is
forbidden in a refresh path (§5.9). It lists open PRs; it knows nothing
of lanes.

**`gsp usage`'s store is Goose's own, and holds no lane.**
`usage_ledger` lives in `sessions.db` —
`$HOME/.local/share/goose/sessions/sessions.db` (`bin/gsp:quota_check`) —
which Goose writes and `gsp usage` joins to the model registry
(`libexec/gsp-usage`). It is keyed by Goose session and carries
tokens and cost. Nothing in this repository builds a store over
`run-*.ledger` or `attempt-*.log`, so there is no second parser of
those files to reuse, and no pair of readers to disagree: the word
`lane` appears in `libexec/gsp-usage` zero times.

No existing report is extended, and no second copy of any report's
arithmetic is built. This document's read model derives lifecycle,
health and progress — three facts no existing report holds.

### 2.6 Decisions recorded here

| Record | Status | Decided by |
|---|---|---|
| ENS-GSP-COCKPIT-001-ADOPT | proposed | owner |
| OD-GSP-COCKPIT-001-001 | accepted | owner |
| OD-GSP-COCKPIT-001-002 | accepted | owner |
| OD-GSP-COCKPIT-001-003 | accepted | owner |
| OD-GSP-COCKPIT-001-004 | accepted | owner |
| OD-GSP-COCKPIT-001-005 | accepted | owner |
| OD-GSP-COCKPIT-001-006 | accepted | owner |
| OD-GSP-COCKPIT-001-007 | accepted | owner |
| OD-GSP-COCKPIT-001-008 | accepted | owner (merge of PR #241) |
| OD-GSP-COCKPIT-001-009 | accepted | owner (merge of PR #241) |
| OD-GSP-COCKPIT-001-010 | accepted | owner (merge of PR #241) |
| OD-GSP-COCKPIT-001-011 | accepted | owner (merge of PR #241) |
| OD-GSP-COCKPIT-001-012 | accepted | owner (merge of PR #241) |
| OD-GSP-COCKPIT-001-013 | accepted | owner (merge of PR #241) |
| OD-GSP-COCKPIT-001-014 | accepted | owner (merge of PR #241) |
| OD-GSP-COCKPIT-001-015 | accepted | owner (merge of PR #241) |
| OD-GSP-COCKPIT-001-016 | accepted | owner (merge of PR #247) |

## 3. Current implementation assessment

### 3.1 The name is free

`bin/gsp help` names 48 commands and `cockpit` is not among them. The
word appears once in the tree, in an unrelated help sentence at
`bin/gsp`. `gsp status` keeps its meaning untouched (§0.2), which
is OD-GSP-COCKPIT-001-004.

Two existing gates bind a new command name. `tests/skill`'s drift guard
check 1 fails any `` `gsp <word> `` the skill text names that
`gsp help` does not print as a command, so the `cockpit` help rows and
the skill pointer land in the same PR, per FR-038. Check 2 fails any
`GSP_*` name the skill text uses that neither `bin/gsp` nor `libexec/`
reads.

### 3.2 The platform, verified

| Claim | Measured 2026-12-02 |
|---|---|
| Python 3 with stdlib `curses` | 3.14.4; `import curses` succeeds |
| no Go toolchain | `command -v go` finds nothing |
| no Node project here | constitution H-01, and no `package.json` |
| `python3` already required | ENS-GSP-SKILL-001 §10, every `libexec/` helper |

Every one of the 25 helpers under `libexec/` is `#!/usr/bin/env
python3`, so a Python module there is the house pattern, not a new one
(H-02). A `node` binary exists on the owner's `PATH` via `nvm`; what
H-01 states is that there is no Node **project** in this repository,
which is the claim that matters and which holds.

`sync-goose-config --install` copies the paths listed in
`install-manifest.txt` and runs no package manager, so a stdlib-only
module needs nothing installed beyond that one new manifest row
(FR-040).

### 3.3 What is readable today, and what is not

Every source below is a local file. The column marks whether the fact
this unit needs is **reported** by it, **inferred** from it, or
**unknown** because nothing on disk holds it.

| Fact | Source | Grade |
|---|---|---|
| a stream exists | `<lanes-root>/<tag>/` | reported |
| its command and argv | `log` line 2, `launch: args=` | reported |
| its start time | `log` line 3, `launch: started=` | reported |
| it has ended, and how | `status`: `exit=<rc>`, `DONE` | reported |
| its leader pid | `pid`, while it lives | reported |
| the process is alive | `kill -0`, `/proc/<pid>/stat` | inferred |
| its project | nothing — §2.4 | unknown |
| its `GSP_CACHE` | nothing — §2.4 | unknown |
| a model call finished | `retro/ledger.tsv`, `run-*.ledger` | reported |
| a round was posted | `incidents.log`, `pr<N>-round<R>.md` | reported |
| a Skeptic verdict | `incidents.log` kind `skeptic-verdict` | reported |
| a spec loop's phase | `specloop-pr<N>.state` | reported |
| findings and their status | `case/pr<N>.json` | reported |
| a provider is limited | `quota/<key>.json`, `providers.json` | reported |
| a lane is in a quota wait | `log`, two `note` lines — §5.5 | inferred |
| the PR's title | nothing — `pr<N>.body` holds the body only | unknown |
| the PR's state | nothing | unknown |
| the machine was suspended | nothing reliable — §5.6 | unknown |

Four of those rows need stating rather than tabulating.

**There is no heartbeat.** No lane writes a liveness tick. Health is
therefore process liveness and nothing else, and `unknown` is the
honest value wherever the pid is gone — which is every finished lane,
because the supervisor deletes the file.

**A quota wait leaves no row anywhere.** `wait_for_provider`
(`bin/gsp`) writes to no file: it calls `note`, which prints
to stderr, which `launch` has redirected into the lane log. Its two
stable lines are `'<provider>' is over its limit. Waiting up to <N>m for
it to reopen` and `still limited; <N>m of budget left`. Fifteen of the
575 lanes carry the first. So the only local evidence that a lane is
waiting on purpose is text in its own log, and §5.5 names those two
lines as the evidence rather than guessing from an mtime.

**The PR title and state are not cached.** `pr_body_file`
(`bin/gsp:goose_run`) writes `$GSP_CACHE/pr<N>.body` and fetches only
`--json body`. No file holds a title or a state, so both fields read
`unknown` always, under the owner's own rule for an absent field. The
cockpit does not synthesise a title from the body's first line.

**There is no redaction machinery to reuse.** The repository strips no
terminal escape sequence anywhere and masks no secret anywhere; the only
secret-bearing names present in it are `DASHSCOPE_API_KEY` and
`OPENAI_API_KEY`. §5.8 therefore owns the pattern set, which is
OD-GSP-COCKPIT-001-011. The need is real and visible: the live lane
sampled on 2026-12-02 had a log tail of box-drawing characters and
cursor escapes.

**`NO_COLOR` is honoured nowhere today.** The string appears in no file
in this repository. §6.5 introduces it as this unit's obligation rather
than as an existing convention.

### 3.4 The seams this reuses, and the one it does not add

The lanes root is read from `LAUNCH_DIR`, the seam `scripts/launch`
already reads, with the same `~/.cache/gsp-lanes` default. No new
`GSP_*` name is introduced: ENS-GSP-SKEPTIC-001 FR-043's acceptance
froze that namespace corpus-wide, which `tests/install` records
in terms, and every per-invocation choice this unit needs arrives on
`sys.argv`. That is OD-GSP-COCKPIT-001-013.

The lane's own cache is read from the launch record, never from the
cockpit process's inherited `GSP_CACHE` — a cockpit run from a
storefront shell must not read a goose-config lane's evidence out of the
wrong cache. That is OD-GSP-COCKPIT-001-014.

## 4. Scope and non-goals

In scope: the read model (§5); the JSON CLI and the terminal UI over it
(§6); `ping`, `wake` and the audit log (§7); the launch record (§5.2);
the operator-skill, README and manifest text FR-039 and FR-040 name.

Out of scope, and each named because the owner named it: a browser UI;
attaching to or typing into a running agent; guide, stop, pause and
retry actions; workflow authoring; token or cost dashboards; arbitrary
shell execution; any change to how lanes are scheduled; MCP or
statusline integration; and the storefront workflow itself (H-06).

Four further exclusions this document adds:

- **No second scheduler.** `gsp` stays the only thing that starts a
  lane; `wake` starts one by calling the launcher, not by forking.
- **No new persistent state beyond §0.2's two writes.** The cockpit
  keeps no database, no cache of its own and no index. Every refresh
  re-reads the files.
- **No cross-project view by default.** A cockpit resolves the projects
  it can name from the launch records it finds; it may read a second
  project's cache, limited to the caches its streams' own launch
  records name, per §0.4 item 5 (`OD-GSP-COCKPIT-001-015`,
  `OD-GSP-COCKPIT-001-014`).
- **No Agent Deck code, and no fork of it.** §8 row 1 and row 2 record
  why, against that project's own tree.

## 5. The read model

One snapshot, pure data, no screen in it. §6 renders it twice.

### 5.1 Identity

Four levels, each resolved from a named file and from nothing else.

**Project.** The pair (`GSP_REPO`, `GSP_CACHE`) read from a stream's
launch record (§5.2). A stream with no record, or a record naming
neither, belongs to the reserved project `unattributed`, whose rows
carry no run grouping and whose evidence is read from no cache at all.
This is the honest rendering of §2.4 rather than a guess from the
cockpit's own environment.

**Run.** A PR number or a spec id, taken from the stream's `launch:
args=` line:

| Argv shape | Run |
|---|---|
| `<cmd> <digits> …` where `<cmd>` takes a PR | PR `<digits>` |
| `build`, `impl` or `define` with a path or id | that spec id or path |
| anything else | the reserved run `unlinked` |

A run named `unlinked` is shown with its stream's tag and command, never
folded into another run, and never attributed to a PR on a similarity
guess. `gsp help`'s own usage lines are the authority for which command
takes a PR as its first argument.

**Stream.** A directory under the lanes root is a stream only if it
holds at least one of `log`, `status`, `pid` or `launch.json` — the
files `scripts/launch` writes (FR-002); a directory holding none of
them is not read, not shown and never a stale reason. A directory
named `<tag>.old.<digits>` — the operator's drivers rename a finished
run this way before reusing its tag — is an earlier attempt of stream
`<tag>`, hidden until `<tag>` is expanded like any attempt, and is
never a stream of its own (FR-043, OD-GSP-COCKPIT-001-016). A `gsp`
run with no lane is not discoverable from a local file — no `gsp`
process writes its run id anywhere a reader can find it, and the
pid→`run-<id>-<pid>.ledger` bridge only closes while the `pid` file
exists — so a cockpit shows exactly the streams the lanes root holds,
and FR-006 says so rather than promising a view of runs it cannot see.

**Attempt.** The rows of `$GSP_CACHE/retro/ledger.tsv` and the
`$GSP_CACHE/attempt-<run-id>-<k>.log` files that carry the stream's run
id. For a live stream the run id resolves from the `pid` file, because
`GSP_RUN_ID` is `<timestamp>-<pid>` of the `gsp` process that `launch`
`exec`s (`bin/gsp`, `scripts/launch`). For a finished stream the
pid is gone, so attempts resolve by the run's PR column instead, and the
run id is `unknown`.

### 5.2 The launch record

`scripts/launch` writes one more file into the run directory it already
creates, before it starts the lane:

`<lanes-root>/<tag>/launch.json`, mode 600, holding `tag`, `gsp` (the
absolute path it resolved), `argv` (an array, not a quoted string),
`cwd`, `started` (the same ISO value the log's third header line
carries) and `env` — a map of **only** the `GSP_*` names in the
launching environment, plus `LAUNCH_DIR` and `LAUNCH_GSP`.

Four properties make it safe and small.

- **It is best-effort.** A write that fails prints nothing and starts
  the lane anyway, exactly as `circuit` and `gsp_case` degrade around a
  missing module. Wake then reads "unavailable — no launch record", and
  the stream's project is `unattributed`.
- **JSON is written by the helper, not by bash.** `launch` calls
  `gsp-cockpit record-launch`, resolved beside the `gsp` it has already
  resolved to an absolute path. H-02 keeps JSON construction out of
  shell, and a missing helper is the degradation above.
- **`GSP_*` only.** `DASHSCOPE_API_KEY` and `OPENAI_API_KEY` are not
  `GSP_*` and are never captured. Mode 600 holds regardless, because a
  `GSP_*` value is still the operator's own path layout.
- **Nothing already written changes.** The three log header lines, the
  `status` format, the refusal of a running tag, the printed paths and
  the exit codes are untouched (§0.2).

It is written in the first PR, not the third, because §2.4's project
level needs it and because every fixture in the suite is built around
it. That is OD-GSP-COCKPIT-001-008.

### 5.3 Lifecycle

One value per stream, from the `status` and `pid` files alone.

| Value | Evidence |
|---|---|
| `starting` | run directory exists; no `pid`, no `status` content |
| `running` | no `DONE` line; `pid` names a live process |
| `orphaned` | no `DONE` line; `pid` names a dead process |
| `finished` | `DONE`, and `exit=0` |
| `needs-owner` | `DONE`, and `exit=7` |
| `failed` | `DONE`, and any other `exit=<rc>` |

`orphaned` is the 22-of-23 class §2.2 counted: the supervisor died
before it could append, so the lane's outcome is unrecorded and
unrecoverable. It is shown as its own state and never as `failed`,
because no exit code was ever written and inventing one would be the
mass-failure mistake §5.7 forbids.

`needs-owner` is split out because 41 lanes are in it and because
`bin/gsp` already gives exit 7 that exact meaning: a Skeptic
resolution did not finish and `gsp skeptic <pr>` clears it. The row the
operator needs is "this one is waiting for you", not "this one broke".

The `exit=` line's signal field is optional in the data (§2.2), so the
parser reads the number and treats a trailing word as a label.

### 5.4 Health

Health answers "is the process there", and only that.

| Value | Evidence |
|---|---|
| `alive` | `kill -0` succeeds and `/proc/<pid>/stat` corroborates |
| `dead` | the pid file exists and the process does not |
| `not-applicable` | the stream reached a terminal lifecycle value |
| `unknown` | no pid on disk and no terminal state |

A pid alone is not trusted. Linux reuses pids, and a lane directory can
outlive a reboot by days (§2.2's 19,064-minute log). So `alive` requires
the pid to be live **and** `/proc/<pid>/stat`'s start time to be no
earlier than the lane's own `launch: started=`, **and**
`/proc/<pid>/cmdline` to name the `gsp` path the launch record holds.
Any one of those failing makes the value `dead`, never `alive`.

A terminal stream carries `not-applicable` and keeps it across refreshes
— a finished lane has no process to be healthy, and reporting `dead` for
one would read as a new failure.

The lane's process **group** is reported beside the pid, from
`/proc/<pid>/stat`'s `pgrp` field, because the lane leader is its own
group leader by construction (`scripts/launch`) and a group with
no members but the leader is a different picture from one with a model
call under it.

### 5.5 Progress, and an expected wait

Progress is a timestamped event, never a file mtime. An mtime moves when
a reviewer prints a spinner frame; the operator needs to know whether
anything was *achieved*.

| Event | Source | Row meaning |
|---|---|---|
| a model call ended | `retro/ledger.tsv` | recipe, class, exit, seconds |
| a model call ended | `run-<id>.ledger` | the same, keyed to one run |
| an incident was filed | `incidents.log` | kind, subject, result |
| a round file appeared | `pr<N>-round<R>.md` | round `R` was written |
| a loop checkpointed | `specloop-pr<N>.state` | phase, round, sha, iteration |
| a finding changed | `case/pr<N>.json` | status, `last_reviewed_sha` |

A ledger row's columns are 1 the epoch, 4 the recipe, 6 the class, 7 the
exit and 8 the seconds; an incident row's are 1 the time, 3 the kind, 4
the subject and 5 the result. A checkpoint also carries `updated`.

Both tab-separated sources are read by **column position**, and a row
shorter than the full width has its trailing correlation columns treated
as absent rather than mis-indexed — §2.2 measured 1,619 six-column rows
against 921 twelve-column ones. The PR is column 11 of a ledger row and
column 10 of an incident row; the `kind` vocabulary is open, because 18
distinct kinds are on disk where `incident()`'s own comment
(`bin/gsp`) lists 8.

**An expected wait is not a stall.** A stream is `waiting` — its own
value, beside health, not instead of it — when one of these holds:

- its log's last `wait_for_provider` line (§3.3) is `is over its limit.
  Waiting up to <N>m` or `still limited; <N>m of budget left`, and no
  later progress event followed it. The budget `<N>` is read from the
  line itself, so the wait's own deadline is the comparison, not a
  guess;
- a `$GSP_CACHE/quota/<key>.json` snapshot or
  `$GSP_CACHE/providers.json` cooldown names the provider of its newest
  ledger row as limited or cooling.

The wait reason is always shown with the wait, because "waiting" with no
reason is the ambiguity this document exists to remove.

### 5.6 The stall threshold, and the suspend problem

The threshold is `timeout_for(<recipe>)` — ENS-GSP-HARD-001 FR-005's
per-role budget at `bin/gsp`, which is 1200 s for `spec-author`,
1500 s for the six review, verify, draft and amendment roles and for
`skeptic`, 2400 s for `pr-fix` and `spec-write`, 5400 s for `impl`, and
600 s otherwise. The recipe is the one named by the stream's newest
ledger row; where there is none, the catch-all 600 s applies. No second
table of seconds is written here (OD-GSP-COCKPIT-001-012), and the
`GSP_TIMEOUT_<ROLE>` override `timeout_for` already honours is honoured
by reading the function's own inputs rather than re-deriving them.

`stall-suspected` requires all of: a last progress event older than that
threshold; health `alive`; and no `waiting` value from §5.5. Each of the
three is shown with its evidence and its age.

**A machine suspend cannot be told from a stall by any stateless local
read, on the owner's own platform.** Measured 2026-12-02 under WSL2,
`CLOCK_BOOTTIME` and `CLOCK_MONOTONIC` are equal and
`/proc/stat`'s `btime` plus `/proc/uptime` equals wall time to 0.1 s, so
neither counter records a suspended interval. The honest answer is
therefore not to suppress the value but to qualify it: every
`stall-suspected` carries a `clock_continuity` field of `observed` or
`unknown`. The TUI holds the previous refresh's (wall, monotonic) pair
in UI state, so a wall-clock jump exceeding the monotonic delta is
`observed` and its seconds are reported and subtracted from the age; a
one-shot CLI invocation has no previous pair and reports `unknown`. A
`stall-suspected` with `clock_continuity: unknown` renders differently
from a confirmed one. That is OD-GSP-COCKPIT-001-010.

### 5.7 Evidence grades, and staleness

Every value in the snapshot carries a grade — `reported` where a file
states it, `inferred` where this document derives it from a file, and
`unknown` where nothing on disk holds it. §3.3's table is the per-source
assignment; no value is emitted without one.

Staleness is scoped to what cannot be read. When the lanes root itself
cannot be listed, the **whole snapshot** is stale (FR-015): every
stream keeps its last-known values when the current TUI session
supplied them, otherwise emits `unknown`; no lifecycle or health value
moves, every action is disabled, and no new failure is inferred. When
one stream's own source cannot be read, only **that stream** is stale
(FR-044): it keeps its own last-known values or emits `unknown` by the
same rule, carries one stale reason naming the source, and has its own
actions disabled — every other stream stays live and keeps its
actions. A fresh CLI invocation has no prior session to carry
last-known values from, so it emits `unknown` rather than a fabricated
carry-over. An unreadable lanes root is "cannot read", which is a
different empty state from "no lanes" and from "loading" (FR-030).

### 5.8 Redaction

A log preview is never raw. Before any line of a lane log or an attempt
log reaches a snapshot, a preview or the JSON:

- terminal escape sequences are removed — CSI, OSC, DCS, single-shift
  and the bare control characters other than tab and newline;
- a value matching a secret shape is replaced by a fixed mask that
  states what was masked and never how long it was: the assignment forms
  of the repository's own `DASHSCOPE_API_KEY` and `OPENAI_API_KEY`
  (§3.3), a GitHub token prefix (`ghp_`, `gho_`, `ghs_`, `ghu_`,
  `github_pat_`), an `sk-`-prefixed vendor key, an `Authorization:`
  header value, and any `*_API_KEY`, `*_TOKEN` or `*_SECRET` assignment.

The pattern set is this document's own because the repository has none
to reuse (§3.3). It is `libexec/gsp-cockpit`'s single copy and the
suite's fixtures drive it directly, so the list lives in one place
(OD-GSP-COCKPIT-001-011).

### 5.9 The snapshot, and what the refresh path may not do

One JSON document per refresh: a schema version, the refresh's own
timestamp, the clock-continuity pair, a stale flag with its reason set
only when the lanes root itself cannot be read, and a tree of projects
→ runs → streams → attempts, each node carrying its values with their
grades, its evidence with ages and exact timestamps, its own stale
flag and reason where its own source could not be read, and its
redacted preview.

The refresh path makes no model call, no `gh` call, no subprocess that
touches the network, and no write of any kind. It reads local files,
`/proc`, and the clock. `gsp status`, `gsp case build` and
`libexec/gsp-quota`'s live endpoints are all therefore excluded from it,
whatever they would add (OD-GSP-COCKPIT-001-005).

## 6. The two faces

### 6.1 The JSON CLI

`gsp cockpit snapshot [--json]` prints §5.9's document; without `--json`
it prints the same data as aligned text. `gsp cockpit inspect <id>`
prints one node's overview; `gsp cockpit events <id>` prints its
progress events, newest last. An `<id>` is a stable address of the form
`<project>/<run>/<stream>[/<attempt>]`, and the TUI shows the id of the
selected row so the two faces can be compared by hand.

Both faces read one snapshot builder, so "the CLI JSON agrees with the
TUI's evidence for the same snapshot" is a property the suite asserts
over a fixture rather than a claim (OD-GSP-COCKPIT-001-003, FR-020).

### 6.2 Rendering is a pure function

`render(snapshot, ui_state, width, height) -> list[str]` — a grid of
text rows, no terminal, no `curses` call, no clock read, no file read.
`curses` is confined to a thin driver that reads keys, calls `render`
and paints the rows it returns. Every layout, breakpoint, truncation,
colour decision and empty state is therefore testable headlessly
(OD-GSP-COCKPIT-001-002), and the suite drives all of them that way.

### 6.3 Layout

A quiet two-pane workspace. The left tree takes 32–38% of the width and
holds project → run → stream → attempt, with attempts hidden until
expanded. The right pane previews the selected node under four tabs:
Overview, Events, Log, Plan.

The header carries the project and run, the count of stale streams (all
of them, when the lanes root itself cannot be read), and the attention
count. The footer carries the keys that apply right now. A
tree row carries, in order: a symbol, the name, a compact state, and the
age of the last progress event.

Selection and expansion survive a refresh. Nothing reorders while live.
Finished groups are collapsed by default. The attention filter keeps a
matching node's ancestors visible so the match is reachable. A long name
truncates in the tree and appears whole in the preview.

Overview shows the objective, the current step, the health and progress
evidence with ages and exact timestamps, the blocker or wait reason, the
recent events, and the last command's outcome. Missing context reads
`No context reported` — never a guess, and no model is called to fill
it.

### 6.4 Responsive breakpoints

| Terminal | Layout |
|---|---|
| ≥120 columns and ≥28 rows | the split pane |
| 80–119 columns | a narrow split, or a list/detail toggle |
| 40–79 columns | a compact list, detail on Enter |
| <40 columns or <12 rows | a resize hint and a one-line summary |

The last row never crashes and never loses the selection. A resize from
160 to 80 to 45 columns keeps the selected node selected (FR-027).

### 6.5 Colour, and the words beside it

Muted gray for structure, cyan for focus, green for healthy, amber for
waiting or a suspected stall, red for failure. One-cell borders. A
symbol or a word always accompanies colour, so no state is carried by
hue alone. `NO_COLOR` and a terminal that cannot render the glyphs each
select an ASCII fallback, and the monochrome rendering states every
state in words. Agent Deck's glyph conventions are taken as conventions:
running `●`, waiting `◐`, idle `○`, error `✕`, stopped `■`, and the
chevrons `▾` and `▸`.

### 6.6 Keys

Up/down or `j`/`k` move. Left/right or `h`/`l` collapse and expand. Tab
changes focus. Enter opens detail and never attaches. `1`–`4` pick a
tab. `/` searches. `!` toggles the attention filter. `p` pings. `w`
wakes, with a confirmation. Esc goes back or cancels. `?` shows help.
`q` quits and leaves every lane running.

While a text field is editing, it owns every key, so a `w` typed into a
search box never wakes anything. Every command shows its target before
it runs and its outcome after.

## 7. Ping, wake and the audit log

### 7.1 Ping

A local, read-only liveness probe over one stream: the pid and whether
it is live under §5.4's three-way corroboration, the process group and
its members, and the age of each of §5.5's progress sources. It calls no
model, makes no network call, starts nothing and writes nothing but its
audit row. It is available for every stream, including a terminal one,
where its answer is the terminal state and `not-applicable`.

### 7.2 Wake

Wake re-launches one stream. It is offered only when **all four** hold,
and the first that fails is the reason shown in its place:

1. the stream's lifecycle is `finished`, `failed`, `needs-owner` or
   `orphaned` — never `running`, never `starting`;
2. its command is one `gsp` resumes safely: `loop`, `specloop`, or
   `build continue`, and no other. `gsp help` states the resumption of
   each in its own words — "resume a code PR", "resume a spec PR from
   its checkpoint", and "Resume an existing spec-named feature worktree.
   Preserves uncommitted implementation progress" — and `specloop`'s is
   mechanised in the `phase`/`round`/`sha`/`iteration` checkpoint
   `bin/gsp` writes and re-reads. `build` without
   `continue` would re-implement, and `define` would open a second PR,
   so neither is on the list (OD-GSP-COCKPIT-001-009);
3. its launch record (§5.2) exists and holds the `gsp` path, the argv
   and the `GSP_*` environment, so the lane can be started the same way
   it was started before;
4. the audit log holds no accepted wake for the same stream at the same
   evidence, which is what suppresses a duplicate request.

It then requires an explicit confirmation **naming the exact target** —
the project, the run, the stream tag and the command, not "the selected
row" — revalidates all four conditions at the moment of execution, and
goes through `scripts/launch`, which refuses a tag that is still running
(`scripts/launch`) so no second worker can exist for one tag.

It reports **accepted** — the launcher exited 0 and printed its paths —
separately from **observed running**, which is a later refresh finding a
live pid. A target that ended between the confirmation and the execution
fails revalidation and the request is dropped; it is never sent to a
replacement lane that happens to hold the same tag.

Wake never merges, never raises a round cap, and never passes an
override variable. `GSP_SPEC_FREEZE_OVERRIDE`,
`GSP_SPEC_AGREED_OVERRIDE` and `GSP_FORCE` are stripped from the
environment it hands the launcher, whatever the cockpit inherited.

### 7.3 The audit log

`$GSP_CACHE/cockpit-audit.log`, append-only, one tab-separated row per
ping and per wake: the ISO timestamp, the actor (the OS user and the
cockpit's pid), the action, the full target id, the stream's lifecycle
and health at the moment of the request, the outcome, and the reason
where the outcome is a refusal. A write that cannot land refuses the
action rather than performing it unlogged — an unlogged wake is the one
failure this file exists to prevent. `gsp clean` sweeps neither it nor
the launch records, per §0.4 item 3 (`OD-GSP-COCKPIT-001-015`);
ENS-GSP-PROV-001 is not amended.

## 8. Alternatives considered

One row per option: the option, why it was rejected, and who rejected
it. Laid out as blocks rather than a table because H-01 bounds every
line at 80 columns and a three-column table of reasons cannot hold one.

**Extend Agent Deck.**
*Rejected by owner* — every session it shows is a tmux session it
starts, stops and restarts itself, so it would own the lifecycle and
become a second scheduler and a second source of truth. A gsp lane is a
plain background process, and that project imports only existing tmux
sessions, so a lane cannot appear in it at all.

**Reuse Agent Deck's components.**
*Rejected by owner* — all of its code sits under `internal/`, which Go
makes unimportable, and its tree and preview are methods on one model
bound to its own session type. Taking them means forking a fast-moving
UI package in a language this machine has no toolchain for (§3.2).

**Extend ENS-GSP-OWNER-001's digest.**
*Rejected by owner* — it is `Deprecated`, binds nothing and MUST NOT be
implemented, and its unit of classification is an open pull request
rather than a lane, so a lane that opened no PR has no row in it (§2.5).

**Extend `gsp metrics`.**
*Rejected by owner (delegated; accepted on merge of PR #241)* —
OD-GSP-COCKPIT-001-014. Its §0.2 owns
a weekly window with checked-in thresholds and a diff; it reads no path
under the lanes root, so it cannot know a lane exists. Last week's rate
cannot answer a question about the last ninety seconds (§2.5).

**A read-only cockpit with no `wake`.**
*Rejected by owner* — the owner asked for wake in terms, naming its
gate, its confirmation and its audit log. The alternative is strictly
smaller and genuinely coherent, so it was §0.4 item 1; the owner's
delegated answer (`OD-GSP-COCKPIT-001-015`) keeps `wake`, and a later
record may still reverse it.

**Overload `gsp status`.**
*Rejected by owner* — the owner's own words are that `gsp status` keeps
its meaning. It also makes one `gh pr list` call, which §5.9 forbids in
a refresh path, and the operator skill and three suites depend on its
current output.

**A browser UI.**
*Rejected by owner* — out of scope by the owner's own list (§4). It
would also need a server, a port and a build step, and H-01 states there
is no Node project in this repository.

**A heartbeat written by every lane.**
*Rejected by owner (delegated; accepted on merge of PR #241)* —
OD-GSP-COCKPIT-001-010. It would
change what every recipe run writes, to supply a fact process liveness
already supplies, and changing how lanes run is out of scope (§4). Its
cost is paid on every run; its benefit is paid only when a lane is being
watched.

**Parse the launcher's `printf %q` args line instead of adding a
record.**
*Rejected by owner (delegated; accepted on merge of PR #241)* —
OD-GSP-COCKPIT-001-008. The line
already exists, so it looks free. But it is shell quoting that only a
shell can safely unquote, and it carries no environment — which is the
half that is actually missing, and the half §2.4 needs for identity, not
only for wake.

**A cockpit-owned SQLite or JSON cache.**
*Rejected by owner (delegated; accepted on merge of PR #241)* —
OD-GSP-COCKPIT-001-014. Every
question here is answerable from the files on each refresh, and a cache
is a third source of truth that has to be kept honest against the two
that already exist.

## 9. Risks and failure modes

One row per risk: what breaks, who or what notices, and the mitigation
or the decision that accepts it. Blocks, for H-01, as in §8.

**A pid is reused and a stranger's process reads as a live lane.**
*Noticed by:* nobody, without the guard below. *Mitigation:* §5.4
requires all three of a live pid, a `/proc` start time at or after the
lane's own `launch: started=`, and a `cmdline` naming the recorded
`gsp`. §2.2 measured a lane directory 19,064 minutes old, so this is a
real window, not a theoretical one.

**A machine suspend reads as a stall.**
*Noticed by:* the operator, as a false alarm. *Mitigation:* not
suppressible by any stateless local read on WSL2, which §5.6 measures
rather than assumes. Every `stall-suspected` therefore carries
`clock_continuity`, and the TUI reports an observed wall-clock jump and
subtracts it from the age.

**A lane with no launch record cannot be placed in a project.**
*Noticed by:* the operator, as an `unattributed` row. *Accepted:* the
record is written from the first PR onward, so the gap closes going
forward, and an older lane is shown honestly rather than guessed at
(§5.1).

**`wake` starts a second worker for one tag.**
*Noticed by:* the operator, as a duplicate round on a PR.
*Mitigation:* `scripts/launch` already refuses a tag whose pid is
live; wake revalidates all four conditions at execution, and the audit
log suppresses a repeat request for the same stream at the same
evidence.

**`wake` resumes a command that is not resumable.**
*Noticed by:* the operator, as lost or duplicated work. *Mitigation:*
the allow-list is exactly `loop`, `specloop` and `build continue`, each
taken from `gsp help`'s own resumption wording (§7.2); `build` without
`continue` and `define` are refused by name.

**A secret reaches a log preview.**
*Noticed by:* nobody. *Mitigation:* §5.8's pattern set, held in one
place in `libexec/gsp-cockpit` and driven directly by fixtures, applied
before any line reaches a snapshot.

**A terminal escape in a preview corrupts the screen.**
*Noticed by:* the operator, immediately. *Mitigation:* §5.8 strips CSI,
OSC, DCS, single-shift and bare control bytes before any line reaches
the snapshot. The live lane sampled in §3.3 had exactly such a tail.

**An unreadable source marks every stream failed.**
*Noticed by:* the operator, as a false mass failure. *Mitigation:*
§5.7 — a stale lanes root stales the whole snapshot; a stale stream's
own source stales only that stream and names it, and every other
stream stays live. Either way last-known values are kept when the
current TUI session supplied them (otherwise `unknown`), no lifecycle
or health value moves, and only the affected actions are disabled.

**A twelve-column reader mis-indexes a six-column row.**
*Noticed by:* nobody; the row would simply be read wrong.
*Mitigation:* §5.5 reads by column position and treats absent trailing
columns as absent. §2.2 counted 1,619 six-column rows against 921
twelve-column ones, so this is the majority shape.

**An archived run ledger makes a live lane look idle.**
*Noticed by:* the operator, as a false stall. *Mitigation:* §5.5 reads
`$GSP_CACHE/retro/ledger.tsv`, which ENS-GSP-TELE-001 FR-019 does not
archive, as the primary source; the per-run ledger is secondary.

**575 lane directories make a refresh slow.**
*Noticed by:* the operator, as lag. *Mitigation:* a refresh stats each
run directory and reads bounded tails only; FR-020's fixture asserts a
50-stream tree renders, which is the scale the owner named.

**The launch record write fails and `launch` stops.**
*Noticed by:* the operator, as a lane that never started.
*Mitigation:* §5.2 makes the write best-effort — it prints nothing and
starts the lane anyway, which is the degradation `circuit` and
`gsp_case` already use for a missing module.

**Implementation PR 1 opens before this specification PR lands.**
*Noticed by:* `tests/freeze`'s Guard 1 and Guard 2, or a spec reviewer.
*Mitigation:* FR-040 sequences `scripts/launch`'s change after this
specification PR, which already carries ENS-GSP-SKILL-001 FR-014's
amendment (§0.3, `OD-GSP-COCKPIT-001-015` item 4).

**`gsp help` gains `cockpit` but the skill text does not.**
*Noticed by:* `tests/skill`'s drift guard check 1, red. *Mitigation:*
FR-038 lands the help rows and the skill text in the same PR.

**The audit log cannot be written.**
*Noticed by:* the operator, as a refused action. *Mitigation:* §7.3
refuses the action rather than performing it unlogged, which is the one
failure that file exists to prevent.

## 10. Functional requirements

Every requirement, one line each, then the clause for each.

| | |
|---|---|
| **FR-001** | `libexec/gsp-cockpit` holds it all; `gsp cockpit` exposes it. |
| **FR-002** | The root is `LAUNCH_DIR`; a stream holds launch's files. |
| **FR-003** | `launch` writes `launch.json`, best-effort, before the lane. |
| **FR-004** | The record captures `GSP_*` only and changes nothing else. |
| **FR-005** | A project is the record's (`GSP_REPO`, `GSP_CACHE`) pair. |
| **FR-006** | A run is the PR or spec id from `args=`, else `unlinked`. |
| **FR-007** | An attempt is a ledger row or `attempt-*.log` for the run id. |
| **FR-008** | Lifecycle is §5.3's six values; `exit=7` is `needs-owner`. |
| **FR-009** | `alive` needs pid, `/proc` start time and `cmdline` to agree. |
| **FR-010** | Progress is an event from §5.5's six sources, never an mtime. |
| **FR-011** | An expected wait is `waiting` with its reason, not a stall. |
| **FR-012** | The stall threshold is `timeout_for`, and no second table. |
| **FR-013** | `stall-suspected` carries a `clock_continuity` basis. |
| **FR-014** | Every value carries a grade; title and state are `unknown`. |
| **FR-015** | An unreadable lanes root stales the whole snapshot. |
| **FR-016** | Escapes are stripped and secret shapes masked before output. |
| **FR-017** | `snapshot`, `inspect` and `events`, on one stable address. |
| **FR-018** | The refresh path makes no model, `gh`, network or write call. |
| **FR-019** | One snapshot builder serves both faces, provably. |
| **FR-020** | `tests/cockpit` is offline, fixture-driven and 80 columns. |
| **FR-021** | `render` is pure; `curses` lives only in the driver. |
| **FR-022** | The split layout: a 32-38% tree and a four-tab preview. |
| **FR-023** | The header, the footer and the four-field row shape. |
| **FR-024** | Selection and expansion survive a refresh; nothing reorders. |
| **FR-025** | Overview's fields, and `No context reported` for an absence. |
| **FR-026** | Colour plus a symbol or word; `NO_COLOR` and ASCII honoured. |
| **FR-027** | The four breakpoints; the smallest hints instead of crashing. |
| **FR-028** | The key map; a text field owns the keys; `q` leaves lanes up. |
| **FR-029** | "no lanes", "cannot read" and "loading" are distinct. |
| **FR-030** | `ping` is local and read-only but for its audit row. |
| **FR-031** | `wake` needs all four of §7.2's conditions, or names the one. |
| **FR-032** | `wake` confirms by exact target and revalidates at execution. |
| **FR-033** | `accepted` is reported apart from `observed running`. |
| **FR-034** | `wake` never merges, raises a cap or passes an override. |
| **FR-035** | Every action appends one audit row, or the action is refused. |
| **FR-036** | A duplicate wake for one stream at one evidence is suppressed. |
| **FR-037** | The TUI's `p` and `w` add no path of their own. |
| **FR-038** | The skill and README text follow the help rows; credit given. |
| **FR-039** | `install-manifest.txt` gains `libexec/gsp-cockpit`. |
| **FR-040** | Implementation PR 1 opens after this PR amends FR-014. |
| **FR-041** | OD-GSP-COCKPIT-001-015 records the five answers. |
| **FR-042** | Every PR targets `feat/gsp-cockpit`, never `main`. |
| **FR-043** | `<tag>.old.<digits>` is an attempt of `<tag>`, not a stream. |
| **FR-044** | One source's failure stales only its own stream. |

### 10.1 The read model, the launch record and the JSON CLI

**FR-001.** `libexec/gsp-cockpit` MUST hold the read model, the
renderer and both actions, in Python 3 standard library only, and
`bin/gsp` MUST expose it as `gsp cockpit` with the subcommands
`snapshot`, `inspect`, `events`, `ping`, `wake` and `record-launch`,
plus the bare arm that starts the TUI.
*Acceptance:* `tests/cockpit` asserts the module compiles under
`py_compile`, imports no third-party name, and that `gsp help` prints
`cockpit`.

**FR-002.** The lanes root MUST be read from `LAUNCH_DIR`, defaulting to
`~/.cache/gsp-lanes`; a directory there MUST be read as a stream only
if it holds `log`, `status`, `pid` or `launch.json`; a directory
holding none of them MUST NOT be read, shown or counted as a stale
reason; and this unit MUST introduce no new `GSP_*` environment name.
*Acceptance:* a fixture root under `LAUNCH_DIR` is read; a data-only
directory is neither listed nor a stale reason; the diff adds no
`GSP_*` name absent from the base.

**FR-003.** `scripts/launch` MUST write
`<lanes-root>/<tag>/launch.json` mode 600, holding `tag`, `gsp`,
`argv`, `cwd`, `started` and a `GSP_*`-only `env` map, through
`gsp-cockpit record-launch`, before starting the lane; a failed write
MUST print nothing and start the lane anyway.
*Acceptance:* the record's fields are asserted; a shim that fails the
write still produces a lane with `exit=`/`DONE`.

**FR-004.** The launch record MUST NOT capture a name outside `GSP_*`,
`LAUNCH_DIR` and `LAUNCH_GSP`, and MUST NOT change the three
`launch:` log header lines, the `status` format, the refusal of a
running tag, the printed paths or any exit code.
*Acceptance:* a fixture environment carrying `DASHSCOPE_API_KEY` yields
a record without it; `launch`'s output is byte-compared to the base.

**FR-005.** A project MUST be the (`GSP_REPO`, `GSP_CACHE`) pair from a
stream's launch record, a stream lacking either MUST belong to the
reserved project `unattributed`, and a stream's evidence MUST be read
from that record's cache and never from the cockpit's own environment.
*Acceptance:* two fixture caches yield two projects; a recordless lane
lands in `unattributed` and reads no cache.

**FR-006.** A run MUST be the PR number or spec id taken from the
stream's `launch: args=` line per §5.1, or the reserved run `unlinked`;
a stream MUST be one lane tag; and no stream MUST be attributed to a run
on a similarity guess.
*Acceptance:* `loop 235`, `build <path>` and a bare `gates` fixture
resolve to a PR run, a spec run and `unlinked`.

**FR-007.** An attempt MUST be a `retro/ledger.tsv` row or an
`attempt-<run-id>-<k>.log` file carrying the stream's run id, resolved
from the `pid` file while it exists and from the run's PR column
otherwise, with the run id `unknown` in the second case.
*Acceptance:* a live fixture resolves the run id; a finished one reports
`unknown` and still lists its attempts.

**FR-008.** Lifecycle MUST be exactly §5.3's six values from the
`status` and `pid` files, `exit=7` MUST yield `needs-owner`, a missing
`DONE` beside a dead pid MUST yield `orphaned` and never `failed`, and
the parser MUST accept both `exit=143` and `exit=143 SIGTERM`.
*Acceptance:* one fixture per value, including both `exit=143` forms and
the orphan.

**FR-009.** Health MUST be one of `alive`, `dead`, `not-applicable`,
`unknown`; `alive` MUST require the pid live **and** `/proc` start time
at or after the lane's `launch: started=` **and** `cmdline` naming the
record's `gsp`; a terminal stream MUST carry `not-applicable`.
*Acceptance:* a reused-pid fixture reads `dead`; a terminal fixture
keeps `not-applicable` across two refreshes.

**FR-010.** Progress MUST come from §5.5's six sources, read by column
position with absent trailing columns treated as absent, and MUST NOT be
derived from a log mtime.
*Acceptance:* six- and twelve-column rows both parse; a fixture whose
log mtime moves with no new event reports no new progress.

**FR-011.** A stream MUST carry `waiting` with its reason only when
§5.5's quota-wait log lines, a limited `quota/<key>.json`, or a
`providers.json` cooldown holds; a `waiting` stream MUST NOT be
`stall-suspected`.
*Acceptance:* a `GSP_ON_LIMIT=wait` fixture log reads `waiting` with the
budget from its own line, and never `stall-suspected`.

**FR-012.** The stall threshold MUST be `timeout_for(<recipe>)` for the
newest ledger row's recipe, 600 s where there is none, and this unit
MUST define no second table of seconds.
*Acceptance:* `tests/cockpit` asserts the thresholds agree with
`bin/gsp`'s `timeout_for` for every recipe it names.

**FR-013.** `stall-suspected` MUST require stale progress past that
threshold, health `alive` and no `waiting`, and MUST carry a
`clock_continuity` of `observed` or `unknown` with an observed jump's
seconds reported and subtracted.
*Acceptance:* a live-process stale fixture reads `stall-suspected`; the
one-shot CLI reports `unknown` continuity.

**FR-014.** Every value in the snapshot MUST carry a grade of
`reported`, `inferred` or `unknown`, and the PR title and state MUST be
`unknown` rather than synthesised.
*Acceptance:* no snapshot value lacks a grade; a fixture
`pr<N>.body` yields no title.

**FR-015.** When the lanes root itself cannot be read, the whole
snapshot MUST be marked stale with its reason, keep last-known values
when supplied by the current TUI session and otherwise emit `unknown`
values, move no lifecycle or health value, disable every action, and
infer no new failure for any stream.
*Acceptance:* an unreadable lanes root disables every action and fails
no stream; a fresh CLI invocation with no prior session emits `unknown`
rather than a last-known value.

**FR-016.** Every log line reaching a snapshot, preview or the JSON MUST
have its terminal escape sequences removed and its secret-shaped values
replaced by a fixed mask that states what was masked and not its length,
per §5.8's pattern set held in one place.
*Acceptance:* a fixture log of escapes and each named secret shape
yields neither an escape byte nor a secret.

**FR-017.** `gsp cockpit snapshot [--json]` MUST print §5.9's document,
`inspect <id>` one node's overview and `events <id>` its events newest
last, addressed as `<project>/<run>/<stream>[/<attempt>]`.
*Acceptance:* the three commands over one fixture agree on every shared
value.

**FR-018.** The refresh path MUST make no model call, no `gh` call, no
network call and no write.
*Acceptance:* a refresh under a `gh` shim that fails the suite on
invocation, with the network unavailable, succeeds and leaves the
fixture tree unmodified.

**FR-019.** The snapshot builder MUST be the single source for both
faces, so the CLI JSON and the TUI carry identical evidence for one
snapshot.
*Acceptance:* a fixture's rendered rows and its JSON are asserted to
agree value by value.

**FR-020.** `tests/cockpit` MUST be offline, drive every §11 scenario
from fixtures under `tests/`, and hold every file this unit adds to 80
columns (H-01).
*Acceptance:* the suite runs with no network, no model and no read of
the live cache or the live lanes root.

### 10.2 The terminal UI

**FR-021.** Rendering MUST be
`render(snapshot, ui_state, width, height) -> list[str]`, pure, with no
`curses` call, clock read or file read, and `curses` MUST be confined to
a driver that reads keys and paints those rows.
*Acceptance:* every layout case is asserted headlessly; the renderer
imports no `curses` name.

**FR-022.** The split layout MUST be a left tree of 32–38% holding
project → run → stream → attempt with attempts hidden until expanded,
and a right preview with the tabs Overview, Events, Log and Plan.
*Acceptance:* the tree width and the four tab labels are asserted at 120
columns.

**FR-023.** The header MUST carry the project and run, the live-or-stale
state and the attention count; the footer the keys that apply now; and a
tree row a symbol, the name, a compact state and the age of the last
progress event.
*Acceptance:* a fixture's header, footer and row shape are asserted.

**FR-024.** Selection and expansion MUST survive a refresh, no row MUST
reorder while live, finished groups MUST be collapsed by default, and
the attention filter MUST keep a match's ancestors visible.
*Acceptance:* a 50-stream fixture with long names keeps its selection
across a refresh that changes every state.

**FR-025.** Overview MUST show the objective, current step, health and
progress evidence with ages and exact timestamps, the blocker or wait
reason, recent events and the last command's outcome, and MUST print
`No context reported` where context is absent.
*Acceptance:* a fixture with no context prints the exact phrase and
calls no model.

**FR-026.** Colour MUST follow §6.5, every state MUST be carried by a
symbol or a word as well as by hue, and `NO_COLOR` or an unrenderable
glyph MUST select an ASCII fallback that states every state in words.
*Acceptance:* the monochrome ASCII rendering of each state is asserted
distinct.

**FR-027.** The four breakpoints of §6.4 MUST hold, the smallest MUST
print a resize hint and a one-line summary rather than crashing, and a
resize from 160 to 80 to 45 columns MUST keep the selection.
*Acceptance:* the four widths and the resize sequence are asserted.

**FR-028.** The keys of §6.6 MUST hold, a text field MUST own every key
while editing, every command MUST show its target before running and its
outcome after, and `q` MUST quit leaving every lane running.
*Acceptance:* a `w` typed into the search field wakes nothing; `q`
starts and stops no process.

**FR-029.** The empty states MUST distinguish "no lanes" from "cannot
read" from "loading".
*Acceptance:* three fixtures yield three distinct messages.

### 10.3 Ping, wake and the audit log

**FR-030.** `ping` MUST report the pid and its liveness under FR-009,
the process group and its members, and the age of each progress source;
it MUST call no model, make no network call, start nothing and write
nothing but its audit row.
*Acceptance:* a ping over a live fixture starts no process and modifies
no file but the audit log.

**FR-031.** `wake` MUST be offered only when §7.2's four conditions all
hold, and MUST otherwise be shown as unavailable naming the first
condition that failed.
*Acceptance:* one fixture per failing condition prints its own reason;
`build` without `continue` and `define` are refused.

**FR-032.** `wake` MUST require a confirmation naming the project, run,
stream tag and command, MUST revalidate all four conditions at
execution, and MUST go through `scripts/launch`.
*Acceptance:* a target that ends between confirmation and execution is
dropped and no lane is started.

**FR-033.** `wake` MUST report `accepted` separately from
`observed running`, and MUST NOT send a request to a replacement lane
holding the same tag.
*Acceptance:* a fixture whose tag is re-created between the two reports
`accepted` without `observed running`.

**FR-034.** `wake` MUST NOT merge, raise a round cap or pass an
override, and MUST strip `GSP_SPEC_FREEZE_OVERRIDE`,
`GSP_SPEC_AGREED_OVERRIDE` and `GSP_FORCE` from the environment it hands
the launcher.
*Acceptance:* the launcher's captured environment carries none of the
three even when the cockpit inherited all three.

**FR-035.** Every ping and wake MUST append one row to
`$GSP_CACHE/cockpit-audit.log` carrying the timestamp, actor, action,
target id, lifecycle, health, outcome and refusal reason; a write that
cannot land MUST refuse the action.
*Acceptance:* a read-only cache refuses the wake and starts nothing.

**FR-036.** A second wake request for the same stream at the same
evidence MUST be suppressed, on the audit log's own rows.
*Acceptance:* a fixture woken once refuses the duplicate and starts one
lane, not two.

**FR-037.** The TUI's `p` and `w` MUST drive FR-030 to FR-036 and add
no path of their own.
*Acceptance:* the key path and the CLI path produce identical audit
rows for one target.

### 10.4 Documentation, install and governance

**FR-038.** The operator-skill and README text naming `gsp cockpit`
MUST land in or after the PR whose `bin/gsp help` prints the command,
never before it, and MUST credit Agent Deck as the visual reference.
*Acceptance:* `tests/skill`'s drift guard check 1 passes on every PR of
this work; the credit is asserted present.

**FR-039.** `install-manifest.txt` MUST gain `libexec/gsp-cockpit` in
the PR that adds it, installed 755 by the manifest's mechanical mapping.
*Acceptance:* `tests/install`'s manifest floor passes with the new
helper.

**FR-040.** The PR that changes `skills/gsp-operator/scripts/launch`
(implementation PR 1) MUST NOT be opened before this specification PR,
which carries ENS-GSP-SKILL-001 FR-014's amendment for the launch
record (§0.3), and implementation PR 1 MUST touch no path under
`specs/`, so ENS-GSP-FREEZE-001 Guard 1 and Guard 2 both pass it.
*Acceptance:* `tests/freeze` already asserts Guard 1 and Guard 2; this
requirement is a sequencing obligation on the implementing PRs.

**FR-041.** Each of §0.4's five answers MUST be recorded in
`OD-GSP-COCKPIT-001-015` (or one record per answer), and an
implementing PR MUST NOT contradict one.
*Acceptance:* the record exists, is `accepted`, and lists exactly five
answers.

**FR-042.** Every PR of this work MUST target `feat/gsp-cockpit` and
MUST NOT target `main`.
*Acceptance:* the owner's 2026-12-02 instruction; each PR's base is
read from the PR itself.

### 10.5 Superseded run directories

**FR-043.** A directory named `<tag>.old.<digits>` MUST be read as an
earlier attempt of stream `<tag>` and MUST NOT be shown as a stream of
its own.
*Acceptance:* a fixture `ck-b1.old.1796189563` beside `ck-b1` is hidden
under `ck-b1` until expanded, and is absent from the stream list.

### 10.6 Stream-scoped staleness

**FR-044.** When one stream's own source cannot be read, only that
stream MUST be marked stale with one reason naming the source, under
FR-015's last-known/`unknown` rule, with its own actions disabled and
no new failure inferred; every other stream MUST stay live with its
actions.
*Acceptance:* an unreadable single stream's source stales only that
stream, names it in one reason, and leaves every other stream live
with its actions.

## 11. Delivery and acceptance

Three PRs, each green on `bash tests/run` on its own, each onto
`feat/gsp-cockpit`:

| PR | Requirements |
|---|---|
| 1 — the read model, record, JSON CLI | FR-001..FR-020, FR-039, FR-040 |
| 2 — the read-only TUI | FR-021..FR-029 |
| 3 — ping, wake, audit log, the keys | FR-030..FR-038 |

FR-041 and FR-042 bind all three.

The launch record sits in PR 1 rather than PR 3 because §2.4's project
level and every fixture depend on it (OD-GSP-COCKPIT-001-008); PR 3 adds
only the gate that reads it. The manifest row sits in PR 1 because PR 1
is the PR that adds the helper (FR-039).

**The scenarios FR-020 requires fixtures to cover.** A healthy parallel
run with one expected wait. A suspected stall with a live process. A
finished resumable lane woken once, its duplicate suppressed. The lanes
root unreadable: every stream stale, all actions off, no mass failure.
One stream's own source unreadable: only that stream stale. Missing
context. A target ending while an action is pending, never sent to a
replacement.
A terminal state persisting with health `not-applicable`. Fifty streams
with long names and a stable selection. Redaction. The three empty
states. A resize from 160 to 80 to 45 columns with the selection kept.
Monochrome and ASCII.
