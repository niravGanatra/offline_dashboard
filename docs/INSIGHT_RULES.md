# Business-insight rules catalogue

Implemented in `src/js/18-intel.js`; thresholds in Settings → Analytics (defaults shown). Every insight lists the observed metric, current vs comparison value, change, period, baseline, source, severity, data-sufficiency indicator, significance statement, investigation steps and a drill-down link. Insights **do not assert causes**; the investigation steps are prompts.

| Rule | Category | Fires when | Needs |
|---|---|---|---|
| hospital_movement | trend / growth / risk | 7-day vs previous 7-day total of OPD, admissions, discharges, revenue, appointments changes by ≥ 10 % **and** Welch |t| ≥ 2 | ≥ 14 days, ≥ 70 % coverage of both windows |
| drivers (department / consultant) | growth / risk | a member’s change ≥ 15 % and ≥ 3 % of the hospital total | ≥ 14 days |
| consultant_divergence | conversion | OPD ≥ +10 % while admissions ≤ −20 % (descriptive ratio) | ≥ 14 days, min volume |
| anomaly | risk / data quality | weekday-adjusted modified z ≥ 3.5, ≥ 10 % change, last 7 days; probable partial export → *data quality* | ≥ 28 days |
| forecast | forecast warning | month-end forecast ≥ 7 % below target (or previous month) | backtested forecast (≥ 28 days) |
| targets | target risk | projected achievement < 90 % | target, ≥ 3 days |
| concentration | concentration | top-3 consultants ≥ 35 % or top-1 ≥ 15 % of attributed revenue | ≥ 5 consultants |
| conversion | conversion | department admissions per 100 OPD < 40 % of hospital ratio (labelled *volume ratio*); patient-level conversion reported when follow-up fully loaded | OPD + inpatient data |
| operational | operational | no-show > 15 %, discounts > 6 % of gross, ALOS shift ≥ 15 % | data in window |
| data_quality | data quality | failed reconciliation, missing reporting dates, DQ index < 80, pending master-data reviews | – |
| speciality_matrix | growth / risk | classified Growth leader / Emerging opportunity / Area requiring intervention | previous period, ≥ 28 days |

**Ranking.** score = 100 × (0.35·magnitude + 0.25·relevance + 0.15·persistence + 0.25·impact) × reliability × severity weight; magnitude = min(1, |change| ÷ 50 %), relevance = share of the hospital total, impact = size relative to the baseline total; reliability factor high 1.0 / medium 0.8 / low 0.5. Related insights about the same entity are grouped under one card (“+n related”); at most six per category are shown.
**Sufficiency.** high ≥ 28 days with ≥ 90 % coverage; medium ≥ 14 days; low otherwise. Rules that lack history are listed with the reason instead of firing.
**Summaries.** Daily (latest day vs same weekday last week), weekly (7 vs previous 7 days) and monthly (MTD vs same period last month) summaries answer: what happened, where, how significant, what contributed (department and volume vs average-value decomposition), what to investigate next.
