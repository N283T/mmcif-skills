# mmcif-skills

Claude Code skills and agents for mmCIF dictionary operations.

## Overview

Developer-focused tools for working with the PDBx/mmCIF data format, powered by the [`mmcif-dict`](https://github.com/N283T/mmcif-dict-cli) CLI.

Use cases:
- Look up mmCIF category/item definitions
- Find which categories store specific data
- Understand parent-child relationships between categories
- Migrate PDB-format code to mmCIF
- Build mmCIF parsers with accurate type and constraint info

## Contents

### Skills

| Skill | Description |
|-------|-------------|
| `mmcif-dict` | Triggers on mmCIF-related questions, delegates to the mmcif-expert agent |

### Agents

| Agent | Description |
|-------|-------------|
| `mmcif-expert` | Dictionary expert that uses `mmcif-dict` CLI to search, look up, and explain mmCIF data structures |

## Prerequisites

- [mmcif-dict](https://github.com/N283T/mmcif-dict-cli) CLI installed and available in PATH
- Dictionary downloaded: `mmcif-dict fetch`

## Installation

Copy or symlink into your Claude Code configuration:

```bash
# Skills
cp -r skills/mmcif-dict/ ~/.claude/skills/mmcif-dict/

# Agents
cp agents/mmcif-expert.md ~/.claude/agents/mmcif-expert.md
```

## License

MIT
