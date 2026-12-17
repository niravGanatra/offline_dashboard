# Report-to-column mapping configuration

Generated from `src/js/02-config.js` (the single source of truth). Headers are matched after normalisation (lower-case, letters and digits only) so `Bill Dt`, `bill_dt` and `BILL DT` are equivalent. Missing required (**R**) columns reject the file with an explicit "structure changed" message; additional columns are ignored. **K** = row is excluded when the value is missing.

## OPD Footfall (billed consultations) (`opd_footfall`)

- **Grain:** transaction · **Entity:** OPD visit · **Activity date:** `billDate`
- **Identification:** title matches `/opd\s*foot\s*fall/i`; header columns (all **R** columns must be present); must contain `status`; file-name hint `/foot\s*fall|opd/i`
- **Duplicate / replacement rule:** for each activity date the most recently printed file with rows for that date is authoritative (date-partition replacement); identical lines inside one file are kept and reported
- **Within-file business key (duplicate detection):** `episode, itemCode, billDate, billTime, qty, status, amount, doctor`
- **Date handling:** rows dated outside the report period are counted on the report’s own day.

| Field | Type | Accepted header names | Flags |
|---|---|---|---|
| `department` | department (canonical) | `department` | R |
| `doctor` | consultant name (canonical) | `doctor` | R |
| `pid` | patient id (pseudonymised) | `hospital no` | R |
| `qty` | number | `qty` | R |
| `amount` | number | `item amount` | R |
| `billDate` | date | `bill date` | R |
| `billTime` | time of day | `bill time` |  |
| `age` | age in years | `age` |  |
| `sex` | text | `sex` |  |
| `episode` | text | `adm no`, `episode no` | RK |
| `admDate` | date | `adm date` |  |
| `itemCode` | text | `item code` |  |
| `itemName` | text | `item name` | R |
| `visitType` | text | `new/repeat/follow up`, `new repeat follow up` | R |
| `payor` | text | `payor` |  |
| `pincode` | text | `postal code`, `pincode` |  |
| `status` | text | `status` |  |
| `discReason` | text | `discontinued reason` |  |

**Source notes**

- The header row is emitted as `<th>` cells outside a `<tr>` – handled by the tolerant parser.
- Visits = Σ Qty: reversal (Qty −1) and discontinued (D) pairs net to zero; this equals the hospital doctor-wise report exactly.
- The report is filtered by registration (Adm) date, so lines billed just after midnight carry the next day’s Bill Date; such rows are counted on the report’s own day (`clampToPeriod`).
- The `Doctor Code` column is a user id, not a stable consultant id – consultants are keyed by canonical name.

## Video Consult Footfall (`vc_footfall`)

- **Grain:** transaction · **Entity:** Video consult · **Activity date:** `billDate`
- **Identification:** title matches `/opd\s*foot\s*fall/i`; header columns (all **R** columns must be present); must not contain `status`; ≥ 30% of `itemName` matches `/video|virtual|tele|\bvc\b/i`; file-name hint `/\bvc\b|video|tele/i`
- **Duplicate / replacement rule:** for each activity date the most recently printed file with rows for that date is authoritative (date-partition replacement); identical lines inside one file are kept and reported
- **Within-file business key (duplicate detection):** `episode, itemCode, billDate, billTime, qty, amount, doctor`
- **Date handling:** rows dated outside the report period are counted on the report’s own day.

| Field | Type | Accepted header names | Flags |
|---|---|---|---|
| `department` | department (canonical) | `department` | R |
| `doctor` | consultant name (canonical) | `doctor` | R |
| `pid` | patient id (pseudonymised) | `hospital no` | R |
| `qty` | number | `qty` | R |
| `amount` | number | `item amount` | R |
| `billDate` | date | `bill date` | R |
| `billTime` | time of day | `bill time` |  |
| `age` | age in years | `age` |  |
| `sex` | text | `sex` |  |
| `episode` | text | `adm no`, `episode no` | RK |
| `admDate` | date | `adm date` |  |
| `itemCode` | text | `item code` |  |
| `itemName` | text | `item name` | R |
| `visitType` | text | `new/repeat/follow up`, `new repeat follow up` | R |
| `payor` | text | `payor` |  |
| `pincode` | text | `postal code`, `pincode` |  |

**Source notes**

- Same layout as the OPD footfall but without Status columns; identified by the missing Status column + video-consult item names.
- Video consults are reported separately from in-person OPD visits.

## OP Appointments Summary (`appointments`)

- **Grain:** transaction · **Entity:** Appointment · **Activity date:** `appDate`
- **Identification:** no printed title; header columns (all **R** columns must be present); file-name hint `/opsummary|appoint/i`
- **Duplicate / replacement rule:** for each activity date the most recently printed file with rows for that date is authoritative (date-partition replacement); identical lines inside one file are kept and reported
- **Within-file business key (duplicate detection):** `pid, doctor, appDate, appTime, bookedAt, cancelled`

| Field | Type | Accepted header names | Flags |
|---|---|---|---|
| `doctor` | consultant name (canonical) | `doctor name` | RK |
| `apptType` | text | `walkin/appt`, `walkin appt` |  |
| `appDate` | date | `app date` | R |
| `appTime` | time of day | `app time` |  |
| `checkin` | date-time | `checkin time` |  |
| `consStart` | time of day | `cons. start time`, `cons start time` |  |
| `tat` | number | `tat` |  |
| `procedure` | text | `procedure` |  |
| `pid` | patient id (pseudonymised) | `reg no.`, `reg no` |  |
| `episode` | text | `episode` |  |
| `cancelled` | text | `cancelled` | R |
| `noShow` | text | `no show` | R |
| `fee` | number | `consultation fee` |  |
| `speciality` | department (canonical) | `doctor speciality` | R |
| `age` | age in years | `patient age` |  |
| `method` | text | `method` |  |
| `source` | text | `source` |  |
| `bookedAt` | date-time | `booked date and time` |  |
| `payor` | text | `payor name` |  |
| `country` | text | `country` |  |
| `sessionType` | text | `session type` |  |
| `billFlag` | text | `bill flag` |  |
| `cancelledDate` | date | `cancelled date` |  |

**Source notes**

- No report title / period header – period derived from `App Date`.
- Cancelled appointments carry no App Date; they take the Cancelled Date or the file’s dominant date.
- Only analytic columns are read – patient name, mobile, e-mail and DOB are never extracted.

## Admission List – ALL registrations (`admission_all`)

- **Grain:** transaction · **Entity:** Registration / encounter · **Activity date:** `admDate`
- **Identification:** title matches `/admission\s*list/i`; header columns (all **R** columns must be present); file-name hint `/admission/i`
- **Duplicate / replacement rule:** for each activity date the most recently printed file with rows for that date is authoritative (date-partition replacement); identical lines inside one file are kept and reported
- **Within-file business key (duplicate detection):** `episode`

| Field | Type | Accepted header names | Flags |
|---|---|---|---|
| `admDate` | date | `admission date` | RK |
| `admTime` | time of day | `admission time` |  |
| `pid` | patient id (pseudonymised) | `hospital no` | R |
| `episode` | text | `episode number`, `episode no` | RK |
| `age` | age in years | `age` |  |
| `sex` | text | `sex` |  |
| `city` | text | `city` |  |
| `pincode` | text | `pincode` |  |
| `doctor` | consultant name (canonical) | `admitting doctor` |  |
| `dept` | department (canonical) | `admission department` | R |
| `bedType` | text | `bed type` |  |
| `oldNew` | text | `old/new`, `old new` |  |
| `payor` | text | `payor` |  |
| `plan` | text | `plan` |  |
| `regDate` | date | `regdate` |  |
| `newlyReg` | text | `newly registered` |  |
| `mipcSource` | text | `mipcsource`, `mipc source` |  |
| `extRefDoctor` | text | `external referral doctors` |  |
| `disDate` | date | `discharge date` |  |
| `totalAmount` | number | `total amount` |  |
| `language` | text | `preferred language` |  |

**Source notes**

- Despite the name this is **all encounters** (OP, ER, IP, diagnostics, home care) – only episode numbers starting with `I` are inpatients and these reconcile 1:1 with the Inpatient List.
- A second small table (doctor-wise old/new patient counts) in the file is ignored as a benign secondary table.

## Inpatient List (admissions) (`inpatient`)

- **Grain:** snapshot · **Entity:** Admission · **Activity date:** `admDate`
- **Identification:** title matches `/inpatient\s*list/i`; header columns (all **R** columns must be present); file-name hint `/inpatient/i`
- **Duplicate / replacement rule:** merged per `episode` – newest non-empty value wins
- **Within-file business key (duplicate detection):** `episode`

| Field | Type | Accepted header names | Flags |
|---|---|---|---|
| `episode` | text | `episodeno`, `episode no` | RK |
| `pid` | patient id (pseudonymised) | `hospitalno`, `hospital no` | R |
| `age` | age in years | `age` |  |
| `sex` | text | `sex` |  |
| `ward` | text | `admission ward` |  |
| `bedCat` | text | `admission bed category` |  |
| `admDate` | date | `admissiondate`, `admission date` | RK |
| `admTime` | time of day | `admissiontime`, `admission time` |  |
| `disDate` | date | `dischargedate`, `discharge date` |  |
| `doctor` | consultant name (canonical) | `doctor` | R |
| `dept` | department (canonical) | `department` | R |
| `estCost` | number | `estimated cost` |  |
| `estLos` | number | `estimated los` |  |
| `payor` | text | `payor` |  |
| `payorType` | text | `payor type` |  |
| `patientType` | text | `patient type` |  |
| `patientCat` | text | `patient category` |  |
| `surgMed` | text | `surgical / medical`, `surgical medical` |  |
| `surgCode` | text | `surgery code` |  |
| `surgName` | text | `surgery name` |  |
| `toPay` | text | `to pay` |  |
| `mipcSource` | text | `mipc source` |  |
| `regHosp` | text | `reg hosp` |  |
| `admReq` | text | `admission request` |  |
| `upgraded` | text | `upgraded patient` |  |
| `arrDate` | date | `arrival date` |  |
| `arrTime` | time of day | `arrival time` |  |

**Source notes**

- Authoritative source for admissions. One row per admission episode (snapshot merged per episode).
- "Discharge Date" is only filled for same-day discharges at the time of printing.

## Discharge List (in-patients) (`discharge_list`)

- **Grain:** snapshot · **Entity:** Discharge · **Activity date:** `disDate`
- **Identification:** title matches `/discharge\s*list/i`; header columns (all **R** columns must be present); file-name hint `/discharge\s*list/i`
- **Duplicate / replacement rule:** merged per `episode` – newest non-empty value wins
- **Within-file business key (duplicate detection):** `episode`

| Field | Type | Accepted header names | Flags |
|---|---|---|---|
| `admDate` | date | `admission date` | R |
| `disDate` | date | `discharge date` | RK |
| `pid` | patient id (pseudonymised) | `hospitalno`, `hospital no` | R |
| `episode` | text | `episodeno`, `episode no` | RK |
| `payor` | text | `payor name` |  |
| `age` | age in years | `age` |  |
| `sex` | text | `sex` |  |
| `city` | text | `city` |  |
| `doctor` | consultant name (canonical) | `admissiondoctor`, `admission doctor` | R |
| `dept` | department (canonical) | `admissiondepartment`, `admission department` | R |
| `ward` | text | `ward/bedno`, `ward bed no` |  |
| `referredBy` | text | `referred by` |  |
| `netAmount` | number | `total net amount` | R |
| `refDoctor` | text | `referral doctors` |  |
| `icdCode` | text | `icd code` |  |

**Source notes**

- Authoritative source for discharges (clinical discharge date).
- The header “TO DATE” cell can be an unreadable Excel serial (e.g. 67893): the period is then derived from the data and a warning is raised.

## Discharge Report (IP billing, XLSX) (`discharge_bill`)

- **Grain:** snapshot · **Entity:** IP bill · **Activity date:** `disDate`
- **Identification:** title matches `/discharge\s*report/i`; header columns (all **R** columns must be present); file-name hint `/discharge\s*report/i`
- **Duplicate / replacement rule:** merged per `episode + billNo` – newest non-empty value wins
- **Within-file business key (duplicate detection):** `episode, billNo`

| Field | Type | Accepted header names | Flags |
|---|---|---|---|
| `episode` | text | `episode no` | RK |
| `pid` | patient id (pseudonymised) | `hospital no` | R |
| `age` | age in years | `age` |  |
| `sex` | text | `sex` |  |
| `admDoctor` | consultant name (canonical) | `admission doctor` |  |
| `admDept` | department (canonical) | `admission department` | R |
| `admDate` | date | `admission date` | R |
| `disDoctor` | consultant name (canonical) | `discharge doctor` |  |
| `disDept` | department (canonical) | `discharge department` |  |
| `disDate` | date | `discharge date` | RK |
| `billNo` | text | `bill no` |  |
| `billDate` | date | `bill date` |  |
| `totalBill` | number | `total billamount`, `total bill amount` | R |
| `payorAmt` | number | `payor amount` |  |
| `policyDisc` | number | `policy discount` |  |
| `patientAmt` | number | `patient amount` |  |
| `adhocDisc` | number | `adhoc discount` |  |
| `netAmount` | number | `net amount` | R |
| `payor` | text | `payor` |  |
| `payorType` | text | `payor type` |  |
| `bedDesc` | text | `bed description` |  |
| `district` | text | `district` |  |
| `state` | text | `state` |  |
| `country` | text | `country` |  |
| `billStatus` | text | `bill status` |  |
| `los` | number | `los` |  |
| `icuStay` | number | `icu stay` |  |
| `wardStay` | number | `ward stay` |  |
| `packageAmt` | number | `package amt` |  |
| `nonPackageAmt` | number | `non package amt` |  |
| `finDisDate` | date | `financial discharge date` |  |

**Source notes**

- Real XLSX with two sheets – "Bill date Wise" and "Discharge Date wise" – merged per (episode, bill no).
- Dates are read as Excel serial numbers (SheetJS `Date` objects are avoided because of time-zone rounding).
- Cancelled invoices are excluded from IP billing totals.

## Revenue – Service Wise (`revenue_service`)

- **Grain:** transaction · **Entity:** Revenue line · **Activity date:** `billDate`
- **Identification:** title matches `/revenue\s*service/i`; header columns (all **R** columns must be present); file-name hint `/revenue/i`
- **Duplicate / replacement rule:** for each activity date the most recently printed file with rows for that date is authoritative (date-partition replacement); identical lines inside one file are kept and reported
- **Within-file business key (duplicate detection):** `billNo, itemCode, qty, itemAmt, netAmount, execDoctor, orderDate, episode`

| Field | Type | Accepted header names | Flags |
|---|---|---|---|
| `pid` | patient id (pseudonymised) | `hospital no` | R |
| `episode` | text | `episode no` | RK |
| `billNo` | text | `bill no` | RK |
| `billDate` | date | `bill dt`, `bill date` | RK |
| `billAmt` | number | `bill amt` |  |
| `payor` | text | `payor` |  |
| `admDate` | date | `adm dt` |  |
| `disDate` | date | `dis dt` |  |
| `bg` | text | `bg` | R |
| `bsg` | text | `bsg` |  |
| `itemCode` | text | `item code` |  |
| `itemDesc` | text | `desc` |  |
| `qty` | number | `qty` |  |
| `itemAmt` | number | `itm amt`, `item amt` | R |
| `discount` | number | `discount` |  |
| `taxValue` | number | `tax value` |  |
| `netAmount` | number | `net amount` | R |
| `department` | department (canonical) | `department` | R |
| `execDoctor` | consultant name (canonical) | `exec doctor` | R |
| `payorType` | text | `payor type` |  |
| `admDoctor` | consultant name (canonical) | `adm doctor` |  |
| `mipcFlag` | text | `mipc flag` |  |
| `serviceType` | text | `service type` | R |
| `orderDate` | date | `order date` |  |
| `ward` | text | `ward` |  |

**Source notes**

- Duplicate header names (`Payor`, `Plan`, `Category`) – the first occurrence is used.
- `Bill Amt` repeats on every line of a bill and is never summed; revenue = Σ `Net Amount` (= `Itm Amt` − `Discount`, validated on every line).
- Lines with executing doctor “Referral Doctor / OTC” cannot be attributed to a consultant.

## Doctor-wise OPD Summary (control totals) (`docwise`)

- **Grain:** summary · **Entity:** Control total · no activity date (control report)
- **Identification:** title matches `/doctor\s*wise\s*report/i`; header columns (all **R** columns must be present); file-name hint `/docwise|doctor\s*wise/i`
- **Duplicate / replacement rule:** control total only
- **Within-file business key (duplicate detection):** `doctor, dept`

| Field | Type | Accepted header names | Flags |
|---|---|---|---|
| `doctor` | consultant name (canonical) | `doctor` | R |
| `dept` | department (canonical) | `department` | R |
| `new` | number | `new` | R |
| `repeat` | number | `repeat` | R |
| `followUp` | number | `follow-up`, `follow up` | R |
| `vc` | number | `vc` | R |
| `total` | number | `total` | R |

**Source notes**

- No date or period in the header: used only as a **control total** and paired with the OPD footfall by matching counts.
- The final row “Total” is captured as the control and excluded from data rows.

## Episode-number prefixes

| Prefix | Meaning (inferred from profiling – confirm with hospital IT) |
|---|---|
| `O` | OP consultation |
| `I` | Inpatient |
| `E` | Emergency |
| `R` | OP diagnostics / referral |
| `H` | Home care |
| `P` | Pharmacy (retail) |
| `D` | Corporate day / other |