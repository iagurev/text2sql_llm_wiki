# Semantic Layer and Skills

Semantic layers and skills are control mechanisms that make analytics agents use governed business definitions before raw SQL. They reduce concept ambiguity, make retrieval more reliable, and create maintainable artifacts that can be versioned, evaluated, and reviewed.

Sources: [[Source Notes#How Anthropic Enables Self-Service Data Analytics with Claude]]; [[Source Notes#Snowflake Cortex Analyst]]; [[Source Notes#Finch]]; [[Source Notes#SiriusBI]].

## Semantic Layer

A semantic layer exposes governed metrics, dimensions, filters, and grain so an agent does not have to infer business logic from raw tables. Anthropic structurally requires agents to use the semantic layer first. If a question maps cleanly to a defined metric, the agent calls a function and returns the same number every governed surface should produce.

Snowflake Cortex Analyst uses a semantic model with business-facing metadata, verified queries, relevant literals, and instructions. The semantic model closes the vocabulary gap between business users and raw ETL schemas.

Finch uses a semantic layer over finance metadata and curated single-table marts, narrowing query complexity for finance users. SiriusBI stores domain knowledge and task materials in Knowledge Management, then retrieves them for MRD-Q and SQL generation.

## Skills

Anthropic's skills are markdown folders read by Claude on demand. The key pattern is pairwise:

- Knowledge skill: a top-level router that says to try the semantic layer first, then load domain reference files for tables, joins, columns, and gotchas.
- Runbook skill: a procedural guide that says how to clarify, find sources, run the query, and perform adversarial review.

This converts retrieval from open-ended warehouse search into controlled loading of curated documents.

## Why Raw Query History Is Not Enough

Anthropic's raw grep experiment gave the agent access to thousands of dashboard, transformation, and notebook SQL files. Accuracy moved by less than one point. The answer existed in the corpus about 80% of the time for wrong answers, but the agent still failed to map the new question to the right precedent.

This contrasts with [[Pinterest Analytics Agent]] and [[Distyl Analytics Insight Engine]], which structure query history into intent summaries, analytical questions, CTE sketches, and reusable patterns before retrieval.

## Maintenance

Semantic artifacts drift. Anthropic observed skill accuracy drift from about 95% to about 65% over a month without active maintenance. It colocated skill docs with transformation models and added review hooks so reporting-model changes require corresponding skill updates. Roughly 90% of data-model PRs include a skill change.

## Open Questions

The sources agree that semantic layers improve reliability, but do not define a standard schema for metric definitions, table grain, valid values, route triggers, and fallback logic across tools.

Related pages: [[Anthropic Claude Analytics]], [[Snowflake Cortex Analyst]], [[Semantic Context and Retrieval]], [[Verified Query Retrieval]], [[Failure Modes and Guardrails]]
