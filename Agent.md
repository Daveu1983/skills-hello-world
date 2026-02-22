# Agent Instructions

This repository is a collection of Agent Skills — reusable instructions that AI coding agents can load on demand to perform specific tasks.

## Repository structure

```
.claude/skills/<skill-name>/SKILL.md   # Skills (Agent Skills format)
AGENTS.md                              # This file
```

## Skills format

Skills follow the [Agent Skills](https://agentskills.io) open standard. Each skill is a directory containing a `SKILL.md` file with YAML frontmatter and Markdown instructions.

## Adding a new skill

1. Create a directory under `.claude/skills/` named after your skill (lowercase, hyphens only).
2. Add a `SKILL.md` file with valid frontmatter (`name`, `description`) and clear instructions.
3. Keep instructions agent-agnostic — avoid referencing tools specific to a single agent product.
4. Optionally add `scripts/`, `references/`, or `assets/` subdirectories for supporting files.
