# Snowflake Cortex Analyst

Snowflake Cortex Analyst is a semantic-model-centered analytics agent that answers business data questions by classifying the request, enriching context, generating SQL through multiple agents, correcting errors with Snowflake services, and synthesizing a final query. Its main lesson is that trustworthy self-service analytics depends on semantic governance and multi-stage validation, not a single LLM-to-SQL prompt.

Source: [[Source Notes#Snowflake Cortex Analyst]].

## Problem Framing

Snowflake frames the raw warehouse schema as insufficient for business users. Business vocabulary usually differs from ETL vocabulary, and raw tables may contain several versions of a metric such as sales. Cortex Analyst therefore requires a semantic model that exposes business-facing metrics, dimensions, and instructions before SQL generation.

The semantic model also raises the difficulty of the task: the model must follow all business instructions correctly, not merely generate syntactically valid SQL. This makes Cortex Analyst closer to a governed BI product than a generic Text-to-SQL parser.

## Agentic Workflow

The workflow has several named stages:

1. Classification agent: rejects ambiguous, non-data, non-SQL, or otherwise unsupported questions. For example, "best product" is rejected if the semantic model exposes multiple possible definitions of "best".
2. Feature extraction agent: identifies analytical features such as time-series, period-over-period comparison, rank calculation, or other BI patterns.
3. Context enrichment agent: retrieves relevant verified queries and relevant literals from the semantic model.
4. SQL generation agents: multiple LLMs generate candidates, with prompts tailored by extracted features.
5. Logical schema construction: agents generate SQL against a simplified logical schema before post-processing to the physical schema.
6. Error correction agent: Snowflake services such as the SQL compiler detect syntactic and semantic errors and drive repair loops.
7. Synthesizer agent: consolidates candidate SQL, literals, and verified queries into the final SQL answer.

## Grounding Mechanisms

Verified queries bring human analyst work into the semantic model. They are used as trusted patterns when a new question is semantically similar to a known-good query.

Relevant literal retrieval handles the gap between user wording and stored database values. A user may ask for "USA" while the database stores "United States of America"; Cortex Analyst performs semantic search over literals to reduce this common Text-to-SQL failure mode.

## Reported Results

The source reports more than 90% SQL accuracy on real-world use cases. It also reports that Cortex Analyst is close to 2x more accurate than single-shot SQL generation using a state-of-the-art LLM such as GPT-4o, and roughly 14% higher than another market Text-to-SQL solution.

## Design Implications

Cortex Analyst supports three reusable design rules:

- Reject ambiguity before generation when the system cannot choose a governed definition confidently.
- Hide messy physical schemas behind a logical schema when possible.
- Use model diversity and compiler-backed correction together; neither is enough alone.

## Open Questions

The source does not expose the internal benchmark suite in enough detail to compare directly with public datasets such as BIRD or Spider 2.0. It also does not quantify the cost of maintaining semantic models and verified queries.

Related pages: [[Enterprise Analytics Agents]], [[Text-to-SQL System Architecture]], [[Semantic Layer and Skills]], [[Verified Query Retrieval]], [[Value Grounding]], [[SQL Verification and Audit]]
