# Text2SQL LLM Wiki Schema

This vault follows the LLM Wiki pattern: raw sources are curated by the human, and the LLM incrementally compiles them into a persistent, interlinked Markdown wiki.
## Layers

### Raw sources

- Location: `raw/`
- Purpose: curated source documents such as papers, articles, notes, images, datasets, and exports.
- Rule: treat raw sources as the source of truth. Read them during ingest, but do not rewrite their contents.
- After a source has been fully ingested, move the original file from `raw/` to `raw/processed/`.
- Do not process files already inside `raw/processed/` unless explicitly asked.

### Wiki

- Location: `wiki/`
- Purpose: LLM-maintained Markdown pages that synthesize the raw sources.
- The LLM owns this layer: create pages, update pages, maintain cross-references, and keep claims consistent with the source record.
- Use Obsidian wikilinks for internal references: `[[Page Title]]`.
- Prefer dense synthesis over source mirrors. Create a new page only when it compresses or connects knowledge that would otherwise be scattered.

### Schema

- Location: `AGENTS.md`
- Purpose: operating instructions for future LLM sessions.
- Update this file only when the wiki conventions or workflows need to change.

## Required Files

- `wiki/index.md`: content-oriented catalog of the wiki. Read it first before answering questions or ingesting new material.
- `wiki/log.md`: append-only chronological record of ingests, queries, lint passes, and schema changes.

## Page Conventions

- Write all wiki content in English.
- Use clear page titles in Title Case.
- Every substantive page should include:
  - A short opening summary.
  - Source-backed claims with links to source summary pages or source filenames.
  - Cross-links to related pages.
  - Open questions or uncertainty when evidence is incomplete.
- Do not fabricate citations. If a claim comes from a raw source, name the source.
- When new evidence contradicts an existing page, update the affected page instead of creating a disconnected correction.

## Ingest Workflow

1. Identify unprocessed source files directly under `raw/`.
2. Read `wiki/index.md` to understand the current wiki.
3. Read the source carefully.
4. Extract the source's key claims, definitions, data points, methods, limitations, and implications for Text2SQL and LLM-based data systems.
5. Create or update the relevant wiki pages.
6. Update `wiki/index.md` with new or changed pages and one-line descriptions.
7. Append an entry to `wiki/log.md` using this heading format:

   `## [YYYY-MM-DD] ingest | Source Title`

8. Move the fully processed source into `raw/processed/` without changing its contents.

## PDF Source Workflow

PDFs are usually research papers. Process them with extra care:

1. Extract machine-readable text with available PDF tools or skills first.
2. Preserve bibliographic facts: title, authors, venue, year, DOI/arXiv URL when available.
3. Extract tables as structured text whenever possible.
4. For tables, charts, diagrams, or figures that cannot be parsed reliably, render the relevant PDF page, take a screen cut of the visual region, inspect the image, and extract only the necessary information into the wiki.
5. Mark any figure-derived or visually inferred information as such.
6. If a table or chart is central to the paper's result, include the exact values when readable; otherwise summarize the trend and note the extraction limitation.

## Query Workflow

1. Read `wiki/index.md` first.
2. Open the relevant wiki pages.
3. Answer from the compiled wiki whenever possible.
4. If the wiki is incomplete, say what is missing and identify the raw sources or external sources needed.
5. When a query produces durable synthesis, create or update a wiki page and append a `query` entry to `wiki/log.md`.

## Lint Workflow

Periodically inspect the wiki for:

- Contradictions between pages.
- Stale claims superseded by newer sources.
- Important concepts mentioned but lacking a page.
- Missing cross-references.
- Orphan pages with no inbound links.
- Source summaries that are too close to source mirrors and should be compressed.
- Data gaps that should drive future source collection.

Append lint results to `wiki/log.md` with this heading format:

`## [YYYY-MM-DD] lint | Scope`
