# Forecast accuracy report

## Method comparison on 45 days of synthetic data (weekly seasonality, growth and noise)

| Metric | History (days) | Chosen method | WAPE | MAE / day | Backtests | Reliability |
| --- | --- | --- | --- | --- | --- | --- |
| OPD visits | 45 | Weekday profile (mean of same weekday, last 4 weeks) | 4.5 % | 73.0 | 18 | high |
| Admissions | 45 | Weekday profile (mean of same weekday, last 4 weeks) | 3.0 % | 4.6 | 18 | high |
| Discharges | 45 | Linear trend × weekday index | 7.2 % | 11.1 | 11 | high |
| Net revenue | 45 | Weekday profile (mean of same weekday, last 4 weeks) | 3.2 % | 190626.1 | 18 | high |
| Appointments booked | 45 | Weekday profile (mean of same weekday, last 4 weeks) | 3.5 % | 79.9 | 18 | high |

**OPD visits – all methods**

| Method | WAPE | MAE | Origins |
| --- | --- | --- | --- |
| ★ Weekday profile (mean of same weekday, last 4 weeks) | 4.5 % | 73.0 | 18 |
| Seasonal naive (same weekday last week) | 4.6 % | 76.1 | 18 |
| Linear trend × weekday index | 5.3 % | 86.0 | 11 |
| 7-day moving average (flat) | 13.2 % | 216.7 | 18 |
| Daily run-rate (mean of last 14 observed days) | 13.3 % | 218.4 | 18 |
| Simple exponential smoothing (α tuned) | 13.5 % | 220.6 | 18 |
| Damped trend (Holt, φ = 0.9) | 13.5 % | 221.4 | 18 |

**Admissions – all methods**

| Method | WAPE | MAE | Origins |
| --- | --- | --- | --- |
| ★ Weekday profile (mean of same weekday, last 4 weeks) | 3.0 % | 4.6 | 18 |
| Seasonal naive (same weekday last week) | 4.5 % | 6.9 | 18 |
| Linear trend × weekday index | 4.7 % | 7.2 | 11 |
| Simple exponential smoothing (α tuned) | 13.4 % | 20.4 | 18 |
| Daily run-rate (mean of last 14 observed days) | 13.4 % | 20.4 | 18 |
| 7-day moving average (flat) | 13.5 % | 20.6 | 18 |
| Damped trend (Holt, φ = 0.9) | 13.9 % | 21.1 | 18 |

**Discharges – all methods**

| Method | WAPE | MAE | Origins |
| --- | --- | --- | --- |
| ★ Linear trend × weekday index | 7.2 % | 11.1 | 11 |
| Weekday profile (mean of same weekday, last 4 weeks) | 7.3 % | 11.1 | 18 |
| Simple exponential smoothing (α tuned) | 8.2 % | 12.5 | 18 |
| Daily run-rate (mean of last 14 observed days) | 8.3 % | 12.7 | 18 |
| Damped trend (Holt, φ = 0.9) | 8.4 % | 12.9 | 18 |
| 7-day moving average (flat) | 8.5 % | 13.0 | 18 |
| Seasonal naive (same weekday last week) | 10.0 % | 15.4 | 18 |

**Net revenue – all methods**

| Method | WAPE | MAE | Origins |
| --- | --- | --- | --- |
| ★ Weekday profile (mean of same weekday, last 4 weeks) | 3.2 % | 190626.1 | 18 |
| Linear trend × weekday index | 3.7 % | 221339.8 | 11 |
| Seasonal naive (same weekday last week) | 4.6 % | 277870.0 | 18 |
| Simple exponential smoothing (α tuned) | 13.1 % | 787846.9 | 18 |
| 7-day moving average (flat) | 13.2 % | 793185.7 | 18 |
| Daily run-rate (mean of last 14 observed days) | 13.3 % | 795996.5 | 18 |
| Damped trend (Holt, φ = 0.9) | 13.6 % | 814705.8 | 18 |

**Appointments booked – all methods**

| Method | WAPE | MAE | Origins |
| --- | --- | --- | --- |
| ★ Weekday profile (mean of same weekday, last 4 weeks) | 3.5 % | 79.9 | 18 |
| Linear trend × weekday index | 4.6 % | 104.2 | 11 |
| Seasonal naive (same weekday last week) | 5.1 % | 117.5 | 18 |
| 7-day moving average (flat) | 13.7 % | 315.2 | 18 |
| Simple exponential smoothing (α tuned) | 14.0 % | 321.3 | 18 |
| Daily run-rate (mean of last 14 observed days) | 14.1 % | 323.0 | 18 |
| Damped trend (Holt, φ = 0.9) | 14.2 % | 325.0 | 18 |

## Out-of-sample month-end check

Forecast made on day 20 of September (20 days of history) for the September OPD total: forecast **48,021** (method: Daily run-rate (mean of last 14 observed days), reliability insufficient) vs actual **48,930** → error -1.9 %.

## Actual hospital reports

Only one day (19/11/2026) is available, so **no forecast is produced** (minimum 7 days for a run-rate, 28 days for a backtested method). The dashboard says so instead of showing a number.

## Notes

* WAPE = Σ|forecast − actual| ÷ Σ actual over all backtest windows; MAE = mean absolute error per day. Methods are compared on identical rolling-origin windows.
* Synthetic data is generated with a clean weekly pattern, so weekday-aware methods win here; the winner on real data may differ, which is why selection is measured on each hospital’s own history.
* Uncertainty ranges appear only with ≥ 8 backtest origins.
