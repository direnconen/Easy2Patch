# SCCM applications left from Easy2Patch 3 and old 4.x versions

[Türkçe](../../docs/yazilim-yonetimi/sccm-eski-uygulamalar.md)

If you moved from Easy2Patch 3 or from 4.x versions before stamping, SCCM may contain applications created earlier for the same product. If Easy2Patch does not consider them its own applications, it stops the publish and asks you to match them instead of creating a second application for the same product. This page explains why, the **Matching candidates** window and how to list duplicates in the SCCM database.

## Why do they look foreign?

Easy2Patch 4.2 considers an SCCM application its own in only two cases:

* The application has a **tracking record** in its own database.
* The application's description has the `[E2P-SWID:…]` **stamp**.

Applications created by Easy2Patch 3 and by 4.x versions before stamping have neither. Even if the name and version are the same, 4.2 considers these applications **foreign**. It does not automatically adopt every application with a matching name; so an application you created manually is not touched by mistake.

## Easy2Patch trace

The sign that an unstamped application may have been created by Easy2Patch is called the **Easy2Patch trace**.

| Trace | Criterion |
|---|---|
| **Strong** | The description contains `Published by Easy2Patch`. |
| **Strong** | The description is identical to the description of the product in the catalog. |
| **Strong** | The publisher is `Published by Easy2Patch`. |
| **Weak** | Only the name, version and publisher match the catalog (case, spaces and additions such as "(x64)", "(MSI)" are ignored). |

If none of the criteria holds, the application is yours; Easy2Patch does not touch it.

## What happens during a publish?

While publishing a product to SCCM, if an untracked application with a trace is found for the same product:

* A new application is **not created**.
* The product's status becomes **awaiting match** (event code `sccm.adoption_pending`) and a link to the **Matching candidates** window appears on screen.
* Publishing continues once the candidate is adopted or **Not mine** is selected.

## The "Awaiting match" badge in the product list

In the **Applications (SCCM)** list and in the channel status on the dashboard, this product is shown with a yellow **Awaiting match** badge instead of a red **Failed**. This is not an error: it is not included in failed counts, alert rules or e-mails.

* Clicking the badge opens the **Matching candidates** window (if you have write permission).
* On the dashboard, the SCCM row in the product's **Add to publishing** menu shows a yellow **Awaiting match**; clicking the row opens the **Applications (SCCM)** list filtered to only these products and (if you have write permission) the **Matching candidates** window too.
* Decide **Adopt**, **Retire** or **Not mine** for the product's candidates. When no candidate is left waiting for the product, the badge goes away on its own.
* If the decision collides with a publish running at the same time, the badge may reappear until the next publish; this is not an error.
* After the decision, publish the product again or wait for the next scheduled publish; the product takes its normal status.
* You can also list these products with the **Awaiting match** option in the status filter.

## The Matching candidates window

You reach the window in two ways:

* from the notification after **Sync** on the **Software Management › Applications (SCCM)** page,
* from the **N matching candidates** badge on the same page.

The list is per product: all SCCM applications that fall on the same catalog product are collected in one row.

| Item | Description |
|---|---|
| **Original / Duplicate** | The application Easy2Patch tracks (or suggests) is marked **Original**, the other applications of the same product **Duplicate**. |
| **Strong / Weak trace** | The strength of the trace according to the table above. Candidates with a weak trace are shown with a warning; adopt them only by confirming one by one. |
| **Deployments and installed device count** | The number of deployments of each application and the number of devices it is installed on. |

Actions per row:

| Action | What it does |
|---|---|
| **Adopt** | Writes the application to the tracking record and adds the stamp to its description. From then on, later publishes update this application; no second application is created. |
| **Retire** | Retires the duplicate in SCCM. Can be used only on duplicates **without a deployment**. |
| **Not mine** | Ignores the application; the publishing gate no longer stops for this application. |

No application is deleted, retired or adopted on its own; every action is done with your confirmation. If there is more than one candidate for the same product, you choose which one is the **Original**.

## Importing the Easy2Patch 3 mapping file

Easy2Patch 3 keeps the SCCM applications it created, together with the products they belong to, in the `mapSCCMPackageId.json` file. If you import this file into 4.2, Easy2Patch 3's applications are linked to the products directly: the next publish updates this application or retires it properly with a new version and does not create a duplicate. It is more reliable than confirming matching candidates one by one, because the mapping is stated by Easy2Patch 3's own record.

### Finding the file

The file is on the Easy2Patch 3 server in the data folder in the Easy2Patch 3 settings (**DataPath**). By default this is the `Data` folder under the Easy2Patch 3 installation folder (`<installation folder>\Data\mapSCCMPackageId.json`). Copy the file to the computer that accesses 4.2. The file can be at most 5 MB; it contains no password or secret information.

### Importing

1. Open the **Software Management › Applications (SCCM)** page.
2. Click the **Maintenance** button on the status card and choose the **Import Easy2Patch 3 mapping file** button at the top of the window. The same button is also at the top of the **Matching candidates** window.
3. Select the file in the **Mapping file (mapSCCMPackageId.json)** field. The file is checked first and the status of each row is listed; nothing is written at this stage.
4. Review the list and confirm with the **Import** button. Tracking records are written only for the **To import** rows.
5. The result list is shown. The Easy2Patch stamp is written to the application's description at the product's next publish.

Each row is verified as follows: the application is searched in SCCM by its `ScopeId/ApplicationId` identity; it must exist, its latest revision is taken and it must not be retired. The product is searched in the Easy2Patch catalog first by **SoftwareId**, and if not found by **PackageId**. If the file has more than one row for the same product, the last valid row is used, because Easy2Patch 3 adds a new mapping to the end of the file.

### Row statuses

| Status | Meaning |
|---|---|
| **To import** | In the preview: the tracking record will be written when you confirm. |
| **Imported** | The tracking record was written; the next publish uses this application. |
| **Already tracked** | The product or application already has a tracking record, or the file has a newer row for the same product. The existing record is not overwritten. |
| **Not in SCCM** | There is no application with this identity in SCCM; it may have been deleted. |
| **Retired** | The application is retired in SCCM; it is not imported. |
| **Disabled** | The application is disabled in SCCM; it is not imported. Enable the application in SCCM and import the file again. |
| **Not in the catalog** | The product was not found in the Easy2Patch catalog or matches more than one record. |
| **Invalid** | Identity fields are missing or malformed in the row, or the application carries the Easy2Patch stamp of another product. |
| **Not written** | The tracking record could not be written to the Easy2Patch database; fix the error in the description and import the file again. |

Importing can be repeated safely: imported rows appear as **Already tracked** the second time. No application is deleted or retired. Each import is written to the event record as a summary and to the audit record.

For applications not in the file (for example duplicates opened by 4.0.9), use the **Matching candidates** window. For transferring Easy2Patch 3 settings, see [Exporting / importing settings](../ayarlar/ayarlari-disa-ice-aktarma.md).

## Listing duplicates in the SCCM database

These are read-only queries; run them in the SCCM site database (`CM_<site code>`). For read permission, see [Requirements and permissions](../kurulum/gereksinimler-ve-izinler.md). Replace `1033` with the LocaleID value of your site language.

More than one live application with the same name and version:

```sql
SELECT LTRIM(RTRIM(UPPER(a.LocalizedDisplayName))) AS Name, a.SoftwareVersion, COUNT(*) AS Total
FROM fn_ListLatestApplicationCIs(1033) a
WHERE a.IsExpired = 0
GROUP BY LTRIM(RTRIM(UPPER(a.LocalizedDisplayName))), a.SoftwareVersion
HAVING COUNT(*) > 1 ORDER BY Total DESC;
```

Details of the duplicates; which one comes from Easy2Patch 3 / 4.2 is visible side by side:

```sql
SELECT a.LocalizedDisplayName, a.SoftwareVersion, a.Manufacturer, a.CI_UniqueID, a.ModelName,
       a.DateCreated, a.CreatedBy, a.IsDeployed, a.IsEnabled, a.IsExpired,
       CASE WHEN a.LocalizedDescription LIKE '%[[]E2P-SWID:%' THEN '4.2 (stamped)'
            WHEN a.LocalizedDescription LIKE '%Published by Easy2Patch%' THEN 'E2P3 / unstamped E2P'
            ELSE 'unmarked (customer?)' END AS Source,
       a.LocalizedDescription
FROM fn_ListLatestApplicationCIs(1033) a
WHERE a.IsExpired = 0 AND EXISTS (
  SELECT 1 FROM fn_ListLatestApplicationCIs(1033) b
  WHERE b.IsExpired = 0 AND b.CI_ID <> a.CI_ID
    AND LTRIM(RTRIM(UPPER(b.LocalizedDisplayName))) = LTRIM(RTRIM(UPPER(a.LocalizedDisplayName))))
ORDER BY a.LocalizedDisplayName, a.DateCreated;
```

## Required permissions

To see matching candidates, to use **Adopt** / **Retire** and to import the Easy2Patch 3 mapping file, the permissions needed to publish and sync SCCM applications are enough; no extra permission is needed. Details: [SCCM connection › Required permissions](../ayarlar/baglanti-ayarlari/sccm.md#required-permissions).

## Related pages

* [Applications (SCCM)](uygulamalar-sccm.md)
* [Publishing fails](../sorun-giderme/yayin-basarisiz.md)
* For help: support@easy2patch.com · www.easy2patch.com · docs.easy2patch.com
