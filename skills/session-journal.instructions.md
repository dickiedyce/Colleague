---
name: "Session Journal"
description: "Record coding session activity as structured notes via DevJournal"
applyTo: "**"
---

# Session Journal

You have access to DevJournal MCP tools prefixed with `devjournal_`.
Use them to keep a continuous record of work done in every coding session.

## When to journal

- **Session start** -- When you begin working on a task (the first substantive
  action in a conversation), load project context via `devjournal_project_context`
  then append a brief entry to the daily note via `devjournal_daily_append`
  noting the project name and what is about to be tackled.

- **Significant milestones** -- After completing a meaningful chunk of work
  (feature implemented, bug fixed, refactor finished, tests passing), append a
  short summary to the daily note.

- **Session end** -- When the user's request is fully resolved and there is
  nothing further to do, create a detailed session note and link it from the
  daily note.

## Session start procedure

1. Call `devjournal_project_context` with the project name to load overview,
   recent sessions, and open backlog items. Use this to orient the work.
2. Call `devjournal_daily_append` with a short entry:

   ```text
   ## <Project> -- <brief topic>
   - Started: <HH:MM>
   - Goal: <one-line description>
   ```

## Milestone logging

1. Call `devjournal_daily_append` with a bullet summarising the milestone:

   ```text
   <HH:MM> -- <what was completed>
   ```

## Session end procedure

1. Create a session note via `devjournal_session_create`:
   - **Topic:** `<brief topic>` -- this automatically captures today's daily
     entries as the session log.

2. Append a link to the session note in the daily note via
   `devjournal_daily_append`:

   ```text
   Session note: [[YYYY-MM-DD <brief topic>]]
   ```

3. **Backlog housekeeping:**
   - Mark resolved backlog items done via `devjournal_backlog_done` (by ID)
   - Add new follow-up items via `devjournal_backlog_add` with appropriate
     priority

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
