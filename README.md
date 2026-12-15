> **Note:** This repository follows the [Agent Skills](https://agentskills.io) standard and adopts the directory layout convention of [anthropics/skills](https://github.com/anthropics/skills).

# Skills

A personal collection of customized Agent Skills — self-contained folders of instructions, scripts, and resources tailored for my daily development workflows and dynamically loaded by coding agents.

## Repository Structure

- [./skills](./skills): Individual skill folders, each containing a `SKILL.md` and a self-contained `LICENSE.txt`
- [./template](./template): Starter template for creating a new skill
- [./.claude-plugin/marketplace.json](./.claude-plugin/marketplace.json): Plugin marketplace manifest for Claude Code

## Available Skills

| Skill | Description |
| --- | --- |
| [`git-commit`](./skills/git-commit) | Standardizes Git commit workflow and Conventional Commits messages across projects |
| [`doc-polish`](./skills/doc-polish) | Polishes text and generates or optimizes READMEs and technical documentation for clarity and conciseness |

## Installation

### Claude Code

Register this repository as a Claude Code Plugin marketplace:

```bash
/plugin marketplace add mozkoe/skills
```

Then install a plugin directly:

```bash
/plugin install git-commit@mozkoe-skills
```

### Skills CLI (`npx skills`)

```bash
npx skills add mozkoe/skills
```

## Creating a New Skill

Copy [`template/SKILL.md`](./template/SKILL.md) into `skills/<skill-name>/SKILL.md`, include a `LICENSE.txt` in the skill directory, and register it in [`.claude-plugin/marketplace.json`](./.claude-plugin/marketplace.json).

```markdown
---
name: my-skill-name
description: A clear description of what this skill does and when to use it
license: Complete terms in LICENSE.txt
---

# My Skill Name

[Add your instructions here]
```

## License

This repository is licensed under the [BSD 2-Clause License](./LICENSE). Individual skills under [`./skills`](./skills) are licensed under the Apache License 2.0; each skill directory includes its own `LICENSE.txt` for standalone distribution.
