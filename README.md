# Colleague

An AI-enhanced project workflow system that uses DevJournal as a structured
knowledge base. Colleague gives your AI coding assistant persistent memory
across sessions: it loads context before working, logs what it does, manages
backlogs, and generates summaries -- all stored as plain markdown files in
a journal directory.

## What's in the box

| Component                      | Description                                                                      |
| ------------------------------ | -------------------------------------------------------------------------------- |
| [instructions/](instructions/) | Standing instruction file that activates the full workflow automatically         |
| [prompts/](prompts/)           | On-demand workflow prompts (start project, weekly review, backlog triage, etc.)  |
| [skills/](skills/)             | Modular skill files for specific documentation types (ADR, debug log, TIL, etc.) |
| [docs/](docs/)                 | Architecture, setup guide, workflow descriptions, and tool reference             |

Colleague builds on one companion project:

- **[DevJournal](https://github.com/dickiedyce/DevJournal)** --
  A Zig binary that exposes MCP tools for managing a coding journal
  with session notes, backlogs, ADRs, and daily logs.

## Quick Start

### Prerequisites

1. **Zig 0.13+** for building DevJournal from source.
2. **DevJournal** built and installed (`zig build install-local` in that repo).
3. **VS Code** with GitHub Copilot and MCP support.

### 1. Configure the MCP server

Add to your VS Code user MCP settings (`mcp.json`):

```json
{
  "servers": {
    "devjournal": {
      "type": "stdio",
      "command": "devjournal",
      "args": ["mcp"]
    }
  }
}
```

### 2. Initialise a journal

In your code repository:

```bash
cd ~/Documents/GitHub/MyProject
devjournal init --project MyProject
```

This creates a `journal/` directory with overview, backlog, daily notes,
sessions, ADRs, and notes subdirectories.

Optionally, relocate the journal into an Obsidian vault for visual browsing:

```bash
devjournal relocate /path/to/obsidian-vault/MyProject/journal
```

All `devjournal` commands (and MCP tools) now read/write to the vault path.
The journal stays plain markdown -- Obsidian is purely a viewer.

### 3. Install the standing instruction

Copy `instructions/colleague.instructions.md` to your VS Code user prompts
directory:

```bash
cp instructions/colleague.instructions.md \
   ~/Library/Application\ Support/Code/User/prompts/
```

This activates automatically for all workspaces (`applyTo: '**'`).

### 4. Install workflow prompts (optional)

Copy the prompt files you want to use:

```bash
cp prompts/*.prompt.md \
   ~/Library/Application\ Support/Code/User/prompts/
```

These are invoked on-demand via Copilot Chat.

## How It Works

```text
You (VS Code) --> Copilot Chat --> MCP Tools --> DevJournal --> Journal dir
                      |
                      +--> Standing Instruction (colleague.instructions.md)
                      +--> Workflow Prompts (*.prompt.md)
                      +--> Skill Files (*.instructions.md)
```

1. The **standing instruction** runs on every conversation. It tells the
   AI to load project context at session start, log milestones, manage
   backlogs, and create session notes at session end.

2. **Workflow prompts** are invoked on-demand for specific tasks: starting
   a new project, running a weekly review, triaging a backlog, picking up
   a task.

3. **Skill files** are modular instructions for specific documentation
   types (ADRs, debug logs, code reviews, TILs, standups). They activate
   based on context triggers defined within each file.

4. All instructions call **MCP tools** (prefixed `devjournal_`) that
   manage the journal directory directly.

## Capabilities

| Capability              | How                                                              | Tool(s)                                                                                                                                                                  |
| ----------------------- | ---------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| Context loading         | Load project overview, recent sessions, and backlog in one call  | `devjournal_project_context`                                                                                                                                             |
| Session logging         | Timestamped daily note entries and structured session notes      | `devjournal_daily_append`, `devjournal_session_create`                                                                                                                   |
| Backlog management      | Add, complete, read, list, prioritise, and reorder backlog items | `devjournal_backlog_add`, `devjournal_backlog_done`, `devjournal_backlog_read`, `devjournal_backlog_list`, `devjournal_backlog_prioritise`, `devjournal_backlog_reorder` |
| Task execution          | AI reads backlog, suggests tasks, implements them                | `devjournal_project_context`, `devjournal_backlog_done`                                                                                                                  |
| Project summaries       | Aggregate session notes over a date range                        | `devjournal_project_summary`                                                                                                                                             |
| Cross-project dashboard | Status, activity, and backlog counts for all projects            | `devjournal_dashboard`                                                                                                                                                   |
| ADRs                    | Structured architecture decision records                         | `devjournal_adr_create`                                                                                                                                                  |
| Debug logs              | Investigation capture with hypotheses and resolution             | `devjournal_create_note`, `devjournal_daily_append`                                                                                                                      |
| Code reviews            | Categorised findings with tracked follow-ups                     | `devjournal_create_note`, `devjournal_toggle_task`                                                                                                                       |
| TILs                    | Lightweight knowledge capture                                    | `devjournal_create_note`                                                                                                                                                 |
| Standup summaries       | Automated done/doing/blocked from journal data                   | `devjournal_dashboard`, `devjournal_daily_read`                                                                                                                          |

## Journal Layout

```text
journal/
  overview.md                     <-- project metadata
  backlog.md                      <-- task list with IDs
  daily/
    YYYY-MM-DD.md                 <-- cross-project timeline
  sessions/
    YYYY-MM-DD <topic>.md         <-- session notes
  adr/
    ADR-NNN.md                    <-- architecture decisions
  notes/
    YYYY-MM-DD Debug -- <issue>.md  <-- debug logs
    YYYY-MM-DD Review -- <PR>.md    <-- code reviews
    TIL -- <title>.md               <-- knowledge entries
    YYYY-MM-DD Weekly Review.md     <-- weekly summaries
    YYYY-MM Monthly Report.md       <-- monthly reports
```

## Project Structure

```text
Colleague/
  README.md
  instructions/
    colleague.instructions.md    <-- standing instruction (install globally)
  prompts/
    start-project.prompt.md      <-- interactive project setup
    weekly-review.prompt.md      <-- cross-project weekly review
    backlog-triage.prompt.md     <-- analyse and prioritise backlog
    task-pickup.prompt.md        <-- select and begin a backlog item
    standup.prompt.md            <-- daily standup summary
    monthly-report.prompt.md     <-- monthly report with metrics
  skills/
    session-journal.instructions.md
    adr.instructions.md
    debug-log.instructions.md
    code-review.instructions.md
    til.instructions.md
    standup.instructions.md
  docs/
    architecture.md
    setup.md
    workflows.md
    tool-reference.md
  mcp.json.example
```

## Licence

MIT
