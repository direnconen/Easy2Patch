# Intune Updates

[Türkçe](../../docs/yazilim-yonetimi/intune-guncellemeleri.md)

The **Software Management › Intune Updates** channel publishes the third-party **update** packages in the catalog to Microsoft Intune as Win32 applications. This channel is shown with **Enterprise** and **Demo** licenses. It has a separate plan, a separate publish lock and a separate record history from the application channel.

## Difference from the Intune Applications channel

| Topic | Intune Applications | Intune Updates |
|---|---|---|
| Catalog content | Application packages | Update packages |
| Company Portal category | **Application category** (default "Easy2Patch Application") | **Update category** (default "Easy2Patch Update") |
| **Publish & deploy now** | Yes | No; assignment is done with automatic assignment in the **Intune deployment** settings |
| **CVE rule** column | No | Yes (Enterprise and Demo) |
| Adding a custom application | Yes | No |

Prerequisites, new version behavior, automatic assignment, assignment purpose and notifications use the same settings as the [Intune Applications](intune-uygulamalari.md) channel (**Settings › Deployment Settings › Intune**).

## Columns in the list

**Product**, **Version**, **Size**, **Risk (CVSS)**, **Installed (latest)**, **Required** and **Older version installed** ([List and filters](liste-ve-filtreler.md#device-coverage-columns)), **Failed**, **CVE rule**, **Plan** and **Status**.

## Channel-specific actions

| Action | Description |
|---|---|
| **Sync** | Reads the Easy2Patch update applications in Intune again and synchronizes the records with the real state in Intune ([Sync and matching candidates](#sync-and-matching-candidates)). |
| **N matching candidates** (badge) | Shows unstamped Intune applications with an Easy2Patch trace; from the window you can adopt them or say **Not mine**. |
| **Import Easy2Patch 3 Intune tracking file** | Links the applications that Easy2Patch 3 created in Intune to products with the mapping in the file ([import](#importing-the-easy2patch-3-intune-tracking-file)). Available in the **Maintenance** window and the **Matching candidates** window. |
| **Expire** | Removes the assignments; clients no longer receive this version. The object stays in Intune. |
| **Remove application from Intune** | Deletes the published application from Intune. Cannot be undone. |
| **Remove deployment from Intune** | Removes only the assignments. |
| **Include in CVE rule** / **Exclude from CVE rule** | Includes the product in or excludes it from the CVE-based auto-publish rule ([CVE rule scope](cve-kurali-kapsami.md)). |

## Sync and matching candidates

The **Sync** button and the **Matching candidates** window are the same as in the [Intune Applications](intune-uygulamalari.md#sync-and-matching-candidates) channel; only the scope differs: this channel lists the untracked Intune applications in the product's **update** tree. The **Adopt** and **Not mine** decisions affect only this channel, assignments are not touched and nothing is deleted from Intune.

Candidates with a weak trace, another installation stamp, an ambiguous match, an undeterminable publishing branch and an unverifiable version row are adopted only one by one and with explicit confirmation; details are on the [Intune Applications](intune-uygulamalari.md#sync-and-matching-candidates) page.

* **Permission:** the Sync button, badge and window are shown with the channel's write permission (`sw.iupd.write`).
* **Intune access:** as in publishing, the Intune connection must be set and the application must have the **DeviceManagementApps.ReadWrite.All** permission ([Intune connection](../ayarlar/baglanti-ayarlari/intune.md)).

### Awaiting match: publishing gate

If the product's **update** tree has no tracking record and Intune has an untracked application that is understood by a **strong trace** to belong to the same product, Easy2Patch does not create a new application; the product turns yellow **Awaiting match**, the row in the publish ticket shows **Skipped** (row code `intune.adoption_pending`) and the **Publishing on hold** badge appears on the product's row in the **Matching candidates** window. This is not an error. Publishing continues once you decide with **Adopt** or **Not mine**. The reason, when it stops, what happens when the Intune list cannot be read and the steps to follow are on the [Intune Applications › Awaiting match: publishing gate](intune-uygulamalari.md#awaiting-match-publishing-gate) page; in this channel, only candidates in the **update** tree stop publishing.

## Importing the Easy2Patch 3 Intune tracking file

The **Import Easy2Patch 3 Intune tracking file** button and window are the same as in the [Intune Applications](intune-uygulamalari.md#importing-the-easy2patch-3-intune-tracking-file) channel: because the `intuneTrackingFile.json` file carries both publishing branches together, a single import writes the rows of both channels, the rows are linked to their own branches (**Publishing branch** column) and both Intune lists are refreshed together. Each row is written with the write permission of its own publishing branch (`sw.iapp.write` or `sw.iupd.write`); rows in a branch you have no permission for are skipped as **Not permitted**.

## Product custom settings

The **⋯ › Custom settings** window has the **General** and **Intune** sections and the **Process conflict** tab ([Custom settings](ozel-ayarlar.md)).

## Related settings

The **Related settings** menu on the status card: **Deployment Settings · Intune**, **Connection Settings · Intune** and **General Settings · Maintenance**.
