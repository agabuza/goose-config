# GSP Structured Review Verdicts — Shared `response.json_schema`

**Specification ID:** ENS-GSP-VERD-001
**Status:** `Proposed` — binds drafting nothing: building the implementing PR
MAY begin once this specification reaches Ready, per the owner's standing
2026-10-01 instruction not to wait on merge for the high-impact backlog.
OD-GSP-VERD-001-001 was accepted on 2026-10-19 and no longer holds merge of
that PR; merge itself remains the owner's under constitution H-05.
**Version:** 1.0.8
**Map:** A shared JSON verdict schema for review roles.

## 0. Open questions

### 0.1 `spec-verify`'s `verdict` field: shared enum, or keep CLEAN/DRIFT?

Recorded in `decisions/OD-GSP-VERD-001-001.md`, accepted 2026-10-19: the
record's own interim default stands unchanged, so FR-007 is unaffected.

### 0.2 Other open questions, not raised to an owner decision

- **The exact JSONL event shape of `goose run --output-format json`** (FR-009)
  is not knowable from documentation alone (§2) and this specification does
  not guess at it. The implementing PR's first integration against the real,
  installed `goose` records one fixture invocation and commits it under
  `tests/verdicts`' fixtures; the unwrap logic is written and tested against
  that recorded shape, never invented ahead of it.
- **Whether `recipes/pr-fix.yaml` or `recipes/spec-author.yaml` adopt this
  same schema** (the former's `taken`/`refused`/`accepted`/`owner` round-
  comment disposition, the latter's `NEEDS_FRONTIER` decision packet) is left
  to a future unit (§5 non-goals). Nothing here blocks it; nothing here
  requires it.
- **The exact numeral each touched recipe's `version:` bumps to** is left to
  the implementing PR, per constitution H-03 — this
  specification requires only that each one strictly increases.

## 1. Purpose

A review round's verdict — the one fact every loop driver, every cap, every
"is this PR done" check in `bin/gsp` depends on — is scraped from the
model's free-text markdown with `grep -qE '^[[:space:]]*`?READY'` (seven call
sites, enumerated in §2) and a second regex, `is_decide()`, matched against
whatever word the model happened to write after "## Verdict". Nothing
validates the model actually produced a verdict line at all: the one guard
that exists (`bin/gsp:lane_config_dir`) checks for the *heading* `## Verdict`, not for a
non-empty line under it, so a round whose body is blank after that heading is
written to disk, read back by every grep above, and is **indistinguishable
from a round that is still working through real findings** — neither state
raises an incident, and both simply fail to match `READY`, so the loop just
tries again or reports "budget spent without READY" exactly as it would for
a legitimate disagreement. Issue #28's own framing of this — "the retro's
empty answer was classified ok for weeks" — is not a single pinned line in
this repository (§2); it is this exact failure class, happening somewhere a
human was not watching closely enough to notice the difference. The owner's
2026-10-01 snapshot (issue #48) states the resulting baseline directly: 0% of
review rounds produce a machine-readable verdict. Goose recipes already
support exactly the mechanism issue #28 proposes — `response.json_schema`,
validated and enforced by goose itself before the agent's run can end
(confirmed against the installed goose 1.47.0 in §2) — and no recipe in this
repository uses it yet.

## 2. Evidence

- **The exact grep the problem statement names is real, and it exists at
  seven call sites**: `bin/gsp:goose_run` (`define)`), `bin/gsp:goose_run` (`build)`),
  `bin/gsp:goose_run` (`specnew)`), `bin/gsp:goose_run` and `bin/gsp:goose_run` (`feature)`),
  `bin/gsp:decide_packet` (`specloop)`), `bin/gsp` (`loop)`) — all the identical
  `if grep -qE '^[[:space:]]*`?READY' "$ff"; then`. The first six have an
  `is_decide` check before this grep; `loop)` checks it afterwards.
  `pr-review` and `spec-review` share every one of these consumers:
  `specreview)` (`bin/gsp`) is a thin wrapper that `exec`s into
  the same `review)` block pr-review uses, with
  `GSP_REVIEW_RECIPE=spec-review`.
- **`is_decide()`'s own comment documents a prior prose-matching failure**
  (`bin/gsp`): "Matching the word anywhere misfired on findings that
  quote a register state such as 'DECIDED' (ensans #139 round 1 stopped with
  its budget unspent)." The fragility issue #28 complains about has already
  cost one full round on a real PR, by this file's own account, for a
  near-miss of the exact failure class the problem statement describes.
- **The empty-verdict gap, precisely**: the `review)` block's own die-guard
  (`bin/gsp:lane_config_dir`: `if ! grep -q '## Verdict' "$tmp"; then ... die ...`) only
  checks for the `## Verdict` *heading* — a round whose model output is
  `## Verdict\n\n## Findings\n...` (heading present, body blank) passes this
  guard, is written to `$out`, and is read back by `last_verdict()`
  (`bin/gsp:quota_lane_gate`), whose own `awk` finds no non-blank line and returns an
  empty string — silently, with no incident. Every downstream
  `grep -qE '^[[:space:]]*`?READY'` call site then behaves exactly as it
  would for a legitimate, substantive `ISSUES: n` round: it is not READY, so
  the loop proceeds to another round or reports the cap spent — the empty
  case and the "still has real findings" case are **operationally
  identical** to every consumer. This is the mechanism issue #28's "retro's
  empty answer... classified ok" line is almost certainly pointing at; no
  file in this repository names that exact incident verbatim (`grep -rn
  "classified ok\|empty answer" .` finds nothing), so it is reported here as
  a reproducible failure class, not a pinned historical line.
- **`spec-verify` has a different verdict vocabulary entirely**
  (`recipes/spec-verify.yaml:response`): `CLEAN` or `DRIFT: <n>`, with per-claim
  verdicts `MATCHES`/`DRIFTED`/`UNSUPPORTED`/`UNCHECKABLE`
  (`recipes/spec-verify.yaml:response`). Its one consumer, `specnew)` at
  `bin/gsp:goose_run`, only warns; the `verify)` block itself
  (`bin/gsp:goose_run`) runs the recipe and writes the output file with no
  verdict check of its own. §0.1 is this fact's direct consequence.
- **`gsp ready` persists nothing and is parsed by nothing.**
  `recipes/ready.yaml:response` defines a `Condition | Verdict | Evidence` table
  plus a `Report ready: YES`/`NO` line; the `ready)` block
  (`bin/gsp:post_review`) runs it via `goose_run ready ...` and streams the
  result straight to the terminal. No file is ever written, and no grep
  anywhere in `bin/gsp` or `recipes/*.yaml` matches "Report ready" — this
  recipe's output is 100% human-read today, not merely unreliable.
- **`NEEDS_FRONTIER` is not one of these four recipes' vocabulary.** It
  appears only in `recipes/spec-author.yaml:parameters`, as text that recipe emits
  as a decision packet; `grep -rn "NEEDS_FRONTIER" bin/gsp` returns nothing,
  and none of pr-review/spec-review/spec-verify/ready currently has any
  concept matching it.
- **`response.json_schema` is real, unused, and does exactly what issue #28
  needs.** `grep -rln "json_schema\|response\.schema\|output_schema" .`
  returns nothing anywhere in this repository — greenfield. The installed
  `goose` here is version 1.47.0; `goose run --help` lists
  `--output-format <FORMAT>` with possible values `text, json, stream-json`
  (default `text`). Goose's own recipe reference
  (`aaif-goose/goose:documentation/docs/guides/recipes/recipe-reference.md`,
  the exact document issue #28 cites, fetched 2026-10-01 at commit history
  current as of that date) confirms: `response.json_schema` makes goose
  "call a `final_output` tool with JSON matching your schema," validate it,
  and reject-and-retry internally on a schema mismatch — the model cannot
  finish the run with malformed structured output when this field is set.
  The companion guide (`session-recipes.md#structured-output-for-
  automation`) states the final validated JSON "appears as the last line of
  output for easy extraction," demonstrated with the *default* text output
  format (not `--output-format json`) — the extraction mechanism this unit
  relies on (§4.3) works without that flag; the flag is additional
  insurance, not a precondition (§4.2 FR-009).
- **The existing `goose_run` wrapper** (`bin/gsp:goose_run`) invokes `goose run
  --no-session --recipe "$recipe" ... 2>&1 | tee "$raw"` at two call sites
  (`bin/gsp`, 1143-1147) with no `--output-format` flag today; `$raw`'s
  full capture is unaffected by the narration-trimming `awk` further down
  the same pipeline (that `awk` only reshapes what prints to the terminal).
- **A partial "render from structure" precedent already exists.**
  `libexec/gsp-review-io`'s `split_findings()` (lines 48-68) regex-extracts
  `(title, body, path, line)` tuples from a markdown findings file, and
  `cmd_post()` (lines 71-97) re-renders a *new* markdown body from those
  tuples before posting to GitHub (inline comments where `path:line` is
  anchorable in the diff, an "orphan" block otherwise). This is the closest
  existing analogue to "post and state never disagree," but the "structure"
  it renders from is itself a regex slice of markdown text, not a parsed,
  schema-validated object — the exact gap this unit closes.
- **`libexec/gsp-case` (ENS-GSP-CONT-001, already merged on this branch)
  already derives a stable-id findings/decisions ledger by regex-parsing
  these same round files** (`libexec/gsp-case`, `parse_round()` at line
  119, `round_files()` globbing `pr%d-round*.md` at line 183). It is the
  direct, natural integration point for this unit's structured per-round
  output (§4.4 FR-017) — not a document this unit edits (per the standing
  instruction against modifying an earlier unit's specification), but code
  this unit may extend.
- **`tests/` is a flat directory, not nested.** `tests/continuity`,
  `tests/hardening`, `tests/telemetry` are plain files sourced by
  `tests/run`, which stops at its first failure (`tests/run`); there is
  no `tests/continuity/` subdirectory. A new suite for this unit is one more
  flat file, `tests/verdicts`, sourced the same way.
- **A stripped verdict-schema recipe's prompt never states the envelope
  shape it still owes.** `_acp_strip_recipe` (`bin/gsp:_acp_strip_recipe`) and
  `_strip_response_recipe` (`bin/gsp:_strip_response_recipe`) remove each of the four recipes'
  `response:` key for a `claude-acp` rung (`bin/gsp`) — and since
  OD-GSP-SKILL-001-008 made Claude the first checker tried for every
  checking role, this stripped path is the default call shape, not a
  fallback. All four prompts lean on the removed schema alone:
  `recipes/pr-review.yaml:prompt`, `recipes/spec-review.yaml:prompt`,
  `recipes/spec-verify.yaml:prompt` and `recipes/ready.yaml:prompt` each read
  some form of "Populate the structured response — the schema
  [fixes/enforces] the shape" and say nothing further about what that
  shape is. Issue #251's own measurement, 2026-12-03, against a
  storefront spec PR: `claude-acp`/`claude-opus-5[1m]` returned a
  well-formed fenced JSON verdict on 6 of 6 attempts, missing only
  `schema_version`; `libexec/gsp-verdict`'s own message ("missing
  required key 'schema_version'", gsp-verdict:65) rejected each one,
  every rung failed, and a finished review carrying six blocking
  findings was discarded. FR-011 did exactly what it is specified to
  do — halting on an invalid envelope — against a model that would have
  passed with one more sentence telling it the shape.
- **The Skeptic already carries a standing shape block, and copying it
  verbatim would need four of them.** `recipes/skeptic.yaml:prompt`'s
  "## The shape of your answer" section (ENS-GSP-SKEPTIC-001 FR-033 /
  OD-GSP-SKEPTIC-001-033 item 2) is one hand-written, in-prompt
  statement of the shape, present unconditionally — it costs the
  Skeptic nothing extra because it has exactly one recipe to maintain.
  These four recipes already embed FR-001's canonical shape in full, as
  their own `response.json_schema`, and FR-001's own acceptance test
  already diffs each recipe's copy against
  `recipes/schemas/review-response.schema.json` to catch hand-edit skew
  between them. A fifth, sixth, seventh and eighth hand-written prose
  copy of the same shape — one per recipe's prompt — would be a second
  kind of copy with no test watching it at all, which is the exact
  drift class issue #251 names. §4.2's new FR-018 takes the slimmer
  path instead: generate the statement once, inside
  `_strip_response_recipe` itself, directly from the one canonical
  schema file, at the moment the copy with no embedded schema is made —
  never a fifth prose copy for anyone to hand-edit out of sync.
- **Baseline, named directly by the owner's own overnight plan** (issue #48,
  "🌙 Overnight run plan" comment): Unit C "structured verdicts" (#28),
  primary metric "rounds with machine-readable verdict 0% → 100%". The 0%
  figure is not a measurement artifact to reproduce — no recipe anywhere
  uses `response.json_schema` yet (confirmed above), so it is exactly 0 by
  construction, over any window.
- **Severity is the reviewer's free judgement today, and it moves between
  attempts at the same head.** In September, 59% of 176 findings across
  eleven spec PRs were rated `MAJOR` and 37% were record-keeping; on #259
  the same model rated one comment `MAJOR`, then `MINOR` twice (R5 problem
  statement). Severity decides the round-budget `- DECIDE` packet (FR-005,
  FR-006) and `mismatch()`'s `verdict-inconsistent` incident (FR-012), so
  this variance is already paid in rounds, not merely in reviewer prose.
- **One file, read once per run, handed to many recipes as a prompt param is
  already live, not new architecture.** `prose_rule_text()`
  (`bin/gsp:goose_run`) reads `recipes/PROSE_RULE.md` once per process;
  `goose_run` appends it as a `prose_rule` param at one call site
  (`bin/gsp:_verdict_shape_block`), gated by the `PROSE_RECIPES` allowlist
  (`bin/gsp:prose_recipe`) and `prose_recipe()` (`bin/gsp:prose_recipe`).
  `PROSE_RECIPES` already names `pr-review`, `spec-review`,
  `pr-review-amendment` and `spec-review-amendment` among ten writing
  roles — this unit's rubric load is the identical pattern, narrowed to its
  own four-recipe allowlist, not `PROSE_RECIPES` itself (§4.5 FR-019).
- **`gsp-review-io` already resolves a `file`/`line` citation against the
  reviewed head, mechanically and locally.** `diff_lines()`
  (`libexec/gsp-review-io:gh`) builds, per file, the new-side line numbers
  `gh pr diff` actually shows; `cmd_post()`'s `ln in anchorable.get(f, ())`
  test (line ~153) splits `findings[]` into inline-anchored and orphan
  groups on exactly that resolution. No second, independent
  citation-resolution path is needed to satisfy "gsp checks the citation
  mechanically" (§4.5 FR-022 reuses this routine rather than duplicating
  it).
- **`recipes/pr-review.yaml`'s own current SEVERITY block already lists a
  house-rule breach as a `MAJOR` example**, not the top severity: "a wrong
  result a later reader or maintainer will act on (… a house-rule breach)".
  This is the exact classification this unit's constitution-MUST-is-top-
  severity rule (§4.5 FR-020) raises to `BLOCKER`.
- **The severity vocabulary is already closed by an earlier unit.**
  ENS-GSP-SPECQ-001 FR-014 ("No new severity class, no budget change, no
  shape change") already binds `recipes/spec-review.yaml`'s
  `response.json_schema` byte-identical, its `severity` enum included; this
  unit's own FR-002 enum (§4.1) is the same five values for `pr-review`.
  Neither is reopened here (§4.5, §5).

## 3. Scope

In scope: `recipes/pr-review.yaml`, `recipes/spec-review.yaml`,
`recipes/spec-verify.yaml`, `recipes/ready.yaml`; a new canonical schema
document; a new `libexec/gsp-verdict` module (extraction, validation,
rendering) with `tests/verdicts`; the `bin/gsp` call sites enumerated in §2
and §4.3; `bin/gsp`'s `_strip_response_recipe`, extended per FR-018;
`libexec/gsp-review-io`'s `cmd_post`/`cmd_fetch`/`split_findings`;
`libexec/gsp-case`'s `build()` (additive only — see §4.4, FR-017); a new
`recipes/SEVERITY_RUBRIC.md`; `bin/gsp`'s new `SEVERITY_RECIPES` allowlist,
`severity_recipe()` and `severity_rubric_text()` (§4.5); `recipes/pr-review.
yaml`, `recipes/spec-review.yaml`, `recipes/pr-review-amendment.yaml` and
`recipes/spec-review-amendment.yaml`'s own hand-written SEVERITY prose
blocks (replaced by the shared param); `libexec/gsp-review-io`'s
`diff_lines()`, extracted into a function `libexec/gsp-verdict` also calls;
`recipes/schemas/review-response.schema.json`'s `finding` `$defs` (one new
optional field, FR-022). The gate
is `bash tests/run` (constitution H-01); every recipe this change touches
bumps its own `version:`; no line added or modified exceeds 80 columns; new
parsing/rendering logic is Python under `libexec/`, tested under
`tests/verdicts`, following `tests/continuity`'s fixture style exactly (local
`gh`/`goose` shims, no network, no live model call).

Out of scope is listed in full in §5.

## 4. Requirements

### 4.1 The shared schema

| ID | Requirement |
|---|---|
| **FR-001** | One canonical JSON Schema; every recipe's copy matches it. |
| **FR-002** | `findings[]` item shape and severity enum. |
| **FR-003** | `decisions[]` item shape (OWNER items). |
| **FR-004** | `coverage[]` item shape, shared across three different uses. |

**FR-001.** A single JSON Schema document,
`recipes/schemas/review-response.schema.json`, is the canonical source for
the top-level envelope:

    {
      "type": "object",
      "required": ["schema_version", "verdict", "blocking_count",
                   "findings", "decisions", "coverage"],
      "properties": {
        "schema_version": {"type": "string", "const": "1.0"},
        "verdict": {"type": "string",
          "enum": ["READY", "NOT READY", "READY - DECIDE",
                   "NOT READY - DECIDE", "NEEDS_FRONTIER"]},
        "blocking_count": {"type": "integer", "minimum": 0},
        "findings": {"type": "array", "items": {"$ref": "#/$defs/finding"}},
        "decisions": {"type": "array", "items": {"$ref": "#/$defs/decision"}},
        "coverage": {"type": "array", "items": {"$ref": "#/$defs/coverage"}}
      }
    }

Because a Goose recipe's `response.json_schema` is static YAML data with no
include/`$ref`-to-another-file mechanism (confirmed in §2 — the recipe
reference shows the schema inlined literally under `response:`), the literal
object under each of the four recipes' `response: json_schema:` key is a
**copy** of this canonical document (with `$defs` inlined, since each file
stands alone). `NEEDS_FRONTIER` is part of the enum for schema consistency
with `recipes/spec-author.yaml`'s existing, separate convention (§2); none of
these four recipes derives or emits it (§5). `blocking_count` is required,
equals the number of BLOCKER/MAJOR findings, and `render` derives `ISSUES:
<n>` from it for human output, preserving the existing count without making it
an enum. `NOT READY - DECIDE` is the round-budget form, and the only
DECIDE form a recipe emits: ENS-WORKFLOW-001 §2.3 appends ` - DECIDE`
only when a BLOCKER or MAJOR survives, so a READY verdict never carries
it and no recipe under this unit emits `READY - DECIDE` (FR-005). That
string stays in the enum for one reason only — a round written before the
2026-10-18 §4.3 fix can carry it, and FR-014 reads it back as READY.
FR-012 exempts `NOT READY - DECIDE` alone.
*Acceptance:* a unit test loads the canonical schema and each of the four
recipes' embedded `response.json_schema` block (parsed out of the YAML) and
asserts they are structurally identical (same required keys, same enum
values, same `$defs`) — a drift between any recipe and the canonical copy
fails the test, catching the exact hand-edit skew this duplication invites.

**FR-002.** A `findings[]` item:

    {"id": "F1", "severity": "BLOCKER", "clause": "FR-009",
     "file": "bin/gsp", "line": 2503,
     "summary": "one sentence", "fix": "the smallest change"}

`severity` is one of `BLOCKER`/`MAJOR`/`MINOR`/`QUESTION`/`RECORD` — not
`OWNER`: an `OWNER` item is a `decisions[]` entry, not a finding, exactly as
ENS-GSP-CONT-001 FR-006 already splits them for the case file; this unit
does not reopen that split, only gives it a structured source. `file` and
`line` are both required (not nullable): the current recipes already
disqualify anything without a `path:line`
(`recipes/pr-review.yaml:parameters`, "anything without a `path:line`"), so splitting
the existing combined `**Where:** path:line` text into two typed fields
loses no case the policy already excludes. `id` is the round-local label
(`F1`, `F2`, ...) exactly as today's `### F<n>` numbering already produces —
not ENS-GSP-CONT-001's cross-round stable id, which FR-017 still derives
downstream, unchanged, from this per-round label.
*Acceptance:* a fixture pr-review JSON response with one BLOCKER and one
RECORD finding; a unit test asserts both round-trip through
`libexec/gsp-verdict render` (FR-013) into the same `### F<n> - SEVERITY -
title` / `**Where:** path:line` / `**Rule:**` / `**Fix:**` shape — four
fields, `**What:**` dropped per ENS-GSP-PROSE-001 FR-009 — byte-for-byte
compatible with how `libexec/gsp-case`'s `parse_round()` already reads that
shape back out.

**FR-003.** A `decisions[]` item:

    {"id": "D1", "question": "...", "options": ["merge as-is", "hold"],
     "default_taken": "merge as-is", "where": "`bin/gsp`"}

The problem statement's own shorthand lists `{id, question, options}`;
`default_taken` is added here because the current OWNER-finding format
already requires it ("the question, the options, the default the PR took,"
`recipes/pr-review.yaml:parameters`) — dropping it from the structured form would be
a regression this unit must not introduce, not a simplification the problem
statement asked for. `where` carries the same `path:line` an OWNER finding
names today, matching ENS-GSP-CONT-001's existing `decisions[].where` field
exactly, so no translation layer is needed between this unit's JSON and the
case file's existing shape.
*Acceptance:* a fixture OWNER finding with two options and a stated default;
a unit test asserts the rendered markdown reproduces the three-line OWNER
format (question, options, default) verbatim.

**FR-004.** A `coverage[]` item:

    {"id": "C1", "claim": "...", "verdict": "MATCHES", "evidence":
     "path:line", "verified": true}

Three different existing shapes feed this one array, each using the subset
of fields it needs (`verdict` and `evidence` are optional per item; `claim`
and `id` are always required):
- `spec-verify`'s claim table (`recipes/spec-verify.yaml:response`): every field,
  `verdict` from the existing `MATCHES`/`DRIFTED`/`UNSUPPORTED`/
  `UNCHECKABLE` vocabulary (§0.1 — unchanged by this unit).
- `ready`'s three conditions (`recipes/ready.yaml:response`): `claim` is the
  condition text, `verdict` is `PASS`/`FAIL`/`UNCLEAR`
  (recipes/ready.yaml's own existing vocabulary, unchanged), `evidence` is
  the quoted line.
- `pr-review`/`spec-review`'s existing "## Coverage" and "## Not verified"
  bullets (recipes/pr-review.yaml's length-budget text: "Coverage at most 5
  one-line bullets... Not verified at most 3 lines"): `claim` is the bullet
  text, `verdict` and `evidence` are omitted, `verified` is `true` for a
  Coverage bullet and `false` for a Not-verified one — the one field this
  unit adds beyond the problem statement's shorthand, because folding two
  existing, differently-named sections into one array needs a way to tell
  them apart, and a boolean is the minimal structure that preserves both
  without inventing new category names.
*Acceptance:* a fixture spec-verify response with one `DRIFTED` claim, one
fixture ready response with one `FAIL` condition, and one fixture pr-review
response with two Coverage bullets and one Not-verified bullet; a unit test
asserts each renders back into its recipe's existing non-verdict section
headings and wording, unchanged from today's human-read format; FR-007's
shared-enum verdict line is the explicit spec-verify exception.

### 4.2 Recipe changes

| ID | Requirement |
|---|---|
| **FR-005** | `pr-review.yaml`: `response.json_schema`, prompt rewritten. |
| **FR-006** | `spec-review.yaml`: same treatment. |
| **FR-007** | `spec-verify.yaml`: same treatment, OD-GSP-VERD-001-001. |
| **FR-008** | `ready.yaml`: same treatment. |
| **FR-009** | `--output-format json`, used where goose supports it |
| **FR-018** | A stripped rung's prompt states the full envelope shape. |

**FR-005.** `recipes/pr-review.yaml` gains a `response: json_schema:` block
(FR-001's canonical schema, inlined) and its `version:` strictly increases.
The `prompt:`'s "Output exactly this shape" section (lines 212-227) is
rewritten to instruct the model to populate the schema's fields instead of
writing markdown headers — every existing **policy** sentence survives
unchanged (severity definitions at lines 146-158, the bundling rule at
160-162, OWNER-finding handling at 164-169, the round-budget `- DECIDE` rule
at 171-173, the length budget at 180-185): this unit changes the output
*channel*, never what is graded or how. The round-budget rule becomes
an instruction to set `verdict` to `NOT READY - DECIDE` on round `>= 3`
when one or more BLOCKER/MAJOR findings survive. When none survives the
verdict stays `READY` on every round, and the prompt forbids
`READY - DECIDE` outright: ENS-WORKFLOW-001 §2.3 appends ` - DECIDE`
only to a verdict a surviving BLOCKER or MAJOR makes the owner's, so a
READY verdict never carries the suffix — there is no decision to take.
It renders with the existing ` -
DECIDE` suffix; `blocking_count` preserves the existing `ISSUES: <count>`
prefix where applicable. Every surviving BLOCKER/MAJOR remains the
decision the owner has to make (`recipes/pr-review.yaml:parameters`).
*Acceptance:* `goose recipe validate recipes/pr-review.yaml` exits 0; a
fixture round-1 and round-3 response.json object are both run through
`libexec/gsp-verdict render` and the output preserves every heading a human
reviewer of this recipe's output relies on today (`## Verdict`,
`## Findings`, `## Coverage`, `## Not verified`).

**FR-006.** `recipes/spec-review.yaml` gets the identical treatment:
`response.json_schema`, prompt rewritten to populate fields (preserving
lines 80-134's policy content unchanged), `version:` increased.
*Acceptance:* identical to FR-005's, against spec-review fixtures.

**FR-007.** `recipes/spec-verify.yaml` gets `response.json_schema` and a
rewritten prompt (preserving the METHOD and claim-type rules at lines 39-76
unchanged). Per OD-GSP-VERD-001-001's interim default (§0.1), the model sets
`verdict` to `READY` when every claim's own verdict is `MATCHES`, `NOT READY`
otherwise (any `DRIFTED` or `UNSUPPORTED` claim); this shared enum replaces
only spec-verify's rendered verdict line, while its `## Claims` and `## Drift`
sections retain their existing wording. `coverage[]` carries every claim with
its own `MATCHES`/`DRIFTED`/`UNSUPPORTED`/`UNCHECKABLE` value unchanged, per
FR-004. `version:` increased.
*Acceptance:* a fixture with one `DRIFTED` claim asserts top-level
`verdict: "NOT READY"` and the claim's own `DRIFTED` value both appear in
the rendered output; a fixture with all `MATCHES` claims asserts `verdict:
"READY"`.

**FR-008.** `recipes/ready.yaml` gets `response.json_schema` and a rewritten
prompt (preserving the R1/R2/R3 conditions and their PASS/FAIL/UNCLEAR
grading at lines 37-60 unchanged, and the closing "Merging is the user's
call" line as a fixed trailing sentence in the rendered output, not a schema
field — it is not data, it is a standing disclaimer). `verdict` is `READY`
when the aggregate is `Report ready: YES`, `NOT READY` when `NO`; `coverage[]`
carries the three conditions per FR-004. `version:` increased.
*Acceptance:* a fixture with all three conditions `PASS` asserts `verdict:
"READY"`; a fixture with one `FAIL` asserts `verdict: "NOT READY"` and the
rendered output still ends with the fixed "Merging is the user's call
(section 5)" sentence.

**FR-009.** `goose_run` (`bin/gsp:goose_run`) gains a capability probe,
`goose_supports_output_format()` — checked once per process (cached), by
testing whether `goose run --help`'s output lists `--output-format` among
its flags (true for the installed 1.47.0 baseline, confirmed in §2). When
true, and only for an invocation of one of the four recipes in scope here,
`goose_run` passes `--output-format json` and captures stdout and stderr
**separately** (not merged via `2>&1` as today, bin/gsp:1137-1141/1143-1147).
It then makes `$raw` by appending stderr to stdout solely for `classify_out`
and the existing rung ladder; the pristine stdout capture remains the input
to FR-010, so diagnostics cannot corrupt its JSONL stream. When the probe is
false, or for any other recipe, invocation is unchanged (today's merged
`2>&1 | tee "$raw"`). Either way, FR-010's extraction step is the single
place that locates the schema's JSON object in its designated capture —
`--output-format json` is additional insurance per the problem statement's
own "where supported" phrasing, never a precondition for FR-010 to work
(§2's documented text-mode example already demonstrates extraction without
it).
*Acceptance:* a stub `goose` binary whose `--help` lists `--output-format`
and a second stub whose `--help` does not; a unit test asserts the former's
invocation includes `--output-format json` with separated stdout/stderr
capture and the latter's does not, with the surrounding retry/fallback
behaviour (classify_out, rung iteration) identical in both cases — this
unit changes capture, never the ladder.

**FR-018.** When `_strip_response_recipe` (`bin/gsp:_strip_response_recipe`) produces the
`claude-acp` copy of one of the four recipes in scope, it appends one
new section to that copy's `prompt:` block — safe to extend this way
because `prompt:` is already the last top-level key in all four recipe
files today (§2), so appended lines only extend the same YAML block
scalar further, exactly as `recipes/skeptic.yaml`'s own shape block
extends its prompt. The appended section states, in prose, every one
of FR-001's required keys at every level — the six envelope keys,
`schema_version`'s required literal `"1.0"`, and each of
`finding`/`decision`/`coverage`'s own required keys — generated at
strip time directly from `recipes/schemas/review-response.schema.json`
(the file FR-001 names canonical), never typed a second time by hand
into any recipe file. Because FR-001's envelope is identical across
all four recipes, one generated block serves all four; this adds no
second hand-maintained copy of the shape and needs no drift test of
its own, unlike the per-recipe prose copy §2 weighs and rejects. The
four recipes' own prompts (FR-005 through FR-008) are unchanged: when
the schema is not stripped, goose's own `response.json_schema`
enforcement already makes the shape unambiguous (§1), so this section
exists only in the copy `_strip_response_recipe` writes, never in the
recipe file itself.
*Acceptance:* a fixture recipe whose `response:` block spans the
`finding`/`decision`/`coverage` `$defs` (the real shape, not a
simplified one) is run through `_strip_response_recipe`; the stripped
copy's `prompt:` names every required key FR-001's schema requires at
every level, by exact string match, and the copy still carries no
`response:` key. A second assertion runs this for pr-review,
spec-review, spec-verify and ready and asserts the four generated
blocks are identical to each other, since FR-001's envelope is one
shared shape.

### 4.3 Capture, validate, decide

| ID | Requirement |
|---|---|
| **FR-010** | Extract the schema'd JSON object from captured output. |
| **FR-011** | Invalid/missing JSON: `verdict-invalid` incident, then halt. |
| **FR-012** | `verdict`/findings mismatch: advisory incident, never a halt |
| **FR-013** | Render the human-readable `.md` FROM the `.json`. |
| **FR-014** | Every verdict-reading call site reads JSON first, `.md` second. |
| **FR-015** | `gsp ready` persists its output; today it writes nothing. |

**FR-010.** `libexec/gsp-verdict extract <raw-output-file>` scans the
captured output (FR-009's separated stdout in JSON-output-format mode, or
the merged capture in text mode) and returns the **last line that parses as
a JSON object conforming to FR-001's schema, including its `verdict` and
`blocking_count` — not a blind `tail -n 1`, which the docs' worked example
uses
only because its demonstration has nothing else trailing the final line;
this unit's capture can have narration before and, rarely, trailing blank
lines after, so scanning from the end for the first line that parses and
matches the shape is the more robust of the two documented-safe approaches
without inventing an unverified one. In `--output-format json` mode (FR-009),
if that line is itself already the schema's object, it is used directly; if
it is a wrapped event whose own `content`/`text` field is a JSON string
matching the schema, that string is parsed and used instead — the exact
choice between these two is resolved empirically against the fixture §0.2
names, not guessed here.
*Acceptance:* a fixture raw-output file with narration, tool-call noise, and
the schema'd JSON as the true last line; a second fixture with one trailing
blank line after it; a third (recorded once against the real installed
goose, per §0.2) in `--output-format json` mode. All three extract the same
object.

**FR-011.** When `extract` finds nothing, or what it finds fails to parse,
or it lacks `verdict`/`blocking_count`/`findings`/`decisions`/`coverage`, or
`verdict` is not one of FR-001's five strings: this is **not** read as
`NOT READY`, not as `READY`, and not silently retried as if the round were
merely still in progress (closing exactly the gap in §2's evidence). An
`incident verdict-invalid <subject> <result> <detail>` is recorded (the
existing `incident` function, `bin/gsp:incident`, same convention as `incident
retro ... empty`), and the calling command stops before anything downstream
acts on the absent verdict — `die` in the single-round `review)`/`verify)`/
`ready)` blocks, which exit 5 for this incident (distinct from `die`'s 1,
`gsp coverage`'s 2, and `case_round_cap`'s 4, ENS-GSP-CONT-001 FR-011), or
the enclosing loop's own local `halt()` in `define`/`build`/`specnew`/
`feature`/`specloop`/`loop`, which retains its existing exit 2. This is this
unit's direct, named fix for the failure class in §2: an empty or malformed
answer is now a loud, counted incident, never an ambiguous non-match.
*Acceptance:* a fixture raw-output file with a `## Verdict` heading and a
blank body (the exact §2 failure shape) asserts `extract` finds no valid
object, an `incident verdict-invalid` row is appended to
`$CACHE/incidents.log`, and the calling command exits non-zero *before* any
`grep -qE READY`-style check runs. A second fixture with syntactically valid
JSON missing the `coverage` key asserts the same. A third fixture — issue
#251's measured 2026-12-03 envelope, syntactically valid and missing only
`schema_version` — asserts the identical `verdict-invalid` incident and
non-zero exit: `gsp-verdict` never defaults a missing `schema_version`, on
a stripped rung or any other (§5).

**FR-012.** When `verdict` is `READY` but `findings[]` contains any item with
`severity` `BLOCKER` or `MAJOR`, a `verdict-inconsistent` incident is recorded
(same `incident` mechanism, non-fatal) — logged for visibility only.
`NOT READY - DECIDE` is exempt because FR-005 requires that form for a
round-budget packet, which by definition has a surviving BLOCKER/MAJOR.
`READY - DECIDE` needs no exemption: no recipe under this unit emits it
(FR-005), and this check runs once, where a round's JSON is written, so
it never sees that value. This unit does not
override the model's stated verdict or invent a new gating rule on
top of it: doing so would be grading policy (§5 non-goal). The
incident exists so a recurring mismatch is visible in `gsp incidents`
without changing what any loop decides today.
*Acceptance:* a fixture with `verdict: "READY"` and one `BLOCKER` finding
asserts a `verdict-inconsistent` incident is logged and the calling command
still proceeds exactly as a `READY` verdict dictates (no new halt, no
override); one with `NOT READY - DECIDE` and a BLOCKER asserts no such
incident.

**FR-013.** `libexec/gsp-verdict render <json-file> --recipe <kind>` prints
the markdown a human reads today — `## Verdict`, `## Findings`
(`### F<n> - SEVERITY - title` blocks per FR-002), `## Coverage`/
`## Not verified` or the claims table or the R1-R3 table per FR-004,
depending on `--recipe {pr-review,spec-review,spec-verify,ready}`. `bin/gsp`
writes this render's output to the same `.md` path it writes today
(`$CACHE/pr$pr-round$r.md`, `$CACHE/verify-$slug.md`), and to FR-015's new
`$CACHE/pr$pr-ready.md`, for every round produced under
this unit, replacing direct capture of the model's own markdown prose for
those rounds — "post and state never disagree" because both are now the
same render of the same JSON, never two independent texts.
*Acceptance:* already covered per-recipe by FR-005 through FR-008's
acceptance criteria; this FR's own test additionally asserts `render`'s
output is byte-identical across two separate invocations given the same
input JSON (determinism, no model call, no randomness).

**FR-014.** Every call site that currently decides a verdict from markdown
text gains a JSON-first branch, falling back to today's exact logic only
when no JSON sidecar exists for that round (the single rule FR-016 and
FR-017 also use for "is this an old round," per the explicit backward-
compatibility requirement — no version stamp or schema-version check is
needed: presence of the `.json` file alone is the signal):
- `is_decide()` (`bin/gsp:lane_tag`): when `pr$pr-round$r.json` exists, its
  `verdict` field equalling `"NOT READY - DECIDE"` replaces both regex
  branches. A READY verdict is never a packet — nothing blocking
  survives, so there is nothing for the owner to decide — so an older
  round's `"READY - DECIDE"` reads as READY here and in
  `verdict_is_ready`. The markdown fallback requires the `ISSUES: <n>`
  form for that same reason.
- `last_verdict()` (`bin/gsp:quota_lane_gate`): reads `.verdict` when the JSON is
  present and maps it explicitly — `READY` -> `READY`; `READY - DECIDE` ->
  `READY - DECIDE`; `NOT READY` -> `ISSUES: <blocking_count>`; `NOT READY -
  DECIDE` -> `ISSUES: <blocking_count> - DECIDE` — so a DECIDE verdict with
  zero blockers never collapses to `ISSUES: 0`; the `awk` fallback is
  unchanged.
- The seven `grep -qE '^[[:space:]]*`?READY'` sites (§2's table) each test
  `.verdict == "READY"` against JSON when present, except `loop)`
  (`bin/gsp:is_decide`): its existing READY grep precedes `is_decide`, so its JSON
  branch accepts `READY` or `READY - DECIDE`; it treats `NOT READY - DECIDE`
  as not ready, then emits the decision packet and exits 3. No other site
  treats a DECIDE verdict as done; the markdown fallback is unchanged.
- `specnew)`'s `CLEAN` check (`bin/gsp:goose_run`): tests `.verdict == "READY"`
  against `verify-$slug.json` when present (per OD-GSP-VERD-001-001's
  mapping, FR-007); the `grep -qE '^[[:space:]]*CLEAN'` fallback is
  unchanged.
No site's *behaviour* changes for an old, markdown-only round; every site's
*reliability* changes for a new, JSON-backed one, because a JSON-first read
either gets an unambiguous enum string or FR-011 has already halted before
this code runs.
*Acceptance:* for each of the eight call sites named above, one fixture pair
— a JSON-backed round and a markdown-only (pre-rollout) round carrying the
equivalent verdict — asserts identical control flow. The `loop)` pair includes
`READY - DECIDE` with no BLOCKER/MAJOR and asserts `ready_ack_write` then exit
0 in both paths; a `NOT READY - DECIDE` pair with blockers asserts the decision
packet then exit 3. A ninth fixture (a JSON-backed round whose JSON FR-011
would reject) asserts the call site is never reached because the earlier halt
fired.

**FR-015.** The `ready)` block (`bin/gsp:post_review`) writes
`$CACHE/pr$pr-ready.json` and, via FR-013, `$CACHE/pr$pr-ready.md` — files
that do not exist today (§2: `ready`'s output is currently ephemeral stdout
only). It prints FR-013's rendered markdown to stdout as well as writing the
files, so the owner continues to read the R1-R3 table and fixed disclaimer
rather than the schema object. This is new persistence, not a reformat of
existing persistence; it does not change `ready`'s report-only nature (§5) —
nothing reads these files to gate anything, they exist so `ready`'s verdict is
inspectable after the fact exactly as a review round's already is.
*Acceptance:* `gsp ready <pr>` against a fixture, run twice, asserts both
files exist after the first run, the render is printed to stdout each time,
and both files are overwritten (not appended) by the second, matching how
round files already behave.

### 4.4 Posting and the existing case file

| ID | Requirement |
|---|---|
| **FR-016** | `gsp-review-io` posts/fetches from the JSON when present. |
| **FR-017** | `gsp-case build()` prefers the JSON sidecar; `.md` as fallback |

**FR-016.** `libexec/gsp-review-io`'s `cmd_post()` (lines 71-97) reads
`findings[]`/`decisions[]` directly from the round's JSON sidecar when
present — `file`/`line` for anchoring (replacing the `**Where:**` regex at
line 66), `severity`/`clause`/`summary`/`fix` for the posted block's text,
rendered through FR-013 — instead of `split_findings()`'s regex slice of the
`.md` text. `cmd_fetch()` (lines 113-155) is unchanged in its own regex
logic (it reconstructs from what GitHub already stored, which predates this
unit for any PR reviewed before rollout) but gains the same "prefer the
local JSON when a local round file for the fetched round still exists"
check FR-014 uses, so a freshly-posted round is read back structurally
rather than re-parsed from its own rendered markdown. When no JSON sidecar
exists for the round being posted or fetched, both functions run exactly as
they do today.
*Acceptance:* a fixture round JSON with one anchorable and one orphan
finding asserts `cmd_post` produces the same inline-comment/orphan split
`split_findings` + the diff-anchorability check already produce today, from
the JSON instead of the regex path. A fixture round with no JSON sidecar
asserts today's regex path runs unchanged.

**FR-017.** `libexec/gsp-case`'s `build()` (line 417) and `round_files()`
(line 183) prefer a sibling `pr<N>-round<R>.json` when present, parsing its
`findings[]`/`decisions[]` arrays directly into the same shape
`parse_round()` (line 119) already returns, through a new `parse_round_json()`
function — additive, same output contract, zero change to FR-003/FR-005 of
ENS-GSP-CONT-001 (id-stability matching, status lifecycle), since those
operate on `parse_round()`'s *output* shape regardless of which function
produced it. The case file's persisted `decisions[]` entries additionally
carry `options` and `default_taken` (FR-003) when the source round supplies
them — a new, optional field on an existing case-file record, read as absent
(`null`) for any decision recorded from a round with no JSON sidecar. When
no JSON sidecar exists for a round, `parse_round()`'s regex path runs
exactly as it does today — this is the same backward-compatibility rule
FR-014 and FR-016 use, applied a third time to the one remaining consumer of
round files.
*Acceptance:* a fixture PR with a round-1 JSON sidecar and a round-2
markdown-only file (a mixed, mid-rollout PR) asserts `gsp-case build`
produces one case file combining both correctly — proving the per-round
fallback, not an all-or-nothing one, is what FR-014/016/017 all implement. A
second fixture asserts a decision sourced from JSON carries `options`/
`default_taken` and one sourced from markdown carries neither, without
either breaking ENS-GSP-CONT-001's existing id-matching test suite in
`tests/continuity`.

### 4.5 Severity rubric and citation check

| ID | Requirement |
|---|---|
| **FR-019** | One rubric file, read once, handed to four recipes. |
| **FR-020** | Anchored examples; a constitution rule is top; record is MINOR. |
| **FR-021** | Every BLOCKER/MAJOR cites path:line, or a quote. |
| **FR-022** | gsp checks citations mechanically; unresolved cannot block. |

**FR-019.** A new file, `recipes/SEVERITY_RUBRIC.md`, is the one copy of the
severity rubric text, read once per process by a new `severity_rubric_text()`
(mirroring `prose_rule_text()`, `bin/gsp:prose_rule_text`, the same never-fatal
fallback when the file is unreadable). `goose_run` appends it as a
`severity_rubric` param at one call site adjacent to the one `prose_rule`
already uses (`bin/gsp:_verdict_shape_block`), gated by a new `SEVERITY_RECIPES` allowlist —
`pr-review`, `spec-review`, `pr-review-amendment`, `spec-review-amendment`,
the exact four the problem statement names, not `PROSE_RECIPES`' wider ten
— and a new `severity_recipe()` membership test, following
`prose_recipe()`'s own pattern (`bin/gsp:prose_recipe`). Each of the four
recipes' own hand-written SEVERITY block (`recipes/pr-review.yaml`:228-240,
`recipes/spec-review.yaml`'s "SEVERITY - one test…" block, and both
amendment recipes' "SEVERITY, BUNDLING, OWNER…" abbreviated restatement) is
replaced by a `{{ severity_rubric | indent(2) }}` reference. Each recipe
keeps its own domain-specific severity *test* sentence immediately after
that reference, unchanged — pr-review's "ships a wrong result to a user, or
breaks a build gate," spec-review's "would an implementer following this
document build the wrong thing" — this unit shares the vocabulary and the
examples, never the recipe's own test for applying it to its own artifact.
Full shared-fragment composition across recipe bodies in general stays out
of scope (§5 of `GSP_RECIPE_HYGIENE_SPECIFICATION.md` defers it); this is
the same single-file, load-once-per-run mechanism `prose_rule` and
`constitution` already use, applied to one more param.
*Acceptance:* `goose recipe validate` exits 0 against all four touched
recipes; a unit test asserts each of the four recipes' rendered prompt
contains the literal text of `recipes/SEVERITY_RUBRIC.md` exactly once, and
that no recipe outside `SEVERITY_RECIPES` receives the param; a second test
asserts the four rendered severity sections are identical to each other for
the shared (rubric) part and differ only in each recipe's own kept test
sentence.

**FR-020.** `recipes/SEVERITY_RUBRIC.md` states: (a) `BLOCKER`, `MAJOR` and
`MINOR` each with two or three anchored examples (a real `path:line` or a
quoted sentence from this repository, never an invented scenario); (b) a
finding whose `clause` cites a constitution rule (any `H-0n` id,
`specs/constitution.md`) is `BLOCKER` — the top severity — regardless of
what the recipe's own severity test would otherwise assign, ranking above
every other rule in the rubric. This promotes `recipes/pr-review.yaml`'s
current "house-rule breach" `MAJOR` example (§2) to `BLOCKER`; the stale
example is removed by FR-019's replacement, not left to contradict the new
rule; (c) a record-keeping finding (version rows, change files, status-line
wording, a stale cross-reference) is `MINOR` unless a constitution rule
makes it otherwise — `pr-review.yaml`'s own existing exception for a spec
amendment travelling with its implementation without the recorded override
stays exactly as it is, a recipe-specific fact this rubric states the
general case alongside, not one it renames or generalises. No new severity
class is introduced and none is removed: ENS-GSP-SPECQ-001 FR-014's "no new
severity class" is unchanged, and this unit's own FR-002 enum (§4.1) gains
no sixth value — `BLOCKER` stays its existing top value.
*Acceptance:* the rubric file's text is grepped for exactly three severity
headings (`BLOCKER`, `MAJOR`, `MINOR`), each followed by two or three
example lines carrying a `path:line` or a backtick-quoted string; a fixture
asserts the rubric's own prompt text instructs `BLOCKER` for a finding
citing an `H-0n` id (FR-022 is where this becomes mechanical, for citation
resolution only — not for this classification rule, which stays the
model's own judgement); `recipes/schemas/review-response.schema.json`'s
`severity` enum is asserted byte-identical to its value before this change.

**FR-021.** Every `BLOCKER` and `MAJOR` finding carries a checkable
citation: FR-002's existing, already-required `file`/`line` pair (no shape
change), or — when the cited fact sits outside the diff the round is
reviewing (a constitution rule in `specs/constitution.md`, or pre-existing
code the PR does not touch) — a quoted string, carried inside the finding's
own existing `summary` or `fix` text as a backtick-quoted substring, that
exists verbatim in `file`'s content at the reviewed head. This is the one
case FR-002's diff-anchored `file`/`line` alone cannot cover: a constitution
citation's `file` is almost always `specs/constitution.md` itself, a file
the reviewed PR typically never touches, so it is never diff-anchorable by
construction, and would otherwise always read as `unverified` under FR-022
alone. `recipes/SEVERITY_RUBRIC.md` states this requirement directly, so
the model knows to quote; no new structured field carries the quoted string
itself — it stays inside `summary`/`fix`, both already required by FR-002 —
the one new field this unit adds is FR-022's own result field, not a second
copy of the citation.
*Acceptance:* a fixture `BLOCKER` finding whose `file`/`line` is in the diff
and carries no quote; a second whose `file` is `specs/constitution.md` (not
in the diff) and whose `fix` text quotes the exact rule sentence; FR-022's
mechanism accepts both as citing a checkable fact — the first by anchor, the
second by quote-match.

**FR-022.** `libexec/gsp-verdict` gains the mechanical citation check
FR-021 requires, run once per round immediately after FR-010's extraction
and before FR-011/FR-012's own checks, against every `BLOCKER`/`MAJOR`
finding — a `MINOR`/`QUESTION`/`RECORD` finding is never checked, since it
cannot block regardless. `diff_lines()` (`libexec/gsp-review-io:diff_lines`) is
extracted into a shared function both `gsp-review-io` and `gsp-verdict`
import, so the anchor test `cmd_post()` already runs
(`ln in anchorable.get(f, ())`, against `gh pr diff <pr> --repo <repo>` for
the PR this round reviews) is the one routine this unit also uses — not a
second, independent resolution path. When `file`/`line` anchors this way,
the citation resolves. When it does not, `gsp-verdict` looks for a
backtick-quoted substring inside that finding's `summary`/`fix` (FR-021)
and tests it against `file`'s content at the reviewed head (`git show
<head>:<file>` in the recipe's own `GSP_MAIN` checkout — local, no second
network call); a literal substring match resolves the citation. Either way,
`gsp-verdict` writes one new, optional field onto the finding object,
`citation_status`: `"resolved"` or `"unverified"` — present only after this
check runs, never in a recipe's own `response.json_schema`, since no model
supplies it; FR-001's drift test is unaffected, because it diffs the four
recipes' model-facing copies, which never carry this field. A
`BLOCKER`/`MAJOR` finding marked `unverified` is excluded from
`blocking_count` (recomputed by `gsp-verdict` after the check, replacing the
model's own count only for this purpose) and from `mismatch()`'s
`BLOCKING_SEVERITY` test (FR-012) — it cannot block, exactly as the problem
statement requires — but it is still rendered (FR-013) in the findings
list, visibly marked unverified, never silently dropped: advisory demotion,
not deletion. This unit does not grade severity and does not override the
model's stated `verdict` (FR-012's existing restraint is unchanged) — it
only screens whether a `BLOCKER`/`MAJOR`'s own stated citation is checkable,
the one narrow, deterministic, local mechanical gate the problem statement
commissions. The round cap and the `- DECIDE` convergence rule's trigger
condition are unchanged — a separate change, per the problem statement's own
non-goal (§5).
*Acceptance:* a fixture round with one `BLOCKER` anchored in the diff and
one `BLOCKER` citing `file`/`line` outside the diff with no quote asserts
`citation_status: "resolved"` and `"unverified"` respectively, and a
recomputed `blocking_count` of 1, not 2; the unverified `BLOCKER` still
appears in `render`'s output, marked. A second fixture's unverified
`BLOCKER` is the round's only blocking finding and asserts `verdict` stays
whatever the model wrote (never overridden) while `blocking_count` and
`mismatch()` both reflect zero blocking findings. A third fixture quotes
the exact text of a `specs/constitution.md` rule in a `BLOCKER`'s `fix`
field, with `file: "specs/constitution.md"` outside any diff, and asserts
`citation_status: "resolved"` via the quote-match path alone.

## 5. Non-goals

No change to `recipes/pr-fix.yaml`'s `taken`/`refused`/`accepted`/`owner`
round-comment disposition format, or to `recipes/spec-author.yaml`'s
existing `NEEDS_FRONTIER` decision-packet convention — both are candidates
for a future unit (§0.2), neither is touched here. No change to
`recipes/retro.yaml`: GitHub issue #28 lists it alongside pr-review/spec-
review/spec-verify/ready, but it produces a token-efficiency summary, never
a READY/NOT READY review verdict (`recipes/retro.yaml:version`), so the shared
verdict enum does not describe its output; the problem statement
commissioning this unit does not name it, and this specification follows
the problem statement. No new automated gating anywhere: `ready` stays
report-only ("Merging is the user's call," unchanged), `spec-verify` stays
advisory-only (§0.1's mapping gives it a `verdict` field; nothing new reads
it to halt or loop). No change to review policy, severity definitions, the
round-budget `- DECIDE` rule's actual trigger condition (round `>= 3`
with a surviving BLOCKER or MAJOR), or
ENS-WORKFLOW-001 §2.3 — this unit changes how
the existing verdict is represented and read back, never what it means or
when it fires. No backfill of a `.json` sidecar for any round produced
before this unit ships; backward compatibility means old rounds keep
working as markdown, not that they are retroactively converted. No change
to `goose_run`'s provider/model fallback ladder, circuit breaker, or
`classify_out` beyond FR-009's capture-mode addition. No change to
ENS-GSP-HARD-001, ENS-GSP-TELE-001, or ENS-GSP-CONT-001's own specification
documents (the standing instruction against editing an earlier unit's
spec); `libexec/gsp-case` is extended, not its governing specification.
No defaulting of a missing `schema_version` — or any other FR-001 required
key — inside `libexec/gsp-verdict`, for a `claude-acp` rung or any other:
considered and rejected (issue #251). FR-011 already holds every provider
to one validation bar; a provider-conditional default would be a second,
silent definition of "valid" beside FR-001's one canonical schema, and it
would hide a future regression in FR-018's own generated shape statement
behind the exact ambiguity FR-011 exists to remove, rather than surfacing
it as the loud incident FR-011 already produces. FR-018 fixes the cause,
in the prompt; FR-011 is not loosened to compensate for a cause that is no
longer there.

No new severity class, and no change to the `findings[]` item shape beyond
FR-022's one `citation_status` field — the problem statement's own
constraint, and ENS-GSP-SPECQ-001 FR-014's standing rule, both unchanged.
No change to the round cap or the `- DECIDE` convergence rule's trigger
condition — a separate change, named as such by the problem statement
commissioning this unit (§4.5). No change to any recipe's own
domain-specific severity test sentence: FR-019 keeps each one. No full
shared-fragment composition across recipe bodies in general — deferred by
`GSP_RECIPE_HYGIENE_SPECIFICATION.md` §5 — FR-019's single rubric param is
the same narrow, already-precedented mechanism `prose_rule` and
`constitution` use, not a new composition system. No mechanical citation
check for a `MINOR`/`QUESTION`/`RECORD` finding, and no retroactive
citation check of a round produced before this unit ships — the same
backward-compatibility rule FR-014/FR-016/FR-017 already use, applied a
fourth time: presence of `citation_status` is the signal, never a version
stamp.

## 6. Success metric

**Primary metric: share of review rounds carrying a valid, schema-conformant
verdict JSON**, in a 7-day window — issue #48's own overnight-plan table
names this exact figure for this exact unit ("rounds with machine-readable
verdict 0% → 100%"), measured over `pr-review`/`spec-review` rounds (the
`pr<N>-round<R>.md` family), matching the measurement method
ENS-GSP-CONT-001 §6 already established for comparability.

**Baseline:** 0% — by construction, since no recipe anywhere in this
repository uses `response.json_schema` today (§2); running the command below
against the live cache before rollout reproduces 0 for any window.

**Target:** 100% of review rounds carry a `.json` sidecar whose `verdict`
field parses and matches FR-001's enum, measured the same way, over a
comparable 7-day window after rollout.

**Re-measure command** (reads only `$GSP_CACHE`, no network, no model call;
argument is the window's local-date start, default reproduces the same
window ENS-GSP-CONT-001 §6 uses):

    python3 -c "
    import glob, os, re, sys, datetime, json
    tz = datetime.timezone(datetime.timedelta(hours=2))
    y, m, d = (int(x) for x in (sys.argv[1] if len(sys.argv) > 1
                                 else '2026-09-23').split('-'))
    start = datetime.datetime(y, m, d, 0, 0, tzinfo=tz).timestamp()
    end = start + 7 * 24 * 3600
    pat = re.compile(r'pr(\d+)-round(\d+)\.md$')
    cache = os.path.expanduser('~/.cache/gsp')
    total = 0
    machine_readable = 0
    enum = {'READY', 'NOT READY', 'READY - DECIDE', 'NOT READY - DECIDE',
            'NEEDS_FRONTIER'}
    for f in glob.glob(os.path.join(cache, 'pr*-round*.md')):
        if not pat.search(f):
            continue
        mt = os.path.getmtime(f)
        if not (start <= mt < end):
            continue
        total += 1
        jf = f[:-3] + '.json'
        if os.path.isfile(jf):
            try:
                obj = json.load(open(jf, encoding='utf-8'))
                if obj.get('verdict') in enum:
                    machine_readable += 1
            except Exception:
                pass
    pct = 100 * machine_readable / total if total else 0.0
    print(f'{machine_readable}/{total} rounds ({pct:.1f}%) carry a valid '
          f'verdict JSON')
    " 2026-09-23

Run with no argument (or `2026-09-23`) against the live cache before
rollout, this prints `0/172 (0.0%)` for the 2026-09-23 window. The command
counts round files; ENS-GSP-CONT-001 §6's separate PR-level count is not its
denominator.

## 7. Acceptance

This specification is satisfied when:

1. Every requirement in §4 has a corresponding case in `tests/verdicts`
   (sourced by `tests/run`) exercising the acceptance criterion stated
   above, using fixture round files, fixture `goose`/`gh` responses, and the
   one recorded real-`goose` fixture §0.2 and FR-009/FR-010 require — no
   other network call, no other live model call.
2. `bash tests/run` exits 0, including the existing `tests/hardening`,
   `tests/telemetry` and `tests/continuity` suites it already runs — this
   unit's changes to `libexec/gsp-case` and `libexec/gsp-review-io` do not
   regress either.
3. `goose recipe validate` exits 0 against each of the four touched recipe
   files.
4. Every recipe under `recipes/` still parses as YAML.
5. No line added or modified by the implementing change exceeds 80 columns.
6. No file's execute mode changes relative to the implementing PR's
   merge-base except where a requirement explicitly adds a new
   executable script (`libexec/gsp-verdict`).
7. `recipes/pr-review.yaml`, `recipes/spec-review.yaml`,
   `recipes/spec-verify.yaml` and `recipes/ready.yaml` each have their
   `version:` strictly increased from its value at the implementing PR's
   merge-base.
8. The PR carries no secret, key or token, and `.gitignore` is unchanged or
   only extended, never narrowed.
9. A round whose captured output has no valid schema'd JSON (FR-011's
   fixture) produces a `verdict-invalid` incident and a non-zero exit at
   every one of the call sites §4.3 and §4.4 touch, before any legacy
   grep/awk verdict check runs against it.
10. A mixed-rollout PR (one JSON-backed round, one markdown-only round)
    is read correctly end to end by `gsp-case build`, `gsp-review-io
    fetch`, and every §4.3 call site (FR-014's, FR-016's and FR-017's
    acceptance criteria) — proving backward compatibility per-round, not
    merely "the feature can be turned off."
11. OD-GSP-VERD-001-001 (§0.1) has been accepted — 2026-10-19, unchanged
    from its own interim default — so this criterion is met and the record
    no longer holds merge of the implementing PR. This specification PR
    itself is never self-merged.
12. A stripped (`claude-acp`) rung's prompt states every FR-001 required
    key by name, generated once from the canonical schema (FR-018); a
    response missing only `schema_version` still produces a
    `verdict-invalid` incident and a non-zero exit (FR-011) — never a
    silent default.
13. `recipes/SEVERITY_RUBRIC.md` exists, is read once per process, and is
    the only copy of the `BLOCKER`/`MAJOR`/`MINOR` definitions and their
    anchored examples; `pr-review.yaml`, `spec-review.yaml`,
    `pr-review-amendment.yaml` and `spec-review-amendment.yaml` each
    reference it and carry no hand-written duplicate of that content
    (FR-019, FR-020).
14. A finding citing a constitution rule (`H-0n`) is instructed, in-prompt,
    to be `BLOCKER`; the severity enum itself is unchanged (FR-002,
    ENS-GSP-SPECQ-001 FR-014) (FR-020).
15. Every `BLOCKER`/`MAJOR` fixture finding's citation — path:line or
    quote — is checked by `gsp-verdict` against the reviewed head using
    the same routine `gsp-review-io`'s `cmd_post` already runs, and an
    unresolved one is excluded from `blocking_count` and `mismatch()`
    without changing the model's own stated `verdict` (FR-021, FR-022).
16. `citation_status` is the only field added to a finding object; it
    never appears in any of the four recipes' own `response.json_schema`
    copy (FR-022).

**History:** see specs/changes/, newest v1.0.8
