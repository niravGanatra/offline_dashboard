# Architecture

## 1. Goals and constraints

Offline, double-click analytics for a locked-down Windows laptop: **no Python, Node, installer, admin rights, server, Docker, CDN, extension or network**. Everything (SheetJS, Apache ECharts, application code, CSS) is embedded in one self-contained file, `Dashboard.html` (≈ 2.2 MB). Browsers: Microsoft Edge and Google Chrome (both Chromium).

## 1a. Medallion layers (v2)

| Layer | Where | What it holds |
|---|---|---|
| **Bronze** – raw | `03-parse.js`, ingestion metadata in IndexedDB `files` | the file is only *read*; provenance retained (file, path, size, time, content hash, true format, sheet, header row, period, print stamp, row counts); **no raw copy** is stored |
| **Silver** – cleaned & standardised | `03-clean.js` (rules registry) + `04-extract.js` | typed, standardised analytic columns, pseudonymised patient ids, per-extract **audit** (rule hits, corrected / rejected / quarantined counts, quarantined source-row numbers) |
| **Gold** – analytical model | `05-engine.js`, `12-mdm.js`, `13-gold.js`, `14-explorer.js` | consolidated facts and the *Stay* entity, master-data standardisation, speciality / service-line dimensions, date dimension, census snapshot, additivity-aware metric catalogue and query engine |
| **Intelligence** | `15-stats.js`, `16-forecast.js`, `17-marketing.js`, `18-intel.js`, `19-dq.js` | statistics, anomalies, backtested forecasts, marketing computations, insight engine, data-quality scoring |

## 2. High-level design

```
 Reports folder (user-selected)                         Browser (file://Dashboard.html)
 ┌───────────────────────────┐   File System Access   ┌────────────────────────────────────────────┐
 │ *.xls (HTML / BIFF / XML) │ ─────────────────────▶ │ Main thread                                │
 │ *.xlsx, sub-folders       │   (or <input webkit-   │  scan → change detect → (hash) → dispatch  │
 └───────────────────────────┘    directory> fallback)│        │                    ▲               │
                                                       │        ▼ ArrayBuffer         │ extracts     │
                                                       │ ┌──────────────┐   transfer  │              │
                                                       │ │ Web Worker(s)│─────────────┘              │
                                                       │ │ sniff → parse│  (Blob worker, inlined)    │
                                                       │ │ classify →   │                            │
                                                       │ │ extract cols │                            │
                                                       │ └──────────────┘                            │
                                                       │        │ compact column extracts            │
                                                       │        ▼                                    │
                                                       │ IndexedDB  (files · extracts · meta · history)
                                                       │        │ load                               │
                                                       │        ▼                                    │
                                                       │ Consolidation → columnar Tables → Engine    │
                                                       │        │ (filters, metrics, analytics)      │
                                                       │        ▼                                    │
                                                       │ Pages (lazy) · ECharts · tables · exports   │
                                                       └────────────────────────────────────────────┘
```

### Source layout (`src/js`, concatenated in order by `tools/build.js`)

| File | Responsibility |
|---|---|
| `01-util.js` | dates (epoch-day), Indian number formats, name normalisation, salted pseudonym, content hash, stats |
| `02-config.js` | **central configuration**: report identification, column aliases/types/flags, dedupe keys, activity dates, defaults |
| `03-parse.js` | content sniffing (`html`, `xlsx`, `xls-biff`, `xml-ss`, `csv`), tolerant HTML-table tokenizer, SheetJS adapter |
| `04-extract.js` | header detection, report classification and scoring, structure validation, selective column extraction, issue counters |
| `05-engine.js` | consolidation (replacement / merge rules), Stay entity, columnar `Table`, filters, metric registry, aggregations |
| `06-store.js` | IndexedDB wrapper with in-memory fallback |
| `07-ingest.js` | folder discovery, change detection, worker pool, removal handling, history, `loadDatabase()` |
| `08-kpi.js` | KPI definitions → ⓘ tooltips and `KPI_DEFINITIONS.md` |
| `09-analytics.js` | periods and comparisons, census, LOS, OPD→IPD linkage, consultant/department tables, target progress |
| `10-insights.js` | deterministic rule-based insights with period / baseline / source |
| `11-quality.js` | coverage, gaps, exclusions, reconciliations |
| `03-clean.js` | cleaning-rules registry (ID, description, columns, severity, action), row rules, audit collector |
| `12-mdm.js` | master data: similarity (Jaro-Winkler, Levenshtein, token / initials), review candidates, aliases, classes |
| `13-gold.js` | fact registry (grain, measures, additivity), dimensions, date dimension, relationship validation, aggregation guard |
| `14-explorer.js` | additivity-aware query engine (sum / distinct / ratio / snapshot / mean) and the rule-based chart recommender |
| `15-stats.js`, `16-forecast.js` | descriptive / robust statistics, trend, control chart, weekday-adjusted anomalies; forecasting methods with rolling-origin backtest |
| `17-marketing.js`, `18-intel.js`, `19-dq.js` | growth matrix, concentration, driver decomposition, scorecards, cohorts, journey, opportunity index; insight engine and summaries; DQ scoring, before/after, exception report |
| `20-…23-*.js` | UI core and the original pages (Discharges, Surgical, Targets, Settings remain) |
| `40-charts.js`, `41-ui-charts.js` | 28 ECharts option builders; chart card (fullscreen / PNG / CSV / reset), cross-filter, breadcrumbs, consultant profile |
| `42-…45-*.js` | v2 pages: Overview, Management Intelligence, OPD, IPD, Revenue, Consultants, Marketing, Forecast & Scenarios, Visual Explorer, Data Quality, Master Data, analytics settings |
| `99-main.js` | entry point (runs last) |

`04-extract.js`, `03-parse.js`, `02-config.js`, `01-util.js` and SheetJS are also embedded as text and assembled into a **Blob worker**, so the identical code runs in the worker and (fallback) on the main thread.

## 3. Ingestion pipeline

1. **Discover** – recursive listing (`showDirectoryPicker`, read-only; user must grant access each session or re-confirm a remembered handle). Fallback: `<input webkitdirectory>`. Temporary/lock files (`~$…`, `.tmp`, `.crdownload`), unsupported extensions and empty files are skipped with a reason; > 200 MB refused.
2. **Still being written?** Files modified in the last 4 s are re-checked after 1.5 s; if size or time changed they are *deferred* to the next refresh.
3. **Change detection** – path + size + modified time identify unchanged files (no read at all). Otherwise the content is read and hashed (`hashBytes`, two 32-bit FNV-style lanes + length).
   * same hash as a cached file → *touched / renamed / duplicate*: extracts are reused, no new activity is created;
   * new hash → *new* or *modified*: processed in a worker.
4. **Identify** – each table is scored against every report definition: required-header coverage (must be 100 %), printed title, file-name hint, `mustHave` / `mustNotHave` columns, content check (e.g. video-consult item names). A near miss produces an explicit *structure changed – missing column X (expected header "…")* message instead of a silent drop. Secondary tables inside a file are ignored as benign.
5. **Extract** – only the configured columns; typed conversion with counters for missing/invalid values; footer, blank and total rows excluded and counted; dates normalised to epoch-days; hospital numbers replaced by a salted pseudonym (`pseudonym(salt, id)`); a per-install random salt is created once and kept only in IndexedDB.
6. **Persist** – one record per (content hash × report × sheet) in IndexedDB (`v<schema>:<hash>|<report>|<sheet>`), plus a *file register* (path, size, time, hash, status, reports found) and a *run history* (last 200).
7. **Removed files** – files no longer in the folder are marked removed and their data leaves the dashboard (unless a *rename* is detected). If ≥ 50 % of known files vanish the user is asked first – a mistakenly chosen sub-folder cannot wipe the history silently.
8. **Consolidate and refresh** – the engine rebuilds only when something changed.

## 4. Consolidation rules (preventing double counting)

| Grain | Reports | Rule |
|---|---|---|
| Transactions | OPD footfall, VC footfall, appointments, Admission List – ALL, revenue lines | For every *activity date*, the single most recently printed file that holds rows for that date is authoritative; older files are **superseded for that date only**. Re-exports, month-to-date files and renamed copies therefore cannot inflate totals. A newer file with < 50 % of the older rows is flagged as a possible partial export. Identical lines *inside* a file are kept (may be genuine) and reported. |
| Snapshots | Inpatient List, Discharge List, Discharge Report | Merged per episode (or episode + bill no); newest non-empty value wins. |
| Control | docwise | Not part of the data; used for reconciliation only. |

Ordering: header `PRINTED ON` stamp, then file modified time, then file name. Because the replacement is evidence-based (dates with rows), a multi-day report whose header range includes days with no rows does **not** blank those days.

### KPI authority and double-count guards

* Visits ≠ patients: *visits* = Σ Qty (reversals net); *unique patients* = distinct pseudonyms with net-positive quantity **in the selected period** (never summed across days).
* Admissions come from the Inpatient List; the Admission List – ALL (which contains OP encounters) is used only for registrations and as a cross-check on `I…` episodes. Census ≠ admissions: census is reconstructed from admission and discharge dates.
* Revenue: Σ `Net Amount` (service lines). `Bill Amt` is bill-level and repeated, so it is never summed. Final IP bills (Discharge Report) are shown **separately** and not added, because the same inpatient services can appear in both.
* OPD→IPD *conversion* is a patient-level link (same pseudonymised hospital number, admission 0–30 days after the first visit in the period). “Admissions per 100 OPD visits” is labelled a *volume ratio*.
* Missing vs zero vs unavailable are three distinct states in every card and table.

## 5. Analytics engine (why not DuckDB-WASM)

The engine is a small **columnar JavaScript engine**: strings are dictionary-encoded into `Int32Array`, numbers/dates into `Float64Array`; filters become cached `Uint8Array` masks; per-day series are cached per (metric, filter). Dimension filters apply uniformly; where a dimension does not exist in a source (e.g. payer in the Discharge List) the page says so.

**DuckDB-WASM was evaluated and not adopted.** Reasons (architectural; DuckDB itself was *not* benchmarked here):

* its WASM binaries (~30 MB) and worker bundles are normally fetched by URL; `fetch()` of `file://` resources is blocked by browsers, so they would have to be base64-inlined (> 40 MB HTML) and instantiated from blobs, with no cross-origin isolation (no threads / `SharedArrayBuffer`) under `file://`;
* a corporate Edge/Chrome may restrict WebAssembly or blob workers, and the brief forbids making the app depend on a local server to work around that;
* the actual workload (≤ a few million rows, group-by/sum with 1–3 dimensions) runs in the JS engine in single-digit to tens of milliseconds (see `PERFORMANCE_BENCHMARK.md`): 120 days (1.2 M rows) build in ~1.0 s and every query is < 100 ms.

If volumes ever reach tens of millions of rows the `Table`/`groupBy`/`daily` API is the only seam to replace.

## 6. Persistence, privacy and security

* **Stored locally (IndexedDB, origin `file://`)**: analytic columns of recognised reports, pseudonymised hospital numbers, episode/bill numbers (needed for joins), consultant and department names, file register, run history, settings, targets, directory handle. **Never stored or read**: patient name, phone, e-mail, address, DOB, ICD detail, free-text notes.
* **Logs / exports**: no patient-level rows are logged. The long-stay table shows episode numbers only. The summary export contains aggregates, insights and DQ status.
* **Network**: a `Content-Security-Policy` meta tag sets `connect-src 'none'` (and no external script/style/img/font), so the page *cannot* make a request even if code were altered; the tests assert zero external requests.
* **Clear Local Cache** keeps settings and targets; *Delete all local data* (Settings) also removes the pseudonym salt.
* Pseudonymisation is a privacy-by-design measure, not anonymisation: hospital numbers have a small key space and the salt lives in the same browser profile. Treat the browser profile as sensitive.

## 7. Performance design

Sequential/controlled concurrency (default 2 workers, ≤ cores − 1) · selective column extraction · early exclusion of footer/blank rows · reuse of extracts by content hash · size+mtime short-circuit (no read) · aggregates computed on typed arrays and cached · tables paginated (25 rows/page) – no DOM table ever holds more than one page · charts/pages are built lazily on navigation and disposed when leaving · buffers released after each file. **Known limitation:** SheetJS loads a whole workbook into memory for real `.xlsx` / BIFF `.xls` files (the HTML exports are tokenized directly and are lighter); files > 40 MB of that kind raise a warning, > 200 MB are refused.

## 8. Failure handling

Corrupt / truncated / empty / random files → *failed* with a reason (retried on every refresh). Readable but unknown layout → *not recognised*. Renamed required column → *structure changed* with the expected header. Extra columns → ignored. Bad dates → counted per field and surfaced, row kept with a fallback date where the report has a single-day period, otherwise excluded and counted. Worker unavailable → automatic main-thread fallback. IndexedDB unavailable → in-memory session mode with a visible warning. Folder API unsupported/blocked → standard folder picker.

## 9. Build & distribution

`node tools/build.js` (development machine only) inlines vendor libraries, CSS and the concatenated sources into `dist/Dashboard.html`, copies the docs and writes `MH_Dashboard_Portable.zip`. Nothing in the package contains hospital data or caches.
