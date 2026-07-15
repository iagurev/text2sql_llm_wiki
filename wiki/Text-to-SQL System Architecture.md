# Text-to-SQL System Architecture

A production Text-to-SQL system is best modeled as a pipeline of constrained transformations around the LLM: normalize the user request, retrieve the right business and schema context, generate candidate SQL, validate and repair it, execute safely, and present the result in a user-appropriate form. [[Architecture Pattern Catalog]] compares the major pipeline variants, and [[Production Readiness Checklist]] turns the architecture into an operational checklist.

## Reference Pipeline

The common architecture across Snowflake, X5, Amazon Bedrock, QueryGPT, QAB, Distyl, SiriusBI, and Finch can be expressed as:

1. Request intake and classification: reject greetings, non-data requests, unsafe prompts, out-of-domain asks, and under-specified BI requests.
2. Dialogue normalization: rewrite follow-up questions into standalone analytical requests using recent conversation context.
3. Semantic grounding: retrieve metric definitions, table metadata, verified queries, literal values, domain glossary terms, and business rules.
4. Schema/table/column selection: reduce wide or numerous schemas to the assets likely needed for the query.
5. SQL generation: generate directly, use COT/decomposition, use a semantic intermediate representation, or generate multiple candidates.
6. SQL verification and repair: run static checks, compiler checks, `EXPLAIN`, execution-guided correction, semantic checks, and bounded retries.
7. Execution and governance: inject access-control filters, enforce limits, mask sensitive data, and log/audit operations.
8. Answer synthesis: return SQL, data, provenance, text summaries, tables, charts, and warnings.

[[Snowflake Cortex Analyst]] implements this with classification, feature extraction, context enrichment, multiple generation agents, logical schema construction, post-processing, compiler-backed error correction, and a synthesizer ([[Source Notes#Snowflake Cortex Analyst]]). [[X5 Text2SQL]] uses history rewriting, request relevance checks, clarification, prompt construction, SQL generation, static checks, execution, and visual-output routing ([[Source Notes#X5 Text2SQL Analytics]]). [[Amazon Bedrock Text-to-SQL Architecture]] adds GraphRAG, AST validators, RLS injection, test-time parallel compute, and response synthesis in a managed agent runtime ([[Source Notes#Amazon Bedrock Text-to-SQL]]).

## Component Contracts

| Component | Input | Output | Typical failure if missing | Source-backed examples |
| --- | --- | --- | --- | --- |
| Request classifier | Raw user message and conversation state | Route, refusal, or clarification need | Non-data requests or unsafe prompts reach SQL generation | Snowflake classification, X5 relevance filter, Gazprombank Input-Guard ([[Source Notes#Snowflake Cortex Analyst]]; [[Source Notes#X5 Text2SQL Analytics]]; [[Source Notes#Multi-Agent Text-to-SQL System]]) |
| Dialogue normalizer | User message plus prior turns | Standalone analytical question | Follow-ups lose metric, period, or entity context | SiriusBI MRD-Q and X5 history rewriting ([[Source Notes#SiriusBI]]; [[Source Notes#X5 Text2SQL Analytics]]) |
| Semantic retriever | Question, user/workspace/domain, permissions | Metrics, dimensions, glossary terms, verified examples, values | The model guesses business concepts or literal filters | Anthropic skills, Snowflake verified queries, X5 Value Retriever ([[Source Notes#How Anthropic Enables Self-Service Data Analytics with Claude]]; [[Source Notes#Snowflake Cortex Analyst]]; [[Source Notes#X5 Open-Source Models Text2SQL]]) |
| Schema selector | Grounded intent and candidate metadata | Ranked tables, columns, join paths | Wide-schema noise and table hallucination | QueryGPT table/column agents, SiriusBI table-selection signals, JAR join-aware reranking ([[Source Notes#QueryGPT]]; [[Source Notes#SiriusBI]]; [[Source Notes#Is Table Retrieval a Solved Problem]]) |
| SQL generator | Constrained prompt or intermediate representation | Candidate SQL plus rationale or structured function output | Invalid dialect, wrong joins, missing filters | Distyl COT/pseudo-SQL, Bedrock function calling, SiriusBI one-step/two-step strategy ([[Source Notes#End-to-End Text-to-SQL Generation]]; [[Source Notes#Amazon Bedrock Text-to-SQL]]; [[Source Notes#SiriusBI]]) |
| Verifier and repair loop | Candidate SQL, metadata, execution feedback | Accepted SQL or bounded retry | Syntax errors, unsafe scans, wrong schema references | Snowflake compiler-backed correction, Bedrock AST validators, Gazprombank SQL-Verifier ([[Source Notes#Snowflake Cortex Analyst]]; [[Source Notes#Amazon Bedrock Text-to-SQL]]; [[Source Notes#Multi-Agent Text-to-SQL System]]) |
| Execution governor | Accepted SQL and user identity | Authorized result set and audit record | Data leakage, PII exposure, runaway cost | Finch RBAC, Bedrock RLS injection, DB-Audit agent ([[Source Notes#Finch]]; [[Source Notes#Amazon Bedrock Text-to-SQL]]; [[Source Notes#Multi-Agent Text-to-SQL System]]) |
| Answer synthesizer | Result data, SQL, metadata, warnings | Text/table/chart/report plus provenance | Correct SQL still fails to communicate a business answer | X5 output routing, Bedrock response synthesis, SiriusBI Data Insight ([[Source Notes#X5 Text2SQL Analytics]]; [[Source Notes#Amazon Bedrock Text-to-SQL]]; [[Source Notes#SiriusBI]]) |

## Generation Strategies

The sources show four durable SQL-generation strategies:

- Single-pass generation: cheapest and simplest, but brittle on ambiguous or complex schemas.
- Decomposed generation: breaks the task into schema linking, difficulty/intent classification, generation, and refinement. The LLM survey identifies COT, least-to-most, decomposition, and autonomous agents as common workflow families ([[Source Notes#A Survey on Employing LLMs for Text-to-SQL]]).
- Candidate generation and selection: Snowflake uses multiple LLMs before a synthesizer; X5 tested self-consistency and multi-model candidates, reporting higher accuracy but too much cost and latency for universal use ([[Source Notes#Snowflake Cortex Analyst]]; [[Source Notes#X5 Text2SQL Analytics]]).
- Strategy switching: SiriusBI selects one-step fine-tuned generation when labeled data and domain similarity are high, and two-step Semantic Intermediate Representation when data is sparse or cross-domain ([[Source Notes#SiriusBI]]).

Distyl's Analytics Insight Engine is a compact example of decomposed production inference: query reformulation, intent classification, example selection, instruction selection, schema linking, COT plus pseudo-SQL generation, SQL generation, and self-correction up to three retries ([[Source Notes#End-to-End Text-to-SQL Generation]]).

## Pipeline Variants

Semantic-layer-first pipelines should be preferred when a governed metric API can answer the request. [[Anthropic Claude Analytics]] skills require agents to route through canonical datasets and semantic-layer functions before falling back to raw SQL, which makes correctness depend less on the model inventing business logic ([[Source Notes#How Anthropic Enables Self-Service Data Analytics with Claude]]).

Logical-schema pipelines are useful when physical warehouse schemas are too noisy. [[Snowflake Cortex Analyst]] generates against a logical schema and then post-processes into executable physical SQL, reducing exposure to low-level implementation detail ([[Source Notes#Snowflake Cortex Analyst]]).

GraphRAG pipelines are useful when entity-to-column mapping and join-path discovery are the bottleneck. [[Amazon Bedrock Text-to-SQL Architecture]] matches values, traverses graph relationships from values to columns and tables, and brings back business logic and join context before generation ([[Source Notes#Amazon Bedrock Text-to-SQL]]).

Intermediate-representation pipelines are useful when domain similarity is low or labeled examples are sparse. [[SiriusBI]] uses two-step SIR mode as a more controllable bridge between natural language and SQL under cold-start or cross-domain conditions ([[Source Notes#SiriusBI]]).

## Persistent State

A production architecture should persist more than final SQL:

- Question trace: original message, rewritten standalone query, detected domain, extracted entities, and clarification decisions.
- Context trace: selected semantic entities, tables, columns, values, examples, versions of docs/skills/prompts, and rejected alternatives.
- SQL trace: candidates, validators run, compiler or execution errors, repair attempts, and final query.
- Execution trace: user identity, access-control filters, runtime, row count, result fingerprint, cost, and audit metadata.
- Feedback trace: user correction, thumbs up/down, edited SQL, follow-up questions, and whether the issue became an eval case.

Anthropic's eval telemetry captures skill version, git SHA, model ID, pass/fail, tokens, and wall-clock time; Finch and QueryGPT use historical regressions and question-level result dashboards for similar maintenance loops ([[Source Notes#How Anthropic Enables Self-Service Data Analytics with Claude]]; [[Source Notes#Finch]]; [[Source Notes#QueryGPT]]).

## Output Layer

Several systems treat SQL as an intermediate artifact rather than the whole product. X5 classifies the output into text, table, or chart and then selects chart type and axes when needed ([[Source Notes#X5 Text2SQL Analytics]]). Amazon Bedrock synthesizes raw results into narrative answers while preserving query transparency ([[Source Notes#Amazon Bedrock Text-to-SQL]]). SiriusBI adds a Data Insight module that can perform attribution, forecasting, diagnosis, and report generation after SQL execution ([[Source Notes#SiriusBI]]).

## Deployment Surfaces

The interface shapes the architecture. Slack-based assistants such as Finch and QAB need progress updates, concise responses, and clear escalation paths ([[Source Notes#Finch]]; [[Source Notes#QueryAnswerBird Part 1]]). Query authoring tools such as QueryGPT can expose editable table selection and generated SQL before execution ([[Source Notes#QueryGPT]]). Embedded BI or ChatBI products such as SiriusBI need multi-turn state, report generation, and data-insight tooling after SQL execution ([[Source Notes#SiriusBI]]).

## Design Implication

The architecture should keep LLM autonomy narrow where correctness is safety-critical and broader where exploratory value matters. Deterministic validators, governed metadata, access controls, and retrieval boundaries are not add-ons; they define the operating envelope in which generation can be useful.

## Open Questions

The sources do not settle when to prefer query templates, semantic-layer APIs, fine-tuned models, or free-form SQL generation. The best choice appears domain-dependent: Finch favors curated finance marts, Anthropic prioritizes semantic-layer functions, Pinterest retrieves validated historical patterns, and SiriusBI dynamically switches based on labeled-data volume and domain similarity.

Related pages: [[Architecture Pattern Catalog]], [[Prompt and Program Synthesis]], [[Validation Repair and Execution Control]], [[Production Trace Schema]], [[Enterprise Analytics Agents]], [[Multi-Round and Agentic Text-to-SQL]], [[Model Adaptation for Text-to-SQL]], [[SQL Verification and Audit]], [[Failure Modes and Guardrails]]
