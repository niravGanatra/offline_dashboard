# Statistical methodology

All statistics are implemented in `src/js/15-stats.js` (descriptive, robust, trend, control charts, anomalies) and `src/js/16-forecast.js` (forecasting), run entirely in the browser and are covered by `tests/unit.js`.

## Descriptive and robust measures
mean, median, sample standard deviation, percentiles (linear interpolation, R type 7), IQR (Tukey fences 1.5 × IQR), median absolute deviation (MAD), rolling and exponentially weighted moving averages, Pearson and Spearman correlation, Gini coefficient and Herfindahl-Hirschman index (HHI = Σ shareᵢ²; < 1,500 diversified, > 2,500 concentrated by the usual convention), ordinary least-squares regression with slope t-statistic.

## Trend direction
Regression of the daily series on elapsed days over the selected window. A direction (up / down) is reported only when n ≥ 8 and |t| ≥ 2; otherwise "flat". Magnitude is the slope as % of the mean per week. A trend is a description, not a forecast.

## Anomaly detection (weekday-adjusted, robust)
For each day *d* the baseline is the **same weekday in the preceding ≤ 8 weeks**, excluding configured holidays and days whose row count is < 50 % of the median (partial exports). A day is flagged when all hold: ≥ 28 days of history, ≥ 4 baseline observations, **modified z-score |0.6745 (x − median) ÷ MAD| ≥ 3.5** (Iglewicz & Hoaglin; mean-absolute-deviation fallback when MAD = 0) and the change is ≥ 10 % of the baseline (configurable). Classification: *data-quality* (day has far fewer rows than usual), *holiday*, otherwise *business*. Weekends are handled by the weekday baseline, not by exclusion.

## Control chart
Individuals chart: centre = mean of the baseline (first ≥ 70 % of points, min 12), σ̂ = mean moving range ÷ 1.128, limits ± 3σ̂; signals: a point beyond the limits, or 8 consecutive points on one side of the centre. Because weekly seasonality inflates σ̂, the weekday-adjusted anomaly view is preferred for daily hospital volumes.

## Period comparisons and "significant" movements
A hospital-level change between two equal windows (default 7 days) is reported only if |Δ| ≥ the minimum change (10 %) **and** the Welch t-statistic of the daily values has |t| ≥ 2. Otherwise the change is considered normal variation.

## Forecasting
Methods: daily run-rate (mean of last 14 observed days), 7-day moving average, weekday profile (mean of the same weekday over the last 4 weeks), simple exponential smoothing (α tuned over a grid by SSE), damped-trend Holt (φ = 0.9, α, β tuned), linear trend × multiplicative weekday index, seasonal naïve (same weekday last week).
**Selection.** Rolling-origin backtest: for every origin day *t* (≥ 21 days of training) each method forecasts the next 7 calendar days using only data ≤ *t*; pooled **MAE** = mean |error|, **WAPE** = Σ|error| ÷ Σ actual. The method with the lowest WAPE (≥ 3 origins) is used for the month-end projection = MTD actual + Σ forecast of the remaining days (holiday factor optional).
**Reliability.** *high*: ≥ 8 origins and WAPE < 10 %; *medium*: ≥ 4 origins and WAPE < 20 %; *low* otherwise; *insufficient*: < 28 days of history → run-rate only, flagged.
**Uncertainty.** An interval is displayed only with ≥ 8 backtest origins: empirical 10th–90th percentile of the relative error of 7-day totals, scaled by √(remaining days ÷ 7). Under that evidence level no interval is shown (it would not be statistically justified).
**Limits.** Forecasts assume the recent weekly pattern continues; they cannot see holidays, leave, outages or campaigns unless configured.

## OPD → IPD conversion
Patient-level: distinct OPD patients (net-positive visits) in the period who have an admission 0–30 days after their first visit in the period ÷ distinct OPD patients. Reported only with linkage (same pseudonymised hospital number); flagged as a lower bound when admission data does not cover the follow-up window. Ratios of independent volumes (admissions per 100 OPD visits) are labelled "descriptive volume ratio".

## Growth drivers
Δ(revenue) per member = volume effect (episodes₁ − episodes₀) × revenue/episode₀ + average-value effect (revenue/episode₁ − revenue/episode₀) × episodes₁; both sum exactly to the change (tested). Members new or absent in a period count as volume.

## Opportunity prioritisation index
Component scores = percentile rank (0–100) of growth, revenue contribution, target shortfall, OPD volume, admission-ratio gap (inverted), trend and data reliability among specialities; index = weighted mean over available components (weights shown and editable; missing components excluded and weights re-normalised). It orders where to look first and is **not** a revenue estimate.

## What is not done
No causal inference, no regression-based attribution, no outlier deletion, no imputation of missing business values.
