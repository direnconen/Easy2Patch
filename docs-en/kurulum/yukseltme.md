# Upgrading from 4.0 and 4.x versions

[Türkçe](../../docs/kurulum/yukseltme.md)

Easy2Patch 4.0.x and 4.1.x installations are upgraded **in place**: same server, same IIS site, same database. Your settings, product plans, publish history and logs are kept.

## Before you start

* The **ASP.NET Core 10.0 Hosting Bundle** must be installed on the server. Do **not uninstall** the previous runtime used by 4.0.x; it is needed if you have to roll back.
* Take a current backup of the Easy2Patch database and the site folder ([Backup recommendations](yedekleme.md)). The application does **not** back up the database during an upgrade; your own backup is the way back.
* Upgrade at a time when no publish is running. No lock banner should be visible on the channel pages.
* Take into account that scheduled plans do not run while the upgrade is in progress.

## What happens during the upgrade?

The Easy2Patch installer performs the upgrade in this order:

1. **Stop:** an old `Easy2PatchWorker` service is stopped if there is one, the site is taken offline and the application pools are stopped.
2. **Backup:** the existing site and helper folders (except log and download folders, including settings files) and the IIS configuration are backed up.
3. **Files:** the new files are copied. `appsettings.json`, `appsettings.Production.json`, `Logs\`, `App_Data\` and the download folder are kept. Unused folders left from earlier versions are removed.
4. **Settings:** the settings files are kept; missing keys required by the new version are added. The publicly known default session key of the previous version is replaced with a random key; users therefore sign in again once after the upgrade. The `/WSUS` helper application is added if it is missing.
5. **Start:** the application upgrades the database at first startup ([Database creation and upgrade](veritabani.md)). Then the site is started; the scheduler starts with the web application.

In an upgrade with the MSI package, the old version is removed before the new files are copied; `appsettings.json` and `appsettings.Production.json` are backed up before that, and restored if they are not in place after the new files are copied. An existing settings file is not overwritten. If the settings files cannot be backed up or restored, setup stops and rolls back its changes. Creating the IIS site and application pools does not follow this rule: if an error occurs in that step, setup completes, the error is written to the MSI log, and the step can be run again as administrator with `iis-provision.cmd` in the site folder.

Before it removes the old files, the MSI puts the site on the maintenance page and waits up to 60 seconds for the running application to close; if the application does not close within this time, setup continues anyway. When the files have been copied, the maintenance page is removed and the application pools are refreshed: the application and scheduled jobs start in the background without waiting for anyone to visit the site. For this, the IIS site must be named "Easy2Patch" and the IIS **Application Initialization** feature must be installed; otherwise the application starts at the first visit. An application pool that you stopped stays stopped. If setup is interrupted and rolled back, the maintenance page is removed too.

> [!NOTE]
> If the site still shows the "Easy2Patch is updating" page after the upgrade, setup was interrupted. Run setup again. If setup has completed, delete the `app_offline.htm` file in the site folder and in the `ConfigMgr` folder under it, then recycle the Easy2Patch application pool.

> [!WARNING]
> The 4.2.0.1375 MSI package stops on upgrade with the error "Error 2613: RemoveExistingProducts action sequenced incorrectly" and rolls back setup. Upgrade with 4.2.0.1376 or a newer package.

The separate `Easy2PatchWorker` service left from earlier versions is stopped and disabled (the scheduler now runs in the web application). The old service folder outside the site folder is not deleted; it is backed up, and you can delete it by hand if you like. For the IIS settings, you can run the check script on the [Installation prerequisites — PowerShell scripts](on-kosullar-powershell.md) page.

## Behavior change: SCCM Install Behavior (process list)

Earlier versions wrote the process name in the catalog to the **Install Behavior** tab of the deployment type at every SCCM publish; the E2PDTTool check also ran at the same time. After the upgrade, the default of the **Who handles process conflicts?** setting is **Easy2Patch only**: at the next publish of the products, the Install Behavior list is written empty and Software Center's "Save your work…" window does not appear. To keep the old behavior, also tick the **SCCM (Install Behavior)** box for SCCM applications on the **Settings › Deployment Settings › Process Conflict** page. Details: [Process conflict](../yazilim-yonetimi/process-cakismasi.md).

## Behavior change: old (v1) API endpoints closed

All endpoints of the old programming interface (addresses such as `/Settings/…`, `/About/…` on the root paths) now answer with HTTP 410 and the `endpoint_removed` code; each response states the equivalent in the new interface in the `replacement` field. The Easy2Patch interface uses only the new interface (`/api/v2/…`), so it is not affected. If you have your own scripts that depend on the old endpoints, move them before upgrading; until you finish moving, the `LegacyApi:Enabled` key in `appsettings.json` provides a temporary fallback ([Old (v1) API endpoints removed](../sorun-giderme/eski-api-kaldirildi.md)).

## If you use SIEM: field layout v2

Easy2Patch uses the new **field layout v2** in SIEM messages; upgraded installations switch to v2 too. The same information is always written to the same field in every event, text is sent instead of internal codes, and messages are a single sentence with the object name. If your SIEM parser or rules have a rule that depends on the `cs1…cs6`, `reason`, `request`, `act` fields or on the message text, update it: the old → new field mapping is on the [SIEM fields (v1 / v2)](../ayarlar/gunluk-ve-entegrasyonlar/siem-alanlari.md) page. If you cannot move your rules right away, set **Field layout** to **v1** on the **Settings › Logging and integrations › SIEM / Syslog** page; v1 keeps the previous layout. Event IDs do not change.

## Checklist after the upgrade

1. Sign in to Easy2Patch from the browser (you are asked to sign in again).
2. On the **About** page, check the version, the **Database schema version** and the **Components** list. The **Scheduler** row should not show the "Different version" warning.
3. On **Settings › General Settings › Maintenance › Database schema**, see that **Pending upgrades** and **Inconsistencies** read "No issues".
4. On the **Settings › Schedule** page, check that the scheduler is **Running** and the channel plans look as you expect.
5. On every channel page, verify that the status card reads **Connection healthy**.
6. Verify that the **"Enable 32-Bit Applications"** setting of the SCCM/WSUS helper application pool is **False**.

## Rollback

If the upgrade does not go as expected:

1. Stop the application pools (and the old `Easy2PatchWorker` service, if there is one).
2. Restore the database from the backup you took before the upgrade. **Data written after the upgrade is lost.**
3. Restore the site and helper folders from the backup taken by the installer.
4. Restore the IIS configuration from the backup taken before the upgrade.
5. Start the application pools and the site. Version 4.0.x uses the previous runtime; if you did not uninstall it, it is ready on the server.

> [!NOTE]
> Because schema changes are additive only, the files of the previous version can also run with the upgraded database. Still, the supported way to roll back is to return from the pre-upgrade backup.

## Process conflict and postpone settings

At the first startup after the upgrade, if the saved general Process conflict setting predates the "who handles" option (there is no SccmManagedBySccm field) and the general E2PDTTool behavior is **Disabled**, the upgrade turns on the **SCCM (Install Behavior)** box for the SCCM channel. This way the Install Behavior process list of the SCCM deployment type continues to be written as before; otherwise nobody would handle the conflict (the new default is Easy2Patch only). Event 1520 is written to the Easy2Patch log (Settings), and a notification appears on the **Settings › Deployment › Process conflict** page until the page is saved.

* If the behavior is Kill or Confirm, the defaults are written (Easy2Patch only; E2PDTTool continues to protect).
* Products whose own process conflict setting is **Disabled** are not moved. Unless they override it in the **Customization › Process conflict** section, these products inherit the general SCCM choice.

Postpone wait time values saved in earlier versions (the old screen allowed up to 1440) that are greater than 60 minutes are used as 60 minutes at publishing; this is recorded once per product/value with event 3521. At startup, event 3522 lists the number of general/product values above 60 and which products they are. The settings page shows a warning with the product list; the field remains editable, and you can correct the value.

## Moving from Easy2Patch 3

To move Easy2Patch 3 settings to the new installation, open the Easy2Patch 3 settings file in the **Import settings** window on the **Settings › General Settings › General** page. The whole file is applied and overwrites the related settings. Details: [Exporting and importing settings](../ayarlar/ayarlari-disa-ice-aktarma.md).
