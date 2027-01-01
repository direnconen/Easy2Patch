# Report catalog and scenarios

[Türkçe](../../docs/raporlar/rapor-katalogu.md)

The **Reports** menu opens with the **report catalog** page. The page has four sections from top to bottom.

## 1. What do you want to see?

In the box at the top, write what you are looking for as a sentence (for example "servers waiting for a restart"). The suitable report opens with its filters applied; as you type, the catalog below narrows too and the number of matching reports is shown. Details: [Natural language search](dogal-dil-arama.md).

If you have permission for scheduled reports, the **Scheduled reports** button and the number of defined schedules are to the right of the box ([Scheduled reports](zamanlanmis-raporlar.md)).

## 2. What do you want to do? (scenarios)

Scenarios show which reports to use, and in which order, to answer a common question. Each scenario card lists the reports step by step; under each step is written why that report is used in this scenario. When you click a step, the report opens and the scenario strip appears at the top of the page: the reports of the scenario open in order, and each step carries the choices of the previous one.

| Scenario | What it answers |
|---|---|
| **Why is a computer not compliant?** | Which updates of a computer are missing or failed, why, and what needs to be done (SCCM and WSUS). |
| **Weekly missing-update meeting** | Priority, root cause and action list of computers with missing updates; new problems this week, error codes and pending restarts. |
| **Where are the 3rd-party updates?** | Catalog, deployment and machine status of third-party updates. |
| **Executive summary** | General, Microsoft and third-party compliance, risk and trend — on one page. |
| **State of Microsoft updates** | Compliance, missing items and severities of deployed and not deployed Microsoft updates. |
| **How is a deployment / SUG doing?** | Status, errors and target machines of software update deployments and update groups. |
| **Client and infrastructure health** | SCCM client health, scan, content distribution; WSUS synchronization, reporting and cleanup. |
| **Inventory and asset management** | Hardware, software, operating system and asset information. |

## 3. Recently run

The reports you last opened in this browser are listed as buttons; you can open them again with one click.

## 4. Report catalog

Reports are split into columns by **source** (SCCM, WSUS, Intune and, for the combined view, **Easy2Patch**), and into **groups** in each column: **Executive**, **3rd Party**, **Compliance**, **Operations**, **Inventory** and **Drill-down**. Hover over a report to see its description. Some reports have a mark next to their name; hover over the mark to see its meaning (for example **Virtual compliance**: the result is calculated by comparing the Easy2Patch catalog with the SCCM inventory, even if the update has not been published yet).

### SCCM reports

| Group | Reports |
|---|---|
| **Executive** | Patch Management – Executive Overview · Patch Risk Scorecard |
| **3rd Party** | 3rd-Party Update Analysis · 3rd-Party Version Coverage · Easy2Patch Virtual Compliance · Applications Not in Catalog · Easy2Patch – Updates to Send |
| **Compliance** | Patch Compliance · Microsoft (non-3rd-party) Update Compliance · Missing Updates by Severity · Software Update Group (SUG) Compliance · Software Update Deployment Status · Weekly Missing Update Action List · Computer Update Summary |
| **Operations** | Application Deployment Status · Client Health and Activity · Content Distribution (Distribution Point) · Update Install Activity · Maintenance Windows · Pending Restarts · Software Update Scan Status · Superseded / Expired Update Hygiene · Update Install Failures and Error Codes · Products That Could Not Be Uninstalled Silently |
| **Inventory** | SCCM Inventory · Asset Inventory · Disk Space · Hardware Inventory · OS & Build Distribution · Software Inventory · Users and Devices |

### Applications not in the catalog (SCCM)

Lists, per application, the installs that are seen in the SCCM inventory and do not count toward the third-party patch compliance rate. It opens when you click the **Not in catalog** number on the dashboard; the list comes from the same calculation as that number. The report is in the 3rd Party group (report ID `sccm-3rdparty-not-in-catalog`).

* **Columns:** Application, Publisher, Publisher type, Reason (**Not in the catalog**, **Version line not in catalog** or **Version not comparable**), Catalog product, Devices, Version count, Lowest version, Highest version, Versions.
* **Filters:** Publisher type, Reason, Minimum devices, Application name.
* **Chart:** Installs not in the catalog by reason (the total of installs matching the filters, by reason).
* The list is not cut at the first 30 or first 5,000 rows (up to 100,000 rows); it can be exported to Excel in full ([Exporting](disa-aktarma.md)).
* **Data freshness:** The list is calculated at the same time as the Current / Outdated / Not in catalog numbers on the dashboard: when the inventory snapshot is refreshed, both are updated together. The **Last computed** time is shown at the top of the report; **Refresh** in the report reads the list again, it does not recalculate.

### Products that could not be uninstalled silently (SCCM and Intune)

Lists the applications whose uninstall ends with code **19301–19304** with the Easy2Patch installer; it shows which products need an uninstall template. The SCCM report is in the Operations group (`sccm-silent-uninstall-failures`), and the Intune report is next to the application reports (`intune-silent-uninstall-failures`). For the meaning and fix of the codes, see [Removal does not complete](../sorun-giderme/yayin-basarisiz.md#removal-does-not-complete) and [Uninstall command template](../yazilim-yonetimi/ozel-ayarlar.md#uninstall-command-template).

* **Columns:** Application, Version, Devices, device count by code (**Waited for input (19301)**, **Entry remained (19302)**, **Timed out (19303)**, **Template unresolved (19304)**), Last error, Uninstaller family, Catalog switch.
* **Catalog switch:** what the server sent to the device in the last publish: **Sent** (the family's single silent uninstall switch was sent), **Off in product setting**, **No family recognised** (give the uninstall command with a template), **Unknown (older publish)** (the application was published before this information was kept; it is filled at the next publish), **Not published by Easy2Patch**. Whether the device actually used the switch, and whether the uninstaller type conflicts with the catalog, is written only in the installer log on the device ([Log files](../sorun-giderme/gunluk-dosyalari.md)).
* **Chart:** Devices by code.
* **Filters:** Application name, Catalog switch, device scope.
* In SCCM, if the Easy2Patch database cannot be read, the rows are still listed; Catalog switch shows **Easy2Patch database not readable**.

### WSUS reports

| Group | Reports |
|---|---|
| **Executive** | Executive Overview (WSUS) |
| **3rd Party** | 3rd-Party Update Analysis (WSUS) |
| **Compliance** | Patch Compliance (WSUS) · Microsoft Update Compliance (WSUS) · Needed Updates by Classification · Group Compliance · Weekly Missing Update Action List (WSUS) · Computer Update Summary |
| **Operations** | WSUS Cleanup Candidates · Content and Storage · Update Install Activity (WSUS) · Install Failures and HRESULT Analysis · Non-Reporting / Stale Computers · Synchronization History |
| **Inventory** | WSUS Inventory · Asset Inventory (WSUS) · Hardware Inventory (WSUS) · OS & Agent Distribution · Software Inventory (WSUS) |

### Intune reports

Intune reports are not live queries; they run on the **Intune report data** (a snapshot read from Intune and saved in Easy2Patch); for this reason the Intune column is listed only if there is a snapshot. Intune has no database connection; if there is no Intune column, a note in the catalog says why:

| Note | Meaning | What to do |
|---|---|---|
| **The Intune connection is not set** | The Intune connection settings (Tenant ID, Client ID, client secret) are missing. | Go to the Settings › Connection › Intune page with the **Open Intune connection settings** link and complete the connection. |
| **Intune report data sync is off** | The connection is ready, but reading report data has been turned off (it is on by default). | Go to the **Report data** section on the Intune page with the **Open report data settings** link, turn the sync on and save. |
| **Intune data has not been synchronized yet** | Sync is on, but no snapshot exists yet (the first sync is running, failed or has not run yet). If the last sync failed, the error text is in the note. | Start it right away with the **Sync now** button (if you have permission); when it finishes, the reports are listed by themselves. |

If you do not have permission to open the connection, the note only states the reason. In the header of every Intune report, the **Intune data: <time>** line shows the time of the snapshot; if you have permission, **Sync now** is next to it ([Viewing reports](rapor-goruntuleme.md)). Connection and sync settings: [Intune connection settings](../ayarlar/baglanti-ayarlari/intune.md#report-data-sync).

### Intune – 3rd-party vulnerabilities

The open CVE, KEV and CVSS state of 3rd-party software on Intune devices is shown in two reports (3rd Party group and Drill-down reports). These two reports are new reports that have no counterpart from another source in Intune report data.

| Report | What it shows |
|---|---|
| **Intune – 3rd-Party Vulnerabilities** | Severity (CVSS) and product distribution, CVE state (has open CVE, clean, not evaluated), KEV vulnerabilities past the CISA due date, the list of open CVEs, product versions, device and install lists; each CVE ID opens the devices of that CVE. |
| **Intune – CVE – Devices** | Devices on which the selected CVE is open: product, version on the device, the version that fixes the vulnerability, update impact and last sync. |

* **Data:** The product on the device is detected software linked to a catalog package by the matcher the dashboard uses; the CVE result is the installed version evaluation on the CVE pages for that package and version (the same data as the dashboard security card and score). KEV information is read from the local CISA KEV list.
* **Not evaluated is never counted as clean:** installs with no evaluation answer, whose product is not found in the source or whose version cannot be read are shown separately.
* **Counts:** an install is one package and version on a device; in each count a device is counted once. Because the dashboard counts the SCCM and Intune inventories together, if Intune is not the only inventory source, the number on the dashboard is larger than in this report.
* **Required:** report viewing permission, an Intune license, Intune report data (snapshot) and the CVE evaluation job (cve.evaluate) having run at least once. For the KEV columns and periods the KEV list must have been downloaded; if the list is older than 7 days the screens hide the KEV information, while this report shows the last copy of the list as it is and states the last change time of the copy.

### Computer Update Summary

The **Compliance** group has a separate **Computer Update Summary** report for SCCM and WSUS. Each machine is one row, and four groups are counted: **installed in period**, **failed in period**, **required now** and **pending restart**. Opening a row shows the updates of that machine (with date and error code for failed ones).

* **Period:** The default is **last month**. The installed and failed counts are events in this period; the required and restart counts are independent of the period and are the current state.
* **Indicators:** Machines with problems, failed in period, pending restart, required now and installed in period; clicking a box narrows the list to those machines. The chart shows the update rows split into four groups by classification.
* **Excel / CSV:** Next to the machine table comes a flat sheet in which every row is one machine and one update.
* **Scheduling:** For weekly or monthly sending, the period can be **last week**, **last month** or **last quarter**; if the summary in the e-mail body is on, the table lists the 20 machines with the most problems ([Scheduled reports](zamanlanmis-raporlar.md)).

The numbers use the same definitions as in the Patch Compliance and Update Install Activity reports ([Common definitions](ortak-tanimlar.md)).

### Summary reports and linked detail reports

Large multi-tab inventory and record pages are split into a short summary report and linked detail reports. The summary report has the basic numbers and links to the related detail reports; the content in the tabs has been moved to the new reports without change.

| Summary report | Linked detail reports |
|---|---|
| **SCCM Inventory** | SCCM Site and Infrastructure · SCCM Collection, Application and Update Objects · SCCM Client and User Inventory |
| **WSUS Inventory** | WSUS Server and Infrastructure · WSUS Computer and Update Inventory |
| **Intune Inventory** | Intune Device, Policy and App Inventory · Intune Identity, Enrollment and Role Inventory |
| **Intune Enrollment Summary** (formerly Enrollment and Autopilot) | Windows Autopilot · Intune Enrollment Coverage |

The addresses and schedules of the old reports stay valid. The Synchronization tab of WSUS Inventory became a link to the **Synchronization History** report, which has the same content.

### Drill-down reports

The reports in the **Drill-down** group (for example **Computer Details**, **Devices**, **Collection Summary**, **Update Details**, **Update Status – Machines**, **Deployment – Machines**, **Computer – Missing Updates and Reasons**, **Easy2Patch Product – Machines**) usually open with the relevant filters when you click a number or row in another report. You can also open them directly from the catalog; in that case you choose the filters yourself.

> [!NOTE]
> The list of reports in your organization may differ according to your license and connected data sources. The "Report catalog · N" heading at the bottom of the page shows the number of reports you can see.
