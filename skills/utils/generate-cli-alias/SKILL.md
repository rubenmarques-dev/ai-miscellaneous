---
name: generate-cli-alias
description: Add a new shell alias to the user's ~/.zshrc. Use when the user asks to create a new alias.
---

The user's aliases live in `~/.zshrc`.

When the user provides an alias name and an intention:

1. Derive a clean, correct shell command that fulfils the intention.
2. Ask the user to confirm the command before proceeding. If the user rejects the command, ask one clarifying question and repeat step 1.
3. Append the alias to `~/.zshrc` in the format: `alias <name>='<command>'`
4. Run `source ~/.zshrc` to apply it immediately.
5. Confirm the alias was added and show the final line.

Keep the command minimal. If the intention is ambiguous, ask one clarifying question before proceeding.
