# GSP context continuity and token-efficiency implementation

Status: repository-owned safeguards implemented; GSP launcher migration remains
to be implemented in the separate wrapper source before session reuse is active.

## Outcome

Use one durable logical case per GitHub PR, but keep two independent role
contexts: reviewer and fixer/implementer. Reuse each role's own context on later
rounds, and exchange only a compact, evidence-oriented handoff between roles.
Git commits and PR events are the authoritative record; model transcripts are a
cache and must never be the only record of a decision.

This avoids two bad extremes:

- A fresh session for every round repeatedly reloads the specification, PR
  history, unchanged diff, tool schemas and repository structure.
- One shared reviewer/fixer transcript saves context but compromises independent
  review, carries irrelevant reasoning forward and makes prompt injection or a
  mistaken assumption contagious.

## Evidence from the retrospective ledger

The audited approximately 26-hour window recorded 70.30M input/output tokens.
The largest role totals were PR review (29.43M), implementation (14.33M), PR
fixing (11.04M), automatic retrospectives (6.04M), spec writing (4.50M), and
spec review (4.07M). Automatic retrospectives were about 8.6% of all recorded
tokens even though their input is a deterministic report. Several visual tool
responses were multi-million-character payloads. Recent delegated review tasks
also appeared in the session database on the paid parent model rather than the
configured local worker.

The ledger currently understates some ACP usage: its report adds
`input_tokens + output_tokens`, while ACP rows can expose the complete amount in
`total_tokens`; null cost is displayed as zero even when cost is unavailable.
That accounting defect must be corrected before cost comparisons are treated as
complete.

## Implemented in this repository

### 1. Explicit recipe tool surfaces

Cloud coding/review recipes now declare only the extensions needed by that
role. This prevents them from inheriting every globally enabled extension and
paying the tool-schema cost on each turn. Interactive Goose keeps the convenient
global extension set.

### 2. Delegation pinned at the call site

Recipes that delegate require every call to name:

```yaml
provider: ollama
model: granite-agent
max_turns: 4
extensions: [developer]
```

The global subagent defaults remain as a fallback. Call-site pinning is needed
because Goose issue 9644 documents versions where the orchestrator supplies its
own provider/model and silently bypasses those defaults. Delegation remains
limited to verifiable mechanical enumeration; review judgement stays with the
reviewer.

### 3. Smaller context payloads

`GOOSE_MAX_TOOL_RESPONSE_SIZE` is reduced from 20,000 to 12,000 characters, so
large logs and page state spill to files earlier. Recipes instruct agents to
inspect a screenshot once, preserve the relevant observations as text and use a
dedicated UI-check recipe for broad visual work.

### 4. Automatic retrospective moved off the frontier tier

The previously untracked live `retro.yaml` is now versioned. Automatic
per-command retrospectives use local Ollama, one developer extension, four turns
and a 24-line output ceiling. They only summarize deterministic measurements.
Architecture and model-tier decisions belong in a periodic aggregate audit,
where a stronger model has enough evidence to justify its cost.

### 5. Recipe contract for continuation

`pr-review` accepts `previous_reviewed_sha` and `case_file`; `pr-fix` accepts
`case_file`. A valid later review starts from the delta between the last reviewed
head and the current head. It falls back to a full review when history was
rewritten, the prior SHA is not an ancestor, or the base/spec/recipe changed.
Case files are indexes, not evidence.

## Required GSP launcher changes

These changes belong in the source repository for `~/.local/bin/gsp`; the file
is intentionally outside this configuration export today.

### A. Stop discarding every session

**Status: deferred (2026-10-19, retro 2026-10-18 C35).** Delta-first review
already ships (`previous_reviewed_sha` and the case file, ENS-GSP-CONT-001),
which removes most of the re-discovery this section targets. Measured Oct
4-18: review rounds >= 2 cost 118M tokens in total, 0.82M per round against
1.14M for round 1, and probes cost about 1M (0.04%). The ceiling for
resumable sessions is about 40-60M raw tokens per two weeks, much of it cache
reads, for an L-effort change. Re-evaluate when rounds >= 2 exceed 10% of all
gsp tokens, measured cache-weighted once `gsp usage --layers` (C32) exists
and the round cap of 3 (C31) and the ready-ack fix (C2) have shipped.

Current `goose_run` invokes `goose run --no-session --recipe ...`, guaranteeing
a cold context on every round. Replace that with deterministic, role-scoped
sessions:

```text
PR case:       <repo-id>/pr/<number>
review role:   <case>/review
fix role:      <case>/fix
implementation:<case>/implementation
```

Create the role session on its first run; resume that exact session on later
runs. Never resume a reviewer session as a fixer or vice versa. If Goose cannot
resume a recipe run safely in the installed version, keep the compact case file
contract below and start a fresh session rather than mixing roles.

Do not assume same-host persistence makes later calls free. A stored transcript
is commonly resent to the provider. Resume eliminates re-discovery but still
needs compaction and delta-first reads.

### B. Maintain a compact machine-readable case file

Write it deterministically under the GSP cache, not with a model. Suggested
schema:

```yaml
schema: 1
repo: owner/name
pr: 123
base_sha: <sha>
current_head_sha: <sha>
governing_spec:
  path: specs/EXAMPLE.md
  version: 1.2.0
  blob_sha: <sha>
recipe_versions:
  review: <git-blob-sha>
  fix: <git-blob-sha>
review:
  last_reviewed_sha: <sha>
  round: 3
  findings: [{id: F1, status: resolved, evidence: path:line}]
fix:
  last_pushed_sha: <sha>
gates:
  command_hash: <sha256>
  result: pass
  receipt_path: <path>
```

Pass the path to recipes rather than interpolating the whole document into the
prompt. Update it only after the corresponding GitHub action succeeds.

### C. Make GitHub and git the incremental evidence layer

For each review round:

1. Fetch PR metadata once, including base and head object IDs.
2. Verify the saved head exists and is an ancestor with
   `git merge-base --is-ancestor <saved> <current>`.
3. Review `git diff <saved>..<current>` plus prior unresolved findings and the
   fixer's posted response.
4. Expand to affected dependencies when the delta invalidates previous clean
   coverage.
5. Run a full review on the fallback conditions below.
6. Post a small machine-readable marker with the reviewed head SHA and recipe
   version, then update local state.

GitHub helps because comments/reviews survive local session loss and commits
give exact immutable boundaries. It does not replace a session: PR prose alone
does not retain the model's repository map, and a PR diff can become misleading
after force-push unless ancestry is checked.

### D. Full-review fallback conditions

Invalidate continuation when any of these is true:

- no saved review head, missing object or failed ancestry check;
- force-push/rebase or base branch change;
- governing spec path/version/blob changed;
- review recipe or material house rules changed;
- previous session cannot be resumed cleanly;
- a prior finding affects code outside the incremental diff;
- explicit milestone/full-review request.

### E. Fix token accounting

For each `usage_ledger` row, prefer the authoritative `total_tokens` when
present; otherwise use input plus output. Report unknown cost as `unknown`, not
zero. Attribute sessions to logical case, role, round, provider and model. Add
separate totals for parent, subagent, UI verification and retrospective calls.

### F. Change retrospective cadence

Keep the cheap automatic signal after modeled commands, but run the expensive
aggregate audit on a schedule or threshold: for example weekly, after 10 cloud
runs, or when input:output ratio/fallback frequency crosses a configured limit.
Never launch a frontier retrospective after a tiny local-only command.

## Acceptance checks

- Recipe validation passes for every tracked YAML file.
- A cloud parent delegates a probe and the created subagent row records
  `ollama/granite-agent`, not the parent provider.
- Each cloud recipe exposes only its declared extensions.
- Review round 2 receives the prior reviewed SHA and reads the incremental diff;
  a non-ancestor SHA triggers a full review.
- Reviewer and fixer have distinct session IDs for the same PR.
- Restarting the shell on the same host resumes the correct role session or
  reconstructs it from the case file without loading the complete PR history.
- A repeated screenshot is not loaded into the main coding/review transcript.
- Automatic retro uses the local provider and stays within 24 lines/four turns.
- Usage totals reconcile against `usage_ledger.total_tokens` where available;
  missing monetary cost is visibly unknown.

## Sources

- Goose context-engineering guidance recommends persisting decisions in files
  or memory rather than relying on one-shot prompts:
  <https://block.github.io/goose/blog/2026/02/07/context-engineering/>
- Goose custom-agent guidance describes delegated work as an isolated session
  and supports provider/model/turn overrides:
  <https://github.com/aaif-goose/goose/blob/main/documentation/docs/guides/context-engineering/custom-agents.md>
- Goose issue 9644 documents parent-provider injection bypassing subagent
  defaults: <https://github.com/aaif-goose/goose/issues/9644>
- Goose's agent-execution design discussion emphasizes per-session isolation and
  explicit extension scoping:
  <https://github.com/aaif-goose/goose/discussions/4389>
