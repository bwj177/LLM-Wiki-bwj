# LLM Wiki Schema

This file is the default agent entry point for the wiki. It defines the durable structure and workflows. The goal is progressive loading: start here, then read only the relevant domain files and entities.

## Principles

- 默认使用中文维护 wiki 内容、日志、总结、source note、concept、practice 和最终回复；专有名词、命令、路径、API 名称和高频技术术语可保留英文。
- Markdown is the product. Every useful intermediate layer should be readable by a person.
- Work is done at write time: summarize, cross-link, flag contradictions, and preserve open questions during ingest.
- `sources/` stores raw material. Distilled knowledge belongs in domain entities such as `tech/`, `craft/`, `qa/`, and `reflections/`.
- `ideas/` is user-owned. AI can organize explicit user input there, but should not invent ideas for the user.
- Prefer a small stable schema over a large taxonomy that is hard to maintain.

## Entity Frontmatter

Use this default frontmatter unless a domain file overrides it:

```yaml
---
type: concept
title:
status: draft
created:
updated:
source:
tags: []
links: []
---
```

Common `status` values:

- `draft`: early note, useful but unstable
- `active`: currently useful and linked
- `validated`: repeatedly useful or reviewed
- `archived`: kept for history, not a current view

## Workflows

See also [[commands]] for command-shaped invocation patterns.

### Ingest

1. Save the raw source in `sources/` or link to it if already stored elsewhere.
2. Write a source note with summary, rating, claims, disagreements, and open questions.
3. Extract durable entities into the relevant domain.
4. Add `[[wikilink]]` references both ways when useful.
5. Update `index.md` and the monthly log.

Quality gate:

- Every source note has `source_url` or a local source path.
- At least one durable entity is created, or the report explains why extraction was skipped.
- Source-backed facts and agent inference are clearly separated.
- Changed entities have frontmatter and at least one useful link unless they are indexes.
- Secrets, tokens, cookies, and credentials are not written to git-tracked wiki files.

### Query

1. Read `index.md`.
2. Identify the relevant domain and read its nearest `CLAUDE.md` if present.
3. Read the smallest set of entities needed.
4. Answer with clear separation between source-backed facts and inference.
5. Offer to save the answer when it becomes durable knowledge.

### Lint

Check:

- missing required frontmatter
- duplicate concepts
- broken or one-sided links
- orphan pages
- stale `todo.md` items
- stale high-confidence practices
- unresolved contradictions
- source notes that never produced a durable entity
- possible credential leakage
- index entries pointing to missing files

## Domain Index

- `sources/`: raw materials and source notes
- `commands.md`: command-shaped wiki operation guide
- `tech/`: technical concepts, repos, tools, and model/agent ideas
- `craft/practices/`: personal engineering practices and recurring patterns
- `writing/`: writing ideas, drafts, and published artifacts
- `ideas/`: user-owned writing/product ideas
- `qa/`: durable answers from conversations
- `learning/`: learning paths, books, algorithms, and study notes
- `reflections/`: principles and personal operating rules
- `logs/`: chronological operation record
