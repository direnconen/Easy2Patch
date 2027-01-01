# Backup recommendations

[Türkçe](../../docs/kurulum/yedekleme.md)

The state of Easy2Patch is held largely in its own database. Backing up the items below regularly lets you bring the installation back quickly after a server failure or during a move.

## What should be backed up?

| Item | Why | How |
|---|---|---|
| **Easy2Patch database** | Settings, channel plans, product custom settings, custom applications, publish history, audit records and report schedules are kept here. | With your organization's SQL Server backup policy (full backup and, if needed, transaction log backups). |
| **Settings files** | `appsettings.json` (encrypted database connection string and session key) and `appsettings.Production.json`. | A copy of the two files in the site root; keep it in a location with restricted access. |
| **Settings export file** | To apply the settings quickly to another server. | **Settings › General Settings › General › Export settings**. If you include secrets, the file is encrypted with the password you set ([Exporting and importing settings](../ayarlar/ayarlari-disa-ice-aktarma.md)). |
| **Signing certificate** | If the certificate that signs publishes is lost, the new certificate has to be distributed to clients again. | Get a password-protected PFX file with **Settings › Management › Certificate › Export certificate (.pfx)** ([Certificate](../ayarlar/yonetim/sertifika.md)). |
| **Custom application installation files** | The installation files you uploaded are kept in the `Download` folder on the download drive (for example `E:\Download\<upload id>\`). | Include the `Download` folder in your file backup, or keep the source files separately. `Download\Temporary` is a cache; it does not need to be backed up. |
| **Search lexicon additions** | Synonyms and report-linked phrases you added to report search. | **Search lexicon › Export / import › Download as JSON** ([Natural language search](../raporlar/dogal-dil-arama.md)). |
| **Audit record archive** | Immutable evidence for compliance audits. | **Signed export** on the **Logs** page ([Integrity verification and signed export](../kayitlar/butunluk-dogrulama.md)). |

## Before an upgrade

The application does not back up the database during an upgrade. Before every upgrade, take a full backup of the Easy2Patch database yourself; if the upgrade does not go as expected, this backup is your way back ([Upgrade › Rollback](yukseltme.md#rollback)).

The `Easy2Patch_premigrate_<date-time>.bak` files that earlier versions left in the SQL Server backup folder are not deleted automatically; after you have verified the upgrade, clean them up according to your organization's retention rules.

## Restore order

1. Stop the application pools (and the old `Easy2PatchWorker` service, if there is one).
2. Restore the database.
3. Put the site folder and settings files in place.
4. Import the signing certificate into the **Personal** store of the server's local computer (if needed, with **Import certificate (.pfx)** on the **Certificate** page).
5. Start the application pools; check on the **About** page that the components are fine.

> [!WARNING]
> A settings export file does not replace a database backup. Logs, publish tickets, inventory, catalog data and the users' two-factor authentication records are not written to this file.
