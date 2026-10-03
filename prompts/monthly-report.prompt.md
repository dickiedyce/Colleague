---
name: "Monthly Report"
description: "Generate a monthly summary across all projects with activity metrics"
---

# Monthly Report

Generate a comprehensive monthly report with metrics across all projects.

## Procedure

1. **Get the dashboard** by running `devjournal dashboard` in the
   terminal to see all projects.

2. **For each project with activity in the past 30 days**, run
   `devjournal project summary` in the terminal.

3. **Gather metrics** from the summaries:
   - Total sessions per project
   - Backlog items completed vs opened
   - ADRs created (search for `adr` in the period)
   - TILs created (search for `til` in the period)
   - Debug investigations (search for `debug` in the period)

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

5. **Create the report note** by running in the terminal:

   ```bash
   devjournal note create "YYYY-MM Monthly Report" monthly-report --body "<report content>"
   ```

6. **Log to the daily note** via `devjournal daily append`:

   ```text
   - Monthly report: [[YYYY-MM Monthly Report]]
   ```

7. **Present the report** to the user with key highlights.
