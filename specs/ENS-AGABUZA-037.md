# ENS-AGABUZA-037: Deterministic vs Model-based Checks for gsp Recipes

**Specification ID:** ENS-AGABUZA-037
**Status:** Proposed – binds nothing until ENS-AGABUZA-037-ADOPT is closed in `specs/README.md` §808.
**Version:** 1.0.0
**Date:** 2026-10-09
**Owners:** agabuza
**Governing and related specifications:** ENS-SDS-001, GSP_CONTEXT_AND_TOKEN_EFFICIENCY.md

## 0. Document control and precedence
### 0.1 Normative language     (MUST/SHOULD/MAY, per ENS-SDS-001)
- **MUST** list each check and classify it as *deterministic* (Python in `libexec/`) or *model-based* (classification via Ollama/Granite).
- **SHOULD** provide a brief rationale for each classification.
- **MAY** reference future refinements.

### 0.2 Scope of authority     (what this owns; what it leaves to others)
- Owns the classification of the eight `gsp` recipes listed in the problem statement.
- Leaves to other specifications the definition of the `libexec/` Python implementation details and the Ollama model configuration.

### 0.3 Relationship to <the documents it touches>
- Refers to `recipes/ready.yaml`, `recipes/wfcheck.yaml`, and the delegate instructions in `impl.yaml`, `pr-fix.yaml`, `pr-review.yaml`.
- Aligns with `GSP_CONTEXT_AND_TOKEN_EFFICIENCY.md` regarding token usage.

### 0.4 Adoption gate          (named owners + their open decisions)
- **Owner:** agabuza
- **Open decision:** Whether to remove delegate instructions from `impl.yaml`, `pr-fix.yaml`, `pr-review.yaml`.

### 0.5 Version history        (a 1.0.0 row)
| Version | Date       | Notes                     |
|---------|------------|---------------------------|
| 1.0.0   | 2026-10-09 | Initial proposal         |

## 1. Executive decision
The specification proposes to reclassify the eight `gsp` recipes as follows:

| Recipe | Deterministic / Model-based | Reason |
|--------|----------------------------|--------|
| ready  | Model-based                | Pass/fail gate requiring classification; kept on Ollama/Granite.
| wfcheck | Model-based                | Pass/fail gate requiring classification; kept on Ollama/Granite.
| route  | Deterministic             | Pure routing logic can be implemented in Python.
| crosscheck | Deterministic         | Structural validation can be coded.
| specscan | Deterministic           | Line-count and structural checks are deterministic.
| testdigest | Deterministic        | Digest generation is deterministic.
| intake  | Model-based                | Content classification requires model.
| prbody  | Model-based                | PR body validation requires model.

Additionally, the delegate instructions in `impl.yaml`, `pr-fix.yaml`, and `pr-review.yaml` are **removed** because they incur negligible benefit at a high token cost.

## 2. Problem and evidence
The problem statement reports usage metrics:
- 366 granite calls vs 11,365 shell calls (1:344 ratio).
- Delegate instructions in three recipes are rarely exercised.
Evidence from `recipes/`:
- `ready.yaml` and `wfcheck.yaml` contain Ollama model references.
- `impl.yaml`, `pr-fix.yaml`, `pr-review.yaml` contain delegate blocks.
- Other recipes (`route.yaml`, `crosscheck.yaml`, `specscan.yaml`, `testdigest.yaml`, `intake.yaml`, `prbody.yaml`) rely on model calls.

## 3. Current implementation assessment
- **Deterministic candidates**: `route.yaml`, `crosscheck.yaml`, `specscan.yaml`, `testdigest.yaml` already implement logic in `libexec/` (Python).
- **Model-based candidates**: `ready.yaml`, `wfcheck.yaml`, `intake.yaml`, `prbody.yaml` invoke Ollama/Granite.
- **Delegate instructions**: Present in `impl.yaml`, `pr-fix.yaml`, `pr-review.yaml` but unused.

## 4. Scope and non-goals
- Scope: Classification of the eight `gsp` recipes and removal of delegate instructions.
- Non-goals: Implementation of deterministic code (actual Python files) – only the specification outlines the intent.

## 5. Functional requirements  (<ID>-FR-001 onwards)
- **FR-001**: `ready` must remain model-based.
- **FR-002**: `wfcheck` must remain model-based.
- **FR-003**: `route` must be implemented deterministically in `libexec/`.
- **FR-004**: `crosscheck` must be implemented deterministically in `libexec/`.
- **FR-005**: `specscan` must be implemented deterministically in `libexec/`.
- **FR-006**: `testdigest` must be implemented deterministically in `libexec/`.
- **FR-007**: `intake` must remain model-based.
- **FR-008**: `prbody` must remain model-based.
- **FR-009**: Delegate instructions in `impl.yaml`, `pr-fix.yaml`, `pr-review.yaml` must be removed.

## N. Non-functional requirements
- **Performance**: Reduce Ollama calls by 99%.
- **Maintainability**: All deterministic checks live under `libexec/`.

---
**End of Specification**
