# SQL for Data Analytics

## Why SQL matters
SQL retrieves, combines, summarizes, and transforms data stored in relational databases. Analysts use it to answer questions directly from business systems. Syntax can differ across MySQL, PostgreSQL, SQL Server, BigQuery, and Snowflake.

## Learning sequence
### Relational foundations
- Database, schema, table, row, and column.
- Primary keys and foreign keys.
- One-to-one, one-to-many, and many-to-many relationships.
- NULL, constraints, data types, and normalization basics.

### Query essentials
- SELECT, DISTINCT, aliases.
- WHERE, AND, OR, NOT, IN, BETWEEN, LIKE.
- ORDER BY and LIMIT.
- CASE WHEN and COALESCE.
- String, date, and numeric functions.

### Aggregation
- COUNT, SUM, AVG, MIN, MAX.
- GROUP BY and HAVING.
- Conditional aggregation with CASE.
- Understand query grain before aggregating.

### Combining data
- INNER, LEFT, RIGHT, and FULL OUTER joins (availability varies).
- Self joins and cross joins.
- UNION vs UNION ALL.
- Avoid accidental row multiplication from many-to-many joins.

### Intermediate and advanced analysis
- Subqueries and correlated subqueries.
- Common Table Expressions (CTEs).
- ROW_NUMBER, RANK, DENSE_RANK, LAG, LEAD, SUM OVER.
- PARTITION BY and window frames.
- Views, temporary tables, query plans, and indexing concepts.

## Example
```sql
SELECT category,
       SUM(quantity * unit_price) AS gross_sales,
       COUNT(DISTINCT order_id) AS orders
FROM sales
WHERE order_date >= '2025-01-01'
GROUP BY category
HAVING SUM(quantity * unit_price) > 10000
ORDER BY gross_sales DESC;
```
Confirm that the sales table grain is one row per order line and quantities and prices are valid before trusting the result.

## Analytical patterns
- Monthly revenue and month-over-month change.
- Top N products in each category.
- Customers with no orders.
- Repeat purchase rate.
- Cancellation rate and reasons.
- Running totals and cumulative percentages.
- Ranking countries or airports by connectivity.
- Duplicate business keys and unmatched records.

## Practice plan
1. Write 10 filtering and sorting queries.
2. Write 10 aggregation queries.
3. Solve 10 join questions using two or more tables.
4. Use a CTE for multi-step analysis.
5. Use window functions for ranking and running totals.
6. Create two reusable views.
7. Explain expected row grain before and after every join.

## Query review checklist
- Are selected columns necessary?
- Are join keys correct and unique at the intended grain?
- Could a join multiply rows?
- Are NULLs handled intentionally?
- Is the metric denominator correct?
- Have totals been reconciled against a trusted source?

## Interview questions
1. WHERE vs HAVING?
2. INNER JOIN vs LEFT JOIN?
3. UNION vs UNION ALL?
4. What is a CTE?
5. ROW_NUMBER vs RANK vs DENSE_RANK?
6. How do NULL values behave?
7. How would you find the second-highest value?
8. How can you diagnose duplicated rows after a join?

## Completion checklist
- [ ] I can write filtering and aggregation queries.
- [ ] I understand relational keys and join cardinality.
- [ ] I can use CTEs and window functions.
- [ ] I can create reusable views.
- [ ] I can explain query grain, metric logic, and validation.
