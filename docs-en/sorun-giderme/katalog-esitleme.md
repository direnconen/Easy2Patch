# Catalog sync problems

[Türkçe](../../docs/sorun-giderme/katalog-esitleme.md)

The Easy2Patch catalog is synced by the **Catalog sync** task of the Easy2Patch service, by default **every day at 03:00** (you change it on the **Catalog sync** card of the **Settings › Schedule** page). The Store apps catalog is also downloaded in the same sync ([Store apps](../yazilim-yonetimi/store-uygulamalari.md#store-catalog)). The new versions that are synced appear in the product lists, and the plans publish these versions at their next run.

## Seeing the catalog status

The **Catalog status** section of the **About** page shows the time of the last sync, the sync mode and whether the catalog is up to date ([About](../arayuz/hakkinda.md)). If the **Catalog** line in the **Components** list shows **Outdated** or **New version available**, the local catalog is behind the online version.

## Syncing immediately

* **About › Sync now** (changes only) or **Full sync** (downloads from scratch),
* **Sync catalog now** on the **Settings › Schedule › Catalog sync** card,
* the **Sync catalog** action in the command palette.

If a sync is already running, it says "Catalog sync is already running."; wait for it to finish. A manually started sync and a scheduled sync never run on top of each other.

## The package is not downloaded when the catalog is up to date

In package mode (the catalog downloaded from the catalog service), the sync first asks the catalog service for the published catalog version. If the installed catalog is the same version, was obtained with the same license type and the package was compared with the installed package in the last 24 hours, the catalog package is not downloaded: the "Catalog up to date" (1004) event is written and the sync ends within a few seconds.

* If the version differs (a new version or a rolled-back version), the package is downloaded and imported.
* Even if the version is the same, the package is downloaded and compared with the installed package at least once every 24 hours. A catalog republished with the same version number (for example corrected content) therefore arrives within one day at the latest; if the package is the same, only the comparison is done and the catalog is not imported again.
* If your license type changed, the package is downloaded even if the version is the same; the catalog content of each license type is different.
* The first sync after you upgrade Easy2Patch, after the license type changes and after you return from database mode to package mode downloads the package once; this sync can take a few minutes.
* If the version query does not answer (for example the proxy blocked it), the sync does not stop: the package is downloaded and compared with the installed package; the query error is written as "Optional catalog step skipped" (1061, step `online-version`).
* **Full sync** (**About** page) always downloads the package, even if the version is the same, and imports the catalog from scratch. Use it if you suspect the catalog is damaged ([About](../arayuz/hakkinda.md)).

The query and download use the proxy setting of the application ([Proxy](../ayarlar/genel-ayarlar/proxy.md)).

## Sync progress

The **Catalog sync** card on the **Settings › Schedule** page shows the percentage and the current step while the sync runs (for example "Synchronising catalog · 38% · Reading the update package sizes"). In package mode the steps are as follows:

| Step | Description |
|---|---|
| Checking the online version | The published version is asked; if the catalog is up to date, the sync ends here. |
| Downloading the catalog package | The package is downloaded from the catalog service ("Catalog package retrieved", 1020). |
| Extracting the catalog package | The zip and cab package is extracted ("Catalog package extracted", 1021). |
| Importing the Defender data | The Defender CVE data is written. |
| Reading the update package sizes | Usually the longest step; sizes are asked only for products whose size changed, the size of unchanged products is taken from the previous catalog. |
| Importing the product maps, product trees, catalog files, application list, process conflicts | The catalog tables are written. |
| Linking the CVE data to the product tree | CVE records are linked to products. |
| Saving the changes | The steps from product maps to the CVE link are saved at once; if one of these steps fails, the previous product catalog stays in use. |
| Importing the superseded versions | The lists of superseded versions of products are written. |

Each step of the import is written to the log as the "Catalog import step completed" (1022) event with its duration and row count (ten steps). If the sync takes long, you can see from these events which step takes long. A sync that starts while a publish is running shows "Waiting for the running publish to finish" on the card.

## Catalog sync and publishing wait for each other

Catalog sync rewrites the catalog data; so that a publish running at the same time does not read half-written product information, the two wait for each other:

* **The sync waits for the publish.** While a publish is running on any channel (SCCM, WSUS, Intune), a scheduled sync does not start; it looks again every 30 seconds and writes the "Catalog sync waits for publishing to finish" (1005) event. If the publish does not finish within 30 minutes, the sync starts anyway so that the catalog does not fall behind, and the "Catalog sync started while publishing" (3003) warning is written.
* **A manual sync waits too.** If **Sync now** or **Full sync** is requested while a publish is running, the request is accepted and the message "A publish is running; the sync will start when it finishes." is shown; the sync starts by itself when the publish ends.
* **The publish waits for the sync.** A publish started while the sync is writing the catalog data shows the **Waiting for the catalog sync to finish** step in the publish window and waits at most 5 minutes; as soon as the sync ends, the publish starts ("Publishing waited for the catalog sync", 1119). If 5 minutes pass, the publish starts anyway ("Publishing started during the catalog sync", 3115).

The waiting also applies between the web application and the separate Easy2Patch service (the state is kept in the database). While a publish is running, heavy background tasks (environment score, product statistics, report cache warm-up and so on) are also held for at most 2 hours; the **Schedule** page does not count them as delayed.

If the Easy2Patch service is not running, a request from the **Schedule** page is queued with the message "Catalog synchronisation queued; it runs once the service is running.". **About › Sync now** instead runs the sync once inside the web application and writes the "Background service not running" (3020) warning. In both cases, restart the service as soon as possible ([Status of the Easy2Patch service](servis-durumu.md)).

## The catalog does not sync

| Cause | Symptom | Solution |
|---|---|---|
| **License not valid** | The license has expired, is disabled or was never activated. In this case **no catalog is downloaded, including the free catalog**; a manual sync is rejected with the message "The catalog was not synchronized because there is no valid license (expired, disabled or missing)." and the "License not valid; catalog not synchronized" (3021) event is written. The previous catalog stays in use. | Activate or renew the license ([Licensing](../lisans/README.md)). |
| Free license | Only free products are listed. | This is expected behavior; a Standard or higher license is needed for the full catalog. |
| No internet / proxy access | "Catalog download failed" event. | Check the **Proxy** setting and access to the catalog service ([Proxy](../ayarlar/genel-ayarlar/proxy.md)). |
| The Easy2Patch service is not running | The last sync time does not advance; **Scheduler** is "Not responding". | Start the service ([Status of the Easy2Patch service](servis-durumu.md)). |
| Catalog signature / integrity broken | "Catalog signature invalid" (5003), "Catalog integrity broken" (7001) events. | Run **Full sync**; if the problem persists, contact the support team. |
| The package cannot be extracted or cannot be written to the database | "Catalog package could not be extracted" (5020), "Catalog import failed" (5002) or "Catalog sync failed" (5060) events. | Check the disk space and that the download folder is writable ([General](../ayarlar/genel-ayarlar/genel.md)); check the database connection, then run **Full sync**. |

When your license type changes, the catalog is synced again by itself.

## If the sync fails or is interrupted

* If a scheduled sync ends with an error, it is retried after 30 minutes; at most 3 times on the same day. Each retry is written with the "Failed job will be retried" (1358) event. A skipped sync (automatic sync off, license not valid, another sync running), a timed-out sync and a manually started sync are not retried.
* If the sync is interrupted because of an application pool recycle or a service stop, it runs once more when the new process starts, after a wait of a few minutes after startup ([Tasks](../kayitlar/gorevler.md)).

## Getting notified

You can use the "Catalog is stale", "Catalog download failed" and "Catalog synced" library alert rules ([Alert rules](../ayarlar/uyarilar/uyari-kurallari.md)). The IDs of catalog events are in the ranges 1001–1098 (information), 3001–3098 (warning), 5001–5098 (error), 7001–7098 (critical) ([Event catalog](../kayitlar/olay-katalogu.md)).
