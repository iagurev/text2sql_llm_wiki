# Join-Aware Retrieval

Join-Aware Retrieval addresses a specific failure in multi-table Text-to-SQL: individually relevant tables may not form a usable joined set. A retriever must consider query-table relevance and table-table compatibility together.

Source: [[Source Notes#Is Table Retrieval a Solved Problem]].

## Problem

A natural-language question may require several normalized tables, but the user usually does not name join keys. Standard retrieval can return tables that are semantically related to the question but cannot be joined to answer it correctly.

The paper argues that table retrieval is not solved for multi-table questions because the selected set must be relevant as a set, not just as independent tables.

## JAR Method

Join-Aware Retrieval reranks candidate tables with a mixed-integer programming formulation. It combines:

- Query-table relevance: how relevant each table or column is to the question.
- Table-table relevance: whether selected tables can plausibly connect.
- Sub-query coverage: whether parts of the user question are covered.
- Connectedness constraints: whether selected tables form a connected answer set.

The table-table relationship inference uses evidence such as column relationships, overlap, and foreign-key-like signals. The paper also includes a graph-based variant that uses gold foreign-key constraints for comparison.

## Results

The paper evaluates on Spider and BIRD. It reports that JAR improves retrieval F1 over DTR and Contriever baselines, with larger gains for queries requiring three or more tables. It also improves end-to-end execution accuracy on downstream Text-to-SQL compared with baseline retrieval. Reported top-line gains vary by dataset, baseline, and `k`, but the consistent finding is that adding table-table relevance improves over query-table-only reranking.

## Limits

The MIP formulation may have scalability issues. Foreign keys are not the whole problem: real join compatibility also depends on business semantics, grain, filters, bridge tables, and whether the join path represents the intended question.

## Design Implications

Production retrieval should keep a join graph or relationship index, but it should include more than declared database constraints. Query logs, lineage, verified queries, semantic-layer joins, and successful dashboard SQL can all provide join evidence.

## Open Questions

The paper focuses on benchmark table retrieval. Enterprise warehouses may need join-aware retrieval that also respects table tier, row-level security, freshness, and cost.

Related pages: [[Semantic Context and Retrieval]], [[Amazon Bedrock Text-to-SQL Architecture]], [[Text-to-SQL System Architecture]], [[Failure Modes and Guardrails]]
