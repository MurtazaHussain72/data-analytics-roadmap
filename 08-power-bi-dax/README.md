# Power BI and DAX

## Why Power BI matters
Power BI connects data sources, transforms data, models relationships, calculates measures, and presents interactive reports. Strong reports begin with a sound model and clear business questions.

## Learning sequence
### Power Query
Connect to Excel, CSV, folders, databases; set types; rename, remove, split, replace, merge, append; handle errors and missing values; use parameters and reusable steps; understand query folding where supported.

### Data modelling
Fact and dimension tables; table grain and star schema; primary keys and relationship cardinality; one-to-many relationships and filter direction; date table and role-playing dates; avoid ambiguous relationships and unnecessary bidirectional filtering.

### DAX foundations
Calculated columns vs measures; row context and filter context; CALCULATE and context transition; SUM, SUMX, COUNTROWS, DISTINCTCOUNT; DIVIDE; FILTER, ALL, REMOVEFILTERS, VALUES, SELECTEDVALUE; variables with VAR and RETURN; time intelligence with a correctly configured date table.

### Report design
Cards, tables, matrices, bar/column, line, scatter, suitable maps; slicers, drill-through, tooltips, bookmarks; conditional formatting and interactions; accessibility, labels, navigation; Performance Analyzer and model optimization basics.

## Example measures
```dax
Net Sales =
SUMX(
    Sales,
    Sales[Quantity] * Sales[Unit Price] * (1 - Sales[Discount Rate])
)

Order Count =
DISTINCTCOUNT(Sales[Order ID])

Average Order Value =
DIVIDE([Net Sales], [Order Count], 0)
```
This assumes line-level sales records and a consistent discount-rate definition. Validate whether discount is stored as a decimal or percentage.

## Essential DAX concepts
A measure is evaluated in current filter context. CALCULATE modifies filter context. SUMX iterates a table expression and evaluates an expression per row. A calculated column is computed during refresh; a measure is evaluated at query time. Time intelligence depends on correct date modelling and coverage.

## Practice tasks
1. Import related tables and create a star schema.
2. Build a dedicated date table.
3. Create sales, order count, profit, margin, and average order value measures.
4. Add month-over-month or year-over-year comparisons.
5. Test measures under slicers and explain filter context.
6. Build overview, product performance, and customer analysis pages.
7. Reconcile totals against SQL or Excel.

## Common mistakes
Using calculated columns when a measure is needed; incorrect relationship direction or many-to-many joins; implicit sums without definitions; incorrect ratio aggregation; assuming a total is the sum of visible row ratios; too many visuals without a narrative.

## Interview questions
1. Measure vs calculated column?
2. Row context vs filter context?
3. What does CALCULATE do?
4. SUM vs SUMX?
5. Why use DIVIDE?
6. What is a star schema?
7. Why can a measure total differ from the sum of rows?

## Completion checklist
- [ ] I can transform data with Power Query.
- [ ] I can build a star schema with correct relationships.
- [ ] I can write and explain core DAX measures.
- [ ] I can test filter context and totals.
- [ ] I can build a multi-page report that answers business questions.
