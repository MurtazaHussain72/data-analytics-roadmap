# Excel for Data Analytics

## Why Excel matters
Excel is widely used for quick analysis, operational reporting, reconciliations, data checks, and sharing results with business teams. Use it to answer questions, not merely format cells.

## Learning sequence
### Foundations
- Workbooks, worksheets, ranges, and Excel Tables.
- Data types: text, numbers, dates, logical values.
- Relative, absolute, and mixed references: A1, $A$1, A$1, $A1.
- Sorting, filtering, freeze panes, and data validation.

### Essential formulas
- Aggregation: SUM, AVERAGE, MIN, MAX, COUNT, COUNTA.
- Conditional aggregation: SUMIF/SUMIFS, COUNTIF/COUNTIFS, AVERAGEIF/AVERAGEIFS.
- Logic: IF, IFS, AND, OR, IFERROR.
- Lookup: XLOOKUP; INDEX/MATCH for compatibility.
- Text: TRIM, CLEAN, LEFT, RIGHT, MID, LEN, SUBSTITUTE.
- Dates: DATE, YEAR, MONTH, DAY, EOMONTH, NETWORKDAYS.
- Dynamic arrays: FILTER, SORT, UNIQUE where available.

### Analysis and reporting
- PivotTables and PivotCharts; group dates by month, quarter, year.
- Slicers, timelines, conditional formatting, duplicate detection.
- Line, column, bar, scatter, and combo charts.
- Dashboard titles, units, definitions, and source notes.

### Data quality
Identify blanks, duplicates, inconsistent spellings, wrong data types, invalid dates, and impossible values. Use Power Query for repeatable transformations. Preserve raw data and document manual corrections.

## Practical example
For a sales table with OrderID, OrderDate, Category, Product, Quantity, UnitPrice, and Discount:
- Gross sales = Quantity × UnitPrice.
- Discount amount = Gross sales × Discount rate.
- Net sales = Gross sales − Discount amount.

Use SUMIFS to compare net sales by category and month. Use a PivotTable for product performance and a line chart for monthly trends.

## Practice tasks
1. Convert raw sales data into an Excel Table.
2. Calculate gross sales, discount amount, and net sales.
3. Find sales by category with SUMIFS.
4. Use XLOOKUP to retrieve product category.
5. Build a monthly PivotTable by category.
6. Add slicers and conditional formatting to a dashboard.
7. Report duplicate IDs and missing values.

## Common mistakes
- Mixing text dates with real date values.
- Using approximate lookup when exact matching is required.
- Forgetting absolute references when copying formulas.
- Averaging ratios when a weighted calculation is needed.
- Hiding data-quality problems instead of documenting them.
- Building charts without units or a clear question.

## Interview questions
1. Relative vs absolute reference?
2. SUMIFS vs SUMIF?
3. XLOOKUP vs VLOOKUP?
4. What is a PivotTable useful for?
5. How do you identify duplicates safely?
6. How would you design a sales dashboard?

## Completion checklist
- [ ] I can clean and structure a raw dataset.
- [ ] I can write common formulas and lookup functions.
- [ ] I can build and explain a PivotTable.
- [ ] I can create a readable dashboard and state its key finding.
