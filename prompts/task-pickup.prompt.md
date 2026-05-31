---
name: "Task Pickup"
description: "Select and begin working on the next backlog item with full context"
---

# Task Pickup

Pick the next task from the backlog, load context, and begin implementation.

## Procedure

1. **Load project context** via `mcp_codejournal_project_context` to
   understand current state, recent sessions, and open backlog items.

2. **Identify the top candidates.** Select the 3 highest-priority unchecked
   backlog items and present them:

   ```
   1. [high] Fix login validation -- Quick, blocks release
   2. [medium] Add error logging -- Medium effort, improves observability
   3. [low] Update README -- Quick, low impact
   ```

   For each item, note:
   - Priority tag (if present)
   - Estimated effort (quick / medium / large)
   - Why it matters (from context)

3. **User selects a task.** If the user doesn't specify, recommend the
   highest-priority item.

4. **Log the session start** via `mcp_codejournal_daily_append`:

   ```
   ## <Project> -- <task description>
   - Started: <HH:MM>
   - Goal: <one-line from backlog item>
   - Backlog item: <full item text>
   ```

5. **Begin implementation.** Work on the task as normal:
   - Write code, run tests, make commits
   - Log milestones to the daily note
   - Ask clarifying questions if needed

6. **On completion:**
   - Mark the backlog item done via `mcp_codejournal_backlog_done` (single
     item) or `mcp_codejournal_backlog_done_bulk` (multiple items)
   - Add follow-up items via `mcp_codejournal_backlog_add`
   - Call `mcp_codejournal_backlog_archive` to sweep done items out of the
     active list
   - Create a session note with full work log
   - Link from the daily note

## Guidelines

- Always load context before presenting options -- the backlog alone
  doesn't tell the full story.
- If a task depends on another incomplete item, flag the dependency.
- If the backlog is empty, suggest the user add items or ask what they'd
  like to work on.
