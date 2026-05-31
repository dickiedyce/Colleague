# Colleague

An AI-enhanced project workflow system that uses Obsidian as a structured
knowledge base. Colleague gives your AI coding assistant persistent memory
across sessions: it loads context before working, logs what it does, manages
backlogs, and generates summaries -- all stored as plain markdown files in
an Obsidian vault.

## What's in the box

| Component                      | Description                                                                      |
| ------------------------------ | -------------------------------------------------------------------------------- |
| [instructions/](instructions/) | Standing instruction file that activates the full workflow automatically         |
| [prompts/](prompts/)           | On-demand workflow prompts (start project, weekly review, backlog triage, etc.)  |
| [skills/](skills/)             | Modular skill files for specific documentation types (ADR, debug log, TIL, etc.) |
| [docs/](docs/)                 | Architecture, setup guide, workflow descriptions, and tool reference             |

Colleague builds on two companion projects:

- **[Obsidian-TS-MCP](https://github.com/dickiedyce/obsidian-ts-mcp)** --
  MCP server exposing 41 tools for reading, writing, and managing notes in
  Obsidian via the CLI.
- **[Obsidian-Skills](https://github.com/dickiedyce/obsidian-skills)** --
  Vault templates and Obsidian Base query files.

## Quick Start

### Prerequisites

1. **Obsidian 1.12+** with a Catalyst licence and the desktop app running.
2. **Obsidian CLI** enabled in Settings > General > Command line interface.
3. **Obsidian-TS-MCP** server built (`npm run build` in that repo).
4. **VS Code** with GitHub Copilot and MCP support.

### 1. Configure the MCP server

Add to your VS Code user MCP settings (`mcp.json`):

```json
{
  "servers": {
    "codeJournal": {
      "type": "stdio",
      "command": "node",
      "args": ["/path/to/Obsidian-TS-MCP/dist/server.js"],
      "env": {
        "OBSIDIAN_VAULT": "Your Vault Name"
      }
    }
  }
}
```

### 2. Install the standing instruction

Copy `instructions/colleague.instructions.md` to your VS Code user prompts
directory:

```bash
cp instructions/colleague.instructions.md \
   ~/Library/Application\ Support/Code/User/prompts/
```

This activates automatically for all workspaces (`applyTo: '**'`).

### 3. Install workflow prompts (optional)

Copy the prompt files you want to use:

```bash
cp prompts/*.prompt.md \
   ~/Library/Application\ Support/Code/User/prompts/
```

These are invoked on-demand via Copilot Chat.

### 4. Set up the vault (optional)

If starting fresh, use the vault template from
[Obsidian-Skills](https://github.com/dickiedyce/obsidian-skills) to get
Templates and Base query views.

## How It Works

```text
You (VS Code) --> Copilot Chat --> MCP Tools --> Obsidian CLI --> Vault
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

4. All instructions call **MCP tools** (prefixed `mcp_codejournal_`) that
   execute Obsidian CLI commands to read and write notes in the vault.

## Capabilities

| Capability              | How                                                                                | Tool(s)                                                                                                                                        |
| ----------------------- | ---------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------- |
| Context loading         | Load project overview, recent sessions, and backlog in one call                    | `project_context`                                                                                                                              |
| Session logging         | Timestamped daily note entries and structured session notes                        | `daily_append`, `create_note`                                                                                                                  |
| Backlog management      | Add, complete, bulk-complete, archive, read, prioritise, and reorder backlog items | `backlog_add`, `backlog_done`, `backlog_done_bulk`, `backlog_archive`, `backlog_read`, `backlog_open`, `backlog_prioritise`, `backlog_reorder` |
| Task execution          | AI reads backlog, suggests tasks, implements them                                  | `project_context`, `backlog_done`                                                                                                              |
| Project summaries       | Aggregate session notes over a date range                                          | `project_summary`                                                                                                                              |
| Cross-project dashboard | Status, activity, and backlog counts for all projects                              | `project_dashboard`                                                                                                                            |
| ADRs                    | Structured architecture decision records                                           | `create_note`, `set_property`                                                                                                                  |
| Debug logs              | Investigation capture with hypotheses and resolution                               | `create_note`, `append_to_note`                                                                                                                |
| Code reviews            | Categorised findings with tracked follow-ups                                       | `create_note`, `list_tasks`                                                                                                                    |
| TILs                    | Lightweight knowledge capture                                                      | `create_note`, `set_property`                                                                                                                  |
| Standup summaries       | Automated done/doing/blocked from vault data                                       | `project_dashboard`, `daily_read`                                                                                                              |

## Vault Layout

```text
Daily Notes/
  YYYY-MM-DD.md                     <-- cross-project timeline
Projects/
  <ProjectName>/
    overview.md                     <-- project metadata
    backlog.md                      <-- task list
    YYYY-MM-DD <topic>.md           <-- session notes
    YYYY-MM-DD Debug -- <issue>.md  <-- debug logs
    YYYY-MM-DD Review -- <PR>.md    <-- code reviews
  TIL/
    TIL -- <title>.md               <-- knowledge entries
ADR-NNN <title>.md                  <-- architecture decisions
YYYY-MM-DD Weekly Review.md         <-- weekly summaries
YYYY-MM Monthly Report.md           <-- monthly reports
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
