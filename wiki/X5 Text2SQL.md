# X5 Text2SQL

X5 Tech's Text2SQL work shows an industrial path from a constrained one-table MVP to a more hardened open-source-model pipeline. The key lesson is that retrieval and pipeline design produced more practical gains than simply increasing model size.

Sources: [[Source Notes#X5 Text2SQL Analytics]]; [[Source Notes#X5 Open-Source Models Text2SQL]].

## MVP Scope

The first prototype focused on one customer-checks data mart with about 150 columns and several billion rows. It avoided joins initially to reduce early failure modes while still testing the value of Text-to-SQL in real infrastructure.

The source emphasizes that DDL alone is weak schema context because it often lacks business explanations, column descriptions, and example values. X5 explored richer schema representations such as M-Schema and included documentation, metric rules, and few-shot examples in prompts.

## Pipeline

The first pipeline handled:

- Dialogue-history rewriting.
- Request relevance filtering.
- Clarification for missing period, metric, region, or invalid business entity.
- Prompt construction from schema, documentation, and few-shot examples.
- SQL generation.
- Static syntax checks.
- Execution.
- Output routing to text, table, or chart.

The system could ask clarifying questions when required information was missing or propose closest matching values when the user named an entity not present in the mart.

## Evaluation and Experiments

X5 used Execution Accuracy, LLM-as-judge with GPT-4o, and AST structural similarity. EX was sometimes too strict for realistic alternatives; LLM-as-judge gave comparable results to EX and accelerated manual validation; AST similarity detected syntax/structure but correlated poorly with semantic correctness.

The team tested Vanna as a baseline, getting about 50% on a larger 150-question validation dataset. PET-SQL-style few-shot and schema-linking experiments improved some settings but were not enough. Candidate generation improved accuracy: three or five candidates from Qwen-72B reached about 80%, and a heterogeneous multi-model ensemble reached up to 86%, but this was too resource-heavy for routine use.

SQLAlchemy-code generation performed worse than raw SQL because of library-version dependence, instruction-following issues, and extra transformation failure points. The selected architecture used Qwen-72B, retrieved few-shot examples, and self-refinement, reaching about 76% on internal benchmarks.

## Open-Source Model Hardening

The later article adds product constraints: messenger integration, text/table/chart output, and up to 15 seconds for the full SQL generation and execution cycle.

Value Retriever grounds filter values in actual table values and adds about 5% Execution Accuracy. Column Retriever uses vector search to reduce prompt context from about 20K to 10K tokens without quality loss. Masking variable values during few-shot retrieval improves few-shot selection by about 7%, because otherwise retrieval overfits to matching city or date names instead of query structure.

CoT few-shot and divide-and-conquer variants did not improve metrics in X5's setting. An 8B LoRA adapter trained on about 1,200 query-SQL pairs approached a larger model on the original table but generalized poorly to a new stores table, making per-table labeling unattractive.

## Open Questions

The X5 sources are unusually clear about negative results, but they remain focused on a narrow retail mart. The unresolved challenge is scaling to many tables and joins without losing the latency and maintainability benefits of the constrained MVP.

Related pages: [[Enterprise Analytics Agents]], [[Value Grounding]], [[Model Adaptation for Text-to-SQL]], [[Text-to-SQL Evaluation and Benchmarks]], [[SQL Similarity and Partial Correctness]]
