# Statistics for Data Analytics

![Statistics](https://img.shields.io/badge/Skill-Statistics-8A63D2?style=for-the-badge)
![Level](https://img.shields.io/badge/Level-Foundations_to_Applied-blue?style=for-the-badge)

[![Descriptive](https://img.shields.io/badge/01-Descriptive-8A63D2?style=flat-square)](#3-descriptive-statistics) [![Probability](https://img.shields.io/badge/02-Probability-8A63D2?style=flat-square)](#5-probability) [![Inference](https://img.shields.io/badge/03-Inference-8A63D2?style=flat-square)](#8-statistical-inference) [![Practice](https://img.shields.io/badge/04-Practice-orange?style=flat-square)](#11-practice-and-business-cases)

**Roadmap:** [Home](../README.md) · [Python](../04-python/README.md) · [Business Analytics](../07-business-analytics/README.md)

## Why statistics matters
Statistics helps an analyst describe data, quantify variation, reason from samples, compare groups and communicate uncertainty. The objective is not memorising formulas; it is choosing a suitable method, checking assumptions and explaining what the result does and does not mean.

## 1. Data fundamentals
- Population, sample, observation, variable, parameter and statistic.
- Categorical vs numerical; discrete vs continuous.
- Nominal, ordinal, interval and ratio measurement scales.
- Cross-sectional, time-series, panel and event data.
- Sampling frame, census, sample size and representativeness.
- Sampling bias, survivorship bias, non-response and measurement error.

## 2. Sampling techniques
- Simple random, systematic, stratified, cluster and convenience sampling.
- Sampling with and without replacement.
- Sampling distribution and why a sample statistic varies.
- Standard error vs standard deviation.
- Sample size, precision, margin of error and practical constraints.

## 3. Descriptive statistics
### Central tendency
- Mean, median and mode.
- Weighted mean and when a simple average is misleading.
- Trimmed mean and robust summaries.

### Spread and position
- Minimum, maximum, range, variance and standard deviation.
- Quartiles, deciles, percentiles and IQR.
- Five-number summary and box plots.
- Coefficient of variation for relative variability when meaningful.

### Shape and unusual values
- Symmetric and skewed distributions.
- Positive/right skew and negative/left skew.
- Outliers vs data errors vs genuine rare events.
- IQR screening rule: below Q1 − 1.5 × IQR or above Q3 + 1.5 × IQR.
- Z-score: z = (x − mean) / standard deviation. A common flag is |z| > 3, but this is not a universal deletion rule.

## 4. Visualising distributions
- Frequency tables, bar charts and histograms.
- Histogram bin width and how it changes the apparent shape.
- Box plots, violin plots, density plots and ECDF awareness.
- Compare distributions across meaningful groups.
- Show sample size and avoid hiding important segments.

## 5. Probability
- Experiment, outcome, sample space and event.
- Complement, union, intersection and conditional probability.
- Mutually exclusive vs independent events.
- Addition and multiplication rules.
- Bayes' theorem and base-rate awareness.
- Expected value and variance of a random variable.

## 6. Probability distributions
- Discrete vs continuous random variables.
- PMF (probability mass function) vs PDF (probability density function); a PDF value is density, not the probability at a single point.
- CDF (cumulative distribution function).
- Bernoulli and binomial distributions.
- Poisson distribution and event-rate assumptions.
- Uniform and normal distributions.
- Exponential distribution awareness for waiting times.
- Standard normal distribution and z-scores.

## 7. Sampling distributions and CLT
- Distribution of a statistic across repeated samples.
- Central Limit Theorem: under suitable conditions, the sampling distribution of the sample mean approaches normality as sample size grows.
- CLT does not mean the original data becomes normally distributed.
- Standard error of a mean: s / √n (estimated).
- Conditions, dependence, skewness and sample size considerations.
- Bootstrap resampling as a practical alternative for some uncertainty estimates.

## 8. Statistical inference
### Estimation
- Point estimates and interval estimates.
- Confidence interval interpretation and confidence level.
- Margin of error and factors affecting interval width.
- Confidence intervals for means and proportions at a conceptual level.

### Hypothesis testing
- Null and alternative hypotheses.
- One-tailed vs two-tailed tests.
- Significance level (alpha), test statistic and p-value.
- Type I error, Type II error and statistical power.
- Statistical significance vs practical/business significance.
- Multiple testing and false discovery awareness.
- P-value is not the probability that the null hypothesis is true.

### Common tests
- One-sample and two-sample t-tests.
- Paired t-test vs independent t-test.
- Z-test awareness and conditions.
- Chi-square test of independence and goodness of fit.
- ANOVA for comparing multiple group means.
- Non-parametric alternatives awareness (Mann–Whitney, Wilcoxon, Kruskal–Wallis).
Always check assumptions, independence, measurement scale and study design.

## 9. Correlation and regression
- Covariance and Pearson correlation.
- Spearman rank correlation for monotonic relationships.
- Correlation range −1 to +1; association is not causation.
- Simple and multiple linear regression.
- Intercept, coefficient, residual, fitted value and R-squared.
- Residual plots, linearity, independence, homoscedasticity and residual distribution assumptions for inference.
- Multicollinearity, confounding, omitted variables and extrapolation risks.
- Interpret coefficients in business units, not only statistical language.

## 10. Experimentation and time-series foundations
- A/B testing: hypothesis, random assignment, control/treatment, primary metric and guardrail metrics.
- Sample ratio mismatch, contamination, novelty effects and peeking awareness.
- Absolute vs relative lift; confidence interval for difference.
- Time-series components: trend, seasonality, cycles and noise.
- Moving averages, rolling windows and period-over-period comparisons.
- Beware of seasonality and changing mix when comparing periods.

## 11. Practice and business cases
1. Summarise order values with mean, median, standard deviation and IQR.
2. Explain why median may represent a typical customer better for skewed spending.
3. Calculate z-scores and investigate flagged observations.
4. Use conditional probability to interpret a customer conversion scenario.
5. Simulate sample means and observe the CLT.
6. Interpret a 95% confidence interval in plain language.
7. Choose a test to compare conversion proportions or average handling times.
8. Interpret correlation without claiming causation.
9. Design an A/B test with one primary metric and guardrails.
10. Explain how seasonality can mislead a month-over-month comparison.

## 12. Interview questions
- Mean vs median; variance vs standard deviation.
- Population vs sample; standard deviation vs standard error.
- Explain skewness, IQR and z-score.
- PMF vs PDF vs CDF.
- Explain the Central Limit Theorem.
- What does a p-value mean? What does it not mean?
- Type I vs Type II error; power.
- Confidence interval interpretation.
- Which test compares two independent means, paired means or categorical association?
- Correlation vs causation; what is confounding?
- How would you test whether a new checkout flow improves conversion?

## Common cautions
Do not remove outliers automatically. Do not interpret a small p-value as a large business effect. Do not treat a confidence interval as a guarantee for an individual value. Do not infer causation from observational correlation. Check data quality, sampling and test assumptions before interpreting results.

## Completion checklist
- [ ] I can describe distributions and variability.
- [ ] I understand probability and common distributions.
- [ ] I can explain sampling, standard error and CLT.
- [ ] I can interpret confidence intervals and hypothesis tests.
- [ ] I can select a suitable test and state assumptions.
- [ ] I can explain correlation, regression and causal limitations.
