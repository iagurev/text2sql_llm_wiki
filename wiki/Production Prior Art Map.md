# Production Prior Art Map

The processed sources contain a practical prior-art map for Text-to-SQL and analytics agents at scale. The strongest evidence comes from company engineering blogs and deployed-system papers rather than isolated benchmark leaderboard entries. The main pattern is that production systems narrow the task with governed context, specialized routing, validation, and feedback loops.

Sources: [[Source Notes#Snowflake Cortex Analyst]]; [[Source Notes#How Anthropic Enables Self-Service Data Analytics with Claude]]; [[Source Notes#QueryGPT]]; [[Source Notes#Finch]]; [[Source Notes#Pinterest Unified Context-Intent Embeddings]]; [[Source Notes#SiriusBI]]; [[Source Notes#QueryAnswerBird Part 1]]; [[Source Notes#Amazon Bedrock Text-to-SQL]]; [[Source Notes#X5 Text2SQL Analytics]]; [[Source Notes#Multi-Agent Text-to-SQL System]].

## Prior-Art Categories

| Category | Representative systems | Core move | What it proves |
| --- | --- | --- | --- |
| Semantic-model analytics | [[Snowflake Cortex Analyst]], [[Anthropic Claude Analytics]] | Route through governed semantic entities before SQL | Accuracy comes from business grounding, not only model capability |
| SQL authoring assistants | [[Uber QueryGPT]], [[X5 Text2SQL]] | Help analysts produce SQL faster while keeping user review possible | Productivity value can appear before full autonomy |
| Domain-specialized agents | [[Uber Finch]] | Narrow scope to finance marts, Slack workflow, RBAC, and value aliases | Constraining domain and schema reduces ambiguity |
| Institutional-memory retrieval | [[Pinterest Analytics Agent]], [[Distyl Analytics Insight Engine]] | Convert historical SQL into structured intent, logic, and examples | Query history is useful after curation, not as raw grep |
| Full ChatBI platforms | [[SiriusBI]] | Combine multi-round dialogue, SQL generation, knowledge management, and insights | Text-to-SQL is one module inside BI decision support |
| Cloud reference architecture | [[Amazon Bedrock Text-to-SQL Architecture]] | Managed agent runtime, GraphRAG, function calling, AST validation, RLS | Production architecture needs orchestration and governance layers |
| Data-literacy assistants | [[QueryAnswerBird]] | Route between query generation, query explanation, table discovery, and log guidance | Users need data discovery and education, not just SQL |
| Enterprise multi-agent control | [[Gazprombank Multi-Agent Text-to-SQL]] | Separate input guard, NLU, schema RAG, SQL generation, verification, and audit | Role separation makes security and compliance explicit |

## Evidence Types

Engineering blogs contribute architecture details and negative results: Uber QueryGPT exposes iteration history, token-limit issues, and evaluation signals; X5 reports failed and successful experiments; Anthropic reports raw-query access failure, skill drift, adversarial-review costs, and correction harvesting. Academic or conference papers contribute benchmark structure and ablations: SiriusBI reports MRD-Q, Knowledge Management, table selection, and Data Insight ablations; JAR reports multi-table retrieval gains; ToolQA and InsightBench provide agent-level evaluation frames.

## Common Production Shape

The common production shape is:

1. Reduce ambiguity with governed data assets.
2. Retrieve structured context by artifact type.
3. Decompose the task into specialist agents or fixed workflow steps.
4. Generate SQL under constrained prompts, semantic-layer APIs, SIR, function calling, or logical schemas.
5. Validate before execution.
6. Enforce access control independently of the LLM.
7. Show provenance and capture feedback.
8. Convert failures into documentation, evals, and retrieval updates.

## Open Questions

The sources do not cover every major vendor or internal system. Missing evidence includes conference talks without transcripts, private postmortems, and long-term cost studies for maintaining semantic layers, skills, and query-history indexes.

Related pages: [[Enterprise Analytics Agents]], [[Architecture Pattern Catalog]], [[Production Lessons and Negative Results]], [[Production Integration Patterns]]
