# Architecture

## System Overview

Colleague is a workflow layer that sits between the developer, the AI
assistant, and an Obsidian vault. It uses structured instruction files to
direct the AI's behaviour, and MCP tools to read and write vault content.

```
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
+-------------------+     +---------------------------+
|  Obsidian-TS-MCP  |---->|  Obsidian CLI (v1.12+)    |
|  (41 tools)      |     |  - read, write, search    |
+--------+----------+     |  - properties, tasks      |
         |                |  - daily notes, templates  |
         v                +---------------------------+
+-------------------+
|  Obsidian Vault   |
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

### MCP Server (Obsidian-TS-MCP)

The MCP server wraps the Obsidian CLI binary and exposes 41 tools
organised into these groups:

| Group           | Tools | Purpose                                                                       |
| --------------- | ----- | ----------------------------------------------------------------------------- |
| Core            | 8     | Note CRUD, search, daily notes                                                |
| Discovery       | 5     | Vault info, file listing, tags, backlinks, outlines                           |
| Properties      | 4     | Frontmatter metadata read/write/list/delete                                   |
| Tasks           | 2     | Task listing and toggling                                                     |
| Daily Notes     | 2     | Daily note read and prepend                                                   |
| Templates       | 2     | Template listing and reading                                                  |
| Links           | 1     | Outgoing link discovery                                                       |
| Tags            | 1     | Detailed tag info                                                             |
| File/Bases      | 2     | File moving, base queries                                                     |
| Project Mgmt    | 11    | Project CRUD, backlog add/read/open/done/done_bulk/archive/reorder/prioritise |
| Context/Summary | 3     | Context loading, summaries, dashboard                                         |

### Obsidian Vault

The vault is the persistent store. It contains:

- **Daily Notes** -- One per day, cross-project timeline
- **Project folders** -- Per-project overview, backlog, session notes
- **Standalone notes** -- ADRs, TILs, reviews, weekly summaries

The vault can be any Obsidian vault. The MCP server targets a specific
vault via the `OBSIDIAN_VAULT` environment variable.

## Data Flow

### Session start

```
User starts work
  --> Standing instruction activates
  --> project_context(project)
  --> Returns: overview + recent sessions + open backlog
  --> daily_append(session start entry)
```

### During work

```
Milestone reached
  --> daily_append(milestone summary)

Bug found
  --> create_note(debug log)  [debug-log skill]
  --> append_to_note(investigation steps)

Decision made
  --> create_note(ADR)  [adr skill]
```

### Session end

```
Work complete
  --> create_note(session note)
  --> set_property(frontmatter)
  --> backlog_done(completed items) or backlog_done_bulk(multiple)
  --> backlog_add(follow-up items)
  --> backlog_archive()  [periodically]
  --> daily_append(session note link)
```

### Periodic workflows

```
Weekly review
  --> project_dashboard()
  --> project_summary(project, days=7)  [for each active project]
  --> create_note(weekly review)

Backlog triage
  --> project_context(project)
  --> backlog_open(project)  [for ID-based reference]
  --> [AI analyses and suggests ordering]
  --> backlog_reorder(project, ids=[...])  [bulk reorder]
  --> or backlog_prioritise(project, id=N, position=P)  [single moves]
```

## Design Decisions

1. **Markdown-first** -- All data is plain markdown. No databases, no
   proprietary formats. The vault can be read, edited, and searched
   with any text tool.

2. **AI-side intelligence** -- Complex logic (prioritisation, summarisation,
   task selection) lives in the instruction files, not the MCP server.
   The server provides mechanical operations; the AI provides judgement.

3. **Composable skills** -- Each skill file is self-contained and can be
   installed independently. The standing instruction subsumes them by
   reference for a unified experience.

4. **Single MCP server** -- All tools run through one server instance to
   avoid registration conflicts and simplify configuration.

5. **Convention over configuration** -- File naming patterns
   (`YYYY-MM-DD <topic>.md`), folder structure (`Projects/<name>/`), and
   frontmatter schemas are conventions enforced by instructions, not
   server-side constraints.
