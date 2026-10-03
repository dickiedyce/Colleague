---
name: "Today I Learned"
description: "Capture new knowledge encountered while coding as TIL notes"
applyTo: "**"
---

# Today I Learned (TIL)

Use the DevJournal CLI to capture new knowledge, techniques, or discoveries encountered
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

1. **Check for duplicates** first by running `devjournal search til` in the terminal with
   a keyword from the topic. Update existing TILs rather than creating
   duplicates.

2. **Create the note** by running `devjournal note create` in the terminal:
   - **Title:** `TIL -- <concise title>`
   - **Tags:** `["til"]`

3. Write the note body with these sections:
   - **What I Learned** -- Clear, concise explanation (2-5 sentences).
   - **Example** -- Code snippet or concrete illustration.
   - **Why It Matters** -- When this knowledge is useful.
   - **Source** -- Where this was encountered (docs, blog, debugging).
   - **Related** -- Links to related TILs or documentation.

4. **Log to the daily note** by running `devjournal daily append` in the terminal:

   ```text
   - TIL: [[TIL -- <title>]]
   ```

5. **Link from the session note** if one is active -- mention the TIL in
   the session's Work Log or Outcomes section.

## Topic taxonomy

Use consistent, lowercase topic names. Preferred topics include:

- `typescript`, `javascript`, `python`, `rust`, `swift`, `go` (languages)
- `git`, `docker`, `kubernetes`, `ci-cd` (tooling)
- `testing`, `debugging`, `performance` (practices)
- `networking`, `security`, `databases` (domains)
- `devjournal`, `vscode`, `terminal`, `mcp` (tools)

If a new topic is needed, check existing topics first by running `devjournal search` in the terminal
to maintain consistency.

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
- If the DevJournal CLI is unavailable, mention the TIL-worthy item to the user
  and note that recording was skipped.
