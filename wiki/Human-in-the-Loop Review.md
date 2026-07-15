# Human-in-the-Loop Review

Human-in-the-loop review appears in the sources as verified queries, human-owned semantic definitions, user-editable table selection, adversarial review, expert validation, and correction harvesting. It is most valuable where silent wrong answers are costly.

Sources: [[Source Notes#Snowflake Cortex Analyst]]; [[Source Notes#How Anthropic Enables Self-Service Data Analytics with Claude]]; [[Source Notes#Finch]]; [[Source Notes#QueryGPT]]; [[Source Notes#X5 Text2SQL Analytics]]; [[Source Notes#QueryAnswerBird Part 1]].

## Review Points

| Review point | Example | Purpose |
| --- | --- | --- |
| Semantic definition ownership | [[Anthropic Claude Analytics]] | Prevent LLM-generated metric ambiguity |
| Verified query authoring | [[Snowflake Cortex Analyst]] | Reuse human-approved SQL as trusted examples |
| Table selection by user | [[Uber QueryGPT]] | Let analysts correct wrong retrieval before generation |
| Golden query construction | [[Uber QueryGPT]], [[Uber Finch]] | Build evaluation ground truth |
| LLM-as-judge assisted review | [[X5 Text2SQL]] | Speed manual validation of query equivalence |
| A/B and leaderboard review | [[QueryAnswerBird]] | Promote tested prompt/retriever/chain variants |
| Executive-critical validation | [[Uber Finch]] | Add SME review for high-stakes finance answers |
| Correction harvesting | [[Anthropic Claude Analytics]] | Turn production corrections into docs and evals |

## Risk-Based Use

Human review should be sampled and routed by risk:

- Always review leadership-bound, finance-close, compliance-sensitive, or externally shared analysis.
- Review low-confidence clarification bypasses and high-confidence answers in critical domains.
- Sample disagreements between EX, QAS, LLM judge, and user feedback.
- Review changes to semantic definitions, skills, prompts, and verified-query libraries.

## Open Questions

The sources do not provide a cost model for human review. The hard product decision is when to ask a human without destroying the self-service value proposition.

Related pages: [[Production Lessons and Negative Results]], [[Regression Tracking and Feedback Loops]], [[Answer and Business Quality Metrics]], [[Analytics Agent Evaluation]]
