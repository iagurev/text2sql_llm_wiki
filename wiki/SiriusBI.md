# SiriusBI

SiriusBI is Tencent's deployed ChatBI system for natural-language business analytics. It combines knowledge management, multi-round dialogue, SQL generation, dynamic strategy selection, and post-query data insight generation.

Source: [[Source Notes#SiriusBI]].

## Modules

SiriusBI has four main modules:

- Knowledge Management: stores metadata, domain knowledge, task materials, and historical conversations.
- MRD-Q: Multi-Round Dialogue with Querying for dialogue analysis and intent querying.
- SQL Generation: switches between one-step fine-tuned generation and two-step Semantic Intermediate Representation.
- Data Insight: interprets query results for attribution, forecasting, diagnosis, and report generation.

The system uses a hybrid knowledge store with ancestor fields, coarse lexical and semantic retrieval, multi-hop ancestor traversal, BGE reranking, and LLM filtering.

## MRD-Q

MRD-Q handles conversational continuity and ambiguity. Dialogue analysis completes user intent from prior turns; intent querying retrieves domain-specific knowledge and can generate follow-up clarification questions when metrics, dimensions, or alternatives remain ambiguous.

The ablation results show that MRD-Q is not cosmetic. Removing MRD-Q reduces UEX by 15.62 points for SiriusBI one-step and 34.38 points for SiriusBI two-step on the MRD-Industry dataset. Removing only the querying part reduces UEX by 6.25 and 21.25 points respectively.

## SQL Generation Strategy

SiriusBI dynamically chooses between:

- One-step fine-tuned SQL generation when there is sufficient labeled data and domain similarity.
- Two-step generation using Semantic Intermediate Representation when cold-start or cross-domain conditions make fine-tuning less reliable.

The one-step route fine-tunes Qwen2.5-Coder-32B with an automated data generation pipeline from SQL logs, schema, reverse engineering, LLM filtering, and negative examples. The two-step route uses retrieved domain knowledge and SIR as a bridge between natural language and SQL.

## Reported Results

On BIRD/SRD-style evaluation, SiriusBI one-step reports 68.97 EX, 70.89 VES, and 83.24 UEX; two-step reports 65.32 EX, 67.87 VES, and 79.19 UEX. On MRD-Industry, SiriusBI one-step reports 62.50 UEX and two-step 55.00 UEX, outperforming MRD-SQL and DIN/MAC-style baselines in the reported tables.

In production, Tencent Finance and Tencent Advertisement select the one-step strategy and report 97% and 93% accuracy. Tencent Cloud selects the two-step strategy and reports 96% average accuracy across 14 randomly selected clients.

The Data Insight module reports 95% accuracy in a financial-domain evaluation, compared with 83% for GPT-4o, 80% for Qwen2.5, and 75% for Command R+. A user study with 40 analysts reports a 30.2% task-time reduction and SUS 84.2.

## Retrieval and Knowledge Results

Table selection combines embedding recall, warehouse usage heat, and token-level table/column similarity. The paper reports Recall@5 of 91.21 for the full table-selection method, with lower recall when embedding or heat signals are removed. Knowledge retrieval reports KR Recall of 95.14% and schema-linking recall of 93.75%. Removing Knowledge Management reduces UEX by 23.12 points for one-step and 26.87 points for two-step in the reported MRD ablation.

## Open Questions

The paper provides strong internal and benchmark evidence, but the strategy-switching thresholds and training-data generation process would need careful adaptation in organizations without Tencent-scale logs and labeled examples.

Related pages: [[Enterprise Analytics Agents]], [[Multi-Round and Agentic Text-to-SQL]], [[Model Adaptation for Text-to-SQL]], [[Semantic Context and Retrieval]], [[Analytics Agent Evaluation]]
