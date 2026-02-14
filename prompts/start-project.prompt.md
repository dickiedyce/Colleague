---
name: 'Start Project'
description: 'Interactive setup for a new project in the Code Journal vault'
---

# Start Project

Set up a new project in the Code Journal vault with full scaffolding.

## Procedure

1. **Gather information.** Ask the user for:
   - Project name (required)
   - One-line description (required)
   - Repository URL (optional)
   - Tech stack as comma-separated list (optional)

2. **Create the project** via `mcp_codejournal_project_create` with the
   collected information.

3. **Seed the backlog.** Ask the user if they have initial tasks to add.
   For each item, call `mcp_codejournal_backlog_add` with an appropriate
   priority.

4. **Create the first session note** via `mcp_codejournal_create_note`:
   - **Name:** `Projects/<Project>/YYYY-MM-DD Project Setup`
   - **Content:** Document the project setup decisions, initial backlog,
     and goals.
   - **Frontmatter:** `project`, `date`, `tags: [session, setup]`,
     `status: complete`

5. **Log to the daily note** via `mcp_codejournal_daily_append`:
   ```
   ## <Project> -- Project Setup
   - Created project: <Project>
   - Initial backlog: <count> items
   - Session note: [[Projects/<Project>/YYYY-MM-DD Project Setup]]
   ```

6. **Confirm completion** to the user with a summary of what was created.
