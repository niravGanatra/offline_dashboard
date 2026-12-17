# Visual Analytics Explorer – user guide

Open **Visual Explorer** in the left menu. No coding is needed.

1. **Metric** – pick what to measure. The suffix shows how it may be aggregated: *additive* (visits, revenue…), *semi-additive* (census), *non-additive* (unique patients, ratios).
2. **Dimension** – what to split by: *Date* (choose a grain: day, week, month, weekday, hour) or a category such as department, speciality, consultant, payer, service group. Options that do not exist for the chosen metric are greyed out ("not in this report").
3. **Aggregation over time** – for snapshots (census) choose last / average / maximum; summing is blocked with an explanation. For additive metrics it is a sum; for non-additive metrics each bucket is calculated separately.
4. **Comparison period** – previous period, same period last month, or last year; the chart overlays or contrasts it.
5. **Top N** – limits categories; the remainder is shown as "All other" for additive metrics.
6. **Second metric** – optional, for bubble charts (metric × second metric per category).

**Recommended charts** (left) change with your choices and explain why; blocked chart types are listed with the reason (for instance treemap, Pareto and waterfall are blocked for unique patients because they would add numbers that cannot be added). Click a recommendation to switch chart. The underlying aggregated table is shown below the chart.

**Interaction.** Hover for values, toggle legend entries, zoom a time series, click a category to filter the entire dashboard (breadcrumbs appear at the top – *Reset filters* clears them), ⤢ full screen, PNG image, CSV of the aggregated data.

**Saving.** *★ Save configuration* stores the current setup under a name in this browser only; saved configurations can be reopened, deleted, exported to JSON and imported on another computer. Nothing is uploaded.

**Examples**
* Revenue by consultant → ranked bars or Pareto (who generates the revenue, how concentrated).
* Net revenue by department with *previous period* comparison → dumbbell, diverging bars or contribution waterfall.
* Net revenue by day with *same period last month* → line with overlay; with ≥ 28 days a calendar heatmap is also offered.
* Census by week with *average* → area / line (never a sum).
* No-show rate by booking channel → lollipop.
