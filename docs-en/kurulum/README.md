# Installation and upgrade

[Türkçe](../../docs/kurulum/README.md)

Easy2Patch 4.2 is delivered as a single site folder and installed to IIS with the Easy2Patch setup program. After the installation, the **setup wizard** configures the IIS site, the database, the Active Directory connection, the `root` password and the administrators. The database is created or upgraded without running a separate script; your existing data is preserved.

| Page | Content |
|---|---|
| [Setup wizard](kurulum-sihirbazi.md) | New installation and recovery scenarios, steps, required permissions, prerequisite check, what is written to the registry |
| [Site folder, IIS and Easy2Patch service](site-klasoru-ve-iis.md) | The delivered folder structure, IIS site and application pools, the scheduler and required IIS settings, settings files |
| [Installation prerequisites — PowerShell scripts](on-kosullar-powershell.md) | IIS features, application pool and preload settings, report PDF/PNG (Edge) prerequisites, shutting down the old service and a read-only check script |
| [Requirements and permissions](gereksinimler-ve-izinler.md) | Runtime requirements: registry permission for the license copy, folder, certificate, SQL, SCCM, WSUS, Intune/Graph rights, network and proxy; by symptom and event number |
| [SCCM and WSUS database permissions](sccm-wsus-veritabani-yetkileri.md) | Permissions required for `CM_<site code>` and `SUSDB`; SQL script for single server, distributed, LocalSystem, gMSA and domain account |
| [Database creation and upgrade](veritabani.md) | Creating the database at first startup, automatic upgrade in the background (the "updating" page), schema check |
| [Upgrading from 4.0 and 4.x versions](yukseltme.md) | In-place upgrade steps, preserved settings, rollback |
| [Backup recommendations](yedekleme.md) | What to back up, when and how |

To move your settings to another server or import an Easy2Patch 3 settings file, see the [Export / import settings](../ayarlar/ayarlari-disa-ice-aktarma.md) page.

> [!NOTE]
> Before you start the installation, prepare the prerequisites, the service account and the server certificate described on the [System requirements](../baslarken/sistem-gereksinimleri.md) page.
