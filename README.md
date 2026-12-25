# Healthcare Quality AI Governance

A generic, sanitized framework for governing AI use cases in regulated healthcare quality operations — the kind measured by programs such as HEDIS, CMS Star Ratings, QARR, and CAHPS. No employer, member, or operational data is included; adapt it to your own policies and counsel.

## Principles
1. **Governed before built.** Every use case passes intake before data access, not after a demo.
2. **PHI boundaries are architectural.** Decide where protected health information may flow, then enforce it in tooling — not in training slides.
3. **Evaluation is a gate, not a vibe.** A use case ships when it passes a pre-registered test set, and stays shipped while regression tests keep passing.
4. **Human accountability stays named.** Every automated output has an owner who can explain, override, and shut it off.
5. **Auditability by default.** Inputs, prompts/versions, outputs, and overrides are logged well enough to reconstruct a decision.

## Governance gates
| Gate | Question it answers | Exit evidence |
|---|---|---|
| Intake | Is this worth doing, and is AI the right tool? | Completed intake checklist |
| Data review | What data, what classification, what retention? | Data inventory + PHI boundary sign-off |
| Risk review | What happens when it is wrong? | Failure-mode list with mitigations |
| Evaluation | Does it meet the bar on a held-out test set? | Evaluation report vs pre-set thresholds |
| Pilot | Does it hold up with real users and workflow? | Pilot metrics + user feedback |
| Production | Who owns it, monitors it, and can stop it? | Owner, monitoring plan, kill switch |
| Periodic review | Is it still accurate, used, and compliant? | Scheduled re-evaluation |

## PHI boundaries
- Classify every input and output (public / internal / confidential / PHI) at intake.
- Minimum necessary: send the model the least identifying data that can do the job; prefer aggregates and synthetic examples for development.
- Approved environments only for PHI; no personal accounts, no unapproved plugins or connectors.
- De-identification is a reviewed process, not a find-and-replace.
- Retention and deletion follow the strictest applicable policy; logs are data too.

## Documents
- `ai-intake-checklist.md` — intake form and review checklist
- `evaluation-standards.md` — test-set, threshold, and regression standards
