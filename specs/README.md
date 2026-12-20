# Specs

The specification corpus for `agabuza/goose-config`. Read through
`libexec/gsp-spec-index` (`gsp spec ...` / `gsp reading ...`), never by
scanning line ranges by hand.

**Reading order:** `constitution.md`, then only the specification and the
decision records a task names. Nothing else is loaded by default.

## 1. What this is

This repository is the shareable Goose configuration: `bin/gsp`, recipes,
`config.yaml`, and the sync tooling that keeps an installed
`~/.config/goose` and this repo in step. It is not the storefront project
that `bin/gsp` orchestrates against — that project's specifications live
in `agabuza/ensans-storefront` under ENS-WORKFLOW-001, and this corpus does
not feed `bin/gsp`'s `constitution_text()` (which reads `$GSP_MAIN`, the
storefront checkout, by default). This corpus governs changes to the
orchestrator's own code.

## 2. Document map

Paths are relative to `specs/`. Each specification's decisions sit in
its directory's `decisions/`; its history is in `changes/`.

- Proposed — `constitution.md`: The house rules every role loads first.
- **ENS-GSP-CORPUS-001** (Proposed) — `platform/`
  `GSP_CORPUS_LAYOUT_SPECIFICATION.md`: This corpus's layout: constitution,
  features, records, changes, state.
- **ENS-GSP-HARD-001** (Proposed) — `features/hardening-phase0/`
  `GSP_HARDENING_PHASE0_SPECIFICATION.md`: Phase 0 hardening of `gsp`: timeouts,
  replay, install sync.
- **ENS-GSP-TELE-001** (Proposed) — `features/telemetry-model-registry/`
  `GSP_TELEMETRY_MODEL_REGISTRY_SPECIFICATION.md`: `libexec/models.json`
  registry, a decision-grade `gsp usage`, and the telemetry foundations
  under it — one correlation record per row, bounded logs, an archive
  that does not depend on `GSP_RETRO`.
- **ENS-GSP-CALIB-001** (Proposed) — `features/calibrated-turn-caps/`
  `GSP_CALIBRATED_TURN_CAPS_SPECIFICATION.md`: Per-role `--max-turns` caps from
  recent traffic; PARTIAL rounds.
- **ENS-GSP-CONT-001** (Proposed) — `features/review-loop-continuity/`
  `GSP_REVIEW_LOOP_CONTINUITY_SPECIFICATION.md`: Per-PR case file, stable
  finding ids, persistent round cap.
- **ENS-GSP-VERD-001** (Proposed) — `features/structured-verdicts/`
  `GSP_STRUCTURED_VERDICTS_SPECIFICATION.md`: A shared JSON verdict schema for
  review roles.
- **ENS-GSP-HYG-001** (Proposed) — `features/recipe-hygiene/`
  `GSP_RECIPE_HYGIENE_SPECIFICATION.md`: Dead recipe forks removed, recipe lint,
  cache-friendly order.
- **ENS-GSP-PROV-001** (Proposed) — `features/provenance-cache-janitor/`
  `GSP_PROVENANCE_CACHE_JANITOR_SPECIFICATION.md`: PR-body provenance, receipts
  from GitHub, `gsp clean`.
- **ENS-GSP-INSTALL-001** (Proposed) — `features/install-drift/`
  `GSP_INSTALL_DRIFT_SPECIFICATION.md`: Install manifest, provenance stamp and
  drift banner.
- **ENS-GSP-LADR-001** (Proposed) — `features/ladder-correctness/`
  `GSP_LADDER_CORRECTNESS_SPECIFICATION.md`: Error-only fallback and bounded
  parallel `gsp probe`.
- **ENS-GSP-AMEND-001** (Proposed) — `features/post-ready-amendment-rounds/`
  `GSP_POST_READY_AMENDMENT_ROUNDS_SPECIFICATION.md`: Light AMENDMENT rounds
  after READY; `gsp decide`.
- **ENS-GSP-OWNER-001** (Proposed) — `features/owner-state-digest/`
  `GSP_OWNER_STATE_DIGEST_SPECIFICATION.md`: Derived owner states, gsp-managed
  PR labels, the cross-PR `gsp waiting` digest, and owner notification (§10).
- **ENS-GSP-CHECK-001** (Proposed) — `features/recipe-check-classification/`
  `GSP_RECIPE_CHECK_CLASSIFICATION_SPECIFICATION.md`: Deterministic code for
  countable recipe checks; models only for judgement (#37).
- **ENS-GSP-GATES-001** (Proposed) — `features/configurable-gates/`
  `GSP_CONFIGURABLE_GATES_SPECIFICATION.md`: A configurable gate list, a
  disk-backed trapped work dir, a per-gate wall clock, and this
  repository's own H-01 gate run in CI (§4.9).
- **ENS-GSP-QUOTA-001** (Proposed) — `features/preflight-quota/`
  `GSP_PREFLIGHT_QUOTA_SPECIFICATION.md`: A per-platform quota check
  before every agent iteration; `gsp quota`.
- **ENS-GSP-SKILL-001** (Proposed) — `features/operator-skill/`
  `GSP_OPERATOR_SKILL_SPECIFICATION.md`: A Claude Code operator skill
  for `gsp`, installed by `sync-goose-config` and drift-gated; the EGM
  brainstorm it documents is an optional companion, not a gate.
- **ENS-GSP-INDEP-001** (Proposed) — `features/reviewer-independence/`
  `GSP_REVIEWER_INDEPENDENCE_SPECIFICATION.md`: Reviewer independence
  enforced in code at rung selection, with a per-branch author ledger.
- **ENS-GSP-SPECQ-001** (Proposed) — `features/spec-quality/`
  `GSP_SPEC_QUALITY_SPECIFICATION.md`: One shared spec skeleton with
  Alternatives and Risks sections, a necessity-and-reuse lens in
  research and review, and `gsp paraphrase` — an opt-in, off-PR
  comprehension read for the owner. Read it before changing a
  `spec-*` recipe.
- **ENS-GSP-METRICS-001** (Proposed) — `features/guardrail-metrics/`
  `GSP_GUARDRAIL_METRICS_SPECIFICATION.md`: A weekly `gsp metrics`
  snapshot with checked-in thresholds, a diff against last week and a
  baseline, a `check` that writes one incident per breach, and
  per-PR/per-pair lead time through READY and to merge. Read it before
  adding a metric, a threshold or a report over `$GSP_CACHE`.
- **ENS-GSP-ASBUILT-001** (Accepted) — `features/asbuilt-sweep/`
  `GSP_ASBUILT_SWEEP_SPECIFICATION.md`: An incremental, bounded
  as-built drift sweep over a spec corpus; `gsp asbuilt`, report only.
- **ENS-GSP-SKEPTIC-001** (Accepted) — `features/skeptic-lane/`
  `GSP_SKEPTIC_LANE_SPECIFICATION.md`: A blocking push-back at three
  points — ask mode against the owner's brief before any drafting, then
  the specification PR and the implementation PR at READY. One bounded
  run on fresh context each, a PROCEED/SLIMMER/RECONSIDER verdict, and
  one owner question per ask or PR head answered through `gsp decide`.
  Read it before changing what a lane does with an owner brief, or
  after its review loop reaches READY.
- **ENS-GSP-FREEZE-001** (Proposed) — `features/spec-freeze-guard/`
  `GSP_SPEC_FREEZE_GUARD_SPECIFICATION.md`: Two mechanical stops — an
  implementation PR may not amend a specification, and a build refuses
  a specification that is not agreed. Read it before changing what
  `build`, `build-pr`, `impl`, `loop`, `fix`, `ready` or `wfcheck`
  does before its first model call.
- **ENS-GSP-PROSE-001** (Accepted) — `features/prose-economy/`
  `GSP_PROSE_ECONOMY_SPECIFICATION.md`: How much text a writing role
  produces and what shape a review finding takes — the prose rule, the
  spec size caps, the writer rule, the MAJOR bar, the finding format,
  the PR-body section list and the per-recipe line ceiling. Read it
  before adding prose to a `spec-*`, `pr-*`, `impl` or `prbody` recipe,
  or before changing how a finding renders.
- **ENS-GSP-COCKPIT-001** (Proposed) — `features/gsp-cockpit/`
  `GSP_COCKPIT_SPECIFICATION.md`: One read model over the lane files
  `gsp` already writes, rendered as a `curses` terminal UI and a JSON
  CLI under `gsp cockpit` — lifecycle, health and progress with the
  evidence for each, plus a read-only `ping` and a gated `wake`. Read it
  before changing what a lane records, or before adding a view over
  `$LAUNCH_DIR`.
- **ENS-GSP-README-001** (Accepted) — `features/readme-one-pager/`
  `GSP_README_ONE_PAGER_SPECIFICATION.md`: The root `README.md` becomes
  a short entry page and today's 2,235-line manual moves beside it
  unchanged, with every assertion, citation and operator-skill pointer
  re-pointed at the new path. Read it before changing the root
  `README.md`, or before asserting its content from a test.
- **ENS-GSP-OBS-001** (Proposed) — `features/lane-end-observer/`
  `GSP_LANE_END_OBSERVER_SPECIFICATION.md`: One fail-open, non-model
  observer at the launch supervisor: the lane's exit and the outcome
  derived from it, the PR head, check runs, review state and READY,
  from one `gh pr list` call, written before the status file's `DONE`
  line; and an open PR with no gsp case file or receipt flagged. Read
  it before adding a write at lane end, or a second `gh` call to one.
- **ENS-GSP-ISO-001** (Accepted) — `features/lane-isolation/`
  `GSP_LANE_ISOLATION_SPECIFICATION.md`: What a lane's process may
  read, write and reach, in two phases — the host's skills, plugins,
  hooks and user settings out of a `claude-acp` lane, then a bubblewrap
  sandbox around the whole lane process with a confined write set, a
  denied credential set and a default-deny egress allowlist. Read it
  before changing `goose_run`'s `run_env` block or what a lane may
  touch outside its own worktree.
- **ENS-GSP-PUB-001** (Proposed) — `features/public-hygiene/`
  `GSP_PUBLIC_HYGIENE_SPECIFICATION.md`: The tracked tree names no
  repository but this one and no personal path, and a gate check keeps
  it so — no built-in target in `bin/gsp` or the recipes, profiles for
  other repositories outside this tree, product-specific material out
  or generic, and one warning for a target path on a Windows-mounted
  drive. Read it before adding a repository name, a checkout path or a
  default target to any tracked file.
- **ENS-GSP-JUDGE-001** (Proposed) — `features/judging-tier/`
  `GSP_JUDGING_TIER_SPECIFICATION.md`: Judging and summarising roles
  off the local rung and onto the cheapest Claude rung the
  subscription serves, `cost_tier` and `cost_multiplier` in the model
  registry so a role names a cost tier rather than a model, and a
  retrospective scoped to one repository that claims only what the
  per-call token ledger measures. Read it before changing a judging
  role's rung, or before adding a field to `libexec/models.json`.
- **ENS-GSP-CFREE-001** (Proposed) — `features/conflict-free-corpus/`
  `GSP_CONFLICT_FREE_CORPUS_SPECIFICATION.md`: Removes the five causes
  that make two unrelated PRs conflict: tracked generated state, a
  verdict tied to an exact head, line-number code citations, hand-kept
  per-unit lists, and the merge stack the freeze guard forces. Read it
  before committing a generated file, before citing code by line,
  before adding a list with one entry per unit, or before changing
  what `gsp state write` writes.

## 3. House rules

See `constitution.md` (H-01–H-06).

## 4. Decisions and state

One file per decision under `**/decisions/`, generated into
`state/decisions.md` by `gsp state write`, which also writes
`state/queue.md`. Neither state file is edited by hand.
