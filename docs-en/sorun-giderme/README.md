# Troubleshooting and FAQ

[Türkçe](../../docs/sorun-giderme/README.md)

This section describes common situations starting from the symptom. When you investigate a problem, the general order is:

1. Look at the **Components** list on the **About** page: which component has a problem? ([About](../arayuz/hakkinda.md))
2. Check the **Errors**, **Publish** and **Jobs** tabs on the **Logs** page ([Logs and audit](../kayitlar/README.md)).
3. If needed, look at the log files on the server ([Location of the log files](gunluk-dosyalari.md)).

## By symptom

| Symptom | Page |
|---|---|
| "Connection problem" on a channel page, "… connection is not configured." on actions | [Connection not configured](baglanti-yapilandirilmamis.md) |
| SCCM or WSUS operations return HTTP 500, "WSUS helper API could not be reached" | [SCCM/WSUS helper and API address](sccm-wsus-yardimcisi.md) |
| A channel is stuck in the "Publishing in progress" state | [Publishing stays locked](yayin-kilitli.md) |
| A product publish is **Failed** | [Publishing fails](yayin-basarisiz.md) |
| The catalog is not syncing, new versions do not appear | [Catalog sync problems](katalog-esitleme.md) |
| Screens open slowly | [Slowness](yavaslik.md) |
| "… could not be read: …", "Last update: …" or faded data on a card; the difference between "empty" and "could not be read" | [Data states on cards and lists](veri-durumlari.md) |
| Scheduled plans do not run, the **Scheduler** is "Not responding" | [Status of the Easy2Patch service](servis-durumu.md) |
| The "database is not responding" status screen in the interface, API HTTP 503 `db_unavailable`, event 6488 | [The database is not responding](veritabani-yanit-vermiyor.md) |
| A user cannot sign in, account is locked, 2FA code is lost | [Sign-in problems](giris-sorunlari.md) |
| A script or tool receives HTTP 410 and the `endpoint_removed` code, event 4423 | [Legacy (v1) API endpoints removed](eski-api-kaldirildi.md) |
| E-mail or Teams notifications do not arrive, the notification test says "Test failed", there are **Failed** messages in the delivery history | [Notifications cannot be sent](bildirim-gonderilemiyor.md) |
| Where are the log files? | [Location of the log files](gunluk-dosyalari.md) |
| I am going to open a support request | [Information to collect for support](destek-icin-bilgi.md) |
| Other questions | [Frequently asked questions](sss.md) |

## Installation and startup errors

| Symptom | Cause and solution |
|---|---|
| HTTP 500.30 / 500.37 in the browser (the application does not open) | The application could not start. Look at the `Logs\stdout_*.log` file and at the "IIS AspNetCore Module V2" records in the Application log in Event Viewer. The database upgrade now runs in the background, so 500.37 is not caused by the upgrade time; if you see it, check the server load and the `startupTimeLimit` value in `web.config` (recommended 3600). |
| **Easy2Patch is updating** page in the browser | The database upgrade or the startup preparations are in progress; the page opens by itself when ready. If it takes long, look in the log for event **4494** (the database cannot be reached, permissions are not sufficient or another server is upgrading; it continues by itself once fixed) and event **4495** (starting the named background service takes long). [Database › First startup time](../kurulum/veritabani.md#first-startup-time) |
| **Easy2Patch could not start** page in the browser | The database upgrade (**8402**) or a background service (**8452**) could not start. Check the details in the application log, fix the problem and restart the application pool. |
| HTTP 500.19 | The server runtime module is not installed. Reinstall the Hosting Bundle with **Repair** (after IIS is installed) and restart IIS. |
| `/api/v2/health/db` HTTP 503 | The application cannot connect to the database: SQL login permission / `db_owner`, or, if a remote SQL Server is accessed with Windows authentication, the computer account of the server. |
| HTTP 404.13 / 413 error when uploading a custom application | A reverse proxy or web application firewall in front of Easy2Patch limits the request size; set the limit to at least 5 MB. |
| "grant permission" / "could not be accessed" suggestion in the event log, or a license copy warning (event 3720) | [Requirements and permissions](../kurulum/gereksinimler-ve-izinler.md#11-common-events--requirement): table from event number to requirement |
| Live stream "Connection unavailable" | The WebSocket connection is blocked; check the WebSocket feature in IIS and the reverse proxy settings. |
