---
name: "Start Project"
description: "Interactive setup for a new project in the DevJournal journal"
---

# Start Project

Set up a new project in the DevJournal CLI journal with full scaffolding.

## Procedure

1. **Gather information.** Ask the user for:
   - Project name (required)
   - One-line description (required)
   - Repository URL (optional)
   - Tech stack as comma-separated list (optional)

2. **Ask about Obsidian vault.** Ask the user:
   - Do they use Obsidian for notes? If yes:
     - What is the path to their Obsidian vault? (common locations:
       `~/Documents/Obsidian`, `~/Library/Mobile Documents/iCloud~md~obsidian/Documents/...`)
     - Should the project live under a `Projects/` subfolder in the vault?
       (Default: yes)
   - If they don't use Obsidian, skip this step.

3. **Create the project** by running in the terminal:

   ```bash
   devjournal init --project <name> --description "<desc>" --repo <owner/repo> --tech "<comma,list>"
   ```

   Omit `--repo` and `--tech` if not provided.

4. **Relocate to Obsidian vault** (if the user uses one). Move the journal
   folder into the vault and update `.devjournal.toml`:

   ```bash
   # Move journal into the vault
   mv journal/ "<vault-path>/Projects/<name>/"
   # Update config to point to the new location
   # Edit .devjournal.toml: journal = "<vault-path>/Projects/<name>"
   ```

   Then run `devjournal daily show` to verify the relocation worked.
   Remove the now-empty local `journal/` directory if it remains.

5. **Seed the backlog.** Ask the user if they have initial tasks to add.
   For each item, run `devjournal backlog add` in the terminal.

   Remind the user that this project follows TDD by default: tests
   first, then implementation. Mention this so initial tasks can be
   framed as testable outcomes.

6. **Create the first session note** by running `devjournal session create`
   in the terminal:
   - **Topic:** `Project Setup`
   - This automatically captures today's daily entries as the session log.

7. **Log to the daily note** via `devjournal daily append`:

   ```text
   ## <Project> -- Project Setup
   - Created project: <Project>
   - Initial backlog: <count> items
   - Session note: [[YYYY-MM-DD Project Setup]]
   ```

8. **Confirm completion** to the user with a summary of what was created.
