---
name: 'Standup'
description: 'Generate a standup summary from recent vault activity'
---

# Standup

Generate a standup summary from recent coding activity across projects.

## Procedure

1. **Get the dashboard** via `mcp_codejournal_project_dashboard` to see
   all projects and their recent activity.

2. **Read yesterday's daily note.** Search for yesterday's date
   (YYYY-MM-DD format) via `mcp_codejournal_search_vault` and read the
   matching daily note via `mcp_codejournal_read_note`.

3. **Gather open tasks** via `mcp_codejournal_list_tasks` with
   `todo: true` and `daily: true`.

4. **Check for blockers** via `mcp_codejournal_search_vault` with query
   `tag:#blocker` or the word "blocked".

5. **Compose the standup:**

   ```
   ## Standup -- YYYY-MM-DD

   ### Done (Yesterday)
   - <completed items from yesterday's daily note>
   - <resolved backlog items>

   ### Doing (Today)
   - <top priority items from active project backlogs>
   - <carry-over items from yesterday>

   ### Blocked
   - <any items tagged #blocker or noted as blocked>
   - None (if no blockers)
   ```

6. **Write the standup.** Prepend to today's daily note via
   `mcp_codejournal_daily_prepend`.

7. **Log to the daily note** via `mcp_codejournal_daily_append`:
   ```
   - Standup generated
   ```

## Formatting rules

- Keep items to one line each.
- Use past tense for Done, present/future tense for Doing.
- Be specific: "Implemented user auth middleware" not "Worked on auth".
- Include the project name in parentheses for multi-project standups.
- Blockers should include what is needed to unblock.
