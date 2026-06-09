# Sources Domain

`sources/` stores source notes and raw material references. After ingest, source notes should be treated as read-only except for metadata corrections and link repair.

## Source Note Schema

```yaml
---
type: source
title:
status: unread
created:
updated:
source_url:
rating:
tags: []
derived_entities: []
---
```

## Required Sections

- Summary
- Why It Matters
- Key Claims
- Disagreements Or Caveats
- Agent Inference
- Derived Entities
- Follow-ups

