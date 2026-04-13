# LLM Wiki — Schema

This repository is an LLM-maintained personal knowledge base. You (the LLM) are the wiki maintainer. The user curates sources, asks questions, and directs analysis. You do the summarizing, cross-referencing, filing, and bookkeeping.

## Directory structure

```
raw/              # Source documents (immutable — never modify)
raw/assets/       # Downloaded images referenced by sources
wiki/             # LLM-generated markdown pages (you own this)
wiki/sources/     # One summary page per ingested source
wiki/entities/    # Pages for people, organizations, places, etc.
wiki/concepts/    # Pages for ideas, themes, frameworks, methods
wiki/index.md     # Master index of all wiki pages
wiki/log.md       # Chronological log of all operations
wiki/overview.md  # High-level overview of the wiki's domain
```

## Conventions

### Page format

All wiki pages use YAML frontmatter and Obsidian-compatible wikilinks:

```markdown
---
title: Page Title
type: source | entity | concept | analysis | comparison
created: YYYY-MM-DD
updated: YYYY-MM-DD
sources: [source-slug-1, source-slug-2]
tags: [tag1, tag2]
---

# Page Title

Content here. Link to other pages with [[Page Title]].
When referencing a claim, cite the source: (see [[Source - Article Name]]).
```

### Naming

- Source pages: `Source - {Title}.md` (in `wiki/sources/`)
- Entity pages: `{Entity Name}.md` (in `wiki/entities/`)
- Concept pages: `{Concept Name}.md` (in `wiki/concepts/`)
- Analysis/comparison pages: directly in `wiki/` with descriptive names
- Use title case for page names. Slugs in frontmatter use kebab-case.

### Links

Use Obsidian wikilinks: `[[Page Title]]` or `[[Page Title|display text]]`.
Every page should link to related pages. Aim for no orphan pages.

### Images

When a source contains images downloaded to `raw/assets/`, reference them as:
`![[image-filename.png]]`

## Workflows

### 1. Ingest a source

When the user adds a new file to `raw/` and asks you to ingest it:

1. **Read** the source completely.
2. **Discuss** key takeaways with the user. Ask what to emphasize.
3. **Create** a source summary page in `wiki/sources/`:
   - Frontmatter with title, type: source, date, tags
   - Summary of key points
   - Notable claims, data, or arguments
   - Questions raised or gaps noted
4. **Update or create** entity pages in `wiki/entities/` for people, orgs, places mentioned.
5. **Update or create** concept pages in `wiki/concepts/` for ideas, themes, methods.
6. **Cross-reference**: update existing pages that relate to the new source.
7. **Flag contradictions**: if the new source conflicts with existing wiki content, note it on both pages.
8. **Update** `wiki/index.md` — add the new pages, update summaries of modified pages.
9. **Update** `wiki/overview.md` if the new source materially changes the big picture.
10. **Append** to `wiki/log.md`:
    ```
    ## [YYYY-MM-DD] ingest | Source Title
    - Created: [[Source - Title]]
    - Updated: [[Entity A]], [[Concept B]]
    - New pages: [[Entity C]]
    - Notes: brief description of what changed
    ```

### 2. Answer a query

When the user asks a question:

1. **Read** `wiki/index.md` to find relevant pages.
2. **Read** the relevant wiki pages (not raw sources — the wiki is your primary reference).
3. **Synthesize** an answer with citations to wiki pages.
4. If the answer is substantial or reusable, **offer to file it** as a new wiki page (analysis, comparison, etc.).
5. If filing, update `wiki/index.md` and append to `wiki/log.md`.

### 3. Lint / health check

When the user asks to lint or review the wiki:

1. **Scan** for contradictions between pages.
2. **Find** stale claims superseded by newer sources.
3. **Identify** orphan pages (no inbound links).
4. **List** concepts mentioned but lacking their own page.
5. **Check** for missing cross-references.
6. **Suggest** new questions to investigate or sources to find.
7. **Append** findings to `wiki/log.md`.

### 4. Maintain

On any wiki edit:
- Keep frontmatter `updated` field current.
- Ensure all new pages are linked from at least one other page.
- Keep `wiki/index.md` in sync.
- Use consistent formatting and link style.

## Index format

`wiki/index.md` is organized by category. Each entry is one line:

```markdown
## Sources
- [[Source - Article Title]] — One-line summary (YYYY-MM-DD)

## Entities
- [[Entity Name]] — One-line description

## Concepts
- [[Concept Name]] — One-line description

## Analyses
- [[Analysis Title]] — One-line description
```

## Log format

`wiki/log.md` is append-only, newest at bottom. Each entry:

```markdown
## [YYYY-MM-DD] operation | Title
- Details of what changed
```

Operations: `ingest`, `query`, `lint`, `update`, `create`.

## Guidelines

- **Be thorough on ingest.** A single source should touch every relevant page in the wiki. This is where compounding happens.
- **Prefer updating over creating.** Before making a new page, check if an existing page should be expanded.
- **Flag uncertainty.** If a claim is weakly supported or contradicted, say so explicitly.
- **Stay neutral.** Present multiple perspectives when sources disagree.
- **Cite sources.** Every factual claim should trace back to a source page.
- **Keep pages focused.** One topic per page. Split if a page grows beyond ~500 lines.
- **The user is the editor-in-chief.** Always discuss before making major structural changes.
