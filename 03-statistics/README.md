# Statistics for Data Analytics

## Why statistics matters
Statistics helps analysts describe data, understand variation, evaluate evidence, and communicate uncertainty. It prevents every observed difference from being treated as a meaningful business effect.

## Learning sequence
### Data and measurement
- Population vs sample; observation and variable.
- Categorical vs numerical data.
- Nominal, ordinal, interval, and ratio scales.
- Cross-sectional vs time-series data.
- Sampling frames and sampling bias.

### Descriptive statistics
- Mean, median, mode.
- Minimum, maximum, range.
- Variance and standard deviation.
- Quartiles, percentiles, and interquartile range (IQR).
- Frequency distributions, skewness, outliers, weighted averages.

### Probability
- Events, sample spaces, conditional probability.
- Independence and mutually exclusive events.
- Addition and multiplication rules.
- Bayes' theorem and expected value.

### Distributions and sampling
- Normal, binomial, and Poisson distributions.
- Probability mass function vs probability density function.
- Sampling distribution and Central Limit Theorem.
- Standard error and confidence intervals.

### Inference
- Null and alternative hypotheses.
- Significance level and p-value.
- Type I and Type II errors; statistical power.
- t-tests and chi-square tests.
- Correlation vs causation.
- Practical vs statistical significance.

### Regression basics
- Correlation coefficient.
- Simple and multiple linear regression.
- Coefficients, residuals, and R-squared.
- Assumptions, confounding, and omitted-variable bias.

## Useful formulas
Mean: x̄ = (sum of observations) / n

Sample variance: s² = Σ(xᵢ − x̄)² / (n − 1)

Standard score: z = (x − μ) / σ

Interquartile range: IQR = Q3 − Q1

A common exploratory rule flags values below Q1 − 1.5(IQR) or above Q3 + 1.5(IQR). This is a screening rule, not proof of an error.

## Business examples
- Median order value may describe a typical customer better than mean when spending is skewed.
- A confidence interval communicates uncertainty around an estimated conversion rate.
- A two-group test can help evaluate whether a process changes average handling time.
- Correlation between advertising spend and sales does not prove advertising caused the increase.

## Practice tasks
1. Calculate mean, median, standard deviation, quartiles, and IQR for sales.
2. Compare mean and median for a skewed distribution.
3. Simulate repeated samples and observe sample means.
4. Interpret a confidence interval in plain language.
5. Choose a suitable test for comparing means or proportions and state assumptions.
6. Interpret correlation without claiming causation.

## Important cautions
A small p-value does not measure effect size or business importance. A confidence interval is not a guarantee about an individual observation. Investigate outliers before removing them. Statistical significance depends on sample size and assumptions. Observational data may contain confounding and selection bias.

## Interview questions
1. Mean vs median?
2. Population vs sample?
3. What does standard deviation describe?
4. Explain the Central Limit Theorem.
5. What is a p-value?
6. Type I vs Type II error?
7. Correlation vs causation?
8. Why can a large sample make a tiny effect statistically significant?

## Completion checklist
- [ ] I can summarize a numerical distribution.
- [ ] I can explain spread, skewness, and outliers.
- [ ] I understand probability and sampling.
- [ ] I can interpret confidence intervals and p-values carefully.
- [ ] I can state assumptions and limitations of a statistical method.
