# Task 9

Claude Code does not keep all settings in one file. The changes from the previous tasks are stored in several files in the `Week_08_Dissecting` folder, so they only apply to this folder. Copies of all of them are in the `config/` folder next to this report (with the same folder structure):

| Task | File | What it contains |
|---|---|---|
| 1 | `.claude/output-styles/week8.md` | custom output style `Week8` |
| 1 | `.claude/settings.local.json` | turns on the `Week8` output style for this folder |
| 2 | `.claude/commands/commit-msg.md` | `/commit-msg` slash command |
| 3 | `CLAUDE.md` | project memory file created with `/init` |
| 5 | `.claude/skills/slovak-translator/SKILL.md` | `slovak-translator` skill |
| 6 | `.claude/agents/task-summarizer.md` | `task-summarizer` subagent (haiku, read only) |
| 7 | `.mcp.json` | registers the `word-counter` MCP server (`mcp/word_counter_server.py`) |
| 8 | `.claude/rules/file-header.md` | rule to mark new files with agent and model |

Task 4 has no config file, because Claude Code does not support custom profiles.

None of these files contain an API key or other sensitive data, so nothing had to be censored. My login is stored by the Claude desktop app itself, not in the project files.
