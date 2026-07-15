# Text2SQL LLM Wiki Log

This log is the chronological, append-only record of wiki activity. Use consistent headings so recent work can be found with simple text search.

## [2026-07-16] schema | Move index and log to vault root

Moved the wiki catalog and activity log from `wiki/index.md` and `wiki/log.md` to root-level `index.md` and `log.md`. Updated `AGENTS.md` so future ingest, query, and lint workflows use the root-level files while content pages remain under `wiki/`.

## [2026-07-15] ingest | Analysis of Text-to-SQL Benchmarks

Ingested `Analysis of Text-to-SQL Benchmarks- Limitations, Challenges and Opportunities.pdf`; added benchmark-analysis, dataset-characterization, and error-analysis claims to [[Text-to-SQL Evaluation and Benchmarks]], [[SQL Similarity and Partial Correctness]], and [[Source Notes]].

## [2026-07-15] ingest | Improving Text-to-SQL Evaluation Methodology

Ingested `Improving Text-to-SQL Evaluation Methodology.pdf`; added query-based split, variable-anonymization, and multi-dataset evaluation claims to [[Text-to-SQL Evaluation and Benchmarks]] and [[Source Notes]].

## [2026-07-15] ingest | Revisiting Code Similarity Evaluation with Abstract Syntax Tree Edit Distance

Ingested `Revisiting Code Similarity Evaluation with Abstract Syntax Tree Edit Distance.pdf`; added AST/TSED and GPT-similarity stability claims to [[SQL Similarity and Partial Correctness]] and [[Source Notes]].

## [2026-07-15] ingest | Is Table Retrieval a Solved Problem?

Ingested `Is Table Retrieval a Solved Problem? Exploring Join-Aware Multi-Table Retrieval.pdf`; added join-aware retrieval claims to [[Semantic Context and Retrieval]] and [[Source Notes]].

## [2026-07-15] ingest | End-to-End Text-to-SQL Generation within an Analytics Insight Engine

Ingested `End-to-end Text-to-SQL Generation within an Analytics Insight Engine.pdf`; added Distyl pipeline claims to [[Text-to-SQL System Architecture]], [[Model Adaptation for Text-to-SQL]], and [[Source Notes]].

## [2026-07-15] ingest | InsightBench

Ingested `INSIGHTBENCH- EVALUATING BUSINESS ANALYTICS AGENTS THROUGH MULTI-STEP INSIGHT GENERATION.pdf`; added multi-step analytics benchmark claims to [[Analytics Agent Evaluation]] and [[Source Notes]].

## [2026-07-15] ingest | Evaluation and Benchmarking of LLM Agents

Ingested OCR-derived `Evaluation and Benchmarking of LLM Agents_ A Survey.pdf`; added agent-evaluation taxonomy claims to [[Analytics Agent Evaluation]], [[Multi-Round and Agentic Text-to-SQL]], and [[Source Notes]].

## [2026-07-15] ingest | ToolQA

Ingested `ToolQA- A Dataset for LLM Question Answering with External Tools.pdf`; added tool-use benchmark and error-mode claims to [[Analytics Agent Evaluation]], [[Failure Modes and Guardrails]], and [[Source Notes]].

## [2026-07-15] ingest | SiriusBI

Ingested `SiriusBI- A Comprehensive LLM-Powered Solution for Data Analytics in Business Intelligence.pdf`; added ChatBI architecture, MRD-Q, dynamic strategy switching, evaluation, and production-results claims to [[Enterprise Analytics Agents]], [[Text-to-SQL System Architecture]], [[Semantic Context and Retrieval]], [[Model Adaptation for Text-to-SQL]], [[Analytics Agent Evaluation]], and [[Source Notes]].

## [2026-07-15] ingest | A Survey on Employing Large Language Models for Text-to-SQL Tasks

Ingested `A Survey on Employing Large Language Models for Text-to-SQL Tasks.md`; added survey taxonomy, benchmark, prompt-engineering, fine-tuning, and future-direction claims across evaluation, architecture, retrieval, and adaptation pages.

## [2026-07-15] ingest | How Anthropic Enables Self-Service Data Analytics with Claude

Ingested `How Anthropic enables self-service data analytics with Claude.md`; added governed-data, skills, semantic-layer, eval, and correction-harvesting claims to [[Enterprise Analytics Agents]], [[Semantic Context and Retrieval]], [[Failure Modes and Guardrails]], [[Analytics Agent Evaluation]], and [[Source Notes]].

## [2026-07-15] ingest | QueryGPT

Ingested `QueryGPT - Natural Language to SQL using Generative AI.md`; added Uber QueryGPT architecture and evaluation claims to [[Enterprise Analytics Agents]], [[Semantic Context and Retrieval]], [[Text-to-SQL Evaluation and Benchmarks]], and [[Source Notes]].

## [2026-07-15] ingest | Finch

Ingested `Unlocking Financial Insights with Finch_ Uber’s Conversational AI Data Agent.md`; added finance-agent architecture, metadata aliasing, RBAC, and evaluation claims to [[Enterprise Analytics Agents]], [[Semantic Context and Retrieval]], [[Analytics Agent Evaluation]], and [[Source Notes]].

## [2026-07-15] ingest | Pinterest Unified Context-Intent Embeddings

Ingested `Unified Context-Intent Embeddings for Scalable Text-to-SQL.md`; added query-history embedding, governance-aware ranking, documentation automation, and production adoption claims to [[Enterprise Analytics Agents]], [[Semantic Context and Retrieval]], and [[Source Notes]].

## [2026-07-15] ingest | Amazon Bedrock Text-to-SQL

Ingested `Text-to-SQL solution powered by Amazon Bedrock.md`; added GraphRAG, structured SQL generation, AST validation, RLS, and response synthesis claims to [[Enterprise Analytics Agents]], [[Text-to-SQL System Architecture]], [[Semantic Context and Retrieval]], and [[Source Notes]].

## [2026-07-15] ingest | Snowflake Cortex Analyst

Ingested `Snowflake Cortex Analyst_ Behind the Scenes.md`; added semantic-model, multi-agent, logical-schema, verified-query, literal retrieval, and accuracy claims to [[Enterprise Analytics Agents]], [[Text-to-SQL System Architecture]], [[Multi-Round and Agentic Text-to-SQL]], and [[Source Notes]].

## [2026-07-15] ingest | QueryAnswerBird Part 1

Ingested `Introducing the AI Data Analyst “QueryAnswerBird” – Part 1. Utilization of RAG and Text-to-SQL.md`; added RAG, metadata augmentation, router chain, LLMOps, and evaluation claims to [[Enterprise Analytics Agents]], [[Semantic Context and Retrieval]], [[Multi-Round and Agentic Text-to-SQL]], and [[Source Notes]].

## [2026-07-15] ingest | QueryAnswerBird Part 2

Ingested `Introducing the AI Data Analyst “QueryAnswerBird” – Part 2_ Data Discovery.md`; added data-discovery, query explanation, syntax verification, and log-guidance claims to [[Analytics Agent Evaluation]], [[Multi-Round and Agentic Text-to-SQL]], and [[Source Notes]].

## [2026-07-15] ingest | X5 Text2SQL Analytics

Ingested `Text2SQL в аналитике_ как мы научили ИИ понимать бизнес-запросы без посредников.md`; added X5 MVP architecture, evaluation, candidate-selection, visualization, and model-selection claims to [[Enterprise Analytics Agents]], [[Text-to-SQL System Architecture]], [[Text-to-SQL Evaluation and Benchmarks]], [[SQL Similarity and Partial Correctness]], and [[Source Notes]].

## [2026-07-15] ingest | X5 Open-Source Models Text2SQL

Ingested `Выжимаем максимум из опенсорсных моделей и готовим Text2SQL.md`; added Value Retriever, Column Retriever, masked few-shot, open-source model, LoRA, and pipeline-hardening claims to [[Enterprise Analytics Agents]], [[Semantic Context and Retrieval]], [[Failure Modes and Guardrails]], [[Model Adaptation for Text-to-SQL]], and [[Source Notes]].

## [2026-07-15] ingest | Multi-Agent Text-to-SQL System

Ingested `Text-to-SQL нового поколения_ как мультиагентная система решает задачу.md`; added six-agent architecture, security, verification, audit, and workflow/event-mode claims to [[Multi-Round and Agentic Text-to-SQL]], [[Failure Modes and Guardrails]], and [[Source Notes]].

## [2026-07-15] ingest | Redefining Text-to-SQL Metrics

Ingested `Redefining text-to-SQL metrics by incorporating semantic and structural similarity.md`; added QAS, semantic/table similarity, partial-correctness, and metric-cost claims to [[SQL Similarity and Partial Correctness]], [[Text-to-SQL Evaluation and Benchmarks]], and [[Source Notes]].

## [2026-07-16] query | Wiki enrichment pass

Expanded the existing synthesis wiki without adding new raw sources. Added detailed system matrices, component contracts, retrieval signal tables, index design notes, multi-round dialogue state, clarification policy, failure-stage taxonomy, risk-based guardrail routing, evaluation layers, production metric bundles, SQL similarity metric families, LLM-judge protocol, adaptation levers, data-flywheel guidance, analytics-agent evaluation pyramid, tool harness, telemetry schema, and human-review guidance across [[Enterprise Analytics Agents]], [[Text-to-SQL System Architecture]], [[Semantic Context and Retrieval]], [[Multi-Round and Agentic Text-to-SQL]], [[Failure Modes and Guardrails]], [[Text-to-SQL Evaluation and Benchmarks]], [[SQL Similarity and Partial Correctness]], [[Model Adaptation for Text-to-SQL]], and [[Analytics Agent Evaluation]].

## [2026-07-16] query | Entity page expansion

Split the broad synthesis layer into more granular named pages and enriched them from processed sources. Added system pages for [[Snowflake Cortex Analyst]], [[Anthropic Claude Analytics]], [[Uber QueryGPT]], [[Uber Finch]], [[Pinterest Analytics Agent]], [[SiriusBI]], [[QueryAnswerBird]], [[X5 Text2SQL]], [[Amazon Bedrock Text-to-SQL Architecture]], [[Distyl Analytics Insight Engine]], and [[Gazprombank Multi-Agent Text-to-SQL]]. Added component pages for [[Semantic Layer and Skills]], [[Value Grounding]], [[Verified Query Retrieval]], [[SQL Verification and Audit]], and [[Join-Aware Retrieval]]. Added benchmark and metric pages for [[Text-to-SQL Benchmark Landscape]], [[Query Affinity Score]], [[Tree Similarity of Edit Distance]], [[ToolQA]], and [[InsightBench]]. Updated [[index|the index]] and core overview pages with cross-links.

## [2026-07-16] query | Prior art, metrics, and production quality expansion

Expanded the wiki with additional concept pages requested for production prior art, comparative architecture review, stage-level metrics, error analysis, and production integration. Added [[Production Prior Art Map]], [[Production Lessons and Negative Results]], [[Architecture Pattern Catalog]], [[Context Retrieval Pattern Catalog]], [[Schema Linking and Table Selection]], [[Prompt and Program Synthesis]], [[Validation Repair and Execution Control]], [[Human-in-the-Loop Review]], [[Agent Workflow Metrics]], [[Query Understanding Metrics]], [[Retrieval and Schema Metrics]], [[SQL Quality Metrics]], [[Answer and Business Quality Metrics]], [[Operational Cost and Performance Metrics]], [[Safety Reliability and Correctness Metrics]], [[Error Taxonomies]], [[Root Cause Analysis for Text-to-SQL]], [[Benchmark Design for Analytics Agents]], [[Regression Tracking and Feedback Loops]], [[Production Integration Patterns]], [[Production Trace Schema]], [[Access Control and Data Governance]], [[System Quality Attributes]], and [[Production Readiness Checklist]].
