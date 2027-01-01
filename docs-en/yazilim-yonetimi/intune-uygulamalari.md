# Intune Applications

[Türkçe](../../docs/yazilim-yonetimi/intune-uygulamalari.md)

The **Software Management › Intune Applications** channel uploads third-party applications in the catalog to Microsoft Intune as a **Win32 app** and, if you want, assigns them to Entra ID groups. This channel is visible with **Enterprise** and **Demo** licenses.

![Intune Applications page](../../docs/.gitbook/assets/yazilim-intune-uygulamalari.png)

## Prerequisites

* Tenant ID, Client ID and client secret must be defined on the **Settings › Connection Settings › Intune** page ([Intune connection](../ayarlar/baglanti-ayarlari/intune.md)).
* If you are going to use automatic assignment, Entra ID groups must be selected on the **Settings › Deployment Settings › Intune** page ([Intune deployment](../ayarlar/dagitim-ayarlari/intune.md)).

## What happens at publishing?

1. The installation file is downloaded and verified with the SHA-256 value in the catalog.
2. The Intune package is prepared and uploaded to Intune as a Win32 app. The application is listed in Company Portal under the **Application category** in the **Intune deployment** settings (default: "Easy2Patch Application").
3. If **Assign to groups automatically after publishing** is on or **Publish & deploy now** was used, an assignment is made to the selected Entra ID groups. The purpose of the assignment can be **Available (Company Portal)** or **Required**.

The **When a new version arrives** option on the **Settings › Deployment Settings › Intune** page determines what happens when there is a new version in the catalog: the content of the same Intune application is renewed, or the previous application is deleted and the new version is created as a separate application. Whether existing assignments are kept when the application is updated in place is determined by the **Keep existing assignments** option.

### Awaiting match: publishing gate

If the product has no tracking record on this channel, before creating a new Intune application Easy2Patch looks at the untracked applications in Intune. If there is an untracked application that is understood to belong to the same product by a **strong trace** (Easy2Patch stamp, `Easy2Patch` publisher, E2PDTTool install command or a description identical to the catalog):

* A new application is **not created**; opening a second application and creating a copy is prevented, and the application is not adopted by itself.
* The status of the product becomes yellow **Awaiting match**. This is not an error: it is not counted in the failed numbers, alert rules or e-mails. In the publish ticket, the product row shows **Skipped** and its description says that you need to decide (row code `intune.adoption_pending`).
* In the **Matching candidates** window, the product row shows the **Publishing on hold** badge and the **Publish state** field.

What to do:

1. Click the **Awaiting match** badge in the status (or use the **N matching candidates** badge); the **Matching candidates** window opens. On the dashboard, the Intune row in the **Add to publishing** menu of the product also says **Awaiting match**; clicking the row opens the related Intune list filtered to these products only.
2. Decide **Adopt** or **Not mine** for the candidate. When you adopt it, the next publish updates this application; if you say **Not mine**, the publish gate no longer stops for this application. When no pending candidate remains for the product, the badge disappears by itself (the publish row becomes `intune.adoption_resolved`).
3. Publish the product again or wait for the next scheduled publish.
4. You can also list these products separately with the **Awaiting match** option in the status filter.

The gate stops only for candidates with a strong trace that do not require approval. **Weak trace**, **other installation's stamp**, ambiguous matches and candidates whose publishing branch or version line cannot be verified do not stop publishing; they are adopted only in the **Matching candidates** window, one by one with approval. Publishing of tracked products does not change at all. The gate checks only the same publishing branch (Applications or Updates).

When the Intune application list cannot be read completely, the gate cannot be checked; Easy2Patch still does not create a new application and the product becomes **Failed** this time (copy risk). Fix the Intune connection and publish again.

Events: **3170** (product awaiting match; written once in 24 hours for the same candidate set), **3171** (the decision was recorded but the **Awaiting match** status could not be removed; the status goes away at the next publish) ([Event catalog](../kayitlar/olay-katalogu.md)).

## Columns in the list

The columns are the same as in the [Applications (SCCM)](uygulamalar-sccm.md) channel; the **Installed (latest)**, **Required** and **Older version installed** numbers are calculated by reading SCCM, WSUS and Intune together ([List and filters](liste-ve-filtreler.md#device-coverage-columns)); the **Intune** line in the cell details shows Intune's own number and status (reasons such as sync off, no snapshot). This channel also has the **Failed** column.

## Channel-specific actions

| Action | Description |
|---|---|
| **Sync** | Reads the Easy2Patch applications in Intune again and aligns the records with the real state in Intune ([Sync and matching candidates](#sync-and-matching-candidates)). |
| **N matching candidates** (badge) | Shows Intune applications with an Easy2Patch trace but without a stamp; in the window you can adopt them or say **Not mine**. |
| **Import Easy2Patch 3 Intune tracking file** | Links the applications that Easy2Patch 3 opened in Intune to products with the mapping in the file ([importing](#importing-the-easy2patch-3-intune-tracking-file)). It is in the **Maintenance** window and in the **Matching candidates** window. |
| **Add custom application** | Adds an application that is not in the catalog ([Custom applications](ozel-uygulamalar.md)). |
| **Publish & deploy now** | Assigns to the selected groups right after publishing ([Publish now](simdi-yayinla.md)). |
| **Expire** | Removes the assignments of the application; clients no longer get this version. The application stays in Intune and can be sent again if needed. |
| **Remove app from Intune** | Deletes the application from Intune. It cannot be undone. |
| **Remove deployment from Intune** | Removes only the assignments. Shown on deployed products. |

## Sync and matching candidates

The **Sync** button reads the list of Easy2Patch Win32 apps in Intune again and aligns Easy2Patch's records with the real state in Intune. Applications that carry the Easy2Patch stamp are taken into the tracking record by themselves. When the sync finishes, if there are applications without a stamp but with an Easy2Patch trace, the notification says **N matching candidates**; the **Matching candidates** window opens from the button in the notification or from the **N matching candidates** badge on the status card.

The list in the window is per product: untracked Intune applications that fall on the same catalog product are collected in one row. For each candidate you see the application name, version, publisher, trace strength, assignment count, which publishing branch (Applications or Updates) it was opened from and why the candidate is listed.

| Trace | Criterion |
|---|---|
| **Strong trace** | Easy2Patch stamp, `Easy2Patch` publisher, E2PDTTool install command or a description identical to the catalog. |
| **Weak trace** | Only the name matches the catalog. Shown with a warning; adopted only one by one and with explicit approval. |
| **Other installation's stamp** | The application carries the stamp of another Easy2Patch installation. Shown with a warning; adopted only one by one and with explicit approval, the stamp is changed to this installation. |
| **Stamped duplicate** | Carries this installation's stamp but the product already has a tracked application. It cannot be adopted; only **Not mine** can be chosen. |

Explicit approval is also asked in these cases: when it cannot be determined which publishing branch (Applications or Updates) the application was opened from, when the version line cannot be verified (the version does not match the version line in the catalog) and when the application matches more than one product. These candidates are shown with a warning on the row; the confirmation window also writes the reason and they are adopted only one by one.

There are two decisions for each candidate:

| Action | What it does |
|---|---|
| **Adopt** | Writes the application to the tracking record of the product and adds the Easy2Patch stamp to the notes of the application. Later publishes update this application; a second application is not created. If the application version is the same as a version in the catalog, that package is written to the tracking record, otherwise the next publish updates the application. Assignments are not touched. |
| **Not mine** | Ignores the application; it is no longer shown among the candidates of this product. |

There is no delete action in the window: no application is deleted from Intune and its assignments do not change. If the same product has a tracked application, another candidate cannot be adopted. You cannot decide while a publish is running; Easy2Patch shows the warning **A publish is running on this channel**; try again when the publish ends. **Sync** also does not work while a publish is running.

If the Intune application list cannot be read (for example authentication failed, missing Graph permission, proxy or Graph unreachable), **Sync** does not say it succeeded: the notification states the reason and what to do, for example "The Intune application list could not be read: authentication failed. The tracking records were not changed. Check the Intune connection settings (tenant, application ID, client secret)." The tracking records do not change; fix the cause and click **Sync** again. The detailed Graph text is in event **5165** in the event log.

If there is a product whose application is still in Intune but whose tracking record was deleted (in old 4.0.x versions, a temporary Graph error could be counted as an empty list and delete the records), **Sync** and publishing bring the record back by themselves with the same Intune application and the same publishing branch; you do not need to do anything and no second application is created. The number of records brought back is in event **3167**.

Requirements:

* **Permission:** The Sync button, badge and window are shown with the write permission of the channel (`sw.iapp.write`); without permission the candidate list is not read either.
* **Intune access:** As in publishing, the Intune connection must be defined and the application must have been granted the **DeviceManagementApps.ReadWrite.All** permission ([Intune connection](../ayarlar/baglanti-ayarlari/intune.md)).

Decisions are written to the event catalog (**1169** adoption, **1170** Not mine; **1171** for import) and to audit records with the user and client IP ([Event catalog](../kayitlar/olay-katalogu.md)). The same window also exists in the SCCM channel ([SCCM applications left from Easy2Patch 3 and old 4.x](sccm-eski-uygulamalar.md)).

## Importing the Easy2Patch 3 Intune tracking file

Easy2Patch 3 keeps the applications it opened in Intune, together with which product and which publishing branch (Applications or Updates) they belong to, in the `intuneTrackingFile.json` file. If you import this file into 4.2, the applications of Easy2Patch 3 are linked directly to products: the next publish updates that application and does not create a copy. It is more reliable than approving matching candidates one by one, because Easy2Patch 3's own record states the mapping. Because the file carries both publishing branches, **Intune Applications** and **Intune Updates** share the same import; the rows are written to their own branches.

### Finding the file

The file is on the Easy2Patch 3 server in the data folder (**DataPath**) in the Easy2Patch 3 settings; the default location is `<installation folder>\Data\intuneTrackingFile.json`. Copy the file to the computer that accesses 4.2. The file can be at most 5 MB.

### Importing

1. Open the **Software Management › Intune Applications** (or **Intune Updates**) page.
2. Click the **Maintenance** button on the status card and choose the **Import Easy2Patch 3 Intune tracking file** button at the top of the window. The same button is also at the top of the **Matching candidates** window.
3. Select the file in the **Tracking file (intuneTrackingFile.json)** field. The file is checked first and the status, Intune application, publishing branch and product of each row are listed; nothing is written at this stage.
4. Review the list and confirm with the **Import** button. Only the **To import** rows are written: the tracking record of the product is created and the Easy2Patch stamp is added to the notes of the application.
5. The result list is shown; both Intune lists and candidate lists are refreshed, and the **Awaiting match** status of the product, if any, is removed.

Each row is verified as follows: the application must exist in Intune and must be a Win32 app (Store apps are not imported). The product is searched in the Easy2Patch catalog first by **SoftwareId**, and if not found by **PackageId**. If there is more than one row for the same product in the file, the last valid row is used.

Rows with the **Check** mark are also imported but need attention: in the **Matching candidates** window these applications would be adopted only with explicit approval (weak trace, other installation's stamp, ambiguous match or unverified publishing branch / version line). The row is written because the file is an explicit mapping; the confirmation window also states the number of these rows. Review these rows before you import.

### Row statuses

| Status | Meaning |
|---|---|
| **To import** | In the preview: on confirmation the tracking record will be written and the stamp added. |
| **Imported** | The tracking record was written and the Easy2Patch stamp added to the notes of the application; the next publish uses this application. |
| **Already tracked** | The product on this publishing branch or the application already has a tracking record, or there is a newer row for the same product in the file. The existing record is not overwritten. |
| **Not in Intune** | There is no application with this ID in Intune; the application may have been deleted. |
| **Not in catalog** | The product was not found in the Easy2Patch catalog. |
| **Invalid** | The ID fields in the row are missing or malformed, the application is not Win32, is a Store app or carries the Easy2Patch stamp of another product. |
| **Not permitted** | You do not have write permission for the publishing branch of the row (Intune Applications or Intune Updates); the row is skipped. |
| **Not written** | The Intune notes or the tracking record could not be written; fix the reason in the description and import the file again. |

The import can safely be repeated: imported rows appear as **Already tracked** the second time. No application is deleted, assignments are not touched and the record of a tracked product or application is not overwritten. Import is not done while a publish is running on an Intune channel (**A publish is running on this channel**); the preview still works. If the file exceeds the 5 MB limit, is not in the format of an Easy2Patch 3 Intune tracking file or the Intune connection is not defined, Easy2Patch writes the reason and imports nothing.

Every import is written to the event catalog as a summary (**1171**) and recorded in the audit record. For applications that are not in the file, use the **Matching candidates** window.

Requirements: write permission for at least one of the two Intune channels (`sw.iapp.write` or `sw.iupd.write`) and Intune access (the **Intune access** item above). The button is not shown without permission.

## Product custom settings

The **⋯ › Custom settings** window has the **General** and **Intune** sections: display name, icon, install / uninstall commands, install behavior, feature in Company Portal, automatic assignment, assignment purpose, target groups, end-user notifications and **Keep existing assignments**. Details: [Custom settings](ozel-ayarlar.md).

## Related settings

The **Related settings** menu on the status card: **Deployment Settings · Intune**, **Connection Settings · Intune** and **General Settings · Maintenance**.
