# Data-quality scoring methodology

> This index is a transparent management aid, not a validated scientific measure. Weights are configurable; the numerators and denominators behind every score are shown.

| Dimension | Default weight | Formula | Denominator |
| --- | --- | --- | --- |
| Completeness | 20 | 1 − missing required values ÷ (kept rows × required fields) | kept rows × required (R-flagged) fields per report |
| Uniqueness | 15 | 1 − rows sharing a business key inside a file ÷ kept rows | kept rows per report (cross-file re-exports are resolved by replacement and not penalised) |
| Validity | 20 | 1 − (unparseable / impossible values + date-sequence errors + arithmetic mismatches) ÷ (kept rows × number / date fields) | kept rows × typed (number/date) fields |
| Consistency | 15 | 1 − (conflicting identifiers + categorical spelling collisions + schema-drift columns) ÷ (kept rows + categorical checks + header columns) | rows + categorical fields + header columns |
| Timeliness | 10 | max(0, 1 − max(0, lag − 1 day) ÷ 7 days), lag = newest date in the loaded files − newest date of this report | lag in days of each report behind the newest loaded report (no system clock involved) |
| Referential integrity | 10 | mean over relationships of (1 − orphan share), orphan tolerance applied | distinct keys per relationship |
| Reconciliation accuracy | 10 | pass = 1, warn = 0.5, fail = 0, averaged over the reconciliations that apply to the report | number of reconciliations |

**Aggregation.** For each report: `score = Σ(weight × dimension score) ÷ Σ weight` over the dimensions that can be computed for that report (others are excluded, never treated as zero). Overall index = row-weighted mean of the report scores, so a 170-row control file cannot dominate a 3,000-row transaction file. Weights are editable on the Data Quality page and stored locally.

**Interpretation.** 95–100 % of a dimension = no practical concern; below 80 % deserves review. The index is deliberately *not* thresholded into pass/fail – use the numerators and denominators shown next to each score and the audit trail (rule hits, quarantined source-row numbers) to judge impact.

**Known limits.** Completeness counts only fields flagged required in the mapping; many other fields are legitimately blank for some encounter types. Timeliness is measured against the newest reporting date found in the loaded files (the computer’s clock is never used), so a report that lags the others scores lower. Referential-integrity orphan shares depend on which days are loaded (revenue dated 20/11 cannot link to encounters dated 19/11).
