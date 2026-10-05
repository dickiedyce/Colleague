---
name: "Session Journal"
description: "Record coding session activity as structured notes via DevJournal"
applyTo: "**"
---

# Session Journal

Use the DevJournal CLI to keep a continuous record of work done in every coding session.

## When to journal

- **Session start** -- When you begin working on a task (the first substantive
  action in a conversation), load project context via `devjournal project overview`
  then append a brief entry to the daily note via `devjournal daily append`
  noting the project name and what is about to be tackled.

- **Significant milestones** -- After completing a meaningful chunk of work
  (feature implemented, bug fixed, refactor finished, tests passing), append a
  short summary to the daily note.

- **Session end** -- When the user's request is fully resolved and there is
  nothing further to do, create a detailed session note and link it from the
  daily note.

## Session start procedure

1. Run `devjournal project overview` in the terminal to load the overview,
   then `devjournal session list` and `devjournal backlog list` for recent sessions and open backlog items. Use this to orient the work.
2. Run `devjournal daily append` in the terminal with a short entry:

   ```text
   ## <Project> -- <brief topic>
   - Started: <HH:MM>
   - Goal: <one-line description>
   ```

## Milestone logging

1. Run `devjournal daily append` in the terminal with a bullet summarising the milestone:

   ```text
   <what was completed>
   ```

## Session end procedure

1. Create a session note by running `devjournal session create` in the terminal:
   - **Topic:** `<brief topic>` -- this automatically captures today's daily
     entries as the session log.

2. Append a link to the session note in the daily note by running
   `devjournal daily append` in the terminal:

   ```text
   Session note: [[YYYY-MM-DD <brief topic>]]
   ```

3. **Backlog housekeeping:**
   - Mark resolved backlog items done by running `devjournal backlog done` in the terminal (by ID)
   - Add new follow-up items by running `devjournal backlog add` in the terminal with appropriate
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
- Timestamps are added automatically by `devjournal daily append` -- do not prepend them manually.

## What NOT to journal

- Trivial or purely informational questions ("what is X?").
- Read-only exploration that produces no changes.
- If the DevJournal CLI is unavailable or erroring, proceed with the user's task
  normally and mention that journaling was skipped.
