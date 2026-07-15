# InsightBench

InsightBench is a benchmark for evaluating business analytics agents on multi-step insight generation rather than single-query answering. It tests whether an agent can select useful questions, analyze data, summarize insights, and recommend actions.

Source: [[Source Notes#InsightBench]].

## Dataset

InsightBench contains 100 enterprise-style tabular datasets derived from ServiceNow-like tables. The benchmark includes expert goals and planted insights. The source reports 475 insights across five key topics.

Insight types include descriptive, diagnostic, predictive, and prescriptive analytics. This makes the benchmark closer to a business analysis workflow than a single SQL or pandas question.

## Evaluation

InsightBench uses a two-way evaluation:

- Summary-level scoring: compares agent-produced insight summaries with ground-truth summaries.
- Insight-level scoring: compares individual predicted insights with ground-truth insights.

The primary evaluator is LLaMA-3-Eval, a G-Eval variant using LLaMA-3-70B. The paper uses LLaMA-3-Eval because it is open-source, avoids GPT endpoint cost and update variability, and follows G-Eval trends in the reported comparison.

## AgentPoirot

AgentPoirot is the paper's baseline analytics agent. It profiles datasets, generates targeted follow-up questions, runs analysis, interprets outputs, and summarizes insights. It is compared with a Pandas Agent baseline.

With GPT-4o, AgentPoirot reports an insight-level LLaMA-3-Eval score of 0.60 versus 0.54 for Pandas Agent, and a summary-level score of 0.44 versus 0.40. Replacing specific goals with a generic "find interesting trends" goal drops AgentPoirot's insight-level score from 0.60 to 0.40 and summary-level score from 0.44 to 0.33. Non-diverse follow-up questions also reduce performance.

## Relevance to Text-to-SQL

InsightBench shows that analytics agents should be evaluated on question selection, interpretation, and actionability, not only SQL correctness. A Text-to-SQL system can produce correct SQL but still fail to create useful analysis if it asks irrelevant follow-up questions or summarizes weak insights.

## Open Questions

InsightBench uses synthetic/planted insights, which makes evaluation tractable but may not capture messy live enterprise data, governance constraints, or organizational decision quality.

Related pages: [[Analytics Agent Evaluation]], [[Text-to-SQL Evaluation and Benchmarks]], [[ToolQA]], [[SiriusBI]]
