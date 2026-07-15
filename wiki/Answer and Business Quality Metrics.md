# Answer and Business Quality Metrics

Answer quality metrics evaluate what the user sees after SQL execution: explanation, table, chart, insight summary, recommended action, provenance, and business usefulness. A correct query can still fail if the answer is misleading or unusable.

Sources: [[Source Notes#InsightBench]]; [[Source Notes#SiriusBI]]; [[Source Notes#X5 Text2SQL Analytics]]; [[Source Notes#Amazon Bedrock Text-to-SQL]]; [[Source Notes#How Anthropic Enables Self-Service Data Analytics with Claude]]; [[Source Notes#Finch]].

## Metrics

| Metric | Meaning | Source pattern |
| --- | --- | --- |
| Summary correctness | Narrative matches executed data | [[InsightBench]], [[SiriusBI]] Data Insight |
| Insight-level score | Individual insights match ground truth or human judgment | [[InsightBench]] |
| Actionability | Answer includes useful next steps or decision support | [[InsightBench]] prescriptive analytics |
| Chart validity | Selected chart type, axes, labels, and aggregation are appropriate | [[X5 Text2SQL]] output routing |
| Provenance completeness | SQL, source tier, freshness, owner, and warnings are visible | [[Anthropic Claude Analytics]] provenance footer |
| Confidence and warning quality | System flags raw table use, stale data, or uncertain retrieval | Anthropic and Bedrock patterns |
| User satisfaction | SUS, thumbs up/down, time savings, qualitative feedback | [[SiriusBI]], [[Uber QueryGPT]] |
| Business task time | Time reduction versus manual analysis | SiriusBI 30.2% task-time reduction |
| Human review pass rate | SME approves high-stakes answers | [[Uber Finch]] planned executive validation |

## Benchmarks

[[InsightBench]] is the clearest source for answer-level analytics evaluation. It scores summaries and individual insights with LLaMA-3-Eval and shows that specific goals matter. [[SiriusBI]] evaluates Data Insight on financial-domain tasks and reports 95% accuracy versus lower baselines.

## Failure Modes

Answer failures include overclaiming, confusing grain, hiding filters, charting wrong axes, presenting stale data as fresh, omitting caveats, or making recommendations not supported by the result table.

## Open Questions

Business impact is hard to standardize. Sources report task time, SUS, time savings, insight similarity, and accuracy, but not a universal decision-quality metric.

Related pages: [[Analytics Agent Evaluation]], [[InsightBench]], [[Human-in-the-Loop Review]], [[Production Trace Schema]]
