# Data dictionary

Only the columns below are ever read from the source files. Everything else (patient name, phone, e-mail, street address, date of birth, …) is deliberately **not extracted** and is never stored.

Types: text, number, date (stored as days since 1970-01-01), time (minutes after midnight), date-time, pseudonymised patient id, canonical consultant / department.

## OPD Footfall (billed consultations)

| Field | Type | Meaning |
|---|---|---|
| `department` | department (canonical) | Clinical department of the consultation (upper-case, trailing "MHB" removed) |
| `doctor` | consultant name (canonical) | Consultant name, canonicalised (titles/punctuation removed, upper-case) |
| `pid` | patient id (pseudonymised) | Hospital number → salted one-way pseudonym; the raw number is never stored |
| `qty` | number | Quantity of the billed consultation line (−1 on reversal lines) |
| `amount` | number | Consultation fee on the footfall report |
| `billDate` | date | Bill / activity date |
| `billTime` | time of day | Bill time (minutes after midnight) |
| `age` | age in years | Patient age (years) |
| `sex` | text | Sex as recorded |
| `episode` | text | Encounter (episode) number – join key between reports (O=OP, I=IP, E=ER, R=OP diagnostics, H=home care, P=pharmacy) |
| `admDate` | date | Admission / registration date |
| `itemCode` | text | Billing item code |
| `itemName` | text | Billing item name |
| `visitType` | text | Hospital visit classification: New / Repeat / Follow-up |
| `payor` | text | Payer (insurer / corporate / "Patient") |
| `pincode` | text | Postal code recorded at registration (coarse geography) |
| `status` | text | Row status on the footfall report (V valid, D discontinued, E edited/reversal) |
| `discReason` | text | Free-text discontinuation reason (not used in KPIs) |

## Video Consult Footfall

| Field | Type | Meaning |
|---|---|---|
| `department` | department (canonical) | Clinical department of the consultation (upper-case, trailing "MHB" removed) |
| `doctor` | consultant name (canonical) | Consultant name, canonicalised (titles/punctuation removed, upper-case) |
| `pid` | patient id (pseudonymised) | Hospital number → salted one-way pseudonym; the raw number is never stored |
| `qty` | number | Quantity of the billed consultation line (−1 on reversal lines) |
| `amount` | number | Consultation fee on the footfall report |
| `billDate` | date | Bill / activity date |
| `billTime` | time of day | Bill time (minutes after midnight) |
| `age` | age in years | Patient age (years) |
| `sex` | text | Sex as recorded |
| `episode` | text | Encounter (episode) number – join key between reports (O=OP, I=IP, E=ER, R=OP diagnostics, H=home care, P=pharmacy) |
| `admDate` | date | Admission / registration date |
| `itemCode` | text | Billing item code |
| `itemName` | text | Billing item name |
| `visitType` | text | Hospital visit classification: New / Repeat / Follow-up |
| `payor` | text | Payer (insurer / corporate / "Patient") |
| `pincode` | text | Postal code recorded at registration (coarse geography) |

## OP Appointments Summary

| Field | Type | Meaning |
|---|---|---|
| `doctor` | consultant name (canonical) | Consultant name, canonicalised (titles/punctuation removed, upper-case) |
| `apptType` | text | Appointment vs walk-in |
| `appDate` | date | Appointment date |
| `appTime` | time of day | Appointment time |
| `checkin` | date-time | Check-in timestamp |
| `consStart` | time of day | Consultation start time |
| `tat` | number | Turn-around time (minutes) from check-in to consultation |
| `procedure` | text | Appointment procedure type |
| `pid` | patient id (pseudonymised) | Hospital number → salted one-way pseudonym; the raw number is never stored |
| `episode` | text | Encounter (episode) number – join key between reports (O=OP, I=IP, E=ER, R=OP diagnostics, H=home care, P=pharmacy) |
| `cancelled` | text | Appointment cancelled (Y/N) |
| `noShow` | text | Patient did not arrive (Y/N) |
| `fee` | number | Consultation fee |
| `speciality` | department (canonical) | Doctor speciality (same vocabulary as department) |
| `age` | age in years | Patient age (years) |
| `method` | text | Booking channel (TRAK, web, call centre …) |
| `source` | text | Marketing source recorded for the booking |
| `bookedAt` | date-time | Date-time the booking was made |
| `payor` | text | Payer (insurer / corporate / "Patient") |
| `country` | text | Patient country |
| `sessionType` | text | AM / PM / video session |
| `billFlag` | text | PAID / Not Ordered / Refunded … |
| `cancelledDate` | date | Date of cancellation |

## Admission List – ALL registrations

| Field | Type | Meaning |
|---|---|---|
| `admDate` | date | Admission / registration date |
| `admTime` | time of day | Admission time |
| `pid` | patient id (pseudonymised) | Hospital number → salted one-way pseudonym; the raw number is never stored |
| `episode` | text | Encounter (episode) number – join key between reports (O=OP, I=IP, E=ER, R=OP diagnostics, H=home care, P=pharmacy) |
| `age` | age in years | Patient age (years) |
| `sex` | text | Sex as recorded |
| `city` | text | City recorded at registration |
| `pincode` | text | Postal code recorded at registration (coarse geography) |
| `doctor` | consultant name (canonical) | Consultant name, canonicalised (titles/punctuation removed, upper-case) |
| `dept` | department (canonical) | Department of the encounter / admission |
| `bedType` | text | Bed type on the encounter |
| `oldNew` | text | Old/New patient flag on the encounter |
| `payor` | text | Payer (insurer / corporate / "Patient") |
| `plan` | text | Payer plan |
| `regDate` | date | First registration date of the patient |
| `newlyReg` | text | Newly registered patient flag (first-ever registration) |
| `mipcSource` | text | Marketing / MIPC referral source |
| `extRefDoctor` | text | External referring doctor |
| `disDate` | date | Discharge date |
| `totalAmount` | number | Total amount on the encounter |
| `language` | text | Preferred language |

## Inpatient List (admissions)

| Field | Type | Meaning |
|---|---|---|
| `episode` | text | Encounter (episode) number – join key between reports (O=OP, I=IP, E=ER, R=OP diagnostics, H=home care, P=pharmacy) |
| `pid` | patient id (pseudonymised) | Hospital number → salted one-way pseudonym; the raw number is never stored |
| `age` | age in years | Patient age (years) |
| `sex` | text | Sex as recorded |
| `ward` | text | Ward |
| `bedCat` | text | Bed category (e.g. GENERAL-A, DAYCARE) |
| `admDate` | date | Admission / registration date |
| `admTime` | time of day | Admission time |
| `disDate` | date | Discharge date |
| `doctor` | consultant name (canonical) | Consultant name, canonicalised (titles/punctuation removed, upper-case) |
| `dept` | department (canonical) | Department of the encounter / admission |
| `estCost` | number | Estimated cost at admission |
| `estLos` | number | Estimated length of stay (days) |
| `payor` | text | Payer (insurer / corporate / "Patient") |
| `payorType` | text | Hospital payer category (Cash / Insurance-TPA / Corporates …) |
| `patientType` | text | Patient type (cash, TPA, GIPSA, MIPC …) |
| `patientCat` | text | E = emergency, O = other |
| `surgMed` | text | Surgical / Medical flag |
| `surgCode` | text | Surgery code |
| `surgName` | text | Surgery / package name |
| `toPay` | text | Cash vs corporate |
| `mipcSource` | text | Marketing / MIPC referral source |
| `regHosp` | text | Registering hospital |
| `admReq` | text | Admission request flag |
| `upgraded` | text | Bed-upgrade flag |
| `arrDate` | date | Arrival date |
| `arrTime` | time of day | Arrival time |

## Discharge List (in-patients)

| Field | Type | Meaning |
|---|---|---|
| `admDate` | date | Admission / registration date |
| `disDate` | date | Discharge date |
| `pid` | patient id (pseudonymised) | Hospital number → salted one-way pseudonym; the raw number is never stored |
| `episode` | text | Encounter (episode) number – join key between reports (O=OP, I=IP, E=ER, R=OP diagnostics, H=home care, P=pharmacy) |
| `payor` | text | Payer (insurer / corporate / "Patient") |
| `age` | age in years | Patient age (years) |
| `sex` | text | Sex as recorded |
| `city` | text | City recorded at registration |
| `doctor` | consultant name (canonical) | Consultant name, canonicalised (titles/punctuation removed, upper-case) |
| `dept` | department (canonical) | Department of the encounter / admission |
| `ward` | text | Ward |
| `referredBy` | text | Referred-by code |
| `netAmount` | number | Net amount (after discount) |
| `refDoctor` | text | Referring doctor |
| `icdCode` | text | ICD code (rarely populated) |

## Discharge Report (IP billing, XLSX)

| Field | Type | Meaning |
|---|---|---|
| `episode` | text | Encounter (episode) number – join key between reports (O=OP, I=IP, E=ER, R=OP diagnostics, H=home care, P=pharmacy) |
| `pid` | patient id (pseudonymised) | Hospital number → salted one-way pseudonym; the raw number is never stored |
| `age` | age in years | Patient age (years) |
| `sex` | text | Sex as recorded |
| `admDoctor` | consultant name (canonical) | Admitting doctor |
| `admDept` | department (canonical) | Admitting department |
| `admDate` | date | Admission / registration date |
| `disDoctor` | consultant name (canonical) | Discharging doctor |
| `disDept` | department (canonical) | Discharging department |
| `disDate` | date | Discharge date |
| `billNo` | text | Bill / invoice number |
| `billDate` | date | Bill / activity date |
| `totalBill` | number | Total bill before payer split |
| `payorAmt` | number | Amount payable by payer |
| `policyDisc` | number | Policy discount |
| `patientAmt` | number | Amount payable by patient |
| `adhocDisc` | number | Ad-hoc discount |
| `netAmount` | number | Net amount (after discount) |
| `payor` | text | Payer (insurer / corporate / "Patient") |
| `payorType` | text | Hospital payer category (Cash / Insurance-TPA / Corporates …) |
| `bedDesc` | text | Bed description |
| `district` | text | District |
| `state` | text | State |
| `country` | text | Patient country |
| `billStatus` | text | Invoice / Credit invoice / Cancelled invoice |
| `los` | number | Hospital-reported length of stay (days) |
| `icuStay` | number | ICU days |
| `wardStay` | number | Ward days |
| `packageAmt` | number | Package amount |
| `nonPackageAmt` | number | Non-package amount |
| `finDisDate` | date | Financial discharge date |

## Revenue – Service Wise

| Field | Type | Meaning |
|---|---|---|
| `pid` | patient id (pseudonymised) | Hospital number → salted one-way pseudonym; the raw number is never stored |
| `episode` | text | Encounter (episode) number – join key between reports (O=OP, I=IP, E=ER, R=OP diagnostics, H=home care, P=pharmacy) |
| `billNo` | text | Bill / invoice number |
| `billDate` | date | Bill / activity date |
| `billAmt` | number | Bill-level amount (repeated on every line – never summed) |
| `payor` | text | Payer (insurer / corporate / "Patient") |
| `admDate` | date | Admission / registration date |
| `disDate` | date | Discharge date |
| `bg` | text | Bill group (service group) |
| `bsg` | text | Bill sub-group |
| `itemCode` | text | Billing item code |
| `itemDesc` | text | Billing item description |
| `qty` | number | Quantity of the billed consultation line (−1 on reversal lines) |
| `itemAmt` | number | Gross line amount |
| `discount` | number | Discount on the line |
| `taxValue` | number | Tax value |
| `netAmount` | number | Net amount (after discount) |
| `department` | department (canonical) | Clinical department of the consultation (upper-case, trailing "MHB" removed) |
| `execDoctor` | consultant name (canonical) | Executing doctor (placeholders "Referral Doctor/OTC" = unattributed) |
| `payorType` | text | Hospital payer category (Cash / Insurance-TPA / Corporates …) |
| `admDoctor` | consultant name (canonical) | Admitting doctor |
| `mipcFlag` | text | MIPC flag |
| `serviceType` | text | OPD/IPD/EMR Revenue or Pharmacy |
| `orderDate` | date | Order date |
| `ward` | text | Ward |

## Doctor-wise OPD Summary (control totals)

| Field | Type | Meaning |
|---|---|---|
| `doctor` | consultant name (canonical) | Consultant name, canonicalised (titles/punctuation removed, upper-case) |
| `dept` | department (canonical) | Department of the encounter / admission |
| `new` | number | New patients |
| `repeat` | number | Repeat patients |
| `followUp` | number | Follow-up visits |
| `vc` | number | Video consults |
| `total` | number | Total |

## Derived entities

| Entity | Built from | Key | Notes |
|---|---|---|---|
| Stay (inpatient) | Inpatient List + Discharge List + Discharge Report | Episode No | admission, discharge, LOS (reported LOS preferred, else date difference), billing; flags `srcAdm/srcDis/srcBill` show which report contributed |
| Patient | pseudonymised hospital number | `pid` | unique counts are per selected period, never summed across days |
| Consultant | canonical name | name | codes in the reports are inconsistent between reports |
| Department / Speciality | canonical department; optional mapping in Settings | name | no speciality master exists in the reports |
| Payer category | hospital-supplied Payor Type; OPD/appointment payers inherit the category learned from revenue/inpatient data | — | unlearned payers show as unclassified |
| Reporting date | activity date of each report | day | coverage = days with ≥ 1 row |
| Performance target | manual entry / CSV / JSON import | month + metric + scope | stored locally |