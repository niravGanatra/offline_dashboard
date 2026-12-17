# User manual – Hospital Analytics Dashboard

## 1. What it is

A single file, **`Dashboard.html`**, that turns the reports you download from the hospital software into an interactive dashboard. It works fully **offline**, needs **no installation or administrator rights**, and **no data ever leaves your computer** (the page is blocked from making any network request).

Works in **Microsoft Edge** and **Google Chrome** (Chromium-based, recent versions).

## 2. First use (2 minutes)

1. Extract `MH_Dashboard_Portable.zip` anywhere (Desktop, Documents, a USB stick…). If Windows shows *"protected your PC"* or the page will not open, right-click the ZIP → **Properties → Unblock → OK** and extract again.
2. Put the downloaded reports in **one folder** (sub-folders are fine), e.g. `D:\HospitalReports`. Do **not** use the Downloads, Desktop or Documents folder itself – Edge/Chrome refuse to share those system folders; create a sub-folder such as `Downloads\MH`.
3. Double-click **`Dashboard.html`**.
4. Click **📁 Select Reports Folder**, choose the folder, and click **View files / Allow** when the browser asks for read access.
5. A **Processing summary** shows what was found. Close it – the dashboard is ready.

## 3. Daily routine

1. Download the day's reports from the hospital software into the same folder (file names such as `opd_footfalls (3).xls` are fine).
2. Open `Dashboard.html` – the last data appears instantly from the local cache.
3. Click **⟳ Refresh Dashboard**. The browser asks you to confirm access to the folder again (a safety feature – the dashboard never has silent, permanent access). Only **new or changed files** are read.

### Which reports are understood

| Report | Used for |
|---|---|
| OPD Foot Fall (`opd_footfalls.xls`) | OPD visits, new/repeat/follow-up, department & consultant footfall, hours |
| Video-consult footfall (`vc.xls`) | video consults |
| OP appointment summary (`opsummary.xls`) | appointments, cancellations, no-shows, booking channel / source |
| Admission List – ALL | encounters registered, new registrations, geography |
| Inpatient List | admissions, emergency vs other, day-care, surgical admissions, census |
| Discharge List | discharges, length of stay, long stays |
| Discharge Report (`.xlsx`) | hospital length of stay, ICU/ward stay, final IP bills |
| Revenue Service Wise | revenue (gross / discount / net), service, department, consultant |
| Doctor Wise Report (`docwise.xls`) | **control total** – checked against the OPD footfall (not charted) |

Names do not matter – reports are recognised by their **content**. A file saved as `.xlsx` that is really HTML, or the other way round, is handled. Reports from other days may simply be added; **you never delete old files** (unless you want them removed from the dashboard).

## 4. Screen layout

* **Left menu:** Overview · OPD · IPD & Admissions · Discharges · Revenue · Consultants · Marketing Intelligence · Surgical & Robotics · Targets · Data Quality · Settings.
* **Top bar:** the action buttons and the **global filters** – date range (defaults to **All data** – the full range found in your files; the optional shortcuts Latest day, 7d, 30d, MTD, Prev month, FY YTD are all measured back from the newest date in the files, never from the computer’s clock), Department, Speciality, Consultant, Patient category (New / Repeat / Follow-up), Admission type, Payer category. Active filters appear as removable chips. A small note appears on a chart when a filter does not exist in that report (for example payer category on the Discharge List).
* **ⓘ icons** next to every KPI explain the definition, formula, source report and limitations.
* **Tables:** click a column to sort, type to search, use **⇩ Export CSV**. Click a department or consultant row for a drill-down.

### Understanding "0", "no data" and "unavailable"

| You see | Meaning |
|---|---|
| **0** | a loaded report covers the date and nothing happened |
| **No data** / *no data* | **no loaded report covers that period** (e.g. last month's comparison before you loaded it) – *not* zero |
| **partial: 3/30 days** | only some days of the window have data |
| **Unavailable** | the needed report or field is not part of the loaded data at all (the card says what is needed) |

## 5. The pages

* **Overview** – latest day, previous day, MTD, same period last month, previous month, FY-YTD, last year, daily average, month-end projection, target achievement for each KPI; trend with 7-day average; revenue by stream; admission type; top departments; automated insights. Each KPI is anchored on **its own report's latest date** (shown at the top), so a report that lags by a day is not mixed with a fresher one.
* **OPD** – visits, unique patients, new/repeat/follow-up, video consults, department and consultant footfall, weekday and hour patterns, department growth/decline, appointments (booked, cancelled, no-show, channel), **OPD→IPD conversion** (patient-level, 30-day window; says when the follow-up window is incomplete).
* **IPD & Admissions** – admissions, day-care, emergency share, surgical share, **census**, **bed occupancy** (enter bed capacity in Settings), trends, department/consultant admissions, admission source, payer mix, bed category.
* **Discharges** – discharges, average LOS (all / excluding day-care), median, long-stay patients (table), LOS distribution, admission-vs-discharge reconciliation. *Discharge turnaround is unavailable (needs timestamps).*
* **Revenue** – gross, discount, net, OPD / IPD / emergency, pharmacy share, average revenue per encounter, by stream, service group, item, department, consultant, speciality, payer, growth vs the previous period; IP discharge billing (separate from service-wise revenue).
* **Consultants** – ranking table with OPD, appointments, admissions, discharges, revenue, IP billing, admissions per 100 OPD, patient-level conversion, growth vs previous period, target achievement; top consultants; fastest growing / declining.
* **Marketing Intelligence** – growing and declining specialities, patient acquisition, referral & source analysis, geography (city, pincode, country), conversion/revenue opportunities, no-show leakage, and performance gaps from the insights engine.
* **Surgical & Robotics** – surgical admissions, robotic (keyword-based), speciality and procedure volumes, targets. Robot-wise and surgeon-wise views are marked unavailable and list the report needed.
* **Targets** – see §6. **Data Quality** – see §7. **Settings** – see §8.

## 6. Targets

Targets → *Add or update a target*: choose **month**, **metric** (OPD footfall, admissions, discharges, net revenue, surgeries, robotic procedures), **applies to** (hospital, department, speciality, consultant) and the monthly value. The table shows for the chosen month: target, actual (MTD), achievement %, remaining, **required daily run rate**, **current daily run rate**, **projected month-end**, projected achievement and gap. Projections need ≥ 3 days of data in the month. Targets also drive the *Target ach.* column on the Overview and Consultants pages.

**Backup:** *Export targets (JSON / CSV)* and *Import targets (JSON / CSV)*. CSV columns: `month,metric,scope_type,scope_key,value` (month `2026-11`; scope_key is the upper-case department/consultant name without "MHB"; leave blank for hospital).

## 7. Data Quality

Open it regularly – it is the dashboard's honesty page: files discovered / processed / failed / skipped, duplicates and removed files, latest reporting date, last successful refresh, **reconciliations** (OPD footfall vs the doctor-wise report incl. every consultant; admissions vs Admission List; discharges vs final bills; LOS; revenue arithmetic; episode linkage), **reporting-period coverage with missing dates**, **records excluded from calculations**, validation warnings, missing fields, the **data source used for each KPI** and the **file register**. Nothing is hidden: failed or unrecognised files are listed with the reason.

## 8. Settings

* **Bed capacity** – enables occupancy %.  **Long-stay threshold**, **history needed for trend insights**, **parallel workers**.
* **Robotic keywords** – matched against *Surgery Name* (default: robot, da vinci, mako, rosa, cuvis, versius).
* **Department → speciality mapping** – one `DEPARTMENT = Speciality` per line (no speciality master exists in the reports).
* **Backup & restore** of settings + targets (never report data).
* **System & storage** – capabilities (storage, folder access, workers), timings, browser storage used. **Privacy** – what is stored.

## 9. Actions menu

| Action | What it does |
|---|---|
| **Select Reports Folder** | choose / change the reports folder (access is granted by you each session) |
| **Refresh Dashboard** | re-scan, process new/modified files, rebuild |
| **Force Full Refresh** | re-read every file and rebuild all cached extracts (after an update of the dashboard or if you doubt the cache) |
| **View Processing History** | every refresh run + the file register |
| **View Data Quality Issues** | all warnings and errors in one searchable table |
| **Export Dashboard Summary** | printable HTML (print → Save as PDF), KPI CSV, JSON – aggregates only |
| **Clear Local Cache** | deletes cached report data & history (keeps settings and targets) |

## 10. What happens to special files

| Situation | Behaviour |
|---|---|
| Same file copied / renamed / placed in a sub-folder | recognised by content – counted **once** |
| Same day re-exported later | the newer file replaces the older rows for that day only |
| Month-to-date / multi-day export | replaces the daily rows for the dates it covers; no double counting |
| A day's file deleted | that day becomes *missing* (gap reported), not zero |
| File still downloading | skipped this time, picked up on the next refresh |
| Excel lock file `~$x.xlsx`, `.tmp`, `.txt` | skipped (listed) |
| Corrupted / empty file | listed as **failed** with the reason, retried next refresh |
| Column renamed in the hospital software | file rejected with *"structure changed – missing column X (expected header …)"* so wrong numbers are never produced; extra new columns are ignored |

## 11. Privacy in one paragraph

Only the analytic columns are read. Patient names, phone numbers, e-mail addresses, street addresses and dates of birth are **never** read or stored; the hospital number is turned into a one-way, salted code. The cache lives only in this browser's local storage on this computer. The page has no network access. Use **Clear Local Cache** (or *Delete all local data* in Settings) to remove it, and treat the browser profile as confidential.


---

# What is new in version 2 – intelligence layer

## New and redesigned pages
| Page | What it gives you |
|---|---|
| **Overview** | KPI cards with sparklines, comparison with the previous day and the same weekday, target bullet charts, cumulative performance vs target trajectory (+ forecast), revenue contribution waterfall, speciality growth matrix, opportunity ranking, high-priority risks, data-freshness chips |
| **Management Intelligence** | Daily / weekly / monthly summaries (what happened · where · how significant · what contributed · what to investigate), prioritised insights by category with source, baseline, reliability and drill-down links |
| **OPD** | Trend with previous-period / last-month / last-year overlay and anomaly markers, calendar heatmap, department small multiples, consultant ranking and rank movement, new/repeat composition, weekday × hour heatmap, weekday seasonality, control chart, new registrations, cohort retention, return intervals, PIN-code catchment, OPD→IPD journey (funnel, department flow, days to admission) |
| **IPD & Admissions** | Admissions with anomaly markers, admission-category mix, census (semi-additive), admissions vs discharges reconciliation, department dumbbell (previous vs current), LOS histogram and box plot, patient-level conversion |
| **Revenue** | Trend with overlays, composition by stream, treemap, variance waterfall, Pareto, volume-vs-average-value effect, revenue per episode, volume-vs-value bubble, payer mix, hierarchy sunburst, month-end forecast |
| **Consultants** | Scorecards with sparklines and rank change, volume-vs-revenue bubble, box plot of the spread inside each department, correlation heatmap, slope chart, growth / decline, target bullets; click a name for the full profile |
| **Marketing Intelligence** | Configurable growth matrix, growth-driver waterfall with volume vs average-value split (choose metric, dimension and comparison), concentration (Pareto, HHI, Gini), referral flow, conversion funnel, descriptive volume ratios, opportunity prioritisation with visible weights and a prioritised investigation queue |
| **Forecast & Scenarios** | Month-end forecasts with method comparison (WAPE / MAE), reliability, required vs forecast daily run-rate, target shortfall, and a clearly labelled **simulation** with sliders (OPD growth, conversion, revenue per encounter, surgical volume, robotic adoption, consultant activity, remaining days) |
| **Visual Explorer** | Pick a metric, dimension, period, comparison and aggregation; the app recommends suitable charts (and says why others are blocked), draws it, lets you save the configuration, export PNG / CSV |
| **Data Quality** | Cleaning pipeline (Bronze → Silver → Gold → Intelligence), before-vs-after table, quality index with editable weights, report × dimension heatmap, completeness heatmap, missing / duplicate / invalid distributions, freshness, date-coverage timeline, schema changes, unmapped entities, reconciliation, trend across refreshes, rule-level audit trail with drill-down, model checks, downloadable cleaning summary and exception report |
| **Master Data** | Review suggested matches (consultants, departments), create manual mappings, classify departments (speciality, service line), manage categories, export / import mappings, decision log |

## Interaction rules (the same everywhere)
* **Hover** for values · **click a legend item** to hide a series · **mouse wheel / slider** to zoom a time series · **↺** resets · **⤢** full screen (Esc exits) · **PNG** · **CSV** (the aggregated data behind the chart) · **ⓘ** metric definition.
* **Click a category** (department, speciality, payer, patient category, admission type) to filter the whole dashboard; the **Drill path** chips at the top show what is applied and **Reset filters** clears them. Click a **consultant** to open the profile; click a **date point** on a trend to narrow to that day. If a filter does not exist in a report the page says so instead of silently ignoring it.
* Charts that need history or linked records say exactly what is missing (for example “needs a previous period of equal length” or “follow-up window incomplete – lower bound”).

## Reading the intelligence honestly
* **Insights describe, they do not explain.** “Revenue −14 % in Orthopaedics” is observed; the investigation steps are prompts, not causes.
* **Anomalies need ≥ 28 days** and are compared with the same weekday; a day with far fewer rows than usual is labelled a *probable data issue*.
* **Forecasts need ≥ 28 days**; a range is shown only when enough backtests exist. The chosen method and its measured error are always visible.
* **Conversion** is shown as a rate only when patients can be linked by hospital number; “admissions per 100 OPD visits” is a descriptive ratio.
* The **opportunity index** and the **data-quality index** are transparent aids with visible weights, not scientific measures or revenue promises.

## Master data workflow
1. Open **Master Data → Consultants**. Suggestions list two names, a confidence score and the evidence.
2. Choose **keep A**, **keep B** (the other becomes an alias) or **different** (never proposed again). Nothing is merged without your decision.
3. Approved mappings are stored in this browser and applied to every future refresh. **Export mappings** to back them up or share; **Import** to restore.

## Settings → Analytics
Alert thresholds (anomaly z, minimum change, history needed, concentration, no-show), holidays (ISO dates), data-quality weights (Data Quality page), opportunity weights (Marketing), matrix axes / cut-offs (Marketing).
