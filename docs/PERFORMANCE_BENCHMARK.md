# Performance benchmark

All figures were **measured** by `tests/bench.js` (raw output: `docs/benchmark.json`) on the development machine – **Apple M4, 10 cores, 24 GB RAM, Google Chrome (headless), launched from `file://`** with the final `Dashboard.html` (v2.0, including the cleaning engine, master data, data-quality scoring and all new pages). Each scenario ran in an isolated browser profile (empty IndexedDB). **No measurement was taken on Windows or on the target laptop** – see §7 for how to measure there. No comparison with Microsoft Excel was performed, so no speed-up over Excel is claimed.

## 1. Ingestion including cleaning and audit

| Scenario | Input | Rows extracted | First processing (wall) | worker time | Per file (median / max) | Refresh with nothing new |
|---|---:|---:|---:|---:|---:|---:|
| **Actual hospital reports** (9 files, 1 day) | 8.4 MB | 12,283 | **0.53 s** | 0.36 s | 51 / 161 ms | **0.20 s** |
| **30 synthetic days** (270 files) | 118.7 MB | 296,552 | **5.3 s** | 4.1 s | 16 / 178 ms | **0.20 s** |
| **Single large revenue file** (78,800 lines) | 31.6 MB | 78,800 | **3.3 s** | 3.0 s | 1461 ms | 1.6 s (includes the app’s deliberate 1.5 s “file still being written?” wait – the benchmark had just created the file) |

*Cost of the cleaning layer.* Parsing a 60-file sample takes 0.91 s; extraction **with** all cell rules, row rules and audit counters takes 2.07 s, **without** the cell rules 1.96 s – the rules themselves cost ≈ 6 %, the rest is conversion and audit bookkeeping that existed before. End-to-end the 30-day set went from 4.8 s (v1) to 5.3 s (+9 %) after one optimisation (the Unicode check now runs only for non-ASCII cells; first measurement was 6.9 s).

## 2. Consolidation and post-load analytics

| Dataset | Read from IndexedDB | Consolidate + build tables | Master-data analysis + model validation + DQ scoring |
|---|---:|---:|---:|
| Actual reports | 17 ms | 22 ms | 35 ms |
| 30 synthetic days (296 k rows) | 480 ms | 403 ms | 86 ms |
| 78,800-line revenue file | 101 ms | 108 ms | 20 ms |

The database and analytics are **not** rebuilt when a refresh finds no new, modified or removed files.

## 3. Dashboard responsiveness (Chrome, 1500 × 1000)

*Time from `go(page)` until two animation frames after the page was built (harness fixed 50 ms settle subtracted).* Pages are lazy: nothing is built until opened.

| Page | Actual (1 day) | 30 days (296 k rows) | Large file |
|---|---:|---:|---:|
| Overview | 31 ms | 36 ms | 33 ms |
| Management Intelligence | 38 ms | 59 ms | 34 ms |
| OPD | 63 ms | 162 ms | 15 ms |
| IPD & Admissions | 36 ms | 53 ms | 24 ms |
| Discharges | 28 ms | 34 ms | 9 ms |
| Revenue | 96 ms | 125 ms | 101 ms |
| Consultants | 38 ms | 62 ms | 39 ms |
| Marketing Intelligence | 50 ms | 72 ms | 34 ms |
| Surgical & Robotics | 35 ms | 21 ms | 24 ms |
| Forecast & Scenarios | 28 ms | 31 ms | 15 ms |
| Visual Explorer | 22 ms | 37 ms | 24 ms |
| Data Quality | 50 ms | 50 ms | 32 ms |
| Master Data | 28 ms | 27 ms | 28 ms |
| **Apply a department filter on the OPD page** | 40 ms | 114 ms | 36 ms |

The heaviest page (OPD with ~20 charts) paints in ≈ 162 ms on 30 days of data; synchronous JS build time ≤ 48 ms for every page. Tables render 25 rows per page.

## 4. Memory

| Scenario | Peak main-thread JS heap (sampled every 25 ms during first load + render) | IndexedDB footprint |
|---|---:|---:|
| Actual reports | 52 MB | 1 MB |
| 30 synthetic days | 229 MB | 14 MB |
| Large file | 151 MB | 4 MB |

Worker heap is not visible to the page and was not measured (Node: ≈ 300 MB V8 heap for the 31.6 MB file). Storage ≈ 12 % of the raw report size; the persistent cache holds only extracted analytic columns and pseudonymised ids.

## 5. Engine scale test (Node, ≈ 120 days cloned in memory, ≈ 1.2 M rows)

| Operation | Time |
|---|---:|
| Build all tables (consolidate + dictionary-encode + derived dimensions) | 1,290 ms (process heap 441 MB) |
| Daily series for a metric (uncached) | 4.1 ms |
| Group revenue by department over the whole range | 14.6 ms |
| Distinct OPD patients over the whole range | 7 ms |
| Consultant performance table (3 metrics, 30 days + previous period) | 15.4 ms |
| OPD→IPD linkage | 6 ms |
| All insight rules | 84.5 ms |
| All data-quality checks and reconciliations | 106 ms |
| Same series under a department filter | 2.5 ms |

Linear extrapolation (**not measured**): a year of this size ≈ 3.6 M rows, ≈ 4 s build, ≈ 1.3 GB heap; archive older months if volumes grow beyond ~ 2–3 M rows.

## 6. Optimisations driven by measurement

| Finding | Fix | Result |
|---|---|---|
| Reconciliation scanned the OPD table per doctor-wise control file × window (quadratic): 78.6 s at 120 days | cached per-day series | ≈ 0.1 s (v2 quality module incl. all checks) |
| Nothing-new refresh re-read all rows and rebuilt the database | key-only IndexedDB scan; keep in-memory database | 270 files: 1.8 s → 0.20 s |
| Cleaning layer first added 44 % to ingestion | non-ASCII pre-check before Unicode normalisation | overhead ≈ 9 % |
| Forecast card looped to a value instead of a day (day/value naming clash) – page hung with an open month | separate `monthEndDay` field + regression tests | fixed |

## 7. How to measure on the target Windows laptop
1. Open `Dashboard.html`, **Select Reports Folder**; **Actions → View Processing History** shows total time, worker mode, rows and per-file timings.
2. **Settings → System & storage** shows data build time and storage; the Data Quality page shows the audit counts.
3. Press **Refresh Dashboard** again – the nothing-new refresh should take well under a second.
4. Copy ~30 days of reports into the folder to compare with §1.
