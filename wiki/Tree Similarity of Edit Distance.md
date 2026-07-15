# Tree Similarity of Edit Distance

Tree Similarity of Edit Distance is an AST-based code similarity metric that compares parsed trees rather than raw strings. In the ingested sources, it is useful as a structural diagnostic for SQL or code generation, but not sufficient as a business-semantic correctness metric.

Source: [[Source Notes#Revisiting Code Similarity Evaluation]].

## Method

The TSED paper extends AST edit-distance evaluation beyond SQL to multiple programming languages. It uses tree-sitter for parsing and APTED for tree edit distance. The metric maps structural edit distance into a similarity score.

The paper compares TSED with BLEU, Jaccard similarity, GPT-based similarity, and execution match across datasets such as MBXP, InterCode, and CoderEval.

## Findings

TSED shows useful correlation with sequence metrics such as BLEU and Jaccard and with GPT similarity in several languages. It is far cheaper than GPT-based scoring. The paper's timing table reports TSED execution in fractions of a millisecond for tested languages, while GPT scoring is around one to two seconds per comparison.

TSED can also align with execution match better than simple string overlap in some settings because it captures code structure.

## Limits

TSED depends on parser quality and edit-operation weights for insert, delete, and rename. It may miss semantic equivalence when two queries use different valid structures. X5 tested AST similarity for SQL and found it useful for formal structure comparison but weakly correlated with semantic correctness compared with EX and LLM-as-judge.

GPT similarity can perform well, but the TSED paper shows GPT-4 similarity scoring is unstable across repeated runs, making it risky as a sole metric unless model version, prompt, and variance are recorded.

## Best Use

TSED is best used for:

- Structural regression detection.
- Error clustering by missing joins, aggregations, or subqueries.
- Candidate comparison when generated SQL should preserve a known shape.
- Supporting, not replacing, execution and business-intent metrics.

## Open Questions

The sources do not show a production Text-to-SQL system using TSED online. Its practical role is likely offline diagnostics and model/prompt regression analysis.

Related pages: [[SQL Similarity and Partial Correctness]], [[Query Affinity Score]], [[Text-to-SQL Evaluation and Benchmarks]]
