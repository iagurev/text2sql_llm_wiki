# QueryAnswerBird

QueryAnswerBird is Woowa Brothers' Slack-based AI data analyst for Text-to-SQL and Data Discovery. It started as a hackathon product and evolved into a RAG, LangChain, LLMOps, and multi-chain data-literacy system.

Sources: [[Source Notes#QueryAnswerBird Part 1]]; [[Source Notes#QueryAnswerBird Part 2]].

## Product Motivation

Woowa Brothers surveyed internal users and found that about 95% of respondents used data for work, but more than half wanted to use SQL and lacked time or confidence to learn it. QAB therefore targets data literacy, not just SQL generation.

The system is exposed through Slack to make asking data questions easier than opening a separate analytics tool.

## Architecture

QAB builds pipelines that collect unstructured data such as business terminology, table metadata, and data extraction code. It uses RAG over these artifacts and a Router Supervisor chain that maps user questions to specialized chains:

- Query generation.
- Query interpretation.
- Query syntax validation.
- Table interpretation.
- Log table utilization guide.
- Column and table utilization guide.

Each chain uses its own search algorithms so retrieval can be specialized to the answer type.

## Text-to-SQL Chain

QAB enriches table metadata with purpose, characteristics, column descriptions, key values, keywords, common services, and related questions. It also creates a Text-to-SQL-specific business glossary from the organization's governance glossary.

The query generation prompt adapts ReAct-style reasoning and tool use: the model reasons step by step while dynamically searching and selecting data relevant to the question. QAB built an automated testing environment with internal leaderboards, dozens of metrics, and more than 500 A/B tests. The query generation and interpretation feature was developed in two months and returns reference queries in about 30 seconds to 1 minute.

## Data Discovery

QAB Part 2 expands beyond query generation. Beta feedback showed demand for query explanations, table explanations, table/column discovery, syntax checks, and log guidance.

The Data Discovery layer scores question specificity and data relevance before routing. Vague questions receive guided examples rather than direct hallucinated answers. Query explanation uses SQLGlot and regular expressions to extract table names, then retrieves DDL from vector stores. DDL reduction keeps only columns used in the query plus essential keys and partitions to reduce token use and hallucination risk.

Syntax verification is split into a column-name correction chain and a query syntax/optimization chain. Table and column utilization guidance uses LLM-enhanced metadata, business term dictionaries, topic modeling, and hybrid retrieval. Log data guidance maps user terms to log terminology from Log Checker rather than table DDL.

## Limits

The team reports remaining gaps in business logic accuracy and question understanding. QAB also found that LLM-generated metadata can hallucinate incorrect table information, requiring prompt refinement and correction logic.

## Open Questions

QAB is a strong example of a data-literacy product, but the sources do not report aggregate SQL accuracy or production adoption metrics comparable to Snowflake, Anthropic, SiriusBI, or Pinterest.

Related pages: [[Enterprise Analytics Agents]], [[Verified Query Retrieval]], [[Multi-Round and Agentic Text-to-SQL]], [[Analytics Agent Evaluation]], [[Text-to-SQL System Architecture]]
