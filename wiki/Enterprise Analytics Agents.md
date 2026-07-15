# Enterprise Analytics Agents

Enterprise analytics agents are production systems that let business users ask data questions in natural language while the system retrieves context, generates or executes queries, validates results, and explains answers. Across the ingested sources, the durable pattern is that trustworthy analytics agents are not "LLM to SQL" wrappers; they are governed data products with retrieval, clarification, validation, feedback, and provenance loops. See [[Production Prior Art Map]] for a broader comparative map and [[Production Lessons and Negative Results]] for postmortem-style lessons.

## Core Pattern

The strongest enterprise systems make the LLM operate inside a constrained analytics stack. [[Anthropic Claude Analytics]] frames the main problem as mapping a user question to the correct governed entities rather than code generation; its reported gains come from canonical datasets, semantic-layer-first routing, skills, validation, and correction harvesting, not from SQL generation alone ([[Source Notes#How Anthropic Enables Self-Service Data Analytics with Claude]]). [[Snowflake Cortex Analyst]] similarly builds an agentic workflow around semantic models, classification, feature extraction, context enrichment, multi-model SQL generation, error correction, and synthesis ([[Source Notes#Snowflake Cortex Analyst]]). [[SiriusBI]] turns this into a full ChatBI product with knowledge management, multi-round clarification, SQL generation, execution, and downstream data insight generation ([[Source Notes#SiriusBI]]).

The case studies repeatedly converge on five layers:

- Governed data foundations: canonical datasets, semantic models, data marts, metadata, table tiers, ownership, freshness, and data-quality checks.
- Context retrieval: schema linking, value retrieval, verified query retrieval, query-history embeddings, GraphRAG, and domain-specific knowledge stores.
- Interaction control: intent classification, rejection of non-data requests, clarification when dimensions or metrics are missing, and multi-turn context completion.
- Execution safety: static SQL checks, AST validators, SQL compilers, row-level security, role-based access, PII masking, query limits, and audit logs.
- Evaluation and learning: offline evals, golden query comparison, regression tests, user corrections, execution feedback, and knowledge-base updates.

## Production Examples

Snowflake Cortex Analyst reports more than 90% SQL accuracy on real-world use cases by using semantic models, verified queries, relevant literals, multiple SQL generation agents, compiler-backed correction, and a final synthesizer ([[Source Notes#Snowflake Cortex Analyst]]). Its design highlights that raw physical schemas are often too messy for direct LLM prompting and that logical schema construction can hide warehouse complexity from the model.

Anthropic reports that about 95% of business analytics queries are automated with about 95% aggregate accuracy by requiring skills to route agents through governed sources, especially the semantic layer, before raw SQL ([[Source Notes#How Anthropic Enables Self-Service Data Analytics with Claude]]). The same source reports that unstructured raw access to thousands of prior SQL files moved accuracy by less than a point, while structured skills lifted accuracy above 95% in aggregate.

Uber has two complementary systems. QueryGPT targets broad SQL authoring and uses workspaces, intent routing, table selection, and column pruning to reduce search space ([[Source Notes#QueryGPT]]). Finch narrows the problem to finance with curated single-table marts, metadata aliases for columns and values, Slack integration, RBAC, and golden-query evaluation ([[Source Notes#Finch]]).

Pinterest treats analysts' historical SQL as reusable expertise. Its unified context-intent embeddings turn past queries into business-intent descriptions, then combine semantic retrieval with join, filter, aggregation, usage, recency, author, and governance signals ([[Source Notes#Pinterest Unified Context-Intent Embeddings]]). This is a bridge between "retrieve examples" and an institutional memory of validated analytical patterns.

X5 Tech's two Habr articles show the staged path from a one-table MVP to a hardened Text2SQL pipeline. The first system handled rewriting, relevance filtering, clarification, prompt construction, SQL generation, validation, execution, and visualization; the later iteration added Value Retriever, Column Retriever, masked few-shot retrieval, and a conclusion that pipeline design mattered more than model size alone ([[Source Notes#X5 Text2SQL Analytics]]; [[Source Notes#X5 Open-Source Models Text2SQL]]).

## System Matrix

| System | Primary scope | Context strategy | Control surface | Evidence captured in sources |
| --- | --- | --- | --- | --- |
| [[Snowflake Cortex Analyst]] | Semantic-model-grounded SQL answering | Semantic model, verified queries, relevant literals, logical schema construction | Classification, multiple SQL agents, compiler-backed correction, synthesizer | More than 90% SQL accuracy on real-world use cases and near 2x accuracy versus single-shot generation ([[Source Notes#Snowflake Cortex Analyst]]) |
| [[Anthropic Claude Analytics]] | Internal self-service business analytics | Canonical datasets, semantic-layer-first skills, correction harvesting | Skills, eval telemetry, adversarial review, provenance display | About 95% of business analytics queries automated with about 95% aggregate accuracy; unstructured raw SQL access added less than one point ([[Source Notes#How Anthropic Enables Self-Service Data Analytics with Claude]]) |
| [[Uber QueryGPT]] | Broad query authoring over the data platform | Workspaces, intent routing, table agent, column pruning | Table review by user, execution and non-empty output checks, LLM qualitative similarity | Targeted query-authoring time reduction from about 10 minutes to about 3 minutes; 78% of limited-release users reported time savings ([[Source Notes#QueryGPT]]) |
| [[Uber Finch]] | Finance conversational agent in Slack | Curated finance marts, semantic metadata, OpenSearch aliases for columns and values | RBAC, query validation, Slack progress updates, regression tests | Evaluates sub-agent accuracy, routing accuracy, end-to-end golden queries, and historical regressions ([[Source Notes#Finch]]) |
| [[Pinterest Analytics Agent]] | Enterprise asset discovery and Text-to-SQL | Historical SQL converted to intent embeddings plus structural/statistical query signals | Governance-aware ranking using table tier, freshness, documentation quality, usage, and author expertise | Reduced table footprint from about 400K to about 100K; supports 2,500+ users; reduced manual documentation work by nearly 70% ([[Source Notes#Pinterest Unified Context-Intent Embeddings]]) |
| [[SiriusBI]] | Full ChatBI workflow | Knowledge management, MRD-Q, dynamic one-step/two-step SQL generation, Data Insight tools | Strategy switching, MRD clarification, knowledge filtering, production feedback | Reports 97% SQL accuracy for Tencent Finance, 93% for Tencent Advertisement, 96% for Tencent Cloud, and 30.2% task-time reduction in a user study ([[Source Notes#SiriusBI]]) |
| [[X5 Text2SQL]] | Retail analytics service | Single mart first, then value retrieval, column retrieval, masked few-shot retrieval | Relevance checks, clarification, static SQL checks, self-refinement, chart routing | Later pipeline reports about 5% EX gain from Value Retriever and 20K to 10K prompt reduction from Column Retriever ([[Source Notes#X5 Open-Source Models Text2SQL]]) |
| [[QueryAnswerBird]] | Data-literacy and query-help product in Slack | Terminology, table metadata, DDL, few-shot SQL, logs, hybrid retrieval | Router Supervisor and task-specific chains | Uses automated tests, internal leaderboards, and more than 500 A/B tests; query generation returns reference SQL in about 30 seconds to 1 minute ([[Source Notes#QueryAnswerBird Part 1]]) |
| [[Amazon Bedrock Text-to-SQL Architecture]] | Reference cloud architecture for Text-to-SQL | GraphRAG over Neptune and OpenSearch plus business logic retrieval | Supervisor agent, RLS injection, function calling, AST validators, retry loops, CloudWatch | Reports simple SQL generation in about 3-5 seconds, excluding warehouse-query complexity ([[Source Notes#Amazon Bedrock Text-to-SQL]]) |

## Maturity Pattern

The systems form a practical maturity ladder rather than a single architecture:

1. SQL authoring assistant: helps analysts draft SQL but leaves final responsibility with the user. QueryGPT's table-review step and evaluation of execution/non-empty output fit this stage ([[Source Notes#QueryGPT]]).
2. Governed semantic agent: routes through canonical datasets, semantic layers, and verified examples before generating SQL. Anthropic and Snowflake are strong examples ([[Source Notes#How Anthropic Enables Self-Service Data Analytics with Claude]]; [[Source Notes#Snowflake Cortex Analyst]]).
3. Domain-specialized business agent: narrows the data scope and interface for a concrete function such as finance. Finch's curated finance marts and Slack workflow fit this pattern ([[Source Notes#Finch]]).
4. Enterprise memory layer: turns historical analyst work into reusable, governed retrieval signals. Pinterest's context-intent embeddings and Distyl's CTE-level example decomposition represent this stage ([[Source Notes#Pinterest Unified Context-Intent Embeddings]]; [[Source Notes#End-to-End Text-to-SQL Generation]]).
5. Full ChatBI platform: manages multi-turn intent, SQL, execution, and insight generation as one product. SiriusBI is the clearest source in this layer ([[Source Notes#SiriusBI]]).

## Design Heuristics

Use semantic-layer or curated-mart execution when the same metrics must be consistent across many users. This is the path emphasized by Anthropic, Finch, Snowflake, and SiriusBI, and it reduces the chance that natural-language synonyms map to incompatible business definitions.

Use historical-query retrieval when the organization has a large base of successful analytical work, but structure it first. Anthropic reports that raw access to historical SQL barely helped, while Pinterest and Distyl create intent-rich representations of prior SQL before retrieval ([[Source Notes#How Anthropic Enables Self-Service Data Analytics with Claude]]; [[Source Notes#Pinterest Unified Context-Intent Embeddings]]; [[Source Notes#End-to-End Text-to-SQL Generation]]).

Use full agentic exploration only when the task requires investigation across tools, follow-up questions, or insight synthesis. For routine deterministic jobs, the Gazprombank multi-agent source explicitly warns that agents are unnecessary overhead when a fixed workflow is sufficient ([[Source Notes#Multi-Agent Text-to-SQL System]]).

## Open Questions

The sources agree on architecture but not on where the optimal boundary lies between semantic-layer execution, generated SQL, curated query reuse, and free-form agentic exploration. There is also incomplete evidence on long-term maintenance costs: Anthropic reports skill drift without maintenance, Pinterest reports large documentation savings, and SiriusBI reports production feedback loops, but the sources use different metrics and deployment contexts.

Related pages: [[Production Prior Art Map]], [[Architecture Pattern Catalog]], [[Production Integration Patterns]], [[Text-to-SQL System Architecture]], [[Semantic Context and Retrieval]], [[Semantic Layer and Skills]], [[Verified Query Retrieval]], [[Value Grounding]], [[Failure Modes and Guardrails]], [[Analytics Agent Evaluation]]
