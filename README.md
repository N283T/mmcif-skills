# mmcif-skills

Claude Code skills and agents for PDB/mmCIF data operations.

## Overview

Developer-focused tools for working with PDB structural data:
- **mmCIF dictionary** lookups via the [`mmcif-dict`](https://github.com/N283T/mmcif-dict-cli) CLI
- **PDB Mine database** exploration and querying via [`pdb-mine-builder`](https://github.com/N283T/pdb-mine-builder)

## Contents

### Skills

| Skill | Description |
|-------|-------------|
| `mmcif-dict` | mmCIF dictionary reference -- look up categories, items, relationships |
| `pdb-mine` | PDB Mine database -- explore schemas, write queries, analyze results |

### Agents

| Agent | Description |
|-------|-------------|
| `mmcif-expert` | Dictionary expert using `mmcif-dict` CLI |
| `pdb-mine-expert` | Database expert using `pmb schema` and `pmb query` |

## Prerequisites

### For mmcif-dict skill
- [mmcif-dict](https://github.com/N283T/mmcif-dict-cli) CLI installed and available in PATH
- Dictionary downloaded: `mmcif-dict fetch`

### For pdb-mine skill
- [pdb-mine-builder](https://github.com/N283T/pdb-mine-builder) installed (`pmb` CLI available)
- For schema inspection: no database needed
- For queries: PostgreSQL database configured in `config.yml`

## Installation

Copy or symlink into your Claude Code configuration:

```bash
# Skills
cp -r skills/mmcif-dict/ ~/.claude/skills/mmcif-dict/
cp -r skills/pdb-mine/ ~/.claude/skills/pdb-mine/

# Agents
cp agents/mmcif-expert.md ~/.claude/agents/mmcif-expert.md
cp agents/pdb-mine-expert.md ~/.claude/agents/pdb-mine-expert.md
```

## License

MIT
