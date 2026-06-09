---
type: concept
title: LLM-wiki
status: active
created: 2026-06-04
updated: 2026-06-04
source: "[[sources/articles/llm-wiki-practice]]"
tags: [llm-wiki, knowledge-base, progressive-loading]
links:
  - "[[craft/practices/wiki-structure-extraction]]"
---

# LLM-wiki

LLM-wiki is a Markdown-first knowledge system where sources are processed into durable, linked entities at write time. It is meant to be read by both humans and agents.

## What It Is

- A persistent, compounding knowledge artifact.
- A set of Markdown entities connected with `[[wikilink]]`.
- A progressive-loading interface for agents: read an index first, then deeper files only when needed.
- A way to preserve learning, source judgment, contradictions, and follow-up questions.

## What It Is Not

- Not a vector database.
- Not a classic RAG pipeline.
- Not a hidden machine-only index.
- Not a guarantee that the user has learned the material.

## Why It Works

Traditional RAG does much of its work at query time: chunk, retrieve, rerank, synthesize. LLM-wiki does more work at write time: summarize, extract entities, add links, flag contradictions, and record open questions. The result is useful even when no model is running.

## Local Implementation

This repo starts with:

- `wikis/sources/` for source notes
- `wikis/tech/` for technical concepts
- `wikis/craft/` for personal practices
- `wikis/CLAUDE.md` for schema and workflows
- `AGENTS.md` for Codex-facing project rules

## Related

- [[sources/articles/llm-wiki-practice]]
- [[craft/practices/wiki-structure-extraction]]

