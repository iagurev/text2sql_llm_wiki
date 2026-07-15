# Source Notes

This page is the provenance bridge for the first raw-source ingest. It gives a compact record of each processed source without mirroring the source text. The original files were moved to `raw/processed/` after ingestion.

## Analysis of Text-to-SQL Benchmarks

Source file: `raw/processed/Analysis of Text-to-SQL Benchmarks- Limitations, Challenges and Opportunities.pdf`

Anna Mitsopoulou and Georgia Koutrika, "Analysis of Text-to-SQL Benchmarks: Limitations, Challenges and Opportunities", EDBT 2025.

Key contribution: proposes a methodology for analyzing Text-to-SQL datasets across SQL, natural-language, and schema dimensions, and argues that raw accuracy is hard to interpret without dataset characteristics. The paper also proposes error-analysis metrics that separate structural, operator, and variable errors. In its Spider analysis, variable prediction is the dominant error source across tested models, followed by operator errors; structural mismatches are lower and more stable.

## Improving Text-to-SQL Evaluation Methodology

Source file: `raw/processed/Improving Text-to-SQL Evaluation Methodology.pdf`

Catherine Finegan-Dollak, Jonathan K. Kummerfeld, Li Zhang, Karthik Ramanathan, Sesh Sadasivam, Rui Zhang, and Dragomir Radev, "Improving Text-to-SQL Evaluation Methodology", ACL 2018.

Key contribution: shows that traditional question-based train/test splits overstate generalization because equivalent SQL queries can appear in both train and test with different wording. The paper proposes query-based splits, warns that variable anonymization removes a real ambiguity challenge, standardizes multiple datasets, introduces Advising, and shows a template slot-filling baseline can be competitive on redundant question splits while failing on query splits.

## Revisiting Code Similarity Evaluation

Source file: `raw/processed/Revisiting Code Similarity Evaluation with Abstract Syntax Tree Edit Distance.pdf`

Yewei Song, Cedric Lothritz, Daniel Tang, Tegawende F. Bissyande, and Jacques Klein, "Revisiting Code Similarity Evaluation with Abstract Syntax Tree Edit Distance", arXiv:2404.08817v2, 2024.

Key contribution: extends Tree Similarity of Edit Distance (TSED) beyond SQL to multiple programming languages using tree-sitter and APTED. The paper finds TSED correlates with BLEU, Jaccard, and GPT similarity, has useful alignment with execution match, and is much cheaper than GPT-based similarity scoring. It also warns that GPT similarity scoring is unstable and that TSED depends on parser quality and edit-operation weights.

## Is Table Retrieval a Solved Problem

Source file: `raw/processed/Is Table Retrieval a Solved Problem? Exploring Join-Aware Multi-Table Retrieval.pdf`

Peter Baile Chen, Yi Zhang, and Dan Roth, "Is Table Retrieval a Solved Problem? Exploring Join-Aware Multi-Table Retrieval", ACL 2024 paper; arXiv:2404.09889v3, 2025.

Key contribution: argues that table retrieval is not solved when a question requires multiple normalized tables and join compatibility is not explicit in the user query. The proposed Join-Aware Retrieval (JAR) reranker combines fine-grained query-table relevance with table-table join relevance through mixed-integer programming. It improves table retrieval and downstream Text-to-SQL execution accuracy on Spider and BIRD; gains are larger for queries requiring three or more tables.

## End-to-End Text-to-SQL Generation

Source file: `raw/processed/End-to-end Text-to-SQL Generation within an Analytics Insight Engine.pdf`

Karime Maamari and Amine Mhedhbi, "End-to-end Text-to-SQL Generation within an Analytics Insight Engine", arXiv:2406.12104v1, Compound AI Systems Workshop at AI + Data Summit 2024.

Key contribution: describes Distyl AI's production-oriented pipeline for complex enterprise SQL generation. It uses preprocessing to build intent-partitioned examples, domain instructions, and schema representations; inference performs query reformulation, intent classification, example and instruction selection, schema linking, COT planning, SQL generation, and self-correction; adaptation updates the external knowledge set from user and execution feedback. The stated target is at most 60 seconds and about 30 seconds average latency.

## InsightBench

Source file: `raw/processed/INSIGHTBENCH- EVALUATING BUSINESS ANALYTICS AGENTS THROUGH MULTI-STEP INSIGHT GENERATION.pdf`

Gaurav Sahu et al., "InsightBench: Evaluating Business Analytics Agents Through Multi-Step Insight Generation", ICLR 2025, arXiv:2407.06423v4.

Key contribution: introduces a benchmark of 100 synthetic enterprise-style datasets with planted insights and goals. It evaluates whether analytics agents can select useful questions, interpret answers, and summarize actionable insights rather than answer a single expert-written query. AgentPoirot outperforms a Pandas Agent baseline, and a LLaMA-3 evaluator is shown to be a feasible open-source alternative to GPT-based G-Eval for this benchmark.

## Evaluation and Benchmarking of LLM Agents

Source file: `raw/processed/Evaluation and Benchmarking of LLM Agents_ A Survey.pdf`

Mahmoud Mohammadi, Yipeng Li, Jane Lo, and Wendy Yip, "Evaluation and Benchmarking of LLM Agents: A Survey", KDD 2025, DOI 10.1145/3711896.3736570. This source was OCR-derived because the PDF pages were image-based.

Key contribution: proposes a two-dimensional taxonomy for agent evaluation. Evaluation objectives include agent behavior, capabilities, reliability, and safety/alignment. Evaluation process dimensions include interaction mode, evaluation data, metric computation, tooling, and contexts. It emphasizes enterprise gaps such as role-based access, compliance, long-horizon interaction, reliability guarantees, and dynamic environments.

## ToolQA

Source file: `raw/processed/ToolQA- A Dataset for LLM Question Answering with External Tools.pdf`

Yuchen Zhuang, Yue Yu, Kuan Wang, Haotian Sun, and Chao Zhang, "ToolQA: A Dataset for LLM Question Answering with External Tools", arXiv:2306.13304v1, 2023.

Key contribution: builds a QA benchmark where questions should require external tools rather than memorized model knowledge. It uses eight domains, thirteen tools, and programmatic answer generation. Baselines relying on internal knowledge perform poorly; the best tool-augmented baseline reaches about 43% on easy questions but only about 8% on hard questions. Major errors include wrong tool arguments, wrong data sources, hallucinated observations, long contexts, and low-quality retrieval.

## SiriusBI

Source file: `raw/processed/SiriusBI- A Comprehensive LLM-Powered Solution for Data Analytics in Business Intelligence.pdf`

Jie Jiang et al., "SiriusBI: A Comprehensive LLM-Powered Solution for Data Analytics in Business Intelligence", PVLDB 18(12), 2025, DOI 10.14778/3750601.3750610.

Key contribution: presents Tencent's deployed ChatBI system. SiriusBI combines knowledge management, Multi-Round Dialogue with Querying (MRD-Q), SQL generation, and a data insight module. It dynamically switches between one-step fine-tuned SQL generation when labeled data and domain similarity are sufficient, and two-step Semantic Intermediate Representation when cold-start or cross-domain conditions apply. Reported production SQL accuracies are 97% for Tencent Finance, 93% for Tencent Advertisement, and 96% for Tencent Cloud; a user study with 40 analysts reports a 30.2% average task-time reduction and SUS 84.2.

## A Survey on Employing LLMs for Text-to-SQL

Source file: `raw/processed/A Survey on Employing Large Language Models for Text-to-SQL Tasks.md`

Source URL: https://dl.acm.org/doi/10.1145/3737873

Key contribution: surveys LLM-based Text-to-SQL across benchmarks, metrics, prompt engineering, fine-tuning, model choices, and future directions. It categorizes prompt engineering into preprocessing, inference, and post-processing; highlights schema linking, sample data, primary/foreign keys, external knowledge, demonstrations, self-correction, and consistency; and notes that Spider 2.0 exposes a large real-world deployment gap, with current SOTA execution accuracy still low relative to practical needs.

## How Anthropic Enables Self-Service Data Analytics with Claude

Source file: `raw/processed/How Anthropic enables self-service data analytics with Claude.md`

Source URL: https://claude.com/blog/how-anthropic-enables-self-service-data-analytics-with-claude

Key contribution: frames analytics-agent accuracy as a context and verification problem rather than primarily a code-generation problem. Anthropic reports that about 95% of business analytics queries are automated via Claude with about 95% aggregate accuracy. It identifies concept-entity ambiguity, staleness, and retrieval failure as the main error modes, and attributes large gains to governed data foundations, semantic-layer-first routing, pairwise skills, offline evals, adversarial review, provenance, and correction harvesting.

## QueryGPT

Source file: `raw/processed/QueryGPT - Natural Language to SQL using Generative AI.md`

Source URL: https://www.uber.com/us/en/blog/query-gpt/

Key contribution: describes Uber's QueryGPT evolution from simple RAG to a production architecture with workspaces, an intent agent, table agent, and column prune agent. Uber reports about 1.2 million interactive queries per month on its data platform, with Operations contributing about 36%; QueryGPT targets reducing query authoring from about 10 minutes to about 3 minutes. Evaluation captures intent accuracy, table overlap, successful execution, non-empty output, and LLM-based qualitative query similarity. A limited release averaged about 300 daily active users, with 78% reporting time savings.

## Finch

Source file: `raw/processed/Unlocking Financial Insights with Finch_ Uber’s Conversational AI Data Agent.md`

Source URL: https://www.uber.com/in/en/blog/unlocking-financial-insights-with-finch/

Key contribution: describes Uber's finance-focused conversational data agent in Slack. Finch uses curated domain-specific data marts, a semantic layer over metadata, OpenSearch aliases for column names and values, LangGraph orchestration, RBAC, query validation, Slack status updates, and optional Google Sheets export. It evaluates sub-agent accuracy, supervisor routing accuracy, end-to-end queries, and regressions against historical queries, and plans human-in-the-loop validation for executive-critical answers.

## Pinterest Unified Context-Intent Embeddings

Source file: `raw/processed/Unified Context-Intent Embeddings for Scalable Text-to-SQL.md`

Source URL: https://medium.com/pinterest-engineering/unified-context-intent-embeddings-for-scalable-text-to-sql-793635e60aac

Key contribution: describes Pinterest's Analytics Agent, which scales Text-to-SQL and asset discovery by converting historical SQL into domain-enriched natural-language intent descriptions, embedding them, and combining them with structural/statistical query patterns and governance-aware ranking. Pinterest reports reducing its table footprint from about 400K to about 100K, supporting 2,500+ analytical users, reducing manual documentation effort by about 40% through AI-generated docs, auto-tagging over 40% of scoped columns through join-based lineage, and reducing overall manual documentation work by nearly 70%.

## Amazon Bedrock Text-to-SQL

Source file: `raw/processed/Text-to-SQL solution powered by Amazon Bedrock.md`

Source URL: https://aws.amazon.com/blogs/machine-learning/text-to-sql-solution-powered-by-amazon-bedrock/

Key contribution: presents a Bedrock-based architecture for business Text-to-SQL. It combines a supervisor agent in Bedrock AgentCore Runtime, GraphRAG over Amazon Neptune and OpenSearch, row-level security injection, structured SQL generation through function calling, AST-level deterministic validators, retry loops, test-time parallel compute, response synthesis, observability through CloudWatch, and prompt customization under guardrails. The article reports simple SQL generation in about 3-5 seconds in its deployment, excluding warehouse/query complexity variability.

## Snowflake Cortex Analyst

Source file: `raw/processed/Snowflake Cortex Analyst_ Behind the Scenes.md`

Source URL: https://www.snowflake.com/en/blog/engineering/snowflake-cortex-analyst-behind-the-scenes/

Key contribution: describes an agentic architecture around semantic models. Cortex Analyst uses classification, feature extraction, context enrichment with verified queries and relevant literals, multiple SQL generation agents, logical schema construction followed by post-processing, error correction through Snowflake services, and a synthesizer agent. Snowflake reports more than 90% SQL accuracy on real-world use cases and near 2x accuracy versus single-shot GPT-4o-style generation in its benchmark suite.

## QueryAnswerBird Part 1

Source file: `raw/processed/Introducing the AI Data Analyst “QueryAnswerBird” – Part 1. Utilization of RAG and Text-to-SQL.md`

Source URL: https://deliveryhero.jobs/blog/introducing-the-ai-data-analyst-queryanswerbird-part-1-utilization-of-rag-and-text-to-sql/

Key contribution: describes Woowa Brothers' QueryAnswerBird (QAB), an LLM/RAG/LangChain/LLMOps data-literacy product in Slack. It builds unstructured-data pipelines for terminology, table metadata, and query code; uses a router supervisor and multi-chain architecture; enriches metadata, business glossary, and few-shot SQL examples; and runs automated testing with internal leaderboards and more than 500 A/B tests. The Text-to-SQL feature returns high-quality reference queries in about 30 seconds to 1 minute but still has business-logic and question-understanding gaps.

## QueryAnswerBird Part 2

Source file: `raw/processed/Introducing the AI Data Analyst “QueryAnswerBird” – Part 2_ Data Discovery.md`

Source URL: https://deliveryhero.jobs/blog/introducing-the-ai-data-analyst-queryanswerbird-part-2-data-discovery/

Key contribution: expands QAB from Text-to-SQL to Data Discovery. It uses a Router Supervisor to classify data/business questions, guides vague questions, and provides query/table explanations, syntax verification, technical support, table/column usage guidance, and log-data guidance. Implementation details include SQLGlot table extraction, DDL reduction, column-name correction chains, LLM-enhanced table metadata, topic modeling, hybrid retrievers, and log terminology dictionaries.

## X5 Text2SQL Analytics

Source file: `raw/processed/Text2SQL в аналитике_ как мы научили ИИ понимать бизнес-запросы без посредников.md`

Source URL: https://habr.com/ru/companies/X5Tech/articles/949694/

Key contribution: describes X5 Tech's first Text2SQL service. The MVP focused on one customer-checks data mart with about 150 columns and several billion rows, avoiding joins at first. The pipeline handles dialogue-history rewriting, relevance filtering, clarification, schema/documentation/few-shot prompting, syntax checks, execution, answer-format selection, and visualization. The team built about 200 validation examples, found Execution Accuracy too strict for some real outputs, used LLM-as-judge, tested Vanna, PET-SQL, candidate ensembles, self-refinement, SQLAlchemy generation, and chose a Qwen-based architecture with few-shot examples and self-refinement at about 76% benchmark accuracy.

## X5 Open-Source Models Text2SQL

Source file: `raw/processed/Выжимаем максимум из опенсорсных моделей и готовим Text2SQL.md`

Source URL: https://habr.com/ru/companies/X5Tech/articles/981494/

Key contribution: reports later X5 experiments focused on open-source models and pipeline hardening. Requirements include messenger integration, up to 15-second response time, and text/table/chart output. Value Retriever grounds filter values in actual table values and adds about 5% Execution Accuracy; Column Retriever cuts prompt context from about 20K to 10K tokens without quality loss. Masking variable values improves few-shot retrieval by about 7%. The team reports CoT few-shot variants did not improve metrics, an 8B LoRA adapter trained on about 1,200 pairs did not generalize predictably to new tables, and pipeline architecture mattered more than simply increasing model size.

## Multi-Agent Text-to-SQL System

Source file: `raw/processed/Text-to-SQL нового поколения_ как мультиагентная система решает задачу.md`

Source URL: https://habr.com/ru/companies/gazprombank/articles/965292/

Key contribution: describes a six-agent Text-to-SQL architecture: Input-Guard-Agent, NLU-Agent, Schema-RAG-Agent, SQL-Generator-Agent, SQL-Verifier-Agent, and DB-Audit-Agent. The source emphasizes on-premise control, prompt-injection and PII filtering, RAG over schema and successful-query history, SQL safety/performance checks, PII masking, encrypted audit logging, and a broader agent framework with dynamic, workflow, and event-driven modes.

## Redefining Text-to-SQL Metrics

Source file: `raw/processed/Redefining text-to-SQL metrics by incorporating semantic and structural similarity.md`

Source URL: https://www.nature.com/articles/s41598-025-04890-9

Key contribution: proposes Query Affinity Score (QAS), combining code-embedding semantic similarity (`S_C`) and execution-result table similarity (`S_T`) through a weight parameter. The paper evaluates 11 Text-to-SQL model outputs on BIRD-dev, selects `w = 0.5` after rank-stability analysis, and argues that QAS exposes partial correctness and error magnitude that binary EM/EX metrics hide. Limitations include table-similarity computation time and memory for large results.

