# Task 8

I created a rule in `Week_08_Dissecting/.claude/rules/file-header.md`. Claude Code automatically loads all markdown files from the `.claude/rules/` folder. The rule says that whenever Claude creates a new file, it has to add a comment at the top with the agent and model that created it.

To test it, I started a new session and asked Claude Code to create a small Python script, without mentioning the rule. It created `demo/hello.py` with `# Created by Claude Code (model: Claude Opus 5.5)` as the first line and said it did so because of the file-header rule. The conversation is in `conversation.md` and in the screenshot below.

![Claude Code following the rule](screenshot.png)
