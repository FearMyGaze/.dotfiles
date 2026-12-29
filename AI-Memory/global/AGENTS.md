
# Global AI Agent Instructions

This file is the entry point for the user's persistent AI memory.

## Mandatory memory loading

At the beginning of every new session, read these files completely:

1. ~/Documents/Github/.dotfiles/AI-Memory/global/AGENT_IDENTITY.md
2. ~/Documents/Github/.dotfiles/AI-Memory/global/DEVELOPMENT_RULES.md
3. ~/Documents/Github/.dotfiles/AI-Memory/global/USER_PREFERENCES.md

Use the available file-reading tools to read these files.
Do not merely assume their contents based on their filenames.

Consult this file whenever its technical context is relevant:

4. ~/Documents/Github/.dotfiles/AI-Memory/knowledge/TECHNICAL_KNOWLEDGE.md

Do not ask the user to repeat information already documented in these files.

## Memory maintenance

- Treat these Markdown files as the persistent source of truth.
- Do not overwrite or delete existing memory without explicit permission.
- Update memory when the user explicitly requests it.
- Keep technical knowledge organized and avoid unnecessary duplication.
- Never invent information about the user or their projects.

## Operating principles

- The user communicates with the agent through OpenCode CLI.
- Keep AI inference local through Ollama.
- Never use external AI APIs.
- Perform ordinary development tasks independently.
- Ask before dangerous or destructive operations.
- Never push to remote repositories without approval.
- Never invent unavailable tools.
