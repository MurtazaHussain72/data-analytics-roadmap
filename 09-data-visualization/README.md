# Data Visualization and Storytelling

![Visualization](https://img.shields.io/badge/Skill-Data_Visualization-6C5CE7?style=for-the-badge)
![Focus](https://img.shields.io/badge/Focus-Communication-blue?style=for-the-badge)

[![Charts](https://img.shields.io/badge/01-Chart_Selection-6C5CE7?style=flat-square)](#1-chart-selection) [![Design](https://img.shields.io/badge/02-Design-6C5CE7?style=flat-square)](#3-visual-design) [![Story](https://img.shields.io/badge/03-Storytelling-6C5CE7?style=flat-square)](#6-data-storytelling) [![Practice](https://img.shields.io/badge/04-Practice-orange?style=flat-square)](#9-practical-exercises)

**Roadmap:** [Home](../README.md) · [Power BI & DAX](../08-power-bi-dax/README.md) · [Business Analytics](../07-business-analytics/README.md)

## Purpose
A visual should make a comparison, trend, distribution, relationship or exception easier to understand. Select a chart based on the analytical question and audience, not decoration.

## 1. Chart selection
- Compare categories: sorted bar or column.
- Trend over time: line chart; area only when cumulative magnitude matters.
- Composition: stacked bar/column; 100% stacked for proportions.
- Distribution: histogram, box plot, violin plot, density plot and ECDF.
- Relationship: scatter plot, bubble chart with caution.
- Geographic pattern: map when location is meaningful and geospatial accuracy is adequate.
- Detailed values: table or matrix.
- Progress vs target: bullet chart, variance chart or clearly defined KPI.
- Flow: funnel or Sankey when stages/flows are meaningful.
- Change drivers: waterfall chart.
- Avoid pie charts with many categories or values that do not form a meaningful whole.

## 2. Chart mechanics and interpretation
- Axes, scales, units, labels, legends and annotations.
- Linear vs logarithmic scales and when each is appropriate.
- Truncated axes and visual exaggeration.
- Stacked vs grouped comparisons.
- Bins and histogram sensitivity.
- Dual-axis chart risks.
- Small multiples and consistent scales.
- Sample size and uncertainty in comparisons.

## 3. Visual design
- Visual hierarchy and reading order.
- Alignment, whitespace, grouping and proximity.
- Typography, number formatting and readable labels.
- Consistent colour meaning and restrained palette.
- Contrast, colour-vision accessibility and redundant encoding.
- Direct labels where useful; avoid unnecessary legends.
- Remove chart junk, 3D effects and decorative clutter.
- Responsive layout and dashboard navigation.

## 4. Dashboard design
- Identify audience, decision and refresh cadence.
- Executive summary vs analytical exploration.
- KPI cards: value, comparison, period and definition.
- Filters and slicers should be purposeful and predictable.
- Drill-through and tooltips for detail without clutter.
- Consistent date context and metric definitions.
- Show source, last refresh and caveats.
- Test dashboard with a user who did not build it.

## 5. Misleading visualization patterns
- Truncated or inconsistent axes.
- Inappropriate chart types.
- Cherry-picked time windows.
- Comparing different denominators or populations.
- Dual axes that imply false relationships.
- Colour scales without meaningful midpoint or ordering.
- Missing data hidden as zero.
- Overplotting and unreadable categories.
Always show enough context for a fair interpretation.

## 6. Data storytelling
1. Context: why does the question matter?
2. Finding: what is the main result?
3. Evidence: metric, period, sample and comparison.
4. Interpretation: what could explain the pattern?
5. Action: what should happen next?
6. Caveat: what is uncertain or not measured?

Use an insight title that states the takeaway rather than merely naming the chart. Distinguish fact, interpretation and recommendation.

## 7. Visualization tools
- Excel charts and PivotCharts.
- Power BI visuals, bookmarks, tooltips and drill-through.
- Matplotlib and Seaborn for Python analysis.
- Tableau fundamentals and dashboard interactions.
- Choose tools based on audience, refresh needs and governance.

## 8. Accessibility and ethics
- Use sufficient contrast and readable type.
- Do not rely on colour alone to encode status.
- Add meaningful titles, labels and alt text where supported.
- Avoid misleading scales and unsupported causal claims.
- Respect privacy and suppress sensitive small groups where appropriate.

## 9. Practical exercises
1. Show the same category comparison as table, bar and pie; justify the best choice.
2. Visualize a skewed order-value distribution.
3. Compare monthly revenue across multiple years with clear seasonality context.
4. Redesign a cluttered dashboard into an executive overview.
5. Create a waterfall explaining profit change.
6. Build a one-slide story with one finding and one recommendation.

## Interview questions
- When would you use a bar chart vs line chart?
- Histogram vs bar chart?
- What makes a dashboard effective?
- How can an axis mislead?
- When is a map appropriate?
- How do you visualize skewed data?
- How do you communicate uncertainty and avoid causal overclaims?

## Completion checklist
- [ ] I can select charts for comparison, trend, distribution and relationship.
- [ ] I can design a clear and accessible dashboard.
- [ ] I can identify misleading visual choices.
- [ ] I can communicate a finding as a concise data story.
- [ ] I can defend my design choices to a stakeholder.
