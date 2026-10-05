# Tool Reference

All CLI commands provided by the DevJournal binary. Run them directly in
the terminal or let the AI invoke them via shell commands during a
Copilot Chat session.

---

## Core: Note Management (5 commands)

### note create

Create a new note in the journal.

```bash
devjournal note create "title" tag1 tag2 --body "text"
```

| Parameter | Type     | Required | Description                                |
| --------- | -------- | -------- | ------------------------------------------ |
| title     | string   | yes      | Note title (used as filename)              |
| tags      | string[] | no       | Tags to apply (e.g. `debug`, `typescript`) |
| --body    | string   | no       | Initial markdown content                   |

### note read

Read the full contents of a note.

```bash
devjournal note read "path"
```

### note append

Append content to the end of a note.

```bash
devjournal note append "path" --content "text"
```

### note prepend

Prepend content after the frontmatter of a note.

```bash
devjournal note prepend "path" --content "text"
```

### search

Full-text search across the journal.

```bash
devjournal search "query"
```

---

## Daily Notes (3 commands)

### daily read

Read today's daily note contents. Creates the daily note if it doesn't exist.

```bash
devjournal daily read
```

### daily append

Append content to today's daily note. Creates the daily note if it doesn't exist.
Each entry is automatically timestamped in HH:MM format -- do not prepend
a timestamp manually.

```bash
devjournal daily append --content "text"
```

### daily prepend

Prepend content after the frontmatter of today's daily note.

```bash
devjournal daily prepend --content "text"
```

---

## Task Management (1 command)

### backlog toggle

Toggle a task's completion status within a note. Use this for checkboxes
inside regular notes (review findings, debug hypotheses). For backlog items,
always use `devjournal backlog done` instead.

```bash
devjournal backlog toggle --path "path" --line 42
```

---

## Project Management (7 commands)

### project list

List all projects in the journal.

```bash
devjournal project list
```

### project overview

Read a project's overview metadata.

```bash
devjournal project overview
```

> **Note:** Project creation is done via `devjournal init --project <name>`.
> See the setup guide for details.

### backlog add

Add an item to a project's backlog. Items get a deterministic ID in the
format `[#YYYYMMDD-xxxx]`.

```bash
devjournal backlog add "text" --priority high
```

### backlog list --all

Read a project's backlog (all items, open and done).

```bash
devjournal backlog list --all
```

### backlog list

List only open (unchecked) backlog items.

```bash
devjournal backlog list
```

### backlog done

Mark a backlog item as done. Items are stamped with `@done (YY-MM-DD HH:mm)`.

```bash
devjournal backlog done "[#20261003-0001]"
```

### backlog reorder

Reorder backlog items. Provide an array of IDs in the desired order.

```bash
devjournal backlog reorder "id1" "id2" "id3"
```

### backlog prioritise

Move a single backlog item to a specific position.

```bash
devjournal backlog prioritise "id" 1
```

---

## Sessions (2 commands)

### session create

Create a session note from today's daily entries.

```bash
devjournal session create "topic"
```

### session list

List all session notes.

```bash
devjournal session list
```

---

## ADRs (1 command)

### adr create

Create a new Architecture Decision Record. Auto-numbered from existing ADRs.

```bash
devjournal adr create "title" --body "text"
```

---

## Context & Summary (3 commands)

### project overview (context loading)

Load full project context by running multiple CLI commands:

```bash
devjournal project overview
devjournal backlog list
devjournal session list
```

### project summary

Generate a summary of project activity over a date range.

```bash
devjournal project summary --days 7
```

### dashboard

Cross-project dashboard with backlog counts, today's entries, and project status.

```bash
devjournal dashboard
```
