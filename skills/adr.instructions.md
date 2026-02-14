---
name: 'Architecture Decision Records'
description: 'Capture architectural decisions with context, options, and consequences'
applyTo: '**'
---

# Architecture Decision Records (ADRs)

You have access to MCP tools that interact with an Obsidian vault.
Use them to capture architecture and design decisions as structured ADR notes.

## When to create an ADR

- The user explicitly asks to record a decision.
- A significant technical choice is made during a session: framework selection,
  API design, data model changes, infrastructure decisions, or trade-off
  resolutions.
- Do NOT create an ADR for trivial implementation details or style choices.

## ADR creation procedure

1. **Determine the next ADR number.** Search for existing ADRs via
   `search_vault` with query `tag:#adr` or `list_files` filtering to the
   ADR folder. Find the highest existing ADR number and increment by one.

2. **Create the note** via `create_note`:
   - **Name:** `ADR-<NNN> <Decision Title>`

3. Write the note body with these sections:
   - **Status** -- One of: `proposed`, `accepted`, `deprecated`, `superseded`.
     Include the date.
   - **Context** -- The forces at play, the problem being solved.
   - **Decision Drivers** -- Key factors influencing the choice.
   - **Considered Options** -- At least two options with pros/cons.
   - **Decision** -- The chosen option and rationale.
   - **Consequences** -- Positive, negative, and neutral impacts.
   - **Links** -- Related ADRs, issues, PRs, documentation.

4. **Set frontmatter** via `set_property`:
   - `adr` (number) -- the ADR number
   - `title` (text) -- the decision title
   - `date` (date) -- today's date in YYYY-MM-DD format
   - `status` (text) -- initial status, typically `proposed`
   - `deciders` (text) -- who is involved in the decision
   - `tags` (list) -- include `adr` and relevant domain tags

5. **Log to the daily note** via `daily_append`:
   ```
   - ADR created: [[ADR-<NNN> <Decision Title>]] -- <one-line summary>
   ```

6. **Link from the session note** if one is active -- mention the ADR in the
   session's Work Log section.

## Superseding an ADR

When a decision is replaced by a new one:

1. **Update the old ADR** via `set_property`:
   - Set `status` to `superseded`
2. **Append a supersession note** to the old ADR via `append_to_note`:
   ```
   ## Superseded
   This ADR has been superseded by [[ADR-<NNN> <New Title>]].
   ```
3. **Create the new ADR** following the standard procedure above, and include
   a link back to the superseded ADR in the Links section.

## Accepting a proposed ADR

When a proposed decision is confirmed:
1. Set `status` to `accepted` via `set_property`.
2. Append a status change note with the date via `append_to_note`.

## Querying ADRs

- To list all ADRs by status, use `search_vault` with `tag:#adr` and filter
  by the `status` property.
- When `query_base` is available, query the ADRs base for structured views.

## Formatting rules

- ADR numbers are zero-padded to 3 digits: `ADR-001`, `ADR-012`.
- No emojis.
- Use plain, precise language. Avoid hedging.
- Each section should be substantive -- no empty placeholder sections.
- Cross-link related ADRs using `[[ADR-NNN]]` wiki links.

## What NOT to record as an ADR

- Implementation details that can be changed without impact.
- Style or formatting preferences.
- Temporary workarounds (use a debug log instead).
