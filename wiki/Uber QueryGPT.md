# Uber QueryGPT

Uber QueryGPT is a broad SQL-authoring assistant for natural-language-to-SQL over Uber's data ecosystem. It evolved from simple RAG over a small set of SQL examples into a production system with workspaces, an intent agent, a table agent, column pruning, and a structured evaluation harness.

Source: [[Source Notes#QueryGPT]].

## Motivation and Scale

Uber's data platform handles about 1.2 million interactive queries per month, with Operations contributing about 36% of these queries. Query authoring can take around 10 minutes because users must find relevant datasets and write SQL. QueryGPT targets sufficiently reliable query generation in about 3 minutes.

## Early RAG Version

The first version vectorized the user's prompt and searched SQL samples and schemas with k-nearest-neighbor retrieval. It used seven Tier 1 tables and twenty SQL queries as its sample set, retrieving three relevant tables and seven SQL samples for few-shot prompting.

This approach ran into scale and context-window limits. Some Tier 1 table schemas contain more than 200 columns and can consume 40K-60K tokens. Several such tables could exceed the model context even when larger 128K-token models became available.

## Production Architecture

The current architecture introduces workspaces: curated collections of SQL samples and tables for business domains such as Mobility, Core Services, Platform Engineering, IT, and Ads. Users can also create custom workspaces when system workspaces do not fit.

Every prompt first passes through an intent agent that maps the question to one or more workspaces. A table-selection experience lets users accept or edit selected tables, responding to feedback that QueryGPT sometimes picked the wrong tables. A Column Prune agent removes irrelevant schema columns before generation to reduce token pressure.

The source argues that the intermediate agents improved accuracy because each specialized agent works on a narrower task: intent classification, table selection, or column pruning.

## Evaluation Harness

QueryGPT uses a manually curated set of real questions from logs, with verified intent, schemas, and golden SQL. It supports two evaluation modes:

- Vanilla: QueryGPT infers intent and datasets, generates SQL, then all outputs are evaluated.
- Decoupled: actual intent and datasets are injected so component-level performance can be measured without cascading earlier failures.

Signals include intent accuracy, table overlap, successful execution, non-empty output, and LLM-scored qualitative query similarity. "Run has output" catches cases where hallucinated literal values produce syntactically valid SQL with empty results, such as a wrong status value.

Uber does not over-index on roughly 5% run-to-run metric changes because LLM evaluation is nondeterministic. The team tracks longer-term error patterns and evolves the eval set as product usage changes.

## Adoption and Limits

In a limited release to Operations and Support, QueryGPT averaged about 300 daily active users, with 78% reporting that generated queries reduced the time they would have spent writing SQL from scratch.

Known unresolved challenges include table and column hallucination, varied prompt quality from detailed requests to short typo-heavy questions, and the expectation from users that queries should "just work."

## Open Questions

The source does not report a single end-to-end production accuracy number. QueryGPT is positioned more as an analyst productivity tool than as a fully autonomous governed analytics agent.

Related pages: [[Enterprise Analytics Agents]], [[Verified Query Retrieval]], [[Value Grounding]], [[Text-to-SQL Evaluation and Benchmarks]], [[SQL Verification and Audit]]
