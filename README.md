# LLM Wiki

A personal knowledge base maintained by LLMs. You curate sources and ask questions; the LLM does the summarizing, cross-referencing, and bookkeeping.

## Structure

```
raw/          — Source documents (you add these, LLM reads them)
raw/assets/   — Images from sources
wiki/         — LLM-generated markdown pages (browse in Obsidian)
CLAUDE.md     — Schema defining wiki conventions and workflows
```

## Getting started

1. Open this folder in Obsidian
2. Drop a source document (article, PDF, notes) into `raw/`
3. Tell the LLM: "Ingest `raw/filename.md`"
4. Browse the updated wiki in Obsidian's graph view

## Operations

- **Ingest** — Process a new source into the wiki
- **Query** — Ask questions; answers cite wiki pages
- **Lint** — Health-check for contradictions, orphans, gaps
