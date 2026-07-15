# Semantic Context and Retrieval

Semantic context is the main reliability substrate for Text-to-SQL. The LLM needs to know which governed metric, table, column, literal value, join path, and business rule the user means. The sources show that retrieval quality is not just semantic similarity; it also depends on governance, freshness, usage patterns, and join compatibility. [[Context Retrieval Pattern Catalog]] and [[Schema Linking and Table Selection]] break this into narrower retrieval tasks.

## Context Types

The ingested sources use several distinct context classes:

- Semantic models and layers: governed metrics, dimensions, filters, and table exposures.
- Database metadata: table names, columns, types, primary/foreign keys, descriptions, sample values, owner, tier, freshness, and lineage.
- Business knowledge: glossaries, aliases, domain-specific acronyms, calculation rules, metric caveats, and standard hygiene filters.
- Historical patterns: verified queries, successful SQL logs, dashboards, notebooks, common joins, filters, aggregations, and CTE structures.
- Runtime data values: literal values and aliases used in `WHERE` clauses.
- User and conversation context: previous turns, selected tables, intent, domain/workspace, and permissions.

[[Snowflake Cortex Analyst]] retrieves [[Verified Query Retrieval|verified queries]] and relevant literals from semantic models to reduce hallucination and literal mismatch ([[Source Notes#Snowflake Cortex Analyst]]). [[Uber Finch]] stores natural-language aliases for both columns and values in OpenSearch, improving `WHERE` filter reliability in finance queries ([[Source Notes#Finch]]). [[X5 Text2SQL]] uses [[Value Grounding|Value Retriever]] to search actual table values for filter entities and reports a 5% Execution Accuracy gain; its Column Retriever halves prompt context from about 20K to 10K tokens without quality loss ([[Source Notes#X5 Open-Source Models Text2SQL]]).

## Retrieval Signal Matrix

| Signal | What it answers | Best use | Failure reduced | Sources |
| --- | --- | --- | --- | --- |
| Semantic metric and dimension definitions | Which business concept the user means | Reusable KPIs, finance metrics, canonical BI datasets | Concept-entity ambiguity | Anthropic, Snowflake, SiriusBI ([[Source Notes#How Anthropic Enables Self-Service Data Analytics with Claude]]; [[Source Notes#Snowflake Cortex Analyst]]; [[Source Notes#SiriusBI]]) |
| Table and column metadata | Which physical assets can answer the question | Schema linking and prompt pruning | Table/column hallucination | QAB, QueryGPT, SiriusBI ([[Source Notes#QueryAnswerBird Part 2]]; [[Source Notes#QueryGPT]]; [[Source Notes#SiriusBI]]) |
| Literal value retrieval | Which exact values should appear in filters | Entity names, categories, brands, geography, finance codes | Empty results and misspelled filters | X5, Snowflake, Finch ([[Source Notes#X5 Open-Source Models Text2SQL]]; [[Source Notes#Snowflake Cortex Analyst]]; [[Source Notes#Finch]]) |
| Verified query retrieval | Which known SQL pattern is similar | Reusing validated joins, filters, and aggregations | Missing business logic | Snowflake, Pinterest, Distyl, QAB ([[Source Notes#Snowflake Cortex Analyst]]; [[Source Notes#Pinterest Unified Context-Intent Embeddings]]; [[Source Notes#End-to-End Text-to-SQL Generation]]; [[Source Notes#QueryAnswerBird Part 1]]) |
| Join graph and table-table relevance | Which set of tables can be joined | Multi-table normalized schemas | Individually relevant but jointly unusable table sets | JAR, Bedrock GraphRAG, SiriusBI ([[Source Notes#Is Table Retrieval a Solved Problem]]; [[Source Notes#Amazon Bedrock Text-to-SQL]]; [[Source Notes#SiriusBI]]) |
| Governance and usage signals | Which asset is trustworthy | Large warehouses with duplicate or stale assets | Selecting stale, low-tier, or unowned tables | Pinterest, Anthropic ([[Source Notes#Pinterest Unified Context-Intent Embeddings]]; [[Source Notes#How Anthropic Enables Self-Service Data Analytics with Claude]]) |
| Conversation and user context | What the current user is allowed and likely trying to do | Follow-ups, workspace routing, RBAC | Lost context and unauthorized results | SiriusBI, QueryGPT, Finch ([[Source Notes#SiriusBI]]; [[Source Notes#QueryGPT]]; [[Source Notes#Finch]]) |

## Schema and Table Retrieval

Schema linking remains a central failure point. The LLM survey reports that schema-linking errors are among the most frequent error classes and describes LLM-based, similarity-based, and connectivity-based linking methods ([[Source Notes#A Survey on Employing LLMs for Text-to-SQL]]). The benchmark-analysis paper similarly shows that datasets with low exact schema references and hard-to-explain schema items produce many hallucinated schema elements ([[Source Notes#Analysis of Text-to-SQL Benchmarks]]).

[[Join-Aware Retrieval]] adds an important missing dimension. The "Is Table Retrieval a Solved Problem?" paper shows that a set of tables can be individually relevant but jointly unusable if they cannot be joined. Its JAR method improves retrieval and downstream execution by considering table-table relevance alongside query-table relevance, with larger gains for queries involving three or more tables ([[Source Notes#Is Table Retrieval a Solved Problem]]).

SiriusBI's table selection combines embedding recall, usage "heat" from warehouse history, and token-level table-column similarity; ablations show recall drops when embedding or heat signals are removed ([[Source Notes#SiriusBI]]). This aligns with Pinterest's governance-aware ranking, which fuses semantic similarity with table tiering, freshness, documentation quality, usage recency, query success rates, and author expertise ([[Source Notes#Pinterest Unified Context-Intent Embeddings]]).

## Query History as Knowledge

Query history is valuable only after it is structured. [[Anthropic Claude Analytics]] reports that raw grep access to thousands of historical SQL files improved accuracy by less than one point, because the agent still could not reliably map a new question to the right entity ([[Source Notes#How Anthropic Enables Self-Service Data Analytics with Claude]]). [[Pinterest Analytics Agent]] takes the opposite route: it converts historical SQL into business-intent summaries, analytical questions, and detailed logic descriptions, then embeds those descriptions and combines them with structural and statistical patterns ([[Source Notes#Pinterest Unified Context-Intent Embeddings]]).

Distyl similarly decomposes historical SQL into CTE-based examples and sub-expressions, then retrieves examples and instructions by intent during inference ([[Source Notes#End-to-End Text-to-SQL Generation]]). QAB builds daily-updated vector stores for business terminology, table metadata, DDL, and few-shot SQL examples ([[Source Notes#QueryAnswerBird Part 1]]).

## Index Design

The sources imply that a single vector index is too weak for production Text-to-SQL. A practical retrieval layer should separate indexes by artifact type and then merge ranked candidates:

- Business glossary index: aliases, acronym expansions, metric definitions, entity descriptions, and owner-reviewed explanations.
- Semantic model index: metrics, dimensions, filters, allowed joins, and exposures in the governed semantic layer.
- Schema index: table descriptions, column descriptions, data types, keys, sample values, lineage, ownership, freshness, and tier.
- Value index: normalized values and synonyms for high-cardinality filters, with exact-match and fuzzy-match paths.
- Query-history index: successful SQL represented as natural-language intent, stepwise logic, joins, filters, and aggregation patterns.
- Join graph: table-table relationships from foreign keys, lineage, query logs, and business rules.
- Evaluation memory: past failures, corrected SQL, rejected values, and benchmark cases derived from user corrections.

Pinterest's unified context-intent embedding design is the clearest example of structuring query history before embedding; QAB and Distyl similarly split terminology, metadata, DDL, SQL examples, instructions, and decomposed sub-expressions into retrievable artifacts ([[Source Notes#Pinterest Unified Context-Intent Embeddings]]; [[Source Notes#QueryAnswerBird Part 1]]; [[Source Notes#End-to-End Text-to-SQL Generation]]).

## Governance as Retrieval Signal

Governance is not only a compliance layer; it improves retrieval. Pinterest reduced table sprawl from about 400K tables to about 100K and uses table tiers and DataHub metadata to prefer trustworthy assets ([[Source Notes#Pinterest Unified Context-Intent Embeddings]]). Anthropic argues that canonical datasets reduce concept-entity ambiguity before the agent searches ([[Source Notes#How Anthropic Enables Self-Service Data Analytics with Claude]]). Amazon Bedrock's GraphRAG uses graph traversal to move from matched values to columns and tables, then ranks join paths and business logic for SQL generation ([[Source Notes#Amazon Bedrock Text-to-SQL]]).

## Retrieval Evaluation

Retrieval should be evaluated as its own subsystem, not only through final SQL accuracy. Useful component metrics include:

- Table recall at `k`: whether all gold tables appear in the selected set.
- Column recall at `k`: whether required metrics, dimensions, and filters appear after pruning.
- Join-path validity: whether the selected table set has a valid business join path, not just foreign-key connectivity.
- Value grounding accuracy: whether user entities map to valid literal values and avoid empty filters.
- Context efficiency: prompt tokens after pruning relative to accuracy. X5 reports reducing context from about 20K to 10K tokens without quality loss via Column Retriever ([[Source Notes#X5 Open-Source Models Text2SQL]]).
- Trust ranking: whether higher-tier, fresher, documented, and more frequently successful assets outrank weaker alternatives, as in Pinterest's governance-aware ranking ([[Source Notes#Pinterest Unified Context-Intent Embeddings]]).

## Open Questions

The unresolved tradeoff is whether widening context windows reduces the need for schema linking or simply moves the problem to ranking and attention. The survey notes that stronger models tolerate more irrelevant columns when context allows, but real warehouses still exceed context limits and retrieval remains operationally necessary ([[Source Notes#A Survey on Employing LLMs for Text-to-SQL]]).

Related pages: [[Context Retrieval Pattern Catalog]], [[Schema Linking and Table Selection]], [[Retrieval and Schema Metrics]], [[Text-to-SQL System Architecture]], [[Semantic Layer and Skills]], [[Value Grounding]], [[Verified Query Retrieval]], [[Join-Aware Retrieval]], [[Failure Modes and Guardrails]], [[Enterprise Analytics Agents]], [[Model Adaptation for Text-to-SQL]]
