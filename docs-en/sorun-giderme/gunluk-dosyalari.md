# Location of the log files

[Türkçe](../../docs/sorun-giderme/gunluk-dosyalari.md)

## Folder

By default, log files are written to the **`Logs`** subfolder of the Easy2Patch site folder (the `Logs` folder under the physical path of the `Easy2Patch` site in IIS Manager). You can change the folder in the **Settings › Logging & Integrations › Log settings › Log folder** field ([Log settings](../ayarlar/gunluk-ve-entegrasyonlar/gunluk-ayarlari.md)). The web application and the Easy2Patch service use the same folder, but each writes to its own files.

## Files

| File | Written by | Content |
|---|---|---|
| `Easy2Patch.Application.log` | Web application | Only the **SCCM application** channel: publishing, deployment, customization, removal, SCCM helper calls. |
| `Easy2Patch.Update.log` | Web application | **WSUS update** channel. |
| `Easy2Patch.IntuneApplication.log` | Web application | **Intune application** channel. |
| `Easy2Patch.IntuneUpdate.log` | Web application | **Intune update** channel. |
| `Easy2Patch.Store.log` | Web application | **Microsoft Store apps**: Store catalog sync, Store publishes, Store plan, Store apps published by CVE / KEV rules and the requests of the [Store apps](../yazilim-yonetimi/store-uygulamalari.md) page. The lines of a Store publish are in this file even if it goes to Intune or SCCM. Unexpected errors of the page are in `Easy2Patch.Exceptions.log`, as on other pages. |
| `Easy2Patch.General.log` | Web application | Everything outside channels: sign-in, settings, catalog, inventory, CVE, reports, general scheduler lines, alerts. |
| `Easy2Patch.Exceptions.log` | Web application | Unhandled errors and stack traces. |
| `Easy2Patch.Performance.log` | Web application | Request and publish run durations; slow operations. |
| `Easy2Patch.Worker.Application.log`, `.Update.log`, `.IntuneApplication.log`, `.IntuneUpdate.log` | Easy2Patch service | Channel logs of the service (scheduled publishes and channel tasks, a separate file per channel). |
| `Easy2Patch.Worker.Store.log` | Easy2Patch service | The Microsoft Store log of the service (Store step in catalog sync, scheduled Store plan, Store publishes by CVE / KEV). |
| `Easy2Patch.Worker.General.log` | Easy2Patch service | General log of the service (catalog, inventory, other tasks). |
| `Easy2Patch.Worker.Exceptions.log` | Easy2Patch service | Errors of the service. |
| `Easy2Patch.Worker.Performance.log` | Easy2Patch service | Task durations. |
| `stdout_*.log` | Web application | Startup output of the application; the first file to look at if the application does not start at all. |
| `Reporting\` subfolder | Reporting | Logs of report runs and exports. |

Event catalog lines carry the `[E1234]` ID and are written to the file of the channel of the event. Lines and events of Microsoft Store work (including those on the SCCM or Intune channel) are written to `Easy2Patch.Store.log`. Each line is written to only one file; Windows Event Log and SIEM delivery are not affected by this separation.

Before this version, all channels were written to `Easy2Patch.Application.log`. After the upgrade, a note is added once to this file: "from this version on, only the SCCM application channel; other channels are in separate files"; old lines and rotated copies (`Easy2Patch.Application-*.lo_`) are not deleted and are cleaned with the usual retention period.

Files named `E2P*.log` left from earlier versions are no longer written; they are not deleted during the upgrade.

## How do you open them?

The default format is **CMTrace**: open the files with **CMTrace** or **OneTrace** in the Configuration Manager tools; component, thread and date-time columns are shown separately and errors are colored. The **Plain text** format is read by any editor, the **JSON** format by log collection tools.

## Client side

Installation scripts that Easy2Patch generates for custom applications write to `%ProgramData%\Easy2Patch\Logs\<application name>.log` on the client. The Easy2Patch deployment tool (`E2PDTTool.exe`), which installs and removes catalog products on the client, writes one file per package to the `E2P` folder in the temporary folder of the account it runs as: `E2P\<package ID>.log`. You can tell which file is the installation you are looking for from its modification time and the product name inside. Because SCCM and Intune run the tool as the SYSTEM account, the file is under `C:\Windows\SystemTemp\E2P` (on older Windows versions `C:\Windows\Temp\E2P`); opening it requires administrator rights. The file contains the command that was run (`Run Command = …`), the output of the uninstaller, process conflict decisions and the returned exit code. The rule selected for removal (`Uninstall command rule : …`), the reason the template in the custom setting was skipped (`template (product setting) skipped`), the silent switch added from the catalog (`catalog hint`) and the case where the uninstaller type recognized from the file contradicts the catalog (`type conflict`) are also in this file. [Desktop shortcut](../yazilim-yonetimi/ozel-ayarlar.md#desktop-shortcut) operations are in the lines that start with "Desktop shortcut :". The client logs of SCCM and Intune (for example `AppEnforce.log`, `IntuneManagementExtension.log`) and the Windows Update logs are also useful for deployment problems.

## Other places with records

* The **Logs** page (Activity, Publishing, Sign-ins, Errors, Tasks, Live stream) — in the interface, in the language of the user ([Logs and audit](../kayitlar/README.md)).
* **Windows Event Viewer › Applications and Services Logs › Easy2Patch** — if Windows Event Log delivery is on ([Windows Event Log](../ayarlar/gunluk-ve-entegrasyonlar/windows-event-log.md)).
* Your SIEM system — if SIEM delivery is on.

> [!NOTE]
> Log files are deleted when they are older than the **Retention (days)** period (default 14 days). If you are going to send a problem to the support team, copy the related files shortly after the problem occurs.
