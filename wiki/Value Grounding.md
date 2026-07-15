# Value Grounding

Value grounding is the process of mapping user-mentioned entities to actual database values before SQL generation. It is a distinct retrieval problem from table or column retrieval, and it often determines whether a generated query returns the intended rows.

Sources: [[Source Notes#X5 Open-Source Models Text2SQL]]; [[Source Notes#Snowflake Cortex Analyst]]; [[Source Notes#Finch]]; [[Source Notes#QueryGPT]]; [[Source Notes#A Survey on Employing LLMs for Text-to-SQL]].

## Failure Mode

Business users use aliases, abbreviations, typos, or common names that do not match stored values. Snowflake gives the example of a user asking for "USA" while the database stores "United States of America". QueryGPT tracks non-empty output because a generated filter such as `status = "Finished"` can execute successfully while the correct value is `Completed`, returning no rows.

BIRD is relevant because it explicitly stresses noisy values, external knowledge grounding, and large databases. The LLM Text-to-SQL survey treats dirty values and grounding as part of the shift from Spider-style academic parsing toward real-world database use.

## Implementations

X5's Value Retriever checks actual table values for filter entities. If exact match fails, it searches close values and asks the user for confirmation. This added about 5% Execution Accuracy and reduced ambiguity in user questions.

Snowflake Cortex Analyst retrieves relevant literals from the semantic model as part of context enrichment. Finch stores natural-language aliases for both SQL table columns and values in OpenSearch, improving `WHERE` clause filters for finance terminology. QueryGPT measures empty-output queries to detect value hallucination.

## Evaluation

Value grounding should be evaluated separately from final SQL:

- Entity extraction accuracy: did the system identify the user-mentioned value?
- Candidate value recall: was the correct database value in the retrieved set?
- Confirmation quality: did the system ask a useful clarification when candidates were ambiguous?
- Empty-result rate: did successful SQL return zero rows because of wrong literals?
- Downstream EX/UEX gain: did value retrieval improve final query correctness?

## Design Pattern

The retrieval index should include normalized values, aliases, common abbreviations, business labels, active/inactive status, and where the value is valid. For high-cardinality columns, value retrieval should be scoped by candidate table and column to avoid suggesting plausible but irrelevant values.

## Open Questions

The sources do not settle how to scale value indexes for extremely high-cardinality fields without leaking sensitive values or overwhelming prompts.

Related pages: [[Semantic Context and Retrieval]], [[X5 Text2SQL]], [[Uber Finch]], [[Snowflake Cortex Analyst]], [[Failure Modes and Guardrails]]
