# Cleaning audit report

## Actual hospital reports (19–20/11/2026)

| Report | Files | Source rows | Rejected | Quarantined | Loaded | Standardised | Corrected | Identical-key flagged |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| Admission List – ALL registrations | 1 | 3,307 | 0 | 0 | 3,307 | 3,307 | 0 | 0 |
| Discharge List (in-patients) | 1 | 182 | 0 | 0 | 182 | 182 | 0 | 0 |
| Discharge Report (IP billing, XLSX) | 2 | 353 | 2 | 0 | 351 | 351 | 4 | 0 |
| Inpatient List (admissions) | 1 | 167 | 0 | 0 | 167 | 167 | 0 | 0 |
| Revenue – Service Wise | 1 | 3,266 | 0 | 0 | 3,266 | 3,266 | 0 | 0 |
| Doctor-wise OPD Summary (control totals) | 1 | 170 | 1 | 0 | 169 | 169 | 0 | 0 |
| OPD Footfall (billed consultations) | 1 | 1,830 | 1 | 0 | 1,829 | 1,829 | 5 | 0 |
| OP Appointments Summary | 1 | 2,925 | 0 | 0 | 2,925 | 2,925 | 187 | 1 |
| Video Consult Footfall | 1 | 88 | 1 | 0 | 87 | 87 | 0 | 0 |

**Rule hits**

| Rule | Name | Action | Hits | Reports |
| --- | --- | --- | --- | --- |
| R-TXT-04 | Titles / punctuation / "MHB" suffix removed | corrected | 26,169 | Admission List – ALL registrations, Discharge List, Discharge Report |
| R-TXT-01 | Whitespace normalised | corrected | 21,516 | Admission List – ALL registrations, Discharge List, Inpatient List |
| R-TXT-03 | Text case standardised | corrected | 7,829 | Admission List – ALL registrations, Revenue – Service Wise, Doctor-wise OPD Summary |
| R-DATE-02 | Excel serial / Date converted | corrected | 1,400 | Discharge Report |
| R-NULL-01 | Null tokens → missing | corrected | 557 | Discharge List, OP Appointments Summary |
| R-DATE-05 | Activity date assigned | corrected | 194 | Discharge Report, OPD Footfall, OP Appointments Summary |
| R-FIN-02 | Refund / adjustment classified | flagged | 45 | Revenue – Service Wise |
| R-FIN-03 | Reversal classified | flagged | 28 | OPD Footfall |
| R-CAT-01 | Inconsistent categorical spelling | flagged | 13 | Admission List – ALL registrations, Discharge List, OP Appointments Summary |
| R-ROW-03 | Sub-total / grand-total row removed | rejected | 5 | Discharge Report, Doctor-wise OPD Summary, OPD Footfall |
| R-DATE-04 | Row date outside report period | corrected | 2 | OPD Footfall |
| R-DUP-01 | Identical business key inside a file | flagged | 1 | OP Appointments Summary |

**Overall index** 95.4 / 100 · before/after: 12,288 source rows → 5 rejected, 0 quarantined, 12,283 loaded; 0 rows superseded by newer files.

## Synthetic 45-day dataset (known ground truth, no patient data)

| Report | Files | Source rows | Rejected | Quarantined | Loaded | Standardised | Corrected | Identical-key flagged |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| Admission List – ALL registrations | 45 | 87,932 | 0 | 0 | 87,932 | 87,932 | 0 | 0 |
| Discharge List (in-patients) | 45 | 6,882 | 0 | 0 | 6,882 | 6,882 | 0 | 0 |
| Discharge Report (IP billing, XLSX) | 90 | 11,834 | 0 | 0 | 11,834 | 11,834 | 0 | 0 |
| Inpatient List (admissions) | 45 | 6,877 | 0 | 0 | 6,877 | 6,877 | 0 | 0 |
| Revenue – Service Wise | 45 | 1,31,844 | 0 | 0 | 1,31,844 | 1,31,844 | 0 | 4 |
| Doctor-wise OPD Summary (control totals) | 45 | 945 | 45 | 0 | 900 | 900 | 0 | 0 |
| OPD Footfall (billed consultations) | 45 | 75,331 | 0 | 0 | 75,331 | 75,331 | 0 | 6 |
| OP Appointments Summary | 45 | 1,20,022 | 0 | 0 | 1,20,022 | 1,20,022 | 0 | 160 |
| Video Consult Footfall | 45 | 3,312 | 0 | 0 | 3,312 | 3,312 | 0 | 0 |

**Rule hits**

| Rule | Name | Action | Hits | Reports |
| --- | --- | --- | --- | --- |
| R-TXT-04 | Titles / punctuation / "MHB" suffix removed | corrected | 8,97,831 | Admission List – ALL registrations, Discharge List, Discharge Report |
| R-TXT-03 | Text case standardised | corrected | 2,72,372 | Revenue – Service Wise, OPD Footfall, OP Appointments Summary |
| R-DATE-02 | Excel serial / Date converted | corrected | 35,502 | Discharge Report |
| R-FIN-03 | Reversal classified | flagged | 900 | OPD Footfall |
| R-TXT-01 | Whitespace normalised | corrected | 270 | Admission List – ALL registrations, Discharge List, Inpatient List |
| R-DUP-01 | Identical business key inside a file | flagged | 170 | Revenue – Service Wise, OPD Footfall, OP Appointments Summary |
| R-ROW-03 | Sub-total / grand-total row removed | rejected | 45 | Doctor-wise OPD Summary |

**Overall index** 100.0 / 100 · before/after: 4,44,979 source rows → 45 rejected, 0 quarantined, 4,44,934 loaded; 0 rows superseded by newer files.

## Interpretation notes

* *Standardised* is nearly 100 % because every department is normalised (upper-case, "MHB" suffix removed) and every date / number is converted – it describes format standardisation, not data errors.
* *Corrected* = rows whose activity date was assigned from a documented fallback (e.g. cancelled appointments without an appointment date, footfall lines billed after midnight) or whose unreadable value was cleared.
* *Rejected* = non-data rows (sub / grand totals, footers, repeated headers). *Quarantined* = data rows that cannot be used safely (missing business key / date). Blank rows are not records and are not counted.
* Nothing was fabricated: missing values stay missing.
