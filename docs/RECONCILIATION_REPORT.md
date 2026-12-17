# Data reconciliation report

Dashboard figures are compared with the control totals inside the source reports and, for synthetic data, with the generator’s ground truth. Every difference is classified: **C** cleaning rule, **D** difference in business definition, **U** duplicates / re-exports, **I** incomplete source data, **E** implementation error.

## Actual reports

| Check | Source | Dashboard | Difference | Class | Explanation |
| --- | --- | --- | --- | --- | --- |
| OPD New / Repeat / Follow-up vs doctor-wise total | 211 / 1161 / 401 | 211 / 1161 / 401 | 0 | — | exact (reversal lines netted; 2 lines billed after midnight counted on the report day – rule R-DATE-04) |
| OPD visits per consultant vs doctor-wise report | 167 consultants | 167 of 167 consultants | 0 | — | every consultant matches exactly |
| Video-consult visits vs doctor-wise VC column | 72 | 87 | 15 | D | the doctor-wise report counts 72 VC consultations, the VC footfall file holds 87 billed lines (24 of its episodes also appear in the OPD footfall); the counting rule of the VC column is not documented. The VC footfall file is used as authoritative; the OPD total (in-person) is unaffected |
| Admissions: Inpatient List vs `I…` episodes in Admission List – ALL | 167 | 167 | 0 | — | exact |
| Discharges: Discharge List vs Discharge Report (date-wise sheet) | 182 vs 164 | 182 (list authoritative) | 18 | I | 18 discharged patients are absent from the Discharge Report, which lists only stays with a final invoice – most likely not yet finally billed (an inference; the report does not state the reason) |
| Length of stay: date difference vs hospital LOS | 149 stays | 54 identical, 80 within ±1 day | 95 differ | D | the hospital LOS is time-based; the lists carry dates only. Hospital LOS is used where available |
| Revenue arithmetic gross − discount = net | ₹50,70,143 | ₹50,70,143 | ₹0 | — | all 3,266 lines satisfy the identity (rule R-FIN-01: 0 hits); 45 refund lines are netted (R-FIN-02) |
| Revenue ↔ encounters (episode join) | — | — | — | I | revenue is dated 20/11 while the other reports are 19/11, so only 9 revenue episodes can be matched to loaded encounters; the join is validated on synthetic data (0 contradictions) |
| OPD→IPD conversion | — | — | — | I | one day loaded: the 30-day follow-up window is incomplete, the rate is a lower bound and is labelled so |

No difference was classified **E** (implementation error). The only unexplained definitional gap is the VC column.

## Synthetic ground truth (45 days)

| Metric | Days compared | Exact matches | Max abs. difference |
| --- | --- | --- | --- |
| opd_visits | 45 | 45 | 0.00 |
| revenue_net | 45 | 45 | 0.00 |
| admissions | 45 | 45 | 0.00 |
| discharges | 45 | 45 | 0.00 |
| vc_visits | 45 | 45 | 0.00 |
| surgeries | 45 | 45 | 0.00 |
| robotic | 45 | 45 | 0.00 |
| appts_booked | 45 | 45 | 0.00 |
| new_registrations | 45 | 45 | 0.00 |

All metrics equal the generator’s ground truth on every day. Doctor-wise control totals reconcile on every day (45 of 45).
