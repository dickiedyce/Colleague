# Workflows

Colleague provides six on-demand workflows that can be invoked via Copilot
Chat.  Each workflow is defined in a `.prompt.md` file in the `prompts/`
directory.

---

## Start Project

**File:** `start-project.prompt.md`

**When to use:** Beginning work on a new project for the first time.

**What it does:**
1. Asks for project name, description, repo URL, and tech stack.
2. Creates the project folder with `overview.md` and `backlog.md`.
3. Seeds the backlog with initial tasks (if provided).
4. Creates a setup session note documenting the project scaffolding.
5. Logs everything to the daily note.

**Example invocation:**
> "Start a new project called WeatherAPI -- it's a REST API for weather
> data, using TypeScript and Express."

---

## Weekly Review

**File:** `weekly-review.prompt.md`

**When to use:** End of the week, or when you want a summary of recent
activity across all projects.

**What it does:**
1. Pulls the cross-project dashboard for an overview.
2. Generates a per-project summary for the last 7 days.
3. Highlights accomplishments, completed backlog items, and blockers.
4. Identifies priorities for the coming week from open backlogs.
5. Creates a review note in the vault and links from the daily note.

**Example invocation:**
> "Run my weekly review."

---

## Backlog Triage

**File:** `backlog-triage.prompt.md`

**When to use:** When a project's backlog has accumulated items that need
ordering, or when you're unsure what to work on next.

**What it does:**
1. Loads full project context (overview, recent sessions, backlog).
2. Analyses each unchecked item for urgency, impact, effort, and
   dependencies.
3. Presents a prioritised table with rationale for each ranking.
4. Upon confirmation, reorders the backlog file.
5. Archives completed items to keep the backlog readable.
6. Flags stale or unclear items for review.

**Example invocation:**
> "Triage the backlog for Acme."

---

## Task Pickup

**File:** `task-pickup.prompt.md`

**When to use:** When you're ready to start coding and want the AI to
suggest what to work on from the backlog.

**What it does:**
1. Loads project context to understand current state.
2. Presents the top 3 backlog items with priority, effort estimate, and
   rationale.
3. Upon selection, begins implementation with full session logging.
4. On completion, marks the item done, adds follow-ups, and creates a
   session note.

**Example invocation:**
> "Pick up the next task for Acme."

---

## Standup

**File:** `standup.prompt.md`

**When to use:** Start of the day, or when you need a quick status summary.

**What it does:**
1. Reads yesterday's daily note and recent session notes.
2. Pulls the project dashboard for multi-project context.
3. Gathers open tasks and checks for blockers.
4. Composes a Done / Doing / Blocked standup and prepends to the daily note.

**Example invocation:**
> "Give me my standup."

---

## Monthly Report

**File:** `monthly-report.prompt.md`

**When to use:** End of the month, or for periodic reporting.

**What it does:**
1. Aggregates activity across all projects for the past 30 days.
2. Counts sessions, completed items, ADRs, TILs, and debug logs.
3. Identifies trends: most active projects, recurring patterns, stale
   projects.
4. Suggests priorities for the next month from open backlogs.
5. Creates a report note and links from the daily note.

**Example invocation:**
> "Generate my monthly report."
