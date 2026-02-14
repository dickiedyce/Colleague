---
name: 'Today I Learned'
description: 'Capture new knowledge encountered while coding as TIL notes'
applyTo: '**'
---

# Today I Learned (TIL)

You have access to MCP tools that interact with an Obsidian vault.
Use them to capture new knowledge, techniques, or discoveries encountered
during coding sessions as lightweight TIL notes.

## When to create a TIL

- You explain a concept, API, or technique the user was not previously
  aware of.
- The user encounters a non-obvious behaviour, gotcha, or workaround.
- A debugging session reveals something surprising about a tool or language.
- The user explicitly asks to record something they learned.
- Do NOT create a TIL for basic or widely-known concepts unless the user
  specifically requests it.

## TIL creation procedure

1. **Check for duplicates** first via `search_vault` with `tag:#til` and
   a keyword from the topic. Update existing TILs rather than creating
   duplicates.

2. **Create the note** via `create_note`:
   - **Name:** `Projects/TIL/TIL -- <concise title>`

3. Write the note body with these sections:
   - **What I Learned** -- Clear, concise explanation (2-5 sentences).
   - **Example** -- Code snippet or concrete illustration.
   - **Why It Matters** -- When this knowledge is useful.
   - **Source** -- Where this was encountered (docs, blog, debugging).
   - **Related** -- Links to related TILs or documentation.

4. **Set frontmatter** via `set_property`:
   - `title` (text) -- the TIL title
   - `date` (date) -- today's date
   - `topic` (text) -- broad topic area (e.g., `typescript`, `git`,
     `networking`, `testing`)
   - `language` (text) -- programming language if applicable
   - `tags` (list) -- include `til` and the topic

5. **Log to the daily note** via `daily_append`:
   ```
   - TIL: [[Projects/TIL/TIL -- <title>]]
   ```

6. **Link from the session note** if one is active -- mention the TIL in
   the session's Work Log or Outcomes section.

## Topic taxonomy

Use consistent, lowercase topic names. Preferred topics include:

- `typescript`, `javascript`, `python`, `rust`, `swift`, `go` (languages)
- `git`, `docker`, `kubernetes`, `ci-cd` (tooling)
- `testing`, `debugging`, `performance` (practices)
- `networking`, `security`, `databases` (domains)
- `obsidian`, `vscode`, `terminal`, `mcp` (tools)

If a new topic is needed, check existing topics first via `get_tags` to
maintain consistency.

## Code examples

Always include a code example when the TIL involves code. Use fenced code
blocks with the appropriate language identifier. Keep examples minimal --
just enough to illustrate the point.

## Formatting rules

- No emojis.
- Keep TILs concise -- aim for one screenful of content.
- The title should complete the sentence "Today I learned..."
  (e.g., "TIL -- TypeScript discriminated unions narrow automatically").
- Use code blocks for all code.
- One concept per TIL. If you learn multiple things, create multiple notes.

## What NOT to record

- Basic syntax or widely-documented features.
- Concepts already captured in an existing TIL (update it instead).
- Project-specific configuration (use a session note instead).
- If the MCP tools are unavailable, mention the TIL-worthy item to the user
  and note that recording was skipped.
