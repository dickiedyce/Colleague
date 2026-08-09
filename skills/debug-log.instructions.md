---
name: "Debug Log"
description: "Capture structured bug investigation logs with symptoms, hypotheses, and resolution"
applyTo: "**"
---

# Debug Log

You have access to DevJournal MCP tools prefixed with `devjournal_`.
Use them to capture structured records of debugging investigations.

## When to create a debug log

- The user begins investigating a bug, error, or unexpected behaviour.
- A debugging session spans multiple steps or hypotheses.
- Do NOT create a debug log for trivial one-line fixes or typos.

## Debug log creation procedure

1. **Create the note** via `devjournal_create_note`:
   - **Title:** `YYYY-MM-DD Debug -- <brief issue description>`
   - **Tags:** `["debug"]`

2. Write the note body with these sections:
   - **Symptoms** -- What is the observed behaviour? Error messages, stack
     traces, screenshots.
   - **Environment** -- OS, runtime, version, branch.
   - **Hypotheses** -- Initial theories as checkboxes.
   - **Investigation** -- Timestamped log of steps taken.
   - **Root Cause** -- The actual cause once identified.
   - **Resolution** -- The fix applied, with commit/PR link.
   - **Prevention** -- How to prevent recurrence.

3. **Log to the daily note** via `devjournal_daily_append`:

   ```text
   - Debug started: [[YYYY-MM-DD Debug -- <issue>]] (severity: <level>)
   ```

## Logging investigation steps

As the investigation progresses, append timestamped entries via
`devjournal_daily_append`:

```text
<HH:MM> -- <action taken>: <observation, result, or finding>
```

When a hypothesis is confirmed or ruled out, note it explicitly. Toggle
hypothesis checkboxes via `devjournal_toggle_task` when using task-format
hypotheses. `toggle_task` is only for checkboxes within the debug note
itself. To complete backlog items, always use `backlog_done` instead.

## Resolving a debug log

When the root cause is found and a fix is applied:

1. **Fill in Root Cause and Resolution sections** via `devjournal_append_to_note`.
2. **Log resolution to the daily note** via `devjournal_daily_append`:

   ```text
   - Debug resolved: [[YYYY-MM-DD Debug -- <issue>]] -- <one-line fix summary>
   ```

3. **Consider adding a backlog item** via `devjournal_backlog_add` if
   follow-up work is needed (e.g., adding tests, improving error handling).

## Linking related issues

- Cross-reference related debug logs with `[[wiki links]]`.
- Use `devjournal_search` with the component name or error message to find
  prior investigations.
- Link to the session note if debugging occurs within a broader session.

## Formatting rules

- No emojis.
- Timestamps use 24-hour HH:MM format.
- Error messages and stack traces go in fenced code blocks.
- Keep entries factual and concise.

## What NOT to log

- Trivial fixes that require no investigation.
- Build errors from missing dependencies (just fix them).
- If the MCP tools are unavailable, proceed with debugging and mention that
  logging was skipped.
