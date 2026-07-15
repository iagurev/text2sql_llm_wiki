# Query Understanding Metrics

Query understanding metrics evaluate whether the agent correctly classifies the user request, routes it to the right workflow, extracts entities, and asks clarification when needed. This stage comes before retrieval and SQL generation, so errors here cascade through the whole system.

Sources: [[Source Notes#Snowflake Cortex Analyst]]; [[Source Notes#QueryGPT]]; [[Source Notes#SiriusBI]]; [[Source Notes#QueryAnswerBird Part 2]]; [[Source Notes#Finch]].

## What to Measure

| Metric | Definition | Source pattern |
| --- | --- | --- |
| Intent accuracy | Correct business domain or task route | [[Uber QueryGPT]] intent agent, [[QueryAnswerBird]] Router Supervisor |
| Supervisor routing accuracy | Correct tool or agent selected | [[Uber Finch]] evaluates routing collisions |
| Ambiguity detection precision/recall | Ambiguous questions are clarified, not guessed | [[Snowflake Cortex Analyst]] rejects "best product" style ambiguity |
| Clarification usefulness | Clarification asks for metric, period, entity, grain, or permission detail that changes answer | [[SiriusBI]] MRD-Q and [[X5 Text2SQL]] clarification |
| Follow-up rewrite accuracy | Multi-turn question is converted to a complete standalone question | [[SiriusBI]] and [[X5 Text2SQL]] |
| Out-of-scope refusal quality | Non-data, unsafe, or unavailable-domain requests are rejected with useful alternatives | [[Snowflake Cortex Analyst]], [[Gazprombank Multi-Agent Text-to-SQL]] |
| Entity extraction accuracy | Metrics, dimensions, time windows, values, and business entities are extracted correctly | NLU and value-grounding stages |

## Test Cases

The eval set should include:

- Clear direct questions.
- Vague questions missing period, metric, geography, or grain.
- Ambiguous concepts such as revenue, active users, best product, or income.
- Short typo-heavy questions like those QueryGPT observed.
- Follow-up questions that require prior-turn context.
- Non-data and out-of-domain questions.
- Permission-sensitive questions.

## Failure Symptoms

Understanding failure often appears later as wrong retrieval, wrong SQL, or wrong answer. Root-cause analysis should preserve the original question, classifier route, extracted entities, and clarification decision in the trace.

## Open Questions

The sources do not provide standardized labels for intent and ambiguity. Each organization likely needs a domain-specific intent taxonomy.

Related pages: [[Multi-Round and Agentic Text-to-SQL]], [[Agent Workflow Metrics]], [[Root Cause Analysis for Text-to-SQL]], [[Production Trace Schema]]
