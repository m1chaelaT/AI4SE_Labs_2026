# Task 6 – Conversation with Claude Code (subagents)

*This is a manual copy of the chat from the Claude desktop app, because `/export` was not available for this session ("export isn't available for this session").*

I first created a custom subagent `task-summarizer` in `.claude/agents/task-summarizer.md` (model: haiku, tools: Read only). Then I opened a new session in `Week_08_Dissecting` and had the following conversation.

---

**Me:**

Use the task-summarizer subagent to summarize all Task_N.md files in the Assignments folder. Run at most 5 subagents in parallel, then combine their answers into one short overview table.

**Claude Code:**

Nine files, so two batches: 5 then 4.

I've started the first 5 task-summarizer subagents (Tasks 1–5). Once they finish, I'll start the last 4 (Tasks 6–9), so no more than 5 run at the same time. Then I'll put all 9 summaries into one table.

Task 3 is done. I'm still waiting on Tasks 1, 2, 4 and 5 before I start the second batch.

Tasks 1–4 are done and Task 5 is still running. That leaves room for 4 more subagents, so I'm starting Tasks 6–9 now. That makes 5 running at once.

Tasks 1–5 are summarized. The subagents for Tasks 6–9 are still running, and I'll build the table once they report back.

Tasks 7 and 9 are done too. I'm still waiting on Task 6 and Task 8.

The task-summarizer subagent read all 9 assignment files, with no more than 5 running at once (Tasks 1–5 first, then 6–9).

| Task | What to do | What to submit | Points |
|---|---|---|---|
| 1 | Look at the assistant's system prompt setup and change it (a small edit is enough) | Screenshot of the edit with the changed text highlighted | 0.5 |
| 2 | Make a custom slash command for a prompt you use often | Screenshot of yourself creating or editing it | 0.5 |
| 3 | Find out how the assistant creates AGENTS.md (a built-in command or a plain prompt) and create one for the repo | The AGENTS.md files plus a very short note on how you made them | 0.5 |
| 4 | Create a new profile or mode and change its settings (system prompt, model, temperature) | Screenshot of yourself editing the profile | 0.5 |
| 5 | Make a simple skill and put it in the folder the assistant expects | The skill, placed correctly in the repo | 0.5 |
| 6 | Get the assistant to start subagents for a simple task | A text copy of the conversation with the subagent | 0.5 |
| 7 | Build a simple local MCP server with one tool and have the assistant call that tool once | The MCP server and tool files | 0.5 |
| 8 | Add a simple rule to the repo (e.g. new files say which agent and model made them) and check that the assistant follows it | The rule file plus a conversation showing it was followed | 0.5 |
| 9 | Find the config files that hold your changes from the earlier tasks and black out keys and other secrets | The redacted config files, matching your screenshots | 1.0 |

Total: 5.0 points. Every task has the same fallback: if the assistant can't do it, submit a very short text naming the assistant, why it probably can't, and similar features it does have. Keep everything from Tasks 1–8 in place, because Task 9 submits it.

This conversation with the subagents could also count as your output for Task 6.

No files were changed.
