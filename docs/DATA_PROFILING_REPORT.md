# Data profiling report

*Phase 1 – inspection of `~/Downloads/MH` (10 files). Source files were opened read-only and never modified, renamed or copied into the project. This report contains structure and aggregate statistics only – no patient names, phone numbers, addresses, e-mails or hospital numbers.*

## 1. Headline findings

1. **Eight of the nine "Excel" reports are not Excel.** Their `.xls` extension hides an **HTML `<table>`** (Hospital-software export). Only `Discharge Report.xlsx` is a genuine OOXML workbook. A real BIFF `.xls` reader would reject the HTML files – the application therefore sniffs the *content*, not the extension.
2. **The HTML is malformed in a repeatable way.** In `opd_footfalls.xls` and `vc.xls` the header cells are emitted as `<th>` elements **outside any `<tr>`**; a normal DOM/pandas read mis-reads the first data row as the header. A tolerant tokenizer was written (it also runs in Web Workers, which have no DOM).
3. **Every report is a single-day extract (19/11/2026)**, produced on 20/11/2026 ~13:15–14:20. Trends, month-to-date, year-on-year and target projections are therefore *structurally supported but empty* until more daily files are added. Daily files are expected to accumulate in one folder (names get `(1)`, `(2)` … suffixes) – overlap handling is therefore a first-class design concern.
4. **`Admission List - ALL` is not an inpatient list.** It is *all encounters registered that day* (OP 72 %, OP-diagnostics 16 %, Home-care 3.6 %, ER 3.5 %, IP 5 %). Its `I…` episodes (167) match the Inpatient List 1:1.
5. **The hospital's own control total exists**: `docwise.xls` ("Doctor Wise Report") carries a *Total* row (New 211 · Repeat 1,161 · Follow-up 401 · VC 72 = 1,845). The OPD footfall reproduces New/Repeat/Follow-up exactly when visits are counted as **Σ Qty (reversals netted)**.
6. **Data defects found** (all handled and surfaced on the Data Quality page): unreadable `TO DATE` header cell (`67893`) in the Discharge List; footfall rows billed just after midnight (`Bill Date` = 20/11 in a 19/11 report) and 3 rows with no bill date; 187 appointment rows with no appointment date; duplicate column names in the revenue report; 9 identical revenue lines; 45 negative (refund) revenue lines; floating-point artefacts in amounts (`810847.0000000000001`); `Revenue` report period header says 19–20/11 but every bill is dated 20/11.
7. **The DOCX is unrelated to the hospital data.** `LMEL_MD_Engagement_Letter_v13_Revised.docx` is a commercial engagement letter for a *mining-company* MD dashboard (KPI register: weather, safety, production in MT, dispatch, cost per tonne, cash & debt …). It contains **no hospital KPI definitions or targets** and was not used as a data source. It is confidential commercial material and nothing from it is reproduced in the application or documentation.

## 2. File inventory

| # | File | Size | Real format | Tables / sheets | Data rows × cols | Header row | Report | Period |
|---|---|---:|---|---|---|---|---|---|
| 1 | AdmissionList (1).xls | 2,197,338 B | HTML table (CRLF) | 2 tables | 3,307 × 39 (+ 220 × 3 summary table) | 4 | Admission List – ALL | 19/11/2026 |
| 2 | Discharge List.xls | 77,686 B | HTML table | 1 | 182 × 21 | 4 | Discharge list (in-patients) | 19/11/2026 (`TO DATE` unreadable) |
| 3 | Discharge Report.xlsx | 107,572 B | **OOXML workbook** | 2 sheets: *Bill date Wise* (A1:AQ194), *Discharge Date wise* (A1:AQ171) | 187 × 42 and 164 × 37 (+ 1 total row each) | 4 | Discharge Report | 19/11/2026 |
| 4 | Inpatient List.xls | 212,032 B | HTML table | 1 | 167 × 82 | 4 | Inpatient list | 19/11/2026 |
| 5 | Revenue Service Wise Report (2).xls | 3,127,560 B | HTML (3 leading blank lines) | 1 | 3,266 × 60 | 4 | Revenue service level | header 19–20/11; bills 20/11 |
| 6 | docwise.xls | 20,533 B | HTML table | 1 | 169 × 7 + *Total* row | 3 (`<th>` row) | Doctor-wise OPD summary | none in header |
| 7 | opd_footfalls.xls | 1,062,696 B | HTML table | 1 | 1,829 × 30 | 4 (malformed `<th>`) | OPD Foot Fall | 19/11/2026 |
| 8 | opsummary.xls | 1,977,872 B | HTML table (leading `<!--<script>` comment) | 1 | 2,925 × 43 | 1 (no title block) | OP appointment summary | 19/11/2026 (derived) |
| 9 | vc.xls | 41,684 B | HTML table | 1 | 87 × 21 (header lists 20) | 4 (malformed `<th>`) | Video-consult footfall | 19/11/2026 |
| 10 | LMEL_MD_Engagement_Letter…docx | 116,271 B | Word (OOXML) | 133 paragraphs, 3 tables | – | – | **not hospital data** | – |

*Merged cells:* title rows only (`colspan`, 3 per sheet). *Blank rows/columns:* trailing footer rows (1 per footnoted report, e.g. a 6-cell footer on the footfall files) and numerous 100 %-blank columns (below). *Sub-total / grand-total rows:* `docwise.xls` (*Total*), `Discharge Report.xlsx` (one total line per sheet). All are detected and excluded from record counts.

## 3. Column profile (non-identifying summary)

### 3.1 Admission List – ALL (`admission_all`)
39 columns; 21 used (dates, episode, department, doctor, payer, source, geography). 100 % blank: *Internal Referral Doctors, External Referral Add, Source, External Referral Doctor New, ExternalMIPCSource*; mostly blank: *Ward/Bed (91 %)*, *Bed Type (95 %)*, *Employer (95 %)*, *MIPCSource (96 %)*, *NH Number (97 %)*. Admission Date constant (19/11/2026); *RegDate* 2000–2026. 3,307 distinct episode numbers (no duplicates), 2,504 distinct hospital numbers. Episode prefixes: O 2,387 · R 517 · I 167 · H 120 · E 115 · D 1. *Old/New* 2,193/1,114; *Newly Registered* 3,001 Old / 306 New. Age is text (`"57"`, `"6."`). **Key:** Episode Number. **Patient FK:** Hospital No.

### 3.2 Discharge List (`discharge_list`)
21 columns, 15 used. 182 rows = 182 distinct episodes (180 patients). Discharge Date constant 19/11/2026; Admission Date 03/11–19/11 (13 distinct). ICD fields 98 % blank. *Total Net Amount* numeric with float noise. `Referred By` 34 % blank.

### 3.3 Discharge Report (`discharge_bill`, XLSX)
*Bill date Wise*: 187 rows (183 episodes; 4 credit invoices); discharge dates 08/11–20/11 (154 on 19/11). *Discharge Date wise*: 164 rows, all discharged 19/11, one cancelled invoice. Dates are real Excel date cells. Contains **LOS, ICU stay, ward stay, package / non-package amounts, state / district** that no other report has.

### 3.4 Inpatient List (`inpatient`)
82 columns, 27 used; 20 columns 100 % blank (nutritional / pressure-sore / fall-risk assessments, SRF, BU numbers). 167 episodes (all `I…`), Admission Date constant. Discharge Date filled for 72 (same-day discharges). Patient Category: O 129 / E 37 / blank 1. Surgical 42 / Medical 125 (33 distinct surgery names, 2 contain "robot"). Payor Type: Cash 92 · Insurance/TPA 65 · Corporates 10. Registering hospital: 13 group hospitals (patients registered elsewhere).

### 3.5 Revenue – service wise (`revenue_service`)
60 columns with **duplicate names** (*Payor, Plan, Category* appear twice – the first occurrence is used). 25 used. Bill Dt constant (20/11/2026); Order Date 11/10–20/11. 1,898 bills, 1,690 episodes, 1,298 patients, 1,048 distinct items. Service Type: OPD Revenue 2,139 · OPD Pharmacy 908 · IPD Pharmacy 84 · IPD Revenue 60 · EMR Pharmacy 53 · EMR Revenue 22. Σ Itm Amt ₹52,86,841 − Σ Discount ₹2,16,698 = Σ Net ₹50,70,143 (**holds on all 3,266 lines**). *Bill Amt* is the bill total repeated on every line (Σ over distinct bills ₹52,84,610) – **must never be summed**. 9 exact duplicate lines, 45 negative lines. Executing doctor is a placeholder ("Referral Doctor", "Referral Doctor OTC") on 298 lines.

### 3.6 docwise (`docwise`)
Doctor, Department, New, Repeat, Follow-up, VC, Total. Blank counts mean 0 (Follow-up blank on 33 % of rows, VC on 82 %). *Total* row: 211 / 1,161 / 401 / 72 / 1,845.

### 3.7 OPD Foot Fall (`opd_footfall`)
30 columns, 18 used. Qty +1 (1,800) / −1 (28 reversals incl. 27 D-pairs); Status V 1,747 · D 54 · E 28. New 207 · Repeat 1,138 · Follow UP 401 on valid lines; **Σ Qty by type = 211 / 1,161 / 401 = hospital control**. 1,797 distinct episodes (30 with several lines), 1,526 patients, 169 consultants, 49 departments. Item amount = consultation fee. No duplicates on (episode, item, time, qty).

### 3.8 OP appointment summary (`appointments`)
43 columns, 23 used. 2,925 rows; 2,738 with an appointment date (the 187 without are cancelled entries). Cancelled YES 409; No Show YES 716 (includes cancelled). Walk-in 1,012 / Appointment 1,726. Booking method: TRAK 1,955 · Web 353 · PCC 216 · Call Centre 145 · other 13. Marketing *Source* filled for 16 % (17 distinct values). Check-in contains `NA` for walk-ins/cancellations. 1 duplicate business key.

### 3.9 Video-consult footfall (`vc_footfall`)
Same layout as the footfall report without Status/Discontinued/User columns. 87 lines (86 episodes); item codes CVCB002 (56) and five others; 24 of the 86 episodes also appear in the OPD footfall.

## 4. Data types and formats

* **Dates:** `DD/MM/YYYY` text in HTML reports; true date cells in the XLSX. Header period line: `FROM DATE :dd/mm/yyyy  TO DATE :dd/mm/yyyy PRINTED ON :dd/mm/yyyy hh:mm:ss BY <user>` (user name is not read). DOB uses `DD/MM/YY` (not extracted). Times `HH:MM`. Timestamps `DD/MM/YYYY HH:MM`.
* **Numbers:** plain decimal text, sometimes with float artefacts; negative values for reversals/refunds.
* **Encoding:** UTF-8 with occasional replacement characters in names (not extracted).
* **Ages:** free text (`73`, `4 Yrs`, `6.`).

## 5. Snapshot vs incremental vs cumulative

| Report | Nature | Consequence for consolidation |
|---|---|---|
| OPD footfall, VC footfall, Appointments, Admission List – ALL, Revenue service wise | **Incremental transactions by day** (a re-export of the same day or a multi-day / month-to-date export may overlap earlier files) | Date-partition replacement: per activity date the latest-printed file wins |
| Inpatient List, Discharge List, Discharge Report | **Episode snapshots** (an episode can appear in several files with updated fields) | Merge per episode / bill, newest non-empty value wins |
| docwise | **Summary / control total, no date** | Used only as a reconciliation control |

## 6. Keys and cross-report overlap (validated on the sample day)

| Link | Result |
|---|---|
| Inpatient List episodes ⊂ Admission List episodes | **167 / 167** |
| OPD footfall episodes ∈ Admission List | 1,785 / 1,797 (99.3 %) |
| Appointment episodes ∈ Admission List | 2,066 / 2,080 |
| Discharge Report (date-wise) ⊂ Discharge List | 164 / 164; 18 discharges not yet billed |
| Discharge List ∩ Inpatient List | 65 (same-day discharges; others were admitted earlier) |
| VC episodes ∈ OPD footfall | 24 / 86 – VC is a separate stream, not a subset |
| Revenue episodes ∈ OPD footfall / Inpatient / Discharge | 6 / 0 / 0 – **not testable**: revenue is dated 20/11, others 19/11 |
| Consultant ids (`Doctor Code`) consistent across reports | **No** (102 of 169 footfall doctors map to several codes; codes are user ids) → consultants keyed by canonical *name* (130 of 169 footfall consultants also appear in revenue) |
| Hospital number (patient) | present in all reports → used (pseudonymised) for unique-patient and OPD→IPD linkage |

**Authoritative sources per KPI** are listed in `KPI_DEFINITIONS.md` and on the Data Quality page.

## 7. Potential logical entities supported by the data

| Entity | Supported? | Source |
|---|---|---|
| Patient | pseudonymised only | Hospital No in every report |
| Encounter | yes | Episode number (class from prefix) |
| Admission | yes | Inpatient List |
| Discharge | yes | Discharge List (+ Discharge Report for LOS/billing) |
| Consultant | yes (by name) | all |
| Department / Speciality | department yes; speciality = department unless mapped | all |
| Revenue transaction | yes (line level) | Revenue Service Wise |
| Procedure | partially – surgery name on admissions; item descriptions on revenue lines | Inpatient List, Revenue |
| Referral | partially – MIPC source, referred-by, referring doctors (sparse) | Admission List, Inpatient List, Discharge List, OP Summary |
| Hospital occupancy | **census only**; no bed master → occupancy % needs manual bed capacity | derived |
| Reporting date | yes | activity dates |
| Performance target | no source → manual entry / import | Targets page |
| Robotic procedures | **keyword on surgery name only**; no robot id, no operating surgeon | Inpatient List |

## 8. What is *not* in the data (reported as unavailable in the UI)

Discharge turnaround (no discharge-order/departure timestamps); bed capacity and bed occupancy snapshots; operating surgeon and robot identity; speciality master; OPD arrival-time (bill time is used as proxy); referral-source detail (sparse); payer category for OPD (inferred from payer names seen in revenue/IPD data); conversion at encounter level (only patient-level linkage is possible).
