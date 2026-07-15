# Retrieval and Schema Metrics

Retrieval and schema metrics evaluate whether the agent found the right context before SQL generation. They cover semantic definitions, tables, columns, values, joins, examples, and governance ranking.

Sources: [[Source Notes#QueryGPT]]; [[Source Notes#SiriusBI]]; [[Source Notes#Is Table Retrieval a Solved Problem]]; [[Source Notes#X5 Open-Source Models Text2SQL]]; [[Source Notes#Pinterest Unified Context-Intent Embeddings]].

## Core Metrics

| Metric | Meaning | Example source |
| --- | --- | --- |
| Table recall at `k` | Required tables appear in top-k retrieved tables | [[SiriusBI]] table selection uses Recall@5 |
| Table overlap | Retrieved table set overlaps with gold table set | [[Uber QueryGPT]] evaluation |
| Column recall | Required SELECT/WHERE/GROUP/JOIN columns appear after pruning | [[X5 Text2SQL]] Column Retriever |
| Value match accuracy | User values map to valid database literals | [[Value Grounding]] |
| Join-path validity | Selected table set can answer the query together | [[Join-Aware Retrieval]] |
| Verified-query relevance | Retrieved example matches intent and logic | [[Verified Query Retrieval]] |
| Context-token efficiency | Prompt context reduced without quality loss | X5 20K to 10K token reduction |
| Governance rank quality | Higher-tier, fresher, documented assets outrank weaker alternatives | [[Pinterest Analytics Agent]] |
| Knowledge retrieval recall | Required domain knowledge appears in context | [[SiriusBI]] KR Recall and schema-link recall |

## Decoupled Evaluation

Retrieval should be evaluated before SQL generation. QueryGPT's decoupled mode shows the pattern: give the generator gold intent and datasets to separate generation errors from earlier retrieval errors. For retrieval evaluation itself, compare retrieved assets against manually verified table, column, and value labels.

## Root Causes

Retrieval failure can mean:

- Wrong domain/workspace route.
- Correct table but missing columns.
- Correct column but wrong literal value.
- Good semantic match but stale or low-tier table.
- Individually relevant tables that cannot be joined.
- Correct prior SQL exists but was not structured for retrieval.

## Open Questions

Most public Text-to-SQL benchmarks evaluate final SQL rather than typed retrieval artifacts. Private production evals are necessary for retrieval metrics.

Related pages: [[Context Retrieval Pattern Catalog]], [[Schema Linking and Table Selection]], [[Join-Aware Retrieval]], [[Value Grounding]], [[Agent Workflow Metrics]]
