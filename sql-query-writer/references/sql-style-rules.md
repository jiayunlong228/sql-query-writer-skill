# SQL Style Rules

Use these rules to keep generated SQL concise, correct, and efficient.

## Core Rules

1. Define result grain first.
   - Clarify what one output row represents: user, user-day, order, product-day, detail record, or aggregate group.
   - Ensure every CTE has a clear grain.

2. Filter and trim before joining.
   - Apply partition, date, status, type, and dimension filters early.
   - Select only fields needed downstream.
   - Deduplicate or aggregate one-to-many inputs before joining when the final grain would otherwise be inflated.

3. Keep CTEs minimal.
   - Do not add CTEs just for style.
   - Use semantic names: `params`, `base`, `dedup`, `order_day`, `product_day`, `agg`, `final`.
   - Avoid `t1`, `t2`, `tmp1` in nontrivial queries.

4. Use direct SQL constructs.
   - Conditional aggregation for multiple metrics from one table.
   - Window functions for TopN, deduping, first/last records, and adjacent-record comparisons.
   - `NOT EXISTS` for anti-joins.
   - `UNION ALL` unless deduplication is required.

5. Treat rates carefully.
   - Use `SAFE_DIVIDE(numerator, denominator)` in BigQuery.
   - Use `numerator / NULLIF(denominator, 0)` in other dialects.
   - Output numerator and denominator only when needed for review, reconciliation, or downstream aggregation.
   - Never average rates across groups unless that is explicitly the intended unweighted statistic.

6. Optimize by default.
   - Avoid `SELECT *` on large tables.
   - Avoid wrapping partition fields in functions.
   - Avoid intermediate `ORDER BY` unless required for window functions or final output.
   - Avoid `DISTINCT` as a bandage for incorrect joins.

## Standard Structure

```sql
WITH
params AS (
    SELECT
        DATE '2026-06-01' AS start_dt,
        DATE '2026-06-07' AS end_dt
),
base AS (
    SELECT
        order_id,
        customer_id,
        order_date,
        order_status,
        amount
    FROM `project.dataset.orders`
    WHERE order_date BETWEEN (SELECT start_dt FROM params) AND (SELECT end_dt FROM params)
      AND order_status IN ('paid', 'refunded')
),
agg AS (
    SELECT
        order_date,
        COUNT(DISTINCT customer_id) AS customer_cnt,
        COUNTIF(order_status = 'paid') AS paid_order_cnt,
        SUM(IF(order_status = 'paid', amount, 0)) AS paid_amount,
        SUM(IF(order_status = 'refunded', amount, 0)) AS refund_amount
    FROM base
    GROUP BY 1
)
SELECT
    order_date,
    customer_cnt,
    paid_order_cnt,
    paid_amount,
    refund_amount,
    paid_amount - refund_amount AS net_amount,
    SAFE_DIVIDE(refund_amount, paid_amount) AS refund_rate
FROM agg
ORDER BY 1;
```

## Pattern Examples

### TopN

```sql
SELECT
    category_id,
    product_id,
    sales_amount
FROM product_sales
QUALIFY DENSE_RANK() OVER (
    PARTITION BY category_id
    ORDER BY sales_amount DESC
) <= 3;
```

Use:

- `ROW_NUMBER` for exactly N rows.
- `RANK` for tied ranks with gaps.
- `DENSE_RANK` for tied ranks without gaps.

### Deduplicate by Business Key

```sql
SELECT
    order_id,
    customer_id,
    order_status,
    updated_at
FROM orders
QUALIFY ROW_NUMBER() OVER (
    PARTITION BY order_id
    ORDER BY updated_at DESC
) = 1;
```

Do not use `SELECT DISTINCT *` to mean "latest row" or "highest-priority row."

### Conditional Aggregation

```sql
SELECT
    order_date,
    COUNT(DISTINCT customer_id) AS customer_cnt,
    COUNTIF(order_status = 'paid') AS paid_order_cnt,
    COUNTIF(order_status = 'refunded') AS refunded_order_cnt,
    SUM(IF(order_status = 'paid', amount, 0)) AS paid_amount
FROM orders
GROUP BY 1;
```

### Anti-Join

```sql
SELECT
    u.user_id
FROM users AS u
WHERE NOT EXISTS (
    SELECT 1
    FROM orders AS o
    WHERE o.user_id = u.user_id
);
```

Prefer `NOT EXISTS` over `NOT IN` when NULLs may appear.

### First or Last Record

Use aggregation when only the timestamp is needed:

```sql
SELECT
    customer_id,
    MIN(order_timestamp) AS first_order_timestamp
FROM orders
GROUP BY 1;
```

Use a window function when the full row is needed:

```sql
SELECT
    customer_id,
    order_id,
    order_timestamp
FROM orders
QUALIFY ROW_NUMBER() OVER (
    PARTITION BY customer_id
    ORDER BY order_timestamp ASC, order_id ASC
) = 1;
```

### Adjacent Records

```sql
SELECT
    customer_id,
    order_timestamp,
    LAG(order_timestamp) OVER (
        PARTITION BY customer_id
        ORDER BY order_timestamp
    ) AS prev_order_timestamp
FROM orders;
```

## Join Rules

Before writing a join, check:

- What does one row in the left table represent?
- What does one row in the right table represent?
- Is the join key unique on the right side?
- Will the join multiply rows?
- Is that multiplication intended?

Prefer aggregating large detail tables before joining:

```sql
WITH
order_customer AS (
    SELECT
        customer_id,
        COUNT(*) AS order_cnt,
        SUM(amount) AS order_amount
    FROM orders
    WHERE order_date BETWEEN DATE '2026-06-01' AND DATE '2026-06-07'
    GROUP BY 1
),
customer_dim AS (
    SELECT
        customer_id,
        segment,
        region
    FROM customers
)
SELECT
    c.segment,
    c.region,
    COUNT(*) AS customer_cnt,
    SUM(o.order_cnt) AS order_cnt,
    SUM(o.order_amount) AS order_amount
FROM order_customer AS o
INNER JOIN customer_dim AS c
    ON o.customer_id = c.customer_id
GROUP BY 1, 2;
```

For `LEFT JOIN`, put right-table filters in `ON` unless intentionally converting to matched rows only.

## Time, NULL, and Rates

Use closed intervals for DATE fields:

```sql
WHERE order_date BETWEEN DATE '2026-06-01' AND DATE '2026-06-07'
```

Use half-open intervals for TIMESTAMP fields:

```sql
WHERE order_timestamp >= TIMESTAMP '2026-06-01 00:00:00+00'
  AND order_timestamp < TIMESTAMP '2026-06-08 00:00:00+00'
```

NULL rules:

- `COUNT(*)` counts rows.
- `COUNT(col)` counts non-NULL values.
- `SUM(NULL)` may return NULL; use `COALESCE(metric, 0)` when needed.
- `WHERE col != 'x'` excludes NULL; include `OR col IS NULL` when NULL should remain.

## Anti-Patterns

| Avoid | Prefer |
|---|---|
| Large-table `SELECT *` | Select required fields |
| Repeated scans for same-grain metrics | One scan with conditional aggregation |
| `SELECT DISTINCT *` for deduping | `ROW_NUMBER` with explicit ordering |
| Detail table joined directly to detail table | Aggregate to target grain before join |
| Averaging rates across groups | Aggregate numerator and denominator first |
| `NOT IN` anti-join with nullable values | `NOT EXISTS` |
| Filtering right table in `WHERE` after `LEFT JOIN` | Put right-table filters in `ON` |
| Function-wrapped partition filters | Direct partition filters |
| Self-join for TopN | Window function with rank |
| Intermediate `ORDER BY` | Final `ORDER BY` only |
