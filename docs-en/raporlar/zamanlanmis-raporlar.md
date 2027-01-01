# Scheduled reports

[Türkçe](../../docs/raporlar/zamanlanmis-raporlar.md)

You can run a report automatically at intervals and send it by e-mail and / or Teams. For each report you can create several plans with different parameters and schedules. Creating a scheduled report requires the **Report Operator** or **Administrator** role.

![Scheduled reports page](../../docs/.gitbook/assets/raporlar-zamanlanmis.png)

## Prerequisites

* For sending by e-mail, at least one e-mail server must be defined on the **Settings › Alerts › Notification Channels** page; if none is defined, the warning "Email sending is not configured." is shown.
* For sending by Teams, a Teams webhook must be defined on the same page.
* The e-mail server, Teams webhook and recipient group lists in the delivery options are read with the **report scheduling** (`reports.schedule`) permission; permission to view notification settings is not needed (for example **Report Operator**). The lists contain only names, the server name and the default mark; passwords and webhook addresses are not shown.
* You can define the recipient lists (recipient groups) in advance on the same page ([Notification channels](../ayarlar/uyarilar/bildirim-kanallari.md)).
* For the address used by report links (**open** and attachment download) and what to do if they do not open, see the [Which address notification links use](../ayarlar/uyarilar/bildirim-kanallari.md#which-address-notification-links-use) section.

## Scheduled reports page

You reach the page from the **Scheduled reports** button in the **Reports** catalog or from the command palette. The list shows each plan's name, report, whether it is enabled, its recurrence, **Next run**, **Last run** and run count. Row actions:

| Action | Effect |
|---|---|
| **Run now** | Runs the plan right away without waiting; the result is written to the run history. |
| **Edit** | Opens the plan wizard. |
| **Copy** | Creates a copy of the plan. |
| **Delete** | Deletes the plan. Run history and produced files are kept until the retention period ends. |
| **Run history** | Shows the runs of the plan, their statuses and delivery results. |

If the scheduler service is off, the page shows the warning "The scheduler service is off: due reports are not started ('Run now' can be used)."

## Creating a new schedule

You can start in two ways:

* **New schedule** on the **Scheduled reports** page, **or**
* **Schedule** on a report page — the report and the current filters on the page are copied into the plan.

The wizard has four steps.

### 1. Report and parameters

| Field | Description |
|---|---|
| **Plan name** | The name shown in the list and in the e-mail subject (for example "Weekly executive summary – Monday"). Required. |
| **Report** | The report to run. It cannot be changed if opened from a report page. |
| **Description** | Optional note. |
| **Parameters** | The filters the report runs with each time. Parameters left empty run with the report's default value. |

For date parameters, a **relative period** is recommended: **Last N days**, **Today**, **Yesterday**, **This week**, **Last week**, **This month**, **Last month**, **Last quarter** (the previous full calendar quarter), **This year**, **Last year** or **Report default**. A relative period is calculated at run time; the "today's equivalent" next to it shows which dates it corresponds to today. **Fixed dates** report the same period on every run.

### 2. Schedule

| Field | Description |
|---|---|
| **Repeat** | **Hourly**, **Daily**, **Weekly** or **Monthly**. |
| Hourly interval | "Every … hours". |
| **Weekdays** | The days in a weekly plan; **Weekdays** selects the working days with one click. If no day is selected, today's weekday is used. |
| **Day of month** / **Day of week** | How the day is chosen in a monthly plan: **Day of month** runs on a certain date of the month, **Day of week** on a certain weekday of the month (for example the third Wednesday). |
| **Day of month** | The day in a monthly plan. 31 is the last day of every month; 29 and 30 do not run in months without that day. |
| **Occurrence** and **Day** | When **Day of week** is selected, which occurrence in the month (**First**, **Second**, **Third**, **Fourth** or **Last**) of which day (Monday … Sunday) it runs. **Last** is the last occurrence of that day in the month; whether the month has four or five of that day, the last one is chosen. |
| **Day shift** | Optional, 0–30 days. Moves the run this many days after the chosen day; 0 is the chosen day itself. If the shift goes past the end of the month, the run moves into the next month. |
| **Time** | Run time; entered in your local time zone. |

Under the step, a summary of the plan and the **next N run** times are shown. Example summaries with **Day of week**:

* "Every month on the 3rd Wednesday at 03:00" — **Occurrence** Third, **Day** Wednesday.
* "Every month on the last Friday at 22:00" — **Occurrence** Last, **Day** Friday; if the month has five Fridays, it runs on the fifth.
* "Every month 1 day after the 2nd Tuesday at 03:00" — **Occurrence** Second, **Day** Tuesday, **Day shift** 1. Microsoft releases monthly security updates on the second Tuesday of every month; with this setting the report arrives the day after the updates are released.

### 3. Delivery

| Field | Description |
|---|---|
| **Channels** | **Email**, **Teams (webhook)** or both. At least one channel must be selected. |
| **Email server** | If left empty, the default server is used. |
| **Recipient groups** | Recipient lists defined on the **Notification channels** page. |
| **To (extra addresses)**, **Cc**, **Bcc** | Direct addresses; added with Enter, comma or semicolon. If allowed domains are defined, mail can be sent only to these domains. |
| **Teams webhooks** | The Teams channels to which the report summary is sent. |
| **Attachment type** | **PDF**, **Excel (.xlsx)**, **CSV** or **Summary in the message body (no attachment)**. |
| **Report summary in the message body** | When on, the parameters, indicator values, first rows of the main table and a link to the live report are written into the e-mail body. In the **Computer Update Summary** (SCCM / WSUS) reports, the **top 20 computers with the most problems** are listed instead of the main table (descending by failed in period, required now and restart count); the attachments do not change. |
| **When the size limit is exceeded** | **One zip file, links when it still does not fit** or **Download links only**. If the attachment exceeds the allowed size it is compressed; if it still exceeds, a download link is sent. |
| **Subject** and **Message** | Placeholders are added when clicked: `{ReportTitle}`, `{RunTime}`, `{RunDate}`, `{StartDate}`, `{EndDate}`, `{ScheduleName}`, `{Total}`, `{ReportUrl}`. Default subject: `{ReportTitle} – {RunTime}`. |
| **Send condition** | **Always send**, **Only when there is data** (no message is sent if the report's first table is empty) or **When a KPI condition is met** (for example "Failed > 0" — an alert message only when there are errors). If the condition is not met, the report still runs and is written to the history as "Condition not met". |

### 4. Summary and save

The summary of the plan is shown. While **Enable plan** is off, the plan is stored but does not run. When you save, the message "Schedule created" is shown.

## Run history

For each run, the status, trigger, attempt count and delivery result are kept:

| Status | Meaning |
|---|---|
| **Running** | The report is being prepared. |
| **Success** | The report was produced and sent ("e-mail sent", "Teams message sent"). |
| **Completed with warnings** | The report was sent but some parts could not be added. |
| **Condition not met** | No message was sent because the send condition was not met. |
| **Failed** | The report could not be produced or sent; the details are on the row. |

The trigger can be **Scheduled**, **Started manually** or **Missed run** (a run missed while the server was off was made later). Scheduled runs always read current data from the database and are retried on error.

## Existing schedules after an update

When an update changes report defaults or the meaning of an option ([Common definitions](ortak-tanimlar.md)), your existing schedules **keep running with the scope they were created with**; the numbers you send do not change silently. At application startup (and after settings are imported), Easy2Patch writes the previous default into the schedule as an explicit value if that parameter is empty in the schedule. The values you chose are not touched. New schedules use the new definition.

Values you may see in the schedule editor:

| Report | Value shown in the schedule | Meaning |
|---|---|---|
| Machine Compliance List | Machine status = "Nothing missing (unknown state included)" | All machines with no missing update (the old "Compliant") |
| WSUS Cleanup Candidates | Candidate type = "Not needed on any computer (new ones included, all)" | Including those that arrived in the last 90 days (the old "Not needed") |
| SCCM compliance reports, Machine list, WSUS cleanup | A column ending with **(previous definition)** in the **Send condition** KPI | The column calculated with the old formula; your condition keeps working unchanged |
| Patch Risk Scorecard | Old score model | Old score formula and levels |
| Disk encryption (Intune) | Old readiness definition | macOS devices are counted with the old readiness value |
| WSUS: installed update products and 3rd-party versions | E-mail subject and file name with the old title ("Software Inventory (WSUS)") | Your mail rules that work on the subject are not broken |

**To move to the new definition**, open the schedule, choose the value of the related filter (for example the new default option) and save. Hidden definition parameters (score model, readiness definition) are not shown in the editor; for these, create the schedule again.

### Schedule backups

A copy of the schedules is taken **before** the old values are written:

* **Folder:** `App_Data\Reporting\Backups` under the content root of the web application.
* **Requirement:** The IIS application pool identity (`IIS AppPool\<pool name>`) must have **Modify** permission on this folder: to create the folder, write files and delete old copies ([Requirements and permissions](../kurulum/gereksinimler-ve-izinler.md#2-folders-and-files)). If Modify permission on `App_Data` has been given to the pool identity, this folder is covered too.
* **Retention:** the newest 10 copies are kept for each backup type; older ones are deleted when a new copy is taken.
* **Privacy:** the backups contain the schedules as they are; **recipient e-mail addresses are in clear text**. Keep the folder where only administrators can read it. The folder delivery password stays encrypted.
* **Reverting:** to return a schedule to its old state, contact the support team ([support@easy2patch.com](mailto:support@easy2patch.com)).

If a backup cannot be taken, no schedule is changed; the schedules still run with the previous scope.

| Event | Level | Meaning |
|---|---|---|
| **1367** | Information | Reports how many schedules were given which value, and the path of the backup file. |
| **3367** | Warning | Writing could not be done; follow the reason and the step to take in the message (usually write permission on the backup folder). The migration is retried at the next startup. |

> [!NOTE]
> Scheduled reports can be exported together with the settings (**Export settings › Scheduled reports** section). Teams webhook addresses are written to the file only when secrets are included.
