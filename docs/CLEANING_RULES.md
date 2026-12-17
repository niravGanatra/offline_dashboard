# Data cleaning rules registry

Generated from `src/js/03-clean.js`. **Corrected** = value changed to a standard form without changing its meaning; **rejected** = not a data row; **quarantined** = a data row that cannot be used safely (counted, source row number kept, nothing fabricated); **flagged** = kept but reported.

| Rule | Layer | Name | Columns | Severity | Action | Description | Logic |
|---|---|---|---|---|---|---|---|
| R-FMT-01 | bronze | Detect true file format | (file) | info | flagged | Sniff the file signature (HTML table, OOXML, BIFF, SpreadsheetML, CSV) irrespective of extension. | `magic bytes / leading markup` |
| R-HDR-01 | silver | Detect header row | (header) | info | flagged | Find the header among the first 15 rows by alias coverage; title/period lines above it are kept as metadata. | `max alias matches` |
| R-SCH-01 | silver | Schema drift | (header) | warn | flagged | Columns added/removed versus the most common layout of the same report across files. | `header signature comparison` |
| R-SCH-02 | silver | Required column missing | R-flagged fields | error | rejected | File rejected with the exact missing header; never computes KPIs from a renamed column. | `alias coverage must be 100 %` |
| R-TXT-01 | silver | Whitespace normalised | all text | info | corrected | Trim, collapse repeated spaces, replace non-breaking spaces. | `s.replace(/[\u00a0\s]+/g,' ').trim()` |
| R-TXT-02 | silver | Unicode normalised | all text | info | corrected | NFKC normalisation (full-width characters, compatibility forms). | `s.normalize("NFKC")` |
| R-TXT-03 | silver | Text case standardised | doctor, department, visitType | info | corrected | Upper-case canonical form for names/departments; hospital visit-type vocabulary (New / Repeat / Follow-up). | `toUpperCase / vocabulary map` |
| R-TXT-04 | silver | Titles / punctuation / "MHB" suffix removed | doctor, department | info | corrected | Remove Dr/Mr/Mrs/Prof prefixes, punctuation and the trailing hospital code so that the same entity matches across reports. | `normDoctor / normDept` |
| R-NULL-01 | silver | Null tokens → missing | all | info | corrected | "NA", "N/A", "-", "NULL" are treated as missing, never as values. | `regex token list` |
| R-DATE-01 | silver | Date format standardised | date fields | info | corrected | DD-MM-YYYY, YYYY-MM-DD, 2-digit years and time-stamped text converted to an epoch-day. | `parseDateTime` |
| R-DATE-02 | silver | Excel serial / Date converted | date fields | info | corrected | Excel serial numbers and Date cells converted without time-zone drift. | `serial − 25569` |
| R-DATE-03 | silver | Invalid / impossible date | date fields | warn | flagged | Unparseable text (e.g. 31/02/2026, 99/99/2026) or year outside 1990–(print year + 1) is cleared to missing and counted – never guessed. | `range check` |
| R-DATE-04 | silver | Row date outside report period | billDate (footfall) | info | corrected | Footfall lines billed just after midnight are counted on the report’s own day (matches the hospital control total). | `clamp to [from,to]` |
| R-DATE-05 | silver | Activity date assigned | activity date | info | corrected | Missing activity date replaced by a documented fallback (cancel date, single-day report period, or dominant file date ≥ 90 %). | `fallback chain` |
| R-NUM-01 | silver | Indian / formatted number converted | amount fields | info | corrected | Commas, ₹ sign, spaces and accounting brackets removed: "₹12,34,567.50" → 1234567.5; "(500)" → −500. | `parseNum` |
| R-NUM-02 | silver | Scientific notation converted | numeric fields | info | corrected | "1.2E+5" → 120000. | `Number()` |
| R-NUM-03 | silver | Invalid number | numeric fields | warn | flagged | Non-numeric text in a numeric field is cleared to missing and counted. | `isNaN` |
| R-ID-01 | silver | Numeric identifier stored as text | episode, billNo | warn | flagged | Identifiers must stay text. Numeric cells are converted to text; leading zeros that Excel already dropped cannot be recovered and are reported. | `String(n)` |
| R-ID-02 | silver | Conflicting identifiers | episode ↔ patient | warn | flagged | The same episode number linked to two different patients inside one report (or across reports in the model). | `episode → pid uniqueness` |
| R-ROW-01 | silver | Blank row removed | (row) | info | rejected | Rows with no cell content. | `all empty` |
| R-ROW-02 | silver | Repeated header row removed | (row) | info | rejected | A header repeated inside the data (page breaks in printed exports). | `≥ 60 % of cells equal header text` |
| R-ROW-03 | silver | Sub-total / grand-total row removed | (row) | info | rejected | Rows labelled Total / Sub total / Grand total are removed from transactional data (captured as control totals for the doctor-wise report). | `/^(grand |sub ?)?total/i` |
| R-ROW-04 | silver | Footer / partial row removed | (row) | info | rejected | Rows far narrower than the header (print footers, notes). | `width < 50 % of header` |
| R-ROW-05 | silver | Missing business key → quarantined | K-flagged fields | warn | quarantined | Rows without their episode / bill identifier cannot be joined or de-duplicated and are quarantined (counted, not used). | `null key` |
| R-ROW-06 | silver | No activity date → quarantined | activity date | warn | quarantined | No usable date and no safe fallback. | `null date after fallbacks` |
| R-DUP-01 | silver | Identical business key inside a file | report key | info | flagged | Kept (may be genuine repeated lines) and reported; business-key de-duplication is applied across files. | `key set` |
| R-DUP-02 | gold | Cross-file duplicate / re-export | activity date | info | rejected | For each activity date only the newest file is authoritative; older rows for that date are superseded. | `date-partition replacement` |
| R-SEQ-01 | silver | Discharge before admission | admDate, disDate | warn | flagged | Date sequence violation: the stay is kept, its length of stay is excluded. | `disDate < admDate` |
| R-FIN-01 | silver | Revenue arithmetic | itemAmt, discount, netAmount | warn | flagged | gross − discount must equal net (±0.50). | `|a−b−c| > 0.5` |
| R-FIN-02 | silver | Refund / adjustment classified | netAmount | info | flagged | Negative revenue lines are genuine refunds / credit adjustments: kept, netted and counted separately – never removed as outliers. | `netAmount < 0` |
| R-FIN-03 | silver | Reversal classified | qty | info | flagged | Footfall lines with Qty −1 are reversals; they net off the original line. | `qty < 0` |
| R-CAT-01 | silver | Inconsistent categorical spelling | payor, bedCat, … | info | flagged | The same category written with different case/spacing; resolved by the master-data module (not silently merged). | `case-insensitive collisions` |

## How to add or disable a rule

* **Cell rule** – add an entry to `CL.RULES` (documentation + audit id) and detection logic to `CL.cellRules` in `src/js/03-clean.js`.
* **Row rule** – append an object `{ id, when(def), run(ctx) }` to `CL.ROW_RULES`; `ctx.get/set` read or change fields of the converted row, `ctx.audit.hit(id, n, column)` records the hit. `MH.clean.ENABLED["R-FIN-01"] = false` disables a rule at run time.
* Rule IDs are stable; the audit trail, exception report and Data Quality page group by ID.

## What the pipeline deliberately does NOT do

* It never deletes negative amounts, refunds, reversals or "unusual" values – they are classified (R-FIN-02, R-FIN-03) and netted.
* It never fills a missing business value: missing stays missing (R-NULL-01, R-DATE-03, R-NUM-03). The only imputations are the documented activity-date fallbacks (R-DATE-04/05), which are counted.
* It never merges consultants or patients by name similarity (see MASTER_DATA_MAPPING.md).
* It never removes outliers statistically.
