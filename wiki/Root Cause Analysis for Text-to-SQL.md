# Root Cause Analysis for Text-to-SQL

Root cause analysis turns wrong answers into fixable engineering work. The goal is to determine whether a failure came from user-query understanding, data foundations, retrieval, prompt synthesis, validation, execution, answer synthesis, or production drift.

Sources: [[Source Notes#QueryGPT]]; [[Source Notes#How Anthropic Enables Self-Service Data Analytics with Claude]]; [[Source Notes#X5 Open-Source Models Text2SQL]]; [[Source Notes#ToolQA]]; [[Source Notes#Analysis of Text-to-SQL Benchmarks]].

## RCA Workflow

1. Preserve the full trace: original question, rewritten question, route, retrieved context, candidates, validation feedback, executed SQL, result, and answer.
2. Compare against gold or human-approved intent.
3. Identify the earliest wrong stage.
4. Assign an error taxonomy label.
5. Map the label to a fix path.
6. Add or update a regression case.
7. Update docs, retrieval indexes, prompts, skills, semantic definitions, or validators.
8. Re-run affected eval slices before deployment.

## Earliest-Wrong-Stage Principle

If the wrong table was retrieved, the SQL generator may look wrong but is not the root cause. If the correct SQL executed but the answer summary overclaimed, the root cause is answer synthesis. If the user question was ambiguous and no clarification was asked, fixing generation will not solve the problem.

## Source Patterns

QueryGPT visualizes generated SQL, error reasons, and performance metrics per question; this supports repeated-failure analysis. Anthropic ablates skill changes at PR granularity and records negative results to avoid re-running failed experiments. X5 uses error categories such as syntax, values, filtering, and aggregation to direct pipeline improvements. ToolQA's error analysis shows why argument-level tracing is necessary for tool-using agents.

## RCA Outputs

A useful RCA record should include:

- Failure summary.
- Expected business intent.
- Actual route, context, SQL, and answer.
- Earliest wrong stage.
- Error labels.
- User/business impact.
- Owner.
- Fix type.
- Regression test ID.
- Post-fix eval result.

## Open Questions

The sources do not provide an end-to-end RCA template, but their telemetry and error-analysis practices are enough to define one for future implementation.

Related pages: [[Production Trace Schema]], [[Error Taxonomies]], [[Regression Tracking and Feedback Loops]], [[Agent Workflow Metrics]]
