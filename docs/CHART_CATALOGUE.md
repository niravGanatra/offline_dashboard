# Chart catalogue

Every chart answers one question. Selection follows the metric’s additivity (METRIC_CATALOGUE.md) and the number of categories; invalid combinations are blocked in the Explorer. Common interactions for all chart cards: hover tooltips, legend toggle, zoom / pan on time series, **↺ reset**, **⤢ full screen** (Esc to exit), **PNG**, **CSV** of the aggregated data, **ⓘ** metric definition, click → cross-filter / drill (breadcrumbs with one-click reset).

| Chart | Business question | Needs | Where used | Interactions |
| --- | --- | --- | --- | --- |
| Sparkline | Which way has this KPI moved lately? | daily series | KPI cards, scorecards, tables | tooltip off (context only) |
| Line + moving average | How is the metric trending, ignoring daily noise? | daily series | Overview, OPD, IPD, Revenue | zoom / pan, legend, previous-period / last-month / last-year overlay, PNG, CSV, full screen |
| Anomaly overlay | Which days were unusual (business vs probable data issue)? | ≥ 28 days | trend charts | markers; hover shows reason |
| Area / stacked area | How is the total composed over time? | additive metric | Revenue streams, census | legend toggle |
| Cumulative curve + target trajectory | Are we on track for the month? | month-to-date, target | Overview, Forecast | forecast continuation |
| Calendar heatmap | Which days / weeks are busy or quiet? | ≥ 7 days | OPD, Explorer | tooltip |
| Weekday × hour heatmap | When do patients arrive? | billing time | OPD | tooltip |
| Small multiples | How does each department move? | dimension + series | OPD departments | click filters dashboard |
| Ranked horizontal bar | Who / what is largest? | any additive or ratio metric | everywhere | click → drill / profile |
| Lollipop | How do ratios compare across categories? | ratio metric | conversion, no-show | click → drill |
| Diverging bar | Who is growing / declining? | two periods | Consultants, Explorer | click → profile |
| Dumbbell | How far did each member move between periods? | two periods | IPD departments, Explorer | click → drill |
| Slope chart | How did ranks / values change between two points? | two periods | available builder |  |
| Bump chart | How do consultant ranks change over weeks? | ≥ 3 weeks | OPD | legend focus |
| Bullet chart | Actual vs projected vs target? | targets | Overview, Consultants | click → drill |
| Treemap | What share does each speciality / department contribute? | additive metric | Revenue, Explorer | click tile → filter |
| Sunburst | Hierarchical contribution (speciality → department → consultant) | hierarchy | builder (Explorer extension) | focus ancestor |
| Pareto | How concentrated is revenue? | additive metric | Revenue, Marketing, Explorer | click → profile |
| Waterfall | Which members explain the total change? | two periods, additive | Overview, Revenue, Marketing | click → drill |
| Stacked / 100 % stacked bar | Composition over time or across categories | additive | OPD mix, admission mix, payer mix | segment click filters |
| Scatter / bubble | Relationship between two measures; outliers | two metrics | Consultants, Revenue, Explorer | click → drill |
| Quadrant bubble matrix | Which specialities grow / lag relative to contribution? | two periods | Overview, Marketing | click → filter, configurable cut-offs |
| Histogram | How is LOS / return interval distributed? | values | IPD, OPD | median marker |
| Box plot | How do departments / consultants spread? | ≥ 5 values per group | IPD (LOS), Consultants | outliers shown |
| Correlation heatmap | Which metrics move together? | several series | builder (Explorer extension) | tooltip |
| Funnel | How many linked patients progress from OPD to admission to surgery? | patient linkage | OPD, Marketing | follow-up completeness warning |
| Sankey | How do patients / referrals flow between departments and sources? | linked records | OPD, Marketing | hover adjacency |
| Cohort heatmap | Do patients return after their first visit? | ≥ 2 weekly cohorts | OPD | blank = not yet observable |
| Forecast vs actual (+ band) | Where will the month end? | ≥ 28 days; band needs ≥ 8 backtests | Revenue, Forecast | target trajectory |
| Control chart (I-MR) | Is the process stable? | ≥ 12 points | available builder | UCL / LCL, signals |
| Ranked locality chart | Where do patients come from (PIN code)? | PIN codes | OPD | CSV |

**Not provided, by design.** 3-D charts, gauges, pie charts with many slices, decorative visuals. **Geographic map:** not drawn – no boundary data is bundled and addresses are never sent to a geocoder; a ranked PIN-code chart is used instead. **Funnels / Sankey** are built only from records that can be linked by hospital number, never from unrelated report totals.
