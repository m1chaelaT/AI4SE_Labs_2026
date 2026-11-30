# Task 2

I created a custom slash command `/commit-msg` in Claude Code. It is a markdown file in `Week_08_Dissecting/.claude/commands/commit-msg.md`, so it only works in this folder.

When I run it, it loads the staged changes (`git diff --staged`) and suggests one commit message for them – a short summary line and, for bigger changes, a few bullet points. It only suggests the message and does not run `git commit` itself.

![/commit-msg slash command](Screenshot.png)
