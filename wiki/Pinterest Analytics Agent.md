# Pinterest Analytics Agent

Pinterest's Analytics Agent uses governed data catalog metadata and unified context-intent embeddings over historical SQL to help analysts discover tables, reuse query patterns, and generate validated SQL. Its core contribution is turning analyst query history into searchable institutional memory.

Source: [[Source Notes#Pinterest Unified Context-Intent Embeddings]].

## Governance Foundation

Pinterest first reduced warehouse sprawl from roughly 400K tables to about 100K through standardization and cleanup. It launched a table governance and tiering program and used PinCat, an internal data catalog built on DataHub, as the system of record for table metadata.

This governance work gives the agent a preference order for trustworthy assets: table tiering, ownership, freshness, documentation quality, and established query patterns.

## Unified Context-Intent Embeddings

The agent transforms historical SQL into natural-language representations that capture analytical intent. For each query, an LLM generates:

- A high-level summary of business purpose and domain.
- Analytical questions the query could help answer.
- A detailed plain-English breakdown of query logic.

The analytical questions bridge future user questions to prior work. A user asking about "organic engagement by market" can match a historical query described as "non-promoted pin interaction rates by country" even when table names and surface wording differ.

## Structural and Statistical Patterns

Pinterest extracts hard facts from query history: validated join keys, filters, aggregation logic, table co-occurrence, success rates, usage recency, and volume. These are fused with governance metadata in ranking. A Tier 1 table with active ownership and fresh data should outrank a semantically similar deprecated or undocumented table.

The source gives an example where "engagement rate" at Pinterest means specific actions such as saves, clicks, and closeups divided by impressions, and "organic" excludes promoted content. Query history encodes such domain knowledge through repeated analyst patterns.

## Documentation and Vector Infrastructure

Manual documentation was too slow for a warehouse of this scale. AI-generated table descriptions reduced manual documentation effort by about 40%, and user surveys rated more than 75% of the descriptions as usable or better. Join-based lineage auto-tagged over 40% of scoped columns, and combined lineage/search propagation reduced overall manual documentation work by nearly 70%.

Pinterest also built reusable vector infrastructure. Teams define indexes with JSON schemas, Airflow validates and publishes them, and the service handles millions of embeddings over tables, queries, column descriptions, and documentation with daily incremental updates. The source says teams can go from zero to a production-grade vector index in days instead of weeks.

## Adoption

Within two months of launch, the Analytics Agent covered 40% of Pinterest's analyst population, with a goal of 50% by year-end. It became the number-one agent at Pinterest with 10x the usage of the next most-used agent.

## Open Questions

The source emphasizes retrieval and adoption but does not provide a direct SQL execution-accuracy benchmark. It also leaves open how much human review is required to keep generated documentation and query-derived patterns reliable.

Related pages: [[Enterprise Analytics Agents]], [[Verified Query Retrieval]], [[Semantic Context and Retrieval]], [[Text-to-SQL System Architecture]], [[Text-to-SQL Evaluation and Benchmarks]]
