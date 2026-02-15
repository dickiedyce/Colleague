---
name: 'Weekly Review'
description: 'Generate a cross-project weekly review from session notes and backlogs'
---

# Weekly Review

Generate a comprehensive weekly review across all active projects.

## Procedure

1. **Get the dashboard** via `mcp_codejournal_project_dashboard` to see all
   projects with their current status and activity levels.

2. **For each active project with recent activity**, call
   `mcp_codejournal_project_summary` with `days: 7` to get session details.

3. **Compose the weekly review** with these sections:

   ### Overview
   - Date range (Monday to today)
   - Total sessions across all projects
   - Projects worked on

   ### Per-Project Summary
   For each active project:
   - Key accomplishments (from session outcomes)
   - Items completed (from backlog @done items)
   - Open items remaining
   - Any blockers or concerns

   ### Highlights
   - Most significant achievements of the week
   - Decisions made (ADRs created)
   - Things learned (TILs created)

   ### Next Week
   - Top priorities per project (from open backlogs)
   - Items that need attention

4. **Create a review note** via `mcp_codejournal_create_note`:
   - **Name:** `YYYY-MM-DD Weekly Review`
   - **Frontmatter:** `date`, `tags: [weekly-review]`

5. **Log to the daily note** via `mcp_codejournal_daily_append`:
   ```
   - Weekly review: [[YYYY-MM-DD Weekly Review]]
   ```

6. **Present the review** to the user in a readable format.

7. **Offer to archive** completed backlog items for projects with many done
   tasks. Call `mcp_codejournal_backlog_archive` for each project the user
   confirms.
