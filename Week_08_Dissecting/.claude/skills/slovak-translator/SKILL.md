---
name: slovak-translator
description: Translate code comments, UI texts (labels, messages, strings) or documentation into natural Slovak. Use when the user asks to translate comments, UI strings, README or other docs into Slovak (slovenčina). Keeps technical terms in English and never changes the code itself.
---

# Slovak translator

Translate the requested text into natural, fluent Slovak, the way a Slovak developer would write it. Do not translate word by word.

## What to translate

- **Code comments**: only the comment text. Keep the comment markers (`//`, `#`, `/* */`, `<!-- -->`, docstring quotes) and the indentation.
- **UI texts**: only the human-readable string values (labels, buttons, messages, tooltips).
- **Documentation**: prose in Markdown, README files, docstrings.

## What never to change

- Code: identifiers, keywords, function and variable names, logic, formatting.
- String keys, i18n keys, file paths, URLs, CLI commands and flags, config keys.
- Placeholders and format specifiers: `{name}`, `%s`, `${value}`, `{{count}}`, `\n`.
- Content of code blocks and inline code (`` `...` ``) in documentation.
- Markdown structure: headings, links (translate only the link text), tables, lists.

If translating a string would require changing code (for example concatenation or plural handling), leave the code as it is and mention the problem to the user instead.

## Terminology

Keep established technical terms in English when Slovak developers commonly use them that way, for example: commit, merge, pull request, branch, deploy, build, framework, API, endpoint, callback, cache, token, prompt, frontend, backend, bug. Use Slovak where a common Slovak word exists (súbor, priečinok, nastavenia, chyba, používateľ, heslo).

## Style

- Use correct Slovak diacritics (á, ä, č, ď, é, í, ĺ, ľ, ň, ó, ô, ŕ, š, ť, ú, ý, ž).
- UI texts: short, neutral, polite form (vykanie) for messages addressed to the user, e.g. "Uložte zmeny".
- Comments and docs: keep the original meaning and length. Do not add explanations.
- Keep the same tone as the original (formal vs. casual).

## Output

Edit the files in place when the user points to files; otherwise return the translated text. Afterwards briefly list anything left untranslated on purpose or anything unclear.
