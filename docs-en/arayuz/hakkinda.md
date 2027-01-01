# About

[Türkçe](../../docs/arayuz/hakkinda.md)

The **About** page shows a summary of your installation: versions, status of components, catalog status, license and support information. This is the first place to look before you report a problem.

## Version information

| Field | Meaning |
|---|---|
| **Version** | The installed Easy2Patch version (for example 4.2.0.1421). The same number is also shown at the top of the left menu. |
| **Version · Online** | The newest published Easy2Patch version; if it is newer than the installed one, **New version available** is shown. Because the license service gives the published version without the build number, the fourth part is shown as 0 for now (for example 4.2.0.0). The catalog version is not here, it is on the **Catalog status** card. |
| **Build date** | The date the installed package was built. |
| **Build source** | The source identity of the installed package: package type and a short ID (for example `store.1a2b3c4d`); `local` for a local build. Share it with support to tell apart two packages that carry the same version number. The same value is also written in the application start event (**2401**) and the scheduler start event (**1309**). |
| **Easy2Patch service** | The version of the service that runs scheduled tasks. If it differs from the version of the web application, the **Different version** warning is shown; this means that the service was not restarted after the upgrade or runs from an old folder. |
| **Database schema version** | The last schema update applied to the database ([Creating and upgrading the database](../kurulum/veritabani.md)). |
| **Standalone installation** | Shown if the "Standalone" option is on in the WSUS or Intune connection. |

## Components

The status of each component is shown with a colored label:

| Component | What it shows |
|---|---|
| **Portal** | The web application itself. |
| **Database schema** | Whether the schema is up to date. |
| **Catalog** | The local catalog version; **Outdated** or **New version available** if the online catalog has a newer version. |
| **Scheduler** | Whether the Easy2Patch service is running. If you see **Not responding** or **Stopped**, see [Status of the Easy2Patch service](../sorun-giderme/servis-durumu.md). |
| **SCCM connection**, **WSUS connection**, **Intune** | Whether the related connection is configured. It is normal to see **Not configured** for channels you do not use. |
| **Easy2Patch (online version)** | The newest published Easy2Patch version; **New version available** if it is newer than the installed one. |

Colors of the status labels: **OK**, **Running**, **Configured** are green; **Not configured**, **Unknown** are gray; **Outdated**, **Update pending**, **New version available**, **Not responding**, **Different version** are yellow; **Degraded**, **Missing**, **Stopped** are red.

## Catalog status

| Field | Meaning |
|---|---|
| **Current** | The catalog version on this server. |
| **Online** | The newest published catalog version. |
| **Last sync** | The last time the catalog was synced successfully. |
| **Next sync** | The next scheduled sync of the Easy2Patch service (default: every day at 03:00; you can change it on the **Schedule** page). |
| **Sync mode** | **Delta (changes only)** or **Full**. |
| Status | **Catalog is up to date**, **New version available** or **Sync in progress**. |
| **Last check** | The last time the online catalog was checked for a new version (it can also be "Not checked yet" or "Last check failed"). When the page opens, the last known versions are shown immediately and new ones are requested in the background; while the page stays open they are requested again every 5 minutes. Without a valid license, the online version is not requested. If the server cannot reach the internet, the last known versions remain and "Last check failed" is shown. |

If you have permission to sync the catalog, three more buttons are shown:

* **Check now:** Requests the online versions immediately ("Online version checked"). It only checks whether there is a new version; it does not start a sync.
* **Sync now:** Gets the newest published catalog and applies only the changes. You do not need to click **Check now** first.
* **Full sync:** Downloads the catalog from scratch. It starts after you confirm "The catalog will be downloaded from scratch; this may take a few minutes.". Use it only when you think there is an inconsistency in the catalog.

While a sync is running, the **Sync now** and **Full sync** buttons are disabled. Catalog sync works only with a valid license ([Catalog sync problems](../sorun-giderme/katalog-esitleme.md)).

## License and counts

| Field | Meaning |
|---|---|
| **License owner**, **License**, **Client allowance** | Summary of the active license; details are on the **Licensing** page. |
| **Machine ID** | The identity of this Easy2Patch server; the license is bound to this machine. You can copy it to the clipboard with **Copy** and share it with the support team. |
| **Total products**, **Custom products** | The number of products in the catalog and the number of custom applications you added. |
| **Managed devices** | The number of distinct managed devices in the inventory (license usage is also based on this number). |
| **Per channel** | The number of products listed in each channel. |

## Support

The **Support** section contains the support e-mail address and the documentation link. For the information to send when you open a support request, see [Information to collect for support](../sorun-giderme/destek-icin-bilgi.md).

At the bottom center of every page there is the version line "Easy2Patch x.y · ARKSOFT": if the page is short it sits at the bottom of the screen, if the page is long it appears at the end of the content; it does not overlap the content.
