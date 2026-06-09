# Wiki Commands

Use these command-shaped phrases to keep wiki operations consistent. They do not require a real CLI; they are stable instructions for Codex or another agent.

Default language: use Chinese for wiki entries and reports unless the user explicitly asks for another language. Keep proper nouns and technical terms in their original form when clearer.

## `/wiki ingest <source>`

Use when a URL, file, note, repo, paper, or conversation should become durable wiki knowledge.

Required flow:

1. Read `wikis/index.md` and `wikis/CLAUDE.md`.
2. Save or reference the raw source under `wikis/sources/`.
3. Create or update a source note with summary, rating, claims, caveats, and follow-ups.
4. Extract durable entities into the right domain.
5. Add `[[wikilink]]` references between source and entities.
6. Update `wikis/index.md` when a new important entry point appears.
7. Append the operation to the monthly log.
8. Report created files, updated files, warnings, and remaining follow-ups.

Quality gate:

- The source has `source_url` or a local source path.
- At least one durable entity is created or a clear reason is given for skipping extraction.
- Source-backed claims and agent inference are separated.
- New or changed entities include frontmatter.
- No secrets or credentials are written.

## `/wiki query <question>`

Use when answering from the user's accumulated wiki knowledge.

Required flow:

1. Read `wikis/index.md`.
2. Identify relevant domains and read their nearest `CLAUDE.md` files.
3. Read the smallest set of entities needed.
4. Answer with source-backed facts separated from inference.
5. Offer to save the answer if it becomes durable knowledge.

Quality gate:

- Do not answer only from model memory when relevant local wiki entries exist.
- Cite local file paths when the answer depends on wiki content.
- If the wiki has no useful entry, say that and answer from current context or web research as appropriate.

## `/wiki lint`

Use for periodic maintenance.

Check:

- missing frontmatter
- broken `[[wikilink]]`
- orphan pages with no incoming or outgoing links
- duplicate concepts
- source notes without derived entities
- stale high-confidence practices
- stale todos
- unresolved contradictions or caveats
- possible credential leakage
- index entries pointing to missing files

Default output:

- Findings by severity
- Safe auto-fixes applied
- Suggested manual decisions
- Files changed

## `/wiki save <summary>`

Use when a conversation produced reusable knowledge but did not start from a formal source.

Default routing:

- reusable answer -> `wikis/qa/`
- repeated engineering judgment -> `wikis/craft/practices/`
- user-owned idea -> `wikis/ideas/`
- personal principle -> `wikis/reflections/principles.md`

Do not write to `wikis/ideas/` unless the user explicitly provides the idea.

## `/wiki explore <topic>`

Use when the wiki should be expanded through research.

Required flow:

1. Query existing wiki first.
2. Search current external sources if freshness matters.
3. Ingest only sources that pass relevance and quality checks.
4. Create or update synthesis entities.
5. Record sources and open questions.
