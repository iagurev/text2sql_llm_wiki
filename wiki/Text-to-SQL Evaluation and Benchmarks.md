# Text-to-SQL Evaluation and Benchmarks

Text-to-SQL evaluation is shifting from exact string matching on academic datasets toward workflow, robustness, efficiency, partial correctness, and enterprise realism. See [[Text-to-SQL Benchmark Landscape]] for the benchmark entities, [[Agent Workflow Metrics]] for stage-level metrics, and [[Query Affinity Score]] for one granular partial-correctness metric. The sources agree that a single aggregate score can be misleading unless the benchmark distribution and error types are understood.

## Standard Metrics

Exact Match (EM) compares predicted and reference SQL structure or clauses but underestimates valid alternative formulations. Execution Accuracy (EX) compares query results but can overestimate correctness when different logic happens to return the same table. Test-suite accuracy tries to evaluate semantic correctness through generated databases. BIRD's Valid Efficiency Score (VES) incorporates execution efficiency. ESM+ refines exact matching with SQL-rule checks for joins, `DISTINCT`, `LIMIT`, aliases, and schema checks ([[Source Notes#A Survey on Employing LLMs for Text-to-SQL]]).

Production sources add their own metrics. QueryGPT tracks intent accuracy, table overlap, successful execution, non-empty output, and LLM-scored qualitative similarity to golden SQL ([[Source Notes#QueryGPT]]). Finch compares generated-query results to golden-query results and evaluates supervisor routing accuracy and regressions ([[Source Notes#Finch]]). SiriusBI uses EX/VES on BIRD and Useful Execution Accuracy (UEX) for industrial BI datasets where intent equivalence matters more than string identity ([[Source Notes#SiriusBI]]).

## Evaluation Layers

| Layer | Question answered | Example metrics | Why it matters |
| --- | --- | --- | --- |
| Retrieval | Did the system fetch the right context? | table recall, column recall, value match accuracy, join-path validity, context-token budget | SQL generation cannot recover if the right assets are absent |
| SQL syntax and safety | Is the SQL executable and allowed? | parse rate, dialect validity, validator pass rate, blocked unsafe statements | Prevents avoidable runtime failures and governance incidents |
| SQL semantics | Does the query express the intended logic? | EM, EX, test-suite accuracy, VES, UEX, QAS, LLM judge | Captures correctness beyond string equality |
| Result quality | Is the result useful and interpretable? | non-empty output, row count sanity, freshness, result fingerprint, chart validity | Avoids technically valid but useless answers |
| Agent workflow | Did the full task succeed? | task completion, tool success, clarification quality, recovery from errors | Needed for multi-step analytics and data-discovery agents |
| Operational quality | Can the system run in production? | latency, token cost, warehouse cost, retry count, user correction rate | Determines adoption and maintainability |
| Business impact | Did the tool improve analysis work? | task-time reduction, self-service rate, user satisfaction, decision adoption | Measures value beyond benchmark accuracy |

## Benchmark Realism

The survey identifies a progression:

- Spider 1.0 tests complex cross-domain semantic parsing but is now largely handled by modern LLM systems.
- BIRD adds noisy values, external knowledge, database grounding, and efficiency.
- Spider 2.0 moves toward enterprise workflows with cloud/local databases, diverse SQL dialects, external knowledge, and operational tasks.

The survey notes that current LLMs excel on Spider 1.0, while BIRD and especially Spider 2.0 expose a large deployment gap; agent-based methods outperform non-agent methods on Spider 2.0, but overall execution accuracy remains low for real-world requirements ([[Source Notes#A Survey on Employing LLMs for Text-to-SQL]]).

The benchmark-analysis paper adds that model performance can only be interpreted alongside dataset properties: query complexity, schema references, operator distribution, content usage, and natural-language formulation affect scores ([[Source Notes#Analysis of Text-to-SQL Benchmarks]]).

## What Benchmarks Stress

Spider-style evaluation stresses compositional SQL and cross-domain schema generalization, but it can underrepresent messy warehouse assets, business metric ambiguity, access control, and iterative workflows. The survey notes that modern LLM systems perform strongly on Spider 1.0, making it less diagnostic for production readiness ([[Source Notes#A Survey on Employing LLMs for Text-to-SQL]]).

BIRD stresses database grounding, noisy values, external knowledge, and efficiency through VES. This makes it more relevant for retrieval and value-grounding questions, but still narrower than a deployed BI assistant that must manage permissions, documentation drift, and user clarification ([[Source Notes#A Survey on Employing LLMs for Text-to-SQL]]).

Spider 2.0 stresses enterprise-like interaction with real databases, SQL dialects, external knowledge, and operational tasks. The survey highlights that agent-based methods are stronger here, but overall execution accuracy remains low enough to show a large deployment gap ([[Source Notes#A Survey on Employing LLMs for Text-to-SQL]]).

InsightBench and ToolQA move beyond Text-to-SQL. InsightBench tests whether an agent can identify useful business questions and summarize planted insights; ToolQA tests whether an agent can use external tools instead of relying on memorized knowledge ([[Source Notes#InsightBench]]; [[Source Notes#ToolQA]]).

## Train/Test Splits

Finegan-Dollak et al. show that question-based splits can let the same SQL templates appear in train and test with different wording. This mainly tests robustness to paraphrase, not composition of unseen SQL. Their query-based split is harder and reveals poorer generalization. They also warn that variable anonymization removes an important task difficulty ([[Source Notes#Improving Text-to-SQL Evaluation Methodology]]).

This matters for enterprise systems because real users ask new combinations of filters, metrics, joins, and time windows. A benchmark that lets the model memorize query shapes is not enough evidence for deployment.

## Error Analysis

Useful evaluation should report not only pass/fail but where the query failed. The benchmark-analysis paper separates structural, operator, and variable match errors and finds variable prediction to be the primary error source in its Spider analysis ([[Source Notes#Analysis of Text-to-SQL Benchmarks]]). X5 separately classifies errors into syntax, values, filtering, and aggregation to direct pipeline improvements ([[Source Notes#X5 Open-Source Models Text2SQL]]).

## Dataset Construction

Production eval sets should be versioned like code. A robust set should include:

- Golden query pairs for common metrics, filters, and joins.
- Ambiguous questions that should trigger clarification rather than SQL.
- Negative prompts such as greetings, unsafe tasks, prompt injection, and out-of-domain questions.
- Entity/value variants, typos, aliases, and near matches.
- Multi-turn follow-ups that require history rewriting.
- Permission-sensitive cases for RBAC/RLS and PII masking.
- Regression cases harvested from user corrections and failed production traces.
- High-complexity queries with multiple joins, CTEs, nested subqueries, and dialect-specific behavior.

This aligns with Anthropic's offline eval telemetry and correction harvesting, Finch's historical-query regressions, and QAB's automated testing and internal leaderboards ([[Source Notes#How Anthropic Enables Self-Service Data Analytics with Claude]]; [[Source Notes#Finch]]; [[Source Notes#QueryAnswerBird Part 1]]).

## Agent and Analytics Benchmarks

Text-to-SQL is increasingly one component inside an analytics agent. [[InsightBench]] evaluates whether agents can move from a high-level business goal to useful questions, generated analysis, insight summaries, and actions ([[Source Notes#InsightBench]]). [[ToolQA]] evaluates whether agents can use external tools instead of memorized knowledge, revealing tool-composition and argument failures ([[Source Notes#ToolQA]]). The LLM agent evaluation survey supplies a broader taxonomy for behavior, capabilities, reliability, safety, and evaluation process ([[Source Notes#Evaluation and Benchmarking of LLM Agents]]).

## Production Metric Bundles

For a self-service analytics product, a single accuracy number should be replaced by a metric bundle:

- Correctness: EX/UEX, result-equivalence checks, LLM judge score, and partial-correctness metrics such as QAS.
- Grounding: table overlap, column recall, value-match accuracy, verified-query use, semantic-layer route rate.
- Safety: refusal precision/recall, blocked unsafe SQL, RBAC/RLS enforcement, PII mask rate, audit completeness.
- Usability: clarification acceptance, SQL edit rate, answer re-run rate, chart validity, user satisfaction.
- Efficiency: end-to-end latency, token cost, warehouse runtime, retry count, context size after pruning.
- Maintenance: eval drift, prompt/skill version failure rate, documentation freshness, correction backlog.

Anthropic, QueryGPT, Finch, X5, and SiriusBI each expose part of this bundle; none of the sources provides a complete standard, which is why cross-system comparison remains difficult ([[Source Notes#How Anthropic Enables Self-Service Data Analytics with Claude]]; [[Source Notes#QueryGPT]]; [[Source Notes#Finch]]; [[Source Notes#X5 Text2SQL Analytics]]; [[Source Notes#SiriusBI]]).

## Open Questions

There is no single accepted evaluation stack for production Text-to-SQL. The likely durable pattern is multi-layered: component metrics for retrieval, schema linking, value grounding, SQL execution, safety, latency, and output quality; plus end-to-end business-goal metrics and online correction monitoring.

Related pages: [[Text-to-SQL Benchmark Landscape]], [[Benchmark Design for Analytics Agents]], [[Agent Workflow Metrics]], [[SQL Quality Metrics]], [[SQL Similarity and Partial Correctness]], [[Query Affinity Score]], [[Analytics Agent Evaluation]], [[InsightBench]], [[ToolQA]], [[Failure Modes and Guardrails]]
