# Failure Modes and Guardrails

The ingested sources describe Text-to-SQL failures as a combination of data ambiguity, retrieval failures, stale knowledge, unsafe execution, and misleading evaluation. Guardrails work when they reduce ambiguity before generation, constrain execution after generation, and feed errors back into maintained knowledge. [[Error Taxonomies]] and [[Root Cause Analysis for Text-to-SQL]] provide a more operational error-analysis layer.

## Main Failure Modes

Concept-entity ambiguity: users say "revenue", "active users", "income", or "best product" while the warehouse contains multiple plausible definitions. [[Anthropic Claude Analytics]] identifies this as a dominant source of wrong answers ([[Source Notes#How Anthropic Enables Self-Service Data Analytics with Claude]]). [[Snowflake Cortex Analyst]] and [[SiriusBI]] both use semantic models or knowledge-guided clarification to avoid guessing ambiguous metrics ([[Source Notes#Snowflake Cortex Analyst]]; [[Source Notes#SiriusBI]]).

Schema and value hallucination: models invent tables, columns, functions, or literal values. [[X5 Text2SQL]] reports hallucinated columns and empty-result filters before adding request classifiers and Value Retriever ([[Source Notes#X5 Open-Source Models Text2SQL]]). [[Uber QueryGPT]] also reports table and column hallucinations as an unresolved issue ([[Source Notes#QueryGPT]]).

Join and schema-linking errors: academic error analyses identify schema linking, joins, and variable prediction as major sources of failure ([[Source Notes#A Survey on Employing LLMs for Text-to-SQL]]; [[Source Notes#Analysis of Text-to-SQL Benchmarks]]). [[Join-Aware Retrieval]] shows that individually relevant tables may be unusable if they cannot be joined ([[Source Notes#Is Table Retrieval a Solved Problem]]).

Stale or poor documentation: Anthropic reports offline accuracy drifting from about 95% to about 65% over a month before skill maintenance became an engineering practice ([[Source Notes#How Anthropic Enables Self-Service Data Analytics with Claude]]). Pinterest addresses documentation scale through AI-generated docs, glossary propagation, and daily vector-index updates ([[Source Notes#Pinterest Unified Context-Intent Embeddings]]).

Tool-use failures: [[ToolQA]] finds frequent argument errors, wrong data-source choices, hallucinated observations, infeasible actions, long-context failures, misunderstanding observations, and weak retrieval ([[Source Notes#ToolQA]]). These errors map directly to analytics agents that call SQL, warehouse, charting, export, or Python tools.

## Failure Taxonomy by Stage

| Stage | Failure | Observable symptom | Primary mitigation |
| --- | --- | --- | --- |
| Intake | Prompt injection, PII request, non-data request, out-of-domain task | The system attempts SQL or tool use for an unsafe or irrelevant prompt | Input-Guard, request classifier, policy refusal, safe alternatives ([[Source Notes#Multi-Agent Text-to-SQL System]]) |
| Intent understanding | Wrong domain, missing metric, wrong output type | User receives an answer to a different business question | NLU agent, workspace routing, guided clarification ([[Source Notes#QueryGPT]]; [[Source Notes#SiriusBI]]) |
| Dialogue state | Follow-up loses previous filters or time window | "What about last month?" is treated as a new vague query | MRD-Q semantic completion, history rewriting ([[Source Notes#SiriusBI]]; [[Source Notes#X5 Text2SQL Analytics]]) |
| Semantic grounding | Ambiguous metric maps to wrong governed definition | Plausible but business-inconsistent result | Semantic-layer-first routing, canonical datasets, skills ([[Source Notes#How Anthropic Enables Self-Service Data Analytics with Claude]]) |
| Schema retrieval | Relevant table or column missing from context | SQL references a wrong table or invents a column | Table/column retrieval eval, context pruning, metadata enrichment ([[Source Notes#QueryGPT]]; [[Source Notes#QueryAnswerBird Part 2]]) |
| Value grounding | Literal is misspelled or not present in data | Empty result or silent filter mismatch | Value Retriever, literal aliases, closest-value clarification ([[Source Notes#X5 Open-Source Models Text2SQL]]; [[Source Notes#Finch]]) |
| Join selection | Individually relevant tables do not form a valid answer path | Wrong duplication, missing rows, or invalid SQL | Join-aware retrieval, graph traversal, join-path ranking ([[Source Notes#Is Table Retrieval a Solved Problem]]; [[Source Notes#Amazon Bedrock Text-to-SQL]]) |
| SQL generation | Syntax, dialect, aggregation, or filter error | Parser failure, execution failure, or wrong answer | Structured generation, SIR, few-shot examples, self-correction ([[Source Notes#SiriusBI]]; [[Source Notes#End-to-End Text-to-SQL Generation]]) |
| Execution | Unauthorized data, excessive scan, unsafe statement | Data leakage, high warehouse cost, compliance incident | RBAC/RLS injection, query limits, DB audit, masked output ([[Source Notes#Finch]]; [[Source Notes#Amazon Bedrock Text-to-SQL]]) |
| Answer synthesis | Correct result is misinterpreted or overclaimed | User takes an unsupported business action | Provenance, confidence warnings, chart/table routing, human sign-off for high-stakes answers ([[Source Notes#X5 Text2SQL Analytics]]; [[Source Notes#SiriusBI]]) |

## Guardrails

Input and intent controls:

- Reject non-data, unsafe, out-of-domain, and under-specified requests.
- Detect prompt injection and PII requests.
- Ask clarifying questions for missing metrics, dimensions, period, geography, or ambiguous terms.
- Route users to answerable alternatives instead of hallucinating.

Retrieval guardrails:

- Prefer governed semantic layers and canonical datasets before raw tables.
- Use table tiers, freshness, ownership, and documentation quality in ranking.
- Retrieve literal values from actual table contents or value aliases.
- Validate join compatibility when multiple tables are needed.
- Keep query-history examples structured by intent, not raw SQL dumps.

SQL guardrails:

- Validate schema references and column existence.
- Use SQL parsers, AST validators, compilers, `EXPLAIN`, dry runs, and bounded retries.
- Disallow destructive statements and unsafe scans.
- Inject row-level security and enforce user entitlements.
- Apply `LIMIT`, safe division, null handling, and dialect-specific constraints.

Output and governance guardrails:

- Show SQL, sources, table/date range, freshness, and confidence warnings.
- Mask PII and log audit trails.
- Offer human validation for high-stakes outputs.
- Harvest corrections into evals and documentation updates.

## Observability and Escalation

Guardrails need telemetry, or they become invisible. A useful production trace should record:

- Classifier decision, confidence, and refusal or clarification reason.
- Retrieved context versions, including semantic model, skill, metadata, examples, values, and prompts.
- SQL candidates, validator outcomes, execution errors, repair attempts, and final accepted query.
- Access-control filters, masked columns, row counts, runtime, cost, and warehouse status.
- User-visible warnings, feedback, edits, and whether the turn became a regression case.

Escalation should be deterministic. Examples:

- Ambiguous metric: ask a clarification question with governed metric options.
- Missing value match: show closest valid values rather than guessing.
- Validator failure after retry budget: return a transparent failure with trace and suggested narrowing.
- High-stakes domain or executive answer: require human validation, as Finch plans for executive-critical finance outputs ([[Source Notes#Finch]]).
- Stale semantic docs or skill drift: route to documentation maintenance, following Anthropic's finding that unmaintained skills drifted from about 95% to about 65% over a month ([[Source Notes#How Anthropic Enables Self-Service Data Analytics with Claude]]).

## Tradeoffs

Adversarial review can improve accuracy but costs latency and tokens. Anthropic reports a 6% accuracy lift in its eval set at the cost of 32% more tokens and 72% higher latency ([[Source Notes#How Anthropic Enables Self-Service Data Analytics with Claude]]). X5 reports multi-candidate, multi-model generation increased accuracy but was too resource-heavy to run on every query ([[Source Notes#X5 Text2SQL Analytics]]). This suggests routing by query complexity is preferable to uniformly expensive safeguards.

## Risk-Based Guardrail Routing

Not every query needs the same guardrail cost:

- Low risk: read-only exploration over public or sandbox data can use simpler validation and fast answer synthesis.
- Medium risk: governed BI metrics need semantic-layer routing, value grounding, SQL validation, and provenance.
- High risk: finance, compliance, PII, executive reporting, and externally shared analysis need RBAC/RLS, audit, regression checks, and human validation.
- High complexity: multi-table, cross-domain, or ambiguous requests should route to clarification, join-aware retrieval, candidate generation, and stronger review.

This explains why Snowflake, SiriusBI, X5, and Anthropic all use some form of routing, classification, or strategy switching rather than one uniform prompt for every request ([[Source Notes#Snowflake Cortex Analyst]]; [[Source Notes#SiriusBI]]; [[Source Notes#X5 Text2SQL Analytics]]; [[Source Notes#How Anthropic Enables Self-Service Data Analytics with Claude]]).

## Open Questions

Silent failure remains the hardest problem: a plausible wrong answer can be used without objection. Provenance footers, offline KPI checks, human sign-off for leadership-bound analysis, and correction harvesting mitigate but do not fully solve it ([[Source Notes#How Anthropic Enables Self-Service Data Analytics with Claude]]).

Related pages: [[Error Taxonomies]], [[Root Cause Analysis for Text-to-SQL]], [[Regression Tracking and Feedback Loops]], [[Semantic Context and Retrieval]], [[Value Grounding]], [[SQL Verification and Audit]], [[Text-to-SQL Evaluation and Benchmarks]], [[Analytics Agent Evaluation]]
