# Model Adaptation for Text-to-SQL

Model adaptation for Text-to-SQL is a three-way tradeoff among accuracy, privacy/control, and maintenance cost. The sources show no universal winner between prompt engineering, fine-tuning, and multi-model inference; the right choice depends on domain data, schema stability, hardware, latency, and annotation budget. The strongest concrete cases are [[SiriusBI]], [[X5 Text2SQL]], [[Distyl Analytics Insight Engine]], and [[Anthropic Claude Analytics]].

## Adaptation Levers

| Lever | What changes | Strength | Cost or risk | Source examples |
| --- | --- | --- | --- | --- |
| Prompt and instruction design | Task framing, SQL style, constraints, examples | Fast to iterate and easy to version | Brittle if context is poor or domain changes silently | Survey, Distyl, Snowflake ([[Source Notes#A Survey on Employing LLMs for Text-to-SQL]]; [[Source Notes#End-to-End Text-to-SQL Generation]]; [[Source Notes#Snowflake Cortex Analyst]]) |
| Retrieval and context engineering | Metadata, examples, values, graph context, semantic layer | Improves grounding without model training | Requires curation, indexes, freshness, and evals | Anthropic, Pinterest, X5, Bedrock ([[Source Notes#How Anthropic Enables Self-Service Data Analytics with Claude]]; [[Source Notes#Pinterest Unified Context-Intent Embeddings]]; [[Source Notes#X5 Open-Source Models Text2SQL]]; [[Source Notes#Amazon Bedrock Text-to-SQL]]) |
| Self-correction and candidate selection | Retry loops, execution feedback, critics, synthesizers | Raises accuracy on hard queries | Adds latency, tokens, and failure modes | Snowflake, Distyl, X5 ([[Source Notes#Snowflake Cortex Analyst]]; [[Source Notes#End-to-End Text-to-SQL Generation]]; [[Source Notes#X5 Text2SQL Analytics]]) |
| Fine-tuning or PEFT | Model weights or adapters | Strong when domain data is stable and private deployment matters | Annotation, hardware, drift, and weak cross-domain generalization | SiriusBI and X5 ([[Source Notes#SiriusBI]]; [[Source Notes#X5 Open-Source Models Text2SQL]]) |
| Strategy switching | Routing among prompt, SIR, fine-tuned, or multi-agent paths | Matches cost to query/domain difficulty | Requires confidence estimation and monitoring | SiriusBI, X5, Anthropic ([[Source Notes#SiriusBI]]; [[Source Notes#X5 Text2SQL Analytics]]; [[Source Notes#How Anthropic Enables Self-Service Data Analytics with Claude]]) |

## Prompt Engineering

Prompt engineering dominates when teams need fast deployment, low training cost, or closed-source model strength. The LLM survey organizes prompting into preprocessing, inference, and post-processing. Key preprocessing elements include structural schema layouts, sample data, primary and foreign keys, SQL knowledge, and external domain knowledge. Inference patterns include COT, least-to-most, decomposition, and autonomous agents. Post-processing includes self-correction, self-consistency, and cross-consistency ([[Source Notes#A Survey on Employing LLMs for Text-to-SQL]]).

Industrial examples use retrieval-heavy prompting. Snowflake tailors prompts by extracted question features and generates against a logical schema before post-processing to physical SQL ([[Source Notes#Snowflake Cortex Analyst]]). Distyl uses intent-partitioned examples, instructions, and CTE-style decompositions during inference ([[Source Notes#End-to-End Text-to-SQL Generation]]). Amazon Bedrock uses GraphRAG context and structured function-calling outputs before AST validation ([[Source Notes#Amazon Bedrock Text-to-SQL]]).

## Fine-Tuning

Fine-tuning is attractive for private deployment and domain specialization, especially with open-source LLMs. The survey notes that PEFT methods such as LoRA and QLoRA are common because they reduce training cost and catastrophic forgetting risk compared with full fine-tuning ([[Source Notes#A Survey on Employing LLMs for Text-to-SQL]]).

The industrial evidence is mixed. SiriusBI successfully fine-tunes Qwen2.5-Coder-32B for domains with enough labeled data and uses an automated data generation/augmentation pipeline from SQL logs, schema, reverse engineering, LLM filtering, and negative examples ([[Source Notes#SiriusBI]]). X5 trained an 8B LoRA adapter on about 1,200 query-SQL pairs and found it approached a large model on the original customer-checks mart but generalized poorly to a new stores table, making per-table labeling too expensive to scale ([[Source Notes#X5 Open-Source Models Text2SQL]]).

## Data Flywheel

The strongest adaptation pattern is a flywheel:

1. Start with governed metadata, prompts, and a small golden eval set.
2. Log query traces, selected context, SQL candidates, validator errors, final SQL, result shape, and user feedback.
3. Convert successful and corrected turns into verified examples, glossary updates, value aliases, regression cases, and training candidates.
4. Re-rank examples by domain, recency, success, author expertise, and query shape.
5. Periodically refresh indexes, prompts, skills, and fine-tuning datasets.
6. Run offline evals before deployment and monitor correction language online.

Anthropic emphasizes correction harvesting and skill maintenance; Pinterest operationalizes historical-query knowledge as context-intent embeddings; SiriusBI generates and filters training data from SQL logs and schema; QAB uses automated tests and many A/B experiments ([[Source Notes#How Anthropic Enables Self-Service Data Analytics with Claude]]; [[Source Notes#Pinterest Unified Context-Intent Embeddings]]; [[Source Notes#SiriusBI]]; [[Source Notes#QueryAnswerBird Part 1]]).

## Dynamic Strategy Selection

SiriusBI provides a useful decision rule. It chooses one-step fine-tuned SQL generation when labeled query-SQL data is sufficient and the target domain is similar to a labeled source domain; otherwise, it chooses a two-step Semantic Intermediate Representation strategy that relies more on knowledge retrieval and in-context examples ([[Source Notes#SiriusBI]]).

This rule generalizes: use fine-tuning when data volume, domain stability, and privacy/control justify the cost; use retrieval plus prompting when the domain changes quickly, labeled data is sparse, or cold-start clients are common.

## Decision Matrix

| Situation | Preferred approach | Rationale |
| --- | --- | --- |
| New domain, little labeled data | Retrieval, semantic metadata, examples, clarification | Training data is sparse; reduce hallucination through context |
| Stable high-volume domain | Fine-tuning or PEFT plus retrieval | Repeated patterns can justify annotation and training cost |
| Highly governed metric definitions | Semantic-layer functions before generated SQL | Consistency matters more than free-form SQL flexibility |
| Wide or messy warehouse schema | Table/column retrieval, logical schema, GraphRAG | Prompting all schema context is too noisy or impossible |
| Hard query with high business value | Candidate generation, self-correction, critic/adversarial review | Extra cost is justified by risk or complexity |
| Low-risk exploratory query | Fast retrieval plus single-pass or lightly verified generation | Keep latency and cost low while preserving basic safety |

X5's experiments illustrate the cost side: multi-candidate and multi-model strategies improved quality but were too expensive to run on every request, while pipeline changes such as value retrieval and column retrieval produced cheaper gains ([[Source Notes#X5 Text2SQL Analytics]]; [[Source Notes#X5 Open-Source Models Text2SQL]]).

## Model Size and Ensembles

Bigger models help but are not always the bottleneck. X5 reports DeepSeek R1 had strong quality but required far more hardware than was justified for its quality gain, leading them to choose Qwen2.5-72B in the first article and later focus on pipeline changes rather than size alone ([[Source Notes#X5 Text2SQL Analytics]]; [[Source Notes#X5 Open-Source Models Text2SQL]]). X5 also reports that multi-model candidate generation reached higher accuracy but had unacceptable VRAM and latency costs for all requests ([[Source Notes#X5 Text2SQL Analytics]]).

The LLM survey observes that closed-source and open-source model usage have become more balanced in research, with open-source models gaining because of privacy, deployment control, and fine-tuning ability ([[Source Notes#A Survey on Employing LLMs for Text-to-SQL]]).

## Maintenance Costs

Adaptation creates recurring work:

- Prompt and skill drift: Anthropic reports substantial accuracy drift without maintenance, which turned skills into owned engineering artifacts rather than one-off prompts ([[Source Notes#How Anthropic Enables Self-Service Data Analytics with Claude]]).
- Metadata drift: table names, columns, owners, freshness, glossary terms, and business definitions change, invalidating retrieval.
- Eval drift: benchmark examples can become stale when canonical datasets or metric definitions move.
- Fine-tuning drift: adapters may overfit one table or domain and generalize poorly to a new schema, as X5 observed with its 8B LoRA experiment ([[Source Notes#X5 Open-Source Models Text2SQL]]).
- Cost drift: larger context, more candidates, and adversarial review can raise token and latency costs faster than accuracy gains.

## Open Questions

The most important missing evidence is cost-normalized accuracy across full production workflows. Existing sources report accuracy, latency, and hardware in inconsistent ways. Future wiki updates should capture per-query latency, token cost, GPU cost, annotation cost, and maintenance cost whenever sources provide them.

Related pages: [[Text-to-SQL System Architecture]], [[Semantic Context and Retrieval]], [[Text-to-SQL Evaluation and Benchmarks]]
