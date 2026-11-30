# GSP Install Drift Detection

**Specification ID:** ENS-GSP-INSTALL-001
**Status:** Proposed — OD-GSP-INSTALL-001-001 is accepted; the
implementing PR (#78) is merged. v1.0.5 adds FR-009, not yet built.
v1.0.10 amends FR-006/FR-007 and adds FR-010/FR-011, not yet built.
**Version:** 1.0.11

## 0. Scope notes and open questions

**0.1 This unit adds a second drift surface to `sync-goose-config --check`;
it does not touch the first.** ENS-GSP-HARD-001 FR-024 already makes
`--check` non-zero when a repo recipe's `version:` is semver-ahead of its
installed counterpart (`libexec/gsp-recipe-sync:93-120`). That comparison,
its exit code and its TSV row format are unchanged by this unit (§5). §4.4
adds a second, independent comparison — the install manifest (§4.1) — to
the SAME invocation of `--check`, so one command still reports both kinds
of drift, but neither comparison's own logic is rewritten.

**0.2 "Backing up the previous copy" is scoped to the manifest install
path.** Issue #65's sentence is "`install` installs every helper bin/gsp
needs ... backing up the previous copy" — grammatically attached to the
helper-install action. The existing recipe/`config.yaml`/`permission.yaml`
install path (FR-025, merged in #52) does not back up today, and this unit
does not add that behaviour there; it applies to the new bin/gsp +
`libexec/*` copy step (§4.3) and, since v1.0.5, to the two files FR-009
newly installs (`README.md`, `custom_providers/dashscope.json`), which
had no install path before and may hold hand edits.

**0.3 `GSP_GOOSE_CONFIG_REPO`'s default is a real, observed path, not a
placeholder.** `bin/gsp` already hardcodes machine-specific defaults
(`MAIN=${GSP_MAIN:-/mnt/c/Users/gabuz/projects/ensans-storefront}`,
`bin/gsp:11`) and expects override via environment on a different machine.
This unit follows the same convention: the default is
`$HOME/work/goose-config`, verified live (§2) to be this host's actual
goose-config checkout; any other host sets `GSP_GOOSE_CONFIG_REPO`.

**0.4 Left open: nothing enforces that a human actually runs `install`
after merging.** The banner (§4.5) nudges; §4.6 documents the step as part
of the merge flow. Making it automatic is issue #65's own explicit
non-goal (§5) — a future unit, not this one, if the banner proves
insufficient. This is recorded here, not as a register row, because it is
a stated non-goal rather than an unresolved question.

## 1. Purpose

Issue #65: PR #52 (ENS-GSP-HARD-001) merged 2026-10-01 and PR #54/#64
(ENS-GSP-TELE-001) merged 2026-10-04/05, yet `~/.local/bin/gsp` still ran
the 2026-09-30 copy throughout the entire storefront loop that followed,
and none of `gsp-circuit`, `gsp-recipe-sync`, `gsp-usage`, `gsp-models`,
`models.json` had ever reached `~/.local/libexec`. `sync-goose-config`
gained a repo -> installed direction in #52 (FR-025), but it only ever
copied recipes, `config.yaml` and `permission.yaml` — never `bin/gsp` or
any `libexec/` helper — and nothing told anyone to run it regardless. A
merged fix that nobody has installed is not a fix; it is a line in a PR
description. This unit makes the installed copy's staleness visible
on every `gsp` invocation, makes `sync-goose-config --install` actually
install everything `gsp` depends on, and makes that staleness
machine-checkable in CI-style automation via `--check`'s exit code.

## 2. Evidence

All figures below are freshly measured, 2026-10-05, from this host's live
state (no network beyond the `git fetch`/`gh` calls cited) and the
storefront-loop window 2026-09-28 00:00 -> 2026-10-05 00:00 (+02:00), the
same window and source convention ENS-GSP-CALIB-001 §2 used:

- **The installed copy really is the stale one issue #65 names.**
  `~/.local/bin/gsp` has mtime `2026-09-30 22:25:52 +0200`. `origin/main`
  of the goose-config repo is `798ac33`, dated `2026-10-05T00:46:53+02:00`
  (PR #54/#64). `ls ~/.local/libexec` lists exactly `gsp-review-io` and
  `gsp-spec-index` (plus hand-made `.bak.*` copies) — `gsp-circuit`,
  `gsp-calibration`, `gsp-models`, `gsp-recipe-sync`, `gsp-usage` and
  `models.json` are entirely absent, matching issue #65's list (minus
  `gsp-calibration`, landed in this same stack since the issue was filed
  and equally missing from the installed host).
- **`sync-goose-config --install` cannot have copied them: it never tries
  to.** Its `install` mode (`sync-goose-config:53-76`) loops
  `gsp-recipe-sync plan` output into `recipes/`, then syncs `config.yaml`
  and `permission.yaml` only if present and differing. No line in that
  branch references `bin/gsp` or any `libexec/*` path. FR-025
  (ENS-GSP-HARD-001, merged) added the install DIRECTION; it never grew
  the file LIST.
- **PR merge timestamps, from `gh`:** PR #52 merged
  `2026-10-01T07:10:45Z`; PR #54 merged `2026-10-04T22:46:53Z` (both
  verified live via `gh pr list -R agabuza/goose-config --state merged
  --json number,mergedAt`). The gap from PR #52's merge to today
  (2026-10-05) with the installed copy still predating it is >= 4 days,
  matching issue #65's own baseline exactly.
- **The symptom chain is reproducible from live data, not merely
  asserted.** `sessions.db`, windowed as above: exactly 51 sessions whose
  `recipe_json.title` is `"Token Retrospective"` ran in that window
  (issue #65's "51 retro sessions" is exact). Every file under
  `~/.cache/gsp/retro/` (18 total, all-time) carries an mtime of
  2026-09-08 or 2026-09-09 — zero fall inside the window, matching
  issue #65's "0 retro files". `~/.cache/gsp/outbox/` holds exactly 3
  files (`pr108-round2.md`, `pr169-round2.md`, `pr199-round2.md`),
  matching "3 stranded outbox reviews". `~/.cache/gsp/incidents.log`
  carries exactly 22 `gate` rows in the window, all `result=fail`
  (the file logs failures only, so this is the full gate-incident
  count); issue #65's finer "19/22 were the pre-existing baseline" split
  requires comparing each row's detail against the historical baseline
  set and was not independently re-derived here. The causal link: FR-021
  (ENS-GSP-HARD-001, merged in #52) flipped `GSP_RETRO`'s default to off
  specifically to stop this pattern — but the installed `gsp` throughout
  the window was the pre-#52 copy, so the OLD default (on) kept running,
  which is exactly 51 retrospective sessions producing zero persisted
  files.
- **The command-start hook point already exists and is unconditional.**
  `bin/gsp:2140-2141`:
  `cmd=${1:-}; shift || true` then
  `[[ -n $cmd ]] && note "starting command '$cmd' (pid $$)"` — this line
  runs for every non-empty command before any dispatch, gate, or model
  call. `note()` (`bin/gsp:102`) writes one line to stderr. This is the
  "command start" issue #65 names, already instrumented with the right
  idiom.
- **The two-location libexec resolution pattern is established and
  copy-ready.** `bin/gsp:637-648` (`gsp-circuit`) and `bin/gsp:684-690`
  (`gsp-calibration`) both resolve an optional helper as
  `"${GSP_LIBEXEC_DIR:-/nonexistent}/<name>"` first, then
  `"$HOME/.local/libexec/<name>"`, assign nothing on failure, and every
  caller treats a missing helper as "degrade silently, never fail the
  run" (`circuit()`/`calibration()`, same files). `bin/gsp:1299` and
  `:1302` show the simpler single-default form
  (`IO=${GSP_IO:-$HOME/.local/libexec/gsp-review-io}`) for helpers that
  are not optional. The drift helper (§4.5) follows the optional,
  two-location form, since it must never turn a missing install into a
  failed command.

## 3. Scope

In scope: `sync-goose-config` (`install`/`--check` modes); a new
repo-root install manifest file; a new `libexec/gsp-drift` Python module
(constitution H-02: it parses JSON, compares timestamps, and bounds a
subprocess — real logic, not string plumbing); `bin/gsp`'s command-start
hook (`bin/gsp:2140-2141`) and its existing two-location libexec
resolution convention; `README.md` and `INSTALL.md`'s documentation of
the post-merge step; a new `tests/install`, sourced by `tests/run`
alongside `hardening`, `telemetry` and `calibration`. v1.0.10 adds
`gsp-drift`'s own bounded `gh pr list` call, `bin/gsp`'s `status`
command and PR-open body composer, and `gsp ready` (issues #210, #191).

Out of scope: FR-024's recipe version-comparison algorithm and exit
semantics (§0.1, untouched); FR-025's existing recipe/`config.yaml`/
`permission.yaml` copy path (§0.2, untouched, no backup added there);
reconciling what is currently installed on THIS host beyond running the
corrected `install` (issue #24, explicitly out of scope per issue #65);
auto-installing on merge (issue #65's own non-goal); any change to
ENS-GSP-CALIB-001 or ENS-GSP-TELE-001's own specification text, though
this unit's manifest (§4.1) now names `gsp-calibration`, which those
units' code already requires but never added to an install list; any
change to `agabuza/ensans-storefront` or ENS-WORKFLOW-001 (constitution H-06).
The gate is `bash tests/run` (constitution H-01).

## 4. Requirements

### 4.1 Install manifest (single source of truth)

| ID | Requirement |
|---|---|
| **FR-001** | One file lists every path `install`/docs/tests share. |

**FR-001.** A new repo-root file, `install-manifest.txt`, holds one
repo-relative path per line (blank lines and `#`-prefixed comments
ignored): `bin/gsp` and, for every helper `bin/gsp` needs installed,
`libexec/<name>`. Destination mapping is mechanical: `bin/gsp` ->
`$HOME/.local/bin/gsp`; `libexec/<name>` -> `$HOME/.local/libexec/<name>`
(the same `bin`/`libexec` subdirectory names on both sides);
`skills/<name>/<rest>` -> `$HOME/.claude/skills/<name>/<rest>`, every
intervening directory preserved (v1.0.7, ENS-GSP-SKILL-001 FR-016);
`recipes/<rest>` -> `$GOOSE_CONFIG_DIR/recipes/<rest>`, every
intervening directory preserved and the only family rooted at the Goose
configuration directory rather than at `$HOME` (v1.0.8,
ENS-GSP-SPECQ-001 FR-007).
Mode is 755 for every listed path under `skills/*/scripts/`, 644 for
every `*.md`, every `*.json` and every `*.yaml` entry (v1.0.9,
ENS-GSP-METRICS-001 FR-021 — a checked-in data file must not install
executable), 755 for every other listed path.
This file is read by `sync-goose-config` (§4.3, §4.4), and its content
is what `INSTALL.md` must match (§4.6) and what tests check for
completeness against.

The manifest MUST be a superset of every helper basename `bin/gsp` itself
resolves through the `$HOME/.local/libexec/gsp-<name>` convention (§2) —
this is a floor, not the whole list: `gsp-models` and `gsp-recipe-sync`
are required entries too, because they are companion CLIs this toolset
ships and issue #65 names them directly, even though `bin/gsp`'s own code
never opens them by that path. It MUST list `libexec/gsp-calibration`; the
implementing change MUST NOT merge before ENS-GSP-CALIB-001's
`gsp-calibration` code has landed. The generated `gsp-installed.json` stamp
(FR-002) is not a manifest entry.
*Acceptance:* `install-manifest.txt` exists, is non-empty, and every line
names a path that exists in the repository. Extract every literal helper
`.local/libexec/<name>` occurrence from `bin/gsp` via
`grep -oE '\.local/libexec/[a-z-]+(\.json)?' bin/gsp | grep -v
'^\.local/libexec/gsp-installed\.json$'`, strip the prefix, and assert each
resulting `libexec/<name>` appears in the manifest (the floor; this now
also catches the non-`gsp-` `models.json` occurrence). Separately assert
`libexec/gsp-models`, `libexec/gsp-recipe-sync`, and `libexec/models.json`
are present (the named additions), that `gsp-installed.json` is absent,
and that `bin/gsp` is present exactly once.

### 4.2 Provenance stamp

| ID | Requirement |
|---|---|
| **FR-002** | `install` writes `~/.local/libexec/gsp-installed.json`. |

**FR-002.** On a successful `sync-goose-config --install` run for which
`install-manifest.txt` is readable (FR-003), after every manifest file has
been considered, `sync-goose-config` writes
`$GSP_INSTALL_HOME/.local/libexec/gsp-installed.json`, with
`GSP_INSTALL_HOME` defaulting to `$HOME`. If `GSP_INSTALLED_STAMP` is set,
it takes precedence over that default path and MAY name a path outside
`$GSP_INSTALL_HOME`; it is for tests only. The stamp contains exactly three
fields: `sha` (`git -C "$repo_dir" rev-parse HEAD`, the goose-config
checkout performing the install, written even when `copied` is 0 because
the install still reflects that checkout's state), `date` (the install's own
timestamp, ISO 8601, local offset), and `files` (the manifest's repo-relative
path list, §4.1, in manifest order). The stamp is written via
`libexec/gsp-drift stamp` (constitution H-02: JSON construction alongside the
reader `check` (§4.5) subcommand belongs in one module, not duplicated as ad
hoc shell JSON-building). A no-manifest no-op under FR-003 MUST NOT create or
rewrite a stamp.
*Acceptance:* run `sync-goose-config --install` against a fixture repo
(a real git repo with one commit) and a fixture `$HOME`; assert
`gsp-installed.json` exists, parses as JSON, its `sha` equals the fixture
repo's `HEAD`, its `date` parses as ISO 8601, and its `files` array
equals the fixture manifest's lines exactly. Run `--install` a second
time with no repo changes; assert the stamp's `date` advances (it is
rewritten every run, not only on first install) while `sha` is
unchanged.

### 4.3 Full install coverage and backup

| ID | Requirement |
|---|---|
| **FR-003** | `--install` copies every manifest file, not just recipes. |
| **FR-004** | A differing previous copy is backed up before overwrite. |

**FR-003.** `sync-goose-config --install` additionally installs every
path in `install-manifest.txt` (§4.1) to its mapped destination (§4.1),
using the stated mode, for any destination that is missing or whose
content differs from the repo's copy (byte comparison — these are
scripts and one JSON data file, not semver-tagged recipes, so FR-024's
version comparison does not apply here). A missing or unreadable
`install-manifest.txt` is a no-op for this manifest-copy step; it does not
make `--install` non-zero. `GSP_INSTALL_HOME`, defaulting to `$HOME`, sets
the manifest destination root for fixtures; it MUST be used for every
manifest destination and the default stamp path, so a fixture never
writes to real `~/.local`. This is additive to the existing recipe/
`config.yaml`/`permission.yaml` copy (FR-025, unchanged, §0.2): both run
in the same `--install` invocation.
*Acceptance:* fixture repo manifest naming `bin/gsp` and one
`libexec/` entry, fixture `$HOME/.local` empty; run `--install`; assert
both destinations exist with content identical to the repo copies and
the correct mode (755 for both in this fixture). A second fixture seeds
one destination already present and byte-identical; assert it is left
with the same mtime (no gratuitous rewrite) while the missing one is
still created. A third fixture includes a `.json` manifest entry; assert
its installed mode is 644. A fixture without a readable manifest exits
zero and leaves its `GSP_INSTALL_HOME` tree and default stamp path
unchanged; repeat it with `GSP_INSTALLED_STAMP` outside that tree and
assert that override path is also unchanged.

**FR-004.** Before `--install` overwrites a manifest destination whose
existing content differs from the repo's copy, it copies the existing
destination to `<destination>.bak.<run-timestamp>`, where
`<run-timestamp>` (`date +%Y%m%d_%H%M%S`) is computed once per
`--install` invocation and shared across every file it backs up in that
run. Existing `.bak.*` files are never removed or overwritten by this
step (consistent with the hand-made `.bak.<date>_<tag>` files already
present under `~/.local/libexec`, §2).
*Acceptance:* fixture destination pre-populated with content that
differs from the repo copy; run `--install`; assert a
`<destination>.bak.<timestamp>` file exists with the ORIGINAL (pre-run)
content, the live destination now matches the repo copy, and a second
`--install` run (now in sync) creates no new `.bak.*` file. A second
fixture with two differing destinations asserts both backups share the
identical timestamp suffix.

### 4.4 `--check` reports manifest drift too

| ID | Requirement |
|---|---|
| **FR-005** | `--check` also compares the manifest; lists differences. |

**FR-005.** `sync-goose-config --check` additionally compares every
`install-manifest.txt` entry's repo copy against its installed
destination (missing-destination or content-differs, same comparison
FR-003 uses) and prints one line per differing or missing file, in the
form `<repo-relative-path>\tmissing` or
`<repo-relative-path>\tcontent-differs`. A missing or unreadable
manifest is a no-op for this comparison. The manifest comparison MUST
run and print its rows before the existing installed-recipes guard, so
fresh-install drift is visible.
The command's exit code is non-zero when EITHER this manifest comparison
OR the existing recipe comparison (FR-024, unchanged) reports drift, and
zero only when both report none. This is additive to FR-024's existing
TSV rows and summary lines, which are unchanged in format and meaning
(§0.1).
*Acceptance:* fixture repo/installed pair with recipes in sync but one
manifest file (e.g. `bin/gsp`) missing from the fixture installed tree;
assert `--check` exits non-zero and its output contains a
`bin/gsp\tmissing` line. A second fixture with recipes AND the manifest
both in sync asserts exit 0 and no manifest-drift lines. A third fixture with
recipes out of sync but the manifest in sync asserts non-zero exit
(FR-024 alone still governs it) with no manifest-drift lines present. A
fresh-install fixture with no installed recipes and a missing manifest
destination prints its manifest-drift row before the recipe guard. A
fixture without a readable manifest preserves FR-024's existing result.

### 4.5 Drift signal at `gsp` command start

| ID | Requirement |
|---|---|
| **FR-006** | `gsp-drift check`: one line, cached, bounded, best-effort. |
| **FR-007** | `bin/gsp` prints it once at command start; env opt-out. |

**FR-006.** `libexec/gsp-drift check --repo <dir> --stamp <path> --cache
<path> [--max-age-hours 24] [--fetch-timeout 5]` prints at most one line
to stdout and always exits 0 (best-effort; §0 of this unit and the
existing `circuit()`/`calibration()` convention, §2, agree this class of
signal must never be able to fail a caller). Behaviour:
1. `--repo` not a directory, or not a git working tree: print nothing.
2. `--stamp` missing, unreadable, invalid JSON, or without a `sha` key:
   print nothing.
3. Read `--cache` (JSON: `origin_sha`, `fetched_at` epoch seconds) if
   present. When absent, or `fetched_at` is older than
   `--max-age-hours` hours before now, attempt `git -C <repo> fetch
   origin main -q` bounded by `--fetch-timeout` seconds (a Python
   subprocess timeout, not reliance on an external `timeout` binary); on
   success, resolve `git -C <repo> rev-parse origin/main` and rewrite
   `--cache` with the fresh `origin_sha` and current `fetched_at`. On
   fetch failure or timeout, keep using the existing cached `origin_sha`
   if one exists; if none exists, print nothing and exit 0.
4. Compare the stamp's `sha` to the resolved `origin_sha` (fresh or
   cached). Print nothing when they are equal or when `origin/main` is an
   ancestor of the stamp (`git merge-base --is-ancestor origin/main <sha>`).
   Otherwise print exactly one line naming both as short (7-char) shas and
   instructing the absolute path of `sync-goose-config` in `--repo`
   (e.g. `<repo>/sync-goose-config --install`), not the bare command
   name, which issue #191 found is absent from `PATH`. The bounded fetch
   applies to every `gsp` command that invokes this check, including
   local-only ones; that cost is accepted to keep the command-start
   signal uniform.
5. Gate the merged-PR lookup on item 3's own staleness test: read `--cache`'s
   `merged_entries`/`merged_checked_at`; when the latter is absent or stale
   (same `--max-age-hours` bound), attempt a bounded `gh pr list --state merged
   --json number,baseRefName,mergedAt,mergeCommit --limit 50`, bounded by
   `--fetch-timeout` like item 3, and rewrite both fields, keeping any existing
   `merged_entries` on failure. Otherwise reuse the cache, no `gh` call. For
   each entry in `merged_entries` merged within the last 7 days (this unit's one
   look-back bound, issue #210) whose `mergeCommit` is not an ancestor of
   `origin/main` in `--repo`, print `MERGED BUT NOT LANDED: #<n> went into
   <baseRefName>, which is not on origin/main`. No entries, or no match, is a
   silent no-op, this check's own best-effort contract (§2).
*Acceptance (no network, no stubbed `git` — real local fixture repos):*
build a bare "origin" repo and a clone "repo" of it with one commit A.
(a) Stamp sha = A, empty cache: run `check`; assert no output and the
cache now holds `origin_sha=A`. (b) Push commit B to the bare origin
(the clone has not fetched it); re-run `check` immediately (cache <
`--max-age-hours` old): assert STILL no output and the cache's
`origin_sha` is STILL A (the cached fetch was not repeated). (c)
Rewrite the cache's `fetched_at` to 25 hours in the past; re-run
`check`: assert exactly one non-empty line, containing both `A`'s and
`B`'s short shas, and the cache now holds `origin_sha=B`. (d) Stamp sha
is a descendant of the fixture's `origin/main`; assert no output. (e) A
fixture `--repo` pointing at a directory with a non-routable `origin`
remote (`10.255.255.1`) and `--fetch-timeout 1`; assert `check` returns
within a few seconds (proving the bound, not the OS's own multi-minute
TCP timeout), prints nothing (no prior cache), and exits 0. (f) `--repo`
pointing at a non-existent directory, and separately a missing `--stamp`: both
print nothing and exit 0. (g) A stubbed `gh` on `PATH` returning one PR merged 1
hour ago whose `mergeCommit` is a fixture commit NOT an ancestor of the fixture
`origin/main`: assert `check` prints the exact `MERGED BUT NOT LANDED` line; a
second entry merged 8 days ago, and a third, an ancestor, are excluded; a
failing or missing `gh` stub leaves `check`'s other output and exit 0
unaffected. An immediate same-window re-run, with `gh` stubbed to fail the test
if invoked, still prints the identical line from the cached `merged_entries`.

**FR-007.** Immediately after `bin/gsp:2141`'s existing
`note "starting command '$cmd' (pid $$)"`, when
`${GSP_NO_DRIFT_CHECK:-0} != 1`, `bin/gsp` resolves `gsp-drift` via the
same two-location convention `gsp-circuit`/`gsp-calibration` use
(`${GSP_DRIFT:-}`, then `"${GSP_LIBEXEC_DIR:-/nonexistent}/gsp-drift"`,
then `"$HOME/.local/libexec/gsp-drift"`) and, if resolved, calls it with
`--repo "${GSP_GOOSE_CONFIG_REPO:-$HOME/work/goose-config}"`
`--stamp "${GSP_INSTALLED_STAMP:-$HOME/.local/libexec/gsp-installed.json}"`
`--cache "$CACHE/drift-check.json"`, capturing stdout. A non-empty
result is passed to `note` verbatim, exactly once. Any failure — missing
helper, non-zero exit, any stderr — is swallowed (`|| true` on the whole
call) and produces no banner line; `GSP_NO_DRIFT_CHECK=1` skips the
resolution and the call entirely (zero cost, not merely zero output).
Neither path changes `$cmd`'s own exit code.
*Acceptance:* fixture `HOME`, fixture goose-config repo (real git, two
commits reachable as `origin/main` vs. the fixture stamp's recorded
sha), `goose`/`gh` stubbed to fail the test if invoked (the banner must
never call either), and an empty `$CACHE/incidents.log` so the command
itself exits 0; run `bash "$repo/bin/gsp" incidents` — local-log only,
so it never reaches `gh`/`goose` the way `status` does — with env
pointed at the fixtures; assert stderr contains exactly one `gsp: `
line matching the drift message format, in addition to the existing
"starting command" line. Re-run with
`GSP_NO_DRIFT_CHECK=1`; assert no drift line and (via a marker `gsp-drift`
shim that would fail the test if invoked) that the helper was never
called. Re-run with the stamp's sha equal to the fixture repo's
`origin/main`; assert no drift line. Re-run as `gsp status` with a
stubbed `gh pr list --state open` returning one PR and FR-006's
acceptance case (g) merged-not-landed stub; assert the status output's
first line is the `MERGED BUT NOT LANDED` line, printed before the PR
listing, and that `GSP_NO_DRIFT_CHECK=1` suppresses it there too.

### 4.6 Documentation: the post-merge step

| ID | Requirement |
|---|---|
| **FR-008** | README/INSTALL.md state the post-merge install step. |

**FR-008.** `INSTALL.md`'s install commands (currently `INSTALL.md:22-31`)
are rewritten to be generated from, or asserted to match exactly,
`install-manifest.txt` (§4.1) — same files, same `-Dm755`/`-Dm644` modes,
same destinations, `~/.local/bin`, `~/.local/libexec`,
`~/.claude/skills` (v1.0.7, ENS-GSP-SKILL-001 FR-017) and
`~/.config/goose/recipes` (v1.0.8, ENS-GSP-SPECQ-001 FR-008) alike — so
the two cannot silently diverge the way
`INSTALL.md` and the live `libexec/` directory already have (§2).
`INSTALL.md` and `README.md` each state, near their existing install
documentation, that after a goose-config PR merges,
`sync-goose-config --install` is the next step, as part of this project's
own merge flow (README.md's established style is a dated `##` section per
change, per its existing
entries; this unit's addition follows that convention).
*Acceptance:* parse `INSTALL.md`'s fenced `install -Dm...` block
(destination + mode per line) and `install-manifest.txt`'s mapping
(§4.1); assert the two sets are identical. Grep `INSTALL.md` and
`README.md` each for a line containing `sync-goose-config --install`
within 5 lines of a `merg` (merge/merging/merged) occurrence; assert
both files match.

### 4.7 Install covers everything the export takes (v1.0.5)

| ID | Requirement |
|---|---|
| **FR-009** | `--install` writes back every file the export reads. |

**FR-009.** The export direction (no flag) copies five things from
`~/.config/goose` into the repository: `README.md`, `config.yaml`,
`permission.yaml`, `custom_providers/dashscope.json` and `recipes/`.
`--install` wrote back only the last three, so an installed `README.md`
or `custom_providers/dashscope.json` stayed at whatever copy was last
placed by hand, and the next plain sync staged that stale copy over
merged work — issue #24's failure, reached through a file #24's fix did
not cover. Observed 2026-10-07: the installed `README.md` was
byte-identical to commit `68fd996` (2026-09-23), and a plain sync staged
a 176-line deletion of merged README content, including this unit's own
FR-008 section.
`--install` MUST also install `README.md` and
`custom_providers/dashscope.json` from the repository into
`~/.config/goose`, mode 644, backing up a differing previous copy first
exactly as FR-004 does for manifest files. The set of files the export
reads and the set `--install` writes MUST be identical, so a file cannot
be added to one direction alone.
*Acceptance:* in a fixture `$HOME` whose installed `README.md` and
`custom_providers/dashscope.json` differ from the repository's, run
`--install`, then a plain sync; assert the sync stages no change to
either file and each differing previous copy was backed up. Add a sixth
top-level file to the fixture's `~/.config/goose` export set the way the
implementation defines it, and assert `--install` then writes it too.

### 4.8 Stacked-PR marking and `ready` refusal (v1.0.10)

| ID | Requirement |
|---|---|
| **FR-010** | A PR opened against a non-integration base says so in its body. |
| **FR-011** | `gsp ready` refuses a stacked PR once its base PR has merged. |

**FR-010.** When a lane opens a PR whose base is not `main` (or
`$GSP_SPEC_BASE`) and `gh pr list --head <base> --state open --json number`
finds an open PR for that base, the composer appends: `STACKED on #<base-pr>:
merge that first; this PR must target <integration-branch> before it is merged`.
No open base PR, no line; a PR based on the integration branch is unaffected.
*Acceptance:* fixture: open a PR with base `notmain`, itself the head
of open PR #5; assert the new PR's body contains the exact line naming
`#5` and `main`. A PR based on `main` carries no such line.

**FR-011.** `gsp ready <pr>` additionally refuses, exit 7, when `<pr>`'s
base is not the integration branch and that base's own PR has merged,
printing exactly `gh pr edit <pr> --base <integration-branch>` as the
fix. This reuses FR-010's own base-PR lookup; no new state is stored.
*Acceptance:* fixture: PR #7 based on `notmain`, whose own PR #5 is
`MERGED`; run `gsp ready 7`; assert exit 7 and stderr contains exactly
`gh pr edit 7 --base main`. A fixture where #5 is open leaves `ready 7`
unaffected.

## 5. Non-goals

No auto-install on merge or on any `gsp` invocation — the banner (FR-007)
only informs; a human still runs `sync-goose-config --install` (issue #65's
own non-goal). No reconciliation of what recipes are CURRENTLY installed
on any one host beyond what a corrected `install` run performs — issue
#24's own reconciliation is explicitly out of scope. No change to
FR-024's recipe version-comparison algorithm, its TSV row format, or its
exit semantics (§0.1). No change to the existing recipe/`config.yaml`/
`permission.yaml` install path's lack of backup (§0.2). No change to
ENS-GSP-CALIB-001's or ENS-GSP-TELE-001's own specification text, though
this unit's manifest now installs `gsp-calibration`, which those units'
code already required. No TTL/refresh machinery beyond the one 24-hour
cached fetch FR-006 defines — no background daemon, no second cache
layer. No network call beyond the one bounded `git fetch` and, since
v1.0.10, the one bounded `gh pr list`. No change to
`agabuza/ensans-storefront` or ENS-WORKFLOW-001 (constitution H-06). No
PR state, label, or refusal condition beyond FR-011's one case; FR-010
touches only the body text a lane's own composer writes, never a
hand-opened PR or any other PR-lifecycle policy (Skeptic ask
c0e2fbe6e534, point 1: narrowed, not deferred — OD-GSP-INSTALL-001-002).

## 6. Success metric

**Primary metric** (issue #65's own framing): days between a
goose-config PR merging and that merge's code running in the installed
`gsp`.

**Baseline** (verified live, §2, 2026-10-05): PR #52 merged
2026-10-01T07:10:45Z; the installed `~/.local/bin/gsp` still predates it
(mtime 2026-09-30 22:25:52+02:00) — **>= 4 days and counting**, matching
issue #65 exactly.

**Target** (issue #65's own number, stated in the issue, not proposed
here — no OD required, §0): **<= 1 day**.

**Re-measure command** (issue #65's own command, verbatim, run any time
after this unit is installed; no network beyond the `git`/`gh` calls it
already makes):

    diff <(git -C ~/work/goose-config show origin/main:bin/gsp) \
      ~/.local/bin/gsp && echo in-sync
    gh pr list -R agabuza/goose-config --state merged \
      --json number,mergedAt

Once FR-002's stamp exists, the same comparison is also readable without
a content diff: `jq -r '.sha,.date' ~/.local/libexec/gsp-installed.json`
against the same `gh pr list` output — offered here as a faster
equivalent read, not a replacement for the command of record above.

## 7. Acceptance

This specification is satisfied when:

1. Every requirement in §4 has a corresponding case in `tests/run` (via
   a new `tests/install`, sourced the same way as `hardening`,
   `telemetry` and `calibration`) exercising the acceptance criterion
   stated above, using fixture git repos, a fixture `$HOME`, and stubbed
   `goose`/`gh` — no network beyond the real local-fixture `git fetch`
   calls FR-006 itself requires, no live model call, no dependency on
   this host's real `$GSP_CACHE`, `~/.local`, or goose-config checkout.
2. `bash tests/run` exits 0.
3. Every recipe under `recipes/` still parses as YAML (unaffected — no
   recipe is touched by this unit).
4. No line added or modified by the implementing change exceeds 80
   columns.
5. No file's execute mode changes relative to `main` except where a
   requirement explicitly adds a new executable script
   (`libexec/gsp-drift`, new, 755).
6. No recipe's `version:` field needs bumping: this unit touches no file
   under `recipes/`.
7. The PR carries no secret, key or token, and `.gitignore` is unchanged
   or only extended, never narrowed.
8. FR-024's recipe-drift comparison, exit semantics, and TSV row format
   are byte-for-byte unchanged in behaviour (§0.1, §5) — proven by the
   existing `tests/hardening` FR-024 cases still passing unmodified.
9. The manifest lists `libexec/gsp-calibration`, and the implementing PR
   does not merge before ENS-GSP-CALIB-001's code lands (FR-001).
10. This specification PR itself is never self-merged (constitution H-05).
11. FR-009: a plain sync after `--install` stages nothing for any file
    in the shared export/install list.

**History:** see specs/changes/, newest v1.0.11
