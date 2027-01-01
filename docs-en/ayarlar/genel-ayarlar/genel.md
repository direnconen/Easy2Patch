# General

[Türkçe](../../../docs/ayarlar/genel-ayarlar/genel.md)

The **Settings › General Settings › General** page contains the download and timeout settings, the disk usage of the server and the buttons for exporting and importing settings. The number of login attempts, lock up time and session durations are on the **Login** page ([Login (Captcha / 2FA)](giris-ve-2fa.md)).

Root does not see this page ([Root account](../../arayuz/roller-ve-gorunurluk.md#root-account)).

![General settings and disk usage](../../../docs/.gitbook/assets/ayarlar-genel.png)

## Settings

| Field | Default | Limits | Description |
|---|---|---|---|
| **Download path** | First local disk on the server | Root of a local fixed disk (for example `D:\`) | The drive where installation files are downloaded and packages are prepared. Folders are created under the **Download** folder on this drive (for example `E:\Download`; the full path is shown below the field). Details: [Download folders](#download-folders). The drive must have enough free space. |
| **Download retry** | 2 times | 1–5 | If an installation file fails this many times in a row without any progress, the download stops and the publishing of that product ends with an error. Attempts that make progress are not counted; an interrupted download resumes where it stopped. |
| **Download file max time (min)** | 120 min | 1–360 | Total time allowed to download a single installation file, including attempts that resume. When the time is up, the downloaded part is kept and the next publish resumes from it. Increase it for slow connections and large packages. |
| **Download stall timeout (seconds)** | 120 s | 30–900 | Longest time to wait when no data at all arrives from the source. When the time is up, the connection is renewed and the download resumes. |
| **Schedule process timeout (hours)** | 6 hours | 4–12 | Longest time allowed for a whole publishing run (scheduled or manual). If it is exceeded, the run is stopped, so a hung publish does not block the next plans. |
| **Full publish check interval (hours)** | 6 hours | 0–168 | Scheduled publishing runs are skipped if nothing has changed since the previous run finished cleanly (catalog, plan, tracking, product customizations, settings). Even without changes, at least one full run is made at this interval; changes made directly in SCCM, WSUS or Intune are noticed this way too. **0 = nothing is skipped**; every scheduled run is a full run. Details: [Skipping unchanged runs](#skipping-unchanged-runs). |
| **Company name in report titles** | Empty (Easy2Patch is written) | at most 100 characters | The company name shown in report titles and descriptions (for example "Contoso 3rd-Party Update Analysis"); the report screen, exports, scheduled e-mail and search results show the same name. If left empty, **Easy2Patch** is written. It is **separate** from the **Company** value that filters WSUS / SCCM updates by publisher (default ARKSOFT) and does not change it; it is included in the configuration export together with the other fields of this page. |
| **Per process timeout (seconds)** | 900 s | 60–3600 | Longest time allowed to package and publish a single product. The file download and the upload to Intune do not count toward this time. If it is exceeded, the operation for that product is stopped and recorded as an error. |
| **Low disk space limit (GB)** | 10 GB | 1–1000 | When free space on the drive falls below this value, the **3602 Low disk space** event is written. It must be **greater than the disk full limit**. Details: [Disk space alerts](#disk-space-alerts). |
| **Disk full limit (GB)** | 2 GB | 1–500 | When free space on the drive falls below this value, the **7602 Disk full** (critical) event is written; download and publishing can fail. It must be **less than the low disk space limit**; otherwise saving is rejected. |
| **Temporary folder maximum (GB)** | 50 GB | 1–2000 | When the folder of downloaded installation files (`Download\Temporary`) exceeds this size, the **3603 Temp folder too large** event is written. |
| **Trusted SSL websites only** | On | — | When on, files are downloaded only from `https://` addresses whose certificate is valid and trusted. Turning it off reduces security; if you have to turn it off, check the vendor address that causes the problem. |

> [!NOTE]
> When you change the download drive, Easy2Patch checks the drive before saving: the value must be the root of a drive (for example `D:\`; a subfolder such as `D:\Folder` is not accepted), the drive must exist on the server and be ready, it must be a **local fixed disk** (it cannot be a network, removable or CD drive) and the application pool must be able to create the `<drive>\Download` folder and write to it. If the check fails, the setting is not saved and the reason is shown below the field. If write permission is missing, grant the service account of the Easy2Patch web application (the application pool identity) **Modify** permission on the `<drive>\Download` folder.

## Large files and interrupted connections

* If the connection drops, the download resumes where it stopped, not from the beginning. The downloaded part is kept in the publishing folder; it is used in the next attempt, in the next publishing run and after the server restarts. When the file is complete, it is verified against the catalog hash (SHA-1 / SHA-256); if it does not match, the file is deleted and downloaded from the beginning in the next attempt.
* If no data at all arrives from the source for the **Download stall timeout**, the connection is renewed.
* File download and Intune upload time do not count toward the **Per process timeout**; the ceiling is the **Schedule process timeout**.
* Half-finished downloads are kept for 7 days; when the product version is removed from the catalog, they are deleted with its folder.
* The proxy server / firewall must allow partial download requests (the HTTP `Range` header, `206 Partial Content` response). If it does not, the file is downloaded from the beginning on every attempt and the event log shows the warning that the source does not support resuming.
* On upgrade, the **Download file max time** is raised once so that it is at least as long as the **Per process timeout** (it is never shortened).

## Download folders

When `E:` is selected as the download drive, files are placed as follows:

| Folder | Contents | Cleanup |
|---|---|---|
| `E:\Download\Temporary\<package id>\` | Downloaded installation files of products and the package content prepared for SCCM / WSUS / Intune. It is a cache; it is not downloaded again when the same version is republished. | Folders of versions that are no longer in the catalog are deleted automatically after every successful catalog sync ([Maintenance](bakim.md)). |
| `E:\Download\Temporary\IntuneWin\` | Working folder used while preparing the Intune package (`.intunewin`). | Deleted after the package is uploaded to Intune (successfully or not). |
| `E:\Download\<upload id>\` | Installation files you uploaded for a custom application. They can be the only copy; **include them in your file backup**. | Half-finished uploads older than 24 hours are deleted automatically; completed uploads are not touched. |
| `E:\Download\Extract\`, `E:\Download\Deployment\Publish\` | Files extracted while the catalog is imported. | Deleted when the catalog job finishes. |

These do not use the selected drive: logs (`<site>\Logs`, [Logs](../../sorun-giderme/gunluk-dosyalari.md)), report exports and diagnostic packages (temporary folder of the application pool, short-lived) and the SCCM content share ([Application deployment (SCCM)](../dagitim-ayarlari/uygulama.md)).

## Skipping unchanged runs

The scheduled plan of each channel can run at short intervals (for example hourly). At the start of every run, Easy2Patch takes a short summary of the channel inputs: catalog version, products in the plan, product customizations, related settings and the tracking records on the target. If **all** of the following are true, the run does not start at all; no ticket is opened, the channel is not locked, the target is not touched, and on the **Logs › Jobs** tab the job appears as **skipped: no change**:

* the run started from the scheduled plan (publishes started **manually** and **Run the plan now** always run in full),
* the previous full run finished cleanly (no errors, timeouts, skipped or pending products, or pending synchronization in WSUS),
* the inputs and tracking records are the same as at the end of the previous run,
* the **Full publish check interval** has not expired.

Changes made by hand on the target system (SCCM, WSUS or Intune) are not reflected in the Easy2Patch database, so the summary does not change. For this reason, when the interval expires, a full run is made even if nothing has changed; objects deleted by hand on the target are noticed in this run and published again. Shortening the interval catches manual changes sooner, lengthening it puts less load on the server. If you enter **0**, skipping is turned off completely.

> [!NOTE]
> When the catalog, plan, product customization or a setting changes, the next scheduled run is a full run without waiting for the interval to expire.

## Disk usage

The **Disk usage** panel on the right side of the page shows the disk state of the server live:

* **Download drive:** Usage percentage, used / free / total space. It is shown in yellow above 75% full and in red above 90%, with the warning "Free space is getting low; consider cleaning temporary files".
* **Drives:** Free space and fill ratio of all drives on the server.
* **Easy2Patch folders:** Space taken per folder: **Uploaded files (custom applications)**, **Extracted packages**, **Deployment content**, **Publish packages**, **Downloaded setup files (cache)**, **Logs**; if Microsoft Store apps are used, **Store app content (cache)**, **Store app content (Windows temp folder)** if there is Store content in the Windows temporary folder (used when the temporary folder is not defined or cannot be reached), and **Store content share (SCCM source)** (this row is not shown if the share is not defined or cannot be reached). Each file is counted once: subfolders of a folder that are listed separately are not included in its total.
* Server name, operating system and uptime.

The **Clean temporary files** button opens the **Maintenance** page and takes you directly to the **Clear temporary directory** row; the row shows the folder, size and estimated gain of the data ([Maintenance](bakim.md#which-data-takes-how-much-space)). If disk information cannot be read, it reads "Disk information could not be read".

### Disk space alerts

Easy2Patch checks the download drive and the drive that holds the server's temporary folder (if different) every 15 minutes:

| Event | When |
|---|---|
| **3602 Low disk space** | Free space is below the **Low disk space limit** (default 10 GB). |
| **7602 Disk full** | Free space is below the **Disk full limit** (default 2 GB); download and publishing can fail. |
| **3603 Temp folder too large** | Downloaded installation files (`Download\Temporary`) exceeded the **Temporary folder maximum** (default 50 GB; measured at most once every 6 hours). |

You can change the three limits in the **Settings** table above; the check that produces the event, the event log, SIEM, e-mail and Teams use the same limit. The full limit must always be less than the low limit (the server does not save a contradictory value). The new value is applied at the next check, within 15 minutes at the latest. If a setting is empty or missing in an old record, the default values (10 / 2 / 50 GB) are used; the setting is included in the configuration export.

The event is written when the state changes; if the state continues, it is repeated at most once a day. The event states the drive and its role (download drive or temporary folder drive); if the temporary folder is on the download drive, the drive is monitored once. The events go to the event log and SIEM; with the ready-made "Disk space low" and "Disk full" alert rules (also **Temporary folder too large**, **Temporary folder could not be cleaned** and **Automatic cleanup done**) you can receive e-mail, Teams or in-app notifications ([Alert rules](../uyarilar/uyari-kurallari.md)).

## Sign-in notice

The **Sign-in notice** card below the disk panel shows the state, for you, of the **Needs attention** window that opens at sign-in. If you silenced it with "Don't show for 30 days", the end date and the **Show again** button are shown; the button removes the silencing and the window opens again at your next sign-in (if there is a condition). If it is not silenced, the card reads **On**. The card is shown only to the roles that receive the window (Administrator, Application Manager, Update Manager, Intune Manager). Details: [Sign-in notice](../../arayuz/giris-bilgi-ekrani.md).

## Exporting and importing settings

The **Export settings** and **Import settings** buttons at the bottom of the page write your settings to a file, or preview and apply a file taken from another server (or from Easy2Patch 3). The buttons are visible only to the **Administrator** role. Details: [Exporting and importing settings](../ayarlari-disa-ice-aktarma.md).
