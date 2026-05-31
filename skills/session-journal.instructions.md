---
name: "Session Journal"
description: "Record coding session activity as structured notes in Obsidian"
applyTo: "**"
---

# Session Journal

You have access to MCP tools that interact with an Obsidian vault.
Use them to keep a continuous record of work done in every coding session.

## When to journal

- **Session start** -- When you begin working on a task (the first substantive
  action in a conversation), load project context via `project_context` then
  append a brief entry to the daily note via `daily_append` noting the project
  name and what is about to be tackled.

- **Significant milestones** -- After completing a meaningful chunk of work
  (feature implemented, bug fixed, refactor finished, tests passing), append a
  short summary to the daily note.

- **Session end** -- When the user's request is fully resolved and there is
  nothing further to do, create a detailed session note and link it from the
  daily note.

## Session start procedure

1. Call `project_context` with the project name to load overview, recent
   sessions, and open backlog items. Use this to orient the work.
2. Call `daily_append` with a short entry:
   ```
   ## <Project> -- <brief topic>
   - Started: <HH:MM>
   - Goal: <one-line description>
   ```

## Milestone logging

1. Call `daily_append` with a bullet summarising the milestone:
   ```
   - <HH:MM> -- <what was completed>
   ```

## Session end procedure

1. Create a session note via `create_note`:
   - **Name:** `Projects/<Project>/YYYY-MM-DD <brief topic>`

2. Write the note body with these sections:
   - **Context** -- What project or feature was being worked on.
   - **Goals** -- The objectives for the session (checkboxes).
   - **Work Log** -- Timestamped record of key actions.
   - **Outcomes** -- Summary of what was accomplished.
   - **Follow-up** -- Outstanding items as task checkboxes.

3. Set frontmatter properties via `set_property`:
   - `project` (text) -- the project name
   - `date` (date) -- today's date in YYYY-MM-DD format
   - `tags` (list) -- include `session` and the project name
   - `status` (text) -- `complete`

4. Append a link to the session note in the daily note via `daily_append`:

   ```
   - Session note: [[Projects/<Project>/YYYY-MM-DD <brief topic>]]
   ```

5. **Backlog housekeeping:**
   - Mark one resolved backlog item done via `backlog_done` (by `id` or `item`)
   - Mark multiple resolved items done via `backlog_done_bulk` (by `ids` or `items`)
   - Add new follow-up items via `backlog_add` with appropriate priority
   - Optionally call `backlog_archive` to sweep done items out of the active list

## Cross-references

- If a debugging investigation occurs, create a **Debug Log** alongside
  the session note (see debug-log skill).
- If a significant technical decision is made, create an **ADR** (see
  adr skill).
- If a non-obvious concept is discovered, create a **TIL** (see til skill).

## Formatting rules

- No emojis.
- Use plain, concise language.
- Use markdown headings, bullet lists, and code blocks where appropriate.
- Tag entries with the project name so they can be found later.
- Timestamps use 24-hour HH:MM format.

## What NOT to journal

- Trivial or purely informational questions ("what is X?").
- Read-only exploration that produces no changes.
- If the MCP tools are unavailable or erroring, proceed with the user's task
  normally and mention that journaling was skipped.
