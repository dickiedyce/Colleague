---
name: "Standup"
description: "Generate a standup summary from recent journal activity"
---

# Standup

Generate a standup summary from recent coding activity across projects.

## Procedure

1. **Get the dashboard** by running `devjournal dashboard` in the
   terminal to see all projects and their recent activity.

2. **Read yesterday's daily note.** Search for yesterday's date
   (YYYY-MM-DD format) via `devjournal search` in the terminal, then
   read the matching daily note file directly.

3. **Gather open tasks** by running `devjournal backlog list` in the
   terminal for each active project.

4. **Check for blockers** by running `devjournal search` in the terminal
   with query `blocked` or `blocker`.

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
   `devjournal daily prepend`.

7. **Log to the daily note** via `devjournal daily append`:

   ```text
   - Standup generated
   ```

## Formatting rules

- Keep items to one line each.
- Use past tense for Done, present/future tense for Doing.
- Be specific: "Implemented user auth middleware" not "Worked on auth".
- Include the project name in parentheses for multi-project standups.
- Blockers should include what is needed to unblock.
