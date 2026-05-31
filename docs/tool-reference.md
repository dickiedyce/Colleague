# Tool Reference

All 41 MCP tools exposed by the Obsidian-TS-MCP server. Tools are
invoked by the AI via the MCP protocol; in VS Code Copilot they appear with
the prefix `mcp_codejournal_` (based on the server name in `mcp.json`).

---

## Core: Note Management (8 tools)

### create_note

Create a new note in the vault.

| Parameter | Type    | Required | Description                                           |
| --------- | ------- | -------- | ----------------------------------------------------- |
| name      | string  | yes      | Note name (without .md extension)                     |
| content   | string  | no       | Initial markdown content                              |
| template  | string  | no       | Template name to use                                  |
| path      | string  | no       | Exact path from vault root for subdirectory placement |
| overwrite | boolean | no       | Overwrite if exists                                   |

### read_note

Read the full contents of a note.

| Parameter | Type   | Required | Description                              |
| --------- | ------ | -------- | ---------------------------------------- |
| file      | string | no       | Note name (resolved like internal links) |
| path      | string | no       | Exact path from vault root               |

Provide at least one of `file` or `path`.

### append_to_note

Append content to the end of a note.

| Parameter | Type   | Required | Description                |
| --------- | ------ | -------- | -------------------------- |
| file      | string | no       | Note name                  |
| path      | string | no       | Exact path from vault root |
| content   | string | yes      | Content to append          |

### prepend_to_note

Prepend content after the frontmatter of a note.

| Parameter | Type   | Required | Description                |
| --------- | ------ | -------- | -------------------------- |
| file      | string | no       | Note name                  |
| path      | string | no       | Exact path from vault root |
| content   | string | yes      | Content to prepend         |

### search_vault

Search the vault for text using Obsidian search syntax.

| Parameter | Type   | Required | Description                      |
| --------- | ------ | -------- | -------------------------------- |
| query     | string | yes      | Search query                     |
| path      | string | no       | Limit to folder path             |
| limit     | number | no       | Max results                      |
| format    | string | no       | `text` or `json` (default: json) |

### str_replace_in_note

Replace an exact string in a note with a new string. The old string must
appear exactly once in the note. Use this for precise, targeted edits to
note content.

| Parameter | Type   | Required | Description                                 |
| --------- | ------ | -------- | ------------------------------------------- |
| file      | string | no       | Note name to edit                           |
| path      | string | no       | Exact path from vault root                  |
| old_str   | string | yes      | The exact string to find (must appear once) |
| new_str   | string | yes      | The replacement string                      |

### daily_note

Get today's daily note path, creating if needed.

No parameters.

### daily_append

Append content to today's daily note.

| Parameter | Type   | Required | Description       |
| --------- | ------ | -------- | ----------------- |
| content   | string | yes      | Content to append |

---

## Discovery & Context (5 tools)

### get_vault_info

Get vault metadata.

| Parameter | Type   | Required | Description                                   |
| --------- | ------ | -------- | --------------------------------------------- |
| info      | string | no       | `name`, `path`, `files`, `folders`, or `size` |

### list_files

List files in the vault.

| Parameter | Type    | Required | Description         |
| --------- | ------- | -------- | ------------------- |
| folder    | string  | no       | Filter to folder    |
| ext       | string  | no       | Filter by extension |
| total     | boolean | no       | Return count only   |

### get_tags

List all tags with occurrence counts.

| Parameter | Type   | Required | Description       |
| --------- | ------ | -------- | ----------------- |
| sort      | string | no       | `name` or `count` |

### get_backlinks

List notes that link to a given note (incoming links).

| Parameter | Type   | Required | Description |
| --------- | ------ | -------- | ----------- |
| file      | string | no       | Note name   |
| path      | string | no       | Exact path  |

### get_outline

Get the heading structure of a note.

| Parameter | Type   | Required | Description    |
| --------- | ------ | -------- | -------------- |
| file      | string | no       | Note name      |
| path      | string | no       | Exact path     |
| format    | string | no       | `tree` or `md` |

---

## Properties / Metadata (4 tools)

### set_property

Set a frontmatter property.

| Parameter | Type   | Required | Description                                              |
| --------- | ------ | -------- | -------------------------------------------------------- |
| name      | string | yes      | Property name                                            |
| value     | string | yes      | Property value                                           |
| type      | string | no       | `text`, `list`, `number`, `checkbox`, `date`, `datetime` |
| file      | string | no       | Note name                                                |
| path      | string | no       | Exact path                                               |

### read_property

Read a frontmatter property value.

| Parameter | Type   | Required | Description   |
| --------- | ------ | -------- | ------------- |
| name      | string | yes      | Property name |
| file      | string | no       | Note name     |
| path      | string | no       | Exact path    |

### list_properties

List all frontmatter properties.

| Parameter | Type   | Required | Description                     |
| --------- | ------ | -------- | ------------------------------- |
| file      | string | no       | Note name (omit for vault-wide) |
| path      | string | no       | Exact path                      |
| sort      | string | no       | `name` or `count`               |

### remove_property

Remove a frontmatter property.

| Parameter | Type   | Required | Description   |
| --------- | ------ | -------- | ------------- |
| name      | string | yes      | Property name |
| file      | string | no       | Note name     |
| path      | string | no       | Exact path    |

---

## Tasks (2 tools)

### list_tasks

List tasks from notes.

| Parameter | Type    | Required | Description                     |
| --------- | ------- | -------- | ------------------------------- |
| file      | string  | no       | Filter to note                  |
| path      | string  | no       | Filter by path                  |
| all       | boolean | no       | All tasks in vault              |
| daily     | boolean | no       | Tasks from daily note           |
| done      | boolean | no       | Completed only                  |
| todo      | boolean | no       | Incomplete only                 |
| verbose   | boolean | no       | Group by file with line numbers |

### toggle_task

Toggle a task's completion status.

| Parameter | Type   | Required | Description                |
| --------- | ------ | -------- | -------------------------- |
| ref       | string | no       | Task reference `path:line` |
| file      | string | no       | Note name                  |
| line      | number | no       | Line number                |

---

## Daily Notes -- Extended (2 tools)

### daily_read

Read today's daily note contents.

No parameters.

### daily_prepend

Prepend content after frontmatter of today's daily note.

| Parameter | Type   | Required | Description        |
| --------- | ------ | -------- | ------------------ |
| content   | string | yes      | Content to prepend |

---

## Templates (2 tools)

### list_templates

List available templates.

| Parameter | Type    | Required | Description       |
| --------- | ------- | -------- | ----------------- |
| total     | boolean | no       | Return count only |

### read_template

Read a template's contents.

| Parameter | Type    | Required | Description       |
| --------- | ------- | -------- | ----------------- |
| name      | string  | yes      | Template name     |
| resolve   | boolean | no       | Resolve variables |

---

## Links (1 tool)

### get_links

List outgoing links from a note.

| Parameter | Type   | Required | Description |
| --------- | ------ | -------- | ----------- |
| file      | string | no       | Note name   |
| path      | string | no       | Exact path  |

---

## Tags -- Extended (1 tool)

### get_tag_info

Get detailed tag information.

| Parameter | Type    | Required | Description                  |
| --------- | ------- | -------- | ---------------------------- |
| tag       | string  | yes      | Tag name (with or without #) |
| verbose   | boolean | no       | Include file list            |

---

## File Management (1 tool)

### move_file

Move or rename a file (updates all links).

| Parameter | Type   | Required | Description  |
| --------- | ------ | -------- | ------------ |
| from      | string | yes      | Current path |
| to        | string | yes      | New path     |

---

## Bases (1 tool)

### query_base

Query an Obsidian Base for structured results.

| Parameter | Type   | Required | Description                         |
| --------- | ------ | -------- | ----------------------------------- |
| base      | string | yes      | Base file name or path              |
| view      | string | no       | View name                           |
| format    | string | no       | `json`, `csv`, `tsv`, `md`, `paths` |
| limit     | number | no       | Max results                         |

---

## Project Management (11 tools)

### backlog_add

Add an item to a project's backlog.

| Parameter | Type   | Required | Description                |
| --------- | ------ | -------- | -------------------------- |
| project   | string | yes      | Project name               |
| item      | string | yes      | Item description           |
| priority  | string | no       | `high`, `medium`, or `low` |

### backlog_read

Read a project's backlog.

| Parameter | Type   | Required | Description  |
| --------- | ------ | -------- | ------------ |
| project   | string | yes      | Project name |

### backlog_open

List open (unchecked) backlog items in a compact ID-based format.
Automatically assigns `[#N]` IDs to items that lack one so subsequent
operations can target entries reliably.

| Parameter  | Type    | Required | Description                                     |
| ---------- | ------- | -------- | ----------------------------------------------- |
| project    | string  | yes      | Project name                                    |
| ensure_ids | boolean | no       | Assign IDs to items without one (default: true) |

### backlog_done

Mark a backlog item as done. Prefer matching by unique `id` (from `[#N]`
markers) over `item` substring matching — IDs survive text edits.

| Parameter | Type   | Required | Description                        |
| --------- | ------ | -------- | ---------------------------------- |
| project   | string | yes      | Project name                       |
| id        | number | no       | Unique backlog item ID (preferred) |
| item      | string | no       | Fallback: substring to match       |

### backlog_done_bulk

Mark multiple backlog items as done in a single call. Prefer `ids` over
`items`. Returns the count of items marked done.

| Parameter | Type     | Required | Description                             |
| --------- | -------- | -------- | --------------------------------------- |
| project   | string   | yes      | Project name                            |
| ids       | number[] | no       | Preferred: item IDs from `[#N]` markers |
| items     | string[] | no       | Fallback: substrings to match           |

### backlog_archive

Sweep all done items from the active backlog into an `## Archive` section
at the bottom of the file. Keeps the active backlog clean. Safe to call
repeatedly — already-archived items stay in the archive section. Returns
the count of items archived.

| Parameter | Type   | Required | Description  |
| --------- | ------ | -------- | ------------ |
| project   | string | yes      | Project name |

### project_list

List all projects.

No parameters.

### project_overview

Read a project's overview.

| Parameter | Type   | Required | Description  |
| --------- | ------ | -------- | ------------ |
| project   | string | yes      | Project name |

### project_create

Create a new project with overview and backlog.

| Parameter   | Type   | Required | Description                |
| ----------- | ------ | -------- | -------------------------- |
| project     | string | yes      | Project name               |
| description | string | yes      | One-line description       |
| repo        | string | no       | Repository URL             |
| tech        | string | no       | Comma-separated tech stack |

---

## Project Context & Summaries (3 tools)

### project_context

Load full project context in a single call.

| Parameter | Type   | Required | Description                             |
| --------- | ------ | -------- | --------------------------------------- |
| project   | string | yes      | Project name                            |
| sessions  | number | no       | Recent sessions to include (default: 3) |

Returns: overview + open backlog items + recent session notes.

### project_summary

Summarise project activity over a date range.

| Parameter | Type   | Required | Description                    |
| --------- | ------ | -------- | ------------------------------ |
| project   | string | yes      | Project name                   |
| days      | number | no       | Days to look back (default: 7) |

Returns: session count, completed/open items, session content.

### project_dashboard

Cross-project dashboard.

| Parameter | Type   | Required | Description                  |
| --------- | ------ | -------- | ---------------------------- |
| format    | string | no       | `json` or `md` (default: md) |

Returns: all projects with status, last activity, backlog count, session count.

### backlog_prioritise

Reorder a backlog item to a specific position. Prefer matching by unique
`id` (from `[#N]` markers) over `item` substring matching — IDs survive
text edits.

| Parameter | Type   | Required | Description                        |
| --------- | ------ | -------- | ---------------------------------- |
| project   | string | yes      | Project name                       |
| id        | number | no       | Unique backlog item ID (preferred) |
| item      | string | no       | Fallback: substring to match       |
| position  | number | yes      | Target position (1 = top)          |

### backlog_reorder

Reorder multiple backlog items in one call. Prefer matching by `ids`
(from `[#N]` markers) over `items` substring matching — IDs survive
text edits. Matched items are moved to the top in the given order;
unmatched items retain their relative position below.

| Parameter | Type     | Required | Description                           |
| --------- | -------- | -------- | ------------------------------------- |
| project   | string   | yes      | Project name                          |
| ids       | number[] | no       | Preferred: item IDs in desired order  |
| items     | string[] | no       | Fallback: substrings in desired order |
