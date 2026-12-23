# Excel for Data Analytics

![Excel](https://img.shields.io/badge/Tool-Microsoft_Excel-217346?style=for-the-badge&logo=microsoftexcel&logoColor=white)
![Level](https://img.shields.io/badge/Level-Beginner_to_Advanced-blue?style=for-the-badge)

> A job-focused Excel handbook for Data Analyst, BI Analyst, MIS Executive and Reporting Analyst roles.

[![Foundations](https://img.shields.io/badge/01-Foundations-217346?style=flat-square)](#1-excel-foundations) [![Formulas](https://img.shields.io/badge/02-Formulas-217346?style=flat-square)](#2-formulas-and-functions) [![Analysis](https://img.shields.io/badge/03-Analysis-217346?style=flat-square)](#4-data-analysis) [![Projects](https://img.shields.io/badge/04-Projects-orange?style=flat-square)](#10-practical-projects)

**Roadmap:** [Home](../README.md) · [SQL](../02-sql/README.md) · [Statistics](../03-statistics/README.md) · [Projects](../projects/README.md)

## Learning outcomes
By completing this module, you should be able to import and structure raw data, write reliable formulas, clean data, analyse business performance with PivotTables, build useful dashboards, automate repeatable preparation with Power Query, and explain your work in an interview.

## 1. Excel foundations

### Workbook structure
- Workbook, worksheet, row, column, cell, range, name box, formula bar, ribbon.
- Cell addresses: A1, B5; ranges: A1:A10, A1:D10.
- Worksheet operations: insert, rename, move, copy, hide, group and protect sheets.
- File formats: XLSX, XLSM, XLSB, CSV, TXT. Understand that CSV stores values, not workbook formatting or multiple sheets.
- Navigation and productivity: Name Box, Go To (Ctrl+G), Find/Replace, Freeze Panes, Split, Zoom, status bar.

### Data types and storage
- Text, whole number, decimal, date, time, percentage, currency, logical values and blanks.
- Dates are stored as serial values; formatting changes display, not the underlying value.
- Distinguish a truly blank cell from a formula returning an empty string.
- Leading zeros in IDs, phone-like codes and postal codes should generally be preserved as text.
- Understand regional date formats and decimal separators.

### Data layout and Excel Tables
- One record per row, one field per column, one header row, no merged cells inside raw data.
- Convert a range to a Table with **Ctrl+T**.
- Table names, structured references, total row, automatic expansion and calculated columns.
- Sort and filter safely; multi-level sort; custom lists; remove duplicates only after identifying the business key.
- Data validation: lists, whole numbers, decimals, dates, text length and custom rules.
- Conditional formatting: duplicates, top/bottom, data bars, colour scales, icon sets and formula-based rules.

### References
- Relative: A1. Absolute: $A$1. Mixed: $A1 and A$1.
- F4 cycles reference styles while editing a formula.
- Understand copying formulas across rows and columns.
- Named ranges and structured Table references improve readability.

## 2. Formulas and functions

### Formula fundamentals
- Formula syntax, operators, precedence, parentheses and nested functions.
- Relative references and error checking.
- Common errors: #N/A, #VALUE!, #REF!, #DIV/0!, #NAME?, #NUM!, circular references.
- Use IFERROR deliberately; do not hide errors that should be investigated.

### Aggregation and conditional calculations
- SUM, AVERAGE, MIN, MAX, COUNT, COUNTA, COUNTBLANK, SUBTOTAL, AGGREGATE.
- SUMIF/SUMIFS, COUNTIF/COUNTIFS, AVERAGEIF/AVERAGEIFS.
- SUMPRODUCT for multi-condition and weighted calculations.
- SUBTOTAL for filtered lists; understand which function numbers include hidden rows.

### Logical functions
- IF, IFS, AND, OR, NOT, SWITCH, IFERROR, IFNA.
- Nested conditions, boundary conditions and default outcomes.
- Build readable formulas with LET where supported.

### Lookup and reference functions
- XLOOKUP: exact match by default, return values from either direction, not-found result.
- VLOOKUP and HLOOKUP: limitations and approximate-match risks.
- INDEX + MATCH and XMATCH.
- LOOKUP, CHOOSE, INDIRECT and OFFSET awareness; understand volatile-function risks.
- Two-way lookup and multiple-criteria lookup patterns.

### Text functions
- TRIM, CLEAN, SUBSTITUTE, REPLACE, LEFT, RIGHT, MID, LEN.
- FIND vs SEARCH; EXACT; TEXT, VALUE, TEXTJOIN, CONCAT, CONCATENATE.
- Split and combine names, codes and inconsistent labels.
- TEXTBEFORE, TEXTAFTER and TEXTSPLIT where available.

### Date and time functions
- DATE, YEAR, MONTH, DAY, HOUR, MINUTE, SECOND, TODAY, NOW.
- EOMONTH, EDATE, YEARFRAC, DATEDIF, WEEKDAY, WEEKNUM, NETWORKDAYS, WORKDAY.
- Calculate ageing, tenure, month-end, working days and month-over-month periods.
- Handle invalid dates and text dates safely.

### Dynamic array functions
- FILTER, SORT, SORTBY, UNIQUE, SEQUENCE, TAKE, DROP, CHOOSECOLS, VSTACK and HSTACK where supported.
- Spill ranges, #SPILL! errors and compatibility with older Excel versions.

### Statistical and financial functions
- MEDIAN, MODE.SNGL, STDEV.S, VAR.S, QUARTILE.INC, PERCENTILE.INC, RANK.EQ, CORREL.
- ROUND, ROUNDUP, ROUNDDOWN, ABS, MOD, INT.
- PMT, NPV, IRR and FV awareness for financial analysis.

## 3. Data cleaning and preparation
- Identify missing values, duplicates, inconsistent spelling, extra spaces and invalid records.
- Standardize case, dates, units, categories and currency.
- Text to Columns, Flash Fill, Find/Replace and Remove Duplicates.
- Understand why deleting every blank or duplicate row can destroy valid records.
- Keep a raw copy; record each cleaning rule and before/after row count.

## 4. Data analysis
- Sort, filter, custom sort and advanced filter.
- PivotTables: rows, columns, values, filters; summarise by sum, count, average, min and max.
- Show Values As: % of total, difference from, running total, rank and % difference.
- Group dates by month, quarter and year; group numeric values into bins.
- Calculated fields and calculated items: understand limitations and when source/helper columns are better.
- PivotCharts, slicers, timelines, report connections and refresh.
- Cross-tabulations and frequency distributions.

## 5. Charts and dashboard design
- Column/bar for category comparisons; line for time trends; scatter for relationships; histogram for distributions; combo chart when scales and meaning justify it.
- Avoid 3D charts, unnecessary pie charts and truncated axes that distort comparisons.
- Dashboard layout: title, reporting period, KPI cards, trend, category/segment comparison, filters and notes.
- Use consistent units, number formats, colours and labels.
- Add definitions, source, refresh date and caveats.
- Design for the stakeholder's decision, not decoration.

## 6. What-if analysis and advanced tools
- Goal Seek: find an input required to reach a target output.
- Scenario Manager: compare named sets of assumptions.
- Data Tables: one-variable and two-variable sensitivity analysis.
- Solver awareness: optimize an objective subject to constraints.
- Forecast Sheet and trendline awareness; understand assumptions.
- Formula auditing: Trace Precedents, Trace Dependents, Evaluate Formula, Show Formulas, Error Checking.
- Protect formulas and sheets appropriately without treating protection as data security.

## 7. Power Query in Excel
- Import from workbook, CSV, folder, text and supported databases.
- Understand query steps and Applied Steps.
- Set data types early; remove/rename columns; filter rows; replace values; split/merge columns.
- Append queries (stack rows) vs Merge queries (join columns).
- Group By, pivot/unpivot, fill down/up, remove errors and handle nulls.
- Parameters, folder combine, refresh and load destination.
- Understand query folding conceptually and why source-side processing can matter.
- Build repeatable transformations instead of repeating manual edits.

## 8. Business metrics and analytical patterns
- Gross sales = quantity × unit price.
- Discount amount = gross sales × discount rate.
- Net sales = gross sales − discount amount.
- Profit = net sales − cost; margin = profit / net sales.
- Average order value = net sales / distinct orders.
- Return rate, cancellation rate, contribution %, target variance and month-over-month growth.
- Weighted average: total weighted value / total weight. Do not average percentages blindly.
- Define numerator, denominator, grain, time period and exclusions for every KPI.

## 9. Practical exercises
1. Convert a raw sales range into a Table and apply data validation.
2. Calculate gross sales, discount, net sales, cost, profit and margin.
3. Use SUMIFS and COUNTIFS to answer category and monthly questions.
4. Clean customer names and product labels using text functions.
5. Retrieve product attributes with XLOOKUP and INDEX/MATCH.
6. Create a monthly PivotTable and show % of grand total.
7. Build a slicer-driven dashboard and reconcile its totals to source data.
8. Use Goal Seek to calculate the sales required to achieve a profit target.
9. Use Power Query to combine monthly CSV files and refresh the result.
10. Audit formulas and explain at least three data-quality issues.

## 10. Practical projects
- **Retail Sales & Profitability:** analyse sales, discount, net sales, cost, profit and margin by product, category and month.
- **MIS Monthly Reporting:** combine multiple monthly files, validate totals, prepare an exception report and management summary.
- **Inventory Monitoring:** stock on hand, reorder flags, stock cover and slow-moving items.

Each project must include a problem statement, data dictionary, cleaning log, KPI definitions, workbook, findings and limitations.

## 11. Interview preparation
Prepare to explain:
1. Relative, absolute and mixed references.
2. XLOOKUP vs VLOOKUP vs INDEX/MATCH.
3. SUMIF vs SUMIFS; COUNTIF vs COUNTIFS.
4. IF vs IFS; IFERROR vs IFNA.
5. Excel Table vs normal range.
6. PivotTable refresh, grouping, slicers and Show Values As.
7. Power Query Merge vs Append.
8. How to find duplicates without deleting valid transactions.
9. How to calculate weighted average and profit margin correctly.
10. How would you investigate a sudden fall in monthly sales?

### Scenario-based questions
- A manager reports that Excel revenue does not match the Power BI total. How do you reconcile it?
- A lookup returns #N/A for a product that appears to exist. What would you inspect?
- A monthly report arrives as 12 separate CSV files. How would you automate consolidation?
- A dashboard total changes after filtering. How do you explain whether that is expected?

## 12. Common mistakes
- Mixing text dates and true date values.
- Using approximate lookup unintentionally.
- Forgetting absolute references.
- Summing a percentage or averaging ratios incorrectly.
- Removing duplicates without understanding transaction grain.
- Building charts before validating the metric.
- Hardcoding values that should be calculated or parameterized.
- Hiding errors with IFERROR without investigating their cause.

## 13. Completion checklist
- [ ] I can structure and validate raw data.
- [ ] I can use core, logical, lookup, text, date and dynamic-array functions.
- [ ] I can explain references and formula errors.
- [ ] I can build PivotTables, PivotCharts, slicers and a dashboard.
- [ ] I can use What-if Analysis and Goal Seek.
- [ ] I can build a repeatable Power Query workflow.
- [ ] I can reconcile KPIs and explain business findings without a tutorial.

**Next:** Complete the Excel exercises and project before moving to [SQL](../02-sql/README.md).
