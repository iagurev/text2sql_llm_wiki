# Operational Cost and Performance Metrics

Operational metrics determine whether an analytics agent can run as a production product rather than a demo. They cover latency, token cost, GPU or model cost, warehouse cost, retry overhead, context size, and infrastructure reliability.

Sources: [[Source Notes#QueryGPT]]; [[Source Notes#X5 Open-Source Models Text2SQL]]; [[Source Notes#Amazon Bedrock Text-to-SQL]]; [[Source Notes#End-to-End Text-to-SQL Generation]]; [[Source Notes#How Anthropic Enables Self-Service Data Analytics with Claude]].

## Latency Metrics

- End-to-end latency from user question to answer.
- Retrieval latency by index type.
- SQL generation latency.
- Validation and repair latency.
- Warehouse execution latency.
- Answer synthesis latency.
- Tail latency by query complexity.

Distyl targets at most 60 seconds and about 30 seconds average latency. X5 sets a product requirement of up to 15 seconds for the full generation/execution cycle. Bedrock reports simple SQL generation in about 3-5 seconds, excluding variable warehouse complexity.

## Cost Metrics

- Prompt tokens and completion tokens.
- Number of model calls per request.
- Model tier cost by route.
- GPU/VRAM cost for self-hosted models.
- Warehouse runtime and bytes scanned.
- Vector search and graph traversal cost.
- Human review cost for high-risk queries.

Anthropic reports adversarial review improved accuracy by 6% but added 32% more tokens and 72% higher latency. X5 found multi-model candidate generation improved quality but was too expensive for every query.

## Efficiency Metrics

Context pruning matters. X5's Column Retriever reduced prompt context from about 20K to 10K tokens without quality loss. QueryGPT added column pruning because wide schemas could exceed context limits even with larger models.

## Routing Metrics

Production systems should track cost by route:

- Semantic-layer call.
- Single-pass SQL.
- SQL with repair.
- Candidate generation.
- Adversarial review.
- Human review.
- Data insight workflow.

Without route-level metrics, expensive improvements can become default even when they are only justified for high-risk or high-complexity requests.

## Open Questions

The sources rarely normalize accuracy by cost. Future wiki updates should capture accuracy per dollar, accuracy per second, and correction-rate reduction per added review step when available.

Related pages: [[Architecture Pattern Catalog]], [[Model Adaptation for Text-to-SQL]], [[Production Trace Schema]], [[Production Integration Patterns]]
