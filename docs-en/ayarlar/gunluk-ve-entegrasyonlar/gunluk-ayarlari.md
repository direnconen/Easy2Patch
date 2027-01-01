# Log settings

[Türkçe](../../../docs/ayarlar/gunluk-ve-entegrasyonlar/gunluk-ayarlari.md)

The **Settings › Logging & Integrations › Logging** page configures Easy2Patch's log files on the server. The selected level and higher ones are written.

![Log settings](../../../docs/.gitbook/assets/ayarlar-gunluk.png)

## Settings

| Field | Default | Limits | Description |
|---|---|---|---|
| **Log level** | Information | Error · Warning · Information · Verbose · Debug · Trace | The default lowest level written to log files (each file can choose its own level in the **Log files** table). Verbose, Debug and Trace are for troubleshooting and make the log grow quickly. |
| **File format** | CMTrace | CMTrace · Plain text · JSON (structured) | **CMTrace**: files can be opened with CMTrace / OneTrace (component, thread, date-time columns). **Plain text** can be read in any editor. **JSON** is for log collection tools. |
| **Log folder** | Installation folder\Logs | Full folder path | The local drive or share path where log files are written (for example `D:\Logs\Easy2Patch` or `\\server\share\Logs`). If left empty, the `Logs` folder in the installation folder is used. Performance and error logs are also written here; the Easy2Patch service accounts must have write permission to this folder. |
| **Rotation** | By size | By size · Daily · Daily and by size | When a new log file is started. |
| **File size (KB)** | 2048 KB | 100–10240 | The largest size a file can reach with rotation by size. |
| **Retention (days)** | 14 days | 1–3650 | The number of days rotated old log files are kept; older ones are deleted. |
| **Slow operation threshold (ms)** | 3000 ms | 100–600000 | Requests and operations that exceed this time are marked as "slow" in the performance log. |
| **Log language** | English | Türkçe · English · Deutsch | The default language of the texts written to log files (each file can choose its own language in the **Log files** table). Field names stay the same in every language. |
| **Error log language** | English | Türkçe · English · Deutsch | The language of the texts written to the error log file. |
| **Write SQL queries** | Off | — | When on, database commands are written to the general log. "The log can grow quickly." When on, the general log file is rotated at 10 MB (10240 KB) at least, so that a run is not split into many files; if a larger file size is set, that one is used, and when the option is turned off it returns to the set size. Turn it on while troubleshooting and off when done. |
| **Write HTTP requests/responses** | Off | — | When on, request details are written to the general log; sensitive fields are masked. Turn it on while troubleshooting. |
| **Mask sensitive fields** | On | — | When on, sensitive values such as passwords and keys are hidden before they are written to the log. Turning it off is not recommended. |

"Performance measurements and exception records are always written; only the folder and the error log language apply to them."

## Publish history retention

The **Publish history** card at the bottom of the page determines how long the detailed publish history is kept. The card has its own **Save** button; it is saved independently of the log settings and requires the **Settings › Logging & Integrations** write permission.

| Field | Default | Limits | Description |
|---|---|---|---|
| **Publish history retention (days)** | 180 days | 30–3650 | The number of days the detailed publish history (publish runs with product and deployment rows) is kept. Older records are deleted in the **Retention cleanup** task (every day at 02:00 by default); a publish run in progress is not touched. |

Cleanup works in limited groups (at most 5000 rows at a time); if a very large history has built up, the first run can take a few minutes and does not lock the database for a long time. The number of deleted rows is included in the task message and the audit record. The newest publish and deployment record of each product (per channel) is not deleted however old it is; so the latest state on the product row and the publish information on the dashboard are not affected by this setting. In the **Publish history** in product details and in the **Logs › Publish** tab, runs older than the retention period are no longer visible. The publish records of Microsoft Store apps are pruned with this period too: only old records with no object in the target are deleted; the newest record of the method, the newest removal-from-target mark, the last successful publish and those after it, records that have an object in the target and a publish in progress remain. So the state, plan and removal information on the Store screen do not change. A **Publishing** record that is older than the scheduled operation time limit and whose line is not held at that moment is closed as interrupted. The numbers are written separately in the task message and the audit record. **Activity** (audit) records are never deleted. The other retention periods in the same row (task runs, commands, publish tickets) are not changed on this page; they are kept as they are.

> [!WARNING]
> **Write SQL queries** and **Write HTTP requests/responses** write every database command and every request to disk. When left on, log files grow very quickly, disk I/O load increases and screens become noticeably slower. Turn them on only when the support team asks, for a short time ([Slowness](../../sorun-giderme/yavaslik.md)).

## Log files

Each publish channel writes to its own file; the lines of Microsoft Store apps (whether the publish goes to Intune or SCCM) go to the **Microsoft Store apps** file, and lines outside the channels go to the **General** file. In the table, you can choose a separate **Log level** and **Log language** for each file; with **General level (…)** / **General language (…)** selected, the file follows the general value above (default Information, English). Rotation, file size (2048 KB), retention period (14 days), format, folder and masking are shared by all files. Rows of channels that your license does not cover are not shown.

| Row | File |
|---|---|
| **SCCM application** | `Easy2Patch.Application.log` |
| **WSUS update** | `Easy2Patch.Update.log` |
| **Intune application** | `Easy2Patch.IntuneApplication.log` |
| **Intune update** | `Easy2Patch.IntuneUpdate.log` |
| **Microsoft Store apps** | `Easy2Patch.Store.log` (with a license that includes the Store apps feature) |
| **General** | `Easy2Patch.General.log` |

In settings coming from the previous version, the file rows are empty; all files use the general level and language.

## Report query log

The **Report query log** section below the **Log files** table determines in what detail report queries are written to the `Easy2Patch.Reporting.Performance.log` file. The values are saved with the other log settings with the page's **Save** button and are applied without a restart. If the diagnostics mode has raised these values temporarily, the fields are locked for the duration of the mode and return to the previous values when the mode ends ([Diagnostics log](#diagnostics-log)). In settings coming from the previous version, these fields are empty; the defaults below apply.

| Field | Default | Options | Description |
|---|---|---|---|
| **Query statistics** | Only for slow or failed queries | Off · Only for slow or failed queries · For every query | With the default, no extra measurement is added to queries; connection counters (round trips, bytes received, server time) are added to the slow query line. **For every query** turns on the measurement of pages read and CPU time before every query (read lines per table); it slows reports somewhat, so select it only for diagnostics. |
| **Query text** | Off | Off · On first occurrence · Always | When off, the line contains only the query digest (`sqlHash`) and the report and dataset name; the text is not written for a failed query either. Report queries are fixed in the product, so the text can always be reached with the digest. **On first occurrence** writes the text of each query once, **Always** writes it on every run; the log grows quickly. |
| **Parameter values** | Masked | Masked · Plain | When masked, dates, numbers, yes/no and list codes are written as they are; text values such as user and computer names and search text are written only as length and a short digest (`len=…,hash=…`). The same value always gives the same digest; the value itself cannot be read. When **Plain** is selected, a "personal data is written to the log" warning appears on screen. |

A query cut off when the user leaves the page is written as a **QUERY CANCELLED** information line; it is not counted as an error and is not included in the report's failed dataset count. Rotated report query log files are deleted when they are older than 30 days.

**When to turn it on:** if a report is constantly slow, the support team may ask for **Query statistics › For every query** and **Query text › On first occurrence** for a short time. Return to the defaults when the problem is solved. **Parameter values › Plain** should be used only to reproduce a problem that occurs with a specific filter value, and for a short time; if log files are forwarded to other systems (for example a SIEM), personal data goes there too.

## Diagnostics log

The **Diagnostics log** card below the **Report query log** section is for proving the cause of a freeze, blocking or noticeable slowdown with what Easy2Patch itself sees, without asking for separate logs from SQL Server or Windows. Records are written to the `Easy2Patch.Diagnostics.log` file (CMTrace format, in the general log folder; rotated at 10 MB, 10 files and 14 days are kept). It is available with all licenses.

The card has two layers:

| Layer | When it runs | What it writes |
|---|---|---|
| **Stall watchdog** | Always (on by default) | Normally writes nothing to disk; it keeps the measurements of the last 10 minutes only in memory. If the application stalls for more than 5 seconds, or a request or job exceeds 60 seconds, the current state and the measurements of the last 10 minutes are dumped to the diagnostics log. |
| **Diagnostics mode** | The administrator turns it on with **Start**; it turns itself off when the selected time ends | Writes the measurements of the selected collectors continuously at the selected interval. |

### When to turn it on

- If screens or reports freeze from time to time, you get "not responding" errors, or publishing jobs take unexpectedly long.
- When the support team asks for it to investigate the root cause of an incident.

Turn the mode on, reproduce the problem (or wait for it to happen), then take the records with **Download package**. Even if you forget it, the mode turns off when the time ends; there is no need to leave it on in normal use.

### Card

- **Status:** **Off** or **On — closes in hh:mm** (countdown). While the mode is on, the card refreshes every 15 seconds; the start time, the user who started it and the state of each collector (running or why it is not running) are shown.
- **Start:** you select the duration, collectors, sampling interval, long operation threshold and, optionally, raising the report query log temporarily.
- **Turn off now:** turns the mode off before the time ends.
- **Download package:** downloads the records of the selected time range as a single file.
- The **Stall watchdog** switch and the **last detected stall** (time, duration, type, number of dumps, file name). **Download the package of this period** preselects the range from 15 minutes before the stall to 5 minutes after it.

**Start**, **Turn off now** and **Download package** require write permission for the log settings. Users with view permission only see the state and the last stall on the card but not the buttons. The **Stall watchdog** switch is saved with the page's **Save** button; the mode buttons apply immediately.

| Field | Default | Limits | Description |
|---|---|---|---|
| **Duration (min)** | 120 min (2 h) | 15–1440 min | How long the mode stays on. The end time is kept on the server; the duration is kept even if the server restarts, and if the time has passed, the mode starts off. |
| **Sampling interval (s)** | 15 s | 5–60 s | How often, in seconds, the counters are written. 15 seconds does not add a measurable load; a shorter interval means more detailed records but somewhat more load and a larger file. |
| **Long operation threshold (s)** | 10 s | 1–300 s | Database transactions and queries that exceed this time are considered long and are written with details. |
| **Collectors** | All selected | At least one | See the table below. |
| **Raise the report query log temporarily** | Off | Query statistics · Query text · Parameter values | When on, the report query log is raised to the selected values (default: For every query · On first occurrence · Masked) for the duration of the mode. When the mode ends (manually or when the time ends, also after a restart), the previous values are written back. During this time the **Report query log** fields are locked. |
| **Stall watchdog** | On | — | Turning it off is not recommended: for a stall at an unexpected hour it is the only source of evidence, and it normally writes nothing to disk. |

### Collectors

| Collector | What it collects | Permission needed | Personal data |
|---|---|---|---|
| **Threads** | Thread count, queued work items, lock contention count, timer count | None | None |
| **Database connection pool** | Active, idle and waiting connection counts (application and report pool separately) | None | None |
| **Long database transactions** | Transactions that Easy2Patch opened itself and that exceed the threshold: owner (job name or request), duration, number of commands running while open | None | None |
| **Database blocking** | Blocking chains, long open transactions, version store use, session isolation levels; once when the mode starts, the row versioning settings of the Easy2Patch, ConfigMgr and WSUS databases | `VIEW SERVER STATE` on SQL Server (optional) | For Easy2Patch sessions only the query digest and the first 200 characters; for ConfigMgr and WSUS sessions the query text is not written, only the application name, wait type, resource and duration |
| **Scheduled jobs** | Start, finish, lease and heartbeat records of jobs, skip reason, error summary on failure | None | None |
| **Memory** | Memory use, large object heap, garbage collection count and pause ratio | None | None |
| **Outgoing calls** | Target server, duration and status code of every call made to external servers | None | Content and the query string in the address are not written |
| **Windows event log** | When the mode starts and in every stall dump, related events from this server's Application and System logs within ±10 minutes (IIS, application runtime and application errors, Easy2Patch, local SQL Server if present) | Reading the event log (optional; **Event Log Readers** group) | Text of system events as it is |
| **Slow queries** | Every Easy2Patch query that exceeds the threshold: source, duration, wait type (if database blocking is on) | None | Parameter values are not written |

**Database blocking** only reads (with a short lock wait time; it does not wait for locks itself and does not make anyone wait) and changes no database setting. Without the required permission, the collector turns itself off and the card shows "No SQL Server permission (VIEW SERVER STATE) — this collector is not running"; the other collectors keep running, and long transaction information comes from the **Long database transactions** collector. Without permission to read the event log, a similar line appears for **Windows event log**.

### Optional permissions

Most collectors need no extra permission. For more detailed evidence:

- **`VIEW SERVER STATE`** (SQL Server): granted to the account Easy2Patch connects to the database with, on every SQL Server instance that hosts the Easy2Patch, ConfigMgr and WSUS databases. Example: `GRANT VIEW SERVER STATE TO [<domain>\<service account>];` (on SQL Server 2022 and later, `VIEW SERVER PERFORMANCE STATE` is also enough).
- **Event Log Readers** (Windows): the Easy2Patch application pool identity and the service account are added to the local **Event Log Readers** group of this server. The change takes effect after the application pool and the service are restarted.

After granting the permissions, turn the mode off and start it again; the permission check is made when the mode starts.

### Downloading and forwarding the package

**Download package** asks for a time range. The default start is the moment the mode started if the mode is on, otherwise 2 hours ago; if the end is left empty, now is used. The range is at most 14 days. The package (zip) contains:

- the Easy2Patch log files that touch the selected range (diagnostics, performance, error, application, channel and report logs; including the files of the service process) and the stall watchdog's measurements of the last 10 minutes;
- a masked settings summary (passwords and secret fields hidden, only server and database name in connection strings);
- version and environment information (processor cores, memory, runtime, IIS application pool settings).

Send this single file to the support team; there is no need to collect logs separately from customer systems. Downloading a package is written to the audit record.

### Personal data

User names, passwords, query parameters and report filter values are not written to the diagnostics log; request paths are masked. The measurements of the last 10 minutes in memory are also written with the same masking in a dump. Only if **Parameter values › Plain** is selected under **Raise the report query log temporarily** are report filter values written as they are to the performance log for the duration of the mode (a warning appears on screen).

### Event log records

These events are written to the Windows **Easy2Patch** event log:

| Event | Meaning |
|---|---|
| **1578** | Diagnostics mode turned on (who, duration, collectors) |
| **1579** | Diagnostics mode turned off manually |
| **1580** | The diagnostics mode time ended; it turned itself off |
| **4491** | A stall was detected (process or thread pool delay); the measurements of the last 10 minutes were dumped to the diagnostics log |
| **4492** | A request took longer than 60 seconds; the current state and the measurements of the last 10 minutes were written to the diagnostics log (jobs that exceed 60 seconds are written only to the diagnostics log) |

At least 5 minutes pass between dumps; the same long request or job is not dumped a second time within one hour. Starting, turning off and downloading are also written to the audit record.

## Level per component

The table on the right lets you choose a level different from the general one for specific components (for example Debug for **Publishing (SCCM)**, Information for the others). A component with **General level (…)** selected follows the general setting.

| Component | What it covers |
|---|---|
| **Portal** | Web application |
| **Service** | Easy2Patch service |
| **Catalog** | Catalog sync |
| **Publishing (SCCM)** | SCCM application publishing |
| **Publishing (WSUS)** | WSUS update publishing |
| **Intune** | Intune publishing |
| **Defender** | Reading Defender data (environment score, CVE information) |
| **Scheduler** | Scheduled tasks |
| **Reports** | Reporting |
| **Database** | Database access |

When the format is **CMTrace**, a sample **CMTrace line format** is shown below the table.

## Log files

The default folder contains these files ([Location of log files](../../sorun-giderme/gunluk-dosyalari.md)):

| File | Content |
|---|---|
| `Easy2Patch.Application.log` | SCCM application channel only (publishing, deployment, customization, uninstall, SCCM helper). |
| `Easy2Patch.Update.log` | WSUS update channel. |
| `Easy2Patch.IntuneApplication.log` | Intune application channel. |
| `Easy2Patch.IntuneUpdate.log` | Intune update channel. |
| `Easy2Patch.Store.log` | Microsoft Store apps: Store catalog sync, Store publishes (to Intune or SCCM), the Store plan, Store apps published by CVE / KEV rules, requests from the Store Apps page. |
| `Easy2Patch.General.log` | Everything outside the channels (sign-in, settings, catalog, inventory, CVE, reports, scheduler, alerts); the event id is in the form `[E1234]` in every file. |
| `Easy2Patch.Exceptions.log` | Error records of the web application. |
| `Easy2Patch.Performance.log` | Durations of requests, publish runs and tasks; slow operations. |
| `Easy2Patch.Reporting.Performance.log` | Durations of report queries; the detail follows the **Report query log** settings above. |
| `Easy2Patch.Diagnostics.log` | Diagnostics log: dumps of the stall watchdog and collector measurements while the diagnostics mode is on (the **Diagnostics log** above). |
| `Easy2Patch.SccmReconcile.log` | Detail of SCCM state reconciliation: round start / end, number of applications and deployments read, state change per product and its reason, safety lock, errors ([Row statuses](../../yazilim-yonetimi/satir-durumlari.md)). |
| `Easy2Patch.Worker.Application.log`, `.Update.log`, `.IntuneApplication.log`, `.IntuneUpdate.log`, `.Store.log`, `.General.log`, `.Exceptions.log`, `.Performance.log` | The same kinds of logs of the Easy2Patch service. |
