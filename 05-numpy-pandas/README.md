# NumPy and Pandas

## Why these libraries matter
NumPy provides efficient numerical arrays and vectorized operations. Pandas provides labelled Series and DataFrames for cleaning, transforming, joining, and summarizing tabular data.

## NumPy learning sequence
- Arrays, dimensions, shape, and dtype.
- Creating arrays and selecting elements.
- Slicing, boolean masks, and fancy indexing.
- Vectorization and broadcasting.
- Aggregations and axis.
- Missing numerical values and NaN.
- Random number generation and reproducibility.

```python
import numpy as np
values = np.array([10, 20, 30, 40], dtype=float)
print(values.mean())
print(values[values >= 25])
```

## Pandas learning sequence
### Inspect
read_csv, read_excel, read_json, head, tail, sample, info, describe, shape, columns, dtypes, nunique.

### Select and filter
Column selection, loc, iloc, boolean conditions, query, isin, sorting, and ranking.

### Transform
Create and rename columns, assign, map, replace, astype, to_datetime, string and datetime accessors. Use apply when vectorized alternatives are not suitable.

### Aggregate and combine
groupby, agg, value_counts, pivot_table, merge, join, concat, melt, and pivot. Validate merge cardinality where supported.

### Data quality and export
isna, notna, fillna, dropna, duplicated, drop_duplicates. Validate ranges and categories. Export with to_csv and to_excel. Preserve raw data and record transformation steps.

## Example workflow
```python
import pandas as pd

sales = pd.read_csv("sales.csv")
sales["order_date"] = pd.to_datetime(sales["order_date"], errors="coerce")
sales["quantity"] = pd.to_numeric(sales["quantity"], errors="coerce")
sales["unit_price"] = pd.to_numeric(sales["unit_price"], errors="coerce")

clean = sales.drop_duplicates().copy()
clean["gross_sales"] = clean["quantity"] * clean["unit_price"]
monthly = (
    clean.dropna(subset=["order_date"])
         .assign(month=lambda d: d["order_date"].dt.to_period("M"))
         .groupby("month", as_index=False)["gross_sales"]
         .sum()
)
print(monthly.head())
```
This is illustrative. Decide whether duplicate rows are true duplicates before removing them, and document dropped records.

## Practice tasks
1. Load a CSV and describe dimensions and data types.
2. Filter orders for a date range and category.
3. Calculate monthly sales with groupby.
4. Merge orders with a product lookup and check unmatched keys.
5. Create a pivot table of category by month.
6. Find missing values and duplicate business keys.
7. Export a clean dataset and summary table.

## Common mistakes
Confusing loc with iloc; using row-wise apply where vectorized operations are clearer; forgetting merge keys can duplicate rows; misunderstanding copies and views; treating every repeated row as an accidental duplicate; ignoring date and timezone parsing.

## Interview questions
1. Series vs DataFrame?
2. NumPy array vs Python list?
3. What is broadcasting?
4. loc vs iloc?
5. merge vs concat?
6. What does groupby do?
7. How do you find missing values and duplicates?

## Completion checklist
- [ ] I can inspect and filter a DataFrame.
- [ ] I can clean types, missing values, and duplicates with documented rules.
- [ ] I can group, pivot, merge, and reshape data.
- [ ] I can use NumPy arrays and vectorized calculations.
- [ ] I can produce a reproducible analysis notebook.
