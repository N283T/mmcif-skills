---
name: pdb-mine
description: >
  Query and analyze the PDB Mine database built by pdb-mine-builder.
  Use when the user wants to explore PDB structural data, chemical components,
  validation reports, or protein contacts stored in the Mine PostgreSQL database.
  Handles schema exploration (`pmb schema`), SQL query construction and execution
  (`pmb query`), and result analysis. Triggers on questions about PDB entries,
  structure searches, chemical component lookups, database queries against Mine
  schemas (pdbj, cc, vrpt, contacts, etc.), or any data analysis involving
  pdb-mine-builder's database.
---

# PDB Mine Database

This skill delegates PDB Mine database operations to the `pdb-mine-expert` agent.

## When to Use

- Exploring what data is available in the Mine database
- Writing SQL queries against PDB structural data
- Searching for structures, chemical components, or validation data
- Analyzing query results from the Mine database
- Understanding schema structure (tables, columns, types)

## How to Use

Launch the `pdb-mine-expert` agent with the user's question:

```
Agent tool:
  subagent_type: pdb-mine-expert
  prompt: <user's database question with relevant context>
```

The agent will:
1. Inspect schemas with `pmb schema --json` to understand available data
2. Write appropriate SQL queries
3. Execute with `pmb query` and analyze results

## Quick Reference (for simple lookups without agent)

For trivial schema lookups, you can run `pmb` directly:

```bash
pmb schema                       # List all schemas
pmb schema pdbj --json           # Full pdbj schema
pmb schema -s "resolution"       # Search columns
pmb query "SELECT count(*) FROM pdbj.brief_summary"
```

## Prerequisites

- `pmb` CLI installed and available in PATH (via pdb-mine-builder)
- For `pmb schema`: no database connection needed
- For `pmb query` / `pmb stats`: PostgreSQL database configured in `config.yml`
