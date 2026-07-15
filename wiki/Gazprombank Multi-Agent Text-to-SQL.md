# Gazprombank Multi-Agent Text-to-SQL

The Gazprombank article describes a six-agent Text-to-SQL architecture for controlled enterprise deployment. Its emphasis is separation of responsibilities, on-premise control, mandatory safety verification, PII masking, audit logging, and choosing workflow mode when deterministic control is better than agentic flexibility.

Source: [[Source Notes#Multi-Agent Text-to-SQL System]].

## Agent Roles

The six agents are:

| Agent | Role | Typical tools | Output |
| --- | --- | --- | --- |
| Input-Guard-Agent | Input firewall for prompt injection, toxicity, PII, and topic checks | `prompt_injection_detector`, `pii_scanner`, `topic_filter` | Safety verdict |
| NLU-Agent | Intent analysis and entity extraction | NLP and intent extraction tools | Structured request |
| Schema-RAG-Agent | Semantic retrieval over schema and examples | vector search and schema linking | Tables, fields, and examples |
| SQL-Generator-Agent | SQL generation with a specialized LLM | SQL generation plugin and code formatter | Candidate SQL |
| SQL-Verifier-Agent | Safety and performance verification | SQL safety checks and `EXPLAIN` | Execution verdict |
| DB-Audit-Agent | Secure execution, masking, and audit | secure DB executor, PII masking, audit logger | Safe result and operation log |

## Security Posture

The article treats multi-level verification as mandatory. Input-Guard catches unsafe prompts before they reach generation, while SQL-Verifier checks every generated query before execution. DB-Audit masks personal data and writes encrypted operation logs. The source explicitly frames audit and PII masking as enterprise requirements rather than optional features.

The architecture is designed for on-premise deployment to keep control over corporate data. The source references GDPR and HIPAA compliance expectations.

## Relation to SQLCoder and Vanna

The article positions SQLCoder-style models as useful components for SQL generation, not complete solutions. The generator still needs upstream context from NLU and Schema-RAG and downstream safety from SQL-Verifier and DB-Audit.

It contrasts this with simpler RAG or Text-to-SQL frameworks where safety verification may be optional. In the multi-agent architecture, verification is part of the default path.

## Workflow and Event Modes

The article distinguishes agentic flexibility from deterministic workflow. When stable, predictable behavior is required, workflow mode executes explicit steps: direct functions, specific agents, sequential or parallel execution, and synchronous or asynchronous calls.

Event mode triggers workflows or multi-agent sessions from external events such as a new database record, incoming email, or CRM change. This extends the architecture from interactive Text-to-SQL into broader automation.

## Open Questions

The source is an engineering article rather than a benchmark paper. It provides a useful role model but does not report quantitative accuracy, latency, or safety-eval results.

Related pages: [[Multi-Round and Agentic Text-to-SQL]], [[SQL Verification and Audit]], [[Failure Modes and Guardrails]], [[Text-to-SQL System Architecture]]
