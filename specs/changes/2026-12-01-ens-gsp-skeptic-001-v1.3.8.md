| 1.3.8 | 2026-12-01 | Fix round (PR #233, taken under the |
| | | owner's standing delegation, ENS-WORKFLOW-001 FR-020, effect |
| | | on this PR's merge per H-07): a round that fails to start |
| | | now names its reason on the `skeptic-stop` row's detail |
| | | (FR-027, §5.9), leaving the per-head record unresolved so |
| | | the next run of the same lane resumes it; §5.9's exit-7 |
| | | refusal now also covers a fix-round entry-guard refusal and |
| | | prints the reason it did not finish; and FR-034's Acceptance |
| | | now checks the real `fix` entry guard with `pr-fix`'s model |
| | | call shimmed, not a stub. |
