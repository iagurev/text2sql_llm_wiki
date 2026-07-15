# Schema Linking and Table Selection

Schema linking maps natural-language entities to database tables, columns, values, and joins. In production systems it becomes table selection, column pruning, value grounding, and join-path selection under governance constraints.

Sources: [[Source Notes#A Survey on Employing LLMs for Text-to-SQL]]; [[Source Notes#Analysis of Text-to-SQL Benchmarks]]; [[Source Notes#Is Table Retrieval a Solved Problem]]; [[Source Notes#QueryGPT]]; [[Source Notes#SiriusBI]]; [[Source Notes#X5 Open-Source Models Text2SQL]].

## Why It Matters

The LLM Text-to-SQL survey identifies schema linking as one of the most frequent failure categories. The benchmark-analysis paper shows that datasets with low exact schema references and weak schema explainability cause hallucinated schema elements. QueryGPT reports table and column hallucinations as an unresolved issue. X5 added Column Retriever to cut prompt size while preserving quality.

## Subtasks

- Domain routing: choose workspace or business area.
- Table retrieval: find candidate tables that cover the request.
- Column linking: select metrics, dimensions, filters, and join keys.
- Value linking: map user entities to valid literal values.
- Join selection: choose a valid and business-correct join path.
- Schema compression: present only the useful parts of the schema to the generator.

## Source Implementations

[[Uber QueryGPT]] uses workspaces, an intent agent, user-editable table selection, and a Column Prune agent. [[SiriusBI]] combines embedding recall, usage heat, and token-level table-column similarity; its full table-selection method reports Recall@5 of 91.21. [[X5 Text2SQL]] uses Column Retriever to reduce prompt context from about 20K to 10K tokens without quality loss. [[Join-Aware Retrieval]] adds table-table relevance because individually relevant tables may not form a valid answer set.

## Metrics

Schema linking should be evaluated with:

- Table recall at `k`.
- Table precision or table overlap.
- Column recall for required SELECT, WHERE, GROUP BY, ORDER BY, and join columns.
- Join-path validity.
- Value-match accuracy.
- Context-token budget after pruning.
- Downstream SQL execution or UEX.

## Open Questions

The sources do not provide a unified schema-linking benchmark for enterprise warehouses with semantic layers, table tiers, RLS, and changing documentation.

Related pages: [[Context Retrieval Pattern Catalog]], [[Retrieval and Schema Metrics]], [[Join-Aware Retrieval]], [[Value Grounding]], [[Text-to-SQL Benchmark Landscape]]
