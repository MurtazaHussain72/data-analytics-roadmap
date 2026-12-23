# Power BI and DAX for Business Intelligence

![Power BI](https://img.shields.io/badge/Power_BI-F2C811?style=for-the-badge&logo=powerbi&logoColor=black)
![Level](https://img.shields.io/badge/Level-Beginner_to_Advanced-blue?style=for-the-badge)

[![Power Query](https://img.shields.io/badge/01-Power_Query-F2C811?style=flat-square)](#1-power-query) [![Model](https://img.shields.io/badge/02-Data_Model-F2C811?style=flat-square)](#2-data-modelling) [![DAX](https://img.shields.io/badge/03-DAX-F2C811?style=flat-square)](#4-dax) [![Projects](https://img.shields.io/badge/04-Projects-orange?style=flat-square)](#11-practical-projects)

**Roadmap:** [Home](../README.md) · [Business Analytics](../07-business-analytics/README.md) · [Visualization](../09-data-visualization/README.md)

## Learning outcomes
Connect and transform data, design a reliable semantic model, write DAX measures, build interactive reports, validate KPIs and improve report usability and performance.

## 1. Power Query
- Connect to Excel, CSV, folders, databases and supported services.
- Power Query Editor, Applied Steps and query properties.
- Data types, locale, headers, remove/keep columns and filter rows.
- Replace values, split/merge columns, trim/clean and extract text.
- Remove duplicates and errors with explicit business rules.
- Merge queries (join columns) vs Append queries (stack rows).
- Group By, pivot, unpivot, fill down/up and conditional columns.
- Parameters, functions and combine files from folders.
- Query folding: understand which transformations can be pushed to the source.
- Refresh behaviour, credentials and privacy levels.

## 2. Data modelling
- Fact tables vs dimension tables.
- Grain: what one fact row represents.
- Star schema and why it supports understandable reporting.
- Dimensions: Date, Product, Customer, Geography and other descriptive entities.
- Surrogate keys, primary keys and foreign keys.
- One-to-many, one-to-one and many-to-many relationships.
- Active vs inactive relationships; USERELATIONSHIP awareness.
- Single vs both-direction filter propagation.
- Role-playing date dimensions and inactive date relationships.
- Avoid ambiguous paths and unnecessary bidirectional filtering.
- Hide technical columns; mark a proper date table.
- Snowflake schema awareness and when denormalisation helps reporting.

## 3. Power BI report development
- Desktop workflow: Get Data, Transform, Model, Report and Publish.
- Visuals: cards, tables, matrix, bar/column, line, scatter, waterfall, decomposition tree and maps where appropriate.
- Slicers, page/report/visual filters and filter pane.
- Drill-down vs drill-through; report page tooltips.
- Bookmarks, buttons, navigation and selection pane.
- Edit interactions and sync slicers.
- Conditional formatting, dynamic titles and field parameters awareness.
- Themes, accessibility, alt text, keyboard navigation and mobile layout.
- Publish, workspaces, apps, refresh and gateway concepts.

## 4. DAX
### Fundamentals
- Calculated columns vs measures vs calculated tables.
- Row context and filter context.
- Context transition and CALCULATE.
- Implicit vs explicit measures; prefer explicit measures for governed metrics.
- Variables with VAR/RETURN and readable measure design.

### Core functions
- SUM, AVERAGE, MIN, MAX, COUNTROWS, DISTINCTCOUNT.
- SUMX, AVERAGEX and iterator concepts.
- DIVIDE, IF, SWITCH, COALESCE.
- FILTER, ALL, ALLEXCEPT, ALLSELECTED, REMOVEFILTERS, VALUES, DISTINCT, SELECTEDVALUE.
- RELATED and RELATEDTABLE.
- ISBLANK and error/blank handling.

### Filter context and evaluation
- How slicers, rows, columns and visual filters affect a measure.
- CALCULATE modifies filter context.
- Filter arguments, context transition and evaluation order at a conceptual level.
- Why totals may not equal the sum of visible row results.
- When to use REMOVEFILTERS, ALL or ALLSELECTED.
- Avoid unnecessary FILTER over entire tables when a simple filter argument is clearer.

### Time intelligence
- Proper date table with continuous dates and correct relationships.
- Mark as date table where required.
- TOTALYTD, DATESYTD, SAMEPERIODLASTYEAR, DATEADD, DATESMTD and DATESQTD.
- Previous month, month-over-month, year-over-year and rolling-period calculations.
- Fiscal calendars and incomplete-period comparisons.
- Time intelligence depends on model and date coverage.

### Advanced DAX awareness
- Virtual tables, iterators and table expressions.
- RANKX, TOPN, SUMMARIZE, ADDCOLUMNS, CALCULATETABLE.
- Calculation groups awareness.
- Dynamic format strings and field parameters awareness.
- Performance implications of complex iterators and filter expressions.

## 5. Essential measure patterns
```dax
Net Sales =
SUMX(
    Sales,
    Sales[Quantity] * Sales[Unit Price] * (1 - Sales[Discount Rate])
)

Order Count =
DISTINCTCOUNT(Sales[Order ID])

Average Order Value =
DIVIDE([Net Sales], [Order Count])

Profit =
[Net Sales] - [Total Cost]

Profit Margin =
DIVIDE([Profit], [Net Sales])
```
Assumptions: Sales is at order-line grain; discount is a decimal rate; costs are defined at compatible grain. Validate against source totals.

## 6. Security and governance
- Row-Level Security (RLS): roles, DAX filters and testing as role.
- Static vs dynamic RLS awareness.
- Object-Level Security awareness.
- Workspace roles and least-privilege access.
- Sensitivity labels, certified/promoted datasets and endorsement awareness.
- Never publish confidential data or credentials.

## 7. Performance and troubleshooting
- Performance Analyzer and visual-level diagnosis.
- Reduce unnecessary columns and high-cardinality fields.
- Prefer star schema and sensible relationships.
- Understand Import vs DirectQuery vs Direct Lake at a high level.
- Query folding and source-side transformations.
- DAX Studio and VertiPaq Analyzer awareness.
- Avoid excessive visuals, complex calculated columns and expensive measures.
- Validate refresh errors, relationship issues and unexpected blanks.

## 8. Dashboard design
- Start with stakeholder and business questions.
- Page 1: executive overview and headline KPIs.
- Page 2: product/category or operational drivers.
- Page 3: customer/region/segment analysis.
- Use consistent slicers, titles, units and date context.
- Avoid clutter and redundant visuals.
- Add definitions, source notes, refresh timestamp and caveats.

## 9. Validation and reconciliation
- Reconcile row counts and totals with SQL/Excel.
- Test measures under multiple slicer combinations.
- Verify filter direction and inactive relationship logic.
- Test totals, blank categories, zero denominators and date boundaries.
- Compare KPI definitions with a metric dictionary.

## 10. Interview questions
- Power Query vs DAX.
- Calculated column vs measure.
- Row context vs filter context.
- What does CALCULATE do?
- SUM vs SUMX.
- What is context transition?
- What is a star schema and why use it?
- Why can a total differ from visible row sums?
- Active vs inactive relationships.
- How does RLS work?
- How would you optimize a slow report?

## 11. Practical projects
- Retail sales dashboard with sales, profit, margin and discount analysis.
- Hotel cancellation dashboard with segment and monthly views.
- Airport network dashboard with connectivity by airport, region and country.
- Operations dashboard with throughput, SLA and cycle-time metrics.

## Completion checklist
- [ ] I can transform data in Power Query.
- [ ] I can design a star schema with correct relationships.
- [ ] I can explain row context, filter context and CALCULATE.
- [ ] I can write measures and time-intelligence calculations.
- [ ] I can build accessible multi-page reports with navigation.
- [ ] I can test RLS and reconcile report metrics.
- [ ] I can diagnose basic performance issues.
