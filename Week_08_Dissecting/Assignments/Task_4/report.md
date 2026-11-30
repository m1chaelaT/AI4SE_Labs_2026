# Task 4

I use Claude Code, and as far as I found out, it does not support creating custom profiles or modes where you group a system prompt, model and other settings together and switch between them in a dropdown.

I think this is because Claude Code is built around one main agent that only works with Claude models, and its settings are split into separate features instead of being grouped into profiles. Some settings, like temperature, are not available to change at all.

Alternatives in Claude Code that are similar:

- **Permission modes** – built-in modes (Default, Plan, Accept edits, ...) that you can switch with Shift+Tab or in a dropdown in the app, but you cannot create your own.
- **Output styles** – custom instructions added to the system prompt that you can create and switch between,like in Task_1
- **`/model`** – switches the model, but separately from other settings.
- **Subagents** – each can have its own prompt, model and tools, which is close to a profile, but they are used for delegating tasks, not for switching the main mode.
