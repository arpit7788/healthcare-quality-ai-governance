# Evaluation Standards

Minimum bar before an AI use case touches regulated healthcare quality work, and the regression discipline that keeps it there.

## Test-set standards
- Ground truth comes from the structured system of record or expert adjudication — never from the model's own output.
- Cover the failure modes, not just the happy path: empty results, near-duplicates, stale data, oversized lists, ambiguous names, out-of-scope questions.
- Hold out the test set from prompt tuning; a set you tuned against measures memory, not quality.
- Version the test set alongside prompts and model versions.

## Metrics and thresholds
- Set pass thresholds at intake, before results exist to rationalize.
- Report completeness and precision separately for list/count questions; a fluent partial list is a failure, not a partial credit, unless it is explicitly labeled partial.
- Track refusal correctness: declining or routing to a structured query when the agent cannot verify is a pass.
- Prefer deterministic checks (anchors, exact values, set comparisons) over model-graded judging wherever the claim is checkable.

## Regression discipline
- Re-run the full set on any change: model, prompt, retrieval index, source data schema, or vendor version.
- A previously passing case that fails blocks release until explained.
- Add every production failure to the set (sanitized) so it can only happen once.

## Monitoring in production
- Sample outputs for human review on a schedule, weighted toward high-impact decisions.
- Watch input drift: new document types, renamed fields, volume spikes.
- Review date and owner are set at approval; expired review means paused, not grandfathered.
