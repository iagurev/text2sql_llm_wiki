# Verified Query Retrieval

Verified query retrieval uses known-good SQL or analyst-authored query patterns as reusable context for new Text-to-SQL requests. It works best when query history is structured by intent and business logic rather than retrieved as raw SQL text.

Sources: [[Source Notes#Snowflake Cortex Analyst]]; [[Source Notes#Pinterest Unified Context-Intent Embeddings]]; [[Source Notes#End-to-End Text-to-SQL Generation]]; [[Source Notes#QueryAnswerBird Part 1]]; [[Source Notes#How Anthropic Enables Self-Service Data Analytics with Claude]].

## Verified Queries

Snowflake Cortex Analyst lets data admins include verified queries in the semantic model. These are human-verified examples that Cortex Analyst retrieves when a new question is semantically similar. The verified query becomes a trusted pattern for joins, filters, aggregations, and metric definitions.

## Structured Query History

Pinterest's Analytics Agent converts historical SQL into high-level summaries, analytical questions, and detailed logic breakdowns. It then combines semantic intent embeddings with structural/statistical patterns such as joins, filters, aggregation logic, success rates, recency, and volume.

Distyl decomposes SQL examples into hierarchical CTE sketches and sub-expressions, partitions them by user intent, and retrieves examples before instructions and schema context. QAB uses few-shot SQL examples alongside table metadata, DDL, and business terminology.

## Negative Result: Raw SQL Access

Anthropic reports that giving the agent direct grep access to thousands of prior SQL files moved accuracy by less than one point. The information was often present but not usable because the agent could not map the new question to the right entity. This is the main caution: query history is raw material for curation, not automatically a reliable source of truth.

## Retrieval Features

A useful verified-query representation should include:

- Natural-language analytical intent.
- Required metrics and dimensions.
- Tables, columns, joins, and grain.
- Filters and valid values.
- Business exclusions and gotchas.
- Query freshness, owner, and success history.
- Whether the query was human-verified, dashboard-backed, or merely executed successfully.

## Open Questions

The sources do not define how to prevent stale verified queries from becoming misleading examples when metric definitions or table schemas change.

Related pages: [[Semantic Context and Retrieval]], [[Snowflake Cortex Analyst]], [[Pinterest Analytics Agent]], [[Distyl Analytics Insight Engine]], [[Semantic Layer and Skills]]
