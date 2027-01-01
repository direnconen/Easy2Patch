# Viewing reports

[Türkçe](../../docs/raporlar/rapor-goruntuleme.md)

When you open a report, the top shows the report name, its source and the tool buttons; below are the filter bar and the report's sections (indicators, charts, tables).

![A report's description and filters](../../docs/.gitbook/assets/rapor-goruntuleme.png)

## Report header

| Item | Description |
|---|---|
| **Data as of …** | The time the shown result was calculated. If there has been no change in the source data (SCCM / WSUS database) since then, the result is current; the tooltip states when the source was last checked. |
| **Last change at the source …** | The last time the source data the report reads changed (or the change was noticed). It is not shown if the time of the change cannot be known. |
| **Intune data: …** | Only in Intune reports: the time of the snapshot the report reads (refreshed by the Intune data sync job, not by running the report). If you have permission, **Sync now** next to it starts the sync right away; while it runs it says **Synchronizing**. If sync is off, it says "Report data sync is off" and links to the settings section. |
| **Updating** | The source data changed: the previous result is shown right away, the new result is calculated in the background and replaces it by itself when ready. Meanwhile the shown result is not considered current. |
| **Data time: …** | Change cannot be checked in some of the report's sources (for example database size information); the result is shown within the cache period ([How current are the results?](#how-current-are-the-results)). |
| **About this report** | What the report shows, the data source and calculation notes; can be expanded and collapsed. |
| Refresh icon | "Get the result again from the database without using the cache". The report is recalculated without checking whether the source data changed. |
| **Print / PDF** | Opens the report in a printable view ([Exporting and printing](disa-aktarma.md)). |
| **Export** | PDF, Excel, CSV and the other formats the server supports. |
| **Schedule** | Saves the report as a scheduled report with the current filters ([Scheduled reports](zamanlanmis-raporlar.md)). Requires scheduling permission. |

If you have permission to view the report but not to run it, it says "You are not allowed to run this report; the report definition can be viewed but no data can be retrieved."

## Filters

The filter bar shows the report's parameters in sections (for example **Date**, **Filters**, **Risk**, **Device scope**).

* **Date range:** Choose a range or a **Single day** from the calendar. **Quick ranges**: **Today**, **Last 7 days**, **Last 30 days**, **Last 90 days**, **This month**, **Last month**, **Last quarter** (the previous full calendar quarter), **This year**, **Last 12 months**.
* **List filters:** Several values can be selected; empty means **All (multiple selection)**. In long lists, search by starting to type.
* **Text filters:** The **match selector** next to them is always shown; choose **Contains**, **Starts with**, **Ends with** or **Equals**. The same selector is shared by all filters searched by text, such as computer and user. The **Does not contain** option is not in the report filter bar; it is in the table column filters (below).
* **More filters:** In every report only the basic filters (date, collection or group, computer, user, status) are visible; the rest are under **More filters**.

Changes are not applied right away; the bar says "N changes not applied". **Apply** runs the report again with the new filters, **Reset** returns to the report's default values. **Collapse filters** / **Expand filters** shrinks or enlarges the bar.

### Saved filters and sharing a link

* **Saved filters › Save the current filters…** stores the applied filters under a name (for example "Servers – last 30 days"); later you open them with one click from the same menu. Saved filters are stored in this browser.
* **Copy the link with these filters** copies the report's address together with its filters to the clipboard; the person who opens the link (if permitted) sees the report with the same filters.

## Indicators, charts and tables

### Indicators

The indicator boxes at the top of a report (for example compliance percentage, number of machines with missing updates) are mostly clickable: clicking opens the list of related rows or the detail report. The tooltip of the box says where it goes (for example "Go to the machine list").

Headings and box names have no additions such as "(click: …)"; what happens on click and how the number is calculated are written in the **?** tooltip. Indicator boxes, charts and visible table columns all have a **?** tooltip; in table columns the tooltip is next to the column header and is translated when the language changes.

### Charts

* Clicking a chart slice or bar, as the tooltip says, either **filters all visuals on the page by that value** or opens the related detail report. A filter applied from a chart appears in the filter bar with the **Filter applied from a chart** label; the cross on the label removes the filter.
* When you click some numbers, two options are offered: **Filter the page** or **Open the detail**.
* **Top N selector:** In charts with many categories, choose **10**, **20**, **50** or **All**. A bar chart with more than 15 categories is sorted by its own value: in percentage charts the worst end (for example the lowest compliance), in count charts the largest value is at the top; categories with value 0 are not shown and their number is written below the chart. In charts with few categories, natural orders such as age band, severity or month are kept. In **PDF** and **scheduled report** outputs, charts show the **first 10** categories by default.
* **Breakdown by collection or computer group:** When you filter the report by certain collections or groups, this breakdown shows only the items you selected (and the collection chain that limits the selection); if only your selected item remains, the section is not shown at all. Without a filter, the breakdown is listed as usual. The screen, the document and the e-mail apply the same rule; schedules created before the version update keep running with the old list.
* With the buttons in the corner of the chart you can switch between **Chart view** and **Table view** and save the chart with **Download PNG**.

### Tables

| Tool | Description |
|---|---|
| **Search in table…** | Searches all columns of the table. |
| **Column filters** | A filter per column. In text columns, choose **Contains**, **Does not contain**, **Starts with**, **Ends with** or **Equals** from the selector next to the column filter. In numeric columns you can use the forms `5`, `>5`, `>=5`, `<5`, `!=0`, `1..10`. |
| **Columns** | Selects the visible columns. |
| **Download CSV (N rows)** | Downloads the current (filtered) rows of the table as CSV. |
| Row detail | In some tables the details open below the row ("Show the detail under this row"), for example a computer's missing updates. |
| Row link | Linked cells in the row open the related detail report. |

For very large results, the warning "The first N rows are shown — use the filters to narrow the result." appears.

Tables with many rows first come with the first 100 rows; indicators and charts are drawn without waiting. The row count of the table still shows the whole result (tooltip: "The first N rows are loaded; …"). Sorting, searching, column filtering, downloading CSV or moving to a page that is not loaded yet loads the remaining rows from the same result on the server ("Loading the remaining rows…"); the report does not run again, and the rows are the same as those on the screen. Printing, export and scheduled reports always use all rows.

### Lean report layout

Reports are arranged to show the summary first: a few indicator boxes at the top (usually 3–6), one or two charts and a table with a limited number of visible columns (usually 12 at most). The other columns are opened from the **Columns** menu; use row details and linked reports for detail. Large multi-tab inventory and infrastructure pages are also split into a summary report and linked detail reports ([Report catalog](rapor-katalogu.md#summary-reports-and-linked-detail-reports)). Because the report IDs and schedules do not change, existing schedules keep working.

## How current are the results?

Reports read your SCCM and WSUS databases, and in large environments a report can take tens of seconds. For this reason Easy2Patch stores results, but shows them **instantly if the source data has not changed, and fresh if it has**:

1. When a report opens, a short **change check** is made for the source objects that each dataset reads (read only: counts, last change time and column checksums; no object is created in the source database and no extra permission is needed — the existing read permission of the report account is enough). The report waits at most 2 seconds for the check; each check query has its own time limit (default 5 seconds) and its result is reused for 60 seconds, so reports opened in the same minute do not query the source again. The software update catalog (the list of updates and their expired / superseded states) needs an expensive scan in large sites, so it is read again only when update synchronization (SUP synchronization) changes, and at least every 15 minutes; a change made by hand in the console is seen within 15 minutes at the latest.
2. If the source has not changed, the stored result is shown right away as **current**. Such a result is used for 24 hours at most; after that it is recalculated even if the source has not changed.
3. If the source has changed, the previous result is shown with the **Updating** label and replaced when the new result is ready. Export, scheduled reports and dashboard numbers never use the previous result; the changed datasets are recalculated.
4. If the check does not answer within 2 seconds or exceeds its time limit, those datasets are shown with the cached result (within the cache period, default 60 minutes) and labeled with **Data time**; the check that did not make it is completed in the background and used at the next opening. If the check gives another error (for example connection), the report runs live. If the same check fails to make it three times in a row, or the source database rejects it, it is skipped for 30 minutes. A **4475** warning is written to the event log: with the report name, source object, database, time limit and the time of the last successful check; at most once an hour for the same check, and the next record carries the number of repeats in between. Every check round is written to the **performance log** (Easy2Patch.Performance.log) as the line `probe <rapor> status=ok|timeout|partial|skipped ms=… rawsql=<sorgu>/<ms>ms … timeout=5s trigger=user|background`.
5. Sources whose change cannot be checked (for example system views such as database file sizes) always work with the cache period and are labeled with **Data time**.

Only the part of the source data that the report really uses is checked. For example, a client's last activity or last scan time changes every few minutes; datasets that show this time, filter by it or calculate a value from it are refreshed often, while datasets that only count are not affected by these changes. Time-dependent calculations (for example "active in the last 7 days") are recalculated at least once an hour.

**Preparing in the background:** The **Report cache warm-up** job (default every hour; its frequency can be changed on the **Logs › Jobs** tab) prepares the default heavy reports and the 20 filter sets that users opened most in the last 7 days, at most 2 reports at the same time. Datasets whose source has not changed are not recalculated, so the job is short. While a channel is publishing, the job waits; if a publish starts while the job is running, the remaining reports are left for the next run (the job result shows it as skipped with the note "A publish is running").

The settings are in the **ReportCacheSettings** row of the `t_Settings` table (if there is no row, the defaults apply):

| Setting | Default | Description |
|---|---|---|
| `DefaultTtlMinutes` | 60 | Cache period (min) of results whose change cannot be checked. 0 turns the result cache off completely. |
| `VersionedTtlMinutes` | 1440 | The longest time (min) a result with an unchanged source is used. 0 turns the change check off (cache period only). |
| `ProbeTimeoutMs` | 2000 | How long opening a report waits for the change check (ms, 100–30000); a check that does not make it is completed in the background. |
| `ProbeStatementTimeoutSeconds` | 5 | Time limit of a single check query in the source database (s, 1–30). |
| `ProbeMaxAgeSeconds` | 60 | How long a check result is reused (s, 1–600). |
| `PrewarmTopParameterSets` | 20 | Number of most used filter sets prepared in the background (0–100). |
| `PrewarmUsageDays` | 7 | Number of days of usage that are counted (1–90). |
| `PrewarmConcurrency` | 2 | Number of reports prepared at the same time in the background (1–2). |
| `MaxEntrySizeMb` | 20 | Compressed upper limit (MB) of the stored result per part (every 1000 rows of each dataset). Large results are stored in parts too. |
| `MaxTotalMb` | 1024 | Total size (MB) of the result cache; if exceeded, the least recently used are deleted. |

## Moving from report to report

When you move from a report to a detail report, the **Navigation path** appears at the top of the page. Clicking an earlier report in the path takes you back to it **with the filters it had**. Reports opened from a scenario also show the scenario strip ([Report catalog and scenarios](rapor-katalogu.md)).

## If a report does not run

| Message | Meaning |
|---|---|
| **The report could not be run** | The query returned an error; the details are below the message. Check the database connection and permissions. |
| **Report data could not be produced** | The data source the report needs (for example the SCCM or WSUS database) is not defined or cannot be reached ([Database](../ayarlar/baglanti-ayarlari/veritabani.md)). |
| **No data for the selected filters** | Your filters match no row; loosen them. |
| **Report not found** | The report in the link does not exist in this installation, or your license does not include it. |
