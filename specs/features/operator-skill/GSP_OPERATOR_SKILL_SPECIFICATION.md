# GSP Operator Skill — One Carried Procedure for Claude Code Sessions

**Specification ID:** ENS-GSP-SKILL-001
**Status:** `Proposed` — ENS-GSP-SKILL-001-ADOPT and all six of
OD-GSP-SKILL-001-001 to -006 are `accepted` in `decisions/`; §0.4
records the two the owner settled last. Nothing in this document is
open. Building the implementing PR may begin.
**Version:** 1.0.1
**Date:** 2026-10-22
**Owners:** the repository owner (adoption, and the six decisions, all
accepted 2026-10-22); no other approver.
**Related specifications:** ENS-GSP-INSTALL-001 (FR-001 the manifest and
its destination mapping, FR-005 the drift surface, FR-007 the banner,
FR-008 INSTALL.md agreement — this unit amends FR-001 and FR-008, §4.6),
ENS-GSP-QUOTA-001 (FR-001 the four verdicts, OD-GSP-QUOTA-001-001 the
soft/hard rule the skill restates as procedure), ENS-GSP-CONT-001 (the
per-PR round cap and FR-015's override flags), ENS-GSP-GATES-001
(§4.6, the env-documentation rule this follows), ENS-GSP-CORPUS-001
(this corpus's layout), and the constitution's H-01, H-02, H-04 and
H-05.

## 0. Scope notes and open questions

### 0.1 This unit writes an operating procedure, not a feature

Nothing here changes what `gsp` does. No line of `bin/gsp`, no helper
under `libexec/`, no recipe and no model call is touched (§5). What it
adds is a Claude Code skill — a directory of text and three bash
scripts — that an agent session loads instead of re-deriving the
procedure from a 1,734-line README, 362 lines of `gsp help` and the
leftover lane scripts of the last run. A reviewer who finds this unit
changing orchestrator behaviour has found a defect in the implementing
change, not a design choice.

The skill is therefore judged on two things and no others: that every
pointer in it resolves against the code at the commit under review
(§4.11, the drift guard), and that it carries the procedure rather than
a copy of the documents it points at (§4.2, OD-GSP-SKILL-001-002).

### 0.2 Why the skill lives here and not in Claude Code's memory

Claude Code's auto-memory is the thing already tried, and §2 measures
why it did not hold. It is keyed to one project directory, so the
memory written while operating `gsp` from the storefront checkout is
invisible to a session started in the goose-config checkout — which is
the checkout this corpus's own PRs are worked from. It stores facts, not
runnable steps. And it goes stale silently, because nothing compares it
to the code. A skill in this repository inverts all three: it is
user-level and so directory-independent (OD-GSP-SKILL-001-006,
`accepted`), it carries scripts that run, and it is gated by a test in
the same repository as the code it describes (§4.11).

### 0.3 The skill is not the writers' instructions

`gsp`'s writer and reviewer roles are driven by recipes under
`recipes/`, which the model sees as a recipe and never as a Claude skill.
Every rule that binds a writer stays in its recipe. This skill binds the
*operator* — the Claude Code session that chooses an entry point,
sources an env profile, launches a lane and reads the result back. The
two never share text: a rule that belongs to both is written in the
recipe and *pointed at* from the skill (§4.2).

### 0.4 The two delegated calls, accepted at their drafted defaults

**Accepted on 2026-10-22.** The two questions this section held open
are the owner's and are now `accepted` in `decisions/`, each at the
default this section already recorded — neither default changed, so no
requirement in §4 moves. What was accepted:

- **OD-GSP-SKILL-001-005 — the skill's name.** `gsp-operator`. Every
  path in §4 reads `skills/gsp-operator/`, and §4.1, §4.6 and §4.8 name
  it directly rather than through a placeholder.
- **OD-GSP-SKILL-001-006 — user-level or per-repo install.**
  User-level, `~/.claude/skills/gsp-operator/`. The rejected
  alternative is a per-repo `.claude/skills/` in each target checkout,
  which would reintroduce exactly the directory-scoping §0.2 exists to
  remove, and would need one copy per checkout.

Nothing in this document is open. All six delegated calls — the home
repository, the pointers-not-copies rule, the merge policy, the
agents-may-iterate grant, the name and the install level — are
`accepted` (§2.6).

### 0.5 What the implementing PR may not quietly widen

The skill is the deliverable; the scripts are three, named in §4.10, and
no fourth is added. `merge-gate` never merges — it is a gate and a
printed command line, and §4.10 FR-013 states that as a prohibition,
not a preference, because the one thing an operator skill must never
grow is a way to merge on its own authority (H-05,
OD-GSP-SKILL-001-003).

## 1. Purpose

Owner request, 2026-10-22: "create a skill for GSP usage, so that agents
fully understand the GSP workflows without having to go through all the
GSP setup every time I initiate a task."

Every new Claude Code session that operates `gsp` pays the same startup
cost. It must learn which of the entry points fits the situation, which
of two target repositories it is pointed at and which env file selects
it, which provider pins the owner last asked for, how to launch a lane
that outlives the tool call, and which of a dozen one-line mistakes the
last session already made. None of that is in the code, and none of it
survives the session: it was in the lane scripts and the stacked env
file of the run that happened to be last (§2).

The result is measurable and was measured. The 2026-10-18..21 run left
its operating procedure as 33 shell scripts in a working directory, and
a single env file whose answer to "which reviewer" is the eleventh of
eleven stacked overrides. One recurring mistake — polling a running
`gsp` instead of waiting on it — cost 1,398 turns and 371M context
tokens in the fortnight to 2026-10-18 before the retro named it.

This unit makes the procedure a tracked, installed, gated artefact: one
directory in this repository, installed to the user's skill directory by
the same command that installs `bin/gsp`, and failed by this
repository's own gate the moment it names something the code no longer
has.

## 2. Evidence

Measured 2026-10-22 on this host, against this worktree's `HEAD`
(`e1fc895`) and the live state the problem statement cites. Figures the
problem statement stated and this section corrects are marked.

**The startup cost is real, and larger than stated.**

- **`GSP_*` knobs.** Stated: 116. Measured: 83 names appear in
  `gsp help`, 127 are read by `bin/gsp` itself, and 138 appear across
  tracked files (`bin/`, `libexec/`, `recipes/`, `config.yaml`,
  `sync-goose-config`).
- **README.** Stated: 1,647 lines. Measured: 1,734 (`README.md`).
- **Subcommands.** Stated: ~20. Measured: 44 distinct command names in
  `gsp help`'s command rows, and 45 counting `help`, which dispatches
  but prints no row of its own (§4).
- **`gsp help` itself.** Not stated. Measured: 362 lines, of which the
  env block below `bin/gsp:6775`'s `Env:` line is the bulk.
- **Target repositories.** Stated: 2. Confirmed: the default, and
  `agabuza/goose-config` selected by `~/work/gsp-goose-config.env`.

Each correction makes the case stronger, not weaker, and each is the
measurement the skill's §4.9 first step exists to keep honest.

**The procedure really was the leftover scripts.**
`~/work/night-2026-10-18/` holds 393 files, of which 33 are `*.sh`;
the lane scripts the problem statement names are all present
(`wbuild.sh`, `wbuild2.sh`, `sfix.sh`, `wfix.sh`, `wfixonly.sh`,
`specchain.sh`, `rv-batch.sh`, `rv109.sh`, `rv116.sh`, `rv118.sh`,
`rv120.sh`, `rvg.sh`, plus `wimpl.sh`, `wspec.sh`, `wdef.sh`), fifteen
of them lane drivers. `~/work/night-2026-10-18/gc.env` sources
`~/work/gsp-goose-config.env` and then stacks dated overrides labelled
`D8`, `D10`, `D13`, `D14`, `D21`, `D32`, `D45` and `D46`: `D13` moves
the reviewer from Codex Sol to Terra, `D21` moves it to Sonnet, and
`D32` makes it alternate between Terra and Sonnet through an inline
shell function with its own turn-counter file. The file's current
reviewer is not readable without executing it.

**The recurring mistakes are each attributable.**

- **`+x` dropped under `core.fileMode=false`.** `git config
  core.fileMode` reads `false` both in this worktree and in
  `~/work/goose-config`. The stale memory file (below) already records
  `chmod +x bin/gsp libexec/gsp-spec-index tests/run` as the workaround
  — a workaround that only holds if the gate is verified from a fresh
  checkout of the commit.
- **`gsp state write` with the wrong `gsp` or env.** `gc.env`'s `D8`
  had to redefine `gsp()` as a shell function over `$GC/bin/gsp`
  precisely because the installed copy was not the one under test.
- **`bin/gsp` invoked by a relative path.** PR #109, merged, is titled
  "pass recipes by absolute path so a reviewed PR cannot supply its
  reviewer's recipe".
- **A READY PR tested without merging current main.** PR #109's body
  records its head `81873fb` as `54c29b4` plus a merge of `origin/main`
  `c3a957b` (#112), with a conflict in `tests/calibration` and
  `tests/hardening`'s shim changed to match #112 — the combination,
  not any one PR, is what broke.
- **Polling a running `gsp`.** `~/work/night-2026-10-18/
  MORNING-REPORT.md` row C7: "1,398 poll turns / 371M ctx in 2 wk",
  adopted there as an operator rule.
- **Two concurrent `gsp impl` on one `GSP_MAIN`.** Every lane calls
  `git -C "$MAIN" worktree add` (`bin/gsp:4903`, `:5187`, `:5385`,
  `:5699`, `:5933`), which writes `$MAIN/.git/config`; every lock `gsp`
  holds is per-PR (`bin/gsp:487`, `:4377`, `:6404`), never per
  `GSP_MAIN`.

**Auto-memory is scoped, factual and stale — all three, verifiably.**
There are 291 project directories under `~/.claude/projects/`. The `gsp`
operating notes live in two of them, keyed to storefront checkouts
(`-mnt-c-Users-gabuz-projects-ensans-storefront-gsp` and
`...-storefront-fable`); no `memory/` directory exists for
`-home-agabuza-work-goose-config`, so a session started in the
goose-config checkout sees none of it. The content is prose facts, not
runnable steps. And it is stale in exactly the three ways stated:
`.../-storefront-fable/memory/gsp-review-command.md` says "`gsp review`
cannot review the goose-config repo even with `GSP_REPO`/`GSP_MAIN`
overrides — it runs the ensans pnpm gates and dies on 'No
package.json'", which `bin/gsp:3150` has since falsified (the gate table
gives `agabuza/goose-config` `bash tests/run`); the same file gives a
hand-rolled "Deploying goose-config to live" procedure of `install`
commands, superseded by `sync-goose-config --install`
(ENS-GSP-INSTALL-001 FR-003); and it pins "Codex Sol reviews" for
goose-config night work, which `gc.env`'s own `D13`/`D21`/`D32`
overrides had already replaced.

**The two facts the skill's first step depends on already exist.**
`libexec/gsp-drift:155` prints `installed %s is behind origin/main %s;
run sync-goose-config --install`, and `bin/gsp:3695-3711` emits it once
at command start unless `GSP_NO_DRIFT_CHECK=1`. Observed live while
measuring the figures above: `installed 3854880 is behind origin/main
51ec6bc`.

**The install hook has exactly one shape to extend.**
`sync-goose-config:54` (`manifest_dest`) maps `bin/gsp` and
`libexec/*` and returns non-zero for anything else, so an unmapped
manifest line is skipped by both `--install` (`:146`) and `--check`
(`:84`). `sync-goose-config:63` (`manifest_mode`) returns 644 for
`*.json` and 755 for every other line. `tests/install:444` derives the
expected `INSTALL.md` command block from the manifest using those same
two rules. Those three places, and nothing else, are what a new
destination family touches.

## 3. Scope

In scope: a new directory `skills/gsp-operator/` (`SKILL.md`,
`references/`, `scripts/`); new lines in `install-manifest.txt`; in
`sync-goose-config`, `manifest_dest` and `manifest_mode` alone; the
`INSTALL.md` command block and its surrounding sentence; a new
`tests/skill` suite sourced by `tests/run`; the `INSTALL.md`-versus-
manifest checker in `tests/install` (§4.6 FR-017); and a one-paragraph
amendment to ENS-GSP-INSTALL-001 FR-001 and FR-008 with its change file
(§4.6 FR-016).

Out of scope: `bin/gsp`, every helper under `libexec/`, `recipes/`,
`config.yaml`, `permission.yaml`, the root `README.md`,
`GSP_CONTEXT_AND_TOKEN_EFFICIENCY.md`, the export direction of
`sync-goose-config` (the no-flag and `--push` modes), and every
specification other than ENS-GSP-INSTALL-001.

## 4. Requirements

**The command set every check below tests against.** A *command row* of
`bin/gsp help`'s output is an **indented** line whose first word is
`gsp`; its **command names** are the words which follow each `gsp` on
that row. The row `  gsp define <problem|@file|-> [rounds]` contributes
`define`, and a multi-word row such as
`  gsp build continue <spec name|id|path>` contributes `build` — the
word after the `gsp`, not the whole phrase. Three cases decide the set's
edges, and each is a case a check would otherwise reject a real command
set over:

- The unindented first line of output, `gsp - Goose orchestration …`,
  is not a command row, so `-` is never a member.
- A row that packs several commands —
  `  gsp post <pr> [file]   gsp findings <pr>   gsp checkout <pr>` —
  contributes one name per `gsp` on it, so `findings` and `checkout`
  are members as much as `post` is.
- `help` prints no row of its own, yet `bin/gsp:6641` dispatches it and
  §4.2 requires the skill to point at it. It is a member by name.

Wherever this specification checks that a word the skill presents as a
`gsp` subcommand is real, the check is membership in that set of command
names — never in the set of the rows' first words, which is `gsp` alone.
At the commit under test the rows yield 44 command names, and the set
has 45 members with `help` (§2).

### 4.1 The skill directory and the Claude Code skill format

| ID | Requirement |
|---|---|
| **FR-001** | `skills/gsp-operator/` holds SKILL.md, references/, scripts/. |
| **FR-002** | `SKILL.md` carries the frontmatter fields and is ≤ 200 lines. |

**FR-001.** The repository gains `skills/gsp-operator/` containing
exactly `SKILL.md`, a `references/` directory of one `*.md` file per
subject §4.2–§4.5 and §4.8 name, and a `scripts/` directory holding the
three scripts of §4.10 and nothing else. `references/` and `scripts/`
each hold at least one file; no other directory is added under
`skills/`.

**FR-002.** `SKILL.md` opens with YAML frontmatter delimited by `---`
lines carrying at least `name` and `description`. `name` equals the
directory name (`gsp-operator`, OD-GSP-SKILL-001-005). `description` is
one sentence that names, in its own words, `gsp`, `goose-config`, a
spec PR and a review loop, so a session doing any of that work selects
it; it does not describe the skill's internals. The whole file,
frontmatter included, is at most 200 lines and every line is at most 80
columns (H-01). Detail that does not fit is a `references/` file that
`SKILL.md` names by path, read on demand — `SKILL.md` carries the
decision tree, the hard rules and the pointers, and defers everything
longer.
*Acceptance:* `tests/skill` asserts `SKILL.md` exists, that its first
line is `---`, that a closing `---` follows, that `name:` and
`description:` appear between them, that `name:`'s value is
`gsp-operator`, that `description:`'s value matches each of `gsp`,
`goose-config`, `spec` and `review` case-insensitively, that
`wc -l < SKILL.md` is ≤ 200, and that no line in any `*.md` under
`skills/` exceeds 80 columns.

### 4.2 Pointers, never copies

| ID | Requirement |
|---|---|
| **FR-003** | Every fact the code owns is named, not restated. |

**FR-003.** The skill states procedure — what to do, in which order,
and what to do when it fails. For every fact `gsp` itself can print, it
names the command that prints it and stops: the flag and variable
reference is `gsp help`; the open-PR list is `gsp status`; what each
rung has left is `gsp quota`; what a PR's review loop has already
decided is `gsp case <pr>`; the open owner findings are
`gsp decide <pr>`; the queue is `specs/state/queue.md`; the decisions
register is `specs/state/decisions.md`; the house rules are
`specs/constitution.md`; the fallback ladder and the parallel-review
rules are the README headings "The fallback ladder (automatic,
2026-09-02)" and "Running reviews in parallel".

Consequently no file under `skills/` carries a `GSP_*` default value, a
flag list for a subcommand, a rung order, a provider's model list, a PR
number's state, or a round count. Where the procedure needs a number
that is the code's (`GSP_QUOTA_MAX_PCT`'s ceiling, the round cap), it
names the variable or the requirement that owns it and says where to
read the current value. Naming the *interface* that sets such a value —
`GSP_CASE_ROUND_CAP` and the `--round-cap` pair of FR-009 rule 1 — is
neither a value nor a subcommand's flag list, and is not forbidden. Two
exceptions, both necessary and both bounded: the env profiles of §4.4
are files whose content *is* variable assignments, and the gotchas
reference of §4.8 may quote the one-line fix for a mistake.
*Acceptance:* `tests/skill` asserts every one of the nine pointers above
appears verbatim somewhere under `skills/gsp-operator/`, and that no
`*.md` file under `skills/` outside `references/env-*.md` contains a
line matching `^\s*(export\s+)?GSP_[A-Z0-9_]+=`.

### 4.3 The entry decision tree

| ID | Requirement |
|---|---|
| **FR-004** | One row per entry point: when to use it, and which env. |

**FR-004.** `SKILL.md` carries a decision tree over the eleven entry
points `define`, `specpr`, `specloop`, `build-pr`, `build`, `impl`,
`loop`, `fix`, `review`, `specreview` and `ready`. Each gets, in one or
two lines: the situation it is the right answer to, the situation it is
the *wrong* answer to where that is a known mistake, and which env
profile of §4.4 to source first. The tree is reachable from the
situation, not from the command name — an operator who knows only "the
owner handed me a problem statement" or "a spec PR is merged and needs
building" finds the entry point without reading all eleven rows. Each
row names its command; it does not restate the command's arguments
(FR-003), which `gsp help` holds.
*Acceptance:* `tests/skill` asserts each of the eleven names appears in
`SKILL.md`, and that each is a command name of `bin/gsp help` as §4
defines it at the commit under test (check 1 of §4.11, which is what
makes a renamed subcommand fail the gate).

### 4.4 Env profiles as files, and quota handling

| ID | Requirement |
|---|---|
| **FR-005** | One readable env profile file per target repository. |
| **FR-006** | Quota verdicts are handled per ENS-GSP-QUOTA-001. |

**FR-005.** `skills/gsp-operator/references/` holds one env profile per
target repository — `env-storefront.md` for `agabuza/ensans-storefront`
and `env-goose-config.md` for `agabuza/goose-config` — each a single
block an operator sources or copies, with one comment line per
assignment saying why that value. Each profile sets, at minimum, the
repository selectors (`GSP_REPO`, `GSP_MAIN`, `GSP_REVIEWS`,
`GSP_CACHE`, `GSP_SPEC_BASE`, `GSP_BASELINE_REF`), the writer and
reviewer pins for the roles the profile covers, `GSP_DASHSCOPE`,
`GSP_ON_LIMIT` and `GSP_NO_FALLBACK`, and states the reviewer
alternation rule in prose — which vendor alternates with which, and
that a vendor whose circuit is cooling or whose quota is spent is
skipped for the other.

A profile is flat: one assignment per variable, each appearing once,
with no dated override stacked on an earlier value and no inline shell
function. That is the property `gc.env` lost (§2) and the reason the
profiles replace it: the current reviewer must be readable by eye, and
`D32`'s turn-counter function means `gc.env`'s is not. The alternation
is therefore written as a procedure the operator (or a lane script the
skill tells it to write) performs, not as code inside the profile.
*Acceptance:* `tests/skill` asserts both files exist; that each names
every variable listed above; that no `GSP_*` name is assigned twice in
one file; that neither file contains a line matching `^\s*[a-z_]+\(\)`
(no shell function); and that every `GSP_*` name assigned in either file
is read somewhere in `bin/gsp` or `libexec/` (check 2 of §4.11).

**FR-006.** The skill's quota procedure is ENS-GSP-QUOTA-001's, named
and not restated: it points at `gsp quota` for the current rows and at
`libexec/gsp-quota`'s four exit codes for their meaning, and it states
the operator-facing consequence of each. A `soft` verdict (a window at
or above `GSP_QUOTA_MAX_PCT`) means prefer an alternative rung whose own
check says it has quota, and if no alternative has quota, continue on
the original rather than waiting. A `hard` verdict means that rung does
not start: wait per `GSP_ON_LIMIT`, or skip to a rung that has quota,
and wait only when no other rung does. The skill states that `unknown`
is fail-open and changes nothing. It does not restate the exit-code
numbers, the threshold's value or the endpoint shapes
(FR-003).
*Acceptance:* `tests/skill` asserts a `references/` file names
`gsp quota`, `GSP_QUOTA_MAX_PCT`, `GSP_ON_LIMIT` and
`ENS-GSP-QUOTA-001`, and that it contains the words `soft` and `hard`;
and that `ENS-GSP-QUOTA-001` resolves through `gsp spec path`.

### 4.5 Launch and wait, never poll

| ID | Requirement |
|---|---|
| **FR-007** | Every lane is launched through `scripts/launch`. |
| **FR-008** | One bounded wait per lane; concurrent `impl` is staggered. |

**FR-007.** The skill's only sanctioned way to start a `gsp` lane is
`scripts/launch` (§4.10 FR-014). `SKILL.md` states that a lane started
any other way — a foreground call, a bare `&`, a tool-backgrounded
command without a status file — is a defect, because the tool call that
started it outlives neither the lane nor the session.

**FR-008.** The skill states one waiting discipline and forbids the
alternative by name: wait on the status file `scripts/launch` writes,
with a single `Monitor`-style bounded wait or one backgrounded command
that notifies on exit, and never with a loop over `sleep`, `tail`,
`pgrep` or `until` that spends a turn per iteration. It states the cost
that bought this rule (§2, C7: 1,398 poll turns, 371M context tokens)
so the rule is not mistaken for a style preference. It further states
that two lanes which both run `gsp impl` against one `GSP_MAIN` are
staggered — the second starts only after the first has created its
worktree — because every lane's `git -C "$MAIN" worktree add` writes
the same `$MAIN/.git/config` and `gsp`'s locks are per-PR, never per
`GSP_MAIN` (§2).
*Acceptance:* `tests/skill` asserts `SKILL.md` or a `references/` file
names `scripts/launch`, the words `setsid` and `nohup`, and `GSP_MAIN`;
and that the launch script path FR-014 names exists and is executable.

### 4.6 Installed by `sync-goose-config`, drift-checked like any path

| ID | Requirement |
|---|---|
| **FR-016** | `skills/<name>/...` maps to `~/.claude/skills/<name>/...`. |
| **FR-017** | `INSTALL.md` and its checker cover the new destination. |
| **FR-018** | Skill drift is reported by `sync-goose-config` unchanged. |

FR-016 to FR-018 sit here, before FR-009's number: a requirement id
never moves once it is written, and this subsection was numbered after
the ones below it.

**FR-016.** `install-manifest.txt` gains one line per file under
`skills/gsp-operator/`, and `sync-goose-config`'s `manifest_dest`
(`sync-goose-config:54`) gains one mechanical rule beside its two
existing ones: `skills/<name>/<rest>` maps to
`$install_home/.claude/skills/<name>/<rest>`, preserving every
intervening directory (OD-GSP-SKILL-001-006). `manifest_mode`
(`:63`) is extended so that a listed path under `skills/*/scripts/`
is 755 and a listed `*.md` is 644; the existing rules — 644 for
`*.json`, 755 otherwise — keep their current effect on every path they
already cover, so no `bin/` or `libexec/` entry changes mode. The
install loop (`:146`), its backup of a differing previous copy and the
provenance stamp are unchanged: a skill file is an ordinary manifest
path from `--install`'s point of view.

Because ENS-GSP-INSTALL-001 FR-001's own text states the destination
mapping and the mode rule as closed lists ("`bin/gsp` ->
`$HOME/.local/bin/gsp`; `libexec/<name>` ->
`$HOME/.local/libexec/<name>`", "644 for every `*.json` entry, 755 for
every other listed path"), the implementing PR amends those two
sentences in the same PR to add this third family, bumps that document
to v1.0.7 and adds its change file under `specs/changes/`. It adds no
other requirement there and changes no other sentence.
*Acceptance:* `tests/skill` asserts, against a fixture repository and a
fixture `GSP_INSTALL_HOME` (the seam `tests/install` already uses), that
`sync-goose-config --install` copies a manifest line
`skills/x/SKILL.md` to `$GSP_INSTALL_HOME/.claude/skills/x/SKILL.md`
mode 644 and `skills/x/scripts/y` to
`$GSP_INSTALL_HOME/.claude/skills/x/scripts/y` mode 755; and that every
file under `skills/` in this repository appears in
`install-manifest.txt` and every `skills/` line in the manifest names a
file that exists.

**FR-017.** `INSTALL.md`'s generated command block gains the
corresponding `install -Dm<mode> skills/... ~/.claude/skills/...` line
per manifest entry, and `tests/install`'s FR-008 checker
(`tests/install:444`) is extended to derive the expected destination and
mode for a `skills/` line by the same two rules FR-016 states, so the
block and the manifest still cannot disagree. The checker's existing
derivation for `bin/gsp` and `libexec/*` is unchanged.
*Acceptance:* `bash tests/run` passes with the extended checker, and
`tests/skill` asserts the checker rejects a fixture `INSTALL.md` whose
skill line names the wrong mode.

**FR-018.** No new drift code is written. `sync-goose-config --check`
already reports `missing` or `content-differs` for every manifest line
whose `manifest_dest` resolves (`sync-goose-config:84`), so once
FR-016's mapping exists a hand-edited or absent installed skill file is
reported as a drift row like any other and makes `--check` non-zero,
under ENS-GSP-INSTALL-001 FR-005's unchanged logic.
*Acceptance:* `tests/skill` asserts that with a fixture skill installed
and then modified in place, `sync-goose-config --check` prints a row
naming that `skills/...` path and exits non-zero.

### 4.7 The hard rules the skill carries

| ID | Requirement |
|---|---|
| **FR-009** | Six hard rules, stated as prohibitions. |
| **FR-010** | The merge policy, stated as the skill's own binding text. |

**FR-009.** `SKILL.md` carries these six, each in one or two lines, each
phrased as what must not happen rather than as advice:

1. At the per-PR round cap the owner decides. The cap is the code's —
   `bin/gsp`'s `CASE_ROUND_CAP_DEFAULT`, which ENS-GSP-CONT-001 owns
   and ENS-WORKFLOW-001 §2.3's round rule fixes, raised through
   `GSP_CASE_ROUND_CAP` or the equivalent `--round-cap <n>` /
   `--round-cap-reason "<why>"` pair (ENS-GSP-CONT-001 FR-015) — so
   `SKILL.md` names the default's variable, both overrides and
   `gsp help` as where to read the current value, and states no number
   (FR-003). The cap is not raised by an agent; a round past it is an
   owner instruction, recorded as one.
2. A PR is merged only on an explicit READY at the *current* head. A
   READY acknowledged against an earlier head is not a READY
   (`bin/gsp:6606` loops again when the head moves past the ack).
3. A BLOCKER or MAJOR finding is never overruled by an operator. It is
   fixed, or it becomes an owner finding.
4. A writer writes only inside its own worktree. No lane edits the
   checkout another lane reads `bin/gsp` from, and no lane runs
   `git checkout` there.
5. The live install (`~/.local`, `~/.config/goose`,
   `~/.claude/skills`) is never written except by
   `sync-goose-config --install`, run by the owner.
6. Another session's lanes, logs, status files and worktrees are never
   touched — not killed, not cleaned, not read-and-acted-on.

**FR-010.** `SKILL.md` carries the merge policy as its own binding text,
not as a pointer, because it is the one rule an agent must not have to
resolve a reference to obey (OD-GSP-SKILL-001-003):

- The default is **no merge**: open or push the PR, report it ready,
  stop.
- `agabuza/ensans-storefront` is **never** merged through this skill,
  under any instruction routed through it.
- An `agabuza/goose-config` PR may be merged only when the owner has
  granted merge authority for the current run, and then only through
  `scripts/merge-gate` and the command line it prints.
- Agents may iterate on `agabuza/goose-config` — spec PR, then
  implementation PR — to keep this skill current
  (OD-GSP-SKILL-001-004).

*Acceptance:* `tests/skill` asserts `SKILL.md` names
`agabuza/ensans-storefront` and `agabuza/goose-config` in its merge
section, contains the words `never` and `merge authority`, names
`scripts/merge-gate`, and names `sync-goose-config --install`; and that
it names `BLOCKER`, `MAJOR` and `READY`.

### 4.8 The gotchas reference

| ID | Requirement |
|---|---|
| **FR-011** | One entry per recurring mistake, each with a one-line fix. |

**FR-011.** `references/gotchas.md` carries one entry per recurring
mistake, each a one-line statement of the mistake and a one-line fix.
The seven §2 measured:

1. `+x` dropped under `core.fileMode=false` — verify every gate from a
   FRESH checkout of the commit, never from the worktree.
2. `gsp state write` run with the wrong `gsp` or without the repo's env
   — run `scripts/state-regen`, which uses the worktree's own `bin/gsp`
   and that repository's profile.
3. `bin/gsp` invoked by a relative path — always absolute, which
   `scripts/launch` enforces.
4. `git checkout` inside the checkout lanes read `bin/gsp` from —
   never; take a separate worktree.
5. A READY PR tested without merging current main — merge
   `origin/<base>` into the head first, which `scripts/merge-gate`
   does.
6. Polling a running `gsp` — one bounded wait on the status file
   (§4.5).
7. Two concurrent `gsp impl` on one `GSP_MAIN` — stagger them; the
   second starts only after the first worktree exists.

Each entry names its evidence — the PR number, the retro row or the
code line §2 cites — so a reader can tell a measured mistake from a
superstition. The list is open: a later run that measures a new one adds
an eighth row and a change file, not a new reference file.
*Acceptance:* `tests/skill` asserts `references/gotchas.md` exists and
carries at least seven entries, and that each of `core.fileMode`,
`gsp state write`, `GSP_MAIN`, `READY` and `scripts/merge-gate` appears
in it.

### 4.9 The first step of every use

| ID | Requirement |
|---|---|
| **FR-012** | Step one: compare the installed `gsp` with `origin/main`. |

**FR-012.** `SKILL.md`'s first instruction, before any entry point is
chosen, is to establish which `gsp` is in play: read the drift banner
`gsp` already prints at command start
(`libexec/gsp-drift:155`, `bin/gsp:3695`) and, if it says the installed
copy is behind `origin/main`, say so in the session before relying on
any behaviour this skill describes. The skill states the two
consequences explicitly: a behaviour the skill names may not exist in
the installed copy, and a lane must then be run from a checkout's own
`bin/gsp` rather than the installed one. It does not tell the agent to
run `sync-goose-config --install` itself (FR-009 rule 5).
*Acceptance:* `tests/skill` asserts `SKILL.md` names
`origin/main`, `sync-goose-config --install` and `gsp-drift` or the
banner's own wording, and that the banner's format string
`installed %s is behind origin/main %s` is still present in
`libexec/gsp-drift` at the commit under test.

### 4.10 The three scripts

| ID | Requirement |
|---|---|
| **FR-013** | `merge-gate <repo> <pr>` gates and prints; it never merges. |
| **FR-014** | `launch <tag> -- <args..>` detaches, writes a status file. |
| **FR-015** | `state-regen` regenerates state with the right gsp and env. |

Every script is bash, `set -euo pipefail`-clean (H-02), adds no
dependency beyond `git`, `gh` and `python3` — already required by
`gsp` — and is installed 755 (FR-016).

**FR-013. `scripts/merge-gate <repo> <pr>`.** It refuses
`agabuza/ensans-storefront` outright, before any network call, exiting
non-zero with a message naming OD-GSP-SKILL-001-003. For any other
repository it resolves the PR's head commit and its base, makes a fresh
clone or detached worktree *at that head commit* (never the operator's
working checkout, so `core.fileMode` and local edits cannot affect the
result — §4.8 row 1), merges `origin/<base>` into it, and runs the
repository's gate: for `agabuza/goose-config` that is
`env -i HOME=<home> PATH=<path> bash tests/run`, the invocation the
constitution's H-01 gate and `bin/gsp:3150`'s gate table name. It
reports pass or fail and the full 40-character head sha.

It never merges, and holds no credential that would let it: on a pass it
*prints* the exact line
`gh pr merge <N> -R <repo> --merge --match-head-commit <sha>` and the
ROLLBACK row to add to the PR body, and exits. A failure to merge
`origin/<base>`, a gate failure, and a head that moved while it ran are
each a distinct non-zero exit with its own message.
*Acceptance:* `tests/skill` asserts, offline with `gh` and `git` shimmed,
that `merge-gate agabuza/ensans-storefront 1` exits non-zero naming the
repository and makes no `gh` call; that on a fixture pass it prints a
line matching
`^gh pr merge [0-9]+ -R \S+ --merge --match-head-commit [0-9a-f]{40}$`;
that it prints a line containing `ROLLBACK`; and that the string
`gh pr merge` appears in the script only inside a `printf`/`echo`
argument, never as a command — asserted by grepping that no line invokes
it.

**FR-014. `scripts/launch <tag> -- <gsp args..>`.** It resolves
`bin/gsp` to an absolute path (§4.8 row 3), starts it under
`setsid nohup` so the lane outlives the shell and the session, and
writes two files under a per-run directory keyed by `<tag>`: a log
holding the lane's combined output, and a status file that is appended
to exactly once when the lane ends, with a line reading `exit=<rc>`
followed by a `DONE` marker line. It prints both paths and exits 0 as
soon as the lane is started. A `<tag>` that is already running is
refused rather than overwritten.
*Acceptance:* `tests/skill` asserts that `launch t -- <a shim that exits
7>` returns promptly, that the status file eventually holds `exit=7` and
a `DONE` line, that the log holds the shim's output, that the gsp path
in the log or status file is absolute, and that a second `launch t` for
a live tag exits non-zero.

**FR-015. `scripts/state-regen`.** It regenerates `specs/state/` using
the *worktree's own* `bin/gsp` by absolute path and the env profile of
the repository being regenerated (§4.4), then reports what changed. It
refuses to run when `GSP_REPO` and the worktree it was invoked in
disagree, which is the mistake §4.8 row 2 names, and it never edits a
state file by hand (`specs/README.md` §4).
*Acceptance:* `tests/skill` asserts, with `gsp` shimmed, that
`state-regen` invokes an absolute `bin/gsp` path with `state write`,
that it exports or requires the profile's `GSP_REPO` and `GSP_MAIN`,
and that it exits non-zero when `GSP_REPO` names a repository the
invoking worktree's `origin` remote does not.

### 4.11 The drift guard

| ID | Requirement |
|---|---|
| **FR-019** | `tests/skill` fails on any pointer the code no longer has. |

**FR-019.** A new `tests/skill`, sourced by `tests/run` the way the
other suites are (`tests/run:32-114`), runs offline against this
repository's own `skills/` and fails when:

1. a word the skill presents as a `gsp` subcommand is not a command
   name of `bin/gsp help` as §4 defines it;
2. a `GSP_*` name any file under `skills/` mentions is read nowhere in
   `bin/gsp` or `libexec/`;
3. a path under `skills/` that a skill file names does not exist, or a
   named `scripts/` entry is not executable;
4. `SKILL.md` exceeds 200 lines, or lacks `name` or `description` in its
   frontmatter (FR-002);
5. any pointer FR-003's acceptance enumerates is absent.

Checks 1 and 2 are what make the guard bite on someone else's change: a
PR that removes or renames a subcommand, or deletes the last read of a
`GSP_*` variable the skill names, fails `bash tests/run` until the skill
is updated in the same PR. The suite is hermetic — it invokes
`bin/gsp help` with `gh` and `goose` shimmed to fail and `GSP_*` already
unset by `tests/run:15`, reads `bin/gsp` and `libexec/` as text, and
makes no network call and no model call.

A false positive has one escape hatch and it is not a suppression list:
the skill sentence is rewritten so it no longer names the thing. There
is no allow-list file, because an allow-list is how this guard would rot
the same way the memory did (§2).
*Acceptance:* the five cases above, each driven by a fixture
`skills/<name>/` copy under `$tmp` in which exactly one fault is
injected — an unknown subcommand, an unread `GSP_*` name, a missing
script path, a 201-line `SKILL.md`, a frontmatter with `description`
removed — and each asserted to fail; plus one case asserting the real
`skills/gsp-operator/` passes every check.

### 4.12 Implementing-PR hand-off

Every obligation this document places on the implementing PR's body:

| Requirement | PR-body evidence |
|---|---|
| §4.6 FR-016 | The ENS-GSP-INSTALL-001 v1.0.7 amendment and its change file. |
| §4.6 FR-017 | That `tests/install`'s other cases are unchanged and pass. |
| §4.11 FR-019 | The `tests/skill` check count, and that `tests/run` exits 0. |
| §6 metric | The `wc -l` figure for `SKILL.md` and the per-file list. |
| §4.10 | That no script merges: the grep §4.10 FR-013 names, and its result. |

## 5. Non-goals

- Any change to `gsp`'s behaviour: `bin/gsp`, `libexec/`, `recipes/`,
  `config.yaml`, `permission.yaml` (§0.1, §3).
- A skill for the `goose-run` writers or reviewers. They see recipes,
  not Claude skills, and every writer rule stays in its recipe (§0.3).
- Storefront product knowledge of any kind.
- Current queue or run history in the skill: both are generated or
  per-run, and the skill points at `specs/state/queue.md` and
  `gsp status` instead (FR-003).
- Splitting or rewriting the root `README.md` (ENS-GSP-CORPUS-001 §0.3
  reserves that for its own phase).
- A fourth script, or any script that can merge (§0.5).
- Teaching `sync-goose-config`'s export direction about `skills/`: the
  skill is authored in the repository and the installed copy is the
  derivative, so the no-flag and `--push` modes stay as they are (§3).
- An allow-list or suppression mechanism for FR-019 (§4.11).
- Automating the install after a merge: ENS-GSP-INSTALL-001 §0.4 holds
  that question, and FR-009 rule 5 keeps it the owner's.

## 6. Success metric

Three countable figures, each measured on the implementing PR's head and
stated in its body:

- **What must be read to choose an entry point and an env.** Before:
  the 1,734-line README, 362 lines of `gsp help`, and 33 lane scripts
  in the last run's working directory. Target: `SKILL.md` alone, at
  most 200 lines (FR-002).
- **Stacked dated overrides needed to read the current reviewer.**
  Before: 11, `gc.env`'s `D8` through `D46`, one of them an inline
  shell function. Target: 0 — one assignment per variable, read by eye
  (FR-005).
- **Pointers in the skill that no gate verifies.** Before: all of them,
  which is how the auto-memory went stale (§2). Target: 0 (FR-019).

The second and third are exact and are asserted by `tests/skill`. The
first is a reading-load target, not a claim that the README and
`gsp help` stop being read — they remain the source of truth the skill
points at (FR-003); what drops is what must be read *before* the first
command.

Deliberately not a metric: the recurrence rate of the §4.8 mistakes. It
is the outcome this unit exists for, and it is the one figure a
specification cannot measure at merge time — it needs a run. The honest
statement is that the gate measures whether the procedure is *present
and current*, and only a later retro can measure whether it was
*followed*.

## 7. Acceptance

This specification is satisfied when:

1. Every requirement in §4 has a case in a new `tests/skill`, sourced by
   `tests/run` the way `install` and `corpus` are, running offline — no
   network, no model call, every `gh` and `goose` shimmed to fail.
2. `env -i HOME=<home> PATH=<path> bash tests/run` exits 0.
3. Every recipe under `recipes/` still parses as YAML (none is touched).
4. No line added or modified exceeds 80 columns, `SKILL.md` and every
   `references/` file included (H-01, FR-002).
5. The only execute-mode additions are the three `scripts/` entries of
   §4.10, each a new executable script (H-01); `tests/skill` is added
   644, like the other suites `tests/run` sources.
6. No recipe's `version:` needs bumping: no file under `recipes/`
   changes (H-03).
7. The PR carries no secret, key or token; the env profiles of FR-005
   name credential *variables* and never a value (H-04). `.gitignore` is
   unchanged or only extended.
8. `gsp index check` reports `ok` with 0 warnings and resolves
   ENS-GSP-SKILL-001 to this path.
9. The ENS-GSP-INSTALL-001 amendment of FR-016 is in the same PR, with
   its change file, and changes no sentence of that document other than
   FR-001's mapping and mode lists and FR-008's covered destinations.
10. This specification PR and its implementing PR are never self-merged
    (H-05, FR-010).

**History:** see specs/changes/, newest v1.0.1
