# Amazon Bedrock Text-to-SQL Architecture

The Amazon Bedrock Text-to-SQL source is a reference architecture for building governed business Text-to-SQL with AgentCore Runtime, GraphRAG, function calling, AST validators, RLS injection, retries, and observability.

Source: [[Source Notes#Amazon Bedrock Text-to-SQL]].

## Orchestration

Amazon Bedrock AgentCore Runtime hosts a supervisor agent that coordinates the workflow. It routes questions, invokes GraphRAG search, enforces row-level security, triggers SQL generation and validation, executes queries against a database such as Amazon Redshift, and supports entry points such as MCP and HTTP for embedded analytics surfaces and custom applications.

AgentCore observability feeds execution traces and performance metrics into CloudWatch.

## Question Processing

The question processor classifies requests. Straightforward atomic questions can go directly to retrieval and SQL generation. Complex or multi-part questions are decomposed into self-contained subquestions that can be processed in parallel by separate agent teams. This is useful for analytical questions spanning several domains, periods, or dimensions.

## GraphRAG

The architecture uses a knowledge graph over Amazon Neptune and OpenSearch. It stores table ontology and relationships between business entities, metrics, terminology, and organizational hierarchy, enriched with domain knowledge from table owners and subject matter experts.

GraphRAG retrieval has three phases:

1. Vector search in OpenSearch finds relevant values, column names, and table descriptions.
2. Graph traversal in Neptune follows relationships from matched values to parent columns and tables.
3. The retrieved context gives SQL generation enough information about relevant assets and how they connect.

## SQL Generation and Validation

The system uses Bedrock function calling to produce SQL as structured data, reducing fragile post-processing. Generated SQL then passes deterministic AST-level validators that flag risky operations, unbounded scans, missing filters, and incorrect aggregation logic. Validator feedback drives a retry loop until a valid executable query is produced or the retry budget is exhausted.

The source argues that prompt engineering alone cannot catch syntactically valid but semantically dangerous SQL, so deterministic validators are a non-negotiable safety layer.

## Governance

Row-Level Security integration injects filters into generated SQL based on composite entitlement tables. The user does not need to see these filters, but enforcement happens before execution.

For ambiguous or complex questions, test-time parallel compute can generate multiple answers or reasoning paths and synthesize via majority voting.

## Reported Performance

The source reports simple SQL generation in about 3-5 seconds in its deployment, excluding variable warehouse and query complexity.

## Open Questions

The architecture is cloud-reference guidance rather than a published benchmark. It does not report end-to-end accuracy on a public or private eval set, so its main value is architectural rather than comparative.

Related pages: [[Text-to-SQL System Architecture]], [[Join-Aware Retrieval]], [[SQL Verification and Audit]], [[Failure Modes and Guardrails]], [[Enterprise Analytics Agents]]
