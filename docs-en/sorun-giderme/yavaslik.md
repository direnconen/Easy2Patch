# Slowness

[Türkçe](../../docs/sorun-giderme/yavaslik.md)

Easy2Patch screens are designed to open in under one second with realistic data volumes. If screens are noticeably slow, do the checks below in order.

## 1. Are detailed logs off?

On the **Settings › Logging & Integrations › Log settings** page:

* **Write SQL queries** — must be **off**. When on, every database command is written to disk; the log file grows very fast and every request slows down.
* **Write HTTP requests/responses** — must be **off**.
* **Log level** — must be **Information** (or Warning). **Verbose**, **Debug** and **Trace** should be used only briefly for troubleshooting. Check the per-component levels too.

These settings are often turned on during support and forgotten. After you turn them off, the difference is visible immediately ([Log settings](../ayarlar/gunluk-ve-entegrasyonlar/gunluk-ayarlari.md)).

## 2. What is slow?

The `Logs\Easy2Patch.Performance.log` file records request, publish run and job durations; operations that exceed the **Slow operation threshold (ms)** (default 3000 ms) are marked as "slow". You can see in this file which screen / operation is slow ([Location of the log files](gunluk-dosyalari.md)).

## 3. Are background tasks overlapping?

Some background tasks create short-lived load:

* **Catalog delta sync** runs on the hour by default.
* **Inventory snapshot** and **Product statistics** run every three hours.
* **Report cache warm-up** prepares heavy reports and the most used filter sets every hour; reports whose source data has not changed are not recalculated ([How current are the results?](../raporlar/rapor-goruntuleme.md#how-current-are-the-results)).

If the slowness appears only at these times, look at the job durations on the **Logs › Jobs** tab ([Jobs](../kayitlar/gorevler.md)).

## 4. Is the target system slow?

The **Maintenance** window (objects on the target) and operations such as **Read from the target** send a live query to SCCM, WSUS or Intune; the duration depends on the response speed of the target system. The list is kept in the cache for a short time, so the second opening is fast.

## 5. Database

* Check the memory and disk resources of SQL Server. If the server is overloaded or not responding: [The database is not responding](veritabani-yanit-vermiyor.md).
* The indexes of the Easy2Patch database are added automatically during an upgrade; there must be no **Missing index** inconsistency in the **Settings › General Settings › Maintenance › Database schema** section ([Maintenance](../ayarlar/genel-ayarlar/bakim.md)).
* Reports read the SCCM and WSUS databases; the load of these servers affects report durations.
* If you often see **Updating** in the report header, the source data the report reads changes often (for example client activity times); the previous result is shown without waiting. If **Data time** appears, the change check cannot be done for that source; the `_data-version` lines in the `Easy2Patch.Performance.log` file show the duration of the check.

## 6. Browser

An Easy2Patch page open in many tabs and an old browser version can also cause slowness. Update your browser.
