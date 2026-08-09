# Architecture

## System Overview

Colleague is a workflow layer that sits between the developer, the AI
assistant, and a DevJournal-managed journal directory. It uses structured
instruction files to direct the AI's behaviour, and MCP tools to read and
write journal content.

```text
+-------------------+
|  Developer (you)  |
+--------+----------+
         |
         v
+-------------------+     +---------------------------+
|  VS Code / Chat   |---->|  Instruction Files        |
|  (Copilot Agent)  |     |  - Standing instruction   |
+--------+----------+     |  - Workflow prompts        |
         |                |  - Skill files             |
         v                +---------------------------+
+-------------------+
|  MCP Protocol     |
|  (stdio transport)|
+--------+----------+
         |
         v
+-------------------+
|  DevJournal       |
|  (Zig binary)     |
+--------+----------+
         |
         v
+-------------------+
|  Journal dir      |
|  (markdown files) |
+-------------------+
```

## Components

### Instruction Files

Three tiers of instruction, from most to least persistent:

| Tier     | File                        | Scope                        | Activation                  |
| -------- | --------------------------- | ---------------------------- | --------------------------- |
| Standing | `colleague.instructions.md` | Every conversation           | Automatic (`applyTo: '**'`) |
| Skill    | `*.instructions.md`         | Specific documentation types | Context-triggered           |
| Prompt   | `*.prompt.md`               | On-demand workflows          | User-invoked                |

The standing instruction is installed as a VS Code user-level prompt file.
It is injected into every Copilot Chat conversation and defines the core
workflow: context loading, session logging, backlog management, and
summaries.

Skill files can be installed at the user level (global) or workspace level
(`.github/prompts/`). They provide detailed instructions for specific
documentation types (ADRs, debug logs, etc.).

Workflow prompts are invoked explicitly by the user in Chat. They
orchestrate multi-step workflows like project setup and weekly reviews.

### MCP Server (DevJournal)

DevJournal is a single Zig binary that exposes MCP tools for managing a
coding journal. Tools are organised into these groups:

| Group           | Tools | Purpose                                                              |
| --------------- | ----- | -------------------------------------------------------------------- |
| Core            | 5     | Note CRUD, search, daily notes                                       |
| Project Mgmt    | 7     | Project list/overview, backlog add/read/list/done/reorder/prioritise |
| Context/Summary | 3     | Context loading, summaries, dashboard                                |
| Sessions        | 2     | Session creation and listing                                         |
| ADRs            | 1     | Architecture Decision Record creation                                |

### Journal Directory

The journal is a plain directory of markdown files:

- **daily/** -- One per day, cross-project timeline
- **sessions/** -- Per-session notes with work logs
- **backlog.md** -- Per-project task list with deterministic IDs
- **overview.md** -- Project metadata
- **adr/** -- Architecture Decision Records
- **notes/** -- Generic tagged notes (TILs, reviews, debug logs)

The journal directory is managed entirely by DevJournal. No external
applications are needed. The journal can be relocated anywhere on disk
via `devjournal relocate` -- for example, into an Obsidian vault for
visual browsing while DevJournal continues to read and write to it.

## Data Flow

### Session start

```text
User starts work
  --> Standing instruction activates
  --> devjournal_project_context()
  --> Returns: overview + recent sessions + open backlog
  --> devjournal_daily_append(session start entry)
```

### During work

```text
Milestone reached
  --> devjournal_daily_append(milestone summary)

Bug found
  --> devjournal_create_note(debug log)  [debug-log skill]
  --> devjournal_daily_append(investigation steps)

Decision made
  --> devjournal_adr_create(title)  [adr skill]
```

### Session end

```text
Work complete
  --> devjournal_session_create(topic)
  --> devjournal_backlog_done(completed items)
  --> devjournal_backlog_add(follow-up items)
  --> devjournal_daily_append(session note link)
```

### Periodic workflows

```text
Weekly review
  --> devjournal_dashboard()
  --> devjournal_project_summary(project, days=7)  [for each active project]
  --> devjournal_create_note(weekly review)

Backlog triage
  --> devjournal_project_context(project)
  --> devjournal_backlog_list(project)
  --> [AI analyses and suggests ordering]
  --> devjournal_backlog_reorder(ids=[...])
```

## Design Decisions

1. **Markdown-first** -- All data is plain markdown. No databases, no
   proprietary formats. The journal can be read, edited, and searched
   with any text tool.

2. **AI-side intelligence** -- Complex logic (prioritisation, summarisation,
   task selection) lives in the instruction files, not the MCP server.
   The server provides mechanical operations; the AI provides judgement.

3. **Composable skills** -- Each skill file is self-contained and can be
   installed independently. The standing instruction subsumes them by
   reference for a unified experience.

4. **Single binary** -- DevJournal is a single Zig binary with no runtime
   dependencies. No Node.js, no Obsidian, no external CLI required.

5. **Convention over configuration** -- File naming patterns
   (`YYYY-MM-DD <topic>.md`), directory structure (`daily/`, `sessions/`,
   `adr/`), and ID formats (`[#YYYYMMDD-xxxx]`) are conventions enforced
   by the tool, not manual setup.

6. **Journal is portable** -- The journal starts co-located with the code
   repo (`devjournal init --project <name>`). It can be relocated anywhere
   on disk via `devjournal relocate <path>` -- for example, into an
   Obsidian vault for visual browsing. DevJournal reads and writes to
   whatever path it's pointed at; the journal remains plain markdown
   regardless of location.
