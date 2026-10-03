---
name: "Weekly Review"
description: "Generate a cross-project weekly review from session notes and backlogs"
---

# Weekly Review

Generate a comprehensive weekly review across all active projects.

## Procedure

1. **Get the dashboard** by running `devjournal dashboard` in the
   terminal to see all projects with their current status and
   activity levels.

2. **For each active project with recent activity**, run
   `devjournal project summary` in the terminal to get session details.

3. **Compose the weekly review** with these sections:

   ### Overview

   - Date range (Monday to today)
   - Total sessions across all projects
   - Projects worked on

   ### Per-Project Summary

   For each active project:
   - Key accomplishments (from session outcomes)
   - Items completed (from backlog done items)
   - Open items remaining
   - Any blockers or concerns

   ### Highlights

   - Most significant achievements of the week
   - Decisions made (ADRs created)
   - Things learned (TILs created)

   ### Next Week

   - Top priorities per project (from open backlogs)
   - Items that need attention

4. **Create a review note** by running in the terminal:

   ```bash
   devjournal note create "YYYY-MM-DD Weekly Review" weekly-review --body "<review content>"
   ```

5. **Log to the daily note** via `devjournal daily append`:

   ```text
   - Weekly review: [[YYYY-MM-DD Weekly Review]]
   ```

6. **Present the review** to the user in a readable format.
