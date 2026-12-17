# Hospital Analytics Dashboard (Offline Portable Edition · v2.0.0)

A self-contained, single-file (**`Dashboard.html`**) hospital business intelligence application that transforms raw hospital software exports into an interactive executive, clinical, operational, financial, and marketing analytics suite.

- **100% Offline & Zero-Install:** Double-click `Dashboard.html` in Microsoft Edge or Google Chrome. No server, Python, Node.js, database, Docker, browser extension, or administrator rights required.
- **Privacy-by-Design:** No data ever leaves your computer (enforced by a strict `Content-Security-Policy: connect-src 'none'`). Patient names, phone numbers, email addresses, street addresses, and dates of birth are **never read or stored**; hospital numbers are one-way salted pseudonyms.
- **Honest Analytics:** Strictly separates `0`, `No data`, `Partial`, and `Unavailable`. Prevents double-counting across re-exports and cumulative files, blocks invalid aggregations (like summing bed census across days), and explains every KPI and chart in plain English with **ELI5 (Explain Like I'm 5) examples** inside every **`ⓘ`** tooltip.

---

## Table of Contents

1. [Quick Start (2 Minutes)](#1-quick-start-2-minutes)
2. [Daily Workflow](#2-daily-workflow)
3. [Dashboard Pages & Capabilities (15 Modules)](#3-dashboard-pages--capabilities-15-modules)
4. [Plain-English Guide to Key Hospital Metrics (ELI5)](#4-plain-english-guide-to-key-hospital-metrics-eli5)
5. [Supported Hospital Reports & Double-Count Prevention](#5-supported-hospital-reports--double-count-prevention)
6. [Architecture & Medallion Data Pipeline](#6-architecture--medallion-data-pipeline)
7. [Data Quality, Cleaning Rules & Master Data](#7-data-quality-cleaning-rules--master-data)
8. [Statistical Intelligence, Forecasting & Scenario Planning](#8-statistical-intelligence-forecasting--scenario-planning)
9. [Privacy, Security & Local Storage](#9-privacy-security--local-storage)
10. [Performance Benchmarks & Validation Summary](#10-performance-benchmarks--validation-summary)
11. [Troubleshooting & Runtime Recovery](#11-troubleshooting--runtime-recovery)
12. [Package Directory & Documentation Index](#12-package-directory--documentation-index)

---

## 1. Quick Start (2 Minutes)

1. **Extract the portable folder** anywhere on your computer or USB drive.
   - *Windows tip:* If Windows SmartScreen blocks the file or the page opens blank, right-click the ZIP → **Properties → Unblock → OK**, then extract again.
2. **Place your hospital exports in a dedicated sub-folder** (e.g. `D:\HospitalReports` or `Downloads\MH`).
   - Do **not** select `Downloads`, `Desktop`, `Documents`, or a drive root directly—Edge and Chrome block browser folder access to system roots for security. Sub-folders inside your chosen folder are scanned recursively.
3. **Double-click [`Dashboard.html`](Dashboard.html)** (opens in Edge or Chrome).
4. Click **📁 Select Reports Folder**, pick your reports sub-folder, and click **View files / Allow** when prompted.
5. Review the **Processing Summary** modal (files discovered, rows extracted, timings, any warnings) and close it—your dashboard is ready.

---

## 2. Daily Workflow

1. Download the day's exports from the hospital software into the same reports folder (browser duplicates like `opd_footfalls (3).xls` or sub-folders by month are handled automatically).
2. Open `Dashboard.html`—previously processed data loads immediately from local browser cache (`IndexedDB`).
3. Click **⟳ Refresh Dashboard** and confirm folder read access when the browser prompts (browsers intentionally require per-session confirmation so no web page can silently read local files).
4. **Incremental processing:** Unchanged files are skipped without reading; renamed/copied files are recognized by content hash; only genuinely new or modified files are parsed.

> **Never delete old files** unless you intentionally want those dates removed from the dashboard—removing a file causes its dates to appear as *missing* (reported as coverage gaps), never silently replaced by zero.

### Top Bar & Universal Controls

- **Global Filters:** Date range (defaults to **All data**, with presets *Latest day*, *7d*, *30d*, *MTD*, *Prev month*, *FY YTD* anchored to the **newest date in your files**, never the PC clock), Department, Speciality, Consultant, Patient Category (`New`/`Repeat`/`Follow-up`), Admission Type (`Emergency`/`Non-emergency`), and Payer Category.
- **Cross-Filtering & Drill-Downs:** Click any department, speciality, payer, or category bar/tile to filter the entire dashboard (active filters appear as removable chips at the top with a one-click reset). Click any consultant to open their full **Consultant Profile** modal; click a date point on a trend chart to narrow to that day.
- **Chart Card Tools:** Every v2 chart supports hover tooltips, legend toggling, mouse-wheel/slider zoom on time series, **↺ Reset**, **⤢ Full Screen** (`Esc` to exit), **PNG** image download, **CSV** download of the underlying aggregated numbers, and **`ⓘ`** layman-friendly help tooltips.
- **Layman-Friendly `ⓘ` Tooltips:** Hover over (or **click to pin**) any **`ⓘ`** icon to read:
  - **In plain English** — jargon-free explanation of the KPI or chart.
  - **Simple example (ELI5)** — an everyday numeric example or analogy.
  - **Technical details** — exact definition, calculation formula, authoritative source report, and caveats.
- **Actions Menu:** *Force Full Refresh*, *View Processing History* (last 200 runs + full file register), *View Data Quality Issues*, *Export Dashboard Summary* (aggregate-only printable HTML/PDF, KPI CSV, and JSON), and *Clear Local Cache* (preserves Settings and Targets).

---

## 3. Dashboard Pages & Capabilities (15 Modules)

| # | Page | What It Delivers |
|---|---|---|
| 1 | **Overview** | Freshness lag chips, overall DQ index chip, executive KPI cards with 30-day sparklines (anchored on each report's own latest date), target bullet charts, cumulative MTD vs. target & forecast trajectory, department revenue contribution waterfall, speciality growth matrix, top business opportunities, high-priority risks, and trend chart with weekday-adjusted anomaly markers. |
| 2 | **Management Intelligence** | Deterministic, non-causal Daily / Weekly / Monthly summaries (*What happened · Where · How significant · What contributed · What to investigate*), ranked & grouped insights by category with reliability badges and drill-down links, plus a transparent list of skipped rules waiting for more history. |
| 3 | **OPD** | Visits, unique patients, New/Repeat/Follow-up mix, video consults, daily trend with prev-period / last-month / last-year overlays & anomalies, calendar heatmap, top-8 department small multiples, consultant ranking & weekly bump chart, weekday × hour arrival heatmap, weekday box plots, I-MR control chart, new registrations, weekly cohort retention heatmap, return-interval histogram, PIN-code catchment, patient-level OPD → IPD conversion funnel & Sankey department flow, and appointment no-show/cancellation breakdowns. |
| 4 | **IPD & Admissions** | Admissions, day-care share, emergency vs. non-emergency share, surgical share, reconstructed end-of-day inpatient census & bed occupancy %, admissions vs. discharges cumulative net reconciliation, department previous-vs-current dumbbell chart, length-of-stay histogram & department box plots, and patient-level conversion table. |
| 5 | **Discharges** | Discharges, ALOS (all & excluding day-care), median LOS, LOS distribution buckets, long-stay watch-list (in-house & discharged, episode numbers only), and discharge-list vs. final-bill reconciliation. *(Discharge turnaround time is explicitly marked unavailable—source lacks order/departure timestamps.)* |
| 6 | **Revenue** | Net & gross revenue, discounts & discount rate, OPD / IPD / Emergency streams, average revenue per billed episode (ARPE), trend overlays, stacked stream area, speciality → department treemap, department variance waterfall, consultant Pareto (80/20 + HHI/Gini), volume-vs-average-value decomposition, ARPE trend, volume-vs-value scatter, 3-level hierarchy sunburst, payer mix by stream, and month-end revenue forecast. *(IP discharge billing is shown separately to prevent double counting.)* |
| 7 | **Consultants** | Searchable, sortable consultant scorecards with sparklines, rank movement (`▲`/`▼`), department peer context, OPD-vs-revenue scatter, within-department spread box plot, Spearman rank correlation heatmap, slope chart, growth/decline diverging bars, consultant target bullet charts, and full modal Consultant Profiles. *(Filters out rooms and `"Referral Doctor/OTC"` placeholders by default, with a toggle to inspect them.)* |
| 8 | **Marketing Intelligence** | Configurable 4-quadrant Speciality Growth Matrix (*Growth leaders*, *Emerging opportunities*, *Established services*, *Areas requiring intervention*), multi-dimension Growth Drivers waterfall with volume-vs-rate split, consultant & department revenue concentration (Pareto, Top-N, HHI, Gini), appointment source → speciality Sankey flow, referral mix, linked patient conversion funnel, descriptive admissions-per-100-OPD lollipop chart, and editable-weight Opportunity Prioritisation Index & investigation queue. |
| 9 | **Surgical & Robotics** | Surgical admissions, keyword-flagged robotic procedures (`robot`, `da vinci`, `mako`, `rosa`, `cuvis`, `versius` — editable in Settings), speciality & procedure tables, and targets. *(Robot-wise and console-surgeon views are explicitly marked unavailable and name the missing source fields.)* |
| 10 | **Forecast & Scenarios** | Month-end forecasts for key additive metrics selected via rolling-origin backtesting across 7 methods (showing WAPE, MAE, origins, reliability, and empirical 10th–90th percentile uncertainty bands when ≥ 8 origins exist), plus a clearly badged **What-If Scenario Simulator** with sliders for OPD growth, conversion/ratio, ARPE, surgical volume, robotic adoption, remaining days, and individual consultant activity. |
| 11 | **Targets** | Add, edit, and import/export (JSON/CSV) monthly targets at Hospital, Department, Speciality, or Consultant scope. Tracks MTD actual, achievement %, remaining gap, current vs. required daily run rate, linear month-end projection (≥ 3 days), and projected surplus/shortfall. |
| 12 | **Visual Explorer** | No-code chart builder: pick Metric, Dimension, Time Grain, Time Aggregation, Comparison Period, Top-N, and optional 2nd Metric (bubble). Automatically enforces additivity rules (explaining why invalid charts/aggregations are blocked), recommends suitable visualizations, shows the underlying table, and lets you save/export/import chart configurations locally. |
| 13 | **Data Quality** | Visual Bronze → Silver → Gold → Intelligence pipeline summary, before-vs-after cleaning table, downloadable **Cleaning Summary CSV** and **Exception Report CSV** (zero PII), configurable 7-dimension DQ Index & report × dimension heatmap, required-field completeness heatmap, missing/duplicate/invalid distributions, file freshness & date-coverage timeline, schema drift detector, unmapped entities, automated reconciliations (including 100% consultant-level OPD check vs. Doctor-wise report), DQ trend across refreshes, clickable rule-level audit trail, Gold model cardinality checks, and detailed file register. |
| 14 | **Master Data** | Human-in-the-loop entity review for Consultants, Departments, Payers, Referrals, Service Lines, and Patient Categories. Shows fuzzy match suggestions with confidence scores and evidence (*keep A*, *keep B*, or *different* — never auto-merged), manual alias creation, department → speciality & service-line classification, decision log, and JSON export/import (replace or merge). |
| 15 | **Settings** | Operational bed capacity (enables Occupancy %), long-stay threshold, minimum history for trend insights, parallel worker count, robotic procedure keywords, department → speciality map, **Runtime Column Name Overrides** (recover from hospital software column renames without rebuilding), Analytics alert thresholds & public holidays list, backup/restore of Settings + Targets, system/storage diagnostics, and privacy/cache wipe controls. |

---

## 4. Plain-English Guide to Key Hospital Metrics (ELI5)

Every metric and chart concept in the dashboard includes a built-in **`ⓘ`** tooltip with an ELI5 example (full list in [`docs/KPI_DEFINITIONS.md`](docs/KPI_DEFINITIONS.md)). Here are the most important distinctions to know:

| Concept | Plain-English Meaning & Simple Example |
|---|---|
| **`0` vs. `No data` vs. `Partial` vs. `Unavailable`** | **`0`** = we loaded the file and genuinely nothing happened. **`No data`** = no file was loaded for those dates (e.g., last month isn't loaded yet). **`Partial (3/30 days)`** = only some days in that window exist. **`Unavailable`** = the hospital export doesn't include that field (e.g., bed capacity before you enter it in Settings). |
| **OPD Visits vs. Unique Patients** | If Priya sees a heart doctor in the morning and a skin doctor in the afternoon, **OPD Visits = 2**, but **Unique Patients = 1**. Reversed bills (`Qty = -1`) cancel out the original (`+1`). |
| **Admissions vs. Inpatient Census** | Think of a hotel: **Admissions** = how many new guests checked in today. **Census** = how many guests are sleeping in beds tonight at midnight. You can add Ward A + Ward B tonight, but you **never** add Monday's census + Tuesday's census (you'd count the same sleeping patient twice!). |
| **Service-Wise Revenue vs. IP Discharge Billing** | **Service-wise Net Revenue** tallies daily line-item charges (minus discounts & refunds). **IP Discharge Billing** is the final checkout invoice at discharge. They are kept **separate** so inpatient money is never double-counted. |
| **OPD → IPD Conversion vs. Admissions per 100 OPD** | **Conversion** tracks the *exact same person* (via masked hospital ID) from an OPD visit to an admission within 30 days. **Admissions per 100 OPD** simply divides total admissions by total OPD visits without linking patients—labeled a *descriptive volume ratio*. |
| **Additive / Semi-Additive / Non-Additive** | **Additive** (visits, revenue) can be summed anywhere. **Semi-additive** (census) can be summed across departments on one day, but uses last/average/max over time. **Non-additive** (unique patients, ALOS, rates) must be calculated fresh for each slice—the Explorer blocks Treemaps/Pareto/Waterfalls for them automatically. |
| **Volume vs. Average-Value Effect** | If revenue grew by +₹5 L, did more patient episodes happen (**Volume effect**) or did the average bill size go up (**Average-value effect**)? Both pieces always add up to the exact rupee change. |

---

## 5. Supported Hospital Reports & Double-Count Prevention

Reports are recognized by **content and column structure**, not by filename or file extension. Eight of nine standard hospital `.xls` exports are actually HTML `<table>` files (some with malformed `<th>` cells outside `<tr>`); the dashboard sniffs magic bytes/markup to detect **HTML tables**, **OOXML `.xlsx`**, **BIFF `.xls`**, **SpreadsheetML XML**, and **CSV**.

| Report ID | Source Report | Grain & Consolidation Rule | Primary Role |
|---|---|---|---|
| `opd_footfall` | OPD Foot Fall (`opd_footfalls.xls`) | **Transaction** — date-partition replacement | Authoritative OPD visits (`Σ qty`), visit types, consultant/dept footfall, hourly pattern, unique OPD patients |
| `vc_footfall` | Video Consult Footfall (`vc.xls`) | **Transaction** — date-partition replacement | Authoritative video/tele consultations (distinguished by missing `Status` + video item names) |
| `appointments` | OP Appointments Summary (`opsummary.xls`) | **Transaction** — date-partition replacement | Booked, cancelled, no-shows, booking channel, marketing source |
| `admission_all` | Admission List – ALL (`AdmissionList.xls`) | **Transaction** — date-partition replacement | All registered encounters (`O`/`I`/`E`/`R`/`H`/`P`/`D`), newly registered patients, geography, IP cross-check |
| `inpatient` | Inpatient List (`Inpatient List.xls`) | **Snapshot** — merged per `episode` | Authoritative IP admissions, day-care, emergency (`E`) vs. other (`O`), surgical & keyword robotic flags, census |
| `discharge_list` | Discharge List (`Discharge List.xls`) | **Snapshot** — merged per `episode` | Authoritative clinical discharges, date-based LOS, census |
| `discharge_bill` | Discharge Report (`Discharge Report.xlsx`, 2 sheets) | **Snapshot** — merged per `episode + billNo` | Final IP discharge bills (excluding cancelled invoices), hospital time-based LOS, ICU/ward stay |
| `revenue_service` | Revenue – Service Wise (`Revenue Service Wise Report.xls`) | **Transaction** — date-partition replacement | Authoritative Gross, Discount, Net revenue (`Σ netAmount`; ignores repeated `Bill Amt`), streams, payer mix, ARPE |
| `docwise` | Doctor-wise OPD Summary (`docwise.xls`) | **Control Summary** — not charted | Hospital control total used strictly for automated reconciliation (matches 167/167 consultants on sample data) |

### How Overlap & Re-Exports Are Handled Safely
- **Duplicate/renamed copies:** Recognized via `hashBytes` content hash—reused from cache with zero double counting.
- **Re-exported days or Month-to-Date (MTD) cumulative files:** For transaction reports, the **most recently printed file** (`PRINTED ON` header stamp → file modified time → filename) wins **per activity date**, superseding older rows only for dates it actually contains. If a newer file holds `< 50%` of the older file's rows for a date, a *possible partial export* warning is raised.
- **Episode snapshots:** Inpatient, Discharge List, and Discharge Report rows merge per episode (newest non-empty value wins) into the unified Gold **`Stay`** entity (1:1 episode key validated).
- **Files still downloading:** Files modified within the last 4 seconds are re-checked after 1.5 seconds and deferred if still changing.
- **Locked/temp/corrupt files:** `~$*`, `.tmp`, `.crdownload`, and unsupported types are skipped and listed; empty, corrupt, or `> 200 MB` files fail visibly and retry automatically on the next refresh.

See [`docs/REPORT_MAPPING.md`](docs/REPORT_MAPPING.md) and [`docs/report-mapping.json`](docs/report-mapping.json) for complete column aliases and flags.

---

## 6. Architecture & Medallion Data Pipeline

```text
Reports Folder (Local)                         Browser (file://Dashboard.html · connect-src 'none')
┌─────────────────────────┐  File System API  ┌──────────────────────────────────────────────────────┐
│ *.xls (HTML/BIFF/XML)   │ ────────────────▶ │ Main Thread: scan → size/mtime skip → hashBytes()    │
│ *.xlsx, sub-folders     │  (or webkitdir)   │        │                              ▲              │
└─────────────────────────┘                   │        ▼ ArrayBuffer                  │ Silver       │
                                              │ ┌─────────────────────────┐  transfer │ extracts     │
                                              │ │ Inline Blob Worker Pool │───────────┘ + audit      │
                                              │ │ sniff → parse → clean   │                          │
                                              │ │ classify → pseudonymise │                          │
                                              │ └─────────────────────────┘                          │
                                              │        │                                             │
                                              │        ▼                                             │
                                              │ IndexedDB (mh_dashboard_v1: files/extracts/meta/hist)│
                                              │        │                                             │
                                              │        ▼                                             │
                                              │ Gold Engine (Consolidate → Stay → MDM → Typed Tables)│
                                              │        │                                             │
                                              │        ▼                                             │
                                              │ Intelligence (Stats · Forecast · Marketing · DQ)     │
                                              │        │                                             │
                                              │        ▼                                             │
                                              │ 15 Lazy Pages · 26+ ECharts Builders · Exports       │
                                              └──────────────────────────────────────────────────────┘
```

### Medallion Layers
1. **Bronze (Raw Provenance):** Original files are read-only and never copied into storage. Only provenance metadata (path, size, mtime, hash, real format, sheet, header row, period, print stamp, row counts) is recorded.
2. **Silver (Cleaned & Audited Extracts):** Selective column extraction converts dates to UTC epoch-days, Indian numbers (`₹12,34,567.50`, `(500)`) to floats, normalizes names/departments, pseudonymizes hospital IDs, and records rule-level hits & quarantined source row numbers (`SCHEMA_VERSION = 4`).
3. **Gold (Columnar Analytical Model):** Pure-JS columnar `Table` stores strings as dictionary-encoded `Int32Array` and numerics as `Float64Array` with cached `Uint8Array` filter masks and per-day series. Enforces explicit fact grains, conformed dimensions (Date, Consultant, Department/Speciality/Service Line, Payer, Patient), relationship validation, and additivity guards.
4. **Intelligence Layer:** Deterministic statistics, weekday-adjusted anomalies, backtested forecasts, marketing analytics, ranked explainable insights, and configurable DQ scoring.

### Why Pure-JS Columnar Engine Instead of DuckDB-WASM?
DuckDB-WASM was evaluated and deliberately not adopted because its ~30 MB WASM/worker binaries cannot be `fetch()`ed over `file://` without bloating the HTML to > 40 MB and losing `SharedArrayBuffer` threading, corporate browser policies can restrict WebAssembly, and the hospital workload (up to a few million rows) runs in **single-digit to tens of milliseconds** in typed-array JS. See [`docs/ARCHITECTURE.md`](docs/ARCHITECTURE.md) and [`docs/ANALYTICAL_MODEL.md`](docs/ANALYTICAL_MODEL.md).

### Embedded Module Structure inside `Dashboard.html`
All application modules are embedded unminified in execution order inside `Dashboard.html` (alongside minified SheetJS and Apache ECharts, plus `<script type="text/plain" id="src-*">` blocks used to construct the offline Blob Worker):

- `01-util.js` — Date math (epoch-day), Indian number formats, canonical name cleaners, `cyrb53`, `hashBytes`
- `02-config.js` — Central report identification rules, column aliases/types/flags (`R`/`K`), defaults
- `03-clean.js` & `03-parse.js` — 30+ cleaning rules registry & audit collector; format sniffer, DOM-free HTML table tokenizer, SheetJS adapter
- `04-extract.js` — Header detection, scoring/classification, structure validation, selective extraction
- `05-engine.js` — Consolidation, `Stay` entity builder, columnar `Table`, filter masks, metric registry
- `06-store.js` & `07-ingest.js` — IndexedDB wrapper (with memory fallback), Blob worker pool, folder scanner, incremental refresh
- `08-kpi.js` — 61 KPI & analytical concept definitions (plain English + ELI5 examples + formulas) powering `ⓘ` tooltips & `docs/KPI_DEFINITIONS.md`
- `09-analytics.js`, `10-insights.js`, `11-quality.js` — Comparison windows, census/LOS, OPD→IPD linkage, targets, core insights & reconciliations
- `12-mdm.js`, `13-gold.js`, `14-explorer.js` — Master data similarity & alias engine, Gold fact/dimension registry & additivity validator, Explorer query & chart recommender
- `15-stats.js`, `16-forecast.js`, `17-marketing.js`, `18-intel.js`, `19-dq.js` — Statistics/anomalies, 7-method rolling-origin forecasting, marketing/growth/concentration/opportunity computations, v2 insight engine, 7-dimension DQ scoring
- `20-ui-core.js`, `21–23-pages-*.js` — App shell, filters, paginated tables, modals, Discharges/Surgical/Targets/Settings/Export
- `40-charts.js`, `41-ui-charts.js`, `42–45-pages-*.js`, `99-main.js` — 26+ ECharts builders, cross-filtering & chart cards, v2 pages, bootstrap entry point

---

## 7. Data Quality, Cleaning Rules & Master Data

- **Non-Destructive Cleaning (`docs/CLEANING_RULES.md`):**
  - Never deletes negative revenue (refunds classified under `R-FIN-02`) or `-1` OPD reversals (`R-FIN-03`).
  - Never fabricates missing business values or guesses impossible dates (`R-DATE-03` clears invalid dates to missing and counts them).
  - Never auto-merges consultants or departments by fuzzy similarity.
  - Rejects non-data rows (blank, repeated headers, subtotals/grand totals, print footers) and quarantines rows missing business keys (`R-ROW-05`) or activity dates (`R-ROW-06`) while preserving source row numbers.
- **Data-Quality Index (`docs/DQ_SCORING_METHODOLOGY.md`):** Row-weighted composite across 7 configurable dimensions: *Completeness (20)*, *Uniqueness (15)*, *Validity (20)*, *Consistency (15)*, *Timeliness (10)*, *Referential Integrity (10)*, and *Reconciliation Accuracy (10)*.
- **Master Data Management (`docs/MASTER_DATA_MAPPING.md`):** Deterministically strips titles (`Dr`/`Prof`), punctuation, and trailing `MHB` department codes; auto-merges only case/spacing variants of categorical fields; proposes fuzzy consultant/department matches with evidence and confidence scores (penalizing pairs that appear together in the same source file). See sample format in [`docs/master-data-mapping.sample.json`](docs/master-data-mapping.sample.json).

---

## 8. Statistical Intelligence, Forecasting & Scenario Planning

Full formulas and statistical thresholds are documented in [`docs/STATISTICAL_METHODOLOGY.md`](docs/STATISTICAL_METHODOLOGY.md), [`docs/INSIGHT_RULES.md`](docs/INSIGHT_RULES.md), and [`docs/FORECAST_ACCURACY_REPORT.md`](docs/FORECAST_ACCURACY_REPORT.md):

- **Weekday-Adjusted Anomaly Detection:** Compares each day against up to 8 prior same weekdays (excluding holidays and partial exports) using Iglewicz & Hoaglin modified z-score (`≥ 3.5`) **and** `≥ 10%` relative change (requires `≥ 28` days). Automatically tags days with `< 50%` median row count as *probable data-quality issues* (`DQ`) rather than business drops.
- **Rolling-Origin Backtested Forecasting:** Evaluates 7 explainable models (*Daily Run-Rate*, *7-Day MA*, *Weekday Profile*, *Simple Exponential Smoothing*, *Damped Holt Trend*, *Linear Trend × Weekday Index*, *Seasonal Naïve*) across historical 7-day horizons and picks the lowest-WAPE winner. Displays empirical 10th–90th percentile uncertainty bands only when `≥ 8` backtest origins exist.
- **Explainable Insights:** Hospital-level movements require both `≥ 10%` change and Welch `|t| ≥ 2`. Insights rank by magnitude, relevance, persistence, impact, reliability, and severity, group related findings per entity, and present investigation prompts without ever asserting unproven causes.

---

## 9. Privacy, Security & Local Storage

- **Zero Network Access:** Enforced by `<meta http-equiv="Content-Security-Policy" content="default-src 'none'; script-src 'self' 'unsafe-inline' 'unsafe-eval' blob:; worker-src blob:; style-src 'self' 'unsafe-inline'; img-src 'self' data: blob:; connect-src 'none'; font-src 'self'; form-action 'none'; base-uri 'none'">`. Verify anytime via **F12 → Network**.
- **Never Extracted or Stored:** Patient names, mobile/phone numbers, emails, street addresses, dates of birth, ICD free-text, and user login names from print stamps.
- **Stored Locally (`IndexedDB` → `mh_dashboard_v1`):** Cleaned analytic columns, salted one-way pseudonyms for hospital numbers (128-bit random salt generated once per install), episode/bill join keys, consultant/department names, file register, run history, settings, targets, master-data mappings, and saved Explorer configs.
- **Important Note:** Pseudonymization reduces exposure but is not cryptographic anonymization because the salt resides in the same browser profile—treat the browser profile as confidential. Use **Actions → Clear Local Cache** (keeps settings/targets) or **Settings → Delete all local data** (wipes everything including the salt).

---

## 10. Performance Benchmarks & Validation Summary

Measured in headless Chrome over `file://` on Apple M4 (10 cores, 24 GB RAM) — full details in [`docs/PERFORMANCE_BENCHMARK.md`](docs/PERFORMANCE_BENCHMARK.md) and [`docs/TESTING_VALIDATION_REPORT.md`](docs/TESTING_VALIDATION_REPORT.md):

| Scenario | Input Size | Rows Extracted | First Load | No-Change Refresh | Peak JS Heap | IndexedDB Size |
|---|---:|---:|---:|---:|---:|---:|
| Actual hospital reports (9 files, 1 day) | 8.4 MB | 12,283 | **0.53 s** | **0.20 s** | 52 MB | 1 MB |
| 30 synthetic days (270 files) | 118.7 MB | 296,552 | **5.3 s** | **0.20 s** | 229 MB | 14 MB |
| Single large revenue file | 31.6 MB | 78,800 | **3.3 s** | 1.6 s* | 151 MB | 4 MB |
| Engine scale test (120 days, Node) | — | ~1.2 M rows | **1.29 s** build | `< 15 ms` queries | 441 MB | — |

*\*Includes the intentional 1.5 s "still-being-written" settle check on a freshly created file.*

- **Reconciliation & Test Coverage:**
  - **87 / 87** unit & integration checks passed; **38 / 38** lifecycle E2E checks + **32 / 32** v2 intelligence E2E checks passed; **15 / 15** pages rendered with **0 console errors** and **0 external network requests**.
  - Exact reconciliation on real hospital data: OPD New/Repeat/Follow-up (`211 / 1,161 / 401`) and **167 / 167 consultants** match the hospital's Doctor-wise report; Inpatient List admissions (`167 / 167`) match `I…` episodes in Admission List; Revenue identity (`Gross − Discount = Net`) holds across all `3,266` lines.
  - Remaining acceptance tests (`R1–R8` in [`docs/TESTING_VALIDATION_REPORT.md`](docs/TESTING_VALIDATION_REPORT.md)) cover verification on the target corporate Windows/Edge laptop.

---

## 11. Troubleshooting & Runtime Recovery

See [`TROUBLESHOOTING.md`](TROUBLESHOOTING.md) for the full diagnostic matrix. Common quick fixes:

- **Hospital software renamed a column (`structure changed – required column(s) missing`)**: Open **Settings → Column name overrides**, add the JSON mapping (e.g., `{ "revenue_service": { "itemAmt": ["Item Amount"] } }`), click **Save overrides**, and click **⟳ Refresh Dashboard**—no code rebuild needed.
- **Browser refused folder**: Create a sub-folder (e.g. `Downloads\MH`) instead of selecting `Downloads`/`Desktop`/`Documents` directly.
- **Persistent storage / folder API blocked by IT policy**: The app automatically falls back to `<input webkitdirectory>` and in-memory session mode with a clear banner.
- **Charts say "Not shown" / "Needs ≥ 28 days"**: Load additional daily reports—trends need ≥ 14 days and anomaly detection / backtested forecasts need ≥ 28 days.

---

## 12. Package Directory & Documentation Index

| File | Purpose |
|---|---|
| [`Dashboard.html`](Dashboard.html) | The complete offline Hospital Analytics Dashboard application |
| [`START_HERE.txt`](START_HERE.txt) | 3-step quick launch card |
| [`USER_MANUAL.md`](USER_MANUAL.md) | End-user guide covering v1 & v2 screens, targets, master data, and interactions |
| [`TROUBLESHOOTING.md`](TROUBLESHOOTING.md) | Symptom → cause → fix guide & offline verification steps |
| [`docs/ARCHITECTURE.md`](docs/ARCHITECTURE.md) | Technical architecture, Medallion layers, ingestion pipeline, and engine rationale |
| [`docs/ANALYTICAL_MODEL.md`](docs/ANALYTICAL_MODEL.md) | Gold facts, grains, conformed dimensions, and cardinality validation |
| [`docs/DATA_DICTIONARY.md`](docs/DATA_DICTIONARY.md) | Complete field-by-field dictionary of extracted columns & derived entities |
| [`docs/KPI_DEFINITIONS.md`](docs/KPI_DEFINITIONS.md) | Plain-English definitions, ELI5 examples, formulas, sources, and limits for all 61 KPIs & concepts |
| [`docs/METRIC_CATALOGUE.md`](docs/METRIC_CATALOGUE.md) | Metric additivity matrix & dimension availability rules |
| [`docs/CHART_CATALOGUE.md`](docs/CHART_CATALOGUE.md) | Guide to all 26+ chart types, business questions, and deliberate exclusions |
| [`docs/EXPLORER_GUIDE.md`](docs/EXPLORER_GUIDE.md) | User guide for the no-code Visual Analytics Explorer |
| [`docs/REPORT_MAPPING.md`](docs/REPORT_MAPPING.md) & [`docs/report-mapping.json`](docs/report-mapping.json) | Report identification rules, column aliases, and dedupe keys |
| [`docs/CLEANING_RULES.md`](docs/CLEANING_RULES.md) | Registry of all 30+ Bronze/Silver/Gold cleaning rules & how to extend/disable them |
| [`docs/CLEANING_AUDIT_REPORT.md`](docs/CLEANING_AUDIT_REPORT.md) | Rule-hit audit on real and synthetic datasets |
| [`docs/DQ_SCORING_METHODOLOGY.md`](docs/DQ_SCORING_METHODOLOGY.md) | Formulas, denominators, and weights for the 7-dimension Data-Quality Index |
| [`docs/MASTER_DATA_MAPPING.md`](docs/MASTER_DATA_MAPPING.md) & [`docs/master-data-mapping.sample.json`](docs/master-data-mapping.sample.json) | Fuzzy matching scoring logic, review workflow, and mapping JSON schema |
| [`docs/STATISTICAL_METHODOLOGY.md`](docs/STATISTICAL_METHODOLOGY.md) | Formulas for statistics, trend t-tests, I-MR control charts, anomalies, and forecasting |
| [`docs/INSIGHT_RULES.md`](docs/INSIGHT_RULES.md) | Deterministic insight rules, ranking weights, and sufficiency tiers |
| [`docs/FORECAST_ACCURACY_REPORT.md`](docs/FORECAST_ACCURACY_REPORT.md) | Rolling-origin backtest comparison (WAPE/MAE) across all 7 forecast methods |
| [`docs/DATA_PROFILING_REPORT.md`](docs/DATA_PROFILING_REPORT.md) | Initial structural profiling of the real hospital exports |
| [`docs/RECONCILIATION_REPORT.md`](docs/RECONCILIATION_REPORT.md) | Reconciliation results vs. hospital control totals and synthetic ground truth |
| [`docs/PERFORMANCE_BENCHMARK.md`](docs/PERFORMANCE_BENCHMARK.md) | Ingestion, consolidation, render, memory, and 1.2 M-row scale benchmarks |
| [`docs/TESTING_VALIDATION_REPORT.md`](docs/TESTING_VALIDATION_REPORT.md) | Complete test matrix, defects resolved, limitations, and Windows/Edge checklist (`R1–R8`) |
| [`docs/CHECKLIST.md`](docs/CHECKLIST.md) | Delivery & verification checklist for v1 and v2 |
| [`licences/`](licences/) | Apache-2.0 licenses & notices for bundled SheetJS (`xlsx`) and Apache ECharts |
