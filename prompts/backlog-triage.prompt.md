---
name: 'Backlog Triage'
description: 'Analyse and prioritise a project backlog with AI assistance'
---

# Backlog Triage

Analyse a project's backlog and suggest a priority ordering.

## Procedure

1. **Identify the project.** Use the current workspace context or ask the
   user which project to triage.

2. **Load project context** via `mcp_codejournal_project_context` to
   understand the project state, recent work, and existing priorities.

3. **Read the backlog** (included in context) and analyse each unchecked
   item for:
   - **Urgency** -- Is this blocking other work? Is there a deadline?
   - **Impact** -- How much does this improve the project?
   - **Effort** -- Quick fix, medium task, or large undertaking?
   - **Dependencies** -- Does this require other items to be done first?

4. **Present the analysis** as a table:
   ```
   | # | Item | Priority | Effort | Rationale |
   |---|------|----------|--------|-----------|
   | 1 | ...  | high     | quick  | Blocks X  |
   | 2 | ...  | medium   | medium | Improves Y|
   ```

5. **Ask for confirmation.** The user may adjust the ordering or accept it.

6. **Apply the ordering** by calling `mcp_codejournal_backlog_prioritise`
   for each item that needs to move, working from highest to lowest
   priority.

7. **Archive completed items** if there are checked tasks cluttering the
   backlog. Call `mcp_codejournal_backlog_archive` to move them under the
   `## Archived` heading.

8. **Log to the daily note** via `mcp_codejournal_daily_append`:
   ```
   - Backlog triage: <Project> -- reordered <count> items
   ```

## Guidelines

- Items tagged `@high` should generally be near the top unless context
  suggests otherwise.
- Group related items together when their ordering doesn't matter.
- Flag items that seem stale or unclear for the user to clarify.
- Archive completed items periodically to keep the active backlog readable.
