# ToolQA

ToolQA is a benchmark for evaluating whether LLMs can answer questions by using external tools rather than relying on memorized knowledge. It is relevant to analytics agents because Text-to-SQL systems increasingly call tools such as SQL engines, semantic layers, vector search, Python, charting, and export services.

Source: [[Source Notes#ToolQA]].

## Dataset

ToolQA contains data from eight domains and defines thirteen tools for interacting with external reference corpora. Each instance includes a question, answer, reference corpus, and available tool list. The dataset is curated through an automated three-phase process: reference data collection, question generation, and answer generation through tool programs.

Questions are divided into easy and hard. Easy questions require fewer tools; hard questions require more complex tool composition and reasoning.

## Baseline Results

Internal-knowledge baselines perform poorly because ToolQA questions are designed to require external references. ChatGPT and CoT prompting have success rates around 5% on easy questions and 2% on hard questions.

Tool-augmented methods perform better but remain weak. The best reported baseline reaches about 43.15% on easy questions and about 8.2% on hard questions. ReAct with GPT-3 is strong on easy questions; ReAct with GPT-3.5 is the best reported baseline on hard questions.

## Error Analysis

For ReAct on ToolQA, argument errors dominate: 44.56% of easy-question errors and 48.23% of hard-question errors. Other error types include infeasible actions, hallucination, wrong data source, too-long context, misunderstanding, and low-quality retrieval.

The paper highlights that hard questions cause more code-related tool errors, more hallucination, and more long-context failures because tool composition becomes harder.

## Relevance to Analytics Agents

ToolQA maps directly onto BI agent failure modes:

- Wrong tool: semantic layer vs raw SQL vs finance system vs export.
- Wrong arguments: wrong metric ID, table, date, value, or filter.
- Hallucinated observation: answer cites results that no tool returned.
- Context overflow: too many schema docs or tool descriptions.
- Low-quality retrieval: wrong table, log source, or reference document.

## Open Questions

ToolQA is not SQL-specific and does not cover enterprise access control, but it is valuable for testing tool orchestration beneath analytics agents.

Related pages: [[Analytics Agent Evaluation]], [[Multi-Round and Agentic Text-to-SQL]], [[SQL Verification and Audit]], [[Failure Modes and Guardrails]]
