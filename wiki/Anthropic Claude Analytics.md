# Anthropic Claude Analytics

Anthropic's self-service analytics system uses Claude with governed data foundations, semantic-layer-first skills, offline evaluations, and correction harvesting. The central claim is that analytics accuracy is primarily a context and verification problem rather than a code-generation problem.

Source: [[Source Notes#How Anthropic Enables Self-Service Data Analytics with Claude]].

## Accuracy Model

Anthropic reports that about 95% of business analytics queries are automated with about 95% aggregate accuracy. The source identifies three dominant failure modes:

- Entity ambiguity: a business concept maps to multiple plausible tables, metrics, or filters.
- Staleness: business logic and data models change faster than static prompts.
- Retrieval failure: the correct information exists, but the agent does not find or use it reliably.

The remediation pattern is to collapse ambiguity into governed datasets, keep documentation colocated with data code, and force the agent through reliable reference surfaces.

## Data Foundations

Anthropic emphasizes canonical datasets, enforcement, colocation, and metadata quality. Canonical datasets reduce the number of plausible answers for concepts such as revenue. Enforcement happens through tooling, CI, and organizational mandate. Colocation keeps modeling code, semantic-layer definitions, reference docs, and dashboard definitions in one repo so changes can update all affected artifacts together.

Metadata is treated like product documentation: column and table descriptions, metric definitions, grain, valid values, lineage, ownership, freshness, and model tiering are maintained because agents need these signals to choose the right entity.

## Skills

Skills are the main agent-control mechanism. Anthropic uses pairwise skills:

- A knowledge skill routes the agent to the semantic layer first and then to curated domain references if semantic-layer coverage is absent.
- A runbook skill encodes the work process of a senior analyst: clarify the question, find sources, run the query, perform adversarial review, and apply reusable analysis patterns.

Without skills, Claude's eval accuracy did not exceed 21%. With skills, aggregate accuracy rose above 95%, with some domains around 99%. Raw grep access to thousands of dashboard, notebook, and transformation SQL files moved accuracy by less than one point; about 80% of wrong answers had the answer somewhere in that corpus, but the agent still failed to map the new question to the right precedent.

## Maintenance and Evaluation

Skill drift is a major operational finding. Anthropic reports offline accuracy drifting from about 95% at launch to about 65% over a month before skill maintenance became a first-class engineering practice. Skill files were colocated with transformation models, and code review hooks flag reporting-model changes that do not touch relevant skill files. Roughly 90% of data-model PRs include a skill change.

Offline evals include dashboard-based evals and long-tail evals. Results are stored as telemetry with skill version, git SHA, model ID, assertion pass/fail, token count, and wall-clock time. Domain launches are gated by eval thresholds, initially around 90%.

## Online Validation

Adversarial review increased eval accuracy by 6%, but cost 32% more tokens and 72% higher latency. Every response carries a provenance footer that includes source tier, freshness, and model owner. Passive monitoring tracks the share of queries resolved through the semantic layer and correction language such as "wrong table" or "missing fraud filter". Active correction harvesting scans stakeholder channels and turns corrections into reference-doc PRs and future eval cases.

## Open Questions

The system still has a silent-failure problem: a plausible wrong answer may be used without objection. Anthropic mitigates this with provenance, human sign-off for leadership-bound work, and daily KPI sanity checks, but the source says there is no robust complete solution.

Related pages: [[Enterprise Analytics Agents]], [[Semantic Layer and Skills]], [[Verified Query Retrieval]], [[Failure Modes and Guardrails]], [[Analytics Agent Evaluation]]
