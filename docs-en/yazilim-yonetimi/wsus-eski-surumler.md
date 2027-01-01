# Closing old versions in WSUS

[Türkçe](../../docs/yazilim-yonetimi/wsus-eski-surumler.md)

When a new version of a product is published to WSUS, earlier versions can stay "live" in WSUS: because they are not superseded, expired or declined, they can still be offered to clients. In the **Updates (WSUS)** channel, the **Superseded versions** section in the product details shows these versions and lets you close them.

## State of old versions

At the top of the section, the state in WSUS is summarized: "N old versions live in WSUS" (or "No old version live in WSUS") and the state counts (superseded, expired, declined, not in WSUS, from another source). The state in WSUS is written next to each old version:

| State | Meaning |
|---|---|
| **Approved** | Approved and live in WSUS; offered to clients. |
| **Published** | Published and live in WSUS; offered to clients if approved. |
| **Superseded** | A newer version has replaced this version in WSUS. |
| **Expired** | Expired in WSUS; not offered to clients. |
| **Declined** | Declined in WSUS; not offered to clients. |
| **Not in WSUS** | This version is not in WSUS. |
| **Other source** | The record in WSUS was not published by Easy2Patch; it is not touched. |
| **Unknown** | The WSUS state could not be read. |

## To close old versions

1. In the **Updates (WSUS)** channel, open the product details.
2. Click the **Mark older versions as superseded (N)** button in the **Superseded versions** section.
3. In the window that opens, select the versions to close from the **Affected versions** list (**Select all** for all).
4. Select a **Method**:
   * **Supersede (recommended):** The WSUS record of the latest version is renewed to state that it replaces the selected versions; the installation content is not uploaded again. The change is visible in SCCM after the next synchronization.
   * **Expire:** The selected versions are marked as expired in WSUS and are no longer offered to clients. **This cannot be undone;** an expired update cannot be enabled again in WSUS.
5. Click the **Supersede (N)** or **Expire (N)** button.

During the operation, the state of each version is shown (**Queued**, **Superseded**, **Expired**, **Skipped**, **Failed**). At the end, a summary is written: "Superseded: … · expired: … · skipped: … · failed: …".

Updates not published by Easy2Patch are never touched.

## When can superseding not be used?

| Message | Reason and solution |
|---|---|
| "Supersede is not available because the latest version of this product is not in WSUS." | Publish the latest version first or expire the old versions. |
| "… Supersede is not available because the latest version was not published by Easy2Patch." | Expire the old versions. |
| "… Supersede is not available because the latest version has expired in WSUS." | Expire the old versions or publish the current version again. |
| "Supersede is not available at the moment because the WSUS state cannot be read." | Check the WSUS connection and try again. |

## Skipped versions

A version can be skipped for these reasons: it is not in WSUS, it was not published by Easy2Patch, it is already superseded, it has already expired, it is declined in WSUS, it is already in the record of the latest version or it is the latest version itself.

## Automatic cleanup

To delete obsolete updates automatically and clean up WSUS after each publish, you can use the **Delete obsolete updates** and **WSUS cleanup** options on the **Settings › Deployment Settings › Update** page ([Update deployment](../ayarlar/dagitim-ayarlari/guncelleme.md)). For general hygiene in WSUS, the "WSUS Cleanup Candidates" report is useful ([Report catalog](../raporlar/rapor-katalogu.md)).
