---
name: "Architecture Decision Records"
description: "Capture architectural decisions with context, options, and consequences"
applyTo: "**"
---

# Architecture Decision Records (ADRs)

Use the DevJournal CLI to capture architecture and design decisions as structured ADR notes.

## When to create an ADR

- The user explicitly asks to record a decision.
- A significant technical choice is made during a session: framework selection,
  API design, data model changes, infrastructure decisions, or trade-off
  resolutions.
- Do NOT create an ADR for trivial implementation details or style choices.

## ADR creation procedure

1. **Create the ADR** by running `devjournal adr create` in the terminal:
   - **Title:** The decision title (auto-numbered from existing ADRs)

2. Write the note body with these sections:
   - **Status** -- One of: `proposed`, `accepted`, `deprecated`, `superseded`.
     Include the date.
   - **Context** -- The forces at play, the problem being solved.
   - **Decision Drivers** -- Key factors influencing the choice.
   - **Considered Options** -- At least two options with pros/cons.
   - **Decision** -- The chosen option and rationale.
   - **Consequences** -- Positive, negative, and neutral impacts.
   - **Links** -- Related ADRs, issues, PRs, documentation.

3. **Log to the daily note** by running `devjournal daily append` in the terminal:

   ```text
   - ADR created: [[ADR-NNN <Decision Title>]] -- <one-line summary>
   ```

4. **Link from the session note** if one is active -- mention the ADR in the
   session's Work Log section.

## Superseding an ADR

When a decision is replaced by a new one:

1. **Update the old ADR** by running `devjournal note append` in the terminal:

   ```text
   ## Superseded
   This ADR has been superseded by [[ADR-NNN <New Title>]].
   ```

2. **Create the new ADR** following the standard procedure above, and include
   a link back to the superseded ADR in the Links section.

## Accepting a proposed ADR

When a proposed decision is confirmed, append a status change note with the
date by running `devjournal note append` in the terminal.

## Querying ADRs

- Run `devjournal search adr` in the terminal to find all ADRs.
- Use `devjournal search` or read the file directly to view a specific ADR.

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
