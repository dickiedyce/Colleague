# Tool Reference

All MCP tools exposed by the DevJournal server. Tools are invoked by the AI
via the MCP protocol; in VS Code Copilot they appear with the prefix
`devjournal_` (based on the server name in `mcp.json`).

---

## Core: Note Management (5 tools)

### create_note

Create a new note in the journal.

| Parameter | Type     | Required | Description                                    |
| --------- | -------- | -------- | ---------------------------------------------- |
| title     | string   | yes      | Note title (used as filename)                  |
| body      | string   | no       | Initial markdown content                       |
| tags      | string[] | no       | Tags to apply (e.g. `["debug", "typescript"]`) |
| path      | string   | no       | Subdirectory path within the journal           |

### read_note

Read the full contents of a note.

| Parameter | Type   | Required | Description                         |
| --------- | ------ | -------- | ----------------------------------- |
| path      | string | yes      | Path to the note within the journal |

### append_to_note

Append content to the end of a note.

| Parameter | Type   | Required | Description       |
| --------- | ------ | -------- | ----------------- |
| path      | string | yes      | Path to the note  |
| content   | string | yes      | Content to append |

### prepend_to_note

Prepend content after the frontmatter of a note.

| Parameter | Type   | Required | Description        |
| --------- | ------ | -------- | ------------------ |
| path      | string | yes      | Path to the note   |
| content   | string | yes      | Content to prepend |

### search

Full-text search across the journal.

| Parameter | Type   | Required | Description  |
| --------- | ------ | -------- | ------------ |
| query     | string | yes      | Search query |
| limit     | number | no       | Max results  |

---

## Daily Notes (3 tools)

### daily_read

Read today's daily note contents. Creates the daily note if it doesn't exist.

No parameters.

### daily_append

Append content to today's daily note. Creates the daily note if it doesn't exist.

| Parameter | Type   | Required | Description       |
| --------- | ------ | -------- | ----------------- |
| content   | string | yes      | Content to append |

### daily_prepend

Prepend content after the frontmatter of today's daily note.

| Parameter | Type   | Required | Description        |
| --------- | ------ | -------- | ------------------ |
| content   | string | yes      | Content to prepend |

---

## Task Management (1 tool)

### toggle_task

Toggle a task's completion status within a note. Use this for checkboxes
inside regular notes (review findings, debug hypotheses). For backlog items,
always use `backlog_done` instead.

| Parameter | Type   | Required | Description             |
| --------- | ------ | -------- | ----------------------- |
| path      | string | yes      | Path to the note        |
| line      | number | yes      | Line number of the task |

---

## Project Management (7 tools)

### project_list

List all projects in the journal.

No parameters.

### project_overview

Read a project's overview metadata.

| Parameter | Type   | Required | Description  |
| --------- | ------ | -------- | ------------ |
| project   | string | yes      | Project name |

> **Note:** Project creation is done via the CLI: `devjournal init --project <name>`.
> See the setup guide for details.

### backlog_add

Add an item to a project's backlog. Items get a deterministic ID in the
format `[#YYYYMMDD-xxxx]`.

| Parameter | Type   | Required | Description                |
| --------- | ------ | -------- | -------------------------- |
| text      | string | yes      | Item description           |
| priority  | string | no       | `high`, `medium`, or `low` |

### backlog_read

Read a project's backlog (all items, open and done).

| Parameter | Type   | Required | Description  |
| --------- | ------ | -------- | ------------ |
| project   | string | yes      | Project name |

### backlog_list

List only open (unchecked) backlog items.

| Parameter | Type   | Required | Description  |
| --------- | ------ | -------- | ------------ |
| project   | string | yes      | Project name |

### backlog_done

Mark a backlog item as done. Items are stamped with `@done (YY-MM-DD HH:mm)`.

| Parameter | Type   | Required | Description                          |
| --------- | ------ | -------- | ------------------------------------ |
| id        | string | yes      | Backlog item ID (`[#YYYYMMDD-xxxx]`) |

### backlog_reorder

Reorder backlog items. Provide an array of IDs in the desired order.

| Parameter | Type     | Required | Description                   |
| --------- | -------- | -------- | ----------------------------- |
| ids       | string[] | yes      | Item IDs in the desired order |

### backlog_prioritise

Move a single backlog item to a specific position.

| Parameter | Type   | Required | Description               |
| --------- | ------ | -------- | ------------------------- |
| id        | string | yes      | Item ID to move           |
| position  | number | yes      | Target position (1 = top) |

---

## Sessions (2 tools)

### session_create

Create a session note from today's daily entries.

| Parameter | Type   | Required | Description        |
| --------- | ------ | -------- | ------------------ |
| topic     | string | yes      | Session topic/name |

### session_list

List all session notes.

| Parameter | Type   | Required | Description       |
| --------- | ------ | -------- | ----------------- |
| project   | string | no       | Filter by project |
| limit     | number | no       | Max results       |

---

## ADRs (1 tool)

### adr_create

Create a new Architecture Decision Record. Auto-numbered from existing ADRs.

| Parameter | Type   | Required | Description              |
| --------- | ------ | -------- | ------------------------ |
| title     | string | yes      | Decision title           |
| body      | string | no       | Initial markdown content |

---

## Context & Summary (3 tools)

### project_context

Load full project context: overview, recent sessions, and open backlog items.

| Parameter | Type   | Required | Description                            |
| --------- | ------ | -------- | -------------------------------------- |
| project   | string | yes      | Project name                           |
| sessions  | number | no       | Number of recent sessions (default: 3) |

### project_summary

Generate a summary of project activity over a date range.

| Parameter | Type   | Required | Description                    |
| --------- | ------ | -------- | ------------------------------ |
| project   | string | yes      | Project name                   |
| days      | number | no       | Days to look back (default: 7) |

### dashboard

Cross-project dashboard with backlog counts, today's entries, and project status.

No parameters.
