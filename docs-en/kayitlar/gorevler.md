# Jobs

[Türkçe](../../docs/kayitlar/gorevler.md)

The **Logs › Jobs** tab shows the scheduled jobs run by the Easy2Patch service and the run history of each job.

![Jobs tab of the Logs page](../../docs/.gitbook/assets/kayitlar-gorevler.png)

## Service status

The **Service** status is shown at the top of the tab: **Running**, **Stopped** or **Unknown**. If the service is stopped, scheduled publishes and jobs do not run ([Status of the Easy2Patch service](../sorun-giderme/servis-durumu.md)).

## Job list

| Column | Meaning |
|---|---|
| **Job** | Name of the job. Disabled jobs carry the **Disabled** label. |
| **Status** | Result of the last run: **Succeeded**, **Failed**, **Running**, **Queued**, **Scheduled**, **Cancelled**, **Skipped**. |
| **Repeat** | How often the job runs (for example "Every 3 hours", "Daily at 02:00"). Channel plan jobs show the summary of the plan (for example "Every month on the 3rd Wednesday at 03:00", "Every month 1 day after the 2nd Tuesday at 03:00"). |
| **Last run** / **Next run** | Times are shown in your time. |
| **Duration** | Duration of the last run. |

## Jobs and their default times

| Job | Default | What it does |
|---|---|---|
| **Scheduled publish — Applications (SCCM)** | According to the channel plan (off by default, 03:00) | Publishes / deploys the products in the channel plan to SCCM. |
| **Scheduled publish — Updates (WSUS)** | According to the channel plan | Publishes the updates in the channel plan to WSUS. |
| **Scheduled publish — Intune Applications** | According to the channel plan | Publishes / assigns the applications in the channel plan to Intune. |
| **Scheduled publish — Intune Updates** | According to the channel plan | Publishes / assigns the updates in the channel plan to Intune. |
| **Scheduled publish — Store apps** | Off on a new installation (when turned on, daily at 03:30); on upgrade, it is turned on with the schedule of an enabled channel plan that has a Store method | Publishes the methods in the Store plan to their own channels (Applications (SCCM), Intune Applications, Intune Updates). If a channel is busy, it runs once more for that channel when the channel becomes free. A Store license is required ([details](../yazilim-yonetimi/store-uygulamalari.md#which-run-publishes)). |
| **Inventory snapshot** | Every 3 hours | Refreshes the SCCM, WSUS and Intune inventory; at the end it takes the risk measurement (the exposure closing trend of the dashboard). |
| **Product statistics (installed/required)** | Right after the inventory | Calculates the number of installed devices per product and the deployment states (licensed channels only). |
| **Catalog sync** | Daily at 03:00 (changed from the **Catalog sync** card on the **Settings › Schedule** page) | Downloads and imports a new catalog version if the license server has one; does not download if the version is the same. Does not run with an invalid license; with a Free license only free products are synced. If it fails, it is retried after 30 minutes (at most 3 times a day). |
| **CVE-based auto-publish** | Off on a new installation; when turned on, every 6 hours and right after the CVE evaluation | Publishes the products that match the CVE rule to the selected channels (Advanced, Enterprise and Demo; if the rule is off or there is no usable inventory, "Skipped" with the reason, for example standalone WSUS mode, SCCM connection not defined, SCCM inventory not collected yet). Details: [CVE-based automatic publishing](../ayarlar/dagitim-ayarlari/cve-tabanli-otomatik-yayin.md#schedule-and-run-cveautopublish). The old **Defender scan** job was removed; an old schedule row is ignored and does not appear in lists. |
| **Security bulletin sync** | Wakes up every hour; the actual frequency is the sync interval in **Settings › Integrations › Security feeds** (default 6 hours) | Fetches the security bulletin sources using the proxy setting and writes them to the local bulletin store; skipped if sync is off. **Defaults (new installation):** sync is on. Each time the application starts, if the bulletin store is **empty**, a sync is queued immediately without waiting for the 6-hour interval (about one minute after startup, at most once per startup; if the job is already queued or running, a second request is not written). If you turned sync off from the setting or from this page, this request is not made either; if the store has data, the schedule continues as usual. |
| **Weekly digest snapshot** | Daily at 06:00 | Records the Weekly digest of the week that ended; for 7 days after the week ends it recalculates every day, adds catalog items that arrive late, and then finalizes it. The weekly notification is sent only on the first write. Details: [Weekly Summary](../panel/haftalik-ozet.md). |
| **Retention cleanup** | Daily at 02:00 | Prunes old job runs, publish tickets and report cache according to the retention rules. |
| **Audit record sealing** | Every hour | Seals the audit record chain with a time stamp. |
| **Time-stamp server check** | Every 6 hours | Checks the availability and latency of the time-stamp servers. |
| **Report cache warm-up** | Every hour | Runs heavy reports in advance with default parameters so that reports open faster. At the start of each round it checks the source data version of the reports once, then recalculates only reports whose data has changed; the check is not repeated in the same round. |
| **Report schedules** | Off by default | Runs the report schedules that are due. In a default installation the web application runs scheduled reports, so this job is off. |
| **CVE evaluation of installed versions** | Every 6 hours | Calculates the CVE and KEV status of installed versions from the CVE version ranges in the catalog source (no separate setting is needed). If the catalog is in package mode or there is no catalog source connection, it calculates at product line level (approximate) when the KEV list is current; if there is no KEV list either, it is skipped. It also runs once more when the KEV list changes. |
| **Known exploited vulnerabilities list (KEV)** | Daily at 05:30 | Downloads the CISA KEV list from `www.cisa.gov` using the proxy setting (does not download if it has not changed). If it cannot be reached, the job is not counted as "failed"; one warning event is written per series of errors. If the last successful download is older than 7 days, KEV information is not shown on the screens. See [Addresses to allow](../kurulum/erisilmesi-gereken-adresler.md#cisa-kev-list-wwwcisagov). |
| **Scheduler health check** | Every minute | Confirms that the scheduler is alive. |

## Job actions

If you have permission to change the schedule settings, from a job row you can use:

* **Run now** — runs the job without waiting ("… started"); for channel publish jobs (for example *Application publishing*) the **write** permission of that channel is also required, and without it the button does not appear,
* **Cancel** — cancels a running job,
* **Run history** — shows the previous runs of the job with start / end times, durations, statuses and messages.

## If the same job is already running

While a job is running, a new trigger for the same job (a run that is due, a chained trigger or **Run now**) is not queued, it is **skipped**:

* A row with status **Skipped** and the message "Already running: …" appears in the run history. This is not an error; no alert mail is sent and the scheduler watchdog does not count the job as "overdue".
* If the trigger arrived **after** the current run started, the job runs **once more** when the current run ends (only once, even if several triggers arrive). This way data that changed in between is not lost and waiting runs do not pile up. Reports and publishes whose source data has not changed are not recalculated in this extra run.
* If the trigger arrived before the current run started, the current run covers that request too; no extra run takes place.
* For a request skipped with **Run now**, the screen shows the notice "already running; it runs once more when the current run ends".

Heavy jobs (inventory, statistics, catalog sync, CVE evaluation, environment score, report cache warm-up, dashboard patch compliance rows) are held while a publish is running on a channel (at most 2 hours) and during the first few minutes after the application starts. When the hold ends, the waiting jobs start **one at a time**, not all at once: the next one does not start before the previous one finishes (the longest waiting first).

## If a job is interrupted

* A scheduled job that is running while the application pool is recycled or the Easy2Patch service is stopped closes as **Cancelled** ("The scheduler was stopped."). If the process does not finish within the shutdown time and is terminated, the run is closed as **Failed** ("The scheduler was restarted; the run was cut off.") at the next startup.
* In both cases the job is rescheduled immediately and runs once more when the new process starts; heavy jobs start after the few minutes of waiting following startup. Event: "Interrupted job rescheduled" (1357). This happens at most twice a day for the same job; after that the job runs at its next scheduled time.
* Scheduled publish jobs and CVE-based auto-publish are not rescheduled; the rule of running at most 60 minutes late applies to them. Manually started runs (**Run now**) are not rescheduled either.
* When a re-run catalog sync or CVE evaluation finishes successfully, the publishes that follow it are started if it is at most 60 minutes after the start of the first interrupted run; if it is later, **Missed** is written to the run history of the publish and the publish is done in the next scheduled run.
* This behavior is controlled by the **Publish after a re-run sync** switch on the **Catalog sync** card of the **Settings › Schedule** page (default: on). If the switch is off, publishes after the catalog and the automatic publish after the CVE evaluation are not started at all after a re-run; the catalog is still updated, **Missed** is written to the run history of the publish ("Job run missed", 3353) and the publish is done in the next scheduled run. Syncs that are not re-runs are not affected by this switch. You need permission to change the schedule settings to change the switch; the change is written to the audit record.

Channel plan times and service control (start / stop / restart) are managed on the **Settings › Schedule** page ([Schedule](../ayarlar/zamanlama.md)).
