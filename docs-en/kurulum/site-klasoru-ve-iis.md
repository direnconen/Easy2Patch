# Site folder, IIS and the Easy2Patch service

[Türkçe](../../docs/kurulum/site-klasoru-ve-iis.md)

## Delivered folder

Easy2Patch is delivered as a single site folder (for example `Easy2Patch42\`), and the same content also comes as a zip file with the version number (for example `Easy2Patch42-4.1.6.1307.zip`). Folder structure:

| Folder / file | Content |
|---|---|
| `Easy2Patch42\` (root) | Web interface and server application (root of the IIS site). The **scheduler** that runs the scheduled jobs also runs inside this application; no separate service is installed. The `Easy2Patch.Worker.exe` in the package is left only for the old layout and is not needed. |
| `Easy2Patch42\ConfigMgr\` | SCCM/WSUS helper. In IIS it runs under the site as the `/ConfigMgr` and `/WSUS` applications. |
| `Easy2Patch42\Logs\` | Default folder of the log files (shared by the web application and the scheduler). |
| `Easy2Patch42\Resources\` | Helper tools sent to clients with publishing. The application checks the integrity of these files; do not change them. |
| `Easy2Patch42\Easy2Patch.Setup.exe` | [Setup wizard](kurulum-sihirbazi.md): configures IIS, database, Active Directory, `root` and administrators. Its settings are in the `Easy2Patch.Setup.json` file. |

The settings files (`appsettings.json`, `web.config` and `ConfigMgr\Web.config`) come in the folder with the **`.sample`** extension. This way, your settings are not overwritten when you copy a new package over an existing installation. At first installation, the installer renames these files back and fills them in.

## IIS structure

The installer and the [setup wizard](kurulum-sihirbazi.md) create this structure in IIS:

| Item | Setting |
|---|---|
| Site `Easy2Patch` | HTTPS binding (with your server certificate); optionally a second site that permanently redirects HTTP to HTTPS. |
| Application pool `Easy2Patch` | **No Managed Code**, **64-bit**, always running (AlwaysRunning), idle shutdown and interval-based recycling off, recycled once a day at night (01:30), preload on. |
| Applications `/ConfigMgr` and `/WSUS` | Use the same `ConfigMgr` folder; pool `ConfigMgr`: **.NET CLR v4.0**, **64-bit**. |

> [!CAUTION]
> On the application pool of the SCCM/WSUS helper, the **"Enable 32-Bit Applications" setting must be False.** If it is True, the helper opens but all SCCM and WSUS operations end with an HTTP 500 error. Details: [SCCM/WSUS helper and API address](../sorun-giderme/sccm-wsus-yardimcisi.md).

## Scheduler (Easy2Patch service)

Scheduled publishes, catalog sync, inventory refresh, CVE-based automatic publishing, audit record sealing and other background jobs are run by the **scheduler**. In Easy2Patch 4.1.12 and later, the scheduler runs **inside the web application**: when the IIS site starts, the scheduled jobs start too. No separate Windows service is installed or needs to be started.

For the scheduler to run without interruption, the following are needed on the IIS side:

| Setting | Value |
|---|---|
| Application pool start mode | `AlwaysRunning` |
| Idle time-out | `0` |
| Regular time interval recycling | Interval `0`; once a day at a set time at night (`01:30`; outside the catalog sync window) |
| Preload on the application (`preloadEnabled`) | `true` |
| Windows feature | Application Initialization (`Web-AppInit`) and WebSockets |
| `web.config` › `applicationInitialization` | `<add initializationPage="/api/v2/health" />` (if the feature is installed; the installer writes it) |

The installer applies these settings. If you install by hand or want to check the settings, see [Installation prerequisites — PowerShell scripts](on-kosullar-powershell.md) for copy-and-paste scripts.

> [!WARNING]
> If there is an **`Easy2PatchWorker`** Windows service left from an old installation, stop it and set its startup type to **Disabled**; the scheduler now runs in the web application. The installer does this itself on upgrade. Running it as a separate service (`Easy2Patch.Worker.exe`) remains optional only for the old layout and is not recommended.

The state of the scheduler appears in the **Service** card on the **Settings › Schedule** page and in the **Scheduler** component on the **About** page. Details: [State of the Easy2Patch service](../sorun-giderme/servis-durumu.md).

## Cold start and warm-up

So that the first requests are not slow after the application restarts (pool recycle, server startup, new version), three layers work together:

1. **IIS:** the pool is `AlwaysRunning`, no idle shutdown, recycled once a day at night; `preloadEnabled` on the application; the Windows feature `Web-AppInit` and `applicationInitialization` in `web.config` (`/api/v2/health`). IIS starts the application before users arrive.
2. **In-application warm-up:** as soon as the application starts, it prepares in the background the data models (without connecting to the SCCM and WSUS databases), one light database read, the JSON and live feed (SignalR) components, report definitions and sign-in page options. It does not delay startup; each step has a time limit; it writes no data.
3. **It backs off if the database is slow:** if the warm-up read exceeds 2 seconds (if the database server is busy), warm-up continues only with the health request and the dashboard cache warm-up waits 1 more minute; the database gets no extra load.
4. **Connection warm-up:** a few seconds after startup, the connection to every configured target covered by the license (SCCM, WSUS, Intune and their databases) is established by itself; for SCCM / WSUS the cold start of the helper service (/ConfigMgr) is waited for first. A failed attempt is retried first at short intervals, then at sparse intervals in the background. It has no screen; if needed, change it with the `Connections:Warmup` section in `appsettings.Production.json` (if the section is absent, the defaults apply):

| Setting | Default | Limits | Description |
|---|---|---|---|
| `Enabled` | `true` | — | `false` turns connection warm-up off; connections are established at the first screen request. |
| `DelaySeconds` | 3 | 0–600 | Time to wait after startup before the first attempt (s). |
| `AttemptTimeoutSeconds` | 90 | 5–600 | Time limit of a single attempt (s); long because of the cold-starting helper service. |
| `RetryDelaysSeconds` | `15,30,60` | each 1–3600, at most 10 | Wait times after a failed attempt (s); number of attempts = number of waits + 1. |
| `BackgroundRetryDelaysSeconds` | `120,300,600` | each 30–3600, at most 10 | Intervals of background rechecks after the attempts are used up (s); the last one repeats until success or a definite error. |

**Measurement:** event **2489** (Startup warm-up completed) in `Logs\Easy2Patch.General.log` writes the duration of each step (`data-model=…ms, json=…ms`); if the database was found to be slow, `sql-backoff` appears. The durations of the first requests after a restart are in `Logs\Easy2Patch.Performance.log`.

> [!WARNING]
> If `applicationInitialization` is written into `web.config` while the `Web-AppInit` feature is not installed, IIS stops the whole site with HTTP 500.19. Install the feature first ([Installation prerequisites — PowerShell scripts](on-kosullar-powershell.md#1-iis-features)).

## Settings files

| File | Content |
|---|---|
| `appsettings.json` | Easy2Patch database connection string (stored encrypted), session token key, scheduler section (`Worker`: how the scheduler runs; by default it runs inside the web application). |
| `appsettings.Production.json` | Database upgrade behavior (`Database`: automatic upgrade, schema repair), scheduler connection and the externally visible address of the application. |

### Timeouts and the scheduler watchdog

If heavy queries on an overloaded SQL Server time out, or an unwarranted "not responding" warning appears for the scheduler, you can extend the times with the settings below. They have no screen; change them in `appsettings.json` (or in `appsettings.Production.json` under the same section name). If a key is absent, the default applies; a value outside the limits is pulled to the nearest limit. A change applies when the application restarts.

| Setting | Default | Limits | Description |
|---|---|---|---|
| `Database:CommandTimeoutSeconds` | 180 | 30–3600 (s) | Timeout of commands sent to the Easy2Patch database (s). Raise it if heavy queries such as maintenance and cleanup are cut off with `Execution Timeout Expired` errors in the logs. An empty, `0` or non-numeric value uses the default (180). Read by both the web application and the scheduler. |
| `Worker:WatchdogConfirmMinutes` | 5 | 0–60 (min) | How long the scheduler watchdog waits before it writes the "scheduler not responding" warning (event **7301**) in a state that may be temporary (heartbeat late, a cycle stuck or failed, a job overdue) (min). `0` reports without waiting. A stopped scheduler, a schema problem, safe mode and a version mismatch are always reported without waiting. |

The installer writes these files. The connection string is never kept as plain text; to change the database server, use the repair / upgrade option of the installer. Only SYSTEM, Administrators and the Easy2Patch service accounts should be able to access the settings files.

At every startup, the application removes old keys that are no longer used from the settings files. Before the cleanup, a `<file>.before-cleanup-<date>.bak` backup is taken once next to the file; no other key is touched.

## Order of file updates

Because the scheduler runs inside the web application, files can be replaced after the application pool is stopped. If you need to update by hand, follow this order:

1. If an old `Easy2PatchWorker` service still exists, stop it (it should be disabled).
2. Put an `app_offline.htm` file in the site root folder, or stop the application pools.
3. Copy the new files (do not rename the `.sample` files; leave your existing settings files in place).
4. Start the application pools and remove the `app_offline.htm` file.
5. Verify that the site opens and the scheduler runs (health addresses below).

Because the database may be upgraded at the first startup, it can take a few minutes for the application to open ([Database creation and upgrade](veritabani.md)).

## Verifying the installation

After installation, you can check the components by opening these addresses in a browser (replace `e2p.company.local` with your own address):

| Address | Expected result |
|---|---|
| `https://e2p.company.local/api/v2/health` | Status `ok` and the installed version |
| `https://e2p.company.local/api/v2/health/db` | The database is reachable (HTTP 503 if not) |
| `https://e2p.company.local/api/v2/health/worker` | The scheduler has sent a signal within the last 90 seconds (HTTP 503 if not) |
| `https://e2p.company.local/ConfigMgr/` and `/WSUS/` | The helper applications are running |

Then check on the **About** page that everything in the **Components** list is fine ([About](../arayuz/hakkinda.md)).
