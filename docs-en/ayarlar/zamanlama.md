# Scheduling

[Türkçe](../../docs/ayarlar/zamanlama.md)

The **Settings › Schedule** page shows, on one screen, the scheduled publishing plans of the four channels side by side, the scheduled jobs run by the Easy2Patch service and the state of the service. Each channel has its own plan; the plan or manual publish of one channel does not affect the others.

![Scheduling page](../../docs/.gitbook/assets/ayarlar-zamanlama.png)

> [!NOTE]
> Plan times follow the **server's time zone** (shown at the top of the page); last and next run times are shown in your computer's time.

## Channel plans

> [!NOTE]
> **Defaults (new installation):** the scheduled publishing plan of all four channels is **off** (SCCM applications, WSUS updates, Intune applications, Intune updates); you turn on the **Enable schedule** switch on the plan card. The schedule of the **CVE-based automatic publishing** card is off too. The schedule of the Store plan (**Scheduled publish — Store apps**) is also off in a new installation. Data jobs, on the other hand, are on: CVE assessment of installed versions, the list of actively exploited vulnerabilities (KEV), the security bulletin and inventory. **Catalog sync** is **on** and runs every day at **03:00** (server time). On upgrade, the plans and the catalog sync time you saved earlier are not touched.

There is a plan card for each channel your license covers: **Applications (SCCM)**, **Updates (WSUS)**, **Intune Applications**, **Intune Updates**. On the card:

| Item | Description |
|---|---|
| **N products in the plan** | Number of products in the channel plan. If publishing is running in the channel, the **Publishing in progress** tag. |
| **Enable schedule** switch | When on, the plan runs according to the selected repetition and the products in the plan are published. When off, the plan does not run; manual publishing is not affected. Off by default. |
| **Run after catalog sync** switch | When on, the channel's own time is not used; the channel runs in turn after the catalog sync finishes (WSUS → SCCM → Intune Updates → Intune Applications). It is the same component as the **Edit plan** window on the channel page: the switch, the repeat / time fields while it is off and the validation rules are the same in both places, and a change saved in one appears in the other without refreshing ([details](../yazilim-yonetimi/zamanlanmis-plan.md#after-the-catalog-sync)). |
| **Repeat** | **Hourly** (**Every N hours**, 1–23), **Daily**, **Weekly** (**Days**; at least one day) or **Monthly** (**Day of month**, 1–31). Default: every day at 03:00. In a monthly plan, the day can also be chosen as a certain weekday of the month instead of the date (the **Monthly repetition** section below). |
| **Time** | Run time (HH:mm, 24-hour). |
| Summary line | Below the settings, one sentence states when the plan will run (for example "Every day 03:00", "3rd Wednesday of every month 03:00"). The same text also appears in the plan banner on the channel page and in the scheduled jobs list. |
| **Next run** | The next run time of the plan; **Plan off** if the plan is off. It is recalculated immediately when you change a setting. In **after the catalog sync** mode, this is the start time of the catalog sync; publishing starts when the sync finishes. The plan banner on the channel page shows the same time. |
| **Last run** | Last run time of the plan and its result (**Succeeded**, **Failed** …). |
| **Save** | Saves plan changes. |
| **Run now** | Runs the plan immediately: "The '…' plan will run immediately; N products in scope will be published." It is not shown while the channel is locked. It appears only for roles that have the **write** permission of that channel in addition to the **schedule write** permission (for example a role that can manage only the update channel cannot trigger the application plan). |
| **Products in the plan** | Opens the channel page filtered to the **Scheduled** products. |

### Monthly repetition

When you select **Monthly** in the **Repeat** field, you determine on which day of the month the plan runs in one of two ways:

| Option | Fields | Example summary |
|---|---|---|
| **Day of month** | **Day of month** (1–31) and **Time**. | Day 15 of every month 03:00 |
| **Day of week** | **Occurrence** (**First**, **Second**, **Third**, **Fourth** or **Last**), **Day** (Monday … Sunday), optional **Day shift** (0–30) and **Time**. | 3rd Wednesday of every month 03:00 |

* In the **Day of month** option, if you select 29, 30 or 31, months without that day are skipped; the plan does not run that month. For example a plan with 31 selected does not run in 30-day months and in February.
* **Last** is the last occurrence of the selected day in that month: whether there are four or five of that day in the month, the plan runs on the last one (for example the last Friday of the month).
* **Day shift** moves the run to the given number of days after the selected day; 0 is the selected day itself. If the shift passes the end of the month, the run moves into the next month. For example, with **Last**, **Friday** and a **Day shift** of 3, since the last Friday of October 2026 is October 30, that month's run happens on Monday, November 2.

Examples:

| Settings | Summary line | When it runs |
|---|---|---|
| **Occurrence** Third, **Day** Wednesday, **Time** 03:00 | 3rd Wednesday of every month 03:00 | At 03:00 on the third Wednesday of every month. |
| **Occurrence** Last, **Day** Friday, **Time** 22:00 | Last Friday of every month 22:00 | At 22:00 on the last Friday of every month; on the fifth if the month has five Fridays. |
| **Occurrence** Second, **Day** Tuesday, **Day shift** 1, **Time** 03:00 | 1 day after the 2nd Tuesday of every month 03:00 | At 03:00 the day after the second Tuesday of the month (Wednesday). Microsoft releases monthly security updates on the second Tuesday of every month; with this setting you can plan your publishes for the day after. |

**Next run** shows the date calculated from your selection. The plan runs according to the server time zone; the next run time is shown in your time.

You can edit the same plan the same way from the plan banner on the channel page (**Edit plan**); both screens write the same record ([Scheduled plan](../yazilim-yonetimi/zamanlanmis-plan.md#after-the-catalog-sync)).

## Catalog sync card

The card shows the schedule and last state of the catalog sync. The Store apps catalog is downloaded by this sync too, on the same schedule; there is no separate Store job ([Store apps](../yazilim-yonetimi/store-uygulamalari.md#store-catalog)).

| Field | Description |
|---|---|
| **Catalog version** | Version of the classic catalog on this server. |
| **Store catalog** | Version of the Store apps catalog and the number of apps in it. The row is not shown if your license has no Store apps or no Store catalog has been received yet. |

The **Sync catalog now** button queues the catalog sync after asking for confirmation: "Catalog synchronisation queued". If the service is stopped, it reads "Catalog synchronisation queued; it runs once the service is running."; if a sync is already running, it reads "Catalog synchronisation is already running; it runs once more when the current run ends." While the sync runs, the card shows the percentage and the current step (for example "Synchronising catalog · 38% · Reading the update package sizes"); if the catalog is already current, the package is not downloaded and the sync finishes in a few seconds ([Catalog sync problems](../sorun-giderme/katalog-esitleme.md#the-package-is-not-downloaded-when-the-catalog-is-up-to-date)).

## CVE-based automatic publishing card

With Advanced, Enterprise and Demo licenses, the fifth card shows the **CVE-based automatic publishing** job (`cve.autopublish`) ([page of the rule](dagitim-ayarlari/cve-tabanli-otomatik-yayin.md)). The card's schedule is off in a new installation; the run times below apply while the schedule is on. The card uses the same repeat editor as the channel cards. With hourly repetition, run times are counted **from 00:00 server time** (every 6 hours: 00:00, 06:00, 12:00, 18:00); the rule also runs once more after every successful installed version evaluation (`cve.evaluate`), as soon as evaluate finishes (with the default schedules, normally two runs per time slot; the second one mostly finds nothing new). On the card:

- The **state of the rule** appears as a tag next to the title: **Off**, **Paused**, **Dry run** or **Publishing**. The schedule switch of the job is not the switch of the rule: even if the job is on, the run is skipped if the rule is off or paused.
- Next to **Next run**, when applicable, it reads **— will be skipped (rule off)**, **— will be skipped (rule paused)**, or **— first real publish** if the rule is publishing and there has been no real run since approval.
- **Last run** says **Completed (dry run)** instead of **Succeeded** for a finished dry run.
- The **Last run (history)** section refreshes by itself when the job's last run changes (the list is read every 30 seconds). Skipped, missed or failed times appear with the job's status and message.
- **Run now** queues the job immediately (schedule write + write permission of the rule).

## Store plan

With a Store license, the job list has the **Scheduled publish — Store apps** row (`store.publish`). This is the Store plan's own schedule. It sends the Store methods in the plan to their own channels: SCCM methods to the **Applications (SCCM)** channel, **Intune · Install** to the **Intune Applications** channel, **Intune · Update** to the **Intune Updates** channel. The schedules of the channel plans and their **Enable schedule** switch do not affect Store methods.

* **Turning on, editing, running now:** Done from the Store plan banner on the **Software Management › Store apps** page ([details](../yazilim-yonetimi/store-uygulamalari.md#store-plan-banner)). The banner is the same as the scheduled publishing banner on the channel pages. The Store plan has no "after the catalog sync" mode and no minute-based repetition.
* **New installation:** The schedule is off.
* **Upgrade:** If there is an enabled channel plan that has a Store method, the schedule is enabled with the schedule of that plan. If there are several such plans, the one that runs earliest is taken. For a plan that runs after the catalog sync, the catalog sync's schedule is used, moved 30 minutes later; if the time passes midnight, it moves to the next day (details: [Store apps](../yazilim-yonetimi/store-uygulamalari.md#which-run-publishes)). If there is no such plan, the schedule is off. The schedule you save is not touched at later startups.
* **Permissions:** Changing the schedule requires the **schedule write** permission. **Run now** also requires the Store publish permission.

## Scheduled jobs

The table at the bottom of the page lists the jobs run by the Easy2Patch service: **Job**, **Repeat**, **Last run**, **Next run**, **Last status** and **Duration**. Disabled jobs carry the **Disabled** tag. The list of jobs and their default times are on the [Jobs](../kayitlar/gorevler.md) page; you run or cancel jobs immediately on the **Logs › Jobs** tab.

**Runs missed while the application was stopped:** During an upgrade or an IIS restart, the application and its scheduler are stopped. A job whose run time passed during this period is, depending on its delay, run once late at startup or (if the delay exceeded twice the repeat interval) skipped to the next time. Catalog sync is not run late at startup; it syncs at its next time. If a job other than publishing ran, even if late, or if it is a job that runs at least once an hour, or if it is the catalog sync, this is not a warning: an information detail line **Job run passed while the application was stopped** (1359) is written and no action is needed. These cases remain the **Job run missed** (3353) warning:

* a missed publishing job,
* a job with a longer interval (for example a daily job or catalog sync, when the delay exceeds twice the repeat interval) being skipped without ever running,
* the scheduler running late while the application is running.

**If the catalog sync job is off,** the catalog does not update by itself: the **Catalog sync** card shows **Off** and the date of the last catalog update. While the job is off, if the catalog is older than 7 days, the warning event **3307** is written once a day. If a file imported with **settings transfer** turned the job off, the preview shows the warning that the catalog sync job will be turned off and event **3308** is written after the import; you can turn the job on again from this page.

## Service

The **Service** card shows the state of the Easy2Patch service:

| Item | Description |
|---|---|
| Status | **Running**, **Stopped** or **Unknown**; the service version next to it. |
| **Server** | Server the service runs on. |
| **Running since** | Last time the service was started. |
| **Last signal** | Last "I am alive" signal sent by the service. |
| **Running jobs** | Number of jobs running at the moment. |
| **Recently run jobs** | The most recently run jobs, their times and durations. |

If you have permission to change scheduling settings:

* **Start** — starts a stopped service ("Service started").
* **Stop** — stops the service. The confirmation window warns: "While the service is stopped, scheduled publishing and jobs do not run until it is started again."
* **Restart** — stops and starts the service: "The service will be stopped and started again; running jobs may be interrupted."

If the service is not installed on this server, or the web application has no permission to control the service, the warning "The service is not installed on this server, so it cannot be started or stopped here." appears and the buttons are hidden ([State of the Easy2Patch service](../sorun-giderme/servis-durumu.md)).

## Who can change it?

Administrator, Application Manager, Update Manager and Intune Manager can change the plans and the service; Read-Only can view them.
