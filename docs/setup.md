# Setup Guide

## Prerequisites

| Requirement | Version | Notes |
|-------------|---------|-------|
| Obsidian | 1.12+ | Catalyst licence required for CLI |
| Node.js | 18+ | For running the MCP server |
| VS Code | Latest | With GitHub Copilot extension |
| Copilot | Agent mode | MCP tool support required |

## Step 1: Install Obsidian CLI

1. Open Obsidian Settings.
2. Navigate to **General > Command line interface**.
3. Enable the CLI.
4. Verify it works: `obsidian --help` in your terminal.

## Step 2: Build the MCP server

```bash
git clone https://github.com/dickiedyce/obsidian-ts-mcp
cd obsidian-ts-mcp
npm install
npm run build
npm test  # verify all tests pass
```

## Step 3: Create an Obsidian vault (if needed)

Create a new vault in Obsidian named "Code Journal" (or any name).
The vault should have a `Daily Notes/` folder configured:

1. Enable the **Daily Notes** core plugin in Obsidian.
2. Set the daily note folder to `Daily Notes`.
3. Set the date format to `YYYY-MM-DD`.

Optionally, install the vault template from
[Obsidian-Skills](https://github.com/dickiedyce/obsidian-skills) to get
Templates and Base query views.

## Step 4: Configure the MCP server

### User-level configuration (recommended)

Create or edit `~/Library/Application Support/Code/User/mcp.json` (macOS):

```json
{
  "servers": {
    "codeJournal": {
      "type": "stdio",
      "command": "node",
      "args": ["/absolute/path/to/obsidian-ts-mcp/dist/server.js"],
      "env": {
        "OBSIDIAN_VAULT": "Code Journal",
        "OBSIDIAN_VAULT_PATH": "/absolute/path/to/vault"
      }
    }
  }
}
```

Replace `/absolute/path/to/obsidian-ts-mcp` with the actual path.
`OBSIDIAN_VAULT_PATH` is optional; if unset, the path is resolved via the CLI.

### Workspace-level configuration

Alternatively, create `.vscode/mcp.json` in your project:

```json
{
  "servers": {
    "codeJournal": {
      "type": "stdio",
      "command": "node",
      "args": ["${userHome}/path/to/obsidian-ts-mcp/dist/server.js"],
      "env": {
        "OBSIDIAN_VAULT": "Code Journal"
      }
    }
  }
}
```

### Multi-vault configuration

To use multiple vaults, add separate server entries:

```json
{
  "servers": {
    "codeJournal": {
      "type": "stdio",
      "command": "node",
      "args": ["/path/to/dist/server.js"],
      "env": { "OBSIDIAN_VAULT": "Code Journal" }
    },
    "personalNotes": {
      "type": "stdio",
      "command": "node",
      "args": ["/path/to/dist/server.js"],
      "env": { "OBSIDIAN_VAULT": "Personal Notes" }
    }
  }
}
```

## Step 5: Install the standing instruction

```bash
cp instructions/colleague.instructions.md \
   ~/Library/Application\ Support/Code/User/prompts/
```

On other platforms:
- **Linux:** `~/.config/Code/User/prompts/`
- **Windows:** `%APPDATA%\Code\User\prompts\`

## Step 6: Install workflow prompts (optional)

```bash
cp prompts/*.prompt.md \
   ~/Library/Application\ Support/Code/User/prompts/
```

Or install selectively -- only the prompts you plan to use.

## Step 7: Install skill files (optional)

For individual skills:

```bash
cp skills/session-journal.instructions.md \
   ~/Library/Application\ Support/Code/User/prompts/
```

Note: The standing instruction (`colleague.instructions.md`) already
includes the core behaviour of all skills.  Installing individual skill
files is only needed if you want the standalone versions (e.g., for a
workspace that doesn't use the full Colleague workflow).

## Verification

1. **Obsidian running:** `pgrep -x Obsidian` should return a PID.
2. **MCP server:** In Copilot Chat, the tools should appear as
   `mcp_codejournal_*` (e.g., `mcp_codejournal_project_list`).
3. **Standing instruction:** Start a new Chat conversation and begin
   working on a task.  The AI should call `project_context` and
   `daily_append` automatically.
4. **Workflow prompt:** Type `/start-project` or similar in Chat to verify
   prompt files load correctly.

## Troubleshooting

| Problem | Solution |
|---------|----------|
| Tools not appearing | Check `mcp.json` path is correct; restart VS Code |
| "Obsidian CLI error" | Ensure Obsidian is running and CLI is enabled |
| "Command timed out" | Obsidian may be busy; try again |
| "Vault not found" | Verify `OBSIDIAN_VAULT` matches the vault name exactly |
| Instruction not activating | Check `applyTo: '**'` is present in frontmatter |
