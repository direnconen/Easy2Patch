# Status of the Easy2Patch service

[Türkçe](../../docs/sorun-giderme/servis-durumu.md)

Scheduled publishes, catalog sync, inventory updates, CVE-based automatic publishing, audit sealing and other background work are run by the **scheduler** (the Easy2Patch service). In Easy2Patch 4.1.12 and later, the scheduler runs inside the web application and starts with the IIS site; there is no separate Windows service. If the scheduler has stopped, the web interface keeps working but this work is not done.

## Where can I see the status of the service?

| Place | What it shows |
|---|---|
| **Settings › Schedule › Service** card | **Running** / **Stopped** / **Unknown**, version, server, running since, **Last signal**, number of running jobs, recently run jobs ([Schedule](../ayarlar/zamanlama.md)). |
| **Logs › Jobs** tab | Service status and the last runs of jobs ([Jobs](../kayitlar/gorevler.md)). |
| **About › Components** | The **Scheduler** line: **Running**, **Not responding**, **Stopped**; **Different version** if the service version differs from the web application. |
| `https://<Easy2Patch address>/api/v2/health/worker` | Successful if the scheduler sent a signal within the last 90 seconds; HTTP 503 if not. |

## The service has stopped

Because the scheduler starts with the web application, you do not need to start a separate service; first make sure that the web application is running.

1. Click **Start** on the **Settings › Schedule › Service** card (requires permission to change the schedule).
2. If the button does not help, check in IIS that the `Easy2Patch` application pool and site are running. The pool must be **AlwaysRunning**, idle time-out **0**, regular recycling **off**, and **preload** on for the application; the Windows feature **Application Initialization** must be installed. Check and fix scripts: [Setup prerequisites — PowerShell scripts](../kurulum/on-kosullar-powershell.md).
3. If an `Easy2PatchWorker` service left from an old installation is running, stop and disable it; the same work trying to run in two places causes problems (script: section 6 of the same page).
4. If it still does not run:
   * Look at the **Applications and Services Logs › Easy2Patch** log in Event Viewer (the **Application** log if it is not registered).
   * If the database status screen is shown in the interface or event 6488 was written, scheduled tasks do not start until the database responds: [The database is not responding](veritabani-yanit-vermiyor.md).
   * Examine `Easy2Patch.Exceptions.log` and the scheduler logs (`Easy2Patch.Worker.*.log`) in the `Logs` folder.

## The scheduler runs but shows "Not responding"

* The scheduler sends its signals to the web application through the address in the settings file. Make sure that this address matches the name in the certificate and that the server can reach itself with this name (the root of the server certificate must be trusted on the server).
* The application pool may have recycled or shut down while idle: check the **AlwaysRunning**, idle time-out **0** and preload settings with the check script on the page above.
* Restart the scheduler with **Restart**.

## Catalog sync is interrupted or does not complete

When the application pool is recycled (or stopped), a running catalog sync is cut off. For this reason the scheduled recycle time of the pool (Specific Times) must be **outside the catalog sync window**. The window starts at the time on the **Catalog sync** card of the Schedule screen and lasts as long as the maximum duration of the task (3 hours); for the default plan at 03:00 the window is 03:00–06:00 (a window that passes midnight also counts).

* The IIS check on the **Settings › Schedule › Service** card evaluates the recycle time against this window. If the time is inside the window, the warning list shows an "inside the catalog sync window" line and the fix command (event 3305). Fix: `E2P-IIS-Hardening.ps1 -Apply -RecycleAt <a time outside the window> -CatalogAt <plan time> -CatalogHours <duration>` ([Setup prerequisites — PowerShell scripts](../kurulum/on-kosullar-powershell.md)).
* The same check shows a web garden (**Maximum Worker Processes** greater than 1) as a warning, and the **Idle Time-out Action = Suspend** and **Disable Overlapped Recycle = False** settings as an information note.
* When catalog sync is interrupted at application shutdown, event **5302** (job failed) is written together with the reason, once a day; the "Job failed" alert rule is triggered by this event.
* If catalog sync is enabled but no run was completed or skipped within the period expected by its plan (26 hours for a daily plan), event **3306** is written once a day.
* The sign-in notice shows the "The last catalog update failed" line if automatic sync is on and the last run was cancelled or interrupted, or the last successful sync is older than 26 hours.

To read the IIS settings, the application pool identity must be able to read the configuration file of the pool; if it cannot, the card lists the settings as to be checked manually and the recycle time is not evaluated.

## Different version

The "Different version" warning on the **About** page shows that the scheduler was not restarted after the upgrade or runs as an old service (from an old folder). Stop and disable the old `Easy2PatchWorker` service and restart the application pool ([Site folder, IIS and the Easy2Patch service](../kurulum/site-klasoru-ve-iis.md)).

## If you need to stop the service

If you need to stop the service for maintenance or an update, use **Stop**: "While the service is stopped, scheduled publishing and jobs do not run until it is started again." Running jobs may be cut off; if possible, choose a time when there is no channel lock.

With the "Service stopped" and "Scheduler unresponsive" library alert rules you can be informed of these situations automatically ([Alert rules](../ayarlar/uyarilar/uyari-kurallari.md)).
