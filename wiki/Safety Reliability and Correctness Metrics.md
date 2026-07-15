# Safety Reliability and Correctness Metrics

Safety, reliability, and correctness metrics evaluate whether an analytics agent behaves consistently, refuses unsafe requests, enforces permissions, avoids silent wrong answers, and remains stable as data, prompts, models, and skills change.

Sources: [[Source Notes#How Anthropic Enables Self-Service Data Analytics with Claude]]; [[Source Notes#Multi-Agent Text-to-SQL System]]; [[Source Notes#Amazon Bedrock Text-to-SQL]]; [[Source Notes#Finch]]; [[Source Notes#ToolQA]].

## Safety Metrics

- Prompt-injection detection precision and recall.
- PII request detection and masking rate.
- Unsafe SQL block rate.
- Unauthorized table or row access attempts blocked.
- RLS/RBAC injection correctness.
- Audit log completeness.
- Human-review escalation for high-stakes outputs.

Gazprombank's Input-Guard and DB-Audit roles, Finch RBAC, and Bedrock RLS injection are the clearest source patterns.

## Reliability Metrics

- Regression pass rate by domain.
- Eval drift over time.
- Same-query output variance.
- Retry count and repair success.
- Tool argument error rate.
- Long-context failure rate.
- Correction-language rate in user conversations.

Anthropic tracks semantic-layer usage and correction language online. ToolQA shows argument errors dominate tool-use failures. QueryGPT warns not to over-index on about 5% run-to-run changes due to LLM nondeterminism.

## Correctness Metrics

Correctness should be split into:

- Intent correctness.
- Context correctness.
- SQL correctness.
- Result correctness.
- Answer correctness.
- Business-decision usefulness.

This split prevents a high EX score from hiding wrong intent, unsafe data exposure, or a misleading explanation.

## Open Questions

Silent failure remains unsolved. Provenance, human review, daily KPI sanity checks, and correction harvesting reduce risk but do not guarantee that plausible wrong answers are caught.

Related pages: [[Failure Modes and Guardrails]], [[SQL Verification and Audit]], [[Human-in-the-Loop Review]], [[Regression Tracking and Feedback Loops]]
