# Publishing fails

[Türkçe](../../docs/sorun-giderme/yayin-basarisiz.md)

When the status of a product is **Failed**, you can see the reason in three places:

* the last message shown when you hover over the status on the product row,
* the **Publish history** in the product details,
* the **Products in ticket** list of the related ticket on the **Logs › Publish** tab ([Publish logs](../kayitlar/yayin-kayitlari.md)).

## Common causes

| Message / status | Cause | Solution |
|---|---|---|
| Download error, "Retrying content download" warnings | The Easy2Patch server cannot reach the vendor address. | Check internet access and the **Proxy** setting ([Proxy](../ayarlar/genel-ayarlar/proxy.md)). |
| SSL / certificate error | The certificate of the vendor address is not trusted on the server or the proxy performs SSL inspection. | Add the proxy's root certificate to the server as trusted; turning off **Trusted SSL websites only** is the last resort ([General](../ayarlar/genel-ayarlar/genel.md)). |
| Download time limit exceeded / operation timed out | The package is large or the connection is slow. | Increase **Download file max time (min)** and **Per process timeout (seconds)**. |
| "Content hash mismatch", download again | The downloaded file did not match the SHA-256 value in the catalog (damaged download or a device in the path changes the file). | Easy2Patch downloads the file again automatically. If it persists, check the content filtering / antivirus gateway on the network. |
| Disk full | No space left on the download drive. | Clear the temporary folder on the **Maintenance** page or change the download drive ([Maintenance](../ayarlar/genel-ayarlar/bakim.md)). |
| Could not write to the content share (SCCM) | The service account does not have write permission on the content source share. | Grant share and NTFS permissions ([Application deployment](../ayarlar/dagitim-ayarlari/uygulama.md)). |
| Deployment target not found | The collection / group in the settings does not exist in the target system (deleted or renamed). | Select the targets again in the deployment settings or in the custom settings of the product. |
| "The x64 architecture detectoid is missing in WSUS" / "The x86 architecture detectoid is missing in WSUS" (WSUS) | The Microsoft detectoid that is a prerequisite of the package (**CPU Architecture: X64 Based** / **X86 Based**) is not in WSUS; WSUS has never or not fully synchronized. In this state WSUS refuses all x64 (x86) packages. | Synchronize WSUS with Microsoft Update (a downstream server with its upstream WSUS); start the publish again when the synchronization finishes. The original text of WSUS (or of the pre-publish check) is kept in the **Original message** part of the row. |
| "A package this product depends on has not been published in WSUS" (WSUS) | The package the product depends on as a prerequisite is not in WSUS. The row shows the name of the dependent package and a link to the product page. | First publish the dependent package in the same channel, then publish this product again; the dependency can also be removed from the **Prerequisites** in the product customization. |
| CAB size limit (WSUS) | The installation file is larger than **Local publishing max CAB size**. | Increase the value on the WSUS connection page (at most 2047 MB) ([WSUS](../ayarlar/baglanti-ayarlari/wsus.md)). |
| Signing certificate missing / expired | The WSUS signing certificate or the publish signing certificate is missing or expired. | Set or renew the certificate on the **Certificate** page ([Certificate](../ayarlar/yonetim/sertifika.md)). |
| "The … connection is not configured." | The connection of the target system is not defined. | [Connection not configured](baglanti-yapilandirilmamis.md) |
| HTTP 500 (SCCM / WSUS) | Problem in the helper application pool. | [SCCM/WSUS helper](sccm-wsus-yardimcisi.md) |
| "Precondition not met" | A precondition is missing before the run started (for example connection, certificate, setting); the message gives the cause and a suggestion. | Apply the suggestion in the message. |
| Disabled custom application | "The custom application is disabled; enable it before adding it to the plan or publishing it." | **Enable** from the row menu. |
| "Publish failed: SCCM did not create the application" / "… did not overwrite the existing application" — followed by the SCCM error text (SCCM) | SCCM refused to create or overwrite the application (for example permission, object lock, content source, lost connection). The product is not deployed; when overwrite is refused, the existing application and its deployments do not change. | Fix the cause according to the SCCM error text on the row and publish again. Details are in event **5101** under **Logs › Events** (step, cause, error). |
| "Publish failed: an error stopped the publish of this product" — followed by the error text (SCCM) | An unexpected error occurred during publishing. The product is not deployed. | Fix the cause according to the error text and publish again; if it persists, contact the support team with the details of event **5101**. |
| "Publish incomplete: the application is in SCCM, but a later step failed" — followed by the error text (SCCM) | The application was created or overwritten in SCCM, but a later step (tracking, content distribution, sync) failed. The product was not deployed. | Fix the cause and publish again; use **Publish & deploy** to deploy it. The next publish uses the same application in SCCM; no copy is created. |
| "Publish incomplete: the application is in SCCM, but Easy2Patch could not complete its tracking record" (SCCM) | The application was published to SCCM but the tracking record could not be written or the content package was not found yet. The content was not distributed and the product was not deployed. | No action needed: the next publish or SCCM sync completes the record; no copy is created. If it persists, check the SCCM database connection; details are in event **5121**. |
| "Deploy skipped: the product could not be published in this run" — followed by the publish error (SCCM) | The deploy step does not deploy a product whose publish failed; the real cause is the publish error written on the row. | Fix the publish error and publish the product again. |
| "Publish failed: Intune did not create the application" — followed by the Intune / Graph error text (Intune) | Intune refused to create the application (for example permission, invalid application definition, content storage or processing error). The product is not deployed. | Fix the cause according to the error text on the row and publish again ([details](#messages-in-intune-publishing)). |
| "Publish failed: Intune did not update the existing application" — followed by the error text (Intune) | Intune refused to renew the content of the existing application. The existing application and its assignments are kept. | Fix the cause according to the error text and publish again. |
| "Publish stopped: the existing Intune application of the product could not be verified in this run" (Intune) | The Intune application list could not be read completely (temporary Graph error); a new application was not created to avoid a copy. | Usually no action is needed; the next publish tries again. If it persists, test the Intune connection ([Intune connection](../ayarlar/baglanti-ayarlari/intune.md)). |
| "Publish stopped: the state of the tracked Intune application could not be read" (Intune) | The state of the tracked application could not be read; it was not published again to avoid a copy. | Usually no action is needed; the next publish tries again. If it persists, test the Intune connection. |
| "Publish failed: the previous Intune application could not be removed" (Intune) | While "delete the previous application" is selected in **When a new version arrives**, the previous application could not be deleted from Intune (for example another application depends on it or supersedes it). No second application was created. | Check and remove the relationships of the previous application in Intune and publish again. |
| "Skipped: Intune has an untracked application that may belong to this product and carries an Easy2Patch trace" (Intune) | It can be an application published by a version before the stamp; publishing is waiting for a decision and no new application was opened. The product appears as **Awaiting match**; it is not an error. | Decide in the **Matching candidates** window ([Awaiting match: publishing gate](../yazilim-yonetimi/intune-uygulamalari.md#awaiting-match-publishing-gate)). |
| "The run ended before this product finished" | The product did not finish within the time limit or the publish process was cut off (timeout / restart). It is written only in this case; a failed publish appears with its own cause. | It is tried again in the next run. If it happens often, increase **Per process timeout (seconds)**. |

### How failures are counted in SCCM publishing

* When SCCM refuses to create or overwrite the application, or an error occurs during publishing, the product becomes **Failed**; it does not count as **Published** and does not go to the deploy step in **Publish & deploy**. In the ticket, the product row shows the translated cause followed by SCCM's own error text (the package ID is not written).
* In **Publish & deploy**, the deploy step deploys only the products whose publish succeeded in this run (published or already published) and does not retry the publish; a second publish record is not created.
* Even if the SCCM response is lost (the application was created but the "successful" response did not reach Easy2Patch), the next publish finds the application left outside tracking by the same product stamp and version and reuses it; no second copy is created and no application is deleted.

### Messages in Intune publishing

* When Intune refuses to create or update the application, the product becomes **Failed**; it does not count as **Published**. In the ticket, the product row shows the translated sentence (Turkish, English or German; it says what was not done) followed by Intune's or Graph's own error text. The same text is also in the related event in the event log.
* Instead of the error text, a phrase that explains the cause can appear: Intune refused the request or did not respond, the content could not be uploaded to Intune's storage, Intune could not process the uploaded content, the tracking record could not be written or read, the Intune application list could not be read completely, the application has a related application in Intune, the Intune packaging tools are invalid or missing, the required license information is missing. The phrase is written at the end of the message as the cause.
* Microsoft Graph's invalid request (400) response counts as a permanent error: it does not fix itself in the next round. For a custom application, check the application definition (install / uninstall commands, detection rule); for a catalog product, if the error persists, contact Easy2Patch support (support@easy2patch.com) with the Graph error text.
* In the "… could not be verified", "… state … could not be read" and "… could not be removed" messages, Easy2Patch deliberately does not create a second application; these messages prevent a copy in cases where the application may already exist in Intune.

### WSUS prerequisite check

* Before it downloads the installation file and sends the package to WSUS, Easy2Patch checks by reading from the WSUS database (read only) whether its prerequisites (architecture detectoid and dependent packages) are in WSUS. For a product with a missing prerequisite the installation file is not downloaded, the package is not signed and not sent to WSUS; the product becomes **Failed**; the row shows the cause and what to do.
* Prerequisites that exist in WSUS and missing architecture detectoids are not asked again in the same run; a missing dependent package is asked again for each product (it may have been published in the same run). If the WSUS database cannot be read (connection not defined, Windows Internal Database on a remote server), the check is skipped and the product is sent to WSUS as usual; if WSUS refuses, the same cause is shown again.
* In the audit record (**Logs › Audit**), the ticket result writes the cause and what to do, if the cause of the first failed product is recognized. Details are in event **5101** (cause "the package prerequisite is missing in WSUS", suggestion to synchronize or to publish the dependent package first); if WSUS itself refused the package, event **5149** is also written.

## Publishing succeeds but does not install on the client

In this case the problem is not in publishing but in deployment or on the client side. Look at **Most frequent error codes** in the **Deployment status** section of the product details ([Product details](../yazilim-yonetimi/urun-detayi.md)):

* `0x800B0109` / `0x800B0004` — the WSUS signing certificate is not trusted on the client.
* `0x87D00324` — the installation finished but the detection rule was not met (for custom applications check the detection rule).
* `0x87D00607` — there is no content on the distribution point (check content distribution).
* `0x87D00325` — the removal finished but the application is still detected (see the "Removal does not complete" section below).
* `0x80070652` — another installation is running on the client; it is fixed at the next attempt.
* `0x80070BC2` — the installation completed and is waiting for a restart.

## Removal does not complete

Removal of catalog products in SCCM and Intune is done with the Easy2Patch deployment tool (`E2PDTTool.exe /u`). The tool takes the uninstall command of the product from the uninstall entry in the client's registry and selects in this order:

1. If the uninstall command in the custom setting of the product is a **template** (for example `{UninstallString} /S`), first the template is resolved with the values on the device and run ([Uninstall command template](../yazilim-yonetimi/ozel-ayarlar.md#uninstall-command-template)). If it cannot be resolved or the uninstaller is closed because it was waiting for an answer, the order below is used.
2. If the product has a quiet uninstall command (`QuietUninstallString`), it runs.
3. If the product is MSI, `msiexec /x {product code} /qn` runs.
4. If there is only the normal uninstall command (`UninstallString`), the tool recognizes the type of the uninstaller from the file and adds the silent switch: NSIS `/S`, Inno Setup `/VERYSILENT /SUPPRESSMSGBOXES /NORESTART`, WiX `/uninstall /quiet /norestart`, MSI-based uninstallers `msiexec /x`.
5. If the type is not recognized from the file and the uninstaller is a separate uninstall file, the single silent switch of the installer type derived from the silent installation switch in the catalog is added (install4j `-q` and BitRock `--mode unattended` come only with this step; it can be turned off with **Silent uninstall switch from the catalog** in the custom setting). If there is none either, the command runs as it is; many uninstallers run silently even without a switch.
6. If no entry is found in the registry, the uninstall parameter in the package is used together with the installation file.

The tool waits for all processes started by the uninstaller; with uninstallers that copy themselves to the temporary folder and exit immediately (for example NSIS), no result is returned until the removal finishes either. After the uninstaller returns successfully, the tool checks that the uninstall entry was really deleted. If the uninstaller asks for a restart (`3010`, `1641`), the code is returned as it is; because the entry may be deleted at restart, it is not checked.

| Situation | Exit code (Intune format) | In the log |
|---|---|---|
| The uninstaller waited for an answer: it showed a window and did nothing for 60 seconds (5 minutes if there is no window) and the product is still registered. This check is done only while there is an uninstall record on the device and the command is not msiexec | `19301` (`0x80074B65`) | "waiting for user input"; the uninstaller and the processes it started are closed |
| The uninstaller returned successfully but the product is still registered (for example an open application locked a file) | `19302` (`0x80074B66`) | "the application is still registered" |
| The removal did not finish in the maximum time: 30 minutes; 60 minutes for removal with msiexec | `19303` (`0x80074B67`) | duration and process names; the uninstaller and the processes it started are closed. With msiexec the operation is not closed ("the process was NOT closed"); Windows Installer may still be working |
| The template in the custom setting could not be resolved on this device. If there is an uninstall record, the tool's own order was tried and it also failed; if there is no record, nothing else is tried | `19304` (`0x80074B68`) | "template (product setting) skipped" and the reason |
| The uninstall command could not be started or is empty | `1603` | start error |

While a Windows Installer operation is running (`msiexec`), or while the uninstaller uses the processor or disk, the wait is not cut; a slow but working removal is not left unfinished. These rules apply only to removal; installation waits at most 60 minutes and the installer process is not closed.

What to do:

* The reason is written next to the code in the **Deployment status** section of the product details; clicking the device count opens the device list filtered by that reason ([Product details](../yazilim-yonetimi/urun-detayi.md)). The same codes appear with their meaning and the suggested action in SCCM in the error code chart and failed machines table of the **Application Deployment Status** report, and in Intune in the **App installation status** report; to see several products together, open the report with a code or application filter ([Report catalog](../raporlar/rapor-katalogu.md)). Details are in the deployment tool log on the client ([Location of the log files](gunluk-dosyalari.md)).
* If the uninstaller was waiting for an answer (`19301`), write a template in the **Uninstall command** field in the custom settings of the product (for example `{UninstallString} /S` or `"{InstallLocation}\uninst.exe" /quiet`). The template is resolved on each device with that device's uninstall record, so it works even if the installation folder changes ([Uninstall command template](../yazilim-yonetimi/ozel-ayarlar.md#uninstall-command-template)). A direct command starting with `~` can also be used; but its path is fixed and the process closing and "was it removed" check of the deployment tool do not work.
* If the template could not be resolved (`19304`), the "template (product setting) skipped" line in the log gives the reason (no value, the wildcard matched more than one key, the key is not preserved or the uninstaller file is missing).
* If the removal stopped halfway while the product was open, add the process names of the product to the process conflict setting or ask the user to close the product ([Process Conflict](../yazilim-yonetimi/process-cakismasi.md)).
* If `0x87D00325` persists even though the uninstall entry was deleted, the uninstaller may have left the product files in place and the detection rule may look at a file; check the product folder on the client.

For detailed analysis use the reports: "Application Deployment Status", "Update Install Failures and Error Codes" (SCCM) or "Install Failures and HRESULT Analysis" (WSUS) ([Report catalog](../raporlar/rapor-katalogu.md)).

## Getting notified

With the "Publish failed", "Product could not be published" and "Deployment failed" library alert rules you can be informed of failed publishes by e-mail or Teams ([Alert rules](../ayarlar/uyarilar/uyari-kurallari.md)).
