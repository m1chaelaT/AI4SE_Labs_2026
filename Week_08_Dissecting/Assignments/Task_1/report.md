# Task 1

I use Claude Code as my coding assistant.

As far as I found out, Claude Code does not let you edit its default system prompt directly. The default prompt is built in, and the documentation only offers ways to add to it (output styles, `--append-system-prompt`) or replace it completely (`--system-prompt`), but not to change the default text itself. With the `/context` command I can only see how many tokens the system prompt takes, but not the text itself.

Alternatives in Claude Code, that are similar:

- **Output styles** – a markdown file in `.claude/output-styles/` that gets added to the system prompt. If you set `keep-coding-instructions: true`, the default instructions stay and your text is just added to them.
- **`--system-prompt`** – replaces the whole system prompt, only for one session.
- **`CLAUDE.md`** – a file with instructions that is loaded in every session. It is not really part of the system prompt.

I chose to make my own output style called `Week8` in the assignment folder (`Week_08_Dissecting/.claude/output-styles/week8.md`) with `keep-coding-instructions: true`, so the original prompt stays and only my small change is added. I set it only for this folder (in `.claude/settings.local.json`), so it does not affect my other projects.

I added two instructions to the style:

1. When Claude edits code, it should end the answer with a short list of the files it changed.
2. Comments in the code should be short and only where they are really needed. By default Claude sometimes adds too much annecesary, which I then have to delete.

## Sources

[1] Claude Code Docs – Output styles: https://code.claude.com/docs/en/output-styles
[2] Claude Code Docs – Modifying system prompts (Agent SDK): https://code.claude.com/docs/en/agent-sdk/modifying-system-prompts
