# skills-hello-world

A small repository for experimenting with agent skills — reusable instruction sets that AI coding assistants can load to perform specific tasks.

## Contents

- **skills/hello-world/** — an agent skill that prompts for a programming language and generates a correct, runnable Hello World program for it
- **hello.c / hello.js** — example outputs generated while testing the skill

## Agent skills

Each skill is a directory containing a `SKILL.md` file with YAML frontmatter and plain-language instructions. The format follows the [Agent Skills](https://agentskills.io) open standard. Skills are agent-agnostic and can be used with any compatible AI coding tool.

## Purpose

Learning how agent skills work. Hello World is a useful test case — it covers many languages and the output is easy to verify.
