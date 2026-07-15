# Benchmark Design for Analytics Agents

Analytics-agent benchmarks should test more than final SQL. They need cases for intent routing, retrieval, value grounding, joins, validation, tool use, multi-turn memory, answer synthesis, safety, latency, and feedback loops.

Sources: [[Source Notes#Improving Text-to-SQL Evaluation Methodology]]; [[Source Notes#Analysis of Text-to-SQL Benchmarks]]; [[Source Notes#A Survey on Employing LLMs for Text-to-SQL]]; [[Source Notes#InsightBench]]; [[Source Notes#ToolQA]]; [[Source Notes#How Anthropic Enables Self-Service Data Analytics with Claude]].

## Benchmark Layers

| Layer | Cases to include |
| --- | --- |
| Query understanding | Clear, vague, ambiguous, typo-heavy, out-of-domain, unsafe, permission-sensitive |
| Retrieval | Gold tables, gold columns, values, join paths, semantic definitions, verified examples |
| SQL generation | Simple, complex, nested, join-heavy, aggregation-heavy, dialect-specific |
| Validation | Unsafe SQL, missing filters, unbounded scans, wrong schema, allowed alternatives |
| Execution | Empty results, large scans, timeouts, permission filters, result equivalence |
| Answer quality | Text summary, table, chart, provenance, warning, recommended action |
| Tool use | Correct tool, arguments, observations, retries, recovery |
| Multi-turn | Follow-ups with omitted metrics, periods, and filters |
| Regression | Past production failures and user corrections |

## Split Design

Finegan-Dollak et al. show that question-based splits can overstate generalization because equivalent SQL appears in train and test. Query-based splits better test unseen query structures. Variable anonymization can remove a real ambiguity challenge.

Production evals should also hold out domains, tables, time periods, and metric variants to detect overfitting.

## Public and Private Mix

Public benchmarks provide comparability: Spider, BIRD, Spider 2.0, ToolQA, and InsightBench each stress different capabilities. Private benchmarks provide relevance: domain-specific metrics, access controls, canonical datasets, user questions, and correction history.

## Open Questions

The sources do not provide a single benchmark format for combining SQL, tools, charts, semantic layers, and permissions. This is an open design area for production analytics-agent evaluation.

Related pages: [[Text-to-SQL Benchmark Landscape]], [[Agent Workflow Metrics]], [[Analytics Agent Evaluation]], [[Regression Tracking and Feedback Loops]]
