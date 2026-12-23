# Data Cleaning and Exploratory Data Analysis (EDA)

## Objective
Turn raw data into a trustworthy analysis dataset, then explore patterns, anomalies, relationships, and possible business explanations.

## Phase 1: Understand the data
- Identify source, owner, extraction date, and business context.
- Understand the unit of observation (grain).
- Read the data dictionary and metric definitions.
- Record row count, column count, data types, date coverage, and key fields.
- Identify sensitive fields before sharing data.

## Phase 2: Profile data quality
- Completeness: missing values by column and important segments.
- Uniqueness: duplicate IDs and duplicate records.
- Validity: values within accepted ranges and allowed categories.
- Consistency: spelling, units, date formats, currency, and naming.
- Accuracy: compare selected values with trusted records where possible.
- Timeliness: stale extracts and delayed updates.

## Phase 3: Clean with explicit rules
Convert dates and numeric columns carefully. Standardize category labels and whitespace. Investigate missing values before imputing or dropping. Investigate outliers; distinguish errors from genuine rare events. Resolve duplicates using a business key and explicit survivor rule. Check impossible dates, negative quantities, invalid codes, and inconsistent units. Keep an audit trail and record row counts before and after.

## Phase 4: Explore
**Univariate:** counts and proportions for categories; histograms, box plots, summary statistics, time coverage, and missingness for numerical/time fields.

**Bivariate:** category comparisons, cross-tabulations, scatter plots, correlation, trends, and segment-wise metrics.

**Multivariate:** segment combinations, cohort and funnel analysis, interactions, and potential confounders. Do not interpret correlation as causation.

## Phase 5: Communicate findings
For each finding state: observation; evidence (metric, period, sample size, comparison); interpretation (label hypotheses); business implication; next step to validate or test.

## Example quality checks
```python
import pandas as pd

df = pd.read_csv("orders.csv")
print("Shape:", df.shape)
print(df.dtypes)
print(df.isna().sum().sort_values(ascending=False))
print("Exact duplicate rows:", df.duplicated().sum())
print("Duplicate order IDs:", df["order_id"].duplicated().sum())
```

## EDA deliverables
Data overview and dictionary; quality assessment; cleaning decisions and impact; business questions; analysis notebook or SQL; visuals with metric definitions; findings, limitations, and recommendations.

## Practice tasks
1. Profile a messy dataset and produce a quality summary.
2. Create a cleaning log with rule, reason, row impact, and validation.
3. Compare distributions before and after cleaning.
4. Investigate three outliers with business context.
5. Write 10 business questions before creating charts.
6. Produce five evidence-backed findings and list what the data cannot establish.

## Completion checklist
- [ ] I can identify dataset grain and key fields.
- [ ] I can quantify data-quality issues.
- [ ] I can justify cleaning decisions.
- [ ] I can perform univariate, bivariate, and multivariate EDA.
- [ ] I can communicate findings with limitations and evidence.
