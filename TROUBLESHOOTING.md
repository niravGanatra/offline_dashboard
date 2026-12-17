# Troubleshooting guide

Start with **Data Quality → Validation warnings** and **Actions → View Processing History**: most problems are explained there in plain words.

| Symptom | Likely cause | What to do |
|---|---|---|
| Double-clicking `Dashboard.html` opens a text editor / asks which app | `.html` is not associated with a browser | Right-click → **Open with → Microsoft Edge / Google Chrome** |
| Page is blank or says "Application failed to load" | file blocked after download, or an old browser | Properties → **Unblock** on the ZIP and re-extract; update Edge/Chrome |
| "The browser refused that folder" | you chose Downloads / Desktop / Documents / a drive root, or a folder with system files | Create a sub-folder (e.g. `Downloads\MH`) and select that |
| No permission prompt, but "Folder access API unavailable here" | policy disables the File System Access API | The dashboard switches to the standard folder picker automatically; you will re-select the folder on every refresh |
| Every refresh asks me to allow the folder again | by design – browsers never grant silent permanent access | Click **Allow** (or **View files** → *Allow on every visit* if your browser offers it) |
| Banner: *"Persistent browser storage is unavailable"* | IndexedDB blocked (private/InPrivate window, policy) | Use a normal window; ask IT to allow site data for local files. The dashboard still works for the session |
| Dashboard forgets everything when the browser closes | policy *"Clear browsing data on exit"* | Re-select the folder each time (seconds), or ask IT to exempt `file://` |
| A file appears under **failed**: "file is empty / workbook could not be read / unrecognised signature" | the download is incomplete or the file is corrupt | Download the report again; the failed file is retried automatically on every refresh |
| A file appears under **not recognised**: *"structure changed – … required column(s) missing: X (expected header …)"* | the hospital software renamed or removed a column | **Settings → Column name overrides**: add the new header, e.g. `{ "revenue_service": { "itemAmt": ["Item Amount"] } }` (report id and field key are in the message and in `REPORT_MAPPING.md`), **Save overrides**, then **Refresh Dashboard** – no rebuild needed. Until fixed that file is excluded, so numbers can never be silently wrong. If the column was *removed*, the report needs adapting by the administrator |
| *"unrecognised report layout"* | an unknown report type | Not used by this dashboard. Harmless |
| Warning: *TO DATE … not a valid date; period derived from data* | the report's header cell holds an invalid date (seen in the Discharge List) | None needed – the period is taken from the rows |
| Warning: *rows dated outside the report period … counted on the report's own day* | footfall lines billed just after midnight | None needed (this matches the hospital's own totals) |
| Warning: *newer file has < 50 % of the rows of an older file* | a partial or filtered re-export replaced a full day | Re-download the complete report; or delete the partial file from the folder |
| Card shows **No data** | no loaded report covers that period | Load the missing day(s) / report – see Data Quality → *Reporting-period coverage* |
| Card shows **Unavailable** | the needed report/field is not loaded or not in the hospital export | The card names it |
| Comparison columns (previous month, YoY) are empty | those periods have not been loaded yet | Add historical reports to the folder and refresh |
| Month-end projection shows *n/a* | fewer than 3 days of data in the month | Wait for more days |
| Census is lower than the real in-house count | patients admitted before your first loaded Inpatient List and still in hospital are unknown | Load the Inpatient List for earlier dates; the figure is labelled a lower bound |
| Occupancy shows *Unavailable* | bed capacity not entered | Settings → Bed capacity |
| Revenue ≠ hospital finance totals | service-wise revenue ≠ final bills; refunds are netted; tax handling follows the export | See KPI ⓘ and Data Quality → *Records excluded*; IP discharge billing is shown separately |
| Consultant revenue is lower than total revenue | lines billed to "Referral Doctor/OTC" have no consultant | Expected; the unattributed share is shown in Insights |
| Same consultant appears twice | the name is spelled differently in two reports | The dashboard matches on cleaned names; if a genuinely different spelling exists, report it – no automatic fuzzy merging is done to avoid wrong merges |
| Refresh seems slow | many files or very large workbooks | Check **Processing History** timings; `.xlsx` and real `.xls` workbooks must be fully loaded into memory (HTML exports are lighter); Settings → *Parallel workers* |
| Out-of-memory / tab crashes on a huge workbook | > 200 MB or > ~1 M rows in a single `.xlsx` | Export smaller date ranges; files > 200 MB are refused with a message |
| A chart shows “Not shown – needs a previous period …” | the comparison period before the selected range has no loaded data | Choose a shorter range (e.g. 7 days) so an equal-length earlier window exists, or load earlier reports |
| Insights / anomalies / forecasts are missing | fewer than 28 days of history (anomaly, forecast) or 14 days (trends) | Add more daily files; the Management Intelligence page lists each skipped rule with the reason |
| An anomaly is marked “DQ” (amber) | that day's file holds far fewer rows than usual (partial or early export) | Re-export the day's report and refresh |
| The dashboard is filtered and I cannot see why | a click drilled into a department / speciality / payer | Look at the **Drill path** chips at the top and press **Reset filters** |
| A master-data suggestion is wrong | similar names can be different people | Choose **different** – it will not be proposed again |
| Mappings seem lost | browser data cleared | **Master Data → Import** the exported mapping file |
| Explorer says “not allowed” | the metric is a snapshot or non-additive, or the dimension does not exist for it | Read the explanation; e.g. census must use last / average / max, unique patients cannot be stacked |
| Data-quality index looks low | timeliness is measured against today's date; older reports score low | Check the dimension heatmap; load current reports |
| Want to start over | corrupted cache or after a dashboard update | **Actions → Force Full Refresh**, or **Clear Local Cache** then Select Reports Folder |
| Numbers differ from the doctor-wise report | see Data Quality → *Reconciliation* | The card shows both numbers; VC may differ because the VC footfall file is the authoritative source |
| Charts look blurry / small | browser zoom | Ctrl+0 to reset; the layout targets laptop/desktop screens ≥ 1280 px wide |

## Checking the dashboard is really offline

Open the browser developer tools (F12 → Network) and refresh: there are no requests apart from the local file. The page's *Content-Security-Policy* additionally forbids any connection.

## Where things are stored

Edge/Chrome profile → IndexedDB for `file://` (database `mh_dashboard_v1`). *Settings → System & storage* shows the amount used. Removing the browser's *site data* for local files, or **Clear Local Cache**, deletes it.

## Reporting a problem (without patient data)

Copy: the **Processing summary** text, the *Data Quality → Validation warnings* table (**⇩ Export CSV**), the browser name/version and the file names (not contents). Do not send report files themselves.
