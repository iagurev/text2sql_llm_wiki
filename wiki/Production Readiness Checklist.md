# Production Readiness Checklist

Production readiness for analytics agents means the system can answer real users under governance, latency, cost, observability, and maintenance constraints. This checklist synthesizes requirements from the production sources.

Sources: [[Source Notes#How Anthropic Enables Self-Service Data Analytics with Claude]]; [[Source Notes#QueryGPT]]; [[Source Notes#Finch]]; [[Source Notes#Amazon Bedrock Text-to-SQL]]; [[Source Notes#SiriusBI]]; [[Source Notes#X5 Open-Source Models Text2SQL]]; [[Source Notes#Multi-Agent Text-to-SQL System]].

## Data and Context

- Canonical datasets or semantic layer exist for key metrics.
- Table metadata includes owner, grain, freshness, tier, lineage, descriptions, and valid values.
- Query-history examples are structured by intent, not raw SQL dumps.
- Value aliases and common business terms are indexed.
- Join paths or graph relationships are available for multi-table questions.

## Workflow

- Requests are classified before SQL generation.
- Ambiguous questions trigger clarification.
- Retrieval is typed by artifact class.
- SQL generation is constrained by schema, semantic definitions, and dialect.
- SQL is validated and repaired with bounded retries.
- Execution enforces RBAC/RLS independently of the LLM.
- Answers include provenance, freshness, and warnings.

## Evaluation

- Private eval set covers common questions, long-tail questions, ambiguous questions, negative prompts, multi-turn cases, values, joins, and permission-sensitive cases.
- Component metrics exist for intent, retrieval, value grounding, generation, validation, execution, answer quality, latency, and cost.
- Regression suite includes past production failures.
- Human review samples high-risk and high-confidence answers.

## Operations

- Prompts, skills, semantic docs, and evals are versioned.
- Trace schema captures route, context, model, SQL, validation, execution, and feedback.
- Correction harvesting updates docs and evals.
- Owners exist for domains, semantic definitions, indexes, and validators.
- Cost and latency are monitored by route.
- Incident response exists for wrong answers or data exposure.

## Open Questions

The checklist is synthesized from sources, not validated as a formal maturity model. Future wiki updates should add maturity levels and pass/fail examples from more production postmortems.

Related pages: [[Production Integration Patterns]], [[System Quality Attributes]], [[Agent Workflow Metrics]], [[Regression Tracking and Feedback Loops]]
