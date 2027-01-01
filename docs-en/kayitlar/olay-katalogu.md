# Event catalog

[Türkçe](../../docs/kayitlar/olay-katalogu.md)

Easy2Patch writes every noteworthy situation as an **event** with a fixed ID. The same event ID is used in the records in the interface, in the log files (as `[E1234]`), in the Windows Event Log and in SIEM messages. You can therefore search for an event by the same number in every channel and build your SIEM and alert rules on that number. Event IDs are assigned once and do not change between versions.

## ID ranges

The first digit of the event ID indicates the level:

| Level | ID range |
|---|---|
| **Information** | 1001–3000 |
| **Warning** | 3001–5000 |
| **Error** | 5001–7000 |
| **Critical** | 7001–9000 |

Within each level, every category uses its own block:

| Category | Information | Warning | Error | Critical |
|---|---|---|---|---|
| Catalog | 1001–1098 | 3001–3098 | 5001–5098 | 7001–7098 |
| Publishing | 1101–1198 | 3101–3198 | 5101–5198 | 7101–7198 |
| Deployment | 1201–1298 | 3201–3298 | 5201–5298 | 7201–7298 |
| Schedule and jobs | 1301–1398 | 3301–3398 | 5301–5398 | 7301–7398 |
| Identity and sign-in | 1401–1498 | 3401–3498 | 5401–5498 | 7401–7498 |
| Settings | 1501–1598 | 3501–3598 | 5501–5598 | 7501–7598 |
| Maintenance | 1601–1698 | 3601–3698 | 5601–5698 | 7601–7698 |
| License | 1701–1798 | 3701–3798 | 5701–5798 | 7701–7798 |
| Connection | 1801–1898 | 3801–3898 | 5801–5898 | 7801–7898 |
| Certificate | 1901–1998 | 3901–3998 | 5901–5998 | 7901–7998 |
| Notification | 2001–2098 | 4001–4098 | 6001–6098 | 8001–8098 |
| Audit integrity | 2101–2198 | 4101–4198 | 6101–6198 | 8101–8198 |
| CVE (formerly Defender / CVE) | 2201–2298 | 4201–4298 | 6201–6298 | 8201–8298 |
| Custom application | 2301–2398 | 4301–4398 | 6301–6398 | 8301–8398 |
| System | 2401–2498 | 4401–4498 | 6401–6498 | 8401–8498 |
| Ring deployment | 2501–2598 | 4501–4598 | 6501–6598 | 8501–8598 |

The ID ending in **xx99** in each block (e.g. 1199, 3199, 5199) is the **general diagnostics** event of that category: detailed diagnostic lines that are not yet tied to an event of their own are written with this ID.

In the Connection category, the events for the Intune app registration and client secret rotation are in a separate range: Information 1885–1897, Warning 3885–3897, Error 5885–5897, Critical 7835–7844. These events never contain the value of the client secret or a token; only the key ID, dates, application / tenant ID, permission names and counts are written.

## Sending events

You set per event which events are sent to the Windows Event Log, to SIEM and to alert rules on the **Settings › Logging & Integrations › Event catalog** page ([Event catalog settings](../ayarlar/gunluk-ve-entegrasyonlar/olay-katalogu-ayarlari.md)). On the same page you can see the fields each event carries and an example in Event Log and CEF format, and you can send a test event.

> [!NOTE]
> The list below is taken from the event catalog of the installed version. You can always see the current list of your installation on the **Event catalog** settings page.

## Events

### Catalog

| ID | Level | Event | Description |
|---|---|---|---|
| 1001 | Information | Catalog sync started | Catalog sync (full or delta) was started. |
| 1002 | Information | Catalog sync completed | The catalog was downloaded and imported into the database successfully. |
| 1003 | Information | New catalog version found | The online catalog version is newer than the local version. |
| 1004 | Information | Catalog up to date | The catalog version matches the online version; no import was performed. |
| 1005 | Information | Catalog sync waits for publishing to finish | Publishing is running on a channel, so the catalog sync was held; it starts when publishing finishes. |
| 1020 | Information | Catalog package retrieved | The catalog package was downloaded from the catalog service. |
| 1021 | Information | Catalog package extracted | The downloaded catalog package (zip and cab) was extracted. |
| 1022 | Information | Catalog import step completed | A step of importing the catalog data into the database completed. |
| 1023 | Information | Store apps catalog synchronized | The Store step of the catalog sync downloaded, checked and accepted a new Store apps catalog. |
| 1024 | Information | Store apps catalog up to date | The Store step of the catalog sync found that the published Store catalog is the accepted one; nothing was downloaded. |
| 1060 | Information | Catalog source read | Products, applications, SDP files, superseded versions, certificates and Defender data were read from the live catalog source for the sync (detail line). |
| 1061 | Information | Optional catalog step skipped | An optional step of the catalog sync or of the catalog status failed and was skipped; the operation continued without it (detail line). |
| 1062 | Information | First catalog sync requested | The catalog does not exist yet (first installation); the first sync was requested through the same path as a manual sync. If the catalog is still empty it is requested again at growing intervals. |
| 1080 | Information | Product list prepared | The product list of a channel was recalculated for the cache (with stage durations). |
| 1081 | Information | Channel status could not be refreshed | The connection status or the SCCM site code of a channel could not be refreshed in the background. |
| 1082 | Information | Product icon cannot be shown | The format of the stored product icon was not recognized or its preview could not be created; no icon is shown. |
| 1083 | Information | Product details read incompletely | A piece of the product details (description or update information) could not be read; the details are shown without it. |
| 1084 | Information | Duplicate publish plan entries cleaned up | While the channel's publish plan was written, extra entries of the same product, entries marked as deleted or entries without a product were removed; the products in the plan did not change and no action is needed. |
| 3001 | Warning | Catalog outdated | The local catalog version is behind the online version. |
| 3002 | Warning | Catalog sync skipped | The request was skipped because another sync is in progress. |
| 3003 | Warning | Catalog sync started while publishing | The catalog sync waited the longest allowed time for publishing to finish and was started while publishing was still running, so the catalog does not fall behind. |
| 3020 | Warning | Background service not running | The Easy2Patch Worker service is not running, so the catalog sync ran inside the web request. |
| 3021 | Warning | License not valid; catalog not synchronized | The catalog sync was not run because the license has expired, is disabled or is missing; the previous catalog stays in use. |
| 3023 | Warning | Store apps catalog not synchronized | The Store step of the catalog sync could not get or did not accept a new Store apps catalog; the previous Store catalog stays in use. |
| 3060 | Warning | Catalog sync could not read data | The catalog sync could not read optional data (superseded versions cache, CVE intelligence) and continued without it. |
| 3061 | Warning | Catalog sync could not write data | The catalog sync could not write a side record (superseded versions cache, CVE intelligence cache, sync state); the sync result is not affected. |
| 3062 | Warning | Superseded versions could not be read live | The superseded versions for the product details could not be read live from the catalog source; the source is not tried for a while. |
| 3063 | Warning | Catalog sync plan has warnings | The catalog sync plan was built with warnings (for example the license type could not be determined, Defender data was incomplete or an invalid certificate was skipped). |
| 3064 | Warning | First catalog sync check failed | The check whether the catalog exists and whether the first sync is needed failed (for example the database could not be reached); the check is retried in one minute. |
| 3080 | Warning | Product list data incomplete | A part of the product list (categories, CVE summary, device counts …) could not be read; the list is shown without it. |
| 3081 | Warning | Product list warm-up stopped | The background task that precomputes the product lists stopped with an unexpected error; lists are computed on the first request. |
| 3082 | Warning | SCCM deployment targets not read | SCCM collections, distribution point groups or distribution points could not be read from the SCCM database; they are not shown in the selection list. |
| 3083 | Warning | Product history read incompletely | Part of the product history (publish history, versions on the target, older versions) could not be read; the history is shown without it. |
| 3084 | Warning | Product lists not refreshed: database unreachable | The product lists could not be refreshed because the Easy2Patch database cannot be reached; the last successful list is still shown. The warning is written at most once every few minutes. |
| 3085 | Warning | Product list ring information not read | The current ring assignment of a product list page could not be read; the list was shown with the cached ring information (the ring column may be a few minutes old). |
| 3086 | Warning | Deployment status not read | The deployment status page of a product could not read the device states from SCCM or from the Intune snapshot; the page shows the last successful view (marked as stale) or 'could not be read'. |
| 5001 | Error | Catalog download failed | Catalog download or validation failed. |
| 5002 | Error | Catalog import failed | Catalog data could not be written to the database. |
| 5003 | Error | Catalog signature invalid | The checksum/signature of the downloaded catalog could not be verified. |
| 5020 | Error | Catalog package could not be extracted | The downloaded catalog package could not be extracted or the extracted files could not be copied to the catalog folder. |
| 5060 | Error | Catalog sync failed | The catalog sync (in package mode or before the source was selected) stopped with an unexpected error; the previous catalog stays in use. |
| 7001 | Critical | Catalog integrity broken | The local catalog tables are inconsistent; a full sync is required. |

### Publishing

| ID | Level | Event | Description |
|---|---|---|---|
| 1101 | Information | Publishing started | Publishing was started for a channel. |
| 1102 | Information | Product published | A single product was published to the target system successfully. |
| 1103 | Information | Publishing completed | Channel publishing finished, with summary counts. |
| 1104 | Information | Product skipped | The product was skipped because it is already up to date or out of scope. |
| 1105 | Information | Channel lock acquired | The channel lock for publishing was acquired. |
| 1106 | Information | Channel lock released | Publishing finished; the channel lock was released. |
| 1107 | Information | Product marked as expired | The product was marked as expired (expired/declined) in the target system. |
| 1108 | Information | Product removed from target | The product and its related objects were removed from the target system. |
| 1109 | Information | Product added to schedule | The product was added to the scheduled publishing plan. |
| 1110 | Information | Product removed from schedule | The product was removed from the scheduled publishing plan. |
| 1111 | Information | Older versions retired (WSUS) | Older versions still live in WSUS were superseded or expired. |
| 1112 | Information | Older version retirement started (WSUS) | A job to supersede or expire the older versions still live in WSUS was started. |
| 1113 | Information | Product publish started | Publishing of a single product started (detail line). |
| 1114 | Information | Product resolved in catalog | The catalog entry and package information of the product were found (detail line). |
| 1115 | Information | Channel product list read | The catalog product list of the channel was read (detail line). |
| 1116 | Information | Tracking records synchronized | Local tracking records were synchronized with the target system (detail line). |
| 1117 | Information | Downloaded content reused | The product content was already downloaded and was not downloaded again (detail line). |
| 1118 | Information | Content downloaded | The product content was downloaded and verified (detail line). |
| 1119 | Information | Publishing waited for the catalog sync | Publishing was held while the catalog sync was writing catalog data; it started when the sync finished. |
| 1120 | Information | Previous SCCM application retired | The previous SCCM application of the product was retired after the new version was published. |
| 1121 | Information | Content copied to the content share | The product content was copied to the SCCM content share (detail line). |
| 1122 | Information | SCCM application placed in a console folder | The published SCCM application was placed in a folder under Applications in the console (detail line). |
| 1123 | Information | New SCCM application supersedes the previous version | The new application was created so that it supersedes the deployment types of the previous version; the previous version is upgraded on clients, not uninstalled. |
| 1124 | Information | SCCM application information updated | The package stayed the same but the application information (name, description, icon, version, language entries) changed; only the information of the SCCM application was updated, content and deployments were not changed. |
| 1125 | Information | Global condition of the Update option written | The SCCM global condition of the Update option (NeedUpdate requirement) was created or updated with the new script (detail line). |
| 1126 | Information | SCCM adoption candidate adopted | An SCCM application with an Easy2Patch trace but no stamp was taken into the product's tracking record after approval; the stamp is written to the application description at the next publish. |
| 1127 | Information | SCCM duplicate application retired | A duplicate SCCM application without a tracking record and without deployments was retired after approval. |
| 1128 | Information | SCCM adoption candidate left untouched | A "do not touch" decision was saved for an SCCM application with an Easy2Patch trace; the publish gate and the adoption candidates skip it from now on. |
| 1129 | Information | Easy2Patch 3 mapping file imported | The Easy2Patch 3 product to SCCM application mapping was imported: rows verified in SCCM and in the catalog were taken into tracking; tracked products were not overwritten. The stamp is written at the next publish. |
| 1140 | Information | Sending update package to WSUS | The software update package of the product is being sent to WSUS for signing and publishing (detail line). |
| 1141 | Information | SUSDB updated | After publishing, the local publishing state in the WSUS database (SUSDB) was updated. |
| 1142 | Information | Waiting before synchronization | Waiting before the software update synchronization is triggered (detail line). |
| 1143 | Information | Synchronization triggered | After publishing, the software update synchronization was started. |
| 1144 | Information | Superseded updates removed | Superseded Easy2Patch updates were deleted from WSUS. |
| 1145 | Information | WSUS cleanup completed | The WSUS server cleanup ran. |
| 1146 | Information | Updates deleted from WSUS | The updates of the selected products were deleted from WSUS. |
| 1147 | Information | WSUS customization applied | The product customization (detection rules, prerequisites, return codes, install arguments) was applied to the published update package (detail line). |
| 1148 | Information | Customization changed, publishing with a new identity | The current version is published in WSUS and its product customization changed since the last publish; the package is sent again with a new identity and supersedes the previous copy. |
| 1149 | Information | WSUS check after a timeout | The result of a WSUS publish that exceeded the per-product timeout was checked read-only in WSUS at the end of the same run. |
| 1160 | Information | Intune package created | The .intunewin package was created from the installer of the product (detail line). |
| 1161 | Information | Intune step completed | One of the steps that create the Intune application or upload its content completed (detail line). |
| 1162 | Information | Package uploaded to Azure Storage | The Intune package was uploaded to Azure Storage (detail line). |
| 1163 | Information | New Intune content version created | The existing content in Intune could not be read; a new content version was created and the package was uploaded without comparison (detail line). |
| 1164 | Information | Intune content unchanged | The content in Intune matches the new package; the content was not uploaded again (detail line). |
| 1165 | Information | Selected products not published to Intune | Some products selected for removal have no Intune application; they were skipped. |
| 1166 | Information | Intune tracking cleanup skipped | Intune returned no Win32 applications; no tracking record was deleted (detail line). |
| 1167 | Information | New Intune version supersedes the previous one | The new version of a ring-managed product was published as a separate Intune application; the previous version stays in Intune and the new version upgrades it without uninstalling it. |
| 1168 | Information | Old Intune version cleaned up | An old Intune version of a ring-managed product that is outside the retention limit and not used by any ring was deleted. |
| 1169 | Information | Intune adoption candidate adopted | An untracked Intune application with an Easy2Patch trace was taken into the product's tracking record after approval; the Easy2Patch stamp was written to the application notes and its assignments did not change. |
| 1170 | Information | "Not mine" decision for an Intune adoption candidate | A "Not mine" decision was saved for an Intune application with an Easy2Patch trace; the application is no longer shown in the adoption candidates of this product. |
| 1171 | Information | Easy2Patch 3 Intune tracking file imported | The Easy2Patch 3 product to Intune application tracking file was imported: rows verified in Intune and in the catalog were taken into tracking and the Easy2Patch stamp was written; tracked products were not overwritten and assignments did not change. |
| 1180 | Information | Existing SCCM application reused | SCCM had an application of the product with the same Easy2Patch stamp and version but without a tracking record (an earlier publish created it but could not write the tracking record); no new application was created so that no duplicate is made, and the existing application was taken into tracking. |
| 1190 | Information | Store apps plan started | The methods of the Store apps plan on this channel started to be sent one after the other under the channel's ticket and channel lock. |
| 1191 | Information | Store apps plan finished | The methods of the Store apps plan on this channel finished; result counts of the methods. |
| 1192 | Information | Store package being prepared | The packages of a Microsoft Store app (the app and its dependencies) are being downloaded or taken from the cache, and its installation package is being prepared. |
| 1193 | Information | Store package prepared | The installation package of a Microsoft Store app was prepared: file count, size, the downloaded part and the part from the cache, duration. |
| 3101 | Warning | Publishing skipped: channel locked | Publishing was not started because the channel is locked. |
| 3102 | Warning | Retrying product publishing | The product could not be published on the first attempt; retrying. |
| 3103 | Warning | Partial publishing | Publishing completed, but some products failed. |
| 3104 | Warning | Lock forcibly removed | A stuck channel lock was released manually. |
| 3105 | Warning | Retrying content download | Content download failed on the first attempt; retrying. |
| 3106 | Warning | Publishing nearing timeout | Publishing time exceeded 80% of the configured timeout. |
| 3107 | Warning | Older version retirement partial (WSUS) | Some older versions could not be superseded or expired. |
| 3108 | Warning | Run cancelled | The publish or deploy run was cancelled; the remaining products were not processed. |
| 3109 | Warning | Run not started: precondition not met | The publish or deploy run was not started because a precondition is not met; user action is required. |
| 3110 | Warning | Tracking synchronization incomplete | Tracking records could not be fully synchronized with the target system; publishing continued with the existing records. |
| 3111 | Warning | Publish history entry not saved | The publish history entry of the product could not be saved; the publish result is not affected. |
| 3112 | Warning | Product deployment settings unavailable | Product-level deployment settings could not be read; the general settings were used. |
| 3113 | Warning | Content hash mismatch | The downloaded file does not match the catalog hash (SHA-1 or SHA-256); it is downloaded again. |
| 3114 | Warning | Catalog products without mapping | Some catalog products have no channel mapping and are not listed. |
| 3115 | Warning | Publishing started during the catalog sync | Publishing waited the longest allowed time for the catalog sync to finish and started while the sync was still running. |
| 3116 | Warning | Product left out of publishing during another operation | An expiry, removal or adoption was running for the product, so publishing did not pick it up; it can be published again when the operation finishes. |
| 3117 | Warning | Content SHA-256 hash does not match the catalog | The SHA-256 hash of the published file does not match the value in the package information (SDP AdditionalDigest); clients may get 0x80246002 (WU_E_DM_INCORRECTFILEHASH) while downloading. |
| 3118 | Warning | Content hash could not be verified | The published file's hash could not be fully verified (no SHA-256 in the package information, the hash could not be computed, the cached file is stale, or the file is missing); the content may still have been published. |
| 3119 | Warning | Source does not support resuming | The download source ignored the partial download request and sent the whole file; if the connection drops, the download starts over. For large files and unreliable lines, check that the proxy allows partial downloads. |
| 3120 | Warning | Untracked SCCM application adopted | An SCCM application carrying the Easy2Patch stamp but missing from tracking was adopted; no duplicate application was created. |
| 3121 | Warning | Deployment type content path invalid | The content folder of a deployment type is not a UNC path; the remaining deployment types were not adjusted. |
| 3122 | Warning | SCCM tracking sync stopped | An implausible share of the tracking records would have been removed; the synchronization was cancelled and no record was deleted. User action required. |
| 3123 | Warning | SCCM application not placed in a console folder | The published SCCM application could not be placed in a console folder (folder creation or move permission); the publish was not affected. |
| 3124 | Warning | Untracked SCCM applications cannot be looked up | Because no SCCM database connection is defined, existing SCCM applications cannot be looked up for products without a tracking record; a lost tracking record can lead to a duplicate application. |
| 3125 | Warning | Published SCCM application matched by title | The SCCM helper did not return the identity of the created application; it was matched by title (applications tracked by other products excluded). |
| 3126 | Warning | SCCM tracking recovery summary | Easy2Patch applications without a tracking record were evaluated during synchronization: adopted, duplicates, product missing from the catalog, unreadable and unstamped applications awaiting an adoption decision. |
| 3127 | Warning | SCCM application not deleted because it is in use | The application has a deployment, an application that supersedes or depends on it, a task sequence that uses it, or its usage could not be read; it was not deleted. |
| 3128 | Warning | Retired application is used by task sequences | The retired SCCM application is used in task sequences; the task sequences keep installing the previous version. Task sequences are not changed. User action required. |
| 3129 | Warning | Supersedence could not be set | The new SCCM application could not be set to supersede the previous version; it was created without supersedence. |
| 3130 | Warning | SCCM script published unsigned | A script could not be signed with the selected code signing certificate; the product was published with the unsigned script and will be signed on the next publish. User action required. |
| 3131 | Warning | SCCM scripts will be unsigned | No code signing certificate is selected or it cannot be used for script signing; SCCM scripts go unsigned in this publish. |
| 3132 | Warning | SCCM application information not updated | The package stayed the same but the application information changed; the information of the SCCM application could not be updated. The next publish tries again. |
| 3133 | Warning | SCCM application not found | The application published by Easy2Patch no longer exists in SCCM (it may have been deleted outside Easy2Patch); the row status was set to Not published. |
| 3134 | Warning | SCCM application saved without an icon | The product icon could not be converted into an image SCCM accepts; the application was created or updated without an icon and the publish went on. User action required. |
| 3135 | Warning | Many products not found in SCCM | An implausible share of the tracked products was not found in SCCM at the same time and had not been removed by Easy2Patch; they keep their last known status until a later check confirms it. Products Easy2Patch removed itself are not counted. |
| 3136 | Warning | SCCM state reconciliation could not read SCCM | Applications and deployments could not be read from the SCCM database; the last known states are kept. |
| 3137 | Warning | Global condition not recorded in Easy2Patch | The global condition of the Update option was written in SCCM but could not be recorded in Easy2Patch; the publish completed and the record is written again on the next publish. |
| 3138 | Warning | Global condition not deleted | While an old version was deleted, the SCCM global condition of the Update option could not be deleted (another application may reference it); it was left in SCCM. |
| 3139 | Warning | Deployed SCCM application not found | The SCCM application of a version that Easy2Patch deployed (or that a ring rollout uses) no longer exists (it may have been deleted outside Easy2Patch); the tracking record was removed and the product row shows a warning. User action required. |
| 3140 | Warning | Automatic synchronization is off | No synchronization was triggered after publishing; the updates appear after the next scheduled synchronization. |
| 3141 | Warning | Some updates could not be deleted from WSUS | Some updates of the selected products could not be deleted from WSUS. |
| 3142 | Warning | Some superseded updates could not be removed | Some superseded Easy2Patch updates could not be deleted from WSUS. |
| 3143 | Warning | SUSDB update incomplete | The SUSDB publishing state was updated incompletely because the package of some products could not be read. |
| 3144 | Warning | Customization not applied to this version | A part of the product customization could not be applied to the published version; the package was published with the catalog value for that part. |
| 3160 | Warning | Intune application modified in Intune | The published Intune application was modified in Intune after publishing; the product is published again and those changes are overwritten. |
| 3161 | Warning | Intune content upload retried | A part of the package could not be uploaded to Azure Storage; it is retried. |
| 3163 | Warning | Tracked Intune application not found | The Intune application of the tracking record no longer exists in Intune; the product is published again. |
| 3165 | Warning | Installation identity unavailable | The Easy2Patch installation identity could not be read, so the Intune ownership stamp was not written or untracked applications were not adopted. |
| 3167 | Warning | Intune tracking recovery summary | Stamped Intune applications of this installation without a tracking record were adopted or left for review; deleted tracking records were restored when their application is still in Intune. |
| 3168 | Warning | Installed-device counts unavailable | The detected applications could not be read from Intune; the product list shows 0 installed devices. |
| 3169 | Warning | Old Intune version not deleted | An old Intune version of a ring-managed product outside the retention limit could not be deleted; the application stays in Intune and the deletion is retried on the next publish. |
| 3170 | Warning | Intune application awaits adoption | Intune has an application of the product with an Easy2Patch trace but without a stamp or tracking record; no new Intune application was created so that no duplicate is made. The decision is made in Adoption candidates. |
| 3171 | Warning | Intune awaiting-match status could not be cleared | An Intune adoption (Adoption candidates decision or Easy2Patch 3 tracking file import) was saved, but the Awaiting match status on the product row could not be cleared; it clears at the next publish. |
| 3180 | Warning | SCCM application awaits adoption | SCCM has an application of the product with an Easy2Patch trace but without a stamp or tracking record; no new application was created so that no duplicate is made. The decision is made in Adoption candidates. |
| 3181 | Warning | Duplicates of the same version in SCCM | SCCM had several applications of the product with the same Easy2Patch stamp and version but without a tracking record; the most recently modified one was taken into tracking, the others are duplicates of the same version. User action required. |
| 3182 | Warning | Existing SCCM application could not be searched | Before a new SCCM application was created, the search for an existing application with the same stamp and version failed (SMS Provider / WMI error); the publish was not stopped and a new application was created. |
| 3183 | Warning | Awaiting-match status could not be cleared | Adoption (Adoption candidates decision or Easy2Patch 3 map import) was saved, but the Awaiting match status on the product row could not be cleared; it clears at the next publish. |
| 3184 | Warning | Reused application has no supersedence rule | No new application was created; the existing application in SCCM was reused, and it has no supersedence rule for the previous version or the rule could not be read. The publish continued. User action required. |
| 3185 | Warning | SCCM scripts could not be re-signed | The scripts of the tracked SCCM application could not be re-signed (for example, the timestamp server could not be reached); the overwrite that was only for the signature was not done, no new revision or new application was created. The application stays tracked; signing is retried on the next runs. User action required. |
| 3190 | Warning | Store package preparation took long | Downloading the packages of a Microsoft Store app and preparing its installation package took longer than the threshold; publishing continues. If it is often slow, check the proxy server and the network speed. |
| 3191 | Warning | Store app not found on the target | The Microsoft Store app published by Easy2Patch no longer exists in SCCM or Intune (it may have been deleted outside Easy2Patch); the method was marked Not on target. A method in the plan is published again by the next scheduled run. |
| 5101 | Error | Product publishing failed | The product could not be published to the target system. |
| 5102 | Error | Publishing failed | Channel publishing ended with an error. |
| 5103 | Error | Content download failed | The product content could not be downloaded or its checksum did not match. |
| 5104 | Error | Signing failed | The package could not be signed. |
| 5105 | Error | Product could not be expired | The product expire/decline operation returned an error. |
| 5106 | Error | Product could not be removed | The product could not be removed from the target system. |
| 5107 | Error | Older versions could not be retired (WSUS) | Superseding or expiring the older versions in WSUS failed. |
| 5108 | Error | Publish preparation failed | Publishing stopped at a preparation step before any product was processed. |
| 5109 | Error | Product publish timed out | Publishing of the product exceeded the per-product timeout. |
| 5110 | Error | Product list could not be loaded | The product list of the channel could not be loaded. |
| 5120 | Error | Previous SCCM application could not be retired | The previous SCCM application of the product could not be retired; the new version was not published. |
| 5121 | Error | Published application not found in SCCM | The product was published to SCCM, but the new application could not be found or recorded for tracking. |
| 5122 | Error | Content could not be copied to the content share | The product content or the deployment tool files could not be copied to the SCCM content share. |
| 5123 | Error | Existing SCCM applications could not be read | The existing SCCM applications could not be read for a product without a tracking record; the product was skipped because creating a new application could have produced a duplicate. |
| 5124 | Error | Stamped SCCM application could not be tracked | An SCCM application carries the stamp of the product but could not be taken into tracking; no new application was created. |
| 5125 | Error | Previous SCCM application not retired after publishing | The new version was published but the previous SCCM application could not be retired; both versions may stay active. |
| 5126 | Error | SCCM delivery options could not be read | The delivery option of the products (Application / Update) could not be read; the publish run was stopped so that a product set to Update is not sent as an Application to devices without the product. |
| 5127 | Error | Requirement of the Update option could not be created | The NeedUpdate requirement script of the Update application could not be produced from the catalog script; the Update application was not published, the Application option is not affected. |
| 5141 | Error | SUSDB could not be updated | After publishing, the local publishing state in the WSUS database (SUSDB) could not be updated. |
| 5142 | Error | Synchronization could not be triggered | After publishing, the software update synchronization could not be started. |
| 5143 | Error | Superseded updates could not be removed | The cleanup of superseded Easy2Patch updates failed. |
| 5144 | Error | WSUS cleanup failed | The WSUS server cleanup could not be run or returned an error. |
| 5145 | Error | Update list could not be read from WSUS | The update list on the WSUS server could not be read. |
| 5146 | Error | Update package details unavailable | The software update package (SDP) details of the product could not be read. |
| 5147 | Error | Updates could not be deleted from WSUS | The updates of the selected products could not be deleted from WSUS. |
| 5148 | Error | WSUS unreachable, publishing stopped | The WSUS service could not be reached for several products in a row (connection error or timeout); publishing stopped before the remaining products were sent. |
| 5149 | Error | WSUS rejected the publish | The WSUS publishing service (SDK) refused to publish the package; the cause (content hash, signature, content file or an SDK internal error), the SDK exception type and the HResult were recorded. |
| 5160 | Error | Intune application state unknown; product skipped | The tracked Intune application could not be read; the product was skipped in this run so that no duplicate is created. |
| 5161 | Error | Intune tracking record not saved | The product was published to Intune, but its tracking record could not be written to the database. |
| 5162 | Error | Intune application update failed | The application in Intune could not be updated to the new version; the application and its assignments are still in place. When the update stopped halfway, the application may show the new version number with the old content; publishing it again completes it. |
| 5163 | Error | Intune package could not be created | The .intunewin package or its content (installer file, deployment tool) could not be prepared. |
| 5164 | Error | Intune application could not be created | The application could not be created in Intune, or the package could not be uploaded and committed. |
| 5165 | Error | Intune application data could not be read | The Intune application list or application details could not be read from Microsoft Graph. |
| 5166 | Error | Intune application could not be adopted | The tracking record of a stamped Intune application without tracking could not be written. |
| 5167 | Error | Intune product publish timed out; run stopped | Publishing the product exceeded the per-product timeout; the Intune run was stopped for safety and the remaining products were not processed. |
| 5168 | Error | Previous Intune app not removed; product not published | In the remove-and-republish mode the previous Intune application could not be deleted; the product was not published in this run so that no second application with the same name is created. |
| 5169 | Error | Existing Intune app not verified; product skipped | For a product without a tracking record it could not be verified in this run whether Intune already holds an application of this product; no new application was created so that no duplicate is produced. |
| 5170 | Error | New Intune version rolled back; previous version kept | A step after the new version application of a ring-managed product was created failed; the new application was deleted, the previous version and its assignments are unchanged. |
| 5171 | Error | New Intune version not rolled back; duplicate prevented | A step of the new version application of a ring-managed product failed and the application could not be deleted; the previous version was kept and no new application is created for the product until this one is deleted. |
| 5172 | Error | Pending Intune version still not deleted; product skipped | The new version application that could not be rolled back in an earlier run could not be deleted in this run either; the product was not published so that no duplicate is created. |
| 7101 | Critical | Publishing inconsistency | Objects in the target system do not match the local records. |
| 7102 | Critical | Duplicate publishing detected | Two simultaneous publishing runs were detected for the same channel. |

### Deployment

| ID | Level | Event | Description |
|---|---|---|---|
| 1201 | Information | Deployment created | A deployment was created for the target collection/group. |
| 1202 | Information | Content distributed | Content was sent to the distribution points. |
| 1203 | Information | Deployment removed | The deployment was removed from the target system. |
| 1204 | Information | Old version cleaned up | An old version was deleted together with its deployments under the keep-last-N-versions rule. |
| 1205 | Information | Existing deployments kept | The product was updated; existing deployments / assignments were kept unchanged as configured. |
| 1206 | Information | Product already deployed | The product is already deployed to the target; nothing was done. |
| 1207 | Information | Deployment setting not applied to this version | This version of the product was published earlier; deployment setting changes apply to new versions only, so the existing deployment state was not changed. |
| 1208 | Information | Failed deployment being retried | The deployment (assignment) requested at the version's first publish had failed; the scheduled run retries it. The result is written as a separate deployment event. |
| 1220 | Information | Previous version's deployments copied to the new version | In retire + new mode the deployments of the previous version were created with the same settings on the new SCCM application before the previous version was retired; collections the new version was already deployed to were skipped. |
| 1260 | Information | Intune assignment targets resolved | The Entra ID groups, the intent and the end-user notifications of the assignment were resolved (detail line). |
| 3201 | Warning | Deployment target not found | The collection/group in settings does not exist in the target system; deployment skipped. |
| 3202 | Warning | Distribution point not found | The distribution point in settings does not exist in SCCM. |
| 3203 | Warning | Process conflict: postponed | The user postponed the installation. |
| 3204 | Warning | Deployment skipped: no target | The product was published without deployment because no target collection / group is set; user action is required. |
| 3205 | Warning | Deployment skipped: product not published | The product was not deployed because it is not published in the target system; user action is required. |
| 3206 | Warning | Deployment skipped: opposite deployment on the target | The deployment was not sent because the target collection / group has a deployment (assignment) with the opposite action and removing it was not confirmed; the existing deployment was not changed; user action is required. |
| 3207 | Warning | Uninstall skipped: empty direct command (~) | The uninstall deployment was not sent because the product's uninstall command is set to an empty direct command (~); user action is required. |
| 3208 | Warning | Deployment state kept on republishing the same version | While the same version was republished, the deployment state of the previous application could not be read or the new application could not have been deployed; the deployment was not changed and the previous application is kept. |
| 3220 | Warning | Target collections not found in SCCM | Some target collections from the settings do not exist in SCCM; they are skipped in this run. User action required. |
| 3221 | Warning | Deployment made outside Easy2Patch found | The application has an SCCM deployment that is not in the Easy2Patch records; the row status was set to Deployed. |
| 3222 | Warning | Previous version kept: new version not deployed | The new version could not be deployed to any collection, so the previous SCCM version was not retired and the old-version cleanup did not run; the previous version and its deployments stay active. User action required. |
| 3223 | Warning | Deployment waits for content | The application was not deployed because its content has not been sent to the distribution points yet (post-publish steps incomplete); content distribution is completed by the next publish run of the product. User action required. |
| 3224 | Warning | Deployment queue wait exceeded | The deployment stage of the product waited for the whole wait time for another running send of the same product and continued without the queue; the SCCM helper lock and its check before writing still prevent a second deployment on the same collection. |
| 3260 | Warning | Intune target groups not found | Some groups of the Intune assignment settings were not found in Entra ID; no assignment is made to them. |
| 5201 | Error | Deployment could not be created | An error occurred while creating the deployment for the target. |
| 5202 | Error | Content could not be distributed | Content could not be sent to the distribution points. |
| 5203 | Error | Deployment could not be removed | The deployment could not be removed from the target system. |
| 5204 | Error | Product deployment timed out | Deployment of the product exceeded the per-product timeout. |
| 5205 | Error | Product deployment failed | The product could not be deployed to the target. |
| 5206 | Error | Deployment run failed | The deployment run stopped with an unexpected error. |
| 5220 | Error | Existing deployments not removed on overwrite | The existing SCCM deployments could not be removed while the application was overwritten; earlier deployments may stay active. |
| 5221 | Error | Deployment not copied to the new version | A deployment of the previous version to a collection could not be created on the new SCCM application; the previous version was not retired so that the collection is not left without a deployment. |
| 5222 | Error | Deployments of the previous version could not be read | In retire + new mode the deployments of the previous version could not be read for copying to the new version; the previous version was not retired so that its deployments are not lost. |
| 5260 | Error | Intune product deployment timed out; run stopped | Deploying the product exceeded the per-product timeout; the Intune run was stopped for safety and the remaining products were not processed. |

### Schedule

| ID | Level | Event | Description |
|---|---|---|---|
| 1301 | Information | Channel schedule updated | The scheduled publishing plan of a channel was changed. |
| 1302 | Information | Schedule triggered manually | The channel schedule was triggered with 'Run now'. |
| 1340 | Information | Channel lock force-released (detail) | A stuck channel lock and the pending records of the publish log were closed forcibly (detail line; the audit trail records the user action). |
| 1341 | Information | Channel run started | A channel run (publishing, expiry, removal, retiring older versions) was started in the background under the channel lock (detail line). |
| 1342 | Information | Channel run progress not saved | The progress record (lock, ticket, live notification) of the running channel run could not be written; the run continues (detail line). |
| 1343 | Information | Live notification bridge off | The live notification bridge from the Worker to the application is not configured; progress of jobs in the Worker is not pushed to browsers. |
| 1344 | Information | Live notification not delivered | A live notification (publishing progress, lock, job status, notification) could not be delivered; the page is updated on the next refresh (detail line). |
| 1345 | Information | Channel plan applied to jobs | The saved channel plan was applied to the Worker jobs (scheduled publishing) (detail line). |
| 1346 | Information | Job list unavailable | The Worker job list could not be read; the schedule page shows an empty list (detail line). |
| 1347 | Information | Report cache warmed up | The selected reports were run with default parameters and written to the result cache (detail line). |
| 1348 | Information | Running jobs cancelled at shutdown | Jobs that were running while the scheduler (web application or separate Easy2Patch Worker service) stopped were cancelled; their runs were closed as stopped and their leases released. |
| 1349 | Information | Job catalog synchronized | At start-up the scheduler added the missing rows of the known jobs to the job table (verbose entry). |
| 1350 | Information | Optional job step skipped | An optional step of the job scheduler (closing stale commands, writing progress, refreshing settings, heartbeat) failed and was skipped (verbose entry). |
| 1351 | Information | Job command processed | The scheduler processed a queued job command (run now, cancel, reschedule) (verbose entry; the request is in the audit trail). |
| 1352 | Information | Job skipped | The pre-check of the job reported that this run is not needed or the job finished as skipped (verbose entry). |
| 1353 | Information | Job running on another instance | The lease of the job is held by another scheduler instance; this round was skipped (verbose entry). |
| 1354 | Information | Job ended with an error (detail) | The run of the job ended with an unexpected error; details and the exception are here, the error event that reaches alerts comes from the job failure monitor (5302). |
| 1355 | Information | Publish will run when the channel is free | An automatic publish run that came due was put on hold because another publish is running on the channel; it runs once right after the channel lock is released (no time limit, the run is not skipped). |
| 1356 | Information | Waiting publish started | The channel lock was released; the automatic publish run that was waiting for the channel has started. |
| 1357 | Information | Interrupted job rescheduled | A scheduled job run that was cancelled while the scheduler stopped, or cut off because its process was terminated, was rescheduled right away; in the new process it runs once more under the start-up wait and the missed-run rule. Publishing jobs are not covered; it applies at most twice a day per job. |
| 1358 | Information | Failed job will be retried | A scheduled job run failed; the job is retried the same day after a set time (at most the defined number of attempts per day). Skipped runs (for example automatic sync turned off, license) are not retried. |
| 1359 | Information | Job run passed while the application was stopped | The run time of a job passed while the application (and its scheduler) was stopped, for example during an update or an IIS restart; at start-up it was run once with a delay or moved to its next run (for a job that runs at least hourly, or the catalog sync, which by design is not run late at start-up). No action is needed (detail line). A missed publishing run and a longer job (the catalog sync included) skipped without running because its delay exceeded twice its interval are still reported as warning 3353. |
| 1361 | Information | Scheduled report completed | A report schedule ran; the report was produced and delivered through the selected channels. |
| 1362 | Information | Scheduled report skipped | A report schedule ran but the report was not produced or not sent (e.g. the license does not cover the source of the report, no rows to send). |
| 1363 | Information | Report scheduler started | The report scheduler loaded the schedules and started (verbose entry). |
| 1364 | Information | Old report outputs cleaned up | Output folders of scheduled reports older than the retention period were deleted. |
| 1365 | Information | Report delivered to folder | The files of a scheduled report were copied to the delivery folder. |
| 1366 | Information | Old delivered file not deleted | A file in the delivery folder older than the retention period could not be deleted; it is retried at the next delivery (verbose entry). |
| 1367 | Information | Old report default written into schedules | The default value of a report parameter or the meaning of a selectable value changed; saved schedules received the old default or a value that keeps the old meaning as an explicit value, so the scope they send is unchanged. |
| 1380 | Information | Intune report data synced | The Intune data was read for the reports with every step; reports show the new snapshot. |
| 1381 | Information | Intune report data detail skipped | A side step that does not stop the sync could not be done (previous details, catalog matching, report caches or old run cleanup); the sync continues (detail line). |
| 1382 | Information | Dashboard Intune inventory refreshed from snapshot | The Intune device and software inventory of the home page was rewritten from the Intune report data (snapshot); the dashboard and the reports show the same numbers (detail line). |
| 1383 | Information | Dashboard Intune inventory source changed | The Intune inventory of the home page is now filled from another source: the Intune report data (snapshot) when it is enabled and fresh, otherwise the previous direct Graph read. |
| 3301 | Warning | Schedule empty | The schedule is enabled, but no products are selected. |
| 3302 | Warning | Job delayed | The job started later than scheduled. |
| 3320 | Warning | Legacy schedule row not synchronized | The global schedule row read by the legacy settings screen could not be synchronized with the channel plans; the channel plans remain in effect. |
| 3340 | Warning | Pending publish log records not closed | Pending records of the publish log could not be closed; the channel may appear locked for a while. |
| 3341 | Warning | Tracking sync after run failed | The tracking records could not be synchronized with the target system after the channel run; they are synchronized again on the next publishing run. |
| 3342 | Warning | Channel plans created with defaults | The existing schedule settings could not be read while the channel plans were created for the first time; the plans were created disabled. |
| 3343 | Warning | Initial channel plans not saved | The channel plans created for the first time could not be saved; they are created again on the next read. |
| 3344 | Warning | Channel enabled state not synchronized | The enabled / disabled state of the channel plans could not be written to the general settings; the channel plans stay in effect. |
| 3345 | Warning | Channel plan not applied to jobs | The saved channel plan could not be applied to the Worker jobs; the Easy2Patch Worker service applies it on the next synchronization. |
| 3346 | Warning | Channel runtime state unavailable | The plan product count or the last publishing state of the channel could not be read; the schedule page shows incomplete information. |
| 3347 | Warning | Plan run inside the application | The channel plan was started inside the application instead of the Easy2Patch Worker service (the Worker is not running or the command could not be written). |
| 3348 | Warning | Report cache warm-up partially failed | Some reports could not be run while warming up the report cache; these reports run live when first opened. |
| 3349 | Warning | Report bridge call failed | The Easy2Patch Worker service could not call the internal report endpoint of the application (report cache warm-up or scheduled report trigger); it retries in the next round. |
| 3350 | Warning | Job scheduler start-up cleanup | At start-up the scheduler released job leases left by the previous run and closed interrupted runs. |
| 3351 | Warning | Job run not closed | The result of a job run could not be saved or the job lease could not be released; the job can run again once the lease expires. |
| 3352 | Warning | Job not run in safe mode | The scheduler runs in safe mode; a due job was not run and was postponed to its next time (written once per job). |
| 3353 | Warning | Job run missed | The run time of a job passed and it could not run on time (the scheduler was delayed while the application was running, or a publishing job was missed); depending on the delay it was run once or skipped. A non-publishing job whose run time passed while the application was stopped writes detail line 1359 instead when it still ran late, runs at least hourly or is the catalog sync delayed by less than twice its interval. |
| 3354 | Warning | Job not available in this service | A job in the job table has no implementation in this version; it was postponed to its next time. |
| 3355 | Warning | Job pre-check failed | The check that runs before the job failed; the job was not run in this round and was postponed to its next time. |
| 3356 | Warning | Chained job not started | The job that should follow a finished job could not be started; it runs at its own time. |
| 3357 | Warning | Job lease not renewed | The lease of a running job could not be renewed; the cause comes from the state of the lease in the database (on another scheduler instance, released, or the database could not be read). |
| 3358 | Warning | Scheduler waiting for the database schema | The scheduler did not start the jobs because the database schema is not ready; it checks the schema again at intervals. |
| 3359 | Warning | Worker older than the database | The Easy2Patch Worker service is older than the database or the application; it runs no jobs (waits idle). Upgrade the Worker on this server to the application's version or stop it. |
| 3360 | Warning | Scheduled report completed with warnings | A report schedule ran but some steps reported warnings (e.g. the delivery of one channel failed, a dataset could not be read); details are in the schedule history. |
| 3361 | Warning | Scheduled report step retried | A step of a scheduled report (e-mail, Teams, folder delivery) failed with a transient error; it is retried after a short wait. |
| 3362 | Warning | Interrupted report runs closed | Scheduled report runs interrupted by the previous shutdown of the application were marked as failed. |
| 3363 | Warning | Scheduled report run missed | The run time of a report schedule passed while the application was stopped; per the misfire rule of the schedule it was run once or skipped. |
| 3364 | Warning | Report schedule overlapped | When a report schedule was due its previous run was still in progress; this run was skipped. |
| 3365 | Warning | Old report output not deleted | An output folder of a scheduled report older than the retention period could not be deleted; it is retried at the next cleanup. |
| 3366 | Warning | Report folder delivery failed | The files of a scheduled report could not be copied to the delivery folder or the delivery folder test failed. |
| 3367 | Warning | Old report default not written into schedules | A value that keeps the previous scope could not be written into saved schedules of report parameters whose definition changed (no backup could be taken or the schedule could not be saved). When the schedules run, the previous values are applied in memory and the scope sent is unchanged; only the schedule editor does not show the previous values. The step is retried at the next start. |
| 3380 | Warning | Intune report data partly synced | The Intune data was read but some steps could not be completed (mostly a missing permission in the app registration); reports use the remaining data and, for some tables, the previous data. |
| 3381 | Warning | Microsoft Graph throttled Intune requests | Microsoft Graph delayed many requests (429 / 503) while the Intune data was read; the sync took longer. |
| 3382 | Warning | Dashboard Intune software inventory kept | The detected software step of the Intune report data could not be completed; the Intune software inventory of the home page was not cleared and the previous content is still shown. |
| 5301 | Error | Schedule could not be run | The scheduled plan could not be triggered. |
| 5320 | Error | Schedule could not be registered | A schedule request from the legacy schedule endpoint could not be applied to the Worker job. |
| 5340 | Error | Channel run failed | The channel run (expiry, removal, retiring older versions) stopped with an unexpected error; products not yet processed were marked as failed. |
| 5341 | Error | Channel run not closed | The result of the channel run could not be saved or the channel lock could not be released; the channel may stay locked. |
| 5342 | Error | Job scheduler round failed | The job scheduler failed in a round; jobs may be delayed. The same error is written at most once every 5 minutes. |
| 5343 | Error | Job catalog not synchronized | At start-up the scheduler could not synchronize the job table with the known jobs; new jobs may not run. |
| 5344 | Error | Job command failed | A queued job command (run now, cancel, reschedule) failed; the command was closed with an error result. |
| 5360 | Error | Scheduled report failed | A report schedule ran but the report could not be produced or not delivered through any channel; details are in the schedule history. |
| 5361 | Error | Report scheduler failed | The report scheduler could not start or a scheduling round failed; scheduled reports may not be sent. The same error is written at most once every 5 minutes. |
| 5362 | Error | Scheduled report run stopped unexpectedly | A scheduled report run stopped with an unexpected error before its result was saved. |
| 5380 | Error | Intune report data could not be synced | Reading the Intune data failed; the data tables did not change and reports keep showing the previous snapshot. |
| 5381 | Error | Intune report data not synced yet | The first Intune data read failed; as there is no snapshot yet, the Intune reports stay empty. |
| 7330 | Critical | Job scheduler stopped unexpectedly | The main loop of the scheduler ended with an unexpected error; jobs do not run until the separate Easy2Patch Worker service is restarted, or in the web application until the retry one minute later. |
| 7331 | Critical | Job scheduler is not progressing | A scheduler round has not finished for a long time (hung) or rounds keep failing in a row; scheduled jobs and publishes are not running. For a hang the step and duration are written, for a failure streak the number of failed rounds and the last error. |

### Jobs

| ID | Level | Event | Description |
|---|---|---|---|
| 1303 | Information | Job started | A scheduled job started running. |
| 1304 | Information | Job completed | A scheduled job finished successfully. |
| 1305 | Information | Job canceled | The job was canceled at the user's request. |
| 1306 | Information | Scheduler started | The scheduler service started running. |
| 1307 | Information | Scheduler stopped | The scheduler service was stopped. |
| 1308 | Information | Scheduler running again | The scheduler that was not responding (web application or separate Easy2Patch Worker service) sends heartbeats again and no job is overdue any more. |
| 1309 | Information | Scheduler started with the web application | The in-process scheduler of the web application started running; scheduled jobs need no separate service installation. |
| 1310 | Information | Web application scheduler stopped | The in-process scheduler stopped while the web application shut down (application pool stopped or recycled); running jobs were cancelled and their leases released. |
| 1311 | Information | Scheduler handed over to a separate Worker service | A live and compatible Easy2Patch Worker service runs on the same database, so the web application scheduler waits; that service runs the jobs and the web application takes over if it stops. |
| 1312 | Information | Scheduler took over the jobs | The separate Easy2Patch Worker service stopped or does not respond, so the web application scheduler runs the jobs again. |
| 1313 | Information | Web application scheduler disabled by setting | Worker:Hosting = External: a separately installed Easy2Patch Worker service runs the scheduled jobs; the web application scheduler was not started. |
| 3303 | Warning | Job nearing timeout | The job has used most of its allotted time. |
| 3304 | Warning | Stale lock dropped | A channel lock whose heartbeat stopped was removed automatically. |
| 3305 | Warning | IIS settings can stop scheduled jobs | The IIS application pool of the web application can shut down when idle or is not loaded at start; scheduled jobs then do not run while nobody uses the application. Settings > Schedule shows the settings to change on the service card. |
| 3306 | Warning | Catalog sync has not completed for a long time | The catalog sync job is enabled but has no completed or skipped run within the time its schedule expects; the catalog may be out of date. |
| 3307 | Warning | Catalog sync job is off and the catalog is out of date | The catalog sync job is turned off and the catalog has not been updated for more than 7 days (no successful scheduled, manual or package sync); new product versions and security updates do not arrive. |
| 3308 | Warning | Configuration import turned catalog sync off | A configuration import turned the catalog sync job off; the catalog is no longer updated automatically. |
| 5302 | Error | Job failed | A scheduled job ended with an error. |
| 5303 | Error | Job timed out | The job did not finish within the allotted time and was stopped. |
| 5304 | Error | Inventory snapshot failed | The inventory refresh returned an error; previous data was retained. |
| 7301 | Critical | Scheduler not responding | The scheduler service is not sending heartbeats. |

### Identity and sign-in

| ID | Level | Event | Description |
|---|---|---|---|
| 1401 | Information | Sign-in succeeded | The user signed in to the portal. |
| 1402 | Information | Signed out | The user signed out. |
| 1403 | Information | 2FA set up | The user set up the second factor for the first time. |
| 1404 | Information | 2FA reset | A user's second factor was reset by an administrator. |
| 1405 | Information | User unlocked | A locked user was unlocked by an administrator. |
| 1406 | Information | Password changed | The user changed their password. |
| 1407 | Information | Session renewed | The access token was renewed using the refresh token. |
| 1408 | Information | 2FA policy changed | The 2FA requirement/exemption for the user was changed. |
| 1409 | Information | Role membership changed | A member was added to or removed from a role. |
| 1410 | Information | Session ended after inactivity | The user made no input for the configured idle timeout; the session was ended. |
| 1411 | Information | Session lifetime reached | The session reached the configured absolute lifetime since sign-in; the session was ended. |
| 1420 | Information | Domain rejected the credentials | The LDAP bind with the user's own credentials was rejected; the sign-in is recorded as failed (detail line). |
| 1460 | Information | Recovery codes regenerated | The user generated new two-factor recovery codes; the previous codes became invalid. |
| 1461 | Information | Bulk two-factor reset partly applied | In a bulk reset some users had no two-factor registration or their registration could not be reset (written only in this case; details of a reset error are written separately). |
| 3401 | Warning | Sign-in failed | Incorrect user name/password. |
| 3402 | Warning | User locked out | The limit for consecutive failed sign-ins was exceeded. |
| 3403 | Warning | Invalid 2FA code | The second-factor code could not be verified. |
| 3404 | Warning | Captcha failed | The visual verification code is incorrect or has expired. |
| 3405 | Warning | Unauthorized request | The user called an endpoint without permission. |
| 3406 | Warning | Session renewal rejected | The refresh token is invalid or has been revoked. |
| 3407 | Warning | Entra ID sign-in without 2FA | The provider did not enforce a second factor; local 2FA was requested. |
| 3408 | Warning | Session revocation store unavailable | The security stamp and the list of signed-out sessions could not be read or written; the access token stays valid until it expires. |
| 3409 | Warning | Content security policy violation | A browser reported a resource that does not comply with the content security policy (CSP). In report-only mode the resource is not blocked; fix the violation before switching to enforcement. The same violation is written once per hour. |
| 3410 | Warning | Server information not hidden | The running web.config has no setting that removes the IIS Server header (requestFiltering removeServerHeader) or no element that removes the X-Powered-By header; responses reveal the server software. An upgrade keeps the existing web.config; the application does not write to this file. |
| 3420 | Warning | Some directory objects could not be read | Part of the objects found by a directory search could not be converted to users or groups. |
| 3421 | Warning | Duplicate directory accounts | Several sAMAccountNames were found for the same userPrincipalName; the sign-in was rejected. |
| 3423 | Warning | Nested group membership could not be read | The user's nested security group memberships (tokenGroups) could not be read or resolved during AD sign-in; the sign-in continued with direct group memberships (if only the built-in group lookup failed, without the built-in groups). Roles mapped through the unread nested groups are not granted in this session. |
| 3460 | Warning | User / role information could not be read | Additional information of the user and role pages (active session counts, recovery code counts, two-factor registration, membership origin) could not be read; the request continued without it. |
| 3461 | Warning | Entra ID groups not read with the user's token | During an Entra ID sign-in the user's Microsoft Graph access token was not accepted or the group memberships could not be read with it; the application identity is tried. |
| 3462 | Warning | Entra ID groups could not be read | During an Entra ID sign-in the user's group memberships could not be read with the application identity either; only roles assigned directly to the user apply. |
| 3463 | Warning | Sign-in lock state not readable | The account lock check before sign-in could not be done (sign-in history or settings not readable); the sign-in was evaluated without the lock check. |
| 5401 | Error | Directory query failed | The LDAP/Entra directory search returned an error. |
| 5402 | Error | Token could not be validated | The Entra ID token could not be validated. |
| 5403 | Error | Role membership could not be saved | The role membership change could not be written to the database. |
| 5404 | Error | 2FA setup code (QR) could not be created | The authenticator app setup code (QR) could not be created for a user who sets up two-factor authentication for the first time; the sign-in was not completed because the user cannot enter a code. If the error persists, reset the user's 2FA registration and check the error details. |
| 5420 | Error | Two-factor reset failed | The authenticator registration of a user could not be reset. |
| 5460 | Error | Recovery codes could not be deleted | The user's recovery codes could not be deleted while resetting the two-factor authentication; the old codes remain valid. |
| 7401 | Critical | Suspicious sign-in activity | Failed sign-ins for many different accounts within a short time. |
| 7402 | Critical | Administrator account locked out | An account with the Administrator/Root role was locked out. |
| 7403 | Critical | Root account signed in | Someone signed in to the portal with the break-glass (Root) account. This account is only for when authorised accounts cannot sign in; if this is unexpected, change the Root password and check the sign-in of authorised accounts. |
| 7404 | Critical | Change made with the Root account | The break-glass (Root) account changed a setting, role, user or the licence. The message names the changed object; if this is unexpected, revert the change and change the Root password. |

### Settings

| ID | Level | Event | Description |
|---|---|---|---|
| 1501 | Information | Setting updated | A settings block was saved. |
| 1502 | Information | Domain added | A new LDAP domain was defined. |
| 1503 | Information | Domain deleted | An LDAP domain was removed. |
| 1504 | Information | Certificate selected | The signing certificate was changed. |
| 1505 | Information | Timestamp server selected | The timestamp server used for signing was changed. |
| 1506 | Information | Configuration exported | The selected settings sections were written to a file; secrets travel only in a password-protected file. |
| 1507 | Information | Configuration imported | The selected sections of a configuration file were applied. |
| 1508 | Information | File download time limit raised | Because the file download time limit now applies to every download, it was raised once during the upgrade to at least the per process timeout, so that no download is cut off earlier than before. |
| 1520 | Information | Upgrade: SCCM Install Behavior kept | On upgrade the general E2PDTTool behavior was Disabled, so process conflicts on the SCCM channel are now also handled by the SCCM Install Behavior. |
| 1575 | Information | Unused application settings removed | Obsolete keys were removed from the application settings file at startup (values are not logged). |
| 1576 | Information | Logging settings row could not be read | A logging or integration settings row could not be read; the current or default values are used (detail line). |
| 1577 | Information | Automatic database upgrade off | The database upgrade at start-up is turned off by a setting; pending schema changes are not applied. |
| 1578 | Information | Diagnostics mode turned on | An administrator turned on the diagnostics log mode; the selected collectors write to the diagnostics log until the time runs out and the mode turns itself off. |
| 1579 | Information | Diagnostics mode turned off | An administrator turned the diagnostics log mode off before its time ran out; the collectors stopped and temporary report query log settings were restored. |
| 1580 | Information | Diagnostics mode expired | The diagnostics log mode turned itself off because its time ran out; the collectors stopped and temporary report query log settings were restored. |
| 1590 | Information | WSUS converted to SSL | The WSUS server was converted to SSL: IIS binding, Require SSL, wsusutil configuressl, SUP and the Easy2Patch WSUS connection. |
| 1591 | Information | WSUS reverted to non-SSL | Require SSL and the WSUS SSL setting were removed; the SUP and the Easy2Patch WSUS connection went back to the HTTP port. The HTTPS binding stays. |
| 1592 | Information | SCCM third-party settings configured | Third-party updates and manual certificate management were enabled on the SUP component; third-party updates were enabled in the default client settings. |
| 1593 | Information | SCCM third-party settings reverted | The third-party values of the SUP component and the default client settings were restored from the backup. |
| 1594 | Information | Signing certificate distributed to clients | A configuration item and a baseline for client trust of the WSUS signing certificate were created / updated and deployed. |
| 1595 | Information | Signing certificate deployment removed | The deployment, baseline and configuration item created by Easy2Patch were deleted. |
| 1596 | Information | WSUS SSL step completed | A step of a WSUS SSL operation completed (detail line). |
| 1597 | Information | PFX certificate imported | A PFX certificate was imported into the computer store of the WSUS server as non-exportable. The password is not stored. |
| 1598 | Information | Private key read permission granted | Read permission on the private key file of the selected SSL certificate was granted to the WSUS IIS pool; the previous permissions were backed up on the WSUS server. |
| 3501 | Warning | Setting validation warning | The saved setting is outside the recommended range. |
| 3502 | Warning | Secret field mask unresolved | No stored value was found for the masked secret field; saved as empty. |
| 3503 | Warning | Configuration file could not be opened | A password-protected configuration file could not be opened: wrong password or the file was changed. |
| 3520 | Warning | Custom process conflict setting has no process names | The custom process conflict setting of the product has no process names; the catalog process names were used. |
| 3521 | Warning | Postpone wait limited at publish | The stored process conflict postpone wait is outside 5–60 minutes; the value within the range was used at publish. |
| 3522 | Warning | Postpone wait above 60 minutes stored | A general or product process conflict setting stores a postpone wait above 60 minutes; 60 minutes is used at publish. |
| 3523 | Warning | Process conflict startup maintenance did not run | The process conflict upgrade / postpone scan at startup did not run after several attempts because the database was not ready; the settings page does the scan itself. |
| 3560 | Warning | Stored email servers could not be read | The stored email server settings could not be read; an empty server list was used and alerts may not be sent by email. The same error is written at most once per minute. |
| 3561 | Warning | Notification setting could not be saved | The email server list, the default server setting of report and publish notification emails or the channel settings of a recipient could not be saved; the change was not kept. |
| 3562 | Warning | Event routing could not be read | The event routing setting could not be read; the catalog defaults were used for alert rules (the setting is read again at most once per minute). |
| 3575 | Warning | Settings row not readable | The content of a settings row in the database could not be parsed; default values are used instead. |
| 3590 | Warning | WSUS SSL operation rolled back | A step failed, so the changes were rolled back from the backup. |
| 3591 | Warning | Custom client settings override the default | Custom client settings configure the software updates group; the default value does not apply in the collections they are deployed to. |
| 3592 | Warning | Root certificate trusted on the Easy2Patch server | The root certificate of the WSUS SSL certificate (public key only) was added to the trusted root store of the Easy2Patch server. |
| 5501 | Error | Setting could not be saved | The settings block could not be written to the database. |
| 5502 | Error | Setting could not be read | The setting JSON could not be parsed; defaults were used. |
| 5503 | Error | Configuration could not be imported | The import was rolled back; no setting was changed. |
| 5520 | Error | Domain could not be deleted | The selected LDAP domains could not be deleted from the settings. |
| 5521 | Error | Legacy settings file could not be imported | The settings file of the previous version could not be imported into the database. |
| 5522 | Error | Deployment targets could not be read | The collection or distribution point list for the SCCM deployment settings could not be read. |
| 5523 | Error | Process conflict settings could not be resolved | The process conflict settings of the product (custom + general) could not be resolved. |
| 5524 | Error | Application settings file could not be written | The appsettings.json file could not be written. |
| 5590 | Error | WSUS SSL operation failed | A step of a WSUS SSL operation failed. |
| 5591 | Error | WSUS server state could not be read | The WSUS SSL page could not read the state of the WSUS server (local or WinRM). |
| 5592 | Error | SCCM state could not be read | The WSUS SSL page could not read the SCCM settings (SUP, client settings). |
| 5593 | Error | WSUS SSL fix failed | The root certificate trust or private key read permission fix could not be completed; nothing was changed. |
| 5594 | Error | PFX import failed | The PFX certificate could not be imported on the WSUS server (password, file or permission). |
| 5595 | Error | WSUS SSL operation interrupted | Easy2Patch restarted while the operation was running; the operation did not finish and the automatic rollback did not run. |
| 7501 | Critical | Setting data loss risk | The setting JSON is empty or corrupt; the save was rejected. |
| 7520 | Critical | Application settings file unreadable | appsettings.json cannot be read; the application cannot connect to its database. |
| 7545 | Critical | WSUS SSL rollback failed | Rolling back the failed operation could not be completed either; the WSUS server may be partly configured. |

### Maintenance

| ID | Level | Event | Description |
|---|---|---|---|
| 1601 | Information | Maintenance action run | A maintenance action completed successfully. |
| 1602 | Information | Cache cleared | The in-memory and shared caches were cleared. |
| 1603 | Information | Temp folder cleaned up | Orphaned folders not present in the catalog were deleted. |
| 1604 | Information | Schema verified | The database schema matches the expected version. |
| 1605 | Information | Schema upgraded | Pending migrations were applied. |
| 1660 | Information | Detection script template added | The detection script template used by publishing was missing from the database; the current template was added. |
| 1661 | Information | Detection script template updated | The detection script template was a known earlier version; it was replaced with the current template. |
| 1662 | Information | Seed data applied | At start-up the missing default rows (roles, settings, alert definitions, time-stamp servers, root account …) were inserted. |
| 1663 | Information | Seed data verified | At start-up the default rows were checked; there was nothing to insert (verbose entry). |
| 1664 | Information | Seed data off | Inserting missing default rows at start-up is turned off by a setting. |
| 1665 | Information | Static root account added | The root account was added to the static user setting; a password change is required at first sign-in. Other static users are kept. |
| 1670 | Information | Superseded version list not cached | The superseded version list read from the catalog source could not be stored in the local cache; the result is still shown (detail line). |
| 1671 | Information | Catalog mappings not read | The catalog mappings of the packages could not be read; the superseded version list may be incomplete or shown as outside the catalog (detail line). |
| 1672 | Information | Records of re-identified packages not read | The records of packages published with a new ID could not be read; only catalog package IDs are looked up in WSUS (detail line). |
| 1673 | Information | Catalog version not read for the publish log | The catalog version could not be read for the publish log entry of the older version retirement job; '-' was used (detail line). |
| 1674 | Information | License details not read for feedback | The customer details to attach to the feedback could not be read from the license; the feedback is sent without them (detail line). |
| 1675 | Information | Inventory collection command queued | A run command was queued for the inventory collection job, or one was already queued (detail line; the audit trail records the user action). |
| 1676 | Information | Certificate store not opened | Some local machine certificate stores could not be opened during the thumbprint lookup; these stores were skipped (detail line). |
| 1677 | Information | WSUS signing certificate exported | The public key (.cer) of the WSUS signing certificate was downloaded (detail line). |
| 1678 | Information | Catalog source did not answer in time | The catalog source did not answer within the screen time limit for the superseded version list of the product details (detail line). |
| 1689 | Information | Store migration records restored | After a switch to the standard package and back on the same database, the Store migration records moved to the backup table were put back into the migration history at startup (script 02 was not needed). |
| 1690 | Information | Database created | The Easy2Patch database did not exist and was created at startup. |
| 1691 | Information | Existing schema detected | The level of the existing Easy2Patch schema and the pending legacy upgrade steps were determined. |
| 1692 | Information | Schema stamped with the baseline | The schema of a legacy installation was recorded in the migration history as the baseline. |
| 1693 | Information | Database upgrade finished | The database upgrade run at startup finished; summary counts. |
| 1694 | Information | Legacy upgrade step applied | A missing upgrade step of the 4.0.x schema was applied. |
| 1695 | Information | Schema gap fixed | An object missing from the live schema was added as defined by the migrations (additive only). |
| 1696 | Information | Schema validated | The live database schema was compared with the data model of the application. |
| 1698 | Information | Applying pending migrations | Applying the pending database migrations started (detail line). |
| 3601 | Warning | Pending schema change | There are unapplied migrations. |
| 3602 | Warning | Low disk space | Free space on the download or temporary folder drive is below the threshold. |
| 3603 | Warning | Temp folder too large | The temp folder size exceeded the threshold. |
| 3604 | Warning | Disk thresholds invalid | The stored disk alert thresholds contradict each other; the default thresholds are used. |
| 3620 | Warning | Inventory snapshot replaced without swap | The inventory table could not be replaced atomically and was rewritten with TRUNCATE + INSERT. |
| 3621 | Warning | Shared cache entry could not be read | A shared cache entry could not be read; the value is recomputed. |
| 3660 | Warning | Detection script template not recognised | The content of the detection script template was not recognised; the row was left unchanged and publishing does not start with this template. |
| 3661 | Warning | Static user setting not readable | The static user setting could not be parsed; the customer data was left unchanged and the root account was not added. |
| 3662 | Warning | Seed data not inserted | The missing rows of one seed data group could not be inserted; the change was rolled back and the other groups continued. |
| 3670 | Warning | Superseded version list not read from the local cache | The superseded version list of the package could not be read from the local cache; it is read from the catalog source if possible. |
| 3671 | Warning | Superseded version list not read from the catalog source | The superseded version list of the package could not be read from the catalog source; the list is shown as unavailable. |
| 3672 | Warning | Feedback not sent | The feedback could not be delivered to the license server. |
| 3673 | Warning | Retention cleanup could not prune a table | The retention cleanup could not delete the expired records of a table; it is retried on the next run. Audit tables are never pruned. |
| 3674 | Warning | Publishing lock not released: running publish is stopping | Unlock publish jobs stopped the running publish, but the publish (its current step) or an operation it left unfinished on the target has not ended yet; the channel lock is kept so that two publishes do not send the same product, and it is released automatically when the work ends. A time limit is known only while an unfinished target operation is awaited. |
| 3689 | Warning | Store migration records not restored | The backup table of the Store migration records existed but the Store tables were missing; the records were not restored, the backup table was removed before the migrations (the record names are in the upgrade log) and the Store migrations create the tables again. |
| 3690 | Warning | Unknown migration entry | The migration history contains an entry this version does not know (development entry or newer version); the entry is kept and ignored. |
| 3693 | Warning | Schema gap left open | A gap in the live schema could not be fixed or may not be fixed automatically. |
| 3694 | Warning | Model change without migration | The data model contains a change without a migration (development error); it is not added to the schema automatically. |
| 3695 | Warning | Upgrade summary not written | The summary row of the schema upgrade run could not be written to the database; the upgrade result is not affected. |
| 3696 | Warning | Schema gap could not be fixed | The object missing from the live schema could not be created; it is reported as a gap. |
| 3697 | Warning | Legacy upgrade step warning | A warning about data or schema occurred while a 4.0.x upgrade step was applied. |
| 3698 | Warning | Schema check after start-up not completed | With fast start, the schema validation and the initial data step left until after start-up could not be completed; the application keeps running. |
| 5601 | Error | Maintenance action failed | The maintenance action ended with an error. |
| 5602 | Error | Schema upgrade failed | The migration could not be applied; the application continues with the previous schema. |
| 5603 | Error | Temp folder could not be deleted | The temp folder or one of its subfolders could not be deleted. |
| 5670 | Error | Machine ID not determined | The machine ID used for licensing could not be calculated. |
| 5672 | Error | Schema validation failed | The database schema could not be compared with the model; the result is shown as an issue. |
| 5690 | Error | Legacy upgrade step failed | A 4.0.x upgrade step failed and was rolled back; the database was not changed by this step. |
| 5691 | Error | Database upgrade not completed | The database upgrade at start-up could not be completed; per setting the application started with an incomplete schema. |
| 7601 | Critical | Schema mismatch | The database schema is incompatible with the application version. |
| 7602 | Critical | Disk full | No free space is left on the download or temporary folder drive; downloads and publishing may fail. |

### License

| ID | Level | Event | Description |
|---|---|---|---|
| 1701 | Information | License validated | A valid license was obtained from the license server. |
| 1702 | Information | Registration completed | The customer registration was sent to the license server. |
| 1703 | Information | Email verified | The registration email was verified. |
| 1704 | Information | Demo requested | A demo license request was sent. |
| 1705 | Information | License key approved | The license key was activated. |
| 1720 | Information | Offline license copy saved | The offline copy of the license received from the license server was written to the registry (detail line). |
| 1721 | Information | Persisted license copy in use | The license server could not be reached and no license was obtained in this run; the persisted last valid license copy is used until the license's own expiry date, and the server is retried at short intervals. |
| 1722 | Information | License cache refreshed | The license cache was cleared; the license is read again (detail line). |
| 1723 | Information | License server reachable again | After a temporary outage the license server responded again; the license was read online. |
| 3701 | Warning | License expiring soon | The license will expire soon. |
| 3702 | Warning | License client limit exceeded | The number of managed devices exceeded the license limit. |
| 3703 | Warning | License server slow | The license server response took longer than expected. |
| 3720 | Warning | Offline license copy not saved | The license was validated but its offline copy could not be written to the registry; the license cannot be used while the license server is unreachable. |
| 3721 | Warning | Offline license copy too old | The license server could not be reached and the offline copy is older than allowed; the free feature set is used. |
| 3722 | Warning | License server temporarily unreachable | The license server did not respond or returned an invalid response; the last valid license obtained in this run is used and the check is retried shortly. |
| 3723 | Warning | Persisted license copy not accessible | The persisted last valid license copy could not be written to, read from or deleted from the database; if the application restarts while the license server is unreachable, the license may not be available. |
| 3724 | Warning | Persisted license copy invalid | The persisted last valid license copy was not used (machine or license account changed, license expired or disabled, clock set back, or the copy could not be decrypted); a new copy is created when the license server is reachable again. |
| 3760 | Warning | License usage could not be read | The license usage (number of distinct managed devices in the inventory) could not be read; the license and about pages show no usage. |
| 5701 | Error | License server unreachable | The license service did not respond. |
| 5702 | Error | Invalid license credentials | The license account user name/password was rejected. |
| 5703 | Error | Invalid license key | The entered license key was not accepted. |
| 5704 | Error | Invalid email verification code | The entered verification code was not accepted. |
| 5720 | Error | License could not be read | The license could be read neither from the license server nor from the offline copy; the free feature set is used. |
| 5721 | Error | Installation identity unavailable | The identity of this Easy2Patch installation (Intune stamp) could not be determined. |
| 7701 | Critical | License expired | The license has expired; restricted mode. |
| 7702 | Critical | License disabled | The license server disabled the license. |

### Connection

| ID | Level | Event | Description |
|---|---|---|---|
| 1801 | Information | Connection test succeeded | The target system connection test succeeded. |
| 1802 | Information | Discovery completed | SCCM/WSUS discovery found a server. |
| 1820 | Information | Microsoft Graph items read | A list was read from Microsoft Graph (detail line). |
| 1821 | Information | Intune service response recorded | The response body of a failed Microsoft Graph / Intune content storage request was recorded for diagnostics (detail line; the body is truncated and masked). |
| 1822 | Information | Establishing connections | After the application started, connections to the licensed and configured targets are being established in the background (the helper service is woken up, the connections are tested). |
| 1823 | Information | Target connection ready | After startup, the connection to the target system was established. |
| 1824 | Information | Retrying the helper service | The helper service (/ConfigMgr) did not answer the check before a job (its application pool may just be starting); it is tested once more after a short wait. |
| 1825 | Information | Easy2Patch application reachable again | The Worker service's per-minute wake-up check reached the Easy2Patch application again after it was unreachable for a while. |
| 1885 | Information | Intune app registration created | An app registration for Easy2Patch was created in Entra ID, its permissions were granted and it was written to the connection settings. |
| 1886 | Information | Permissions added to the app registration | Missing permissions were added to the existing Intune app registration and admin consent was granted. |
| 1887 | Information | Entra admin sign-in completed | The Entra admin session (device code) for the app registration wizard was opened. |
| 1888 | Information | Secret rotation started | Rotation of the Intune client secret started (detail line). |
| 1889 | Information | Secret rotation completed | A new client secret was added, verified and written to the connection settings. |
| 1890 | Information | Rotation setting changed | The automatic rotation setting of the Intune client secret was changed. |
| 1891 | Information | App registration up to date, no change | The Intune app registration is already up to date; nothing was changed (detail line). |
| 1892 | Information | Old secret removed | After rotation the old client secret was removed from Entra ID. |
| 3801 | Warning | Slow connection | The target system response took longer than expected. |
| 3802 | Warning | Connected via proxy | A direct connection could not be established; continued through the proxy. |
| 3820 | Warning | Data query returned no data | A report / inventory query returned no data; the result is shown empty. |
| 3821 | Warning | Some inventory queries failed | Part of a series of queries failed; the remaining results were used. |
| 3822 | Warning | Intune service request failed | A Microsoft Graph / Intune content storage request failed; the caller reports the outcome of the operation. |
| 3823 | Warning | SCCM console not installed | The Configuration Manager console is missing on this server; SCCM features are unavailable. |
| 3824 | Warning | Target connection could not be established | None of the attempts after startup could connect to the target system; the status keeps being tested in the background. |
| 3825 | Warning | Connection task stopped | The task that establishes the connections at startup stopped with an unexpected error; connections are tested on the first request. |
| 3826 | Warning | Easy2Patch application unreachable | The Worker service's per-minute wake-up check has not reached the Easy2Patch application for several minutes; the application pool may be stopped or the address may be wrong. |
| 3827 | Warning | SCCM database and SMS Provider point to different sites | The site of the SCCM database in the settings differs from the site the SMS Provider is connected to. Easy2Patch writes applications through the Provider and the tracking synchronization reads the database; if replication lags, a new application shows up late. User action required. |
| 3885 | Warning | Intune client secret about to expire | The client secret of the Intune app registration is about to expire (thresholds of 30 / 14 / 7 / 1 days; when automatic rotation is off or failing). |
| 3886 | Warning | Old secret could not be removed | After rotation the old client secret could not be removed from Entra ID; the new secret is in use, the old one stays valid until its own expiry and removal is retried on the next run. |
| 3887 | Warning | Required Intune permission missing | Some permissions Easy2Patch needs are not granted to the Intune app registration. |
| 3888 | Warning | Entra admin sign-in failed | The Entra admin session of the app registration wizard could not be opened (blocked / declined / expired). |
| 3889 | Warning | Permission propagation not visible in time | The granted permissions did not appear in the new token within the wait time; check again in a few minutes. |
| 3890 | Warning | No Defender in the tenant; Defender permissions skipped | The tenant has no Microsoft Defender for Endpoint service principal; Defender permissions were skipped. |
| 5801 | Error | Connection test failed | The target system connection test returned an error. |
| 5802 | Error | Database connection failed | Could not connect to the SCCM/WSUS database. |
| 5803 | Error | API connection failed | The SCCM/WSUS API could not be reached. |
| 5804 | Error | Intune token could not be obtained | The application token for Graph could not be obtained. |
| 5820 | Error | Data query failed | Report / inventory data could not be read. |
| 5821 | Error | Microsoft Graph data could not be read | Intune / Entra ID data could not be read from Microsoft Graph. |
| 5822 | Error | Intune connection settings incomplete | The Intune connection settings are incomplete or invalid; Intune operations cannot run. |
| 5823 | Error | SCCM console assembly not found | A required assembly is missing in the Configuration Manager console folder. |
| 5885 | Error | App registration could not be created / updated | The Intune app registration wizard failed at a step. |
| 5886 | Error | Permission (admin consent) could not be granted | Admin consent could not be granted to the application for a permission. |
| 5887 | Error | Secret rotation failed (old secret kept) | Rotation of the Intune client secret failed; the old secret was kept and stays in use. |
| 7801 | Critical | Target system unreachable | Consecutive connection attempts to the SCCM/WSUS/Intune target failed. |
| 7835 | Critical | Intune client secret expired | The client secret of the Intune app registration expired; the Intune connection does not work. |

### Certificate

| ID | Level | Event | Description |
|---|---|---|---|
| 1901 | Information | Certificate imported | A PFX was imported and set as the signing certificate. |
| 1902 | Information | Self-signed certificate generated | A new self-signed certificate was generated for WSUS. |
| 1903 | Information | Certificate exported | The certificate was exported as PFX. |
| 1904 | Information | Timestamp server reachable | The timestamp server check succeeded. |
| 1960 | Information | WSUS signing certificate changed | A WSUS signing certificate operation (self-signed generation, PFX installation, applying an existing certificate, removal) completed on the WSUS server. |
| 1961 | Information | Timestamp servers checked | The reachability of the configured timestamp servers was checked and all of them were reached. |
| 3901 | Warning | Certificate expiring soon | The signing certificate will expire soon. |
| 3902 | Warning | Timestamp server unreachable | The timestamp server check failed; a fallback server will be used. |
| 3903 | Warning | Certificate without private key | The selected certificate has no private key; signing is not possible. |
| 3920 | Warning | Temporary certificate file not deleted | The temporary PFX file written for the import could not be deleted; the file contains the private key. |
| 3921 | Warning | Certificate private key not readable | The private key of a certificate in the signing certificate list cannot be opened with the application pool account; the certificate is shown as not selectable. Written once per certificate. |
| 3960 | Warning | Timestamp servers not usable | Some timestamp servers were not usable in the check: unreachable, timed out, not RFC 3161, or their certificate is not trusted on this server. Script signing uses only usable servers (Details: address=reason). |
| 5901 | Error | Certificate could not be imported | The PFX could not be read or does not have the code signing usage. |
| 5902 | Error | Certificate could not be generated | Self-signed certificate generation failed. |
| 5903 | Error | Certificate could not be exported | PFX export failed. |
| 5920 | Error | Certificate store could not be read | The code signing certificates could not be read from the certificate store. |
| 5960 | Error | WSUS signing certificate operation failed | A WSUS signing certificate operation could not be performed because the helper service on the WSUS server could not be reached or could not complete the operation. |
| 7901 | Critical | Signing certificate expired | The signing certificate is no longer valid; publishing is not possible. |
| 7902 | Critical | No signing certificate | No WSUS signing certificate is configured. |

### Notification

| ID | Level | Event | Description |
|---|---|---|---|
| 2001 | Information | Notification sent | A message was sent through a notification channel. |
| 2002 | Information | Test message sent | The notification channel test message was sent successfully. |
| 2003 | Information | Email server added | A new email server was defined. |
| 2004 | Information | Default email server changed | The default email server was changed. |
| 2005 | Information | Teams webhook added | A new Teams webhook was defined. |
| 2006 | Information | Recipient updated | A recipient was added or changed. |
| 2007 | Information | Notification queued again | A notification that could not be sent was queued for another attempt. |
| 2060 | Information | Alert sent | The message of an alert rule was sent to the recipients through the selected channels (email / Teams). |
| 2061 | Information | Notification not delivered live | The in-app notification was saved but could not be pushed to open sessions; it appears after a page refresh (detail line, at most once per minute). |
| 2062 | Information | Job failure monitor round skipped | The monitor that raises alerts for failed jobs could not run in this round; it retries in the next round (detail line). |
| 2080 | Information | Report e-mail sent | A report e-mail was handed over to the e-mail server or, in test mode, written as an .eml file. |
| 2081 | Information | E-mail server connection test succeeded | The connection, encryption and authentication with the e-mail server were tested without sending a message. |
| 2082 | Information | E-mail access token obtained | An access token for sending e-mail was obtained from the identity provider (verbose entry). |
| 2083 | Information | E-mail sign-in token renewed | The sign-in token of the e-mail account renewed by the identity provider was stored encrypted in the settings. |
| 2084 | Information | Teams card sent | A report notification was posted as a card to a Teams incoming webhook. |
| 2085 | Information | Teams response recorded | The response body of a failed Teams post was recorded for diagnostics (verbose entry; the body is shortened and masked). |
| 2086 | Information | E-mail and Teams link address determined | The address that links in e-mails (alert rules, weekly digest, scheduled reports, export) and Teams cards are sent with, and where it comes from (Public address setting, the site's IIS binding, the App:PublicBaseUrl setting or the full server name), is written once at application start. |
| 4001 | Warning | Notification could not be sent (will be retried) | The channel temporarily did not respond. |
| 4002 | Warning | Recipient channel missing | The recipient has no matching channel; notification skipped. |
| 4003 | Warning | Notification queue operation failed | A notification queue record could not be updated; the delivery result may be incomplete on screen. |
| 4060 | Warning | Alert could not be sent | The message of an alert rule could not be sent through any channel; details are in the alert history. It is a warning to avoid a loop on the alert path (by default it goes to neither alert rules nor notifications). |
| 4061 | Warning | Alert partially sent | The message of an alert rule could not be sent through some channels or to some recipients; details are in the alert history. It is a warning to avoid a loop on the alert path. |
| 4062 | Warning | Alert recipients could not be read | The recipient list of an alert rule or of the alert rules page could not be read; the alert may not reach these recipients. |
| 4063 | Warning | Alert rule could not be processed | An error occurred while an event was evaluated against an alert rule or while the alert was recorded; no alert was sent for this event. It is a warning to avoid a loop on the alert path. |
| 4064 | Warning | Event could not be passed to the alert rules | An error occurred while the alert rule engine processed an event; no alert may have been sent for it. The same error is written at most once per minute. |
| 4065 | Warning | In-app notification could not be saved | An in-app notification could not be written to the database; when the database is not responding the notification is kept and saved once the database answers again, on other errors it is dropped. The same error is written at most once per minute. |
| 4066 | Warning | Alert timer round failed | Pending alert digests and escalations could not be processed; they are retried in the next round. The same error is written at most once a minute. |
| 4080 | Warning | E-mail sign-in token not stored | The sign-in token renewed by the identity provider could not be written to the settings; sending may stop when the old token expires. |
| 4081 | Warning | Report delivery setting not read | The recipient groups, the Teams webhook list or the notification e-mail server setting for report delivery could not be read; the last known or default value is used. |
| 4082 | Warning | E-mail and Teams links sent with the server name | The IIS bindings of the site have no usable host name and the site address written by setup (App:PublicBaseUrl) is missing or is the server's own name; links in e-mails (alerts, weekly digest, scheduled reports, export) and Teams cards are sent with the full server name. If the certificate does not cover this name the links do not open. |
| 6001 | Error | Notification could not be sent | All attempts failed; the notification was dropped. |
| 6002 | Error | Email server test failed | The test message could not be sent. |
| 6003 | Error | Teams webhook test failed | The webhook test message could not be sent. |
| 6004 | Error | Syslog delivery failed | The message could not be sent to the SIEM target. |
| 6005 | Error | Event Log write failed | Could not write to the Windows Event Log. |
| 6006 | Error | Notification could not be queued | The notification could not be written to the queue; the message was not sent. |
| 6020 | Error | Alert data could not be read | Alert rules, channels or events could not be read from the database; alerts may not be delivered. |
| 6060 | Error | Alert event stream stopped | The background stream that passes events to the alert rules stopped with an unexpected error; no alerts are sent until the application is restarted. |
| 6080 | Error | Report e-mail failed | A report e-mail could not be sent or the e-mail server connection test failed. |
| 6081 | Error | Teams card failed | A report notification could not be posted to a Teams incoming webhook. |

### Audit integrity

| ID | Level | Event | Description |
|---|---|---|---|
| 2101 | Information | Audit record written | A new audit event was appended to the hash chain. |
| 2102 | Information | Audit seal created | The audit chain was sealed (HMAC/TSA). |
| 2103 | Information | Audit exported | A signed audit archive was generated. |
| 2104 | Information | Audit integrity verified | Hash chain verification succeeded. |
| 2105 | Information | Audit signing key created | A new signing key for seals and exports was generated; its fingerprint can be compared with external records. |
| 2106 | Information | Timestamp added to seal | An RFC 3161 token was added later to a seal that could not be timestamped. |
| 2107 | Information | Optional audit step skipped | An optional step of the audit infrastructure (capture snapshot, time-stamp retry, mirror, shutdown seal …) failed and was skipped; the chain is not affected (verbose entry). |
| 2108 | Information | Audit record copy not forwarded | The Syslog / Event Log copy of an audit record could not be forwarded; the record stays in the chain (verbose entry). |
| 2109 | Information | Time-stamp request failed | No RFC 3161 time stamp could be obtained for an audit seal; the seal stays without a time stamp and is retried. Written only by audit sealing (time-stamp attempts of script signing do not write this event; verbose entry). |
| 2110 | Information | Audit sealing running again | Delayed audit sealing recovered: the pending records were sealed or no record is waiting for a seal any more (closes 4101). |
| 4101 | Warning | Audit seal overdue | Audit records waiting for a seal have not been sealed for more than twice the seal interval (no warning when there is nothing new to seal). Written once when the condition starts and at most hourly while it lasts; 2110 is written when it recovers. |
| 4102 | Warning | Seal timestamp pending | The seal was written but no timestamp could be obtained; it will be retried. |
| 4103 | Warning | Seal time stamp not saved | A time-stamp attempt of a seal could not be saved to the database; the time stamp is requested again on the next attempt. |
| 4104 | Warning | Seal not signed with the certificate | Signing with the selected certificate failed; the seal was signed with the audit signing key. |
| 4105 | Warning | Audit signing key unavailable | The audit signing key could not be read (e.g. the schema update is not applied); the seal was signed with the legacy HMAC key. |
| 4106 | Warning | Legacy audit HMAC key not readable | The audit HMAC key left from the previous version could not be read from the settings. |
| 4107 | Warning | Audit signing key not usable on this server | The active audit signing key could not be decrypted on this server (server changed or key unreadable); a new key was created. |
| 4108 | Warning | Start-up audit verification not done | The audit chain could not be verified at application start-up; the verification is repeated at the next seal. |
| 4109 | Warning | Periodic sealing round failed | The scheduled audit sealing round failed; it is retried shortly. |
| 6101 | Error | Audit record could not be written | The audit event could not be written to the database. |
| 6102 | Error | Audit seal failed | The chain could not be sealed; the cause, the process that tried to seal (API / Worker) and its service account are part of the event. |
| 8101 | Critical | Audit chain broken | Hash chain verification failed; records may have been altered. |

### CVE (formerly Defender / CVE)

The Defender scan has been removed; events **2201, 2220, 2221, 4201, 4220, 6201, 6220** stay in the list only so that you can read old log records and are no longer written. **2229** is written once during the upgrade ("Defender removed; settings moved to the CVE rule").

| ID | Level | Event | Description |
|---|---|---|---|
| 2201 | Information | Defender scan completed | Defender vulnerability matching completed. |
| 2202 | Information | CVE rule scope changed | A product was added to or removed from the scope of the CVE-based auto-publish rule (the CVE rule column on the Software screen). |
| 2220 | Information | Defender data read | The Defender machines, vulnerability records and product names were read for the scan (detail line). |
| 2221 | Information | Defender scan started publishing | Publishing of the vulnerable products found by the Defender scan was started. |
| 2222 | Information | CVE auto-publish setting updated | The CVE-based auto-publish setting (threshold, KEV switch, channels, run limit, assignment) was saved. |
| 2223 | Information | CVE auto-publish left dry run | The owner approved the candidate list; CVE-based auto-publish publishes for real from the next run. |
| 2224 | Information | CVE auto-publish paused | CVE-based auto-publish starts no new publish; a publish in progress finishes. |
| 2225 | Information | CVE auto-publish resumed | CVE-based auto-publish is no longer paused; new publishes start with the next run. |
| 2226 | Information | CVE auto-publish run started | The CVE-based auto-publish run calculated its candidate list and started (dry run or real publishing). |
| 2227 | Information | CVE auto-publish run finished | The CVE-based auto-publish run finished; the product × channel results are in the run report. |
| 2228 | Information | Product published by CVE rule | CVE-based auto-publish sent a product to a channel. |
| 2229 | Information | Defender removed; settings moved to the CVE rule | The Defender (MDE) scan and publishing were removed; the old Defender setting (threshold, channels, assignment, exclusions) was migrated once to CVE-based auto-publish; the rule starts in dry-run mode. |
| 2230 | Information | Microsoft Store app published by CVE rule | CVE-based auto-publish sent the current catalog version of a Microsoft Store app to a channel through the app's Store publish methods in use. |
| 2250 | Information | KEV list updated | The list of actively exploited vulnerabilities (CISA KEV) was downloaded and the local copy changed. |
| 2251 | Information | KEV list can be downloaded again | Access to the list of actively exploited vulnerabilities (CISA KEV) works again; KEV information is shown again. |
| 2252 | Information | Number of products without CVE information changed | The number of products whose installed outdated versions could not be evaluated for CVEs changed; their vulnerability status is unknown (not "no vulnerabilities"). Written once per change. |
| 2260 | Information | CVE intelligence read from the source | CVE intelligence (KEV / CWE) was read from the catalog source (detail line). |
| 2261 | Information | CVE intelligence cache filled | The empty CVE intelligence cache was filled from the catalog source on the first request. |
| 2262 | Information | Optional CVE step skipped | An optional step of a CVE query or of the installed-version evaluation failed and was skipped; the result was produced without it (detail line). |
| 2280 | Information | Security bulletin synchronisation completed | The security bulletin sources were synchronised; the records were written to the local bulletin store. An unreachable source does not fail the run; a separate warning event is written. |
| 2281 | Information | Security bulletin source tested | The access test of the source was run with the Test button on the settings page; the result was written to the source state. |
| 2282 | Information | New actively exploited (KEV) bulletin record | The bulletin synchronisation added new records that are on the known exploited vulnerabilities (KEV) list; written once per run. The library rule "New KEV bulletin record" binds to this event. |
| 4201 | Warning | Partial Defender matching | CVE matching could not be performed for some products. |
| 4220 | Warning | Defender scan not started: integration is off | The scan and publishing were not started because the Defender integration is turned off. |
| 4226 | Warning | CVE auto-publish skipped a channel | CVE-based auto-publish did not send to a channel (channel plan off, no licence or start error). A busy channel is not skipped: the run starts once when the channel is free (events 1355 / 1356). |
| 4227 | Warning | CVE rule has no machine filter (Defender group dropped) | The old Defender scan limited machines to an Entra group; CVE-based auto-publish has no machine filter and looks at the whole inventory. |
| 4228 | Warning | Urgent vulnerability in a ring-managed product | CVE-based auto-publish found an actively exploited (KEV) or critical (CVSS ≥ 9.0) vulnerability in a ring-managed product; the product stayed in the ring flow. Not repeated while an out-of-policy request for the same version is open. |
| 4230 | Warning | Microsoft Store app not sent by CVE rule | CVE-based auto-publish did not send a Microsoft Store app to a channel (the licence does not cover Microsoft Store apps or the app's Store method, the app is not in the Store catalog, or the publish could not be started). The channel was not skipped; the other products were sent. The bell notification is written once per app and channel. |
| 4250 | Warning | KEV list could not be downloaded | The list of actively exploited vulnerabilities (CISA KEV) could not be downloaded; written once per failure streak, the job retries once a day. |
| 4251 | Warning | KEV information hidden | The list of actively exploited vulnerabilities (CISA KEV) could not be downloaded for too long; KEV information was removed from the screens and the environment score. |
| 4260 | Warning | CVE intelligence could not be read live | Reading the catalog source live for the empty CVE intelligence cache failed or timed out; the source is not tried for a while. |
| 4261 | Warning | CVE evaluation request retried | An installed-version CVE evaluation request failed with a transient error; it is retried after a short wait. |
| 4280 | Warning | Security bulletin source unreachable | A security bulletin source could not be fetched; written once per failure streak, the job retries at the configured interval. The remaining sources are still processed. |
| 6201 | Error | Defender scan failed | Defender data could not be retrieved or matching returned an error. |
| 6220 | Error | Defender API request failed | A Defender for Endpoint API request (token, machines, vulnerabilities, software) failed. |
| 6221 | Error | CVE list could not be read | The Defender CVE mapping list could not be read from the database. |
| 6226 | Error | Product not published by CVE rule | In CVE-based auto-publish a product could not be sent to a channel; the run continued with the other products. |
| 6230 | Error | Microsoft Store app not published by CVE rule | In CVE-based auto-publish a Microsoft Store app could not be sent to a channel; the run continued with the other products. |
| 6250 | Error | Actively exploited vulnerability installed (KEV) | Products with a known exploited vulnerability (CISA KEV) are installed on devices. |
| 6260 | Error | KEV check failed | The check for actively exploited vulnerabilities (CISA KEV) in installed products failed; it runs again on the next cycle. |
| 6261 | Error | CVE data could not be produced | The list, summary, details or installed-version data for the CVE page could not be produced; the request was answered with an error. |

### Custom application

| ID | Level | Event | Description |
|---|---|---|---|
| 2301 | Information | Custom application created | A new custom application definition was saved. |
| 2302 | Information | Custom application updated | A custom application definition was changed. |
| 2303 | Information | Custom application deleted | A custom application definition (and optionally its file) was deleted. |
| 2304 | Information | File uploaded | A chunked upload completed. |
| 2320 | Information | Configuration file added | A configuration file that is copied into the content at publishing was added to the product. |
| 2321 | Information | Configuration file updated | The channels that use a configuration file were changed. |
| 2322 | Information | Configuration file removed | A configuration file was removed from the product; later publications no longer copy it into the content. |
| 2323 | Information | URL source download started | The custom application wizard started downloading the installer from the URL source to read its details. |
| 2324 | Information | URL source downloaded | The custom application wizard downloaded the installer from the URL source and read its details; saving uses the file without downloading it again. |
| 2325 | Information | URL source download cancelled | The download of the URL source in the custom application wizard was cancelled; the downloaded file was discarded. |
| 2360 | Information | HEAD request to the source address failed | A HEAD request failed while validating the source of a custom application; the request is retried with GET. |
| 2361 | Information | File upload session opened | A session for a chunked file upload was opened. |
| 2362 | Information | Product custom settings copied to the customization store | The values of the old custom settings copy of a product that differ from the catalog were copied once to the product customization store; the old copy stays in place. |
| 2378 | Information | Product customization applied to publishing | The customization sections of the product that apply to this version (name, installation, return codes, icon, detection script, deployment, pre / post scripts …) were applied to the SCCM or Intune publication. |
| 4301 | Warning | Source file changed | The checksum of the custom application source differs from the stored value. |
| 4320 | Warning | Configuration file not added to the package | A configuration file of the product could not be copied into the content at publishing; the other files were copied. |
| 4321 | Warning | Published content could not be read | The SCCM-published content folder of the custom application (the publish info, UNC access, reading the content, or a timeout) could not be read; the request returned an error. |
| 4322 | Warning | URL source could not be downloaded | The custom application wizard could not download the installer from the URL source or the file broke a rule (address, redirect, type, size, SHA-256); the downloaded part was deleted. |
| 4360 | Warning | Product deployment targets could not be read | The per-channel deployment targets and the keep option of a product could not be read; the general settings are used. |
| 4361 | Warning | Generated scripts could not be written | The install, uninstall and detection scripts generated for a custom application could not be written to the content folder. |
| 4362 | Warning | Channel usage of the custom application could not be saved | The file mapping of a custom application (the channels it is used in) could not be saved. |
| 4363 | Warning | Custom application could not be removed from the plan | A deactivated or deleted custom application could not be removed from the publishing plan of a channel. |
| 4364 | Warning | Cleanup after deleting a custom application incomplete | A custom application was deleted, but removing it from a target system or cleaning up its file could not be completed. |
| 4365 | Warning | MSI property could not be read | A property (product code, upgrade code, manufacturer) could not be read from a Windows Installer package; the value was left empty. |
| 4366 | Warning | Product customization could not be read | The customization store of a product could not be read; catalog and general setting values and the values in the older tables are used. |
| 4367 | Warning | Product customization catalog values unreadable | The product customization window could not read the catalog values of a channel (on WSUS the SDP file and detection rules of the update package); the window shows no catalog value on that channel, publishing is not affected. |
| 4378 | Warning | Part of the product customization could not be applied | A part of the product customization (icon format, detection script parameter …) could not be applied to the SCCM or Intune publication object; the catalog value was used for that part. |
| 6301 | Error | Custom application source could not be verified | The URL/UNC source could not be accessed or its checksum did not match. |
| 6302 | Error | Content generation failed | Install/uninstall/detection scripts could not be generated. |
| 6320 | Error | Detection script template missing | The detection script template needed to save a custom application was not found. |
| 6321 | Error | Custom application could not be saved | Creating or updating a custom application failed. |
| 6322 | Error | Custom application file could not be written | The file of a custom application could not be written to the download folder. |
| 6323 | Error | Product custom settings could not be saved | Saving or deleting the custom settings of a product failed. |
| 6324 | Error | Configuration file could not be saved | A product configuration file could not be added, updated or removed. |
| 6360 | Error | Product customization could not be saved | A section, the option or a reset of a product customization could not be saved. |

### System

| ID | Level | Event | Description |
|---|---|---|---|
| 2401 | Information | Application started | The API started. |
| 2402 | Information | Application stopping | The API is shutting down. |
| 2403 | Information | Inventory snapshot taken | The SCCM/WSUS/Intune inventory was refreshed. |
| 2460 | Information | Optional dashboard data could not be read | Optional data for the dashboard or the product list (publishing tickets, KEV counts, deployment error codes …) could not be read; the value was produced without it (verbose entry). |
| 2461 | Information | Product statistics refreshed | Installed device counts and the deployment status per product were recalculated for each channel. |
| 2462 | Information | Connection discovery finished | Candidate SCCM / WSUS servers or databases were searched on the network. |
| 2463 | Information | Environment score calculated | The environment score was recalculated from the data of the licensed environments and stored as a snapshot. |
| 2464 | Information | Device coverage calculated | The device coverage per product (Installed latest version / Required / Older version installed) was recalculated from SCCM, WSUS and Intune; the same computer was matched by Entra device ID, serial number or name and counted once. State, rows and duration per source are in the detail field. |
| 2470 | Information | System information not retrieved | A secondary item of the about, version or Worker health response (online version, machine ID, Worker service status, product list, schema version) could not be retrieved; the response was returned without it (detail line). |
| 2475 | Information | Report engine ready | The report definitions were validated, the search lexicon was loaded and the report endpoints are serving. |
| 2476 | Information | Report engine detail | Cache, fallback query and catalog check detail of a report run (verbose entry). |
| 2477 | Information | Search detail | Detail of a unified search, a natural-language interpretation or search feedback (verbose entry). |
| 2478 | Information | Search lists loaded | The lists of the command palette or of the entity dictionary of the natural-language search were read again in the background. |
| 2479 | Information | Search lexicon changed | A change of the local lexicon overlay of the natural-language search was saved and the search engine was rebuilt. |
| 2480 | Information | Search log cleaned up | Files of the natural-language search log older than the retention period or beyond the size limit were deleted. |
| 2481 | Information | Connection discovery step | Result of one step of the SCCM / WSUS database discovery (verbose entry). |
| 2483 | Information | Export detail | Detail of document building, page capture with the browser and starting / reusing / closing the export browser (verbose entry). |
| 2486 | Information | Database created by another instance | While the database was being created, another application instance created the same database; the upgrade continued (detail line). |
| 2487 | Information | Event Log source registered | The Easy2Patch Event Log source was registered in its own log (Worker start). |
| 2488 | Information | Event Log source moved | The Easy2Patch Event Log source was moved from another log to its own log (Worker start); the old log and its events stay in place. |
| 2489 | Information | Start-up warm-up finished | After the application started, routing, the data model, the report definitions and the sign-in page were prepared in the background so that the first requests do not wait. |
| 2490 | Information | Easy2Patch database available again | The Easy2Patch database that did not respond for a while answers again; requests and background jobs are back to normal. |
| 2491 | Information | Application ready for requests | At start-up the database upgrade and the background services finished; the application started answering requests. Requests that arrive meanwhile are answered with the 'updating' page. |
| 4401 | Warning | High memory usage | Process memory usage exceeded the threshold. |
| 4410 | Warning | System message source could not be opened | A message source used by the error code lookup was not found on this server or could not be opened; its texts are not shown and the lookup continues with the knowledge base. The warning is written once per source. |
| 4411 | Warning | Error code knowledge base could not be loaded | The knowledge base of the error code lookup could not be read; the lookup continues with the code structure and the message texts of the server only. |
| 4412 | Warning | Environment count source could not be read | The source of one of the environment counts in the error code window could not be read or exceeded the time limit; the row of that source was not shown. |
| 4420 | Warning | Request log entry not written | The request log (t_RequestLogs) row could not be written; the request continued. |
| 4421 | Warning | Application settings cleanup incomplete | Obsolete keys could not be removed from the application settings file; they do not affect the application. |
| 4422 | Warning | Legacy signing tool could not be deleted | The no longer used signtool.exe could not be deleted at startup; signing is done inside the product, so publishing is not affected. |
| 4423 | Warning | Removed legacy API endpoint called | A removed legacy (v1) API endpoint was called; it answered 410 Gone. Written once per endpoint per process; the caller has to move to the new (v2) endpoint. |
| 4424 | Warning | UI page could not be opened | The user's browser could not load the file of a UI page (usually a tab that was opened before a version upgrade); the UI reloads the page by itself. Written at most once per hour for the same user and page. |
| 4425 | Warning | Unexpected UI error | An unexpected error occurred while a UI page was rendering in the user's browser and the UI showed its error screen. Written at most once per hour for the same user and page; no stack trace is written. |
| 4460 | Warning | Dashboard data could not be read | A data set for the dashboard, the product index or the patch compliance calculation could not be read; the calculation continued without it and the related card may be incomplete. |
| 4461 | Warning | Dashboard data could not be written | A persistent dashboard snapshot or the risk history maintenance could not be written; the values are produced again on the next calculation. |
| 4462 | Warning | Security benchmark could not be read | Security benchmark data could not be retrieved; the screen shows an empty result. |
| 4463 | Warning | Background cache not refreshed | A background cache (CVE data, dashboard patch compliance calculation, objects on the target) could not be refreshed; the previous snapshot is still used. |
| 4464 | Warning | Score source unavailable | A data source of the environment score could not be collected or exceeded its time limit; its metrics were counted as having no data and the data coverage dropped. |
| 4465 | Warning | Login notice condition not read | A condition of the login notice (catalog synchronization, last publishing result or critical CVE status) could not be read; this condition was not shown, the other conditions were shown. |
| 4466 | Warning | Device coverage source not read, last successful data used | A source of the device coverage calculation (SCCM, WSUS or Intune devices, deployment / update status or inventory) could not be read; its last successful data was kept and used with a stale flag (without any successful read the source was left out). |
| 4467 | Warning | Store app inventory not read | The Store app inventory job could not read a source (SCCM hardware inventory or the Intune snapshot); the Store apps list shows the last successful Current / Old / Missing / Unknown counts of this source with a stale flag (without any successful read the counts stay empty). The job retries every hour. |
| 4470 | Warning | Part of the system information could not be read | A part of the about or server information response (schema version, license information, folder sizes) could not be read; the response was returned without it. |
| 4475 | Warning | Report result cache unavailable | The database cache of report results could not be read or written, or the source data version could not be checked; reports keep running with live queries or with the cached result (labelled with its data time). |
| 4476 | Warning | Easy2Patch catalog not readable for reports | The Easy2Patch catalog database could not be read through the SCCM connection; report parts computed from the catalog stay empty. |
| 4477 | Warning | Search source did not answer | A source of the unified search failed or did not answer in time; the results of the other sources were shown (written at most once every 5 minutes per source). |
| 4478 | Warning | Some search lists not loaded | Some lists of the command palette or of the entity dictionary could not be read; the lists that were read are used. |
| 4479 | Warning | Search lexicon overlay not fully usable | The local lexicon overlay of the natural-language search could not be read or some of its entries no longer validate; those entries are not used but kept in the file. |
| 4480 | Warning | Search log not written | The natural-language search log could not be written, its old files could not be deleted or the daily size limit was reached; searching is not affected. |
| 4481 | Warning | Export browser problem | The browser used for PDF / PNG and chart images was not found, could not be started, lost its connection or could not be closed. |
| 4482 | Warning | Execution plan capture turned off | The execution plans of report queries are not written to the performance log because the SQL server does not grant the SHOWPLAN permission. |
| 4483 | Warning | Export sign-in token not created | The token the browser needs to show the report page as a signed-in user could not be created; PDF / PNG are attempted without authentication. |
| 4484 | Warning | Report performance log not written | The performance log file of report queries could not be written; records are skipped (written at most once every 5 minutes). |
| 4486 | Warning | Event Log source not registered | The Easy2Patch Event Log source is not registered and could not be created; events are written to another log. |
| 4487 | Warning | Event Log unavailable | The Windows Event Log channel could not be used at startup; events go only to the log file and the other channels. |
| 4488 | Warning | Helper request body unreadable | The SCCM/WSUS helper could not parse the body of an incoming request; the request was rejected. |
| 4489 | Warning | Measurement listeners not started | The performance measurement listeners for database and HTTP requests could not be started; the performance log continues without these measurements. |
| 4490 | Warning | Event Log source not registered | The Worker could not register the Easy2Patch Event Log source in its own log (the service account has no administrator rights or the registration was refused); events are written to the existing registration or to the Application log. |
| 4491 | Warning | Process stall detected | The Easy2Patch process or its thread pool did not respond for at least 5 seconds; the current state and the black box record of the last 10 minutes were written to the diagnostics log. |
| 4492 | Warning | Long-running request detected | A request has been running for more than 60 seconds; the current state and the black box record of the last 10 minutes were written to the diagnostics log. |
| 4493 | Warning | Helper warm-up not completed | During start-up warm-up, the warm-up step for the SCCM/WSUS helper could not be completed; the application keeps running and the first request to the helper may be a little slower. |
| 4494 | Warning | Database upgrade will be retried | The database upgrade at start-up could not run because the database could not be reached, the permissions were not sufficient or another application instance was upgrading; the site shows the 'updating' page and the upgrade is retried automatically. |
| 4495 | Warning | Background service still starting | Starting a background service at start-up takes long; the application accepts no requests until it has started and shows the 'updating' page. |
| 6401 | Error | Unhandled error | An unhandled exception occurred while processing the request. |
| 6402 | Error | Database connection error | Could not connect to the Easy2Patch database. |
| 6420 | Error | Dashboard features could not be read | The features shown on the dashboard (SCCM / WSUS / Intune) could not be determined. |
| 6421 | Error | Server information could not be read | The system or drive information of the server could not be read. |
| 6422 | Error | Database operation failed | A database operation on a repository failed. |
| 6423 | Error | About information could not be read | The information of the About page (version, catalog, license, machine ID) could not be read. |
| 6460 | Error | Dashboard query failed | The data of a dashboard card could not be produced; the request was answered with an error. |
| 6461 | Error | Connection discovery failed | An unexpected error occurred while searching for candidate SCCM / WSUS servers or databases. |
| 6462 | Error | Device coverage not calculated | The device coverage per product could not be calculated or written; the previous result was kept and the next run retries. |
| 6475 | Error | Report engine failed to start | The report definitions could not be validated or the report engine could not be started; report endpoints return errors. |
| 6476 | Error | Connection discovery stopped by an unexpected error | The SCCM / WSUS database discovery stopped because of an unexpected error; the candidates found so far were returned. |
| 6477 | Error | Report page not captured | The report page could not be captured with the browser for PDF / PNG or chart images; document formats are produced without chart images. |
| 6478 | Error | Export format failed | One export format of a report (Excel, Word, PowerPoint …) could not be produced; the other formats are not affected. |
| 6479 | Error | Report connection settings not read | The Easy2Patch database connection or the SCCM / WSUS connection settings used by the reports could not be read; reports may be unavailable until the next refresh. |
| 6480 | Error | Background export job failed | The export file of a report prepared in the background could not be produced or could not be saved to the temporary export folder; the job was marked as failed. |
| 6486 | Error | Logging event queue stopped | The background queue feeding the Syslog and Event Log channels stopped with an unexpected error. |
| 6487 | Error | Unhandled error in the helper | A request in the SCCM/WSUS helper ended with an unhandled error. |
| 6488 | Error | Easy2Patch database unavailable | Consecutive connections to the Easy2Patch database failed; requests are answered without trying the database, background jobs are not started and the connection is tested with a single attempt at intervals. |
| 6489 | Error | Background service failed and stopped | A running background service ended with an error; the work of the service no longer runs. |
| 6490 | Error | Background service did not stop cleanly | Stopping a background service failed while the application was shutting down; shutdown continued for the other services. |
| 8401 | Critical | Application failed to start | The API stopped with a critical error at startup. |
| 8402 | Critical | Database migration failed (fail-fast) | The schema upgrade failed; to protect the data the application was not started (the web site shows the 'could not start' page, the setup wizard reports the error). |
| 8451 | Critical | Worker could not start | The Easy2Patch Worker service did not start because it found no database connection string. |
| 8452 | Critical | Background service could not start | After the database upgrade at start-up a background service could not start; the application does not accept requests and shows the 'could not start' page. |
| 8453 | Critical | Background service crashed, application is stopping | A background service threw an unhandled exception and the application is stopping because of the application setting (BackgroundServiceExceptionBehavior=StopHost). |

### Ring deployment

This section lists the events of ring deployment (ring targeting, approval queue, compliance protection); the events for excluding devices from the ring calculation and for the emergency stop are also here. Details: [Ring publishing](../ayarlar/dagitim-ayarlari/halkali-yayin.md).

| ID | Level | Event | Description |
|---|---|---|---|
| 2520 | Information | Ring targeted | The product version was deployed to the targets of the ring; measuring the ring result started (decision record: target). |
| 2521 | Information | Ring passed | The ring met its promotion criteria (decision record: pass); the next ring can open. |
| 2522 | Information | Ring resumed | A stopped ring or an emergency stop was resumed with approval; promotion is open again (decision record: resume). |
| 2523 | Information | Approval requested | A new request entered the approval queue; an approver decides on the Approvals page. |
| 2524 | Information | Approval granted | The request reached the required number of approvals; the approved action can be applied. |
| 2525 | Information | Approval recorded, second approval pending | The first approval of a request that needs two approvals was given; another person must approve. |
| 2526 | Information | Ring run superseded by a newer version | A verified newer version goes to this ring; the run of the previous version closed (decision record: superseded). |
| 2527 | Information | Ring set created | A new ring set was saved (empty or from a template); it can be assigned to products. |
| 2528 | Information | Ring set updated | The rings, targets or promotion criteria of a ring set were changed. |
| 2529 | Information | Window created | A named open / install window was created. |
| 2530 | Information | Window updated | The rules of a named window were changed; the change applies wherever the window is used. |
| 2531 | Information | Window deleted | An unused named window was deleted. |
| 2532 | Information | Product ring assignment changed | A product was put into a ring set, taken out of it, its ring settings changed, or its ring assignment was closed because the application was deleted. |
| 2533 | Information | Impact thresholds changed | The pre-send impact thresholds (general or per product) were saved; thresholds can only be tightened. |
| 2534 | Information | Compliance threshold exceeded (no approval requested) | The impact preview before sending exceeded the threshold or the impact could not be calculated; impact approval is off in the approval policy, so the send continued without a second approval. |
| 2535 | Information | Ring run cancelled | The product was removed from its ring or from the target with "Remove from target" (its ring assignment is kept); its open run was cancelled and pending approval requests linked to the run were withdrawn. Deployments covered by a stop are not deleted; they stay disabled (they are not reopened on exiting the emergency stop either; enable them manually in the console if needed); deployments outside a stop are not changed. |
| 2536 | Information | Approval request withdrawn | A pending approval request was withdrawn by its requester or by the system (the run was superseded by a new version, impact approval was turned off, the decision record could not be written, the product was removed from its ring); the action awaiting approval was not applied. |
| 2537 | Information | Devices excluded from the ring gate | A user excluded devices of the ring from its promotion gate with a reason. Installation continues and the devices stay in the collection / group; compliance, CVE and other reports do not change. A device returns to the gate when it reports a result. |
| 2538 | Information | Devices returned to the ring gate | Excluded devices returned to the promotion gate of the ring: they were included again manually, or a manually excluded device reported a definitive result (succeeded, failed, not applicable). |
| 4520 | Warning | Ring waiting | The maximum soak time elapsed but a promotion criterion was not met; the next ring did not open (decision record: hold). |
| 4521 | Warning | Approval rejected | An approver rejected the request with a reason; the action was not applied. |
| 4522 | Warning | Approval timed out | No decision was made within the time limit; the request closed with a timeout decision and the action was not applied. |
| 4523 | Warning | Out-of-policy deployment | A product under ring control was sent to a target outside its rings with a justification and two approvals (decision record: out-of-policy). |
| 4524 | Warning | Deployment outside the rings found | A deployment / assignment / approval that Easy2Patch did not create was found in the channel (not in the delivery ledger); the ring is skipped for this product. |
| 4525 | Warning | Compliance threshold exceeded | The impact preview before sending exceeded the threshold (new-install share / count or a server in the target); the send needs a second approval. |
| 4526 | Warning | Ring-managed product not deployed | The ring target of a ring-managed product could not be determined in this run; the product was not deployed to any target (no send outside the rings or to all targets). |
| 4527 | Warning | Send blocked by the impact check | The pre-send impact check could not run (incomplete request, no target, invalid approved plan, or the approval / decision record is unavailable); with the closed default the product was not sent to any target. |
| 4528 | Warning | Ring exclusion collection could not be prepared | The Easy2Patch helper collection that excludes the devices of earlier rings could not be created or synchronized in SCCM; the ring was not blocked. Measurement still counts a device only in its earliest ring. |
| 4529 | Warning | Ring exclusion group not applied | An excluded group of the Intune ring has an include assignment on the same app (usually the group of an earlier ring); the exclusion would also cancel that assignment, so it was not written and the existing assignment was kept. |
| 4530 | Warning | Excluded device share above the limit | The promotion conditions of a ring with automatic advance were met, but the share of devices excluded from the gate exceeded the limit (30%); the ring did not advance automatically and fell back to the existing approval flow. Written once per approval request. |
| 4531 | Warning | Send skipped — product in emergency stop | A publish / deploy / approval run skipped this product because of an emergency stop (general "all deployments", product stop, or an unexpected spread stop of a product without rings); nothing was sent to any target. Written once per product and run. |
| 4532 | Warning | Ring run could not be cancelled | The product was removed from the target with "Remove from target" or the custom application was deleted, but its open ring run could not be cancelled: the run was changed by another process at the same time (retried once), an error occurred while cancelling, the deleted application's ring assignment could not be closed, or objects were kept for a task sequence and which objects were deleted could not be read. The run stayed open. |
| 4533 | Warning | Ring set could not be read (ring event) | The ring set of the product could not be read while writing the ring event row; the event was written without the ring order. |
| 4534 | Warning | Ring set could not be read (round row) | The ring set of the product could not be read while writing the round explanation row; the row was written without the ring order. |
| 4535 | Warning | Hold decision could not be read | The hold decision of the ring could not be read; the round explanation row was written without the hold reason. |
| 6520 | Error | Ring stopped | The circuit breaker opened: a failure threshold was exceeded; promotion froze and the deployment of the ring was suspended (decision record: stop). |
| 6521 | Error | Unexpected spread | The actual number of new installations exceeded the threshold of the expected impact recorded at send time; the deployment was suspended. |
| 6522 | Error | Decision record could not be written | An automation decision could not be written to the decision record; no action is applied without a decision record. |
| 6523 | Error | Delivery ledger could not be written | A deployment / assignment / approval was written to the channel but its delivery ledger row could not be saved; external deployment detection may count this deployment as not created by Easy2Patch. |
| 6524 | Error | Emergency stop waiting to be applied | The emergency stop flag is active and new targeting stopped, but some open runs were being updated at the same time and could not be stopped yet. The advance round (5 min) applies it again every time. |
| 6525 | Error | Deployment of a removed ring product not deleted | When a product is removed from its ring, deployments covered by a stop (suspended, or not suspended by an active stop) are deleted from the channel. This deployment was not deleted: deleting failed up to the retry limit, there is no recorded deployment ID or application record, it could not be verified that the SCCM helper deletes only this deployment, the Intune assignment could not be removed at removal time (Intune is not retried), or another ring run uses the same deployment; it is not retried. |
| 6526 | Error | Deployment without rings could not be suspended | During an emergency stop an Easy2Patch deployment of a product without rings (SCCM deployment / Intune group assignment) could not be suspended. New sending is still stopped; suspending is retried in every advance round up to the retry limit. Written once per row. |
| 6527 | Error | Intune assignment could not be disabled with the filter | On a stop an Intune assignment is not deleted; it is disabled with the Easy2Patch filter that matches no device. The app registration has no filter permission (DeviceManagementConfiguration.ReadWrite.All) or the filter could not be read, so the assignment was removed as before; its copy is kept and added back on exit. The stop was still applied. Written once per hour per cause. |
| 8520 | Critical | Emergency stop | All ring runs were stopped with one button; new targeting stopped and ring deployments were suspended. |
| 8521 | Critical | General emergency stop — all deployments | The emergency stop was started with the "All deployments" scope: ring runs stopped, new publishing and deployment stopped for products without rings, and existing deployments (manual and uninstall deployments included) were turned off: disabled in SCCM, given the "no device" filter in Intune, WSUS approvals set to "Not approved" (in SUP mode the software update group deployments are disabled). Manually started uninstall stays allowed. The stop is not lifted by itself; it is lifted with "Exit emergency stop". |
| 8522 | Critical | Product emergency stop | A single product (in the selected channels) was stopped: its ring runs stopped, publishing and deployment of new versions stopped, and its existing deployments (manual and uninstall deployments, and the WSUS approvals or software update group deployments of its updates, included) were turned off. Other products continue; manually started uninstall stays allowed. The stop is lifted with "Exit emergency stop". |
| 8523 | Critical | Emergency stop exited | The emergency stop (all rings, all deployments or a single product) was lifted with one click, without a second person's approval; a reason is required. On "Yes" only the deployments Easy2Patch disabled during this stop are reopened; on "No" they all stay disabled and the administrator enables them manually (or later chooses "Reopen kept deployments now"). New publishing and sending are allowed again; held new versions continue under the normal rules. |

## Events that are no longer generated

The current version does not generate the events below. You may come across these IDs in old Windows Event Log, Syslog / SIEM and log file records; the IDs are not reused.

| ID | Level | Event | Note |
|---|---|---|---|
| 1099 | Information | Catalog information message | may appear in old records |
| 1199 | Information | Publishing information message | may appear in old records |
| 1299 | Information | Deployment information message | may appear in old records |
| 1399 | Information | Schedule information message | may appear in old records |
| 1499 | Information | Identity and sign-in information message | may appear in old records |
| 1599 | Information | Settings information message | may appear in old records |
| 1699 | Information | Maintenance information message | may appear in old records |
| 1799 | Information | License information message | may appear in old records |
| 1899 | Information | Connection information message | may appear in old records |
| 1999 | Information | Certificate information message | may appear in old records |
| 2099 | Information | Notification information message | may appear in old records |
| 2299 | Information | Defender information message | may appear in old records |
| 2399 | Information | Custom application information message | may appear in old records |
| 2485 | Information | Startup message | may appear in old records |
| 2499 | Information | System information message | may appear in old records |
| 3099 | Warning | Catalog warning | may appear in old records |
| 3199 | Warning | Publishing warning | may appear in old records |
| 3299 | Warning | Deployment warning | may appear in old records |
| 3399 | Warning | Schedule warning | may appear in old records |
| 3499 | Warning | Identity and sign-in warning | may appear in old records |
| 3599 | Warning | Settings warning | may appear in old records |
| 3699 | Warning | Maintenance warning | may appear in old records |
| 3799 | Warning | License warning | may appear in old records |
| 3899 | Warning | Connection warning | may appear in old records |
| 3999 | Warning | Certificate warning | may appear in old records |
| 4099 | Warning | Notification warning | may appear in old records |
| 4299 | Warning | Defender warning | may appear in old records |
| 4399 | Warning | Custom application warning | may appear in old records |
| 4485 | Warning | Startup warning | may appear in old records |
| 4499 | Warning | System warning | may appear in old records |
| 5099 | Error | Catalog error | may appear in old records |
| 5199 | Error | Publishing error | may appear in old records |
| 5299 | Error | Deployment error | may appear in old records |
| 5399 | Error | Schedule error | may appear in old records |
| 5499 | Error | Identity and sign-in error | may appear in old records |
| 5599 | Error | Settings error | may appear in old records |
| 5671 | Error | WSUS signing certificate operation failed | may appear in old records |
| 5699 | Error | Maintenance error | may appear in old records |
| 5799 | Error | License error | may appear in old records |
| 5899 | Error | Connection error | may appear in old records |
| 5999 | Error | Certificate error | may appear in old records |
| 6099 | Error | Notification error | may appear in old records |
| 6299 | Error | Defender error | may appear in old records |
| 6399 | Error | Custom application error | may appear in old records |
| 6485 | Error | Startup error | may appear in old records |
| 6499 | Error | System error | may appear in old records |
| 8450 | Critical | Startup critical error | may appear in old records |
