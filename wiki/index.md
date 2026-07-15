# Text2SQL LLM Wiki Index

This index is the content-oriented catalog for the wiki. It should be read first before ingesting sources or answering questions from the wiki.

## Operating Pattern

- Raw sources are curated inputs and remain the source of truth.
- The wiki is the maintained synthesis layer: pages should compress, connect, and revise knowledge rather than mirror sources.
- Durable query results can be filed back into the wiki when they add reusable synthesis.
- This index should be updated whenever pages are created, renamed, merged, or substantially changed.

## Open Catalog Tasks

- Continue adding source-backed claims as new raw files are ingested.
- Split pages when a concept accumulates enough independent evidence to warrant a narrower page.
- Add inbound links when future pages introduce new named systems, benchmarks, or metrics.

## Overview Pages

- [[Enterprise Analytics Agents]] - Production analytics-agent patterns across Snowflake, Anthropic, Uber, Pinterest, X5, Amazon, QAB, SiriusBI, and related systems, including a system matrix, maturity pattern, and design heuristics.
- [[Text-to-SQL System Architecture]] - Reference pipeline for request handling, context retrieval, SQL generation, validation, execution, answer synthesis, component contracts, persistent state, and deployment surfaces.
- [[Semantic Context and Retrieval]] - Synthesis of semantic layers, schema linking, value retrieval, query-history embeddings, GraphRAG, join-aware table retrieval, retrieval signals, index design, and retrieval evaluation.
- [[Multi-Round and Agentic Text-to-SQL]] - Multi-turn state, clarification policy, agent roles, orchestration modes, agent boundaries, supervisor chains, and tool-use risks.
- [[Failure Modes and Guardrails]] - Failure taxonomy by pipeline stage, hallucination, ambiguity, stale metadata, unsafe SQL, observability, escalation, and risk-based guardrail routing.
- [[Text-to-SQL Evaluation and Benchmarks]] - Metrics, benchmark realism, train/test split pitfalls, error analysis, dataset construction, evaluation layers, and production metric bundles.
- [[SQL Similarity and Partial Correctness]] - Granular similarity metrics including QAS, AST/TSED, LLM-as-judge, judge protocols, metric families, and diagnostic metric selection.
- [[Model Adaptation for Text-to-SQL]] - Prompting, retrieval engineering, fine-tuning, PEFT, data flywheels, strategy switching, model-size tradeoffs, and maintenance cost.
- [[Analytics Agent Evaluation]] - Evaluation of analytics agents beyond SQL, including an evaluation pyramid, InsightBench, ToolQA, tool harnesses, telemetry schema, and human review.
- [[Source Notes]] - Compact provenance notes for processed sources.

## System Pages

- [[Snowflake Cortex Analyst]] - Semantic-model-centered agentic workflow with classification, feature extraction, verified query retrieval, literal retrieval, compiler-backed correction, and synthesis.
- [[Anthropic Claude Analytics]] - Claude-based self-service analytics built around governed datasets, semantic-layer-first skills, eval telemetry, adversarial review, and correction harvesting.
- [[Uber QueryGPT]] - Uber's broad SQL-authoring assistant with workspaces, intent routing, table selection, column pruning, and component-level evaluation.
- [[Uber Finch]] - Finance-focused Slack data agent using curated marts, OpenSearch aliases, RBAC, query validation, and planned human validation for executive-critical answers.
- [[Pinterest Analytics Agent]] - Analytics agent using governed catalog metadata, historical-query context-intent embeddings, structural/statistical query patterns, and governance-aware ranking.
- [[SiriusBI]] - Tencent ChatBI system with Knowledge Management, MRD-Q, dynamic one-step/two-step SQL generation, Data Insight, and production/user-study results.
- [[QueryAnswerBird]] - Woowa Brothers Slack data-literacy assistant with Router Supervisor, RAG chains, Text-to-SQL, query explanation, syntax verification, and Data Discovery.
- [[X5 Text2SQL]] - Retail Text2SQL case study covering a constrained MVP, Qwen-based generation, candidate experiments, Value Retriever, Column Retriever, masked few-shot retrieval, and LoRA limits.
- [[Amazon Bedrock Text-to-SQL Architecture]] - Bedrock AgentCore, GraphRAG, structured SQL generation, AST validation, RLS injection, retries, parallel compute, and CloudWatch observability.
- [[Distyl Analytics Insight Engine]] - Production Text-to-SQL pipeline with CTE-style example decomposition, intent-based retrieval, pseudo-SQL, self-correction, and feedback adaptation.
- [[Gazprombank Multi-Agent Text-to-SQL]] - Six-agent enterprise architecture with Input-Guard, NLU, Schema-RAG, SQL generation, SQL verification, DB audit, workflow mode, and event mode.

## Component Pages

- [[Semantic Layer and Skills]] - Governed semantic definitions and skill/runbook artifacts as the control layer for analytics agents.
- [[Value Grounding]] - Mapping user-mentioned entities to real database values and aliases before SQL generation.
- [[Verified Query Retrieval]] - Reusing human-verified or historically successful SQL patterns after structuring them by intent and business logic.
- [[SQL Verification and Audit]] - Syntax, schema, semantic, performance, security, execution, masking, and audit checks around generated SQL.
- [[Join-Aware Retrieval]] - Multi-table retrieval that considers query-table relevance and table-table join compatibility.

## Prior Art and Architecture Pattern Pages

- [[Production Prior Art Map]] - Comparative map of company production solutions, engineering blog evidence, deployed-system papers, and architecture categories.
- [[Production Lessons and Negative Results]] - Negative results and postmortem-style lessons, including raw SQL grep, LLM-generated definitions, skill drift, Vanna, SQLAlchemy, CoT, ensembles, and LoRA limits.
- [[Architecture Pattern Catalog]] - Comparative review of Text-to-SQL architecture patterns such as semantic-layer-first, RAG+few-shot, logical schema, SIR, function calling, candidate synthesis, and multi-agent workflow.
- [[Context Retrieval Pattern Catalog]] - Typed retrieval patterns for semantic entities, workspaces, tables, columns, values, verified queries, intent embeddings, GraphRAG, and hybrid data discovery.
- [[Schema Linking and Table Selection]] - Schema linking broken down into domain routing, table retrieval, column linking, value linking, join selection, and schema compression.
- [[Prompt and Program Synthesis]] - SQL, semantic-layer calls, logical-schema SQL, SIR, pseudo-SQL, function calling, candidates, ORM attempts, and analysis code as synthesis forms.
- [[Validation Repair and Execution Control]] - Validation, repair, execution, RLS, query limits, masking, and bounded retry loops.
- [[Human-in-the-Loop Review]] - Verified queries, human-owned semantic definitions, user table review, golden SQL, adversarial review, expert validation, and correction harvesting.

## Workflow Metrics and Error Analysis Pages

- [[Agent Workflow Metrics]] - Stage-by-stage metric map from query understanding through retrieval, SQL generation, validation, execution, answer quality, cost, safety, and overall correctness.
- [[Query Understanding Metrics]] - Metrics for intent accuracy, routing, ambiguity detection, clarification, follow-up rewriting, refusal quality, and entity extraction.
- [[Retrieval and Schema Metrics]] - Metrics for table recall, column recall, value match, join-path validity, verified-query relevance, context efficiency, and governance ranking.
- [[SQL Quality Metrics]] - Metrics for generated SQL, including EX, UEX, EM, VES, QAS, TSED, LLM-as-judge, syntax pass, schema validity, and analyst acceptance.
- [[Answer and Business Quality Metrics]] - Metrics for summaries, insights, chart validity, provenance, warnings, user satisfaction, task time, and human review.
- [[Operational Cost and Performance Metrics]] - Latency, token cost, GPU/model cost, warehouse cost, retry overhead, context size, and route-level cost metrics.
- [[Safety Reliability and Correctness Metrics]] - Safety, RBAC/RLS, PII, prompt injection, regression, drift, variance, repair, and correction metrics.
- [[Error Taxonomies]] - Stage-based and source-specific error taxonomies for Text-to-SQL, tool use, schema/value failures, and business ambiguity.
- [[Root Cause Analysis for Text-to-SQL]] - RCA workflow, earliest-wrong-stage principle, RCA outputs, and source-backed debugging patterns.
- [[Benchmark Design for Analytics Agents]] - Benchmark design for intent, retrieval, values, joins, validation, execution, answer quality, tool use, multi-turn, and regression cases.
- [[Regression Tracking and Feedback Loops]] - Feedback sources, regression lifecycle, correction harvesting, eval telemetry, A/B testing, and production learning loops.

## Production Integration and Quality Pages

- [[Production Integration Patterns]] - Slack, SQL editor, BI, data catalog, semantic layer, Sheets, MCP/HTTP, warehouse, vector, graph, auth, and observability integrations.
- [[Production Trace Schema]] - Trace fields needed for debugging, evaluation, audit, feedback, cost analysis, and versioning.
- [[Access Control and Data Governance]] - RBAC/RLS, entitlements, PII masking, audit, table tiers, canonical datasets, metadata trust, and governance as retrieval quality.
- [[System Quality Attributes]] - Accuracy, latency, cost, observability, maintainability, security, reliability, usability, and extensibility as production quality dimensions.
- [[Production Readiness Checklist]] - Checklist for data/context readiness, workflow, evaluation, operations, traceability, ownership, and incident readiness.

## Benchmark and Metric Pages

- [[Text-to-SQL Benchmark Landscape]] - Entity page for WikiSQL, Spider, BIRD, Spider 2.0, CoSQL, SParC, Dr.Spider, BIRD-Critic, and split-methodology issues.
- [[Query Affinity Score]] - Partial-correctness metric combining SQL semantic similarity and execution-result table similarity.
- [[Tree Similarity of Edit Distance]] - AST edit-distance metric using tree-sitter and APTED for structural code and SQL similarity diagnostics.
- [[ToolQA]] - External-tool QA benchmark with eight domains, thirteen tools, easy/hard splits, and tool-use error analysis.
- [[InsightBench]] - Multi-step business analytics benchmark for insight generation, summaries, and recommended actions.
