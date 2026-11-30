# Task 7

I created a simple local MCP server `word-counter` with one tool, `word_count`, which counts the words, characters and lines in a text.

Files:

- `Week_08_Dissecting/mcp/word_counter_server.py` – the MCP server (plain Python, no extra libraries). It communicates with Claude Code over stdio.
- `Week_08_Dissecting/.mcp.json` – registers the server for this folder, so Claude Code starts it automatically.

To test it, I asked Claude Code to use the tool on the text "MCP is the USB-C for tools". It called the `word-counter` server and returned 6 words, 26 characters and 1 line.

![Claude Code using the word_count tool](screenshot.png)
