id: OD-GSP-INDEP-001-005
title: May this unit amend ENS-GSP-TELE-001's registry validator and test?
status: proposed
decided_by: owner (delegated; drafted here for ratification)
date: none
scope: ENS-GSP-INDEP-001 FR-001, FR-002
supersedes: none
enforced_by: tests/run (tests/telemetry's own eight-field assertions)
revisit_when: a third unit needs a ninth registry field, which would make …
---
**revisit_when:** a third unit needs a ninth registry field, which would
make the registry a shared schema worth owning somewhere other than
inside the specification that first needed it

**Proposed: yes, and it is required rather than optional.** The problem
statement says the `family` field is "owned by ENS-GSP-TELE-001; note
the touch". A note is not enough: the touch is a gate failure unless
three files change together.

- `libexec/gsp-models` fixes `FIELDS` at seven names, and `libexec/gsp-models`
  reports `unknown field(s)` for anything outside it. The committed
  registry with a `family` added fails its own lint.
- `tests/telemetry` runs that lint against the committed
  registry, so the failure reaches `bash tests/run` — the H-01 gate.
- `tests/telemetry` independently asserts `set(e) == FIELDS`
  against its own seven-name literal, so fixing only the helper leaves
  the suite red.

FR-002 therefore amends all three in the implementing change, plus the
lint's summary line (`libexec/gsp-models:RegistryError`, "all seven fields") and
the module docstring's field block. It also adds one `families`
subcommand to the same helper, so the registry stays the single reader
of its own data and no second family table can drift (the failure mode
ENS-GSP-TELE-001 FR-001 was written to end).

The boundary that is kept: nothing in `gsp usage`'s tier or cost
arithmetic reads `family`, and `rate_known`, `cost_source` and the
three cost fields are untouched. ENS-GSP-TELE-001's requirements keep
their meanings; what changes is the arity of a tuple and the literal in
a test.

The rejected alternative — a second file, `libexec/families.json`,
owned entirely by this unit — avoids touching another specification's
files and was rejected because it puts two facts about one model in two
places that nothing keeps in step. The registry already exists to be
"the ONE place that says what a model is" (`libexec/gsp-models`'s own
docstring), and who trained its weights is such a fact.

This record exists so the touch is ratified rather than discovered in
review. The alternative reading — that the owner meant a mere comment —
is not available: it does not produce a repository whose gate passes.
