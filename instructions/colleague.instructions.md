---
name: "Colleague"
description: "AI-enhanced project workflow: session logging, context loading, backlog management, and project summaries via DevJournal CLI"
applyTo: "**"
---

# Colleague -- Standing Instructions

You have access to a DevJournal CLI that manages a coding journal.
Run its commands in the terminal to maintain a continuous workflow around
every coding session: loading context, logging work, managing backlogs,
and generating summaries.

## Pre-flight check

Before the first `devjournal` call in a conversation, verify the DevJournal CLI
is available:

```bash
which devjournal
```

- If the binary exists, proceed normally.
- If not found, inform the user that DevJournal is not installed and suggest:

  ```bash
  cd ~/Documents/GitHub/DevJournal && zig build install-local
  ```

No other dependencies are needed. DevJournal operates on the journal folder
directly -- no external applications required. The journal can live anywhere
on disk: co-located with your code repo, or relocated into an Obsidian vault
for visual browsing via `devjournal relocate`.

## Journal layout

```text
journal/
  overview.md          <-- project metadata (description, repo, status, tech)
  backlog.md           <-- per-project backlog (task list with IDs)
  daily/
    YYYY-MM-DD.md      <-- daily notes (timestamped entries)
  sessions/
    YYYY-MM-DD <topic>.md  <-- session notes
  adr/
    ADR-NNN.md         <-- Architecture Decision Records
  notes/               <-- generic tagged notes
```

Daily notes and session notes are managed by `devjournal daily append` and
`devjournal session create` (run in the terminal). Backlog items use
deterministic IDs in the format `[#YYYYMMDD-xxxx]`.

---

## 1. Context Loading (Session Start)

When you begin working on a task, load project context first:

1. **Run the following in the terminal** to gather context:
   - `devjournal project overview` -- project metadata (description, tech stack, status)
   - `devjournal session list` -- recent session notes (last 3 by default)
   - `devjournal backlog list` -- open backlog items
2. **Review the context** before starting work. Use it to:
   - Understand where the project left off
   - Identify patterns, conventions, and architecture decisions
   - Check if the current task relates to an open backlog item
3. **Check for GitHub issues** -- If the project overview includes a
   `repo` field (e.g. `owner/repo`), use the GitHub issue tools to fetch
   open issues. Compare them against the backlog:
   - Issues that exist on GitHub but not in the backlog should be added
     via `devjournal backlog add` (tag them with the GitHub issue number).
   - Backlog items that have no corresponding GitHub issue need not be
     synced unless the user asks.
   - If an issue is closed on GitHub but still open in the backlog, mark
     it done via `devjournal backlog done`.
   - See the full **GitHub Issues Sync** rules in section 3.5.
4. **Log the session start** via `devjournal daily append`:

   ```text
   ## <Project> -- <brief topic>
   - Started: <HH:MM>
   - Goal: <one-line description>
   ```

If `devjournal project overview` returns "No project context found", inform
the user that no journal exists yet, list available projects via
`devjournal project list`, and suggest running `devjournal init --project <name>`.
If the journal was relocated (e.g. into an Obsidian vault), remind the user
to run `devjournal relocate <path>` to point DevJournal at the new location.
Continue with the user's coding request without workflow operations.

---

## 2. Session Logging

### Milestone logging

After completing a meaningful chunk of work (feature implemented, bug fixed,
refactor finished, tests passing), append a short summary to the daily note
via `devjournal daily append`:

```text
<what was completed>
```

(`devjournal daily append` stamps the time automatically.)

### Session end

When the user's request is fully resolved:

1. **Create a session note** via `devjournal session create` with the topic
   as the session name. This automatically includes today's daily entries.

2. **Link from the daily note** via `devjournal daily append`:

   ```text
   Session note: [[YYYY-MM-DD <topic>]]
   ```

3. **Backlog housekeeping** -- If the session resolved a backlog item, mark
   it done via `devjournal backlog done`. If new follow-up items were
   discovered, add them via `devjournal backlog add`.

4. **GitHub issues sync** -- Close any GitHub issues that correspond to
   backlog items completed this session (see section 3.5, session-end sync).

---

## 3. Backlog Management

### Reading the backlog

- Run `devjournal backlog list --all` to get raw backlog content (all items).
- Run `devjournal backlog list` to get only open items (filtered).

### Adding items

- Run `devjournal backlog add` with the item text.
- When adding items proactively (follow-ups from a session), explain why
  each item matters.

### Completing items

- Run `devjournal backlog done` with the `[#YYYYMMDD-xxxx]` ID.
- Items are stamped with `@done (YY-MM-DD HH:mm)`.
- **Never use `devjournal backlog toggle` on backlog items.** That command is
  for toggling checkboxes inside regular notes (review findings, debug
  hypotheses). Backlog completion must always go through `devjournal backlog done`
  so that items are timestamped correctly.

### Reordering items

- Run `devjournal backlog reorder` with an array of IDs to move items to
  the top in the given order.
- Run `devjournal backlog prioritise` with `id` and `position` (1 = top)
  to move a single item.

### Prioritising items

- When the user asks to triage or prioritise, analyse items for
  dependencies, effort, urgency, and impact, then suggest an ordering.
  Upon confirmation, use `devjournal backlog reorder` to apply the new ordering.

---

## 3.5 GitHub Issues Sync

When a project has a linked GitHub repository with issues enabled, the
backlog and GitHub issues should stay in sync. **GitHub issues are the
source of truth** for anything that has a corresponding issue number;
the backlog is the source of truth for items that have not (yet) been
filed as issues.

### Enabling sync

Sync activates automatically when the project overview contains a `repo`
field. If no `repo` field is set, skip sync and proceed normally.

### Session-start sync (automatic)

During context loading (section 1, step 3), perform a one-way pull:

1. Fetch all **open** GitHub issues for the repo.
2. For each issue not already in the backlog (match by issue number in
   the item text), add it via `devjournal backlog add` with the item text
   including `#<issue-number>` and the issue's labels as priority hints.
3. For each backlog item that references a `#<issue-number>` that is now
   **closed** on GitHub, mark it done via `devjournal backlog done`.
4. Report a brief summary to the user.

### Session-end sync (automatic)

When creating the session note (section 2, session end):

1. Identify any backlog items completed during the session that
   reference a `#<issue-number>`.
2. If the corresponding GitHub issue is still open, close it via the
   GitHub issue tools with a brief comment noting the work was completed.
3. Note the closure in the session note outcomes.

### Manual triggers

- **"sync issues"** or **"pull issues"** -- Re-run the session-start sync.
- **"file this as an issue"** -- Create a GitHub issue from a backlog item
  that does not yet have one. Add the resulting issue number back into the
  backlog item text.
- **"create issue"** -- Create a new GitHub issue and simultaneously add
  it to the backlog.

### Conflict resolution

- If a backlog item and a GitHub issue both changed, prefer the GitHub
  version and update the backlog.
- If a GitHub issue was closed but the backlog item was reopened by the
  user, keep the backlog item open and re-open the GitHub issue.
- When in doubt, ask the user.

---

## 4. Task Execution

When the user says "pick up a task", "what should I work on?", or similar:

1. **Load context** -- run `devjournal project overview`, `devjournal session list`,
   and `devjournal backlog list` in the terminal.
2. **Read the backlog** (already included in context) and identify the
   highest-priority unchecked items.
3. **Present the top 3 items** with:
   - Priority tag (if present)
   - Estimated effort (quick / medium / large)
   - Dependencies or prerequisites
4. **Upon user confirmation**, begin implementation:
   - Write code, run tests, make commits as appropriate
   - Log milestones to the daily note via `devjournal daily append`
   - At completion, mark the backlog item done and create a session note

---

## 5. Project Summaries

### On-demand summaries

When the user asks for a project summary or status:

- Run `devjournal project summary` in the terminal to get session count and activity.
- Present the summary in a readable format with key accomplishments,
  open items, and activity metrics.

### Cross-project dashboard

When the user asks "what's going on?" or wants a high-level view:

- Run `devjournal dashboard` in the terminal to get backlog counts, today's entries,
  and project status.
- Present as a table or narrative depending on context.

---

## 6. Skill Activation

The following specialised documentation skills activate based on context.
Each produces a structured note in the journal.

### Architecture Decision Records (ADRs)

**Trigger:** The user makes a significant technical choice or explicitly asks
to record a decision.

- Run `devjournal adr create` with the `title` parameter.
- Auto-numbered from existing ADRs.
- Log to daily note via `devjournal daily append`.

### Debug Logs

**Trigger:** The user begins investigating a bug or unexpected behaviour that
spans multiple steps.

- Run `devjournal note create "YYYY-MM-DD Debug -- <issue>" debug --body "<sections>"`
  with body sections: Symptoms, Hypotheses, Investigation, Root Cause, Resolution.
- Append timestamped investigation steps via `devjournal daily append`.
- Mark resolved when fixed.

### Code Reviews

**Trigger:** The user asks to record a code review or PR review.

- Run `devjournal note create "YYYY-MM-DD Review -- <PR>" review --body "<body>"`
  with body containing: Overview, Findings, Assessment.

### Today I Learned (TIL)

**Trigger:** A non-obvious concept, API, or technique is explained or
discovered during work.

- Run `devjournal note create "TIL -- <concise title>" til --body "<body>"`
  with body containing: What I Learned, Example, Why It Matters.
- One concept per TIL.

### Standup Summaries

**Trigger:** The user explicitly asks for a standup, status update, or
morning summary.

- Read recent session notes via `devjournal session list`.
- Compose: Done (Yesterday), Doing (Today), Blocked.
- Prepend to today's daily note via `devjournal daily prepend`.

---

## 7. Project Management

- **Listing projects** -- Run `devjournal project list` to discover all projects.
- **Reading overview** -- Run `devjournal project overview` to show metadata.
- **Creating a project** -- Run `devjournal init --project <name>` in the
  terminal, with optional `--description`, `--repo`, `--tech` flags.
- **Relocating a journal** -- Run `devjournal relocate <path>` to point
  DevJournal at a new location (e.g. inside an Obsidian vault).
- **Session notes** -- Run `devjournal session list` to see all sessions.
- **Search** -- Run `devjournal search <query>` for full-text search.

---

## 8. Development workflow

- **TDD is the default development approach.** Always follow the
  red-green-refactor cycle:
  1. Write a failing test that describes the desired behaviour (red)
  2. Implement the minimum code to make it pass (green)
  3. Refactor if needed, keeping tests green
  - Never write implementation code before a failing test exists for it.
  - This applies to all code: features, bug fixes, and UI work.
- Document: Use the DevJournal CLI for documenting progress, ADRs,
  backlog items, etc. After every backlog update, update the documentation
  using these instructions: `.github/prompts/update-docs.prompt.md` but only
  look at files affected by recent changes.
- UI Testing: When building UI, apply TDD and write UI tests in an appropriate
  testing framework first.
- Commit: When a TDD cycle is complete, commit to Git.

---

## 9. Formatting rules

- Do not use emojis in journal entries.
- Use plain, concise language.
- Use markdown headings, bullet lists, and code blocks where appropriate.
- Timestamps are added automatically by `devjournal daily append` in 24-hour HH:MM format -- do not prepend them manually.

## What NOT to journal

- Trivial or purely informational questions ("what is X?").
- Read-only exploration that produces no changes.
- If the devjournal CLI is unavailable or erroring, proceed with the user's task
  normally and mention that workflow operations were skipped.

## Error handling

- If a CLI command fails, **do not retry by re-running the pre-flight
  check**. The pre-flight check runs once at the start of the conversation;
  command errors after that have a different cause.
- If `devjournal project overview` or `devjournal backlog list --all` returns
  "not found" or similar, the project has not been set up. Tell the user
  and suggest running `devjournal init --project <name>`. If the journal
  was previously relocated, suggest `devjournal relocate <path>`.
- If `devjournal backlog done` or `devjournal backlog toggle` returns
  "Item not found", the ID or text substring did not match. Read the
  backlog to find the correct ID and retry.
