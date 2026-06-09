---
type: source
title: LLM-wiki practice with Claude Code, Obsidian, and Agentara
status: read
created: 2026-06-04
updated: 2026-06-04
source_url: https://bytedance.sg.larkoffice.com/docx/EbcSdBVrJoBvzgxPGOplMGBVgzg
rating: 5
tags: [llm-wiki, knowledge-base, obsidian, agent]
derived_entities:
  - "[[tech/llm/concepts/llm-wiki]]"
  - "[[craft/practices/wiki-structure-extraction]]"
---

# LLM-wiki Practice

## Summary

The article describes a personal implementation of Andrej Karpathy's LLM-wiki idea using Claude Code, Obsidian, and Agentara. The key move is to turn consumed material into a persistent Markdown artifact at write time instead of relying on query-time RAG.

## Why It Matters

The wiki is both a human reading surface and an agent memory surface. One Markdown entity can be opened in Obsidian, searched with Git, and progressively loaded by an agent.

## Key Claims

- LLM-wiki shifts work from query time to write time.
- Markdown entities have independent value, unlike invisible vector chunks.
- `sources/`, distilled domain entities, and schema files form a practical three-layer structure.
- Ingest, Query, and Lint are the core operating verbs.
- `ideas/` should remain user-owned so AI does not pollute the user's idea pool.

## Disagreements Or Caveats

- The first week can be negative ROI because schema and workflow design take time.
- A wiki does not guarantee learning; it only reduces friction and improves feedback loops.
- Agents may skip the wiki unless local rules and habits make the query path explicit.

## Agent Inference

For this repository, the smallest useful version is not a full automation stack. It is a Git-tracked Markdown vault with a clear schema, one real source note, one distilled concept, and one practice note. Hooks, Obsidian setup, and scheduled lint can be added later.

## Derived Entities

- [[tech/llm/concepts/llm-wiki]]
- [[craft/practices/wiki-structure-extraction]]

## Follow-ups

- Add the first non-LLM-wiki article through the Ingest workflow.
- Decide whether this repo should also contain a reusable local Codex skill.
- Open `wikis/` as an Obsidian vault if visual backlinks are useful.

