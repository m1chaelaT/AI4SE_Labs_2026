# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## What this folder is

Week 8 of the AI4SE Labs 2026 course ("Dissecting your coding assistant"). It is not a software project: there is no build, lint or test step. The work is to configure Claude Code features and document each one in a short Markdown report. The git repository root is the parent folder `AI4SE_Labs_2026/` (one folder per week). This folder is `Week_08_Dissecting/`.

The student is expected to do much of the work themself (see `Assignments/readme.md`). Help with the configuration and reports, but do not fill in tasks that were not asked for.

## Layout

- `Assignments/Task_N/Task_N.md`: the assignment text. Treat it as read-only.
- `Assignments/Task_N/report.md` (+ screenshots): the student's submission for that task. Reports are short, first-person, plain English, and cite Claude Code docs under a `## Sources` heading when used.
- `.claude/`: the Claude Code configuration that the tasks build up. **Everything here must stay in place until the assignment ends**, because Task 9 submits it (with secrets redacted):
  - `output-styles/week8.md`: custom output style (Task 1), enabled in `settings.local.json`.
  - `commands/commit-msg.md`: `/commit-msg` slash command (Task 2). It only suggests a message for staged changes and never commits.

Where later tasks place their files (all scoped to this folder, not the repo root or `~/.claude`):
- Task 3 (agent memory file): Claude Code uses `CLAUDE.md` rather than `AGENTS.md`.
- Task 5 (skill): `.claude/skills/<name>/SKILL.md`.
- Task 7 (MCP server): project-scoped servers go in `.mcp.json`.
- Task 8 (rule): `CLAUDE.md` or `.claude/rules/`.

## Conventions

- Active output style `Week8`: when you edit files, end the answer with a short list of the files changed, and keep code comments short and rare.
- Environment: Windows, PowerShell as the main shell.
