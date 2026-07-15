# Context Retrieval Pattern Catalog

Context retrieval is not one technique. Production Text-to-SQL systems retrieve different artifacts for different failure modes: semantic definitions, schemas, columns, values, joins, verified queries, historical patterns, domain docs, and user context.

Sources: [[Source Notes#Snowflake Cortex Analyst]]; [[Source Notes#Pinterest Unified Context-Intent Embeddings]]; [[Source Notes#QueryGPT]]; [[Source Notes#Finch]]; [[Source Notes#X5 Open-Source Models Text2SQL]]; [[Source Notes#Amazon Bedrock Text-to-SQL]]; [[Source Notes#QueryAnswerBird Part 1]].

## Retrieval Patterns

| Pattern | Retrieval target | Systems | Main metric |
| --- | --- | --- | --- |
| Semantic entity retrieval | Metrics, dimensions, filters, semantic-layer functions | [[Anthropic Claude Analytics]], [[Snowflake Cortex Analyst]], [[Semantic Layer and Skills]] | semantic-layer route rate, metric match |
| Workspace/domain routing | Business-domain-specific examples and tables | [[Uber QueryGPT]], [[Distyl Analytics Insight Engine]] | intent/workspace accuracy |
| Table retrieval | Candidate tables | [[Uber QueryGPT]], [[SiriusBI]], [[QueryAnswerBird]] | table recall/overlap |
| Column pruning | Relevant columns from large schemas | [[Uber QueryGPT]], [[X5 Text2SQL]] | column recall, context-token reduction |
| Value grounding | Literal values and aliases | [[Value Grounding]], [[Uber Finch]], [[Snowflake Cortex Analyst]] | value match, empty-result reduction |
| Verified query retrieval | Human-approved query patterns | [[Verified Query Retrieval]], [[Snowflake Cortex Analyst]] | example relevance, downstream EX/UEX |
| Intent embedding over query history | Analytical intent and reusable recipes | [[Pinterest Analytics Agent]] | retrieval relevance and adoption |
| GraphRAG | Entity-column-table relationships and business graph | [[Amazon Bedrock Text-to-SQL Architecture]] | connected asset recall, join-path validity |
| Hybrid data discovery retrieval | DDL, metadata, glossary, logs | [[QueryAnswerBird]] | answer quality by chain |

## Retrieval Orchestration

Most systems should not merge every artifact into one vector store. A robust retrieval plan first classifies the request, then queries specialized indexes, then reranks with governance and compatibility signals.

Example sequence:

1. Route domain or workspace.
2. Resolve semantic metric if available.
3. Retrieve candidate tables and columns.
4. Ground values and synonyms.
5. Check join path or graph connectivity.
6. Retrieve verified examples or query-history patterns.
7. Filter by permissions, freshness, tier, and ownership.

## Anti-Patterns

The main anti-pattern is raw, undifferentiated retrieval. Anthropic's raw SQL grep experiment barely improved accuracy. QueryGPT's early simple RAG hit token limits. QAB found LLM-generated metadata can hallucinate. Retrieval has to be typed, evaluated, and maintained.

## Open Questions

The sources do not settle the best merge/rerank algorithm across typed indexes. Pinterest uses governance-aware ranking, SiriusBI uses embedding, heat, and token-level similarity, and JAR uses MIP-based table reranking, but these are not directly comparable.

Related pages: [[Semantic Context and Retrieval]], [[Schema Linking and Table Selection]], [[Value Grounding]], [[Verified Query Retrieval]], [[Join-Aware Retrieval]]
