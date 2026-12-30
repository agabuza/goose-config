# GSP Lane Isolation — Host Config Off, Then A Sandbox

**Specification ID:** ENS-GSP-ISO-001
**Status:** `Accepted` — `ENS-GSP-ISO-001-ADOPT` is `accepted` (owner,
2026-12-16, in session; confirmed by merge of PR #266, which the owner
may still withhold). DRAFT implementation MAY begin now
(`OD-GSP-INSTALL-001-001`); full implementation waits on that merge.
The four records `-001` to `-004` are `accepted`, being the owner's own
words of 2026-12-16; `-005` to `-007` are `proposed` delegated calls
the owner may reverse (§0.4).
**Version:** 1.0.6
**History:** see specs/changes/, newest v1.0.6
**Date:** 2026-12-30
**Owners:** the repository owner — adoption, and the one fact only they
can supply (§0.4); no other approver.
**Governing and related specifications:** ENS-SDS-001 (normative
language, §0.1); the constitution's H-01, H-02, H-03, H-04, H-05, H-06
and P-01; ENS-GSP-SKILL-001 (FR-023, the `GSP_LANE=1` marker whose call
site this unit reuses; FR-016/FR-019, the install and drift rules);
ENS-GSP-INDEP-001 (the reviewer clone and push block, and what they
leave open — §3); ENS-GSP-LADR-001 (the five upstream classes and the
sixth, `local`, which FR-010 does not add to); ENS-GSP-GATES-001
(FR-017's rule that a new variable is documented in `gsp --help`'s
`Env:` block — FR-011; FR-007's gate work dir, §5.3);
ENS-GSP-TELE-001 (the `incident` row shape FR-010 and FR-011 write);
ENS-GSP-PROV-001 (`gsp clean`, which FR-002's directory joins);
ENS-GSP-SKEPTIC-001 (FR-043's `GSP_*` namespace freeze, which
`OD-GSP-ISO-001-007` departs from and says why); ENS-GSP-CORPUS-001
(FR-003's `**History:**` pointer, FR-004's record keys, FR-006's
registration); ENS-GSP-PROSE-001 (FR-001 the prose rule, FR-003's word
caps); ENS-GSP-FREEZE-001 (§5.4, which the `Status:` block above is
written to be read by); ENS-GSP-HARD-001 (§4.2 and FR-006, the
124/137 exit-code classification FR-015 supplements, and FR-029's
circuit-exclusion list FR-015 names as a hand-off, not a change this
document makes itself).

## 0. Document control and precedence

### 0.1 Normative language

MUST, MUST NOT, SHOULD and MAY carry their usual normative force. Every
obligation this document creates is numbered in §8; no sentence outside
§8 creates one. A requirement is `FR-nnn` here and
`ENS-GSP-ISO-001-FR-nnn` in full.

### 0.2 Scope of authority

This unit owns what a lane's process may read, write and reach: one
environment export (FR-001), one gsp-written directory (FR-002) and one
wrapper around the single `goose run` call site (FR-005). It owns no
recipe — save FR-013's and FR-014's named exception, which add one
sentence to every recipe's instructions — no verdict, no round and no
ladder rung. A reviewer who finds this unit changing which model runs,
how a round is counted or what a report looks like has found a defect
in the implementing change — with one named exception: FR-015 states
that a kill arriving from outside a lane must not be counted as that
rung's own timeout, which touches round-counting by name. §0.3 states
the hand-off that exception leaves open.

### 0.3 Relationship to the documents it touches

ENS-GSP-SKILL-001 FR-023 already marks every lane with `GSP_LANE=1`
from `goose_run`'s `run_env` (`bin/gsp:3419`). This unit adds no second
in-lane detection path: FR-001 and FR-005 act in that same block, on
the `claude-acp` arm already there (`bin/gsp:3387-3398`).

ENS-GSP-INDEP-001 keeps the reviewer in its own clone with pushes
disabled. §3 states what that leaves open; FR-007 and FR-008 narrow
only the part it does not cover.

ENS-GSP-SKEPTIC-001 FR-043 froze the `GSP_*` namespace. FR-011 adds one
name to it; `OD-GSP-ISO-001-007` records the departure, the measured
scope of the freeze's enforcement, and the alternative (§6).

ENS-GSP-HARD-001 §4.2 and FR-006 remain the authority for
`classify_out`'s exit-code classification; this document alters no
return value FR-006 already makes. FR-015 states one new comparison
that function's 124 arm needs — an elapsed figure well inside budget
reads `killed`, not `timeout` — and routes it to a `libexec/` Python
helper rather than growing `classify_out`'s own bash, per the
constitution's H-02. Implementing FR-015 is a hand-off:
ENS-GSP-HARD-001 FR-006 gains the comparison call on its 124 arm, and
FR-029's exclusion list (`local`, `action_limit`, `empty`) gains
`killed` beside them. Neither edit is made by this document; §7 of
ENS-GSP-LADR-001 names the same kind of open hand-off for its own
`local` class, and FR-015 follows that precedent rather than
asserting an authority this document does not have.

### 0.4 Adoption gate

Awaiting the owner's acceptance: `ENS-GSP-ISO-001-ADOPT`, and the three
delegated calls `OD-GSP-ISO-001-005` (bubblewrap), `-006` (phase 1's
lever) and `-007` (the opt-out's name). The three are drafted at the
defaults §5 is written to, and gate nothing.

Only the owner can supply: **which egress helper their host gets.**
FR-009 needs one. `/usr/bin/bwrap` can drop the network entirely but
cannot filter it, and `pasta`, `slirp4netns`, `nft` and `iptables` are
all absent (§2). Installing one is a new host package, which is the
owner's call and not this document's.

## 1. Executive decision

Two phases, two implementation PRs (`OD-GSP-ISO-001-001`). Phase 1
takes the host's own configuration out of a `claude-acp` lane with one
environment export and one gsp-written directory. Phase 2 wraps the
whole lane process in bubblewrap, confining its writes, its reads and
its egress, and refuses to run a lane whose sandbox will not start.

## 2. Problem and evidence

Measured on this host on 2026-12-17.

| The owner's claim | What the code and the host show |
|---|---|
| lanes run as the owner, `GOOSE_MODE=auto` | `bin/gsp:3410` |
| no sandbox of any kind | confirmed: no wrap in `bin/gsp` |
| the GitHub token is in reach | `~/.config/gh/hosts.yml` |
| SSH keys are in reach | corrected: **no** `~/.ssh` here |
| `/mnt/c` is in reach | mounted, and two defaults sit under it |
| host skills and settings load | the ACP adapter pins three sources |
| a Skeptic called `ReportFindings` | confirmed in a lane log, below |

No `~/.aws`, `~/.config/gcloud` or `~/.azure` exists either, and
`hosts.yml` records `git_protocol: https`, so the token — not a key —
is what `git push` uses. On `main`, `GSP_MAIN` and `GSP_REVIEWS` still
default under `/mnt/c` (`bin/gsp:11`, `:15`), and so does the
storefront env profile; PR #259 (open, base `main`, verdict READY)
moves all four onto the Linux filesystem. FR-007's carve-out is
therefore conditional, and falls away when #259 merges.

**The adapter.** `@agentclientprotocol/claude-agent-acp@0.73.0`
hardcodes `settingSources: ["user", "project", "local"]`
(`dist/acp-agent.js:5311`), *before* the caller's own options in the
same object, so goose cannot override it, and `gsp` passes no argv to
`claude` at all. What that reaches is real: `~/.claude/` holds 11
skills (`gsp-operator` among them), a `plugins/` tree, a
`settings.json` carrying a `PreToolUse` hook, an `enabledPlugins` map
and a `statusLine`, plus `CLAUDE.md` and `RTK.md`.

**G4, in the log.** `~/.cache/gsp-goose-config/skeptic/`
`pr168-2a165db0a137.raw.log:85` has the Skeptic reporting its one
finding through the host's `ReportFindings` tool, then searching four
times for goose's `final_output` and exhausting its action budget — so
`gsp` recorded no verdict. Issue #194 records the `final_output` half
of that run and not the host-tool half.

**Phase 2's host.** `bwrap` 0.11.1 is at `/usr/bin/bwrap`, and an
unprivileged `--unshare-pid --unshare-net` wrap succeeds under this
WSL2 kernel. No `docker` or `podman` is installed. No `slirp4netns`,
`pasta`, `passt`, `nft`, `iptables` or `socat` is installed, which is
why §0.4 has one open fact. `ollama` answers HTTP 200 on
`http://localhost:11434`, and every recipe delegates to it
(`config.yaml:80-82`).

## 3. Current implementation assessment

`goose_run` builds one `run_env` array and uses it for all four of its
`goose run` shapes (`bin/gsp:2809-2870`). Three entries are already
conditioned on the rung being `claude-acp` (`:2811-2813`); two more are
unconditional (`:3410`, `:3419`). That array is the only place `gsp`
can reach the lane's process environment: the chain is `goose run` ->
`claude-agent-acp` -> `claude`, and only the middle link's own options
are configurable.

`review_clone_sync` (`bin/gsp:7532`) gives a reviewer a separate clone,
a per-PR `flock` on `$CACHE/review-pr<N>.lock` (`:7538`) and a pushurl
of `DISABLED-BY-GSP` (`:7587`). **What that leaves open**, and what
FR-007 and FR-008 are for: the clone's working tree is writable, and
the code *detects* an edit afterwards rather than preventing it
(`:7575-7581`); the host's `gh` credential stays readable, so `gh` can
still comment, label and merge from inside a reviewer; `$MAIN` and
every writer worktree stay reachable; and `$HOME` and `/mnt/c` stay
readable and writable. The push block is one remote URL in one clone,
not a boundary.

The gate needs no writable tree: `tests/run:77` works in
`${TMPDIR:-/tmp}`, shims `gh` and `goose`, and makes no network call.
`gsp gates` already copies the tree into `$CACHE/gates-tmp` before
running pnpm, and refuses a work dir under `/mnt` (`bin/gsp:6720,6727`,
`gates_root`, `gates_check_root`).

## 4. Scope and non-goals

In scope: `goose_run`'s `run_env` block and its four invocations; one
gsp-written directory under `$GSP_CACHE`; one wrapper command; one
variable and its `Env:` block row; `tests/` cases for both phases; the
no-kill-by-name and own-pid-only sentences every `developer`-extension
recipe's instructions gain (FR-013, FR-014); three new
`permissions.deny` entries in the `claude-acp` lane's `settings.json`
(FR-013); a `libexec/` Python helper comparing elapsed seconds against
budget, and its own `tests/` case (FR-015); and splitting `goose_run`'s
recipe-parameter hand-off into a short render call and a parameter-free
long-running call (FR-016).

Non-goals, all the owner's: scoped short-lived tokens, deferred as S2
(`OD-GSP-ISO-001-002`); multi-user isolation; cloud sandboxes. Also
out: any host but WSL2; any change to a recipe, a rung, a verdict or a
round beyond FR-013's, FR-014's and FR-015's named exceptions;
`agabuza/ensans-storefront` (H-06); a pid namespace per lane, which
closes this gap structurally
and is phase 2's later work, not this amendment's; and FR-016's full
removal of a parameter from every process's argv, which needs a
YAML-safe recipe writer this amendment does not build.

## 5. The two phases

### 5.1 Phase 1: one export, one directory

`CLAUDE_CONFIG_DIR` is the config root for the whole chain — the
adapter reads it and so does `claude`. Pointed at an empty directory,
`claude doctor` wrote a fresh `.claude.json` there with zero projects
and no `enabledPlugins`, and reported no usable credentials and no
sign-in. With the host's `.credentials.json` symlinked in and nothing
else, the same command authenticated on the owner's subscription (both
measured 2026-12-17). One export plus two directory entries therefore
take every host skill, plugin, hook, user setting and memory file out
of reach and keep the lane signed in (FR-001, FR-002).

The `project` and `local` sources still resolve under the lane's cwd.
Neither repository commits a `.claude/`, and FR-003 denies writing one,
so a lane cannot grant itself back what FR-001 removed.

FR-003's denials are file-tool denials. Claude Code's own Bash sandbox
is documented as not a security boundary and does not cover the file
tools or MCP servers; phase 1 is therefore a guard rail and phase 2 is
the boundary. That is the owner's framing, and this document keeps it.

### 5.2 Phase 2: bubblewrap, and why

Bubblewrap wraps one process tree with no daemon and no root, which is
what "wrap the whole process" needs: wrapping `goose run` wraps goose,
the adapter, `claude` and every command the lane's Bash runs. It is
installed and works unprivileged here already (§2). A container would
mean a runtime this host does not have, for one host. Anthropic's
sandbox-runtime covers the Bash tool path the owner's own constraint
rules out as insufficient. `OD-GSP-ISO-001-005` records the call.

### 5.3 What each tool needs, and how it is granted

| Tool | Needs | Granted by |
|---|---|---|
| `bash tests/run` | a writable `$TMPDIR`, no network | FR-006 |
| `pnpm` | `$CACHE/gates-tmp`, the registry | FR-006, FR-009 |
| `ollama` | `http://localhost:11434` | FR-009 |
| `git push`, `gh` | a credential, `github.com` | FR-007, FR-009, FR-012 |
| the provider | its own endpoint | FR-009 |

### 5.4 The credential gap, stated once

Scoped short-lived tokens are deferred (`OD-GSP-ISO-001-002`), so a
lane keeps a credential that can do everything the owner can do on
GitHub, passed in by environment only. Phase 2 narrows where that
credential is *read from*, not what it can do. FR-012 makes the
document say so rather than imply a guarantee the sandbox does not
give.

### 5.5 A sandbox that will not start

A wrap that fails to start never reaches a provider, which is already
the `local` class ENS-GSP-LADR-001 defines, and `local` already stops
with no same-rung retry, no swap and no circuit-breaker write. FR-010
adds no failure path beside the ladder; it names the one the ladder
has. The next rung would be wrapped by the same FR-005 and fail
identically, so stepping buys nothing.

## 6. Alternatives considered

- **Keep the host config and deny tools by name.** The host surface is
  11 skills, a plugin tree and a hook; a tool-name list does not cover
  a skill that only reads files. Rejected by drafter (proposed).
- **Copy `.credentials.json` into the lane directory.** A second copy
  of a live secret on disk, against H-04, for no gain over a symlink.
  Rejected by drafter (proposed).
- **A container runtime for phase 2.** None installed; a daemon and an
  image for one WSL2 host. Rejected by drafter (proposed).
- **Anthropic's sandbox-runtime alone.** The owner's own constraint:
  not a security boundary, and it does not cover the file tools or MCP
  servers. Rejected by owner.
- **Name the opt-out `LANE_SANDBOX`, as `LAUNCH_DIR` is named.** It
  would sit outside the family an operator greps and outside
  `tests/skill`'s drift guard. Rejected by drafter (proposed).
- **Scoped short-lived tokens now.** Deferred by the owner as S2.
  Rejected by owner.

## 7. Risks and failure modes

- **The credential symlink is wrong, so no `claude-acp` rung
  authenticates.** The ladder notices at once: `auth` stops rather than
  swapping. Loud by construction, and FR-002 asserts the symlink
  resolves.
- **A later adapter stops reading `CLAUDE_CONFIG_DIR`.** Nobody
  notices, until a host skill answers in a lane again. Accepted:
  FR-004's manual check is re-run when the adapter is upgraded.
- **`/mnt/c` is denied too widely and a storefront lane cannot read its
  own worktree.** The lane notices at once. FR-007 denies the mount
  except the lane's own worktree and clone.
- **The allowlist is too narrow and a lane cannot reach its
  provider.** The ladder notices, as `transient` or `local`. FR-009
  names the four destinations and FR-011 is the documented escape.
- **`GSP_SANDBOX=off` becomes the habit.** The owner notices, reading
  the incident log. Accepted: FR-011 writes one row per run, which is
  what makes the habit visible.
- **A lane writes inside its own worktree in a way phase 2 permits and
  the owner did not want.** Nobody notices. Accepted: the worktree is
  the lane's work product and must stay writable.
- **An agent ends another lane's process by matching its command line**
  (`pkill -f`, `killall`, `pgrep` piped to `xargs kill`), because every
  lane's `goose run` command line carries recipe parameters that
  repeat common substrings. On `claude-acp`, FR-013's deny stops the
  invocation; on `chatgpt_codex`, `dashscope` and `ollama`, nothing
  stops it short of the instruction FR-013 and FR-014 add, and FR-015
  keeps the victim's own incident row honest about what happened to
  it. Closed structurally only once phase 2's pid namespace lands.

## 8. Functional requirements

**FR-001.** Every `claude-acp` rung MUST run with `CLAUDE_CONFIG_DIR`
exported to a gsp-owned lane configuration directory, from
`goose_run`'s existing `claude-acp` arm of `run_env`. No other rung
receives it, and no second in-lane detection path is added.
*Acceptance:* `tests/` asserts the export reaches `goose` on a
`claude-acp` rung and is absent on every other rung.

**FR-002.** That directory MUST live under `$GSP_CACHE`, be created
mode 700, and hold exactly two entries gsp makes: a symlink to the
host's `.credentials.json` and a `settings.json` gsp writes. gsp MUST
NOT copy or re-serialise the credential (H-04). Creating that symlink
MUST be safe under two lanes starting in the same directory at once: a
link already resolving to the credential satisfies this step without
being touched again; otherwise gsp MUST create the link under a
temporary name in `$dir` and rename it into place, removing that
temporary name if it is still present once that completes, and the
step fails only if the link is still wrong afterward. `gsp clean` MUST
sweep any temporary name this step leaves behind, along with the
directory itself.
*Acceptance:* the listing is those two names, the symlink resolves, no
`skills/`, `plugins/` or `CLAUDE.md` is present and no temporary name
remains once this step returns, `gsp clean` removes the directory and
any temporary name left behind, and a case that starts this step
several times concurrently against one directory asserts every start
succeeds, the link is correct afterward, and no temporary name
remains.

**FR-003.** That `settings.json` MUST deny the file tools' writes to
`.git/hooks/**`, `.git/config`, `.claude/**`, `.goose/**`,
`.codex/**` and `.mcp.json` — the project-level MCP-server
registration §5.1 leaves reachable through the pinned `project`/
`local` settingSources — through `permissions.deny`, and MUST disable
hooks.
*Acceptance:* `tests/` asserts the six deny rules and the hook switch
in the file gsp writes.

**FR-004.** The suite MUST prove offline that a host skill is out of
reach — the host directory holds `gsp-operator`, the lane directory
holds no `skills/` — because the gate makes no model call. The
implementing PR body MUST additionally record one real `claude-acp` run
in which that skill does not resolve.
*Acceptance:* both assertions pass and the PR body carries that run's
output.

**FR-005.** Phase 2 MUST wrap every `goose run` invocation in
`goose_run` with one bubblewrap command, built as a prefix array beside
`run_env` so all four invocation shapes carry it, on writer and
reviewer lanes and on every rung.
*Acceptance:* `tests/` asserts the wrapper precedes `goose` in all four
shapes and that no shape is left unwrapped.

**FR-006.** Inside the wrap, only the lane's own worktree or reviewer
clone, the lane's own FR-002 directory under `$GSP_CACHE`, the gate
work directory (`gates_root`, `bin/gsp:6720`; default
`$GSP_CACHE/gates-tmp`), and `$TMPDIR` MUST be writable; every other
path, including `$GSP_CACHE/providers.json`, `$GSP_CACHE/incidents.log`,
`$GSP_CACHE/fallback.log` and every `review-pr<N>.lock`, MUST be
read-only.
*Acceptance:* a wrapped write to each of the four succeeds, a
wrapped write to `$HOME` and to `$MAIN` fails, and a wrapped write to
`$GSP_CACHE/providers.json` and `$GSP_CACHE/incidents.log` fails.

**FR-007.** Inside the wrap, `~/.ssh`, `~/.aws`, `~/.config/gcloud`,
`~/.azure` and `/mnt/c` MUST be unreadable, except the lane's own
worktree and clone paths where those fall under `/mnt/c`, and except
`~/.config/gh/hosts.yml`, bound read-only, which is the credential
FR-009's `github.com` destination and §5.3's `git push`/`gh` row need
and no other FR supplies.
*Acceptance:* a wrapped read of `~/.config/gh/hosts.yml` succeeds and
a wrapped write to it fails, a wrapped read of `~/.ssh` fails, and a
wrapped read of a lane path carved out of a denied mount succeeds.

**FR-008.** A reviewer lane's tree MUST be read-only inside the wrap,
its scratch going to `$TMPDIR` instead.
*Acceptance:* a wrapped write inside the review clone fails, and
`bash tests/run` still passes under the wrap from that clone.

**FR-009.** Egress MUST default to deny, with an allowlist of four
destinations: the model provider's endpoint, `github.com`, the package
registry and the host's `http://localhost:11434`.
*Acceptance:* a wrapped request to each of the four succeeds and a
wrapped request to any other host fails.

**FR-010.** A lane whose sandbox cannot start MUST NOT run: `gsp` MUST
exit non-zero, write one `sandbox` incident row naming the reason, and
step to no further rung. Kind `sandbox` joins `review`
(ENS-GSP-CALIB-001 FR-009), `round-cap` (ENS-GSP-CONT-001 FR-015) and
`refusal` (ENS-GSP-CONT-001 FR-019) as a kind a later unit added of its
own, and `bin/gsp:386-388`'s comment naming that set is extended with
it.
*Acceptance:* a stubbed wrapper that exits non-zero leaves no `goose`
call, one incident row and a non-zero exit, and `bin/gsp`'s
kind-enumeration comment names `sandbox` alongside the other three.

**FR-011.** `GSP_SANDBOX=off` MUST be the one opt-out, documented in
`gsp --help`'s `Env:` block with its default, and MUST write one
`sandbox` incident row per run that uses it.
*Acceptance:* `gsp --help` names the variable, and a run with it set
skips the wrap and writes exactly one row.

**FR-012.** This document MUST state, in §5.4 and nowhere else, that a
lane holds the owner's full-scope GitHub credential and that phase 2
narrows only where it is read from.
*Acceptance:* §5.4 carries that sentence and names
`OD-GSP-ISO-001-002`.

**FR-013.** No recipe listing the `developer` extension (shell) may
end a process by name or pattern: its instructions MUST state that it
never invokes `pkill`, `killall`, or `pgrep` piped to `xargs kill`,
and name the reason — another lane's command line can carry a
matching argument. On the `claude-acp` provider path, the lane's own
`settings.json` (FR-003) MUST additionally deny those three
invocations through three new `permissions.deny` Bash-command
entries, binding the instruction to a tool-level refusal there. The
other three provider paths `config.yaml` configures —
`chatgpt_codex`, `dashscope`, `ollama` — gain no equivalent:
`permission.yaml`'s `never_allow` denies a whole tool by name, not a
command pattern inside one, and denying the whole `shell` tool there
would also remove `bash tests/run`, `pnpm` and `git push`/`gh`, which
§5.3 already requires writable. Those three rely on the instruction
alone, which is why this requirement names each path rather than
stating one enforcement point.
*Acceptance:* `tests/` asserts every `recipes/*.yaml` listing
`developer` carries the no-kill-by-name sentence naming all three
commands; asserts the `claude-acp` lane's `settings.json` carries the
three new `permissions.deny` entries beside FR-003's six; and asserts
`permission.yaml` is unchanged, which is what makes the other three
paths instruction-only rather than tool-enforced.

**FR-014.** An agent MUST stop a background command it started itself
only by the process id its own start gave it, never by name or
pattern. Every recipe listing `developer` MUST say so in its
instructions, beside FR-013's sentence.
*Acceptance:* `tests/` asserts the same recipe set's instructions
carry a sentence restricting a self-started background stop to a
captured process id.

**FR-015.** `classify_out`'s 124 arm MUST read `killed`, not
`timeout`, when the elapsed seconds it is handed are more than 5s
under the budget it is handed — the same slack its 137 arm already
uses — because `timeout` only sends that signal itself once its own
clock expires, so an earlier 124 came from outside the lane. That
comparison MUST be performed by a new `libexec/` Python helper, with
its own `tests/` case exercising a stub `goose` ended by an outside
SIGTERM well inside a long budget, rather than by growing
`classify_out`'s own bash (the constitution's H-02). An early 137 —
elapsed seconds likewise more than 5s under budget — MUST be
classified `killed` as well, with the same immediate same-rung retry
and no circuit-breaker write. A `killed` attempt MUST be retried at
once on the same rung, as `transient` already is, and MUST NOT write
the provider circuit breaker. Its incident row MUST carry the class
`killed` and the elapsed seconds. Making `classify_out` and the
breaker's exclusion list act on this is a hand-off to
ENS-GSP-HARD-001 (§0.3); neither is edited here.
*Acceptance:* the new helper's own `tests/` case asserts `killed` for
an elapsed figure more than 5s under budget and `timeout` at or
within 5s of it, given only integers, with no provider and no
`bin/gsp` invocation, and asserts the same `killed` result for the
137 arm given an elapsed figure more than 5s under budget.

**FR-016.** The recipe parameters `goose_run` passes MUST NOT sit on
the long-running `timeout … goose run …` process's command line for
the whole of its run. `goose_run` MUST first call
`goose run --recipe <file> --params … --render-recipe` — a call that
only substitutes the template and exits, documented by `goose` itself
as printing the rendered recipe rather than running it — write its
output to a file, and then invoke the long-running
`goose run --no-session --recipe <rendered-file>` with no `--params`
flag at all. This narrows the exposure rather than removing it: the
short render call's own command line still carries the parameters for
the few seconds it runs. §4 names full removal — baking each
parameter into the temporary recipe's own `parameters[].default`
field instead — as a non-goal: the existing argv-length guard
(`param_bound`) is built around a value arriving through argv or
stdin, not a YAML file, and redesigning it is not part of this
amendment.
*Acceptance:* `tests/` stubs `goose` to record its own argv for both
calls, runs `goose_run` with a `--params` value containing the
literal substring `tests/run`, and asserts that substring is present
in the render call's recorded argv and absent from the run call's.
