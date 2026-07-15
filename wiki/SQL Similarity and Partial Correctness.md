# SQL Similarity and Partial Correctness

Binary Text-to-SQL metrics hide useful information. A generated query can be partly right, semantically similar but result-wrong, result-equivalent but structurally suspicious, or functionally valid but inefficient. The ingested sources propose several ways to expose this middle ground, including [[Query Affinity Score]] and [[Tree Similarity of Edit Distance]].

## Metric Families

| Family | Compares | Strength | Weakness | Best use |
| --- | --- | --- | --- | --- |
| Exact/string or clause match | SQL text or normalized SQL clauses | Stable, cheap, benchmark-compatible | Penalizes valid rewrites and alternative aliases | Regression testing for narrow query templates |
| Execution match | Result tables | Captures many equivalent SQL forms | Can pass for the wrong reason on a specific database state | Primary semantic signal for answer correctness |
| Test-suite accuracy | Results across generated databases | Reduces accidental execution equivalence | Requires generated tests and may miss production-specific data issues | Academic semantic parsing benchmarks |
| Efficiency-aware execution | Correctness plus runtime or resource usage | Rewards practical SQL | Database- and workload-dependent | BIRD-style and production warehouse evaluation |
| Structural similarity | AST/tree edit distance or SQL-rule checks | Diagnoses structural differences | May not correlate with business semantics | Error analysis and partial credit |
| Semantic/code embedding similarity | Embeddings of generated and reference code | Captures approximate code meaning | Sensitive to embedding model and prompt/data distribution | QAS-style partial correctness |
| LLM-as-judge | Natural-language or SQL comparison by a model | Can assess business-intent equivalence | Non-deterministic, model/prompt/version dependent | Triage, free-form insight evaluation, human-review support |

## Query Affinity Score

The [[Query Affinity Score]] paper proposes combining two scores:

- `S_C`: semantic similarity between SQL queries using code-specialized embeddings.
- `S_T`: table similarity between execution results using normalized edit-distance comparisons across result columns.

The final Query Affinity Score is a weighted average of these components: `QAS = (1 - w) * S_C + w * S_T`. The authors evaluate 11 Text-to-SQL model outputs on BIRD-dev and choose `w = 0.5` after rank-stability analysis. They argue that QAS exposes partial correctness that EM and EX collapse into 0 or 1, and that inspecting `S_C` and `S_T` separately can help distinguish semantic-form errors from execution-result errors ([[Source Notes#Redefining Text-to-SQL Metrics]]).

The same paper also warns about computational cost. Most BIRD-dev result comparisons take less than a minute because result tables are small, but rare cases can take hours; 49 instances across all models could not be computed due to resource limits ([[Source Notes#Redefining Text-to-SQL Metrics]]).

## QAS Interpretation

QAS is useful because it separates two questions that binary EX merges:

- Does the SQL logic resemble the reference? This is represented by `S_C`.
- Does the execution output resemble the reference output? This is represented by `S_T`.

Common diagnostic patterns:

| Pattern | Likely meaning | Follow-up action |
| --- | --- | --- |
| High `S_C`, high `S_T` | Query is probably correct or equivalent | Accept, then check efficiency and governance |
| High `S_C`, low `S_T` | Query shape is close but a value, filter, join, aggregation, or time condition is wrong | Inspect variable grounding and filter/join selection |
| Low `S_C`, high `S_T` | Query is structurally different but happens to match current result | Check for accidental equivalence, overfitting, or simpler valid alternative |
| Low `S_C`, low `S_T` | Query is likely wrong in both logic and result | Route to retrieval/generation failure analysis |

This makes QAS more useful as a debugging lens than as a single leaderboard number. Its table-similarity cost also means it is better for offline evals and targeted regression cases than for every online production turn ([[Source Notes#Redefining Text-to-SQL Metrics]]).

## AST and Tree Edit Distance

AST-based similarity captures structural similarity in code or SQL that string metrics miss. The [[Tree Similarity of Edit Distance]] paper extends TSED across multiple programming languages with tree-sitter parsing and APTED edit distance. It finds TSED useful and cheaper than GPT-based structural similarity, while acknowledging sensitivity to parser quality and edit-operation penalties ([[Source Notes#Revisiting Code Similarity Evaluation]]).

X5 tested AST similarity for SQL evaluation and found it useful for formal structural comparison but weakly correlated with real semantic correctness compared with execution and LLM judgment ([[Source Notes#X5 Text2SQL Analytics]]). This suggests AST similarity is better as a diagnostic signal than as a sole production metric.

## When Structure Helps

Structural metrics are most informative when the expected query family is known:

- Template-heavy dashboards: AST changes can flag unauthorized logic drift.
- Query refactoring: TSED can show whether a generated query preserves major structure after rewriting.
- Candidate ranking: structural similarity to validated examples can help choose among candidates before execution.
- Error clustering: repeated missing joins, `GROUP BY` changes, `DISTINCT` misuse, or wrong subquery structure can be grouped by AST patterns.

Structural metrics are weaker when multiple semantically valid SQL formulations exist, especially across dialects, optimizer rewrites, or data models with denormalized substitutes. That is why QAS combines structural/semantic code similarity with result-table similarity, and why X5 kept AST as a secondary signal rather than the main measure ([[Source Notes#Redefining Text-to-SQL Metrics]]; [[Source Notes#X5 Text2SQL Analytics]]).

## LLM-as-Judge

LLM judges are used in several sources because SQL can be equivalent in multiple forms. X5 uses GPT-4o to judge whether reference and generated SQL aim at the same result, reporting comparable results to Execution Accuracy in its experiments ([[Source Notes#X5 Text2SQL Analytics]]). QueryGPT uses an LLM to assign a qualitative similarity score between generated and golden SQL ([[Source Notes#QueryGPT]]). InsightBench uses LLaMA-3-Eval for free-form insight matching and finds it tracks GPT-based G-Eval trends ([[Source Notes#InsightBench]]).

LLM-as-judge is useful but not deterministic. The TSED paper shows GPT similarity scoring can be unstable across repeated runs ([[Source Notes#Revisiting Code Similarity Evaluation]]). Production evaluation should therefore store model ID, prompt version, sampling parameters, and repeated-run variance where possible.

## Judge Protocol

When using an LLM judge, the eval harness should record:

- Gold SQL, predicted SQL, schema context, result summaries, and user question.
- Whether the judge sees raw result tables, sampled rows, or only SQL.
- Prompt version, model ID, temperature, seed if available, and date.
- Decision rubric: same intent, same result, acceptable alternative, partial, wrong, unsafe, or unverifiable.
- Multiple independent runs for high-impact benchmarks if the judge is stochastic.
- Human adjudication for sampled disagreements and high-stakes domains.

This protocol is implied by the instability concerns in the TSED paper and by Anthropic's broader practice of storing eval metadata such as model ID, prompt/skill version, tokens, and wall-clock time ([[Source Notes#Revisiting Code Similarity Evaluation]]; [[Source Notes#How Anthropic Enables Self-Service Data Analytics with Claude]]).

## Diagnostic Use

Partial metrics are most valuable when they direct remediation:

- High `S_C`, low `S_T`: likely a missing condition, join, aggregation, order, or value problem.
- Low `S_C`, high `S_T`: result-equivalent but structurally different query; may be acceptable or may indicate overfitting to current data.
- Low schema/variable match: retrieval, schema linking, or value grounding problem.
- High syntax match but low execution match: likely semantic or literal mismatch.

## Metric Selection

Use different metrics for different engineering decisions:

- Prompt or model regression: EX/UEX, non-empty result rate, syntax validity, and LLM judge on sampled alternatives.
- Retrieval change: table/column/value recall, join-path validity, context-token budget, and downstream EX.
- Fine-tuning or LoRA experiment: query-based splits, cross-domain holdouts, EX/UEX, and error taxonomy by schema/value/filter/aggregation.
- Production monitoring: refusal quality, correction rate, retry count, latency, warehouse cost, and drift by metric/domain.
- Research comparison: EM, EX, VES, test-suite accuracy, and reported benchmark split details.
- Business review: human or LLM assessment of intent equivalence, provenance, and whether the answer would support the decision.

## Open Questions

The sources do not provide a settled metric that is both granular and cheap enough for every production query. A practical evaluation stack should combine EM/EX/VES for benchmark comparability, QAS-like scores for partial correctness, AST/TSED for structural diagnostics, and human/LLM review for business-intent equivalence.

Related pages: [[Text-to-SQL Evaluation and Benchmarks]], [[Failure Modes and Guardrails]], [[Model Adaptation for Text-to-SQL]]
