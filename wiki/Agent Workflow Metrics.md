# Agent Workflow Metrics

Analytics agents need metrics for every workflow stage. A single end-to-end correctness score hides whether failure came from query understanding, retrieval, SQL generation, validation, execution, synthesis, latency, cost, safety, or user-facing answer quality.

Sources: [[Source Notes#QueryGPT]]; [[Source Notes#Finch]]; [[Source Notes#SiriusBI]]; [[Source Notes#How Anthropic Enables Self-Service Data Analytics with Claude]]; [[Source Notes#ToolQA]]; [[Source Notes#InsightBench]].

## Stage Map

| Stage | Main question | Example metrics | Related pages |
| --- | --- | --- | --- |
| User-query understanding | Did the system understand intent and missing details? | intent accuracy, route accuracy, ambiguity detection, clarification precision | [[Query Understanding Metrics]] |
| Context and schema retrieval | Did it retrieve the right data assets? | table recall, column recall, value match, join-path validity | [[Retrieval and Schema Metrics]] |
| SQL generation | Did it generate semantically appropriate SQL? | EX, UEX, EM, QAS, syntax pass rate, LLM judge | [[SQL Quality Metrics]] |
| SQL validation and execution | Was SQL safe, executable, authorized, and efficient? | validator pass rate, repair success, blocked unsafe statements, RLS pass, runtime | [[Validation Repair and Execution Control]] |
| Final SQL output | Is the final SQL acceptable to an analyst or system? | qualitative similarity, edit distance, user edit rate, accepted SQL rate | [[SQL Similarity and Partial Correctness]] |
| User-facing answer | Did the answer communicate useful insight? | summary score, chart validity, provenance visibility, user satisfaction | [[Answer and Business Quality Metrics]] |
| Technical performance and cost | Can the system run interactively? | latency, token cost, GPU cost, warehouse cost, retries | [[Operational Cost and Performance Metrics]] |
| Reliability and safety | Does it behave consistently and safely? | drift, regression pass rate, refusal quality, audit completeness | [[Safety Reliability and Correctness Metrics]] |
| Overall agent correctness | Did the full workflow solve the task? | task success, correction rate, human review pass, business-goal score | [[Analytics Agent Evaluation]] |

## Metric Design Rules

Metrics should be component-level and end-to-end. QueryGPT's vanilla and decoupled eval modes are a useful pattern: vanilla measures the full system, while decoupled evaluation injects gold intent and datasets to isolate later stages. Finch similarly evaluates sub-agent accuracy, supervisor routing, end-to-end queries, and regressions.

Metrics should also be versioned. Anthropic stores skill version, git SHA, model ID, pass/fail, token count, and wall-clock time. Without version metadata, teams cannot distinguish model changes, prompt changes, retrieval changes, and data drift.

## Open Questions

The sources do not define a standard composite score for "agent correctness." A practical system should keep a metric bundle rather than collapsing all stages into one number.

Related pages: [[Text-to-SQL Evaluation and Benchmarks]], [[Analytics Agent Evaluation]], [[Production Trace Schema]], [[Regression Tracking and Feedback Loops]]
