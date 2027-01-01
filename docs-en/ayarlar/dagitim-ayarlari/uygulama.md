# Application deployment (SCCM)

[Türkçe](../../../docs/ayarlar/dagitim-ayarlari/uygulama.md)

The **Settings › Deployment Settings › Application** page determines how published applications are created in SCCM, where the content is distributed and how the deployment is done. The values are defaults; you can change them per product with **Custom settings**. The page is shown with **Advanced**, **Enterprise** and **Demo** licenses.

![Application deployment (SCCM) settings](../../../docs/.gitbook/assets/ayarlar-uygulama.png)

## Publishing (creating the SCCM application)

| Field | Default | Description |
|---|---|---|
| **When the catalog brings a new version** | Update the same SCCM application | **Update the same SCCM application (overwrite, new revision)**: the same application is updated with the new content. **Retire the old one and create a new SCCM application**: the old application is retired, the new version is created as a separate application and old versions are cleaned up according to the **Keep the last N versions** number. |
| **Keep the last N versions** | 5 versions (1–10) | Only in retire mode. The active version + the last N retired versions are kept; older ones are deleted (the supersede relationship is removed first). The supersede relationship is removed only from the later version that Easy2Patch created for that product. If the retired version's deployments are closed (retiring closes the deployments), the version is deleted together with its closed deployments. A version that has an active deployment, that another application depends on or that a task sequence uses is not deleted; a warning is written and shown on the product row. Task sequences are not touched. |
| **Concurrent SCCM operations (products)** | 1 (1–3) | The number of products processed at the same time in the SCCM phase (creating / overwriting the application, content distribution, deployment). **1**: products are processed one at a time; the download, content copy and script signing of the following products are still prepared ahead in the background. **2 / 3**: that many products are sent at the same time, each with a separate connection to the SCCM provider (SMS Provider); publishes with many products get shorter, but the site server and the SCCM database take more load at the same time. Tracking records are still written in order. Try with 2 in a test environment first. |
| **Find the previous version quickly** | Off | The way the SCCM helper finds the previous version. When off (default), the whole application found with `SELECT * FROM SMS_ApplicationLatest WHERE CI_UniqueID LIKE …` is read. When on, small equality queries are used (`ModelName = …`): the supersede relationship is built only from the version and deployment type rows, and in overwrite the application is found by name instead of a LIKE scan. If any check does not hold, it falls back to the full read on its own; the number of applications and deployments, task sequence protection and duplicate protection do not change. **Try it on a test SCCM site first** ("How to try quick find" below). |
| **Keep existing deployments** | Off | What happens to existing deployments in every publish that overwrites the application: when on, existing deployments are not touched and no deployment is added to the target collections; when off, all existing deployments are removed, and if automatic deployment is on and there is a target collection, the application is deployed again only to them, otherwise it stays without a deployment. Details: [Deployments on overwrite and retire](#deployments-on-overwrite-and-retire). The option applies only in overwrite mode; in **Retire + new** mode it is disabled (the value is kept). In that mode, the old version's deployments are moved by the **Copy the old version's deployments to the new version** option. Store apps are always updated in place (there is no retiring) and use the saved value of this option in **Retire + new** mode too ([Store apps](../../yazilim-yonetimi/store-uygulamalari.md#existing-assignments-and-deployments)). |
| **Copy the old version's deployments to the new version** | On | Shown and applies only in **Retire + new** mode (in overwrite mode, **Keep existing deployments** applies). Details below: [Copying deployments when retiring](#copying-deployments-when-retiring). |
| **Allow install from task sequence** | Off | The "Allow install from task sequence" property of the SCCM application. When on, the application can also be installed without a deployment by the "Install Application" step in task sequences. |
| **Desktop shortcut** | Leave as is | **Leave as is**: whatever the installer does happens. **Remove**: shortcuts that the installer puts on the desktop are deleted after install, update and repair; leftovers are cleaned up on uninstall. **Create**: if the installer did not add one, a shortcut is put on the public desktop and deleted on uninstall. You change it per product with **Custom settings**. The change applies to new publishes and new versions; **Resend** is needed for already published products. Rules: [Desktop shortcut](../../yazilim-yonetimi/ozel-ayarlar.md#desktop-shortcut). |

### Copying deployments when retiring

In retire + new mode, when the previous version is retired, its SCCM deployments are not deleted but **closed** (disabled): the deployment stays in the console with all its settings, and the old version is not installed on new devices; after the clients' next policy refresh it does not appear in Software Center either. You can look at the old version's deployment or, if needed, enable it again manually in the SCCM console. When the version falls outside the **Keep the last N versions** limit, it is deleted together with its closed deployments. Software installed on devices is not uninstalled. When **Copy the old version's deployments to the new version** is on (default), the order is:

1. The new version is created and its content distributed; no deployment is added to the target collections (even if automatic deployment is on, including **Publish & deploy now**).
2. All deployments of each previous version to be retired are read (including manually added deployments).
3. Each deployment is created in the new version with the same settings: target collection, purpose (Available / Required), action (install / uninstall), whether it is enabled, start time, deadline, end time, UTC / local time, user notifications and Software Center visibility, installation and restart outside the maintenance window, restart suppression, Wake on LAN, persistence on devices with a write filter, administrator approval, installation priority, distribution point location, alert and status message options, "automatically upgrade superseded versions". The application identity is that of the new version; policy bindings tied to the previous version's deployment types are not copied.
4. Only after this is the previous version retired.

Rules:

* **Same collection**: if it exists in more than one previous version, the deployment of the newest version is taken.
* **If the previous version has no deployment**: the new version also stays without a deployment (even if automatic deployment is on); use **Revert to install deployment** to deploy.
* **Deployment name**: if the name contains the previous application's name, it is replaced with the new application's name (for example `Contoso Agent 1.0_Deployment` → `Contoso Agent 2.0_Deployment`); otherwise the name stays as it is.
* **Deadline**: a deadline in the past becomes "now" in the new deployment (the same as Easy2Patch's required deployment); a future deadline stays as it is. The comparison is made according to the deployment's time mode (UTC or the server's local time). Start and end times are copied as they are.
* **Error**: if a collection's deployment cannot be copied (permission, collection deleted and so on) or the previous version's deployments cannot be read, that previous version is **not retired** and stays active; that collection continues to be deployed with the previous version. Event 5221 (5222 for a read error) is written for each collection and a note is added to the product row. The deployments of the collections that could be copied stay in the new version (1220). A previous version that stays active is tried again when the next version is published; to solve it without waiting, you can add the deployment to the new version manually in the SCCM console and retire the previous version from the **Maintenance** window.
* **When off**: the previous version is retired and its deployments are closed, deployments are not copied; if automatic deployment is on and there is a target collection, the new version is deployed only to them, otherwise it stays without a deployment. If a deployment is attempted but goes to no collection, the previous version is not retired (3222 in **Logs**).
* **Per product**: in the **Deployment** section of the product customization (when the product's effective mode is retire + new) you can select **Inherit / On / Off**.
* Task sequences are not touched.

### Deployments on overwrite and retire

A new version, **Resend**, or a customization change (including target collections) or script signature change of the same version overwrites the application or (in retire + new mode) creates a new application. Only the two options below determine what happens to the existing deployments; it makes no difference whether the run is manual, scheduled or a plan run.

| Mode and option | There is a target collection, automatic deployment on | No target collection or automatic deployment off |
|---|---|---|
| **Overwrite**, **Keep existing deployments** off | All existing deployments are removed; the application is deployed only to the target collections. | All existing deployments are removed; the application stays without a deployment. |
| **Overwrite**, **Keep existing deployments** on | Existing deployments stay; target collections are not added. | Existing deployments stay. |
| **Retire + new**, **Copy the old version's deployments to the new version** off | The previous version is retired; the new version is deployed only to the target collections. | The previous version is retired; the new version stays without a deployment. |
| **Retire + new**, **Copy the old version's deployments to the new version** on | The previous version is retired; its deployments are copied to the new version, target collections are not added. | The previous version is retired; its deployments are copied to the new version. |

* **Removal time**: when keep is off, existing deployments are removed as soon as the new revision is created, before content distribution (1203 in **Logs**, with the number of deployments removed). If they cannot be removed, nothing is deployed to the targets and 5220 is written.
* **Publish & deploy now** treats automatic deployment as on for this delivery: when keep or copy is off, the application is deployed to the target collections. When keep or copy is on, this action does not add a deployment either; the item message says "… is on. Use Deploy (deploy only) to add the deployment." To add a deployment, use **Revert to install deployment** (deploy only, does not publish again).
* **Publish now** (without deployment) still removes existing deployments when keep is off; the application stays without a deployment.
* **If the signing certificate changes**, applications whose detection script was signed with the old certificate are signed again and overwritten in the next run, and the same rule applies: when keep is off, their deployments are removed; if automatic deployment is also off, the applications stay without a deployment. Review these two settings before changing the certificate.
* Products in ring publishing follow the ring rule.

## Content

| Field | Default | Description |
|---|---|---|
| **Content source share (UNC)** | — | The share that installation files are copied to (for example `\\server\share$`); the content source of the SCCM deployment type is this folder. The Easy2Patch service account must be able to write to this share, and the SCCM site server must be able to read it. Required. |
| **Distribution points / DP groups to distribute content to** | — | The distribution points and distribution point groups that the content is sent to during publishing; clients download the content from these points. In the **Pick…** window the list is read from SCCM ("Read from SCCM"). At least one selection is required while **Distribute content to DPs during publishing** is on. |
| **Distribute content to DPs during publishing** | On | When on, the content is sent to the selected distribution points during publishing. When off, you must start content distribution manually from the SCCM console. |
| **Content behaviour on slow or metered networks (deployment type)** | Do nothing (do not install) | Content behavior when the client is on a slow or metered network (for example VPN): **Do nothing (do not install)**, **Download content and install locally**, **Download content for streaming**. If "Do nothing" is selected, installation is not done until the client is back on a fast network. |

## Deployment

| Field | Default | Description |
|---|---|---|
| **Create a deployment automatically after publishing** | Off | When on, an SCCM deployment to the target collections is created for each published application. If the application already has a deployment on a collection (even a disabled one), no new deployment is opened on that collection; it is matched by collection ID, so renaming the collection in SCCM does not create a duplicate deployment. When off, the application is published and you do the deployment manually (or use **Publish & deploy now**). |
| **Deployment action** | Install | **Install**: the application is installed on the devices in the target collections (the behavior of earlier versions). **Uninstall (required only)**: an uninstall deployment is created in SCCM; the purpose is always **Required** (**Deployment purpose** is locked, the saved purpose is kept for install) and uninstall always goes with "E2PDTTool.exe /u" (if the uninstall command is empty, DT Tool finds the product's uninstall command in the registry; only if an empty direct command is set as `~` is it skipped without sending an uninstall deployment, 3207 in **Logs**; **Uninstall** cannot be saved for such a product in product customization). You can change it per product in **Customization › SCCM › Deployment**, and for a single delivery in the **Publish now** window. Details: [Publish now › Deployment action](../../yazilim-yonetimi/simdi-yayinla.md). |
| **Deployment purpose** | Available | **Available (offered in Software Center)**: the user installs it. **Required (deadline: now)**: installation starts on clients on its own; the deadline is the same moment as the start of the deployment (the deployment is written with UTC time, so the server's time zone does not shift the deadline). If the device has an SCCM maintenance window, installation and restart happen when the window opens; "install outside maintenance windows" is off in these deliveries ([Maintenance window and installation time](../../yazilim-yonetimi/bakim-penceresi-ve-kurulum-zamani.md)). |
| **Target collections for automatic deployment** | — | The SCCM device collections that automatic deployment targets; the list is read from SCCM. At least one collection is required while **Create a deployment automatically after publishing** is on. |

### A change to the deployment setting applies only to new versions

Turning the **Create a deployment automatically after publishing** setting on or off does not change the deployment of versions already published in the target. A version keeps the deployment state of the setting it was published with:

* A version published without a deployment while the setting was off is not deployed in a scheduled run or with **Run the plan now**, even if the setting is turned on later. 1207 (the deployment setting was not applied to this version) is written in **Logs**.
* The deployment of a version deployed while the setting was on is not removed when the setting is turned off.
* When a new version arrives in the catalog, the new version is published according to the setting at that time: deployed if on, not deployed if off.
* If the same version is published again (because the product customization or script signature changed), the deployments are handled according to [the four rules](#deployments-on-overwrite-and-retire); the automatic deployment setting is read with the value of that run.
* If the target collections of the same version are changed with product customization, the next run overwrites the application because the customization changed, and the four rules apply: when **Keep existing deployments** is off, all existing deployments are removed, and if automatic deployment is on, the application is deployed only to the new list; when on, existing deployments stay and new collections are not added. To add deployments to the new collections without publishing again, use **Revert to install deployment**: a deployment is added to the new collections, and a deployment on a collection removed from the list is not deleted (the ticket item names the kept collections; to remove one, use **Delete deployment**). In a collection that has a deployment with the same action, the purpose / deadline selected in the window is updated in place.
* If a deployment was requested at the first publish of a version (the setting was on or **Publish & deploy now** was used) and the deployment failed or did not reach some of the target collections, each later scheduled run retries the deployment once; when the missing collections are completed, retrying stops. This does not count as a setting change: even if the setting was turned off later, the request of the first publish is completed (1208 in **Logs**, the reason says the state of the setting). A version published without a deployment is not retried.
* Event 1207 and the "deployment not changed" note are written only for a version with no deployment, once per version.

To deploy a version that is already published, send the product with **Publish & deploy now**. This explicit action, **Resend (overwrite)** and products in ring publishing are not affected by this rule; if the application is overwritten, [the four rules](#deployments-on-overwrite-and-retire) apply.

### List picker

The **Pick…** button on the distribution point and collection fields opens a searchable window: **Search…**, **Type** (Distribution point, DP group, Collection), a **Selected / Not selected** filter, **Refresh list**, **Apply**, **Clear**. If the list cannot be read from SCCM, it shows "The list could not be read from the server; the current selection is kept."

## Recommendations

* In a new installation, first deploy to a small test collection with the **Available** purpose; after watching the results in the **Deployment status** section, widen the collections.
* The **Required** purpose means that installation can interrupt the user's work; choose the Process conflict setting accordingly ([Process Conflict](process-cakismasi.md)).
* You can watch old applications that pile up in retire mode in the **Maintenance** window ([Objects in the target](../../yazilim-yonetimi/hedefteki-nesneler.md)).

### Measuring the SCCM "create" step (Performance.log)

Each product's SCCM creation step is split into three sub-lines in `Logs\Easy2Patch.Performance.log` (the product name and user are not written; `corr` matches it with the ticket):

| Line | Detail fields |
|---|---|
| `step application create.helper` | `mode` (new / update / overwrite), `supersede` (0/1), `endpoint`, `status` and the SCCM helper times (ms): `connect`, `scope`, `build`, `content` (content digest), `read.query` + `read.get` (full read of the previous version) or `supersede.query` + `supersede.rows` (quick find), `serialize`, `put`; `supersede.light=1` shows that quick find was used, `supersede.fallback=1` that it fell back to the old way |
| `step application create.tracking` | `mode` (including resume), `pkgRetries` (number of waits because the content package was not found; 2 s / 5 s each), `status` |
| `step application create.folder` | `mode`, `outcome` (moved / already / skipped / failed), `new` (1: new application, folder queries skipped), `folder.queries` (number of folder queries sent to SCCM) |

The `ms` value is the line's own duration. For the share of a sub-step in the helper, look at the name in the detail: for example, `put=41000` shows that writing the application took 41 s. An old helper does not send times; the line is written with the basic fields only. The external call counter of scheduled publishes (`ext=…`) is now filled too.

### How to try quick find

1. On a test SCCM site, turn on the **Settings › Deployment Settings › Application › Find the previous version quickly** switch and save. (This switch is kept as `LightPreviousVersionRead` in the setting records; it does not exist in old records and counts as off.)
2. In **Retire + new** mode with **New version supersedes the previous one** on, publish a new version of a product that Easy2Patch published before.
3. In the `create.helper` line in `Easy2Patch.Performance.log`, `supersede.light=1` should appear and `supersede.fallback` should not; `supersede.rows` should equal the number of deployment types of the previous application.
4. In the SCCM console, look at the new application's **Deployment Types › Supersedence** tab: each deployment type should show the version of the deployment type in the same position of the previous application (**Replace**, "Uninstall" not selected). Publish the same product with the switch off and compare the two results.
5. Repeat with a product with many deployment types and with an update in **Overwrite the old one** mode (the `read.query` time should drop, and the application should stay the same).
6. If you see an unexpected difference, turn the switch off; the old way works as before.
