# Error Taxonomies

Error taxonomies make Text-to-SQL and analytics-agent failures actionable. A useful taxonomy separates failures by workflow stage and by technical mechanism, so teams can decide whether to fix data foundations, retrieval, generation, validation, UI, or evaluation.

Sources: [[Source Notes#ToolQA]]; [[Source Notes#Analysis of Text-to-SQL Benchmarks]]; [[Source Notes#X5 Open-Source Models Text2SQL]]; [[Source Notes#How Anthropic Enables Self-Service Data Analytics with Claude]]; [[Source Notes#QueryGPT]].

## Stage-Based Taxonomy

- Intake failures: unsafe prompts, PII requests, out-of-domain tasks, greetings.
- Intent failures: wrong domain, missed ambiguity, missing clarification.
- Retrieval failures: wrong table, missing column, stale docs, wrong value, invalid join path.
- Generation failures: syntax, dialect, missing filter, wrong aggregation, hallucinated schema.
- Validation failures: validator misses semantic error or blocks valid query.
- Execution failures: timeout, empty result, excessive scan, permissions failure.
- Answer failures: wrong summary, wrong chart, missing provenance, overclaiming.
- Feedback failures: correction not captured, regression not added, docs not updated.

## Source-Specific Taxonomies

ToolQA identifies argument errors, infeasible actions, hallucination, incorrect data source, too-long context, misunderstanding, and low-quality retrieval. Argument errors are the dominant ToolQA error class: 44.56% of easy-question errors and 48.23% of hard-question errors for ReAct in the reported analysis.

The benchmark-analysis paper separates structural, operator, and variable errors. In its Spider analysis, variable prediction is the primary error source, followed by operator prediction, while structural mismatches are lower and more stable.

X5 classifies practical Text-to-SQL failures into syntax, values, filtering, and aggregation categories. Anthropic identifies entity ambiguity, staleness, and retrieval failure as the dominant analytics-agent failure modes.

## Taxonomy Design Rules

Each error label should imply an owner and fix path. For example, "wrong metric definition" points to semantic-layer governance; "missing literal value" points to value grounding; "table hallucination" points to schema retrieval or validation; "wrong chart axis" points to answer synthesis.

## Open Questions

The sources do not provide a shared error schema across academic Text-to-SQL and enterprise analytics agents. A future wiki pass could define a canonical JSON schema for error labels.

Related pages: [[Root Cause Analysis for Text-to-SQL]], [[Failure Modes and Guardrails]], [[Regression Tracking and Feedback Loops]], [[ToolQA]]
