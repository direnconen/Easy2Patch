# Applications (SCCM)

[Türkçe](../../docs/yazilim-yonetimi/uygulamalar-sccm.md)

The **Software Management › Applications (SCCM)** channel publishes third-party products in the catalog to Microsoft Configuration Manager as **applications** and deploys them to collections if you want. This channel appears in the **Advanced**, **Enterprise** and **Demo** licenses.

![Applications (SCCM) page](../../docs/.gitbook/assets/yazilim-uygulamalar.png)

## Prerequisites

* The SMS Provider server and authentication must be defined on the **Settings › Connection Settings › SCCM** page ([SCCM connection](../ayarlar/baglanti-ayarlari/sccm.md)).
* On the **Settings › Deployment Settings › Application** page, the content source share (UNC) and the distribution points to distribute the content to must be selected ([Application deployment](../ayarlar/dagitim-ayarlari/uygulama.md)).
* For installed device counts and reports, the SCCM database must be defined on the **Settings › Connection Settings › Database** page ([Database](../ayarlar/baglanti-ayarlari/veritabani.md)).

## What happens in a publish?

1. The installation file is downloaded and verified against the SHA-256 value in the catalog.
2. The files are copied to the content source share.
3. The application and deployment type are created in SCCM (install / uninstall commands, detection method and maximum run time come from the catalog or the product's custom settings).
4. If **Distribute content to DPs during publishing** is on, the content is sent to the selected distribution points.
5. If **Create a deployment automatically after publishing** is on or **Publish & deploy now** was used, a deployment is created to the target collections.

What happens when a new version arrives in the catalog is decided by the **When the catalog brings a new version** option on the **Settings › Deployment Settings › Application** page: the same SCCM application is updated with a new revision, or the old one is retired and a new application is created (in this case the last N versions are kept).

If the new version cannot be deployed to any target collection, the previous version is not retired and the last N versions cleanup is not done; the previous version and its deployments stay active and event **3222** (previous version kept: the new version could not be deployed) is written. Fix the deployment error and deploy the product again; the previous version is retired at the publish of the next version.

## Tracking sync and duplicate protection

Easy2Patch tracks every SCCM application it publishes with a tracking record. It writes the application through the SMS Provider, and in the tracking sync it reads it from the SCCM database. The sync runs at every publish run, with the **Sync** button and in maintenance jobs.

### When the record of an application not visible in SCCM is removed

The tracking record of an application not visible in the SCCM database is **not removed immediately**. The record is removed only when two conditions are met together:

* the application must not have been seen in **3 consecutive syncs**;
* **at least 60 minutes** must have passed since it was first not seen.

This rule is fixed; there is no setting.

**Why?** A newly created application can appear in the SCCM database with a delay of a few seconds to a few minutes. This delay happens on a busy SQL, a slow SMS Provider or in replication between sites. Previously the sync deleted the new record in this case. The next publish considered the product never published and opened a second application in SCCM.

**What do you see during this time?**

* The product continues to appear in the list with its last publish status.
* Publish runs use the same application and do not open a new one.
* No event is written in Logs.
* The counter is reset as soon as the application appears in the database.

If you deliberately deleted the application from the SCCM console, the record is removed by itself after 60 minutes and 3 syncs at the latest. If you do not want to wait, you can trigger the syncs in between with **Sync**. If a version in deployment is removed, event **3139** is written.

If the sync would remove an unusual part of the tracking records at once (half or all), it deletes no record. In this case event **3122** is written; this protection still applies.

### New version whose tracking record is lost

Sometimes the application of a new version is created in SCCM but the tracking record cannot be written. Example causes: lost response, timeout, lock removal. While the previous version is tracked, such an application used to remain orphaned permanently; now it is recognized in two ways:

* **Next publish:** SCCM is searched for an untracked application with the same product stamp, same version and same option (Application / Update). If found, no new application is created and that application is used. The previous version is retired as usual.
* **Sync:** an application of this kind is taken into tracking if it is a different version from the tracked versions and was created after them. The next publish run distributes the content, deploys if automatic deployment is on and retires the previous version.

A second application carrying the same version as a tracked version is a real duplicate. It is not taken into tracking; it is counted as "duplicate" in the summary of event **3126**. Easy2Patch does not delete any application in SCCM by itself.

### The SCCM database and SMS Provider point to different sites (event 3827)

Once per run, the sync compares two site codes:

* the site of the SCCM database on the **Settings › Connection Settings › Database** page;
* the site the SMS Provider is connected to.

If the two differ, event **3827** (warning, user action) is written. This usually happens when the database points to the central administration site (CAS) and the Provider to a primary site. Easy2Patch creates the application in the Provider's site, but the database sees it only after replication. If replication is delayed or broken, new applications appear late.

**What to do?** Point the database setting to the database of the Provider site named in the event (`CM_<site code>`).

If one of the site codes cannot be read, no warning is written.

### Support checklist

If you see more than one application of the same product and version in the SCCM console, the cause is found from the following traces in Logs. The **Logs › Publish** details also show the run notes: the number of SCCM applications left untracked, the number of operations that timed out and that the run was stopped with **Unlock publish jobs** ([Publish records](../kayitlar/yayin-kayitlari.md)).

| Where to look | What it tells | What to do |
|---|---|---|
| Event **5121** and the product row in the ticket "Publish incomplete: … could not complete its tracking record" (with the cause) | The application was created in SCCM but the tracking record could not be completed. The cause field distinguishes: the tracking record could not be written, the content package is not visible yet, the SCCM database could not be read or is not defined. | The next publish or sync completes it. If it continues, check the SCCM database connection. |
| Event **3124** / **3109** | The SCCM database is not defined; untracked applications cannot be searched, publishing does not start. | Define the SCCM database in **Settings › Connection Settings › Database**. |
| Event **3126** | Untracked application numbers of the sync: taken into tracking, duplicate, product not in the catalog, unreadable, awaiting a match decision. | Check in the console that the duplicates have no deployment and retire or delete them. |
| Event **1180** / **3181** / **3182** | The publish reused the same version left untracked in SCCM (3181: there are other duplicates too) or the search could not be done. | For 3181, examine the other duplicates; if 3182 continues, check SMS Provider access. |
| Event **5109** and in the ticket "The run ended before this product finished" | The product exceeded the time limit. While the operation on the target continues in the background, the channel lock is held for at most 25 minutes; the waiting publish does not send the same product a second time. | For large content, set **Per process timeout (seconds)** to at least 1200. |
| In the ticket "Stopped: … Unlock publish jobs" and event **3674** | The lock was removed manually; the running publish was stopped. The lock is kept until the publish ends. | Do not remove the lock while a publish is running; publish again after the lock is released. |
| Event **3827** | The SCCM database and SMS Provider point to different sites; new applications appear late in the sync. | Point the database to the database of the Provider's site (above). |
| Event **3185** | The scripts could not be signed again; the application was not changed and is tracked. | Check access to the time-stamp address through the proxy server; signing is retried by itself. |

## Columns in the list

| Column | Meaning |
|---|---|
| **Product** | Product name, vendor, architecture, package type and category. Custom applications have the **CUSTOM** badge. |
| **Version** | The version of the package in the catalog; below it the vendor's release date. |
| **Size** | Size of the installation file. |
| **Risk (CVSS)** | The highest CVSS score of the product's known vulnerabilities, the CVE count and those added in the last 90 days. |
| **Installed (latest)** | Number of computers that have the latest version installed; SCCM, WSUS and Intune are read together, the same computer is counted once. |
| **Required** | Computers that a required deployment says need the latest version (installation in progress or failed) and that are not installed yet. Computers whose deployment state is **Unknown** in SCCM are not counted, they are written on a separate line in the details. "—" before the product is published. |
| **Older version installed** | Computers that have an old version of the product installed. "—" for custom applications. |
| **Plan** | **In the plan**, **Manual** or **Not in plan**. |
| **Status** | Result of the last publish ([Row states and colors](satir-durumlari.md)). |

## Channel-specific buttons and actions

| Item | Description |
|---|---|
| **Sync** | Reads the list of Easy2Patch objects in SCCM again and syncs Easy2Patch's records with the real state in SCCM. Use it after applications that were manually deleted or changed from the SCCM console. |
| **N matching candidates** (badge) | Shows untracked applications left from Easy2Patch 3 or old 4.x versions; you can adopt or retire them from the window ([SCCM applications left from Easy2Patch 3 and old 4.x versions](sccm-eski-uygulamalar.md)). |
| **Add custom application** | Adds an application that is not in the catalog ([Custom applications](ozel-uygulamalar.md)). |
| **Publish & deploy now** | Creates a deployment to the target collections right after publishing ([Publish now](simdi-yayinla.md)). |
| **Expire** | Retires the application in SCCM; clients no longer receive this version. The object is not deleted and can be sent again if needed. |
| **Remove app from SCCM** | Deletes the application and its related objects from SCCM. Cannot be undone. |
| **Remove deployment from SCCM** | Removes only the deployments; the application stays in SCCM. Appears on deployed products. |

**Delete deployment** in the Maintenance window lets you choose from a list which deployments to delete ([Objects on the target](hedefteki-nesneler.md#delete-deployment)).

## Product custom settings

In the **⋯ › Custom settings** window, the display name, icon, install / uninstall commands, installation behavior, automatic deployment, deployment purpose, target collections, content folders and run times can be defined differently from the general settings for a product. Details: [Custom settings](ozel-ayarlar.md).

## Related settings

The **Related settings** menu on the status card takes you to the settings pages of this channel: **Deployment Settings · Application**, **Connection Settings · SCCM** and **General Settings · Maintenance**.
