# Task checklist

Legend: ✅ done and verified · 🟡 done, limited by the sample data · ⏳ remaining acceptance test on the target Windows laptop

## Phase 1 – understand the data
- ✅ Discover files programmatically; real format detected regardless of extension (8 × HTML-as-XLS, 1 × XLSX, 1 × DOCX)
- ✅ Profile every report: size, sheets, rows/columns, header row, merged cells, missing values, duplicates, blank/total rows, dates, keys, grain (incremental / snapshot / control), overlaps → `DATA_PROFILING_REPORT.md`
- ✅ DOCX inspected: unrelated mining-company engagement letter – not a data source, not reproduced
- ✅ Data dictionary → `DATA_DICTIONARY.md`
- ✅ No raw patient data in logs, docs or screenshots

## Phase 2 – architecture
- ✅ Logical entities and validated relationships (episode no. join, patient pseudonym, consultant by name) → `ARCHITECTURE.md`
- ✅ Authoritative source per KPI; visits vs patients, admissions vs census, gross vs net, transactions vs snapshots, conversion vs volume ratio
- ✅ Central configuration (`src/js/02-config.js`) → `REPORT_MAPPING.md`, `report-mapping.json`, `KPI_DEFINITIONS.md`
- ✅ Replacement/merge rules prevent double counting of cumulative / re-exported files

## Phase 3/4 – application and ingestion
- ✅ Single-file offline app, SheetJS + ECharts bundled, CSP blocks all network
- ✅ Select Reports Folder · Refresh · Force Full Refresh · Processing History · Data Quality Issues · Export Summary · Clear Cache
- ✅ New / modified / unchanged / duplicate / renamed / removed / failed / deferred (still writing) / temp / unsupported files; changed & extra columns; bad dates; historical & cumulative reports
- ✅ File System Access API with permission re-confirmation, standard folder-input fallback, IndexedDB with in-memory fallback, Web Workers with main-thread fallback
- ✅ DuckDB-WASM evaluated → rejected with reasons (JS columnar engine adopted)

## Phase 5 – performance
- ✅ Controlled concurrency, selective extraction, incremental processing, persistent cache, paginated tables, lazy pages, memory release
- ✅ Benchmarked on real data, 30 synthetic days, a 31.6 MB file, and a 1.2 M-row engine test → `PERFORMANCE_BENCHMARK.md` (two bottlenecks found and fixed)
- ⏳ Benchmark on the Windows laptop

## Phase 6 – modules
- ✅ A Executive overview · B OPD · C IPD & admissions · D Discharges · E Revenue · F Consultants · G Marketing intelligence · H Surgical & robotics (partial – unavailable parts stated) · I Insights engine
- 🟡 Month-to-date / YoY / projections / growth / trend insights need more than the one sample day (verified on 30 synthetic days)
- ✅ Unavailable items are explicit: discharge TAT, robot-wise / surgeon-wise volumes, bed occupancy without capacity

## Phase 7 – design
- ✅ Navy / teal healthcare palette, compact KPI cards, left navigation (11 items), global filters (date, period presets, department, speciality, consultant, patient category, admission type, payer), drill-downs, CSV export, Indian number and ₹ formats

## Phase 8 – targets
- ✅ Manual entry, CSV/JSON import & export, actual vs target, achievement, remaining, required vs current run rate, projection, gap

## Phase 9 – data quality
- ✅ Dedicated page: files, coverage, missing dates, exclusions, warnings, missing fields, reconciliations, KPI sources, file register; ⓘ on KPIs; zero ≠ missing ≠ unavailable

## Phase 10 – testing
- ✅ 40 unit/integration · 38 browser scenario checks · 6 missing-report loads · real-data reconciliations (OPD per consultant 167/167) → `TESTING_VALIDATION_REPORT.md`
- ✅ Tested in real Chrome via `file://`
- ⏳ Windows + Edge + corporate-policy acceptance tests R1–R8 (listed in the testing report)

## Phase 13 – deliverables
- ✅ `dist/Dashboard.html` · portable folder · `MH_Dashboard_Portable.zip` (no hospital data, no caches) · source zip · all documents


---

# Enhancement release (v2) – intelligent data engineering, visual analytics and BI

| # | Item | Status |
|---|---|---|
| 1 | Medallion architecture (Bronze provenance, Silver cleaning with audit, Gold model, Intelligence) | ✅ |
| 2 | Cleaning rules registry (ID, description, columns, severity, action, audit) – 30+ rules, extensible without touching extraction | ✅ |
| 3 | Corrected / rejected / quarantined / unchanged counts; source-row numbers for quarantined records; no fabrication | ✅ |
| 4 | Master data management (consultants, departments, specialities, service lines, patient categories, admission types, payer, referral) with fuzzy candidates, confidence and explanations; review page; persistence; export / import | ✅ |
| 5 | Data-quality dashboard: 7 dimensions, configurable weights, heatmaps, distributions, freshness, coverage, schema changes, unmapped entities, reconciliation, trend, audit trail, downloads | ✅ |
| 6 | Analytical model: facts with grain, dimensions, date dimension, census snapshot, cardinality validation, additive / semi-additive / non-additive guard | ✅ |
| 7 | Advanced charts (26 builders, incl. calendar, heatmaps, small multiples, bullet, dumbbell, slope, bump, Pareto, waterfall, treemap, sunburst, bubble matrix, box plot, histogram, correlation, funnel, Sankey, cohort, forecast band, control chart) | ✅ |
| 8 | Interactions: tooltips, legend toggle, zoom, cross-filter, click-to-drill, breadcrumbs + reset, full screen, PNG, CSV, ⓘ, not-applicable filter notices | ✅ |
| 9 | Chart recommendation engine + Visual Analytics Explorer (validation, save / export) | ✅ |
| 10 | Marketing intelligence (growth matrix, consultant scorecard, concentration, growth drivers, conversion intelligence, acquisition / retention, opportunity matrix) | ✅ |
| 11 | Statistical intelligence and anomaly detection (robust, weekday-adjusted, holidays, data-quality separation, configurable) | ✅ |
| 12 | Forecasting with backtesting (MAE / WAPE), reliability, uncertainty only when justified; scenario planning clearly labelled simulation | ✅ |
| 13 | Explainable insight engine with ranking, grouping, reliability, investigation steps, daily / weekly / monthly summaries; Management Intelligence Centre | ✅ |
| 14 | Redesigned executive dashboards | ✅ |
| 15 | Performance benchmarked (cleaning overhead, post-load analytics, 15 pages, 1.2 M-row engine) and optimised | ✅ |
| 16 | Tests: 87 unit/integration, 38 + 32 browser scenario checks, missing-report loads, all pages on real and synthetic data | ✅ |
| 17 | Documentation set (cleaning rules, DQ methodology, master-data mapping, audit report, analytical model, metric catalogue, chart catalogue, insight rules, statistical methodology, forecast accuracy, reconciliation, explorer guide) | ✅ |
| 18 | Geographic **maps** | ⚠ replaced by ranked PIN-code charts (no offline boundary data bundled; addresses never leave the machine) |
| 19 | Monthly / annual seasonality | ⚠ needs ≥ 2 years of daily data; only weekly seasonality is modelled |
| 20 | Windows / Edge acceptance tests R1–R8 | ⏳ |
