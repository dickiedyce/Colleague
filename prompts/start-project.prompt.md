---
name: "Start Project"
description: "Interactive setup for a new project in the DevJournal journal"
---

# Start Project

Set up a new project in the DevJournal journal with full scaffolding.

## Procedure

1. **Gather information.** Ask the user for:
   - Project name (required)
   - One-line description (required)
   - Repository URL (optional)
   - Tech stack as comma-separated list (optional)

2. **Create the project** by running in the terminal:

   ```bash
   devjournal init --project <name> --description "<desc>" --repo <owner/repo> --tech "<comma,list>"
   ```

   Omit `--repo` and `--tech` if not provided.

3. **Seed the backlog.** Ask the user if they have initial tasks to add.
   For each item, call `devjournal_backlog_add` with an appropriate
   priority.

4. **Create the first session note** via `devjournal_session_create`:
   - **Topic:** `Project Setup`
   - This automatically captures today's daily entries as the session log.

5. **Log to the daily note** via `devjournal_daily_append`:

   ```
   ## <Project> -- Project Setup
   - Created project: <Project>
   - Initial backlog: <count> items
   - Session note: [[YYYY-MM-DD Project Setup]]
   ```

6. **Confirm completion** to the user with a summary of what was created.
