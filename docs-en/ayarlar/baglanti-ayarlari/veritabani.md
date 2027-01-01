# Database

[Türkçe](../../../docs/ayarlar/baglanti-ayarlari/veritabani.md)

The **Settings › Connection Settings › Database** page defines the connection to the SCCM site database and the WSUS database (SUSDB). These connections are read for reports, inventory, installed device counts and deployment statuses; Easy2Patch does not write to the SCCM database. In SUSDB it updates only one field: if WSUS is on the same server as Easy2Patch, the local publication state of the update (`tbUpdate.IsLocallyPublished`) after publishing.

![SCCM and WSUS database connections](../../../docs/.gitbook/assets/ayarlar-veritabani.png)

The page has two cards: **SCCM database** (with Advanced and higher licenses) and **WSUS database**. The **Discover** button at the top right of each card tries to find the server and database name for you ([Automatic discovery](otomatik-kesif.md)).

## Fields

| Field | Default | Description |
|---|---|---|
| **Trust server certificate** | Off | Turn it on if the database server uses a self-signed certificate on the encrypted connection, or a certificate that the Easy2Patch server does not trust. While it is on, the certificate is not validated; if you can, make the certificate trusted and keep it off. |
| **Server name** | — | SQL Server server and, if there is one, the instance name (for example `SQL01` or `SQL01\SCCM`). Required. |
| **Database** | — | The name of the database: usually `CM_<site code>` for SCCM and `SUSDB` for WSUS. Required. |
| **Pipe connection** | Off | Only on the WSUS card. Turn it on if the WSUS database is the Windows Internal Database (WID) on the Easy2Patch server. The connection is made over a local pipe with the Windows identity; no SQL account is used. |
| **SQL authentication** | Off | When on, the connection uses the SQL account below. When off, the Windows account that runs the Easy2Patch service is used (recommended). |
| **User** / **Password** | — | A SQL account with read permission on the database, and its password. It is stored encrypted and shown masked on screen. |

Before saving, try the connection with **Test**; the result is shown under the card.

## Required permissions

* If you connect with the Windows identity, `db_datareader` on `CM_<site code>` and `SUSDB` for the Easy2Patch web application and service accounts (or, if no account was given, for the computer account of the server).
* If you use SQL authentication, the same permission for the SQL account.
* If WSUS is on the same server as Easy2Patch, also `UPDATE` on `dbo.tbUpdate (IsLocallyPublished)` in `SUSDB` for the Windows account of the `Easy2Patch` application pool. This update is done with the Windows account even when SQL authentication is selected.

The script that grants the permissions according to your setup (single server, distributed, LocalSystem, gMSA, domain account): [SCCM and WSUS database permissions](../../kurulum/sccm-wsus-veritabani-yetkileri.md).

## Common problems

| Symptom | Possible cause |
|---|---|
| The test fails with "Check the connection settings" | The server / instance name is wrong, the SQL port is closed in the firewall, or the account has no permission to log in. |
| Certificate error | The certificate of SQL Server is not trusted. Make the certificate trusted, or turn on **Trust server certificate** temporarily. |
| Event 3827 in Logs (the SCCM database and the SMS Provider point to different sites) | The SCCM database belongs to another site (for example the central administration site). Change the database to the `CM_<site code>` database of the site that the SMS Provider belongs to ([Tracking sync and duplicate protection](../../yazilim-yonetimi/uygulamalar-sccm.md#tracking-sync-and-duplicate-protection)). |
| The dashboard and reports are empty | The connection works but the inventory has not been collected yet; check that the Easy2Patch service is running and that the **Inventory snapshot** job succeeded ([Jobs](../../kayitlar/gorevler.md)). |
