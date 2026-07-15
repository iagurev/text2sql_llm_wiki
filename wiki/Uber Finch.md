# Uber Finch

Finch is Uber's finance-focused conversational data agent embedded in Slack. It narrows the Text-to-SQL problem by using curated finance data marts, metadata aliases, RBAC, and workflow-native responses for finance analysts and executives.

Source: [[Source Notes#Finch]].

## Product Scope

Finch was built to reduce friction for finance teams that otherwise rely on manual SQL, multiple platforms, and delayed data requests. Users ask questions in Slack, and Finch retrieves structured financial data, summarizes results, and can export large result sets to Google Sheets.

It understands internal finance language such as "US&C" for United States and Canada or "GBs" for gross bookings. This matters because finance terminology is both domain-specific and executive-facing.

## Data Architecture

Finch relies on curated single-table data marts for frequently accessed financial and operational metrics. This design intentionally minimizes query complexity and retrieval time, making it easier for the LLM to generate SQL and react to error feedback.

The system stores metadata in OpenSearch, including SQL table columns, values, and natural-language aliases. This improves `WHERE` clause reliability by fuzzy matching terms extracted by the LLM against both column names and actual values. The source explicitly positions this as an improvement over conventional agents that rely only on schemas and sample rows.

Finch accesses internal and third-party models through Uber's Generative AI Gateway, enabling model swaps as technology changes. It integrates with internal data platforms such as Presto, IBM Planning Analytics, and Oracle EPM.

## Agent Flow

The user journey starts in Slack. A Supervisor Agent routes a data-retrieval request to a SQL Writer Agent. Relevant agents query OpenSearch for column/value metadata and aliases. A LangGraph Slack callback handler updates the user with real-time status messages as the agent makes tool calls. The final response includes a structured answer, breakdown table, executed SQL details, and a Google Sheets link when needed.

Follow-up prompts can reuse conversational context, for example changing a Q4 2024 gross bookings request to Q4 2023 and summarizing the trend.

## Evaluation

Finch evaluates:

- Sub-agent accuracy, especially SQL Writer and Document Reader agents.
- Supervisor routing accuracy, including ambiguous cases and tool collisions.
- End-to-end validation on simulated real-world queries.
- Regression tests against historical queries.

Generated-query results are compared with golden-query results because many SQL formulations may be equivalent.

## Governance and HITL

Finch enforces role-based permissions for sensitive financial data and includes query validation. It is designed for daily finance operations but the source acknowledges hallucination risk. For executive-critical answers, Finch plans on-demand human-in-the-loop validation, where the user can request subject matter expert review before trusting the result.

## Open Questions

The source does not report aggregate accuracy or latency numbers. It also leaves open how Finch will scale from curated finance marts to broader finance workflows such as forecasting, budgeting, and reporting without increasing ambiguity.

Related pages: [[Enterprise Analytics Agents]], [[Semantic Layer and Skills]], [[Value Grounding]], [[SQL Verification and Audit]], [[Analytics Agent Evaluation]]
