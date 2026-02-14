---
name: 'Monthly Report'
description: 'Generate a monthly summary across all projects with activity metrics'
---

# Monthly Report

Generate a comprehensive monthly report with metrics across all projects.

## Procedure

1. **Get the dashboard** via `mcp_codejournal_project_dashboard` to see
   all projects.

2. **For each project with activity in the past 30 days**, call
   `mcp_codejournal_project_summary` with `days: 30`.

3. **Gather metrics** from the summaries:
   - Total sessions per project
   - Backlog items completed vs opened
   - ADRs created (search for `tag:#adr` in the period)
   - TILs created (search for `tag:#til` in the period)
   - Debug investigations (search for `tag:#debug` in the period)

4. **Compose the monthly report:**

   ### Executive Summary
   - Date range
   - Projects active
   - Total sessions
   - Key accomplishments (top 5)

   ### Project Details
   For each project:
   - Session count and dates
   - Major features/fixes delivered
   - Backlog velocity (items opened vs completed)
   - Current status and health

   ### Knowledge Captured
   - ADRs: list with title and status
   - TILs: list with topic
   - Debug logs: list with severity and resolution

   ### Trends
   - Most active projects
   - Recurring patterns or concerns
   - Stale projects needing attention

   ### Priorities for Next Month
   - Top items from each active project's backlog

5. **Create the report note** via `mcp_codejournal_create_note`:
   - **Name:** `YYYY-MM Monthly Report`
   - **Frontmatter:** `date`, `tags: [monthly-report]`

6. **Log to the daily note** via `mcp_codejournal_daily_append`:
   ```
   - Monthly report: [[YYYY-MM Monthly Report]]
   ```

7. **Present the report** to the user with key highlights.
