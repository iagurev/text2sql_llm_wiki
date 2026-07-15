# Distyl Analytics Insight Engine

Distyl AI's Analytics Insight Engine is a production-oriented Text-to-SQL pipeline for data analysts. It emphasizes preprocessing knowledge into examples, instructions, and schema representations; retrieving intent-relevant context at inference; and adapting from user and execution feedback.

Source: [[Source Notes#End-to-End Text-to-SQL Generation]].

## Requirements

The source states three production requirements:

- Accuracy on complex enterprise SQL.
- Latency of at most 60 seconds and about 30 seconds on average.
- Dynamic improvement through feedback.

These requirements make the system closer to a compound AI workflow than a single SQL-generation model.

## Preprocessing

Distyl constructs an external knowledge set containing examples, instructions, and schema representations. SQL examples are reformatted into hierarchical CTE-based sketches and decomposed into subcomponents. Instructions are derived from examples and domain experts. Examples and instructions are partitioned by user intent.

This preprocessing step makes retrieval more structured: the system can retrieve examples by intent, then retrieve instructions conditioned on both the query and selected examples.

## Inference Pipeline

At inference, the user query is reformulated into a canonical form and classified by intent. The system retrieves examples, instructions, and schema elements in order. It then uses chain-of-thought planning augmented with pseudo-SQL from selected examples before generating candidate SQL.

Self-correction uses syntax and semantic execution feedback. The source presents this as a loop: candidate SQL, execution or model-based feedback, and SQL regeneration.

## Adaptation

The adaptation phase updates the external knowledge set based on user feedback and syntactic or semantic execution errors. This makes Distyl's approach similar to a curated data flywheel: failed queries become future retrieval, instruction, or example improvements rather than one-off chat history.

## Design Implications

Distyl's page is a bridge between academic prompting and production engineering:

- CTE-based sketches preserve useful SQL structure without treating whole queries as opaque examples.
- Intent partitioning reduces the search space for example retrieval.
- Feedback-driven adaptation turns evaluation into knowledge maintenance.

## Open Questions

The paper describes the pipeline and requirements but does not provide a full public benchmark table. The exact operational cost of repeated LLM calls, self-correction, and adaptation remains open.

Related pages: [[Text-to-SQL System Architecture]], [[Verified Query Retrieval]], [[Model Adaptation for Text-to-SQL]], [[SQL Verification and Audit]]
