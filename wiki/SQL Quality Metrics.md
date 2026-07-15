# SQL Quality Metrics

SQL quality metrics evaluate the generated SQL itself: syntax, schema validity, semantic equivalence, partial correctness, efficiency, safety, and analyst acceptability. These metrics should be used after retrieval metrics, because a generator cannot recover from missing context reliably.

Sources: [[Source Notes#A Survey on Employing LLMs for Text-to-SQL]]; [[Source Notes#Redefining Text-to-SQL Metrics]]; [[Source Notes#Revisiting Code Similarity Evaluation]]; [[Source Notes#QueryGPT]]; [[Source Notes#X5 Text2SQL Analytics]]; [[Source Notes#SiriusBI]].

## Metric Families

| Metric | What it catches | Main limitation |
| --- | --- | --- |
| Exact Match | Clause-level similarity to gold SQL | Penalizes valid alternatives |
| Execution Accuracy | Result equivalence | Can pass for accidental equivalence |
| Test-suite accuracy | Semantic correctness across generated DB states | Needs test databases |
| Valid Efficiency Score | Correctness plus execution efficiency | Workload- and engine-dependent |
| Useful Execution Accuracy | Business-useful equivalence | Requires intent-aware judging |
| Query Affinity Score | Partial semantic/result similarity | Table comparison can be expensive |
| TSED/AST similarity | Structural similarity | Weak semantic correlation alone |
| LLM-as-judge | Intent equivalence and qualitative similarity | Non-deterministic and prompt/model dependent |
| Syntax pass rate | Parser/dialect validity | Says little about meaning |
| Schema validity rate | Existing tables/columns/functions | Does not prove business correctness |

## Production Signals

QueryGPT tracks qualitative query similarity, successful run, and non-empty output. X5 combines EX, GPT-4o LLM-as-judge, and AST similarity. SiriusBI uses EX/VES on BIRD and UEX on industrial BI tasks where business usefulness matters more than exact SQL form.

## Final SQL Output Metrics

For user-facing SQL authoring tools, final SQL should also be measured by:

- User edit rate.
- Accepted-without-edit rate.
- Re-run success after user edits.
- Analyst qualitative approval.
- Query plan health.
- Partition/filter correctness.
- Whether SQL includes provenance comments or references to selected assets.

## Open Questions

No metric family alone captures SQL correctness. The safest production setup uses a bundle: EX/UEX, partial similarity, validators, human review samples, and downstream user correction tracking.

Related pages: [[SQL Similarity and Partial Correctness]], [[Query Affinity Score]], [[Tree Similarity of Edit Distance]], [[Validation Repair and Execution Control]]
