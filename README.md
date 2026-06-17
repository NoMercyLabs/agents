# Agents

Reusable, generic agents for Claude Code. Each is one self-contained `.md`. Drop any into your agents directory and invoke it by name.

## Agents

| Agent | What it does |
|---|---|
| [`catalogue-author`](agents/catalogue-author.md) | Authors a concise, example-driven reference catalogue for any topic, self-reviews it for smells, and publishes it — a public gist plus an indexed entry in the [catalogues](https://github.com/NoMercyLabs/catalogues) repo. |

## Install

```bash
# user-level (available in every project)
cp agents/catalogue-author.md ~/.claude/agents/

# or project-level
cp agents/catalogue-author.md .claude/agents/
```
