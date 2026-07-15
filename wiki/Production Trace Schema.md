# Production Trace Schema

A production trace schema records enough information to debug, evaluate, audit, and improve an analytics-agent interaction. Without traces, failures collapse into "the model was wrong" and cannot be assigned to retrieval, generation, validation, execution, or synthesis.

Sources: [[Source Notes#How Anthropic Enables Self-Service Data Analytics with Claude]]; [[Source Notes#QueryGPT]]; [[Source Notes#Finch]]; [[Source Notes#Amazon Bedrock Text-to-SQL]]; [[Source Notes#Evaluation and Benchmarking of LLM Agents]].

## Trace Fields

| Field group | Fields |
| --- | --- |
| Request | original question, rewritten question, timestamp, interface, conversation ID |
| User context | user ID, role, workspace, permissions, domain, locale if relevant |
| Understanding | route, intent label, extracted entities, ambiguity flags, clarification decision |
| Retrieval | semantic entities, tables, columns, values, examples, query-history items, join paths, versions |
| Prompt/model | model ID, prompt version, skill version, temperature, token counts, tool schemas |
| Generation | candidate SQL, rationale if stored, candidate rank, synthesis decision |
| Validation | parser result, schema check, AST validators, safety flags, `EXPLAIN`, repair attempts |
| Execution | executed SQL, injected RLS filters, warehouse, runtime, bytes scanned, row count, result fingerprint |
| Answer | response type, summary, chart spec, provenance shown, warnings, freshness |
| Feedback | user edit, thumbs up/down, correction language, human-review result, regression case ID |
| Cost | tokens, model cost, warehouse cost, latency by stage, retry count |

## Versioning

Anthropic's eval telemetry records skill version, git SHA, model ID, pass/fail, tokens, and wall-clock time. This should be generalized to all production traces: every answer should be attributable to a specific prompt, retrieval index, semantic definition version, model, and validator version.

## Privacy and Retention

Traces may contain sensitive data, SQL, and user identity. Audit logs should separate debugging detail from user-visible history and apply retention, masking, and access controls. Gazprombank's DB-Audit concept and Finch's RBAC requirements make this especially important.

## Open Questions

The sources do not define a portable trace standard for analytics agents. A future implementation could define a JSON schema backed by warehouse tables.

Related pages: [[Root Cause Analysis for Text-to-SQL]], [[Regression Tracking and Feedback Loops]], [[Agent Workflow Metrics]], [[Access Control and Data Governance]]
