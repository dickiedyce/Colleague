# Setup Guide

## Prerequisites

| Requirement | Version    | Notes                               |
| ----------- | ---------- | ----------------------------------- |
| Zig         | 0.13+      | For building DevJournal from source |
| VS Code     | Latest     | With GitHub Copilot extension       |
| Copilot     | Agent mode | MCP tool support required           |

## Step 1: Build DevJournal

```bash
git clone https://github.com/dickiedyce/DevJournal
cd DevJournal
zig build install-local
```

Verify it works: `which devjournal` should return a path.

## Step 2: Initialise a journal

In your code repository, run:

```bash
cd ~/Documents/GitHub/MyProject
devjournal init --project MyProject
```

This creates a `journal/` directory in the current working directory with:

- `overview.md` -- project metadata
- `backlog.md` -- task list
- `daily/` -- daily notes directory
- `sessions/` -- session notes directory
- `adr/` -- Architecture Decision Records directory
- `notes/` -- generic tagged notes directory

You can also set optional metadata during init:

```bash
devjournal init --project MyProject --description "One-liner" --repo owner/repo --tech "TypeScript, React"
```

### Optional: Relocate the journal into an Obsidian vault

If you use Obsidian for visual browsing, you can move the journal into
your vault while DevJournal continues to read and write to it:

```bash
devjournal relocate /path/to/obsidian-vault/MyProject/journal
```

After relocation, all `devjournal` commands (and MCP tools) read from and
write to the vault path. The journal stays plain markdown -- Obsidian is
purely a viewer.

## Step 3: Configure the MCP server

### User-level configuration (recommended)

Create or edit `~/Library/Application Support/Code/User/mcp.json` (macOS):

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

### Workspace-level configuration

Alternatively, create `.vscode/mcp.json` in your project:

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

## Step 4: Install the standing instruction

```bash
cp instructions/colleague.instructions.md \
   ~/Library/Application\ Support/Code/User/prompts/
```

On other platforms:

- **Linux:** `~/.config/Code/User/prompts/`
- **Windows:** `%APPDATA%\Code\User\prompts\`

## Step 5: Install workflow prompts (optional)

```bash
cp prompts/*.prompt.md \
   ~/Library/Application\ Support/Code/User/prompts/
```

Or install selectively -- only the prompts you plan to use.

## Step 6: Install skill files (optional)

For individual skills:

```bash
cp skills/session-journal.instructions.md \
   ~/Library/Application\ Support/Code/User/prompts/
```

Note: The standing instruction (`colleague.instructions.md`) already
includes the core behaviour of all skills. Installing individual skill
files is only needed if you want the standalone versions (e.g., for a
workspace that doesn't use the full Colleague workflow).

## Verification

1. **DevJournal binary:** `which devjournal` should return a path.
2. **MCP server:** In Copilot Chat, the tools should appear as
   `devjournal_*` (e.g., `devjournal_project_list`).
3. **Standing instruction:** Start a new Chat conversation and begin
   working on a task. The AI should call `devjournal_project_context` and
   `devjournal_daily_append` automatically.
4. **Workflow prompt:** Type `/start-project` or similar in Chat to verify
   prompt files load correctly.

## Troubleshooting

| Problem                         | Solution                                                          |
| ------------------------------- | ----------------------------------------------------------------- |
| Tools not appearing             | Check `mcp.json` path is correct; restart VS Code                 |
| "devjournal: command not found" | Run `zig build install-local` in the DevJournal repo              |
| "No project context found"      | Run `devjournal init --project <name>` in the workspace           |
| Journal not at expected path    | Run `devjournal relocate <path>` to point at the correct location |
| Instruction not activating      | Check `applyTo: '**'` is present in frontmatter                   |
