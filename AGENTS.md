# Project Agent Rules

This project is a personal LLM-wiki. Before answering or editing wiki content, read `wikis/index.md` and `wikis/CLAUDE.md`.

## Operating Rules

- Prefer Markdown files and `[[wikilink]]` over generated databases or hidden indexes.
- Treat `wikis/sources/` as read-only after ingest, except for metadata fixes.
- Do not write new user ideas into `wikis/ideas/` unless the user explicitly provides the idea.
- When ingesting external material, separate source summary from agent inference.
- When changing schemas or workflows, update the nearest `CLAUDE.md` and log the change in `wikis/logs/`.
- Keep entries concise enough to be useful as progressive context for future agents.

## Default Flow

1. Read `wikis/index.md`.
2. Read the relevant domain `CLAUDE.md` if one exists.
3. Read only the specific entities needed for the task.
4. Make the smallest useful wiki update.
5. Record material changes in the monthly log.

