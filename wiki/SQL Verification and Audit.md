# SQL Verification and Audit

SQL verification and audit are the safety boundary between generated SQL and production data. They catch syntax, schema, semantic, performance, and governance failures before users receive results or sensitive data leaks.

Sources: [[Source Notes#Amazon Bedrock Text-to-SQL]]; [[Source Notes#Snowflake Cortex Analyst]]; [[Source Notes#Multi-Agent Text-to-SQL System]]; [[Source Notes#X5 Text2SQL Analytics]]; [[Source Notes#QueryAnswerBird Part 2]]; [[Source Notes#Finch]].

## Verification Layers

Verification can be layered:

- Syntax verification: SQL parses in the target dialect.
- Schema verification: referenced tables, columns, functions, and aliases exist.
- Semantic verification: joins, filters, aggregations, grain, and metric definitions match retrieved context.
- Performance verification: scans are bounded, partitions are used, and query plans are acceptable.
- Security verification: destructive statements, unauthorized tables, PII, and prompt-injection effects are blocked.
- Execution verification: dry runs, `EXPLAIN`, compiler errors, and bounded retries repair obvious failures.

## Source Examples

Amazon Bedrock uses function calling to emit structured SQL and deterministic AST-level validators to flag risky operations, unbounded scans, missing filters, and incorrect aggregation logic. Validator feedback drives retry loops.

Snowflake Cortex Analyst uses core Snowflake services such as the SQL compiler to detect syntactic and semantic errors, then asks the LLM to correct them. Gazprombank's SQL-Verifier-Agent checks safety and performance before DB-Audit-Agent executes with PII masking and encrypted audit logs.

X5 performs static syntax checks before execution. QAB Part 2 splits query syntax verification into a column-name correction chain and a syntax/optimization chain. Finch validates finance queries and enforces RBAC before returning results.

## Audit Metadata

An audit record should include generated SQL, user identity, selected datasets, injected access filters, validation outcomes, execution status, row count, runtime, cost, masked fields, and output provenance. This enables incident investigation and turns production failures into regression cases.

## Open Questions

Semantic verification remains harder than syntax or access control. A query can be syntactically valid, authorized, and fast while still answering the wrong business question.

Related pages: [[Failure Modes and Guardrails]], [[Amazon Bedrock Text-to-SQL Architecture]], [[Gazprombank Multi-Agent Text-to-SQL]], [[Snowflake Cortex Analyst]], [[Analytics Agent Evaluation]]
