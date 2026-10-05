---
name: "Debug Log"
description: "Capture structured bug investigation logs with symptoms, hypotheses, and resolution"
applyTo: "**"
---

# Debug Log

Use the DevJournal CLI to capture structured records of debugging investigations.

## When to create a debug log

- The user begins investigating a bug, error, or unexpected behaviour.
- A debugging session spans multiple steps or hypotheses.
- Do NOT create a debug log for trivial one-line fixes or typos.

## Debug log creation procedure

1. **Create the note** by running `devjournal note create` in the terminal:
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

3. **Log to the daily note** by running `devjournal daily append` in the terminal:

   ```text
   - Debug started: [[YYYY-MM-DD Debug -- <issue>]] (severity: <level>)
   ```

## Logging investigation steps

As the investigation progresses, append timestamped entries by running `devjournal daily append` in the terminal:

```text
<action taken>: <observation, result, or finding>
```

(`devjournal daily append` stamps the time automatically.)

When a hypothesis is confirmed or ruled out, note it explicitly. Toggle
hypothesis checkboxes by running `devjournal backlog toggle` in the terminal when using task-format
hypotheses. `backlog toggle` is only for checkboxes within the debug note
itself. To complete backlog items, always use `devjournal backlog done` instead.

## Resolving a debug log

When the root cause is found and a fix is applied:

1. **Fill in Root Cause and Resolution sections** by running `devjournal note append` in the terminal.
2. **Log resolution to the daily note** by running `devjournal daily append` in the terminal:

   ```text
   - Debug resolved: [[YYYY-MM-DD Debug -- <issue>]] -- <one-line fix summary>
   ```

3. **Consider adding a backlog item** by running `devjournal backlog add` in the terminal if
   follow-up work is needed (e.g., adding tests, improving error handling).

## Linking related issues

- Cross-reference related debug logs with `[[wiki links]]`.
- Run `devjournal search` in the terminal with the component name or error message to find
  prior investigations.
- Link to the session note if debugging occurs within a broader session.

## Formatting rules

- No emojis.
- Timestamps are added automatically by `devjournal daily append` -- do not prepend them manually.
- Error messages and stack traces go in fenced code blocks.
- Keep entries factual and concise.

## What NOT to log

- Trivial fixes that require no investigation.
- Build errors from missing dependencies (just fix them).
- If the DevJournal CLI is unavailable, proceed with debugging and mention that
  logging was skipped.
