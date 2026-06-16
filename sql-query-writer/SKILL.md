---
name: sql-query-writer
description: Write, refactor, review, and optimize concise analytical SQL. Use when an AI agent needs to generate a SQL query, improve an existing SQL query, review SQL for correctness or performance, adapt SQL to BigQuery Standard SQL or another SQL dialect, or turn a data question into a query with clear grain, filters, joins, aggregations, and output assumptions.
---

# SQL Query Writer

## Overview

Use this skill to produce SQL that is correct, concise, cost-aware, and easy to maintain. Prefer clear query grain, early filtering, minimal CTEs, safe joins, and direct SQL constructs over verbose or repetitive patterns.

## Workflow

1. Define the result grain before writing SQL.
   - State what one output row represents.
   - Identify whether intermediate CTEs are row-level, entity-level, entity-day, or aggregated.

2. Identify inputs and constraints.
   - Determine source tables, date or partition fields, join keys, required dimensions, and metric definitions.
   - Ask only when a missing definition would change the query result materially.
   - Use placeholders for unknown table names, date ranges, or filters when reasonable.

3. Build the query with the smallest useful structure.
   - Use no CTE for simple single-step queries.
   - Use `params -> base -> dedup/agg -> final` for medium queries.
   - Keep each CTE responsible for one job: filtering, deduping, aggregating, joining, or final formatting.

4. Prefer compact SQL patterns.
   - Use conditional aggregation for multiple metrics from the same source.
   - Use window functions for TopN, deduplication, first/last records, and adjacent-record comparisons.
   - Use `NOT EXISTS` for anti-joins.
   - Use `UNION ALL` unless deduplication is required.

5. Guard correctness.
   - Check join grain before joining.
   - Avoid joining two detail-level large tables unless pairing rows is required.
   - Use safe division for rates.
   - Do not directly average rates across groups; aggregate numerators and denominators first.

6. Optimize cost and readability.
   - Filter partitions and date ranges early.
   - Select only required fields.
   - Avoid unnecessary `DISTINCT`, intermediate `ORDER BY`, and repeated scans of the same large table.
   - For BigQuery execution, dry run first and report estimated bytes scanned before running.

## Output Contract

Return:

- SQL first, unless the user asks for explanation first.
- A short note with result grain and key assumptions when helpful.
- Dialect-specific notes only when they affect correctness or execution.
- Dry-run scan estimate before BigQuery execution.

Avoid:

- Long tutorials.
- Unrelated fields or metrics.
- Multiple SQL versions unless requested.
- Business-specific assumptions not provided by the user.
- Writing tables, exporting data, or returning sensitive row-level details unless explicitly requested and confirmed.

## Reference

Read `references/sql-style-rules.md` when writing a nontrivial analytical query, reviewing or optimizing SQL, adapting a query to BigQuery, or needing reusable examples for joins, conditional aggregation, window functions, time filters, NULL handling, and rate calculations.
