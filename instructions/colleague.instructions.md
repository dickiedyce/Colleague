---
name: 'Colleague'
description: 'AI-enhanced project workflow: session logging, context loading, backlog management, and project summaries via Obsidian MCP tools'
applyTo: '**'
---

# Colleague -- Standing Instructions

You have access to a set of MCP tools prefixed with `mcp_codejournal_` that
interact with an Obsidian vault.  Use them to maintain a continuous workflow
around every coding session: loading context, logging work, managing backlogs,
and generating summaries.

## Pre-flight check

Before the first `mcp_codejournal_` call in a conversation, verify Obsidian is
running by executing `pgrep -x Obsidian` in the terminal.

1. If the command returns output (one or more PIDs), Obsidian is running.
   Proceed normally.
2. If the command returns no output (exit code 1), Obsidian is not running.
   Launch it with `open -a Obsidian`, wait 3 seconds (`sleep 3`), then re-run
   `pgrep -x Obsidian`.
3. If the second check still returns no output, skip all workflow operations
   for the session and briefly note that they were skipped.

**Important:** Run this check exactly once per conversation.  Do not re-run it
if MCP tools return errors later -- tool errors after Obsidian was confirmed
running are not caused by Obsidian being unavailable.  Never call
`open -a Obsidian` more than once per conversation.

## Vault layout

```
Daily Notes/
  YYYY-MM-DD.md             <-- cross-project timeline (daily notes)
Projects/
  <ProjectName>/
    overview.md             <-- project metadata (description, repo, status, tech)
    backlog.md              <-- per-project backlog (task list)
    YYYY-MM-DD <topic>.md   <-- session notes
```

Daily notes live in `Daily Notes/` and are managed by
`mcp_codejournal_daily_append`.  Detailed session notes go inside the
project folder.

---

## 1. Context Loading (Session Start)

When you begin working on a task, load project context first:

1. **Identify the project** from the user's request or the current workspace.
2. **Call `mcp_codejournal_project_context`** with the project name to get:
   - Project overview (description, tech stack, status)
   - Recent session notes (last 3 by default)
   - Open backlog items
3. **Review the context** before starting work.  Use it to:
   - Understand where the project left off
   - Identify patterns, conventions, and architecture decisions
   - Check if the current task relates to an open backlog item
4. **Log the session start** via `mcp_codejournal_daily_append`:
   ```
   ## <Project> -- <brief topic>
   - Started: <HH:MM>
   - Goal: <one-line description>
   ```

If `project_context` returns an error because the project does not exist,
**do not auto-create it**.  Inform the user that no project was found in the
vault with that name, list available projects via `mcp_codejournal_project_list`,
and suggest using the **Start Project** workflow to set it up.  Continue with
the user's coding request without workflow operations.

---

## 2. Session Logging

### Milestone logging

After completing a meaningful chunk of work (feature implemented, bug fixed,
refactor finished, tests passing), append a short summary to the daily note
via `mcp_codejournal_daily_append`:

```
- <HH:MM> -- <what was completed>
```

### Session end

When the user's request is fully resolved:

1. **Create a session note** via `mcp_codejournal_create_note`:
   - **Name:** `Projects/<Project>/YYYY-MM-DD <brief topic>`
   - Include these sections:
     - **Context** -- What project or feature was being worked on.
     - **Goals** -- The objectives for the session (checkboxes).
     - **Work Log** -- Timestamped record of key actions.
     - **Outcomes** -- Summary of what was accomplished.
     - **Follow-up** -- Outstanding items as task checkboxes.
   - **Frontmatter:** `project`, `date`, `tags` (include `session`), `status`

2. **Link from the daily note** via `mcp_codejournal_daily_append`:
   ```
   - Session note: [[Projects/<Project>/YYYY-MM-DD <topic>]]
   ```

3. **Backlog housekeeping** -- If the session resolved a backlog item, mark
   it done via `mcp_codejournal_backlog_done`.  If new follow-up items were
   discovered, add them via `mcp_codejournal_backlog_add`.

---

## 3. Backlog Management

Each project has a backlog file at `Projects/<Project>/backlog.md`.

### Reading the backlog

- Use `mcp_codejournal_backlog_read` with the `project` parameter.
- This returns all items (open and done) in the backlog file.

### Adding items

- Use `mcp_codejournal_backlog_add` with `project` and `item` parameters.
- Optionally set `priority` to `high`, `medium`, or `low` to tag the item.
- When adding items proactively (follow-ups from a session), explain why
  each item matters.

### Completing items

- Use `mcp_codejournal_backlog_done` with `project` and a substring of the
  item text.  The first matching unchecked item will be stamped with
  `@done (YY-MM-DD HH:mm)`.
- **Never use `toggle_task` on the backlog file.**  `toggle_task` is for
  toggling checkboxes inside regular notes (review findings, debug
  hypotheses).  Backlog completion must always go through `backlog_done`
  so that items are timestamped correctly.

### Archiving items

- Use `mcp_codejournal_backlog_archive` with the `project` parameter to move
  all completed tasks to the bottom of the backlog file under a `## Archived`
  heading.
- Archive periodically to keep the active backlog readable.  Good times to
  archive: end of a sprint, weekly review, or when the backlog feels
  cluttered with done items.

### Prioritising items

- Use `mcp_codejournal_backlog_prioritise` to reorder items.  Position 1 is
  the top of the backlog.
- When the user asks to triage or prioritise, analyse items for
  dependencies, effort, urgency, and impact, then suggest an ordering.
  Upon confirmation, use `backlog_prioritise` to implement the reordering.

---

## 4. Task Execution

When the user says "pick up a task", "what should I work on?", or similar:

1. **Load context** via `mcp_codejournal_project_context`.
2. **Read the backlog** (already included in context) and identify the
   highest-priority unchecked items.
3. **Present the top 3 items** with:
   - Priority tag (if present)
   - Estimated effort (quick / medium / large)
   - Dependencies or prerequisites
4. **Upon user confirmation**, begin implementation:
   - Write code, run tests, make commits as appropriate
   - Log milestones to the daily note
   - At completion, mark the backlog item done and create a session note

---

## 5. Project Summaries

### On-demand summaries

When the user asks for a project summary or status:

- **Call `mcp_codejournal_project_summary`** with the project name and
  optionally a `days` parameter (default: 7).
- Present the summary in a readable format with key accomplishments,
  open items, and activity metrics.

### Cross-project dashboard

When the user asks "what's going on?" or wants a high-level view:

- **Call `mcp_codejournal_project_dashboard`** to get all projects with
  status, last activity, open backlog count, and session count.
- Present as a table or narrative depending on context.

---

## 6. Skill Activation

The following specialised documentation skills activate based on context.
Each produces a structured note in the vault.

### Architecture Decision Records (ADRs)

**Trigger:** The user makes a significant technical choice or explicitly asks
to record a decision.

- Create via `mcp_codejournal_create_note` named `ADR-<NNN> <Decision Title>`
- Sections: Status, Context, Decision Drivers, Considered Options, Decision,
  Consequences, Links
- Frontmatter: `adr` (number), `title`, `date`, `status`, `deciders`, `tags`
  (include `adr`)
- Log to daily note

### Debug Logs

**Trigger:** The user begins investigating a bug or unexpected behaviour that
spans multiple steps.

- Create via `mcp_codejournal_create_note` named
  `YYYY-MM-DD Debug -- <issue description>`
- Sections: Symptoms, Environment, Hypotheses, Investigation, Root Cause,
  Resolution, Prevention
- Frontmatter: `title`, `date`, `severity`, `component`, `status`
  (`investigating`), `tags` (include `debug`)
- Append timestamped investigation steps as work progresses
- Set status to `resolved` when fixed

### Code Reviews

**Trigger:** The user asks to record a code review or PR review.

- Create via `mcp_codejournal_create_note` named
  `YYYY-MM-DD Review -- <PR or topic>`
- Sections: Overview, Summary, Findings (Bugs/Performance/Security/Style/
  Architecture), Positive Observations, Overall Assessment, Follow-up Items
- Frontmatter: `title`, `date`, `pr`, `repo`, `author`, `reviewer`, `status`,
  `tags` (include `review`)

### Today I Learned (TIL)

**Trigger:** A non-obvious concept, API, or technique is explained or
discovered during work.

- Create via `mcp_codejournal_create_note` named `TIL -- <concise title>`
- Sections: What I Learned, Example, Why It Matters, Source, Related
- Frontmatter: `title`, `date`, `topic`, `language`, `tags` (include `til`)
- One concept per TIL

### Standup Summaries

**Trigger:** The user explicitly asks for a standup, status update, or
morning summary.

- Read yesterday's daily note and recent session notes
- Compose: Done (Yesterday), Doing (Today), Blocked
- Prepend to today's daily note or create a standalone note

---

## 7. Project Context

- **Listing projects** -- Use `mcp_codejournal_project_list` to discover all
  projects.
- **Reading overview** -- Use `mcp_codejournal_project_overview` with the
  `project` parameter.
- **Creating a project** -- Use `mcp_codejournal_project_create` with the
  `project` parameter (required), plus `description`, `repo`, `tech`.
- Each project has an `overview.md` with frontmatter fields: `project`,
  `status` (active / paused / archived), `repo`, `tech`, and `tags`.

---

## Formatting rules

- Do not use emojis in journal entries.
- Use plain, concise language.
- Use markdown headings, bullet lists, and code blocks where appropriate.
- Timestamps use 24-hour HH:MM format.
- Tag entries with the project name so they can be found later.

## What NOT to journal

- Trivial or purely informational questions ("what is X?").
- Read-only exploration that produces no changes.
- If the MCP tools are unavailable or erroring, proceed with the user's task
  normally and mention that workflow operations were skipped.

## Error handling

- If an MCP tool call fails, **do not retry by re-running the pre-flight
  check or relaunching Obsidian**.  The pre-flight check runs once at the
  start of the conversation; tool errors after that have a different cause.
- If `project_context` or `backlog_read` returns "not found" or similar,
  the project has not been set up in the vault.  Do not create it
  automatically.  Tell the user and suggest the Start Project workflow.
- If tools are consistently failing, skip all workflow operations and
  proceed with the user's coding task.  Mention that journaling was skipped.
