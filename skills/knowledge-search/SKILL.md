---
name: knowledge-search
description: Search the user's knowledge workspace, retrieve relevant notes, and answer questions with file-based evidence.
---

# Knowledge Search

Use this Skill whenever the user asks a question that may be answered by files
inside the Personal Knowledge workspace.

## Procedure
1. Search the workspace using the available local `search` capability.
2. Search by meaningful keywords, exact phrases, technical terms, filenames,
   and likely synonyms where useful.
3. Read the most relevant matching files with the available file/code tools.
4. Compare multiple sources when the answer spans several notes.
5. Prefer the user's own documented information over assumptions or generic knowledge.
6. If the notes do not contain the answer, say so. You may add a clearly labeled
   general explanation, but never present it as something found in the notes.

## Response format
- Give the direct answer first.
- Include a **Sources** section listing the exact workspace-relative file paths.
- Separate **Found in your notes** from **Additional explanation** when both are present.
- Mention contradictions, outdated-looking details, and uncertainty.

## Boundaries
- Search only inside the selected knowledge workspace.
- Never modify files during a search task unless the user separately requests it.
- Never invent search results, file paths, quotations, or technical details.
