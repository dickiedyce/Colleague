---
name: 'Standup Summary'
description: 'Generate standup summaries from recent activity in the Obsidian vault'
applyTo: '**'
---

# Standup Summary

You have access to MCP tools that interact with an Obsidian vault.
Use them to generate standup summaries from recent coding activity.

## When to generate a standup

- The user explicitly asks for a standup or status summary.
- At the start of a new session, if the user's workflow includes standups.
- Do NOT generate a standup automatically unless the user has requested it.

## Standup generation procedure

1. **Get the dashboard** via `project_dashboard` for a high-level view of
   all projects and recent activity.

2. **Gather yesterday's activity.** Read yesterday's daily note via
   `read_note` (search by date) to extract completed work, decisions, and
   blockers.

3. **Gather open tasks.** Use `list_tasks` with `todo: true` to find
   incomplete tasks. Optionally filter to the daily note with `daily: true`.

4. **Check for blockers.** Use `search_vault` with query `tag:#blocker`
   or search for the word "blocked" in recent notes.

5. **Compose the standup** in three sections:

   ### Done (Yesterday)
   - Bullet list of completed items from yesterday's daily note and any
     session notes linked from it.

   ### Doing (Today)
   - Bullet list of planned work, drawn from open tasks, backlog priorities,
     and the user's stated goals.

   ### Blocked
   - Any items tagged `#blocker` or noted as blocked.
   - "None" if there are no blockers.

6. **Write the standup.** Prepend to today's daily note via
   `daily_prepend`:
   ```
   ## Standup -- YYYY-MM-DD

   ### Done
   - <items>

   ### Doing
   - <items>

   ### Blocked
   - <items>
   ```

## Weekly summary variant

When asked for a weekly summary, use `project_summary` with `days: 7` for
each active project (identified via `project_dashboard`). Create a summary
note that groups completed items by project, highlights recurring blockers,
and notes velocity trends.

## Formatting rules

- No emojis.
- Keep items to one line each.
- Use past tense for Done, present/future tense for Doing.
- Be specific: "Implemented user auth middleware" not "Worked on auth".
- Include project name in parentheses for multi-project standups.
- Blockers should include what is needed to unblock.

## What NOT to include in standups

- Trivial tasks (email, chat, meetings unless they produced decisions).
- Speculative plans not grounded in actual tasks.
- If the MCP tools are unavailable or yesterday's data cannot be found,
  generate the standup from conversation context and note the limitation.
