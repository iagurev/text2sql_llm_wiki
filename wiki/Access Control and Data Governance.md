# Access Control and Data Governance

Access control and data governance define the safe operating boundary for analytics agents. They decide what data can be retrieved, what SQL can be executed, what results can be shown, and which metadata is trustworthy enough for generation.

Sources: [[Source Notes#Finch]]; [[Source Notes#Amazon Bedrock Text-to-SQL]]; [[Source Notes#Multi-Agent Text-to-SQL System]]; [[Source Notes#Pinterest Unified Context-Intent Embeddings]]; [[Source Notes#How Anthropic Enables Self-Service Data Analytics with Claude]].

## Governance Inputs

- Canonical datasets and semantic-layer definitions.
- Table tiers, ownership, freshness, and documentation quality.
- Column-level metadata, lineage, valid values, and business glossary.
- Row-level security policies and entitlement tables.
- PII classification and masking rules.
- Audit and retention policies.

Pinterest's governance program reduced table sprawl from about 400K to about 100K and made table tiering and catalog metadata available to retrieval. Anthropic argues that canonical datasets reduce ambiguity before retrieval. Finch and Bedrock enforce RBAC/RLS in the execution path.

## Access Enforcement

Access control must not rely on the LLM. The executor should inject row-level filters, block unauthorized tables, mask sensitive outputs, and log audit metadata independently of the model's reasoning.

Bedrock injects RLS filters based on entitlement tables. Finch uses RBAC for finance data. Gazprombank's DB-Audit-Agent masks PII and writes encrypted audit logs.

## Governance as Retrieval Quality

Governance is also a ranking signal. A fresh Tier 1 table with an owner and documentation should outrank a semantically similar stale table. This is explicit in Pinterest's governance-aware ranking and implicit in Anthropic's canonical-source approach.

## Open Questions

The sources do not define how to reconcile user permissions with retrieval over metadata itself. In some organizations, even table names, sample values, or query history may be sensitive.

Related pages: [[Semantic Layer and Skills]], [[SQL Verification and Audit]], [[Production Integration Patterns]], [[Safety Reliability and Correctness Metrics]]
