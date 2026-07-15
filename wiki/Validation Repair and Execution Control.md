# Validation Repair and Execution Control

Validation, repair, and execution control turn generated SQL into a governed action. They are separate from generation: a model can produce plausible SQL, but a production system must decide whether it is executable, safe, authorized, efficient, and semantically acceptable.

Sources: [[Source Notes#Amazon Bedrock Text-to-SQL]]; [[Source Notes#Snowflake Cortex Analyst]]; [[Source Notes#Multi-Agent Text-to-SQL System]]; [[Source Notes#End-to-End Text-to-SQL Generation]]; [[Source Notes#Finch]]; [[Source Notes#X5 Text2SQL Analytics]].

## Validation Types

- Parser validation: SQL is syntactically valid in the target dialect.
- Schema validation: referenced tables, columns, aliases, and functions exist.
- Semantic validation: selected metric, grain, joins, and filters match retrieved context.
- Safety validation: no destructive statements, prompt-injection effects, or PII leakage.
- Performance validation: partition filters, bounded scans, acceptable query plan.
- Authorization validation: RBAC/RLS and entitlements are enforced before execution.
- Output validation: result shape, non-empty output, row count, and chart compatibility.

## Repair Loops

Snowflake uses compiler-backed error correction through core Snowflake services. Amazon Bedrock uses AST-level validators that return feedback and trigger retry loops. Distyl regenerates based on syntax and semantic execution feedback. X5 uses static checks before execution. Gazprombank routes failed verification back from SQL-Verifier-Agent to SQL-Generator-Agent.

Repair loops need budgets. Infinite repair can hide bad retrieval and increase cost. Failed repair should produce a transparent error, not an invented answer.

## Execution Control

Execution control includes:

- Injecting row-level filters.
- Applying query limits and timeouts.
- Blocking high-cost scans.
- Masking PII in result sets.
- Logging SQL, user identity, filters, validation outcomes, and result metadata.

Finch and Bedrock emphasize RBAC/RLS; Gazprombank emphasizes PII masking and encrypted audit; QueryGPT evaluates successful execution and non-empty output.

## Open Questions

Semantic validation remains least solved. A query can pass syntax, schema, safety, and performance checks while still answering the wrong business question.

Related pages: [[SQL Verification and Audit]], [[Safety Reliability and Correctness Metrics]], [[Production Trace Schema]], [[Failure Modes and Guardrails]]
