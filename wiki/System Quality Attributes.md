# System Quality Attributes

System quality attributes describe the non-functional requirements that determine whether a Text-to-SQL or analytics agent is production-ready. Accuracy is necessary but not sufficient; the system must also be maintainable, observable, secure, cost-controlled, usable, and resilient to drift.

Sources: [[Source Notes#End-to-End Text-to-SQL Generation]]; [[Source Notes#How Anthropic Enables Self-Service Data Analytics with Claude]]; [[Source Notes#Amazon Bedrock Text-to-SQL]]; [[Source Notes#QueryGPT]]; [[Source Notes#X5 Open-Source Models Text2SQL]]; [[Source Notes#SiriusBI]].

## Quality Attributes

| Attribute | What it means | Source evidence |
| --- | --- | --- |
| Accuracy | Correct intent, context, SQL, result, and answer | Snowflake >90% SQL accuracy, Anthropic about 95% aggregate accuracy, SiriusBI production accuracy |
| Latency | Interactive enough for the interface | Distyl 60s max/30s average target, X5 15s requirement, Bedrock 3-5s simple SQL |
| Cost control | Token, GPU, warehouse, and human-review cost stay bounded | Anthropic adversarial-review cost, X5 ensemble cost |
| Observability | Traces expose route, context, model, SQL, validation, execution, and feedback | Anthropic telemetry, QueryGPT dashboards, Bedrock CloudWatch |
| Maintainability | Prompts, skills, semantic docs, evals, and indexes have owners and CI | Anthropic skill maintenance and drift |
| Security | RBAC/RLS, PII masking, prompt-injection filtering, audit | Finch, Bedrock, Gazprombank |
| Reliability | Stable behavior across model/prompt/data changes | QueryGPT nondeterminism handling, Finch regressions |
| Usability | Users can ask, clarify, review, export, and trust answers | Finch Slack workflow, QueryGPT table review, QAB guides |
| Extensibility | New domains, tools, and schemas can be added | SiriusBI strategy switching, Bedrock runtime, QAB chains |

## Tradeoffs

Quality attributes conflict. Adversarial review improves accuracy but increases latency and token cost. Candidate ensembles improve accuracy but increase GPU/VRAM and latency. Wider context may reduce retrieval misses but increases cost and may worsen attention. Full automation improves self-service but raises risk for high-stakes answers.

## Open Questions

The sources do not report a common service-level objective set. A production implementation should define SLOs for latency, correctness, refusal quality, safety incidents, and correction backlog.

Related pages: [[Operational Cost and Performance Metrics]], [[Safety Reliability and Correctness Metrics]], [[Production Readiness Checklist]], [[Production Integration Patterns]]
