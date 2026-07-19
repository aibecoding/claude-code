---
description: Display the current Claude Code session configuration (plugins, commands, MCP servers, skills, hooks, permissions).
---

Show what is active in the current Claude Code session by reading the following and summarizing clearly:

1. Custom commands: list files in ~/.claude/commands/
2. Enabled plugins: read ~/.claude/settings.json and show `enabledPlugins`
3. MCP servers: read ~/.claude/settings.json for any `mcpServers` entries
4. Permissions (allow/deny rules): from ~/.claude/settings.json `permissions`
5. Skills: list files in ~/.claude/skills/
6. Hooks: check ~/.claude/settings.json for any `hooks` entries

Present the result as a concise summary grouped by category. Skip any category that has nothing configured.
