# Data Cleaning and Exploratory Data Analysis (EDA)

![EDA](https://img.shields.io/badge/Skill-Data_Cleaning_%26_EDA-0A7EA4?style=for-the-badge)
![Level](https://img.shields.io/badge/Level-Foundations_to_Applied-blue?style=for-the-badge)

[![Profile](https://img.shields.io/badge/01-Profile-0A7EA4?style=flat-square)](#1-understand-and-profile-data) [![Clean](https://img.shields.io/badge/02-Clean-0A7EA4?style=flat-square)](#3-cleaning-workflow) [![EDA](https://img.shields.io/badge/03-Explore-0A7EA4?style=flat-square)](#6-exploratory-data-analysis) [![Projects](https://img.shields.io/badge/04-Projects-orange?style=flat-square)](#11-practical-projects)

**Roadmap:** [Home](../README.md) · [Python](../04-python/README.md) · [NumPy & Pandas](../05-numpy-pandas/README.md) · [Statistics](../03-statistics/README.md)

## Objective
Convert raw data into a trustworthy analysis dataset, then investigate patterns, anomalies, relationships and business questions. Cleaning decisions must be explainable and reproducible.

## 1. Understand and profile data
- Identify source, owner, extraction date, refresh frequency and business context.
- Read the data dictionary and understand each field.
- Identify row grain, primary/business keys and relationships.
- Record row count, column count, data types, date coverage and unique values.
- Separate identifiers, measures, dimensions, dates and free text.
- Identify personal, confidential or sensitive fields before sharing.

## 2. Data quality dimensions
- **Completeness:** missing values and coverage.
- **Uniqueness:** duplicate records and duplicate business keys.
- **Validity:** values follow accepted formats, ranges and categories.
- **Consistency:** units, spelling, date formats and definitions align.
- **Accuracy:** compare to trusted source records when possible.
- **Timeliness:** data is current enough for the decision.
- **Integrity:** relationships and keys are valid.

## 3. Cleaning workflow
1. Preserve immutable raw input and create a working copy.
2. Profile before changing values.
3. Fix data types and parsing issues.
4. Standardise text, categories, units and dates.
5. Investigate missing values and decide whether to retain, impute, flag or exclude.
6. Investigate duplicates using business keys and survivor rules.
7. Investigate outliers and impossible values with domain context.
8. Validate business rules and relationships.
9. Compare before/after row counts and metric totals.
10. Record every rule, reason and impact in a cleaning log.

## 4. Missing data
- Distinguish blank, NULL, NaN, zero, unknown, not applicable and not recorded.
- Missing completely at random, missing at random and missing not at random concepts.
- Row/column deletion: conditions and risks.
- Imputation with mean, median, mode, group statistic or forward/back fill where justified.
- Add missingness indicators when absence itself may matter.
- Never replace all missing values with zero without a business reason.

## 5. Duplicates, validity and outliers
- Exact duplicate rows vs duplicate business identifiers.
- Composite keys and repeated legitimate transactions.
- Define which record survives: latest update, valid status or source priority.
- Validate dates, numeric ranges, category lists, units and cross-field logic.
- Outlier detection: IQR, z-score, percentile and visual inspection.
- Treat outliers as investigation candidates, not automatic deletions.
- Use domain rules to distinguish genuine extreme behaviour from errors.

## 6. Exploratory Data Analysis
### Univariate
- Frequency and proportion tables for categorical fields.
- Mean, median, mode, range, variance, standard deviation, quartiles and IQR.
- Histogram, box plot, bar chart and missingness plot.
- Distribution shape, skewness and unusual values.

### Bivariate
- Numeric vs numeric: scatter plot, correlation and trend.
- Category vs numeric: grouped summaries, box plots and distributions.
- Category vs category: cross-tabulation and proportions.
- Time vs metric: trend, seasonality and period comparisons.
- Compare sample sizes and uncertainty across groups.

### Multivariate
- Segment combinations, cohort and funnel analysis.
- Interactions and confounding variables.
- Correlation matrix with careful interpretation.
- Stratified comparisons to identify mix effects.
- Avoid causal claims from observational patterns.

## 7. Feature engineering
- Date parts, tenure, recency, frequency and monetary features.
- Ratios and per-unit metrics with valid denominators.
- Binning and category consolidation.
- Flags for business rules and exceptions.
- Avoid data leakage: do not use information unavailable at the prediction/decision time.
- Keep original fields and document derived-field definitions.

## 8. EDA question framework
Before charting, ask:
- What is the unit of analysis?
- What outcome or KPI matters?
- What is the time period and comparison?
- Which segments may behave differently?
- What data-quality issues could distort the result?
- What alternative explanations or confounders exist?
- What decision could this analysis support?

## 9. Example quality checks
```python
import pandas as pd

df = pd.read_csv("orders.csv")
print("Shape:", df.shape)
print(df.dtypes)
print(df.isna().sum().sort_values(ascending=False))
print("Exact duplicate rows:", df.duplicated().sum())
print("Duplicate order IDs:", df["order_id"].duplicated().sum())
```

A duplicate order ID may be valid if the table is at order-line grain. Understand the data model before removing it.

## 10. EDA deliverables
- Dataset overview and data dictionary.
- Data quality report with quantified issues.
- Cleaning log and before/after row counts.
- Business questions and metric definitions.
- Reproducible SQL or notebook.
- Visuals and evidence-backed findings.
- Limitations, assumptions and recommendations.

## 11. Practical projects
- Profile and clean a retail sales dataset.
- Investigate hotel cancellation patterns and segment differences.
- Audit missing airport codes and connectivity fields in an airport dataset.
- Produce a repeatable data-quality report for monthly files.

## 12. Interview questions
- What is data profiling?
- How do you decide whether to drop or impute missing values?
- Exact duplicates vs duplicate business keys?
- How do you detect and treat outliers?
- Explain univariate, bivariate and multivariate analysis.
- What is data leakage?
- How do you validate a merge?
- How do you prove that cleaning did not unexpectedly change business totals?

## Completion checklist
- [ ] I can explain dataset grain, keys and fields.
- [ ] I can quantify data quality across key dimensions.
- [ ] I can justify missing-value, duplicate and outlier decisions.
- [ ] I can perform univariate, bivariate and multivariate EDA.
- [ ] I can engineer useful features without leakage.
- [ ] I can communicate findings, uncertainty and limitations.
