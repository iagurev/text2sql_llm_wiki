# Production Integration Patterns

Production integration determines whether a Text-to-SQL system becomes a daily tool or a demo. The sources show integrations with Slack, SQL editors, data catalogs, semantic layers, warehouses, vector infrastructure, cloud agent runtimes, BI tools, Google Sheets, MCP/HTTP interfaces, and observability stacks.

Sources: [[Source Notes#Finch]]; [[Source Notes#QueryGPT]]; [[Source Notes#QueryAnswerBird Part 1]]; [[Source Notes#Pinterest Unified Context-Intent Embeddings]]; [[Source Notes#Amazon Bedrock Text-to-SQL]]; [[Source Notes#How Anthropic Enables Self-Service Data Analytics with Claude]].

## Interface Patterns

| Interface | Systems | Design implications |
| --- | --- | --- |
| Slack assistant | [[Uber Finch]], [[QueryAnswerBird]] | Needs concise answers, progress updates, follow-up memory, and low-friction UX |
| SQL editor or data platform | [[Uber QueryGPT]] | Can expose generated SQL, table selection, and user edits |
| BI or embedded analytics | [[Amazon Bedrock Text-to-SQL Architecture]], [[SiriusBI]] | Needs governed metrics, provenance, charts, and access enforcement |
| Data catalog integration | [[Pinterest Analytics Agent]], [[QueryAnswerBird]] | Uses table metadata, docs, lineage, glossary, and ownership |
| Semantic layer function calls | [[Anthropic Claude Analytics]] | Makes metric consistency enforceable |
| Google Sheets export | [[Uber Finch]] | Supports finance workflows that continue outside chat |
| MCP/HTTP runtime | [[Amazon Bedrock Text-to-SQL Architecture]] | Enables multiple clients over one governed backend |

## Backend Integrations

Key production dependencies include:

- Warehouse engines such as Redshift, Presto, Snowflake, or internal SQL systems.
- Data catalogs and metadata stores.
- Semantic layers and metric definitions.
- Vector indexes and search services.
- Graph stores for entity/table relationships.
- Authentication, authorization, and entitlement systems.
- Observability systems such as CloudWatch or warehouse telemetry.
- CI/CD for prompts, skills, semantic docs, and eval suites.

## UX Integration Lessons

Finch updates Slack status messages while the agent works. QueryGPT lets users review or change selected tables. QAB provides guided question examples for vague questions. Anthropic uses provenance footers so users can judge trust. These are not cosmetic; they are reliability mechanisms.

## Open Questions

The sources do not discuss rollout strategy in depth: permissions onboarding, analyst training, support load, incident response, and deprecation of old dashboards remain underdocumented.

Related pages: [[Production Readiness Checklist]], [[Production Trace Schema]], [[System Quality Attributes]], [[Access Control and Data Governance]]
