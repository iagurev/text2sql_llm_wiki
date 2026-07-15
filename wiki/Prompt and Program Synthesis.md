# Prompt and Program Synthesis

Prompt and program synthesis covers how a system turns grounded context into executable logic: raw SQL, structured function calls, semantic-layer calls, pseudo-SQL, SIR, CTE sketches, ORM code, or post-SQL analysis programs.

Sources: [[Source Notes#A Survey on Employing LLMs for Text-to-SQL]]; [[Source Notes#End-to-End Text-to-SQL Generation]]; [[Source Notes#SiriusBI]]; [[Source Notes#Amazon Bedrock Text-to-SQL]]; [[Source Notes#X5 Text2SQL Analytics]]; [[Source Notes#QueryAnswerBird Part 1]].

## Synthesis Forms

| Form | Example | Use |
| --- | --- | --- |
| Direct SQL | Most Text-to-SQL systems | Lowest integration overhead |
| Logical-schema SQL | [[Snowflake Cortex Analyst]] | Hides physical schema complexity |
| Semantic-layer function call | [[Anthropic Claude Analytics]] | Consistent governed metrics |
| Function-calling structured SQL | [[Amazon Bedrock Text-to-SQL Architecture]] | Enforces output schema for validators |
| Pseudo-SQL and COT plan | [[Distyl Analytics Insight Engine]] | Helps decompose complex queries |
| Semantic Intermediate Representation | [[SiriusBI]] | Cold-start and cross-domain SQL generation |
| Multiple SQL candidates | [[Snowflake Cortex Analyst]], [[X5 Text2SQL]] | Robustness through diversity |
| SQLAlchemy or ORM code | Negative result in [[X5 Text2SQL]] | Potential dialect abstraction, but worse in source experiment |
| Python/pandas analysis code | [[InsightBench]] agents | Multi-step analysis beyond SQL |

## Prompt Inputs

Strong prompts typically include task instructions, selected schema, semantic definitions, value candidates, verified examples, SQL dialect rules, output format constraints, and safety constraints. The survey organizes prompt engineering into preprocessing, inference, and post-processing; Distyl makes this concrete by preparing examples, instructions, and schema representations ahead of inference.

## Synthesis Risks

The synthesis step can fail even with good retrieval:

- The model ignores a required filter or grain.
- It invents nonexistent tables, columns, or functions.
- It uses the wrong SQL dialect.
- It produces syntactically valid but semantically wrong SQL.
- It overfits to few-shot literal values rather than query structure.
- It generates a full script when only a query is expected, as X5 observed in SQLAlchemy experiments.

## Design Rule

The more risky the domain, the more synthesis should move from free-form text toward structured, checkable representations: semantic-layer calls, function-calling outputs, SIR, logical schemas, validators, and bounded retry loops.

## Open Questions

The sources do not establish when intermediate representations outperform direct SQL under the same retrieval and validation stack. SiriusBI provides evidence for SIR under cold-start/cross-domain conditions, while X5 found some paper architectures did not transfer cleanly.

Related pages: [[Architecture Pattern Catalog]], [[Model Adaptation for Text-to-SQL]], [[Validation Repair and Execution Control]], [[SQL Quality Metrics]]
