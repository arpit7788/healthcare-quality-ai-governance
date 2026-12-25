# AI Intake Checklist

Copy this per use case. Intake is complete when every section has an answer or an explicit "not applicable, because…".

## 1. Problem and value
- [ ] Problem statement in one paragraph, without naming a model or vendor
- [ ] Current process, volume, and cost of doing nothing
- [ ] Expected benefit and how it will be measured (baseline first)
- [ ] Why AI, and why not a deterministic rule, query, or workflow change

## 2. Users and decisions
- [ ] Who uses the output, and what decision or action it informs
- [ ] Human in the loop: reviewer, override path, escalation
- [ ] Named accountable owner

## 3. Data
- [ ] Every input/output listed with classification (public/internal/confidential/PHI)
- [ ] Minimum-necessary justification; aggregates or synthetic data considered
- [ ] Approved environment for the highest classification involved
- [ ] Retention, deletion, and logging plan (logs are data too)

## 4. Risk
- [ ] Failure modes: wrong, incomplete, stale, biased, leaked — and impact of each
- [ ] Worst credible harm and mitigation
- [ ] Kill switch: who can stop it, how fast, what happens to in-flight work

## 5. Evaluation plan
- [ ] Ground-truth test set source (structured system of record, not model output)
- [ ] Metrics and pass thresholds set before building
- [ ] Regression set and re-run triggers (model, prompt, index, data change)

## 6. Review and approval
- [ ] Data/privacy review sign-off
- [ ] Risk review sign-off proportionate to impact
- [ ] Pilot scope, duration, and exit criteria
- [ ] Periodic review date set at approval, not remembered later
