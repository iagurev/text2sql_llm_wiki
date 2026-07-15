# Analytics Agent Evaluation

Analytics agents must be evaluated beyond SQL correctness. A complete agent may need to choose questions, call tools, remember context, recover from errors, produce charts or summaries, and recommend actions under enterprise access and compliance constraints. [[InsightBench]] and [[ToolQA]] are the key ingested benchmark entities for this broader evaluation layer; [[Agent Workflow Metrics]] decomposes the production metric stack.

## Evaluation Taxonomy

The LLM agent evaluation survey provides a useful two-dimensional frame. Evaluation objectives ask what to evaluate: agent behavior, capabilities, reliability, and safety/alignment. Evaluation process asks how to evaluate: interaction mode, evaluation data, metric computation, tooling, and contexts ([[Source Notes#Evaluation and Benchmarking of LLM Agents]]).

For analytics agents, these map to:

- Behavior: task completion, output quality, latency, and cost.
- Capabilities: tool use, planning, memory, context retention, and multi-agent collaboration.
- Reliability: consistency, robustness, hallucination handling, and error recovery.
- Safety: fairness, harmful output prevention, compliance, privacy, role-based access, and auditability.

## Evaluation Pyramid

Analytics-agent evaluation should be layered:

1. Unit checks: parsers, SQL validators, prompt-injection filters, RLS injection, value normalizers, and chart-spec validators.
2. Retrieval checks: table/column/value recall, join-path validity, semantic-layer routing, and context-token efficiency.
3. Tool checks: function argument validity, tool selection, retry behavior, and observation parsing.
4. SQL checks: EM/EX/VES/UEX, result equivalence, partial correctness, and safety constraints.
5. Workflow checks: clarification quality, multi-turn memory, task completion, recovery from execution errors, and answer synthesis.
6. Business checks: user satisfaction, task-time reduction, correction rate, decision usefulness, and human sign-off outcomes.

The pyramid combines the Text-to-SQL benchmark layer with ToolQA's tool-use focus, InsightBench's multi-step insight focus, and the agent-evaluation survey's broader behavior/capability/reliability/safety taxonomy ([[Source Notes#ToolQA]]; [[Source Notes#InsightBench]]; [[Source Notes#Evaluation and Benchmarking of LLM Agents]]).

## Multi-Step Analytics

[[InsightBench]] is directly relevant because it evaluates high-level business analysis rather than single query answering. It uses 100 datasets with planted insights and asks agents to identify questions, derive descriptive/diagnostic/predictive/prescriptive insights, summarize findings, and recommend actions ([[Source Notes#InsightBench]]). It shows that goals matter: replacing specific goals with generic goals substantially reduces performance.

SiriusBI's Data Insight module is a production-style counterpart. It decomposes user insight requirements, prepares data through SQL, calls tools for attribution/forecasting/diagnosis, and generates reports. In the paper's financial-domain evaluation, the module reports 95% accuracy versus 83% for GPT-4o, 80% for Qwen2.5, and 75% for Command R+ ([[Source Notes#SiriusBI]]).

QAB Part 2 also expands from SQL generation into data discovery: query/table explanations, syntax checks, table and column usage guidance, and log-data utilization ([[Source Notes#QueryAnswerBird Part 2]]). This broadens evaluation from "is the SQL right?" to "does the agent help a user understand and use data assets correctly?"

## Benchmark Mapping

| Benchmark or source | What it tests well | What it does not fully cover |
| --- | --- | --- |
| Spider/BIRD/Spider 2.0 | SQL generation, database grounding, efficiency, enterprise-like SQL workflows | Business impact, user clarification, access control, and post-query insights |
| InsightBench | Multi-step business analysis, insight discovery, summary/action quality | Real enterprise permissions, live data quality, and human organizational context |
| ToolQA | Tool composition, tool argument formation, data-source choice, observation handling | SQL-specific schema complexity and BI governance |
| Agent evaluation survey | General taxonomy for behavior, capabilities, reliability, safety, and evaluation process | Concrete Text-to-SQL implementation details |
| QueryGPT/Finch/SiriusBI/Anthropic production evals | Real workflow signals, regressions, user feedback, domain-specific accuracy | Cross-system comparability because metrics differ by product and domain |

The implication is that no single benchmark can validate a production analytics agent. The eval suite should combine public benchmark comparability with private enterprise tests drawn from actual metrics, permissions, and user workflows.

## Tool Use

[[ToolQA]] demonstrates why component-level tool evaluation matters. Tool-augmented baselines perform far better than internal-knowledge-only LLMs, but the best baseline still reaches only about 8% on hard questions requiring more complex tool composition ([[Source Notes#ToolQA]]). The error breakdown - argument errors, wrong data source, hallucinated observations, context overflow, misunderstanding, and low-quality retrieval - should be checked in analytics agents that use SQL engines, semantic layers, vector search, Python, charting, and export tools.

## Tool Harness

A BI-agent tool harness should score each tool call before looking at the final answer:

- Tool selection: did the supervisor choose SQL, semantic layer, search, Python, charting, export, or clarification correctly?
- Argument correctness: were table names, metric identifiers, date ranges, filters, and limits valid?
- Authorization: did the tool call preserve user permissions and row-level rules?
- Observation parsing: did the agent read errors, empty outputs, row counts, and warnings correctly?
- Recovery: did the agent retry with a meaningful change or ask for clarification after failure?
- Hallucination control: did the answer only cite observed tool outputs?

ToolQA's main error classes map directly to these checks, while Finch's sub-agent, supervisor-routing, end-to-end, and regression evals show how domain systems can instantiate them ([[Source Notes#ToolQA]]; [[Source Notes#Finch]]).

## Online Evaluation

Production analytics agents need ongoing evaluation. Anthropic stores offline eval results as telemetry with skill version, git SHA, model ID, pass/fail, tokens, and wall-clock time, and monitors semantic-layer usage and correction language online ([[Source Notes#How Anthropic Enables Self-Service Data Analytics with Claude]]). Finch runs regression tests on historical queries before prompt or model changes ([[Source Notes#Finch]]). QueryGPT visualizes question-level run results to find repeated failures ([[Source Notes#QueryGPT]]).

## Telemetry Schema

Durable online evaluation needs consistent event fields:

- User context: domain, role, permissions, interface, and whether the user edited generated SQL.
- Request context: original question, rewritten question, detected intent, ambiguity flags, and selected output mode.
- Retrieval context: selected semantic entities, tables, columns, values, examples, join paths, and versions.
- Tool context: tool names, arguments, observations, failures, retries, and execution time.
- SQL context: generated SQL, validator results, execution status, row count, cost, result fingerprint, and warning flags.
- Answer context: chart/table/text/report output, provenance shown, confidence/warnings, and freshness.
- Feedback context: thumbs up/down, correction language, follow-up repair, user-edited SQL, and eval-case creation.

This schema is a synthesis of Anthropic's eval telemetry, QueryGPT's question-level run dashboards, Finch's regression harness, and the agent-evaluation survey's process dimensions ([[Source Notes#How Anthropic Enables Self-Service Data Analytics with Claude]]; [[Source Notes#QueryGPT]]; [[Source Notes#Finch]]; [[Source Notes#Evaluation and Benchmarking of LLM Agents]]).

## Human Review

Human review should be sampled and risk-based:

- Always review executive-critical, compliance-sensitive, externally shared, or finance-close outputs.
- Sample plausible high-confidence answers because silent semantic failure is harder to detect than syntax failure.
- Review disagreements among EX, LLM judge, QAS, and human intuition.
- Convert every confirmed failure into a regression case, documentation update, or retrieval improvement.

This matches Finch's planned human-in-the-loop validation for executive-critical answers and Anthropic's correction-harvesting loop ([[Source Notes#Finch]]; [[Source Notes#How Anthropic Enables Self-Service Data Analytics with Claude]]).

## Open Questions

Agent evaluation still lacks mature standards for business impact. Existing sources measure query accuracy, insight similarity, task time, user satisfaction, and correction signals, but not a unified "decision quality" metric. The most defensible approach is layered: component evals, end-to-end workflow evals, online correction monitoring, and human sign-off for high-stakes decisions.

Related pages: [[Agent Workflow Metrics]], [[Answer and Business Quality Metrics]], [[Safety Reliability and Correctness Metrics]], [[Production Trace Schema]], [[Enterprise Analytics Agents]], [[Text-to-SQL Evaluation and Benchmarks]], [[Multi-Round and Agentic Text-to-SQL]], [[Failure Modes and Guardrails]]
