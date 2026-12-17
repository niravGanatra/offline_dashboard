# Analytical data model (Gold layer)

```
BRONZE (per file, no raw copy)      SILVER (per extract)                       GOLD (analytical)                    INTELLIGENCE
file · sheet · header row    →    typed, standardised, audited columns  →   facts + conformed dimensions   →   metrics · comparisons · anomalies
period · PRINTED ON · format      rule hits · quarantine row numbers        stay entity · census snapshot         forecasts · insights · opportunity
```

## Layers

* **Bronze** – the original file is only *read*. What is retained is provenance: file name and path, size / modified time, content hash, detected real format (HTML table / OOXML / BIFF / SpreadsheetML / CSV), sheet names, header-row position, report period and print stamp, row counts. No raw copy of the data is stored.
* **Silver** – one compact extract per (file × report × sheet) containing only the configured analytic columns, standardised (rules in CLEANING_RULES.md) with a cleaning audit.
* **Gold** – consolidation (date-partition replacement for transactions, per-episode merge for snapshots), the *Stay* entity, derived master dimensions (speciality, service line), date dimension, facts below.
* **Intelligence** – metrics, statistics, forecasts, insights (STATISTICAL_METHODOLOGY.md, INSIGHT_RULES.md).

## Facts and grains

| Fact | Grain | Measures (additivity) | Dimensions | Source |
| --- | --- | --- | --- | --- |
| `factOpdVisit` | one billed consultation line (episode × item × bill time × status) | visits (additive); consultFee (additive) | date, department, consultant, patient, episode, visitType, payer | OPD Foot Fall |
| `factVideoConsult` | one billed video-consult line | visits (additive) | date, department, consultant, patient, episode | VC footfall |
| `factAppointment` | one appointment entry (patient × doctor × slot × booking time) | booked (additive); cancelled (additive); noShow (additive); fee (additive) | date, speciality, consultant, patient, channel, source | OP Summary |
| `factEncounter` | one encounter (episode number) | encounters (additive); newPatients (additive) | date, department, consultant, patient, encounterClass, city | Admission List – ALL |
| `factAdmission` | one inpatient admission (episode) | admissions (additive); estCost (additive) | date, department, consultant, patient, admissionType, payer, bedCategory | Inpatient List |
| `factDischarge` | one discharged inpatient episode | discharges (additive); netBill (additive); lengthOfStay (non-additive) | date, department, consultant, patient, payer | Discharge List (+ Discharge Report) |
| `factRevenue` | one bill line (bill × item × quantity × executing doctor) | netRevenue (additive); grossRevenue (additive); discount (additive) | date, department, consultant, serviceGroup, stream, payer, episode | Revenue Service Wise |
| `factProcedure` | one surgical admission (primary surgery name) | surgeries (additive); robotic (additive) | date, department, consultant, surgery | Inpatient List (Surgery Name) |
| `factReferral` | one appointment or admission that carries a recorded source | referrals (additive) | date, source, department | OP Summary, Inpatient List, Discharge List |
| `factTarget` | one monthly target (month × metric × scope) | target (semi-additive) | month, metric, scope | Manual entry / import |
| `snapshotCensus` | one calendar day (end-of-day inpatient census) | census (semi-additive) | date, department, consultant, admissionType, payer | Inpatient List + Discharge List (reconstructed) |

## Dimensions

* **Date** – one row per calendar day of the loaded range: weekday, week start, month, Indian financial year, weekend and configurable holiday flags, and per-report coverage flags (a day without rows is *missing*, not zero).
* **Consultant master** – canonical names from the master-data module; consultant ⟷ department is many-to-many and is never joined dimension-to-dimension: each fact carries both keys.
* **Department / Speciality / Service line** – canonical departments, speciality (default = department) and service line assigned in Master Data.
* **Patient** – pseudonymised hospital number (salted one-way code), used for unique counts and OPD→IPD linkage only.
* **Payer category** – the hospital’s own Payor Type; payers seen only in OPD/appointments inherit the category learned from revenue / inpatient data.

## Join and cardinality validation (automatic, shown on the Data Quality page)

### Synthetic data (45 days, known ground truth)

| Relationship | Expected | Observed | Orphans | Status |
| --- | --- | --- | --- | --- |
| Stay.episode (admission ⟷ discharge ⟷ bill) | 1 : 1 | 1 : 1 | — | pass |
| Encounter.episode | unique | unique | — | pass |
| OPD visit → Encounter (episode) | many : 1 | max 3 rows per key; 74431 keys | 0.0 % | pass |
| Appointment → Encounter (episode) | many : 1 | max 10 rows per key; 54919 keys | 0.0 % | pass |
| Revenue line → Encounter (episode) | many : 1 | max 10 rows per key; 61827 keys | 0.0 % | pass |
| Revenue bill → Episode | many : 1 (a bill belongs to one episode) | consistent | — | pass |
| Patient (OPD ⟷ IPD) linkage via pseudonymised hospital number | many : many over time (a patient has many visits and admissions) | 4914 of 6858 admitted patients also have loaded OPD visits | — | info |
| Consultant ⟷ Department | many : many (consultants work in several departments) | bridge | — | info |
| Census snapshot (day) | one row per day | 45 days; 0 negative values | — | pass |

### Actual reports (19–20/11/2026)

| Relationship | Expected | Observed | Orphans | Status |
| --- | --- | --- | --- | --- |
| Stay.episode (admission ⟷ discharge ⟷ bill) | 1 : 1 | 1 : 1 | — | pass |
| Encounter.episode | unique | unique | — | pass |
| OPD visit → Encounter (episode) | many : 1 | max 3 rows per key; 1797 keys | 0.7 % | pass |
| Appointment → Encounter (episode) | many : 1 | max 2 rows per key; 2080 keys | 0.7 % | pass |
| Revenue line → Encounter (episode) | many : 1 | max 97 rows per key; 1690 keys | 99.5 % | warn |
| Revenue bill → Episode | many : 1 (a bill belongs to one episode) | consistent | — | pass |
| Patient (OPD ⟷ IPD) linkage via pseudonymised hospital number | many : many over time (a patient has many visits and admissions) | 39 of 306 admitted patients also have loaded OPD visits | — | info |
| Consultant ⟷ Department | many : many (consultants work in several departments) | bridge | — | info |
| Census snapshot (day) | one row per day | 1 days; 0 negative values | — | pass |

## How double counting is prevented

* Transactions are replaced per activity date, never appended; renamed / duplicate copies are recognised by content hash.
* One *Stay* row per episode (key validated 1 : 1) – admissions, discharges, LOS, billing and census are all derived from it.
* Patient counts are *distinct per selected period*; they are never summed across days, months or departments.
* Inpatient census is a snapshot: summing it over days is blocked by the additivity guard; admissions come from the Inpatient List, not from census differences.
* Revenue per department is summed from bill **lines**; bill-level amounts (repeated on every line) are ignored; IP final bills are shown separately from service-wise revenue.
* OPD→IPD conversion links *patients* (not visit rows), using each patient’s first visit in the period, so many visits cannot multiply admissions.
* Cumulative / month-to-date files replace daily rows for the dates they cover (tested to leave totals unchanged).
