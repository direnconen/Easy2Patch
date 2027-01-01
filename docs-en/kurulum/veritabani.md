# Database creation and upgrade

[Türkçe](../../docs/kurulum/veritabani.md)

For Easy2Patch's own database (default name `Easy2Patch`) you **do not need to run any SQL script** at installation or upgrade. The application creates the database at first startup, upgrades it and fills it with default data itself.

## At first installation

* The [Setup wizard](kurulum-sihirbazi.md) creates the database: the account that runs the wizard (or the SQL account entered in the wizard) must have `sysadmin` permission. You select the folder for the data and log files in the wizard. The wizard grants `db_owner` on the database to the application pool identity.
* If your database administrator created an empty `Easy2Patch` database beforehand, `db_owner` on that database alone is enough.
* If the wizard was not used, the database is created at the first startup of the application. For this, the application pool account temporarily needs the `dbcreator` permission.
* Initial data such as roles, default settings, the built-in `root` account and the timestamp server list is written. This can be run again; it does not duplicate existing records.

## Connecting to a restored database

If you reinstalled Easy2Patch and will use an Easy2Patch database restored from a backup, select the **Recovery** scenario in the setup wizard. The wizard asks for `db_owner` permission on the database, reads the Active Directory settings and administrators from the database and asks you to set a new `root` password. If the database is from an older version, it is upgraded at first startup ([Setup wizard](kurulum-sihirbazi.md#scenarios)).

## On upgrade

When a new version starts for the first time, the application performs these steps in order:

1. **Single upgrade lock:** only one component upgrades at a time; the web application and the Easy2Patch service wait for each other.
2. **Recognizing the old schema:** in databases coming from the 4.0.x schema, missing steps are completed.
3. **Schema upgrades:** pending upgrades are applied.
4. **Schema verification:** if there is a missing table, column or index, it is repaired **by adding** only.
5. **Initial data:** default settings and roles that come with the new version are added; your existing values are not changed.

The application does **not** back up the database before an upgrade. Take your own backup before upgrading ([Backup recommendations](yedekleme.md)); this backup is your way back.

### No data loss

In Easy2Patch upgrades, schema changes are **additive only**: new table, new column, new index. Existing tables and columns are not deleted, renamed or emptied. Customer data (product plans, publish history, settings, logs) therefore remains as it is after an upgrade.

### First startup time

The web application responds immediately at startup; the upgrade runs in the background. While the upgrade and startup preparations continue, the browser shows the **Easy2Patch is updating** page, and the application opens by itself when it is ready. This page does not appear in normal startups (without an upgrade). The moment the application is ready is logged with event **2491**; it shows how long startup took and how many requests were held during that time.

* If the database cannot be connected to, the application pool account lacks permission, or another server is upgrading at the same time, the upgrade is **retried automatically** (at intervals of 15 s, 30 s … at most 5 min; event **4494**). When you fix the problem, you do not need to restart the application.
* If the upgrade itself fails (event **8402**) or a background service cannot start (event **8452**), the browser shows the **Easy2Patch could not start** page. Review the details in the application log, fix the problem and restart the application pool.

Problems during startup are written to the log files in the `Logs\` folder and to the Application log in Windows Event Viewer.

### Switching between the Store preview package and the standard package

Before switching from the Store apps preview package to the standard package on the same database, run the `01_master-icin_store-migration-kayitlarini-ayir.sql` script. The script does not touch the Store tables or their data; it only moves the Store schema records to a backup table.

* **Returning to the Store package:** the package puts the records in the backup back itself at startup and removes the backup table; no manual script is needed. Information event **1689** is written to the log file.
* **If there are no Store tables:** if the backup table exists but the Store tables are not in the database, the records are not put back. The backup table is removed before the migrations, the record names are written to the upgrade log, and the Store tables are created again (warning event **3689**).
* **If putting back fails:** startup stops with **8402**. The message states the reason and the `02_storeapp-oncesi_kayitlari-geri-koy.sql` script; run the script and restart the application pool. For a temporary database error such as a lost connection or a timeout, startup is retried automatically.
* **Store packages 4.2.0.1413 and older** do not put the records back themselves. Run script 02 before installing one of these packages; otherwise startup stops with the error "There is already an object named 't_StoreCatalogApps'".

## Checking the schema

The **Database schema** section at the bottom of the **Settings › General Settings › Maintenance** page shows this information:

| Field | Meaning |
|---|---|
| **Schema version** | The last schema upgrade applied to the database. |
| **Pending upgrades** | Upgrades not yet applied; normally "No issues" is shown. |
| **Inconsistencies** | Problems such as a missing table, column or index, or an unknown update, with their details. |

The **Validate database schema** operation on the same page runs the check again immediately. The schema version is also shown on the **About** page.

## Sharing the SQL Server instance with other databases

The Easy2Patch database can be on the same SQL Server instance as the SCCM (ConfigMgr) site database. In that case the two products share the same processor, memory, disk and thread pool; a heavy operation on the SCCM side (inventory processing, reporting, maintenance tasks) can slow Easy2Patch down, and Easy2Patch reports can slow SCCM down. When the instance is overloaded, Easy2Patch shows the database status screen and SCCM queries time out at the same time.

Recommendations:

* If possible, put the Easy2Patch database on a separate SQL Server instance.
* If a separate instance is not possible, limit **max server memory** on the instance so that there is room left for the operating system and other services; if needed, use Resource Governor to separate the resource share of the two applications.
* Monitor CPU, memory, disk latency and `THREADPOOL` waits; move backup and maintenance jobs outside peak hours.
* What to look at in an outage: [Database is not responding](../sorun-giderme/veritabani-yanit-vermiyor.md).

## Old tables after an upgrade

Tables left from earlier versions that are no longer used (for example the tables of the old scheduler) are not deleted; they are only unused. They do not harm your data.
