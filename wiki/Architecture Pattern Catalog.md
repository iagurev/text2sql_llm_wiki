# Architecture Pattern Catalog

Text-to-SQL architectures can be compared as reusable patterns rather than one-off systems. Each pattern defines how much autonomy the LLM receives, what context it sees, how SQL is produced, and where validation occurs.

Sources: [[Source Notes#A Survey on Employing LLMs for Text-to-SQL]]; [[Source Notes#Snowflake Cortex Analyst]]; [[Source Notes#SiriusBI]]; [[Source Notes#Amazon Bedrock Text-to-SQL]]; [[Source Notes#End-to-End Text-to-SQL Generation]]; [[Source Notes#QueryGPT]]; [[Source Notes#X5 Text2SQL Analytics]].

## Main Patterns

| Pattern | Representative pages | Strength | Weakness |
| --- | --- | --- | --- |
| Single-pass SQL generation | Early baselines, survey methods | Simple and low latency | Brittle on ambiguous schemas and business terms |
| RAG plus few-shot examples | Early [[Uber QueryGPT]], [[QueryAnswerBird]], Vanna in [[X5 Text2SQL]] | Easy to start and improves over empty prompting | Can retrieve wrong examples or overload context |
| Intent-routed workspace generation | [[Uber QueryGPT]], [[Distyl Analytics Insight Engine]] | Narrows examples and schema by domain | Requires maintained workspace/domain taxonomy |
| Semantic-layer-first execution | [[Anthropic Claude Analytics]], [[Snowflake Cortex Analyst]], [[Semantic Layer and Skills]] | Consistent metrics and low ambiguity | Requires governed semantic assets and human ownership |
| Logical-schema generation | [[Snowflake Cortex Analyst]] | Hides messy physical schema | Requires reliable logical-to-physical post-processing |
| SIR or intermediate representation | [[SiriusBI]] | Useful under cold-start or cross-domain conditions | Adds an extra representation to maintain and evaluate |
| Function-calling structured SQL | [[Amazon Bedrock Text-to-SQL Architecture]] | Reduces fragile post-processing | Still needs semantic validation |
| Candidate generation and synthesis | [[Snowflake Cortex Analyst]], [[X5 Text2SQL]] | Improves hard-query robustness | Higher latency, token, and GPU cost |
| Multi-agent governed workflow | [[Gazprombank Multi-Agent Text-to-SQL]], [[Multi-Round and Agentic Text-to-SQL]] | Clear role separation and auditability | More integration and observability burden |
| Post-SQL insight workflow | [[SiriusBI]], [[InsightBench]] | Supports analysis, not only query writing | Requires tool evaluation beyond SQL correctness |

## Comparison Criteria

Architectures should be compared by:

- Data readiness: semantic layer, metadata, query history, value indexes.
- Query complexity: single table, joins, nested SQL, multi-turn, insight generation.
- Governance risk: PII, finance, executive reporting, external sharing.
- Latency/cost budget: interactive chat, SQL authoring, offline report generation.
- Maintenance capacity: who owns prompts, skills, semantic definitions, evals, and indexes.
- Integration surface: Slack, notebook, BI tool, data catalog, web app, API, or MCP.

## Pattern Selection

For early MVPs, start with constrained schema, retrieval, validation, and user review. For governed metrics, prefer semantic-layer-first execution. For many-table warehouses, add table/column pruning and join-aware retrieval. For high-stakes domains, add SQL verification, audit, provenance, and human review. For full analytics assistants, evaluate the post-query insight layer separately.

## Open Questions

The sources provide several successful local optima but not a formal decision procedure for selecting an architecture under constraints. Future wiki work should add cost/latency estimates per pattern when sources provide them.

Related pages: [[Text-to-SQL System Architecture]], [[Prompt and Program Synthesis]], [[Validation Repair and Execution Control]], [[Human-in-the-Loop Review]]
