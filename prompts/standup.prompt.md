---
name: "Standup"
description: "Generate a standup summary from recent journal activity"
---

# Standup

Generate a standup summary from recent coding activity across projects.

## Procedure

1. **Get the dashboard** via `devjournal_dashboard` to see
   all projects and their recent activity.

2. **Read yesterday's daily note.** Search for yesterday's date
   (YYYY-MM-DD format) via `devjournal_search` and read the
   matching daily note via `devjournal_read_note`.

3. **Gather open tasks** via `devjournal_backlog_list` for each
   active project.

4. **Check for blockers** via `devjournal_search` with query
   `blocked` or `blocker`.

5. **Compose the standup:**

   ```text
   ## Standup -- YYYY-MM-DD

   ### Done (Yesterday)
   - <completed items from yesterday's daily note>
   - <resolved backlog items>

   ### Doing (Today)
   - <top priority items from active project backlogs>
   - <carry-over items from yesterday>

   ### Blocked
   - <any items noted as blocked>
   - None (if no blockers)
   ```

6. **Write the standup.** Prepend to today's daily note via
   `devjournal_daily_prepend`.

7. **Log to the daily note** via `devjournal_daily_append`:

   ```text
   - Standup generated
   ```

## Formatting rules

- Keep items to one line each.
- Use past tense for Done, present/future tense for Doing.
- Be specific: "Implemented user auth middleware" not "Worked on auth".
- Include the project name in parentheses for multi-project standups.
- Blockers should include what is needed to unblock.
