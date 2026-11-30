---
description: Suggest a commit message for the currently staged changes
allowed-tools: Bash(git diff:*), Bash(git status:*)
---

## Staged changes

Files:
!`git diff --staged --stat`

Diff:
!`git diff --staged`

## Task

Suggest exactly one commit message for the staged changes above.

Rules:
- First line: a short summary in the imperative mood ("Add", "Fix", "Update"), at most 50 characters, no trailing period.
- If the changes are small (one simple change), output only the summary line.
- If the changes are bigger (several files or several distinct changes), add a blank line after the summary, then 2–5 short bullet points ("- ...") explaining what changed and why.
- Base the message only on the staged diff. If nothing is staged, say so and suggest `git add` instead of inventing a message.

Output the message in a single fenced code block and nothing else.

Do NOT run `git commit` or any other command that changes the repository. Only suggest the message.
