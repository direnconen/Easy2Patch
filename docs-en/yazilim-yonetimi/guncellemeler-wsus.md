# Updates (WSUS)

[Türkçe](../../docs/yazilim-yonetimi/guncellemeler-wsus.md)

The **Software Management › Updates (WSUS)** channel publishes the third-party updates in the catalog to your WSUS server as **local publishing**. The published updates are approved and deployed in WSUS (or, in an SCCM environment, in SCCM through the software update point) like Microsoft updates. This channel is available with all valid licenses; with the **Free** license only free catalog products are listed.

![Updates (WSUS) page](../../docs/.gitbook/assets/yazilim-guncellemeler.png)

## Prerequisites

* The WSUS server, port and SSL preference must be set on the **Settings › Connection Settings › WSUS** page ([WSUS connection](../ayarlar/baglanti-ayarlari/wsus.md)).
* The WSUS server must have a **local publishing signing certificate**, and this certificate must be distributed to the clients' **Trusted Root** and **Trusted Publishers** stores. The certificate is set on the **Settings › Management › Certificate** page ([Certificate](../ayarlar/yonetim/sertifika.md)). If clients do not trust the signature, installation fails with the error "The signing certificate is not trusted on the client".
* For the needed / installed / failed counts and reports, the WSUS database (SUSDB) must be set on the **Settings › Connection Settings › Database** page ([Database](../ayarlar/baglanti-ayarlari/veritabani.md)).

## What happens during a publish?

1. The installation file is downloaded and verified against the SHA-256 value in the catalog.
2. The update package is prepared, signed and published to WSUS. The package size cannot exceed the **Local publishing max CAB size (MB)** value on the WSUS connection page.
3. According to the options on the **Settings › Deployment Settings › Update** page (separately for scheduled and manual publishing), SCCM synchronization is triggered, obsolete updates are deleted and WSUS cleanup is run ([Update deployment](../ayarlar/dagitim-ayarlari/guncelleme.md)).

This channel has no **Publish & deploy now**: approval and deployment of the update are done in WSUS or SCCM, with your organization's patch process.

## Columns in the list

This channel has the same **Installed (latest)**, **Required** and **Older version installed** columns as the other channels; their definitions and counting rules are on the [List and filters](liste-ve-filtreler.md#device-coverage-columns) page. The numbers are calculated not from WSUS alone but by reading SCCM, WSUS and Intune together; from the **WSUS** row in the cell details you reach WSUS's own number and the update status report.

| Column | Meaning |
|---|---|
| **Failed** | Number of devices on which installation of this update fails according to WSUS. The most frequent error codes are in the product details. |
| **CVE rule** | Only with Advanced, Enterprise and Demo licenses. When off, the CVE-based auto-publish rule does not publish the product in this channel ([CVE rule scope](cve-kurali-kapsami.md)). |

The other columns (**Product**, **Version**, **Size**, **Risk (CVSS)**, **Plan**, **Status**) are the same in all channels. If there is no WSUS data, the numbers are shown as "—".

## Channel-specific actions

| Action | Description |
|---|---|
| **Remove product from WSUS** | Removes the product's updates published by Easy2Patch from WSUS. Cannot be undone. |
| **Mark older versions as superseded** | In product details, closes old versions still live in WSUS ([Closing old versions in WSUS](wsus-eski-surumler.md)). |

The **Expire** action in WSUS is not available in this channel; to make an old version no longer offered to clients, use the old version closing action in product details or the **Remove product from WSUS** action.

## Product custom settings

This channel has no product-level installation setting; only the **Process conflict** setting is made in the **⋯ › Custom settings** window ([Process conflict](process-cakismasi.md)).

## Standalone WSUS

If you use WSUS on its own without SCCM, turn on the **Standalone WSUS** option on the **Settings › Connection Settings › WSUS** page. In that case, the SCCM pages are removed from the menu.

## Related settings

The **Related settings** menu on the status card: **Deployment Settings · Update**, **Connection Settings · WSUS** and **General Settings · Maintenance**.
