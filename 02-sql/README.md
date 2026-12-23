# SQL for Data Analytics

![SQL](https://img.shields.io/badge/Tool-SQL-4479A1?style=for-the-badge&logo=mysql&logoColor=white)
![Level](https://img.shields.io/badge/Level-Beginner_to_Advanced-blue?style=for-the-badge)

[![Basics](https://img.shields.io/badge/01-Basics-4479A1?style=flat-square)](#1-database-and-relational-foundations) [![Joins](https://img.shields.io/badge/02-Joins-4479A1?style=flat-square)](#5-joins-and-set-operations) [![Windows](https://img.shields.io/badge/03-Window_Functions-4479A1?style=flat-square)](#7-window-functions) [![Projects](https://img.shields.io/badge/04-Projects-orange?style=flat-square)](#13-practical-projects)

**Roadmap:** [Home](../README.md) · [Excel](../01-excel/README.md) · [Python](../04-python/README.md) · [Projects](../projects/README.md)

## Learning outcomes
Query relational data confidently, understand table relationships and grain, write reliable aggregations and joins, solve analytical problems with CTEs and window functions, validate metrics, and understand basic query performance.

## 1. Database and relational foundations
- Database, schema, table, row, column, record, field and data dictionary.
- Relational model, entity, attribute, relationship and normalization.
- Primary key, foreign key, candidate key, composite key and surrogate key.
- One-to-one, one-to-many and many-to-many relationships.
- Constraints: NOT NULL, UNIQUE, PRIMARY KEY, FOREIGN KEY, CHECK, DEFAULT.
- Data types: integer, decimal, float, varchar, text, date, datetime, timestamp and boolean differences by database.
- NULL is unknown/missing, not zero or an empty string.
- Table grain: what one row represents. Declare it before joining or aggregating.

## 2. SQL command categories
- DQL: SELECT.
- DML: INSERT, UPDATE, DELETE.
- DDL: CREATE, ALTER, DROP, TRUNCATE.
- TCL: COMMIT, ROLLBACK, SAVEPOINT.
- DCL: GRANT, REVOKE.
- Understand transaction safety and never run destructive statements casually on production data.

## 3. Query fundamentals
- SELECT, aliases, DISTINCT and expressions.
- WHERE with AND, OR, NOT, IN, BETWEEN, LIKE, IS NULL and IS NOT NULL.
- ORDER BY, LIMIT / TOP / FETCH depending on dialect.
- CASE WHEN, COALESCE, NULLIF and CAST.
- Logical query processing order: FROM/JOIN, WHERE, GROUP BY, HAVING, SELECT, DISTINCT, ORDER BY, LIMIT (conceptual order).
- Operator precedence and parentheses.

## 4. Functions and aggregation
- COUNT(*), COUNT(column), COUNT(DISTINCT column), SUM, AVG, MIN, MAX.
- GROUP BY and HAVING.
- Conditional aggregation with SUM(CASE WHEN ... THEN ... END).
- String functions: CONCAT, SUBSTRING, TRIM, UPPER, LOWER, REPLACE, LENGTH.
- Numeric functions: ROUND, CEIL, FLOOR, ABS, MOD.
- Date functions: date extraction, date difference, date addition, truncation and formatting; syntax differs by database.
- NULL behaviour in aggregates and arithmetic.
- Avoid integer division and unintended implicit casts.

## 5. Joins and set operations
- INNER, LEFT, RIGHT, FULL OUTER, CROSS and SELF JOIN.
- Join on keys, not labels, whenever possible.
- One-to-one, one-to-many and many-to-many join cardinality.
- Why a join can multiply rows; pre-aggregate or deduplicate only with a justified business rule.
- Anti-join patterns: find records without a match.
- UNION vs UNION ALL; compatible column count and data types.
- Validate row counts, distinct keys and totals before/after joins.

## 6. Subqueries, CTEs and views
- Scalar, multi-row and correlated subqueries.
- IN, EXISTS and NOT EXISTS.
- Common Table Expressions using WITH; multiple CTEs and readable multi-step logic.
- Recursive CTE awareness for hierarchies and sequences.
- Views for reusable logical queries; materialized views where supported.
- Temporary tables and staging tables.
- CTEs improve readability but are not automatically faster; optimizer behaviour depends on the engine.

## 7. Window functions
- OVER(), PARTITION BY and ORDER BY.
- ROW_NUMBER, RANK, DENSE_RANK and NTILE.
- LAG and LEAD for previous/next period comparisons.
- SUM, AVG, COUNT and MIN/MAX as window aggregates.
- Running totals, moving averages, cumulative percentages and rankings.
- Window frames: ROWS vs RANGE; UNBOUNDED PRECEDING, CURRENT ROW and following rows.
- Difference between GROUP BY aggregation and window calculations.
- Tie handling and deterministic ordering.

## 8. Advanced analytical SQL patterns
- Top N per group.
- Second-highest or nth-highest value.
- Deduplication with ROW_NUMBER and a defined survivor rule.
- Gaps and islands; consecutive dates or events.
- Sessionisation awareness.
- Cohort retention and repeat purchase.
- Funnel conversion and drop-off.
- Month-over-month and year-over-year comparisons.
- Conditional rates with correct denominators.
- Pivoting with CASE aggregation; native PIVOT availability varies.
- Date spine/calendar table for missing reporting periods.

## 9. Data quality and validation SQL
- Duplicate business keys and exact duplicate rows.
- Missing and unmatched foreign keys.
- Invalid categories, negative quantities, impossible dates and out-of-range values.
- Reconciliation: compare counts and sums to source or trusted reports.
- Referential integrity checks and orphan records.
- Explicitly document exclusions and filters.

## 10. Performance and database concepts
- Index purpose, clustered/nonclustered differences where applicable, composite indexes and selectivity.
- EXPLAIN / EXPLAIN ANALYZE or execution plans.
- Full table scan vs index access; joins and sort operations.
- Avoid SELECT * when unnecessary; filter early when it improves the plan.
- Sargable predicates and functions applied to indexed columns.
- Statistics, partitioning, query cost and cardinality estimates.
- Transactions and ACID basics; isolation and dirty/non-repeatable reads awareness.
- Performance depends on engine, schema, data distribution and workload.

## 11. Dialect awareness
Practise primarily in MySQL, then learn differences in PostgreSQL, SQL Server, BigQuery and Snowflake:
- LIMIT vs TOP vs FETCH.
- Date functions and date truncation.
- String concatenation.
- Identifier quoting.
- Boolean and timestamp behaviour.
- QUALIFY availability and syntax.
- Window and JSON function differences.
Always identify the database dialect in a project.

## 12. Practice plan
- 15 filtering/sorting questions.
- 15 aggregation and CASE questions.
- 20 join questions across 2–4 tables.
- 15 subquery and CTE questions.
- 20 window-function questions.
- 10 data-quality and reconciliation queries.
- 5 business case studies using real datasets.
For every query, state the expected output grain before writing SQL.

## 13. Practical projects
- **Retail analytics:** monthly sales, discount impact, profit margin and top products.
- **Hotel cancellations:** cancellation rate, lead time segments, customer type and monthly trends.
- **Airport network:** airport degree/connectivity, region comparisons, unconnected airports and country metrics.
- **Customer analytics:** repeat buyers, RFM, cohort retention and churn indicators.

## 14. Interview preparation
1. WHERE vs HAVING.
2. INNER JOIN vs LEFT JOIN.
3. UNION vs UNION ALL.
4. COUNT(*) vs COUNT(column).
5. Primary key vs unique key.
6. Subquery vs CTE.
7. ROW_NUMBER vs RANK vs DENSE_RANK.
8. RANK within each department/category.
9. Find duplicate records and keep one valid row.
10. Find customers who never ordered.
11. Calculate month-over-month growth.
12. Diagnose a join that unexpectedly doubles revenue.
13. Explain an execution plan and an index.
14. How do NULL values affect comparisons and aggregates?

## 15. Query review checklist
- Is the table grain understood?
- Are join keys unique at the intended grain?
- Can joins multiply rows?
- Is the denominator correct?
- Are NULLs and date boundaries handled intentionally?
- Are totals reconciled?
- Is the query readable and appropriate for the SQL dialect?

## Completion checklist
- [ ] I can retrieve, filter, sort and aggregate data.
- [ ] I understand keys, relationships, constraints and NULL.
- [ ] I can join multiple tables without accidental duplication.
- [ ] I can use subqueries, CTEs, views and window functions.
- [ ] I can solve business case questions independently.
- [ ] I can validate results and explain basic performance concepts.
