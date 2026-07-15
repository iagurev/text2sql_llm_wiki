# Regression Tracking and Feedback Loops

Regression tracking and feedback loops turn production usage into maintained knowledge. Without them, prompts, skills, semantic definitions, examples, and retrieval indexes drift as warehouses and business logic change.

Sources: [[Source Notes#How Anthropic Enables Self-Service Data Analytics with Claude]]; [[Source Notes#QueryGPT]]; [[Source Notes#Finch]]; [[Source Notes#QueryAnswerBird Part 1]]; [[Source Notes#End-to-End Text-to-SQL Generation]]; [[Source Notes#SiriusBI]].

## Source Patterns

Anthropic stores offline eval results as telemetry with skill version, git SHA, model ID, pass/fail, token count, and wall-clock time. It harvests stakeholder correction language into reference-doc PRs and eval cases.

QueryGPT tracks evaluation runs over time and avoids overreacting to about 5% nondeterministic run-to-run changes. Finch runs historical-query regressions before prompt or model changes. QAB built internal leaderboards and ran more than 500 A/B tests. Distyl updates its external knowledge set from user feedback and execution errors. SiriusBI uses production feedback loops to refine Knowledge Management and strategy selection.

## Feedback Sources

- User corrections in chat.
- Edited SQL.
- Failed SQL execution.
- Empty result despite successful execution.
- Validator failures.
- Human-review outcomes.
- Thumbs up/down.
- Repeated follow-up repairs.
- Drift in offline eval pass rate.
- Changes in data model or semantic definitions.

## Regression Case Lifecycle

1. Detect failure or correction.
2. Attach full trace and expected intent.
3. Label root cause.
4. Add to eval set or regression suite.
5. Fix docs, retrieval, prompt, skill, validator, or semantic definition.
6. Run before/after eval.
7. Record version and impact.
8. Monitor recurrence in production.

## Open Questions

The sources do not standardize how to prioritize correction backlog. High-risk domains, frequent queries, and failures with high user impact should likely rank first.

Related pages: [[Root Cause Analysis for Text-to-SQL]], [[Production Trace Schema]], [[Human-in-the-Loop Review]], [[Operational Cost and Performance Metrics]]
