# Query Affinity Score

Query Affinity Score is a partial-correctness metric for Text-to-SQL that combines semantic similarity between SQL queries with similarity between their execution-result tables. It is designed to expose differences that binary Exact Match and Execution Accuracy hide.

Source: [[Source Notes#Redefining Text-to-SQL Metrics]].

## Definition

QAS combines two components:

- `S_C`: semantic similarity between generated and reference SQL using code-oriented embeddings and cosine similarity.
- `S_T`: table similarity between generated and reference execution results, using normalized edit-distance comparisons across table columns.

The score is:

```text
QAS = (1 - w) * S_C + w * S_T
```

The paper selects `w = 0.5` in its experiments, giving equal weight to code-level semantics and result-table similarity.

## Why It Exists

Exact Match penalizes valid alternative SQL. Execution Accuracy can over-reward a query that happens to produce the same result on one database state and under-reward a query that is partially correct. QAS gives a continuous score and allows separate inspection of whether the generated query is close in logic, output, or both.

## Diagnostic Patterns

- High `S_C`, low `S_T`: similar query shape but wrong filter, join, aggregation, or ordering.
- Low `S_C`, high `S_T`: different query that returns the same result; may be valid or accidental.
- High `S_C`, high `S_T`: likely correct or near-equivalent.
- Low `S_C`, low `S_T`: likely wrong generation and wrong result.

The paper shows examples where reversing sort order or omitting a join produces high semantic similarity but divergent execution results, and examples where syntactic variations preserve the result.

## Evaluation and Cost

The paper evaluates 11 Text-to-SQL model outputs on BIRD-dev. It argues that distributions of QAS, mean, and median reveal model differences hidden by binary metrics.

Table-similarity computation is the main limitation. Most result comparisons take less than a minute because result tables are small, but rare cases can take hours; the paper reports 49 instances across all models where a similarity score could not be computed due to time or memory limits.

## Open Questions

QAS is promising for offline analysis, but it may be too expensive for online evaluation of every production query. It also depends on the embedding model used for `S_C` and on the chosen weight `w`.

Related pages: [[SQL Similarity and Partial Correctness]], [[Text-to-SQL Evaluation and Benchmarks]], [[Tree Similarity of Edit Distance]], [[Text-to-SQL Benchmark Landscape]]
