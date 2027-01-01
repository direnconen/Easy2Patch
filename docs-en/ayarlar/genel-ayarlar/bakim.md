# Maintenance

[Türkçe](../../../docs/ayarlar/genel-ayarlar/bakim.md)

The **Settings › General Settings › Maintenance** page contains maintenance operations that run with one click and the database schema panel. Each operation asks for confirmation before it runs: "“…” will run now. Continue?" When the operation finishes, its result is shown as a notification and written to the logs. **Clear temporary directory** is a background job that can take time; its progress is shown in the row (see below).

![Maintenance operations](../../../docs/.gitbook/assets/ayarlar-bakim.png)

## Maintenance operations

| Operation | What it does | When to use it |
|---|---|---|
| **Unlock publish jobs** | Stops the running publish; the channel lock is removed when the publish stops. If there is a half-finished operation on the target (for example creating an application in SCCM) or a step that is not safe to interrupt (a deployment, a ring cycle), the lock is kept until it finishes; channels whose lock is kept are also reported on the result screen. The lock of a publish that does not respond is removed after a short wait. The publishing of Store apps stops too: the app being published at that moment finishes, and those that have not had their turn are marked as stopped ([Store apps](../../yazilim-yonetimi/store-uygulamalari.md#publish-progress)); channels whose Store publish was stopped are also reported on the result screen. | If the lock banner of a channel does not progress for a long time ([Publish stays locked](../../sorun-giderme/yayin-kilitli.md)). |
| **Clear cache** | Clears data held in memory (license check, dashboard data and so on). | If a setting or license change does not seem to be reflected on screen. |
| **Clear temporary directory** | Deletes product folders that were downloaded but are no longer in the catalog, half-finished download leftovers older than 24 hours and the temporary packaging folder (`Download\Temporary`); it does not touch the files of a running publish. Files of current versions remain. It also deletes content folders of Microsoft Store apps that are no longer used (see [Store content folders](#store-content-folders)). It also runs automatically after every successful catalog sync (see below). | When disk space runs low. It cannot be run while publishing is in progress. |
| **Clean legacy Defender tracking data** | Empties the tracking table (records of scanned products) left behind by the removed Defender scan. It does not touch the exclusion list of the CVE rule. | To clean old tracking records. |
| **Clean publish and detail logs** | Cleans the log records of published applications. | To clean old publish logs. |
| **Clean deleted custom product files** | Permanently deletes records and files that were defined as custom products and then deleted. | To remove the files of deleted custom applications from disk. |
| **Validate database schema** | Checks the schema version, pending upgrades and inconsistencies. | After an upgrade, or when you suspect a database error. |

### Which data takes how much space

The rows of operations that delete files show the following information before you run them (the values are the same as in the **Disk usage** panel on the **General** page):

| Field | Meaning |
|---|---|
| **Data** | The data the operation frees; the same as the folder name in Disk usage. |
| **Folder** | Full path of the folder where the data is stored on the server. |
| **Current size** | The space the folder takes right now. |
| **Estimated gain** | The server calculates the **exact size** of the part that the operation would delete if run now, with the same selection rule as the cleanup (without deleting anything), and shows it as a plain value. **…** is shown while it is calculating. If the server does not send this value (older version) or cannot calculate it (for example the folder could not be read; in that case 0 does not mean "empty"), an approximate value is shown: **~X** means the whole folder is emptied; **up to X** means the operation deletes only part of the folder, and the real gain is equal to or less than X. |
| **Freed space** | During the operation, the server measures the folders before deleting them and reports the total size of those actually deleted; the screen shows this value. If a folder could not be deleted completely (for example a file is in use), the value covers only what was actually deleted, so it can be lower than expected. If the server does not send a value (older version), the folder is measured again after the operation succeeds and the difference between the sizes before and after is shown. |

| Operation | Data (folder) | Estimated gain |
|---|---|---|
| **Clear temporary directory** | Downloaded installation files (cache) — `Download\Temporary` | total size of product folders that are no longer in the catalog, old half-finished download leftovers and the packaging folder; if there are Store content folders to delete, the row also reads **Store content folders: N folders, size** and it is included in the gain |
| **Clean deleted custom product files** | Uploaded files (custom applications) — `Download` | total size of the upload folders of deleted custom products (not used by another product) |

The other operations (publish locks, cache, Defender tracking data, schema check) do not free a disk folder; this information is not shown for them. If folder sizes cannot be read (for example you do not have permission to view **General Settings**), the operations are listed without this information.

The **Clean temporary files** button of the **Disk usage** panel on the **General** page opens this page scrolled to the **Clear temporary directory** row; the row is highlighted briefly and receives focus.

Operations that your license does not cover are not listed: **Clean legacy Defender tracking data** is listed only with Defender coverage (Enterprise / Demo), and **Clean deleted custom product files** only with SCCM or Intune coverage (Advanced and above). The server applies the same rule. Without a valid license, the Maintenance page does not open.

**Clean deleted custom product files** cannot be undone; you confirm it with the red button in the confirmation window.

### Temporary directory cleanup: progress and result

**Clear temporary directory** returns immediately after you confirm, and the cleanup continues in the background on the server. While the job runs, the row shows a progress bar and **processed/total · freed space** (for example `4/10 · 20.0 MB`); the button is locked. If the total is not yet known, the bar is indeterminate (moving). The running job is visible even if you refresh the page or open it from somewhere else. A second cleanup cannot be started at the same time; if you try to start one while it runs, the running job is followed. If a publish is running, the cleanup does not start and a warning says so; run it again after the publish finishes.

When the job finishes, the result is reported with a notification:

| Result | Notification | Meaning |
|---|---|---|
| Completed | **N folders deleted, X MB freed** | Everything there was to clean has been deleted. |
| Partial | **N folders deleted (X MB); M items skipped because they are in use, run it again after publishing finishes** (warning) | Locked or in-use items were skipped; the others were deleted. Run it again after the publish finishes. |
| Nothing to delete | **No temporary files to delete** (information) | Nothing was deleted because there was nothing to delete. |
| Empty catalog | **Nothing was deleted because the catalog could not be read; try again after the catalog sync** (warning) | Because it is unknown which folders are in the catalog, nothing is deleted, for safety. |
| Failed | Error notification and the server's reason | The cleanup could not be completed; read the reason, correct it and run it again. |

After the result, the estimated gain and folder size are read again; the **Freed space** row shows the amount that the server actually deleted.

### Store content folders

**Clear temporary directory** (manual and automatic) also cleans the content folders of Microsoft Store apps. Each version has its own folder; its name is the package ID in the catalog. Folders with other names and links are not touched.

* **Locally** (`Download\Temporary\StoreContent` and the fallback location in the server's temporary folder): The folder of a package uploaded to Intune is only a cache. The folder of a product in the catalog is deleted if its line is not publishing and it has not been written to for 7 days. The folder of a product removed from the catalog is deleted after 1 day.
* **On the SCCM content share** (only the `StoreApps` folder of this installation): The folder is the content source of an SCCM application. It is therefore deleted only when these three conditions are all met: no deployment type in SCCM points to the folder as its content source, its line is not publishing, and the folder has not been written to in the last 24 hours. SCCM is read at the time of cleanup; if it cannot be read, nothing is deleted on the share. The folder of another Easy2Patch installation is not touched. Products removed from the catalog and apps removed from the target follow the same rule; when **Remove from target** finishes, folders that are no longer a source are deleted immediately.
* **Requirements:** For the share, the SCCM [database](../baglanti-ayarlari/veritabani.md) connection and permission to read the `v_ConfigurationItems` view (the same permission as SCCM state reconciliation); permission to delete from the share for the identity that Easy2Patch runs as. There is no new connection or setting.
* **Disk usage:** The panel on the **General** page shows these folders in the **Store app content (cache)**, **Store app content (Windows temp folder)** and **Store content share (SCCM source)** rows ([General](genel.md#disk-usage)).

### Automatic cleanup

After every successful catalog sync (scheduled or manual), Easy2Patch does the following on its own:

* Deletes the downloaded installation files of versions that are no longer in the catalog (replaced by a newer one or removed from the catalog). It does not touch folders written to in the last 24 hours.
* Deletes half-finished download files older than 24 hours in the remaining folders (`*.part`; they can be left behind when a download is interrupted).
* Deletes half-finished custom application uploads that are older than 24 hours and not used in any record. It does not touch completed uploads.

If a publish or catalog write is running in a channel, the cleanup is skipped in that sync. It is also skipped while a manually started maintenance operation (for example **Clear temporary directory**) is running. The reason is written to the job result (**Logs › Jobs**); the cleanup is tried again at the next successful sync. The result is written to the event log with event **1603**; if there are folders that could not be deleted, **5603** is written.

> [!WARNING]
> **Unlock publish jobs** also stops a publish that is really running. First check in the lock banner on the channel page whether the progress and the elapsed time change. Details: [Publish stays locked](../../sorun-giderme/yayin-kilitli.md).

## Database schema

The bottom part of the page shows the schema state of the Easy2Patch database:

| Field | Meaning |
|---|---|
| **Schema version** | The last applied schema upgrade. |
| **Pending upgrades** | Upgrades not yet applied; normally "No issues". |
| **Inconsistencies** | Number of problems found. If there are problems, they are listed in the **Type**, **Object** and **Details** columns. |

Inconsistency types: **No history**, **Pending update**, **Unknown update**, **Legacy step pending**, **Missing table**, **Missing column**, **Missing index**, **Error**. Missing tables, columns and indexes are added and repaired at the next start of the application; if the problem continues, contact the support team ([Database creation and upgrade](../../kurulum/veritabani.md)).

**Refresh** reloads the panel.
