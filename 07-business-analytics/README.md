# Business Analytics for Data Analysts

![Business Analytics](https://img.shields.io/badge/Skill-Business_Analytics-FF8C00?style=for-the-badge)
![Focus](https://img.shields.io/badge/Focus-Decisions_%26_KPIs-blue?style=for-the-badge)

[![Metrics](https://img.shields.io/badge/01-Metrics-FF8C00?style=flat-square)](#2-kpi-and-metric-design) [![Customers](https://img.shields.io/badge/02-Customers-FF8C00?style=flat-square)](#5-customer-analytics) [![Operations](https://img.shields.io/badge/03-Operations-FF8C00?style=flat-square)](#7-operations-and-inventory-analytics) [![Projects](https://img.shields.io/badge/04-Cases-orange?style=flat-square)](#11-practical-business-cases)

**Roadmap:** [Home](../README.md) · [Statistics](../03-statistics/README.md) · [Power BI & DAX](../08-power-bi-dax/README.md)

## Purpose
Business analytics connects data to decisions. An analyst must understand the process behind the numbers, define metrics consistently, investigate drivers and communicate what action the evidence supports.

## 1. Start with the business problem
- Who is the stakeholder and what decision is required?
- What process or customer journey is being measured?
- What does success mean and how is it measured?
- Define scope, period, population, exclusions and comparison.
- Convert vague requests into measurable questions.
- Distinguish symptoms, root causes and hypotheses.

## 2. KPI and metric design
- Metric vs KPI vs target vs benchmark.
- Leading vs lagging indicators.
- Numerator, denominator, unit, grain, period, owner and refresh frequency.
- Absolute change vs percentage change vs percentage-point change.
- Gross vs net, average vs weighted average, rate vs count.
- Metric trees and driver decomposition.
- KPI dictionary and data lineage.

### Example: cancellation rate
Cancellation rate = eligible cancelled bookings / eligible bookings × 100.
Define whether the denominator includes created, confirmed or eligible bookings. Document treatment of test records, duplicates, modifications and missing statuses.

## 3. Revenue and profitability analytics
- Gross sales, discounts, returns, net sales and revenue recognition caveats.
- Cost of goods sold, gross profit, operating costs and net profit.
- Gross margin and net margin.
- Average order value, units per transaction and revenue per customer.
- Contribution margin and product/category mix.
- Discount depth, discount rate and margin impact.
- Price-volume-mix decomposition awareness.
- Actual vs target, budget and prior-period variance.

## 4. Sales and marketing analytics
- Lead volume, qualified leads, conversion and win rate.
- Funnel stages, conversion rate and drop-off.
- Acquisition cost, return on ad spend and customer acquisition cost.
- Channel, campaign and regional performance.
- Sales pipeline value, stage ageing and forecast accuracy.
- Seasonality and cohort comparisons.
- Attribution limitations and multi-touch awareness.

## 5. Customer analytics
- New vs returning customers.
- Repeat purchase rate and purchase frequency.
- Recency, frequency and monetary (RFM) segmentation.
- Retention and churn definitions.
- Cohort analysis by first purchase or signup period.
- Customer lifetime value concepts and assumptions.
- Customer profitability and service cost.
- Segment size, value, behaviour and actionability.

## 6. Product analytics
- Product/category contribution to revenue and profit.
- Attach rate, basket analysis and cross-sell patterns.
- Product adoption and repeat usage.
- Returns, defect rate and complaint rate.
- Product mix and cannibalisation awareness.
- ABC analysis by cumulative contribution.
- Pareto principle as a diagnostic lens, not a universal law.

## 7. Operations and inventory analytics
- Throughput, backlog, capacity and utilisation.
- Cycle time, lead time, waiting time and processing time.
- SLA attainment, on-time delivery and service level.
- First-pass yield, error rate and rework.
- Inventory on hand, stock cover, days inventory outstanding.
- Inventory turnover, stockout rate, reorder point and ageing.
- Demand variability and safety-stock concepts.
- Workload and productivity comparisons with fairness and context.

## 8. Root-cause analysis
- 5 Whys and fishbone/Ishikawa.
- Pareto analysis and driver decomposition.
- Segment by time, product, geography, channel and customer type.
- Compare like-for-like periods and control for mix changes.
- Separate observed patterns from explanations requiring validation.
- Use experiments or additional data to test causal hypotheses.

## 9. Forecasting and planning foundations
- Baseline, trend and seasonality.
- Moving averages and simple growth assumptions.
- Forecast vs actual and forecast error.
- MAE, MAPE caveats near zero, RMSE and bias.
- Scenario analysis and sensitivity.
- Forecasts are estimates, not promises; communicate uncertainty.

## 10. Analytical frameworks
- Descriptive: what happened?
- Diagnostic: where and why might it have happened?
- Predictive: what may happen?
- Prescriptive: what action could be considered?
- SWOT, funnel, cohort, RFM, Pareto and metric trees.
Use frameworks to organise thinking, not as substitutes for evidence.

## 11. Practical business cases
1. Revenue rises but profit falls: investigate discounts, costs and product mix.
2. Cancellation rate increases: segment by lead time, market, customer type and season.
3. Inventory grows while sales stay flat: identify slow-moving stock and stock cover.
4. Conversion drops: inspect funnel stage, channel mix, device and tracking quality.
5. SLA attainment declines: compare workload, staffing, queue and process time.
6. Repeat purchase falls: cohort customers and examine recency/frequency.
7. Airport connectivity differs by region: define network measures and data coverage limitations.

## 12. Communicating recommendations
Use this sequence:
1. Business question and scope.
2. Metric definition and data quality.
3. Finding with value, period, sample and comparison.
4. Segment or driver evidence.
5. Recommendation and expected mechanism.
6. How success will be measured.
7. Caveats, risks and next validation step.

## Interview questions
- KPI vs metric; leading vs lagging indicator.
- Revenue vs profit vs cash flow.
- Why can revenue increase while margin falls?
- Define conversion, retention and churn.
- What is cohort analysis and RFM?
- How would you investigate a sudden sales decline?
- How do you identify root cause without assuming correlation is causation?
- How would you communicate an uncertain result to a manager?

## Completion checklist
- [ ] I can translate a business request into measurable questions.
- [ ] I can define KPIs with grain, numerator, denominator and period.
- [ ] I can analyse profitability, customers, sales and operations.
- [ ] I can investigate drivers and alternative explanations.
- [ ] I can recommend measurable next steps with caveats.
