# Production Lessons and Negative Results

Negative results are unusually valuable in Text-to-SQL because many plausible ideas fail under real warehouse complexity, latency limits, or maintenance drift. The sources show that simple RAG, raw query-history access, larger models, and extra reasoning are often weaker than targeted context and workflow design.

Sources: [[Source Notes#How Anthropic Enables Self-Service Data Analytics with Claude]]; [[Source Notes#QueryGPT]]; [[Source Notes#X5 Text2SQL Analytics]]; [[Source Notes#X5 Open-Source Models Text2SQL]]; [[Source Notes#QueryAnswerBird Part 2]]; [[Source Notes#ToolQA]].

## Negative Results

| Attempt | Result | Interpretation |
| --- | --- | --- |
| Raw grep over thousands of historical SQL files in [[Anthropic Claude Analytics]] | Accuracy moved by less than one point | The bottleneck was not access to information, but mapping questions to governed entities |
| LLM-generated semantic metric definitions in [[Anthropic Claude Analytics]] | Net-negative versus smaller human-curated layer | Definitions are high-risk governance artifacts and need human ownership |
| Unmaintained skills in [[Anthropic Claude Analytics]] | Offline accuracy drifted from about 95% to about 65% in a month | Prompt/skill docs are production artifacts, not static documentation |
| Early [[Uber QueryGPT]] simple RAG over a few schemas and samples | Hit token limits and retrieval limitations with large schemas | Workspaces, intent routing, and column pruning were needed |
| [[X5 Text2SQL]] Vanna baseline | About 50% on a 150-question validation set | Off-the-shelf vectorized schemas/docs/examples were not enough for the target quality |
| [[X5 Text2SQL]] PET-SQL schema-linking variant | Worse than few-shot-only in one experiment | Published benchmark ideas do not transfer mechanically to every production schema |
| [[X5 Text2SQL]] SQLAlchemy generation | Worse than raw SQL | ORM generation added version dependency and extra failure points |
| [[X5 Text2SQL]] multi-model candidate ensembles | Up to 86% internal accuracy but too resource-heavy | Candidate diversity helps, but must be routed by cost/risk |
| [[X5 Text2SQL]] CoT few-shot and divide-and-conquer variants | No metric gain | Reasoning prompts are not automatically useful if the bottleneck is retrieval or grounding |
| [[X5 Text2SQL]] 8B LoRA over about 1,200 pairs | Generalized poorly to a new table | Fine-tuning can overfit one mart and fail under schema shift |
| [[QueryAnswerBird]] LLM-generated metadata | Some hallucinated table information | Generated documentation needs correction and review loops |
| [[ToolQA]] hard tool-use questions | Best baseline about 8.2% | Tool composition is a separate bottleneck from SQL generation |

## Design Consequences

Negative results point to a practical ranking of investments:

1. Fix data foundations, semantic definitions, and metadata first.
2. Structure query history before retrieval.
3. Add value grounding and column/table pruning before adding bigger models.
4. Evaluate each component separately so regressions have root causes.
5. Use expensive review, candidate generation, and ensembles only for hard or high-risk queries.
6. Treat skill, prompt, and metadata updates as code-reviewed production changes.

## Open Questions

The sources are biased toward systems willing to publish their architecture and some failures. Missing postmortems probably include incidents around wrong executive numbers, access-control leaks, runaway warehouse cost, and abandoned Text-to-SQL launches.

Related pages: [[Production Prior Art Map]], [[Root Cause Analysis for Text-to-SQL]], [[Regression Tracking and Feedback Loops]], [[Model Adaptation for Text-to-SQL]]
