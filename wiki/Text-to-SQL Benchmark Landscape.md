# Text-to-SQL Benchmark Landscape

The Text-to-SQL benchmark landscape has shifted from single-query semantic parsing toward noisy values, efficiency, robustness, multi-turn interaction, and enterprise workflows. No single benchmark is enough for production readiness.

Sources: [[Source Notes#A Survey on Employing LLMs for Text-to-SQL]]; [[Source Notes#Analysis of Text-to-SQL Benchmarks]]; [[Source Notes#Improving Text-to-SQL Evaluation Methodology]].

## Benchmark Families

| Benchmark | What it stresses | Key details from sources |
| --- | --- | --- |
| WikiSQL | Large single-table query generation | 80,654 hand-annotated examples over 24,241 Wikipedia tables in the survey table |
| Spider 1.0 | Cross-domain complex SQL | 10,181 questions and 5,693 unique SQL queries over 200 databases and 138 domains |
| BIRD | Real-world grounding and efficiency | 12,751 pairs, 95 databases, 33.4 GB, 37 domains; stresses dirty/noisy values, external knowledge, and SQL efficiency |
| Spider 2.0 | Enterprise Text-to-SQL workflows | 600 real-world workflow problems over systems such as BigQuery, Snowflake, and PostgreSQL, often with over 1,000 columns and metadata/codebase search |
| CoSQL and SParC | Multi-turn conversational Text-to-SQL | CoSQL has 30k+ turns and 10k+ annotated SQL queries; SParC has 4,298 coherent question sequences |
| Dr.Spider | Robustness perturbations | 17 perturbation types over databases, questions, and SQL queries |
| BIRD-Critic 1.0 | SQL diagnosis and repair | 600 development tasks and 200 held-out OOD tests; the survey reports a 38.5% pass rate for o1-preview |

## Dataset Analysis

The benchmark-analysis paper argues that accuracy is hard to interpret without dataset properties. Important axes include SQL complexity, schema usage, operator distribution, content usage, natural-language formulation, database characteristics, and schema explainability.

The paper's error metrics separate structural, operator, and variable errors. In its Spider analysis, variable prediction is the dominant error source, followed by operator prediction; structural mismatches are lower and more stable.

## Split Methodology

Finegan-Dollak et al. show that question-based splits can put equivalent SQL templates in both train and test, testing paraphrase robustness more than query generalization. Query-based splits group equivalent SQL so unseen query structures remain unseen. Variable anonymization also reduces real ambiguity by replacing entity names with typed placeholders.

This matters for enterprise Text-to-SQL because users combine metrics, filters, time windows, and joins in ways that may not match training templates.

## Production Gap

Spider 1.0 remains useful for comparability but is no longer sufficient for production claims. BIRD adds value grounding and efficiency, while Spider 2.0 better reflects operational workflows, dialects, metadata search, and external knowledge. Production systems still need private evals for semantic-layer routing, permissions, clarification, latency, cost, and user corrections.

## Open Questions

The sources do not provide a unified benchmark that covers governed metrics, access control, multi-turn clarification, SQL correctness, output synthesis, and business impact in one stack.

Related pages: [[Text-to-SQL Evaluation and Benchmarks]], [[Analytics Agent Evaluation]], [[Query Affinity Score]], [[ToolQA]], [[InsightBench]]
