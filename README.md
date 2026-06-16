# SQL Query Writer Agent Skill

[中文说明](README.zh-CN.md)

`sql-query-writer` is a portable instruction package for AI agents that write, refactor, review, and optimize analytical SQL. It helps an agent produce SQL with clear result grain, early filtering, safe joins, compact aggregations, and cost-aware BigQuery behavior.

## What It Does

- Turns analytical data questions into concise SQL.
- Refactors verbose SQL into simpler, maintainable SQL.
- Reviews SQL for grain mistakes, join inflation, NULL handling, rate calculations, and performance risks.
- Encourages efficient patterns such as conditional aggregation, window functions, anti-joins, and early partition filtering.
- Keeps examples generic and reusable across projects and agent frameworks.

## Repository Structure

```text
sql-query-writer-skill/
├── README.md
├── README.zh-CN.md
└── sql-query-writer/
    ├── SKILL.md
    ├── agents/
    │   └── openai.yaml
    └── references/
        └── sql-style-rules.md
```

## Installation

### Project-local installation

For Codex-compatible project skills, copy the skill folder into a project skill directory:

```bash
mkdir -p .agents/skills
cp -R sql-query-writer .agents/skills/
```

Use this when you want the instructions to travel with a specific repository.

### Codex-compatible global installation

For Codex, copy the skill folder into your global skills directory:

```bash
mkdir -p ~/.codex/skills
cp -R sql-query-writer ~/.codex/skills/
```

Use this when you want the skill available across Codex projects.

### Other agent frameworks

For other agents, use the files as a reusable instruction bundle:

- Load `sql-query-writer/SKILL.md` as the main workflow.
- Load `sql-query-writer/references/sql-style-rules.md` when the task involves nontrivial SQL generation, review, or optimization.
- Treat `agents/openai.yaml` as optional UI metadata; it is not required for the SQL guidance itself.

## Usage

Invoke the skill explicitly when your agent supports skill-style routing:

```text
Use $sql-query-writer to write a query that returns daily paid order count and revenue.
```

```text
Use $sql-query-writer to review this SQL for join inflation and performance issues.
```

```text
Use $sql-query-writer to rewrite this query in BigQuery Standard SQL.
```

## Skill Behavior

The skill guides an AI agent to:

- Define the result grain before writing SQL.
- Filter partitions and select required fields early.
- Keep CTEs minimal and semantically named.
- Use conditional aggregation for same-source metrics.
- Use window functions for TopN, deduplication, first/last records, and adjacent records.
- Prefer `NOT EXISTS` for anti-joins.
- Use safe division for rates.
- Avoid averaging rates across groups unless explicitly requested.
- Dry run before executing BigQuery queries and report estimated scan size.

## Files

- `sql-query-writer/SKILL.md`: Trigger description, workflow, output contract, and reference routing.
- `sql-query-writer/references/sql-style-rules.md`: Detailed SQL style rules and generic examples.
- `sql-query-writer/agents/openai.yaml`: Optional UI metadata for compatible hosts.

## Notes

This package intentionally avoids project-specific schemas, table names, or business assumptions. Add project-specific SQL rules in a separate project rule, system instruction, or reference file if needed.

## License

No license has been specified yet. All rights are reserved by default until a license is added.
