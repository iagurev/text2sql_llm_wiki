# Multi-Round and Agentic Text-to-SQL

Multi-round and agentic Text-to-SQL systems address the gap between benchmark-style single questions and real business conversations. In production, users omit context, use ambiguous business terms, ask follow-ups, and need clarification or safe refusal before SQL generation.

## Why Multi-Round Matters

[[SiriusBI]] identifies a continuity gap in single-round dialogue: later turns often omit time periods, metrics, or dimensions already mentioned earlier. Its MRD-Q module performs semantic completion from history and then asks guided clarification questions when a query lacks key dimensions, metrics, or unambiguous intent ([[Source Notes#SiriusBI]]). [[X5 Text2SQL]] similarly rewrites follow-up messages into standalone analytical questions using conversation history before entering Text2SQL ([[Source Notes#X5 Text2SQL Analytics]]).

[[Uber QueryGPT]] uses an intent agent to map prompts to business workspaces, and a table agent that lets users accept or edit selected tables before generation ([[Source Notes#QueryGPT]]). [[QueryAnswerBird]] uses a Router Supervisor to classify questions into chains such as query generation, query interpretation, syntax validation, table interpretation, and log guidance ([[Source Notes#QueryAnswerBird Part 1]]; [[Source Notes#QueryAnswerBird Part 2]]).

## Dialogue State

Multi-round systems need an explicit state object. The sources imply at least these fields:

- User and permission context: identity, role, workspace/domain, allowed datasets, and row-level security policy.
- Conversation carryover: previous metric, date range, entity filters, selected tables, chart/table preference, and prior answer.
- Intent state: current route, question type, required output, confidence, and whether SQL is needed.
- Semantic bindings: metric definitions, dimensions, candidate entities, resolved values, and rejected alternatives.
- Schema bindings: selected tables, columns, join paths, and reasons for excluding other assets.
- Execution state: candidate SQL, validation errors, result shape, runtime, row count, and warnings.
- Feedback state: user edits, corrections, thumbs up/down, and whether the turn should become an eval case.

SiriusBI's MRD-Q and X5's history rewriting both show that dialogue continuity must be resolved before SQL generation; otherwise, the generator receives a short follow-up that lacks the missing metric, period, or dimension ([[Source Notes#SiriusBI]]; [[Source Notes#X5 Text2SQL Analytics]]).

## Agent Roles

Across sources, the most common agent roles are:

- Input guard: blocks prompt injection, out-of-domain requests, PII requests, and unsafe instructions.
- Intent or NLU agent: classifies business domain, detects whether SQL is needed, extracts entities, and identifies missing details.
- Schema or context agent: retrieves tables, columns, values, business terms, examples, and verified queries.
- SQL generator: writes candidate SQL using a general or specialized model.
- Verifier or critic: checks syntax, schema validity, performance, safety, and semantic consistency.
- Executor or audit agent: runs queries with access controls, masking, limits, and logs.
- Synthesizer or insight agent: chooses among candidates, explains results, generates charts, and proposes actions.

[[Gazprombank Multi-Agent Text-to-SQL]] makes this role separation explicit with six agents: Input-Guard, NLU, Schema-RAG, SQL-Generator, SQL-Verifier, and DB-Audit ([[Source Notes#Multi-Agent Text-to-SQL System]]). [[Snowflake Cortex Analyst]] uses a similar pattern but adds feature extraction, multiple SQL-generation agents, logical schema construction, error correction, and synthesis ([[Source Notes#Snowflake Cortex Analyst]]).

## Orchestration Modes

The sources describe three orchestration modes that should not be conflated:

- Fixed workflow: deterministic sequence of classification, retrieval, generation, verification, execution, and synthesis. This is appropriate for most standard BI questions because it is auditable and easier to test.
- Dynamic agent routing: a supervisor selects chains or tools depending on the request, as in QAB's Router Supervisor or SiriusBI's MRD-Q plus SQL/Data Insight modules ([[Source Notes#QueryAnswerBird Part 1]]; [[Source Notes#SiriusBI]]).
- Event-driven automation: an agent reacts to data changes or scheduled monitoring tasks. The Gazprombank source includes this as a broader agent mode, but it requires stronger audit and alerting controls than interactive query answering ([[Source Notes#Multi-Agent Text-to-SQL System]]).

Snowflake's multiple SQL-generation agents and synthesizer are a specialized form of dynamic routing: the system explores candidate generations and then consolidates them under compiler-backed validation rather than letting one free-form agent control the whole workflow ([[Source Notes#Snowflake Cortex Analyst]]).

## Clarification Versus Guessing

Clarification is a safety and accuracy mechanism. Snowflake rejects ambiguous questions such as "best product" when the semantic model offers several possible metrics, then suggests answerable alternatives ([[Source Notes#Snowflake Cortex Analyst]]). SiriusBI's intent querying retrieves domain-specific knowledge before deciding whether to rewrite the query or ask disambiguating options ([[Source Notes#SiriusBI]]). X5 asks users to provide missing periods, metrics, regions, or closest matching values rather than hallucinating filters ([[Source Notes#X5 Text2SQL Analytics]]; [[Source Notes#X5 Open-Source Models Text2SQL]]).

## Clarification Policy

Clarification should be triggered when the missing information changes the business answer, not for every low-confidence token. Practical triggers include:

- Metric ambiguity: "sales", "revenue", "active users", or "best" maps to multiple governed definitions.
- Time ambiguity: no period is supplied for a time-sensitive metric.
- Entity ambiguity: a user-supplied brand, store, region, product, or business unit has several close matches.
- Grain ambiguity: the request does not specify whether the answer should be by day, week, store, SKU, customer, or campaign.
- Join ambiguity: several plausible join paths exist with different semantics.
- Permission ambiguity: the user asks for a dataset or detail level that may be restricted.
- Output ambiguity: the user asks for "analysis" but the system must choose between SQL, table, chart, or narrative insight.

The user experience should present answerable alternatives rather than a generic "please clarify". Snowflake's ambiguous-question rejection and X5's closest-value matching both point toward constrained options that keep the conversation moving ([[Source Notes#Snowflake Cortex Analyst]]; [[Source Notes#X5 Open-Source Models Text2SQL]]).

## Agentic Execution

Autonomous-agent approaches become more important as tasks become real-world workflows rather than isolated queries. The LLM survey notes that Spider 2.0 favors agent-based methods because real tasks require database interaction, external knowledge, dialect handling, ambiguity resolution, and iterative planning ([[Source Notes#A Survey on Employing LLMs for Text-to-SQL]]). The agent-evaluation survey separates agent behavior from capabilities such as tool use, planning, memory, and multi-agent collaboration, which is useful when evaluating these systems beyond SQL execution accuracy ([[Source Notes#Evaluation and Benchmarking of LLM Agents]]).

However, agentic flexibility creates risk. ToolQA shows that tool-using LLMs fail through wrong arguments, wrong data sources, hallucinated observations, infeasible actions, context overflow, and low-quality retrieval ([[Source Notes#ToolQA]]). This implies that Text-to-SQL agents need execution feedback, constrained tool schemas, and observability, not just chain-of-thought prompts.

## Agent Boundaries

Agentic systems should make tool schemas and allowed actions narrow:

- The generator should not execute SQL directly; it should submit candidates to a verifier/governor.
- The verifier should not invent new business definitions; it should check candidates against retrieved definitions and metadata.
- The executor should enforce permissions independently of the LLM's reasoning.
- The synthesizer should not hide SQL, freshness, filters, or warnings when the result may influence business decisions.
- The feedback collector should preserve user corrections as evaluation artifacts, not just chat history.

This separation is consistent with Gazprombank's Input-Guard, SQL-Verifier, and DB-Audit roles, and with Bedrock's split between supervisor agent, validators, RLS injection, and response synthesis ([[Source Notes#Multi-Agent Text-to-SQL System]]; [[Source Notes#Amazon Bedrock Text-to-SQL]]).

## Open Questions

The sources do not resolve how much autonomy should be allowed in BI contexts. Gazprombank argues for dynamic, workflow, and event-driven modes, and explicitly warns against using agents when deterministic automation suffices ([[Source Notes#Multi-Agent Text-to-SQL System]]). That aligns with a practical rule: use workflow for predictable control, and agentic exploration only where ambiguity and investigation are intrinsic.

Related pages: [[Enterprise Analytics Agents]], [[Text-to-SQL System Architecture]], [[Gazprombank Multi-Agent Text-to-SQL]], [[SQL Verification and Audit]], [[Analytics Agent Evaluation]], [[Failure Modes and Guardrails]]
