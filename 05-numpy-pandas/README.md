# NumPy and Pandas for Data Analysis

![NumPy](https://img.shields.io/badge/NumPy-013243?style=for-the-badge&logo=numpy&logoColor=white) ![Pandas](https://img.shields.io/badge/Pandas-150458?style=for-the-badge&logo=pandas&logoColor=white)
![Level](https://img.shields.io/badge/Level-Beginner_to_Advanced-blue?style=for-the-badge)

[![NumPy](https://img.shields.io/badge/01-NumPy-150458?style=flat-square)](#1-numpy) [![Pandas](https://img.shields.io/badge/02-Pandas-150458?style=flat-square)](#2-pandas) [![Joins](https://img.shields.io/badge/03-Combining_Data-150458?style=flat-square)](#8-combining-and-reshaping-data) [![Projects](https://img.shields.io/badge/04-Projects-orange?style=flat-square)](#13-practical-projects)

**Roadmap:** [Home](../README.md) · [Python](../04-python/README.md) · [Data Cleaning & EDA](../06-data-cleaning-eda/README.md)

## Learning outcomes
Use NumPy arrays for numerical computation and Pandas for importing, inspecting, cleaning, transforming, joining, aggregating and exporting tabular data.

## 1. NumPy
### Arrays and structure
- ndarray, dimensions, shape, size, dtype and itemsize.
- Create arrays with array, arange, linspace, zeros, ones, full, eye and random generators.
- Reshape, flatten, ravel, transpose and expand/squeeze dimensions.
- Indexing, slicing, boolean masks and fancy indexing.

### Computation
- Vectorization and element-wise operations.
- Broadcasting rules and shape compatibility.
- Aggregations: sum, mean, median, std, min, max, percentile.
- axis=0 vs axis=1; understand which dimension is reduced.
- Sorting, unique, where, select, concatenate, stack and split.
- NaN handling: isnan, nanmean and related functions.
- Random Generator API and reproducibility with seeds.
- Views vs copies and memory awareness.

```python
import numpy as np

values = np.array([10, 20, 30, 40], dtype=float)
print(values.mean())
print(values[values >= 25])
print(values * 1.10)  # vectorized 10% increase
```

## 2. Pandas
### Core objects
- Series, DataFrame and Index.
- Index labels vs positional locations.
- Create DataFrames from dictionaries, lists and arrays.
- Inspect shape, columns, index, dtypes, info, describe, head, tail and sample.

### Import and export
- read_csv, read_excel, read_json, read_sql and supported formats.
- Parse dates, choose columns, set index, specify dtypes and handle encoding.
- to_csv, to_excel and export without accidental index columns.
- Large-file options: chunksize, selected columns and suitable dtypes.

### Selection and filtering
- Select columns and column lists.
- loc for label-based selection; iloc for position-based selection.
- Boolean masks, multiple conditions, isin, between and query.
- Sorting with sort_values and sort_index.
- Reset/set index and understand index alignment.

### Transformation
- Create, rename and drop columns.
- assign, astype, to_numeric, to_datetime.
- map for Series mapping; replace for value replacement.
- apply for custom logic when vectorized alternatives are not suitable.
- String accessor .str and datetime accessor .dt.
- cut and qcut for bins and quantiles.
- clip, where, mask and np.select.

## 3. Missing values and duplicates
- isna, notna, isnull, notnull and missingness summaries.
- fillna with constants, group statistics, forward/back fill and interpolation where justified.
- dropna with subset/how/thresh; understand row-loss impact.
- duplicated and drop_duplicates with subset and keep.
- Missing-not-at-random awareness; missingness can carry business meaning.
- Never remove duplicates before understanding transaction grain and keys.

## 4. Grouping and aggregation
- value_counts, groupby and agg.
- Multiple aggregations and named aggregation.
- transform vs aggregate vs filter.
- size vs count; count excludes missing values.
- rank, cumcount, cumsum, cummin, cummax and pct_change.
- Rolling, expanding and resample for time-series summaries.
- Weighted averages using numerator and denominator sums.

## 5. Combining datasets
- merge: inner, left, right and outer joins.
- Validate merge cardinality: one_to_one, one_to_many, many_to_one where applicable.
- indicator=True to inspect matched/unmatched records.
- concat rows vs columns; keys and ignore_index.
- join on index; merge_asof awareness for nearest time matches.
- Check row counts, key uniqueness and unmatched records after combining.

## 6. Reshaping data
- pivot vs pivot_table.
- melt wide-to-long.
- stack and unstack.
- crosstab for frequency tables.
- MultiIndex creation, selection, reset_index and sort_index.
- Long vs wide data and choosing the appropriate structure.

## 7. Dates and time-series
- to_datetime and errors handling.
- .dt.year, month, day, day_name, quarter and date components.
- Periods, timestamps, time zones and localization/conversion awareness.
- Resample by day, week, month, quarter.
- Rolling and expanding windows.
- Shift, diff and pct_change.
- Missing periods and calendar alignment.

## 8. Combining and reshaping data
- Create analysis-ready fact tables from transaction and lookup tables.
- Validate keys and grain before merging.
- Avoid suffix confusion and overlapping columns.
- Reconcile totals before and after transformation.

## 9. Performance and memory
- Prefer vectorized operations over unnecessary row loops.
- Use suitable numeric/category dtypes.
- Avoid repeated concatenation inside loops; collect then concat.
- Copy/view behaviour and chained assignment awareness.
- Process large data in chunks or push aggregation into SQL when appropriate.
- Profile performance before optimizing.

## 10. Example workflow
```python
import pandas as pd

sales = pd.read_csv("sales.csv")
sales["order_date"] = pd.to_datetime(sales["order_date"], errors="coerce")
sales["quantity"] = pd.to_numeric(sales["quantity"], errors="coerce")
sales["unit_price"] = pd.to_numeric(sales["unit_price"], errors="coerce")

# Inspect quality before deciding what to remove.
print(sales.shape)
print(sales.isna().sum())

clean = sales.drop_duplicates().copy()
clean["gross_sales"] = clean["quantity"] * clean["unit_price"]

monthly = (
    clean.dropna(subset=["order_date"])
         .assign(month=lambda d: d["order_date"].dt.to_period("M"))
         .groupby("month", as_index=False)
         .agg(revenue=("gross_sales", "sum"),
              orders=("order_id", "nunique"))
)
print(monthly.head())
```

This example is illustrative. Confirm what constitutes a duplicate and define revenue and order grain before using the result.

## 11. Practice exercises
1. Load a CSV and inspect shape, types, unique counts and missingness.
2. Filter orders by date, region and category.
3. Create revenue and profit columns using vectorized calculations.
4. Group sales by month and category.
5. Merge orders with product and customer lookups; validate keys.
6. Find duplicate IDs and unmatched records.
7. Reshape a monthly report from wide to long.
8. Calculate rolling 3-month revenue and month-over-month growth.
9. Export a clean file and a separate summary.
10. Repeat the workflow on a dataset too large for comfortable manual Excel work.

## 12. Interview questions
- NumPy array vs Python list.
- What is broadcasting?
- What does axis=0 or axis=1 mean?
- Series vs DataFrame.
- loc vs iloc.
- apply vs map vs vectorized operations.
- merge vs concat; pivot vs pivot_table.
- transform vs agg.
- How do you validate merge cardinality?
- How do you handle missing values and duplicates?
- How do you process a large CSV efficiently?

## 13. Practical projects
- Retail sales analysis notebook.
- Hotel booking cleaning and cancellation analysis.
- Airport dataset quality profiling and regional aggregation.
- Monthly CSV consolidation and automated reporting.

## Completion checklist
- [ ] I understand NumPy arrays, shape, dtype, broadcasting and axis.
- [ ] I can import, inspect, select and filter DataFrames.
- [ ] I can clean types, missing values and duplicates with documented rules.
- [ ] I can group, transform, merge, pivot and reshape data.
- [ ] I can analyse dates and time-series data.
- [ ] I can validate results and produce a reproducible notebook.
