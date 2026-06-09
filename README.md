# LLM Wiki BWJ

This repository is a personal LLM-wiki workspace: a Markdown-first knowledge base designed for both human reading and agent use.

## What LLM-wiki Means Here

LLM-wiki is not a RAG system. It does not depend on a vector database, chunk index, or deployed retrieval service. The core idea is to spend effort at write time:

- raw sources are saved in `wikis/sources/`
- useful ideas are distilled into stable Markdown entities
- entities link to each other with `[[wikilink]]`
- contradictions, open questions, and follow-up work are recorded early
- agents start from a small index and progressively read deeper files only when needed

The same Markdown files should be useful to you in Obsidian and useful to an agent during a task.

## Directory Map

```text
wikis/
├── CLAUDE.md              # agent-facing schema and workflows
├── index.md               # human/agent entry point
├── sources/               # raw material, read-only after ingest
├── tech/                  # distilled technical concepts and repo notes
├── craft/practices/       # personal engineering practices
├── writing/               # writing pipeline and article workspaces
├── ideas/                 # user-owned ideas, not auto-written by AI
├── qa/                    # durable Q&A conclusions
├── learning/              # learning paths and problem notes
├── reflections/           # principles and self-reflection
├── logs/                  # monthly operation log
└── todo.md                # loose task capture
```

## Core Workflows

- **Ingest**: save a source, summarize it, score its relevance, extract entities, add links, and log the operation.
- **Query**: read `wikis/index.md`, then the most relevant local entities before answering.
- **Lint**: check stale entries, broken links, duplicate concepts, missing frontmatter, and unresolved contradictions.

## Skill

The reusable Codex skill lives in `skills/llm-wiki/`.

- `skills/llm-wiki/SKILL.md` defines init, ingest, query, lint, save, and explore behavior.
- `skills/llm-wiki/scripts/init_llm_wiki.py` initializes a missing wiki skeleton without overwriting existing files.

## Start Small

The first useful unit is one source plus one distilled entity. Do not try to perfect the schema before using it. Let the structure evolve during regular lint passes.
