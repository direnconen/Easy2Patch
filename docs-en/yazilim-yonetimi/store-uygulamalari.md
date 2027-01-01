# Store apps

[Türkçe](../../docs/yazilim-yonetimi/store-uygulamalari.md)

The **Software Management › Store apps** page lists the **MSIX/AppX** apps that come from Microsoft Store: apps that ship with Windows, such as Calculator, Paint, Notepad and Snipping Tool, and the other free Store apps in the catalog. It shows the version, frameworks and known CVEs of each app. It publishes the app to Intune as a Win32 app or to SCCM as an application.

These apps do not appear in the Uninstall registry and are registered per user. They are not updated either when the Store is turned off by a GPO. This page updates them device-wide, without accessing the Store.

The page is shown with **Advanced**, **Enterprise** and **Demo** licenses (capability `store.apps`). Publishing also requires the capability of the target; see [Requirements for publishing](#requirements-for-publishing) (Intune) and [Requirements for SCCM](#requirements-for-sccm).

## Store catalog

Store apps come with a catalog that is **separate** from the classic catalog. The classic catalog, its screens and older Easy2Patch versions are not affected by this separation.

* **Sync:** The Store catalog is downloaded together with the classic catalog in the **Catalog sync** job, on its schedule (**Settings › [Schedule](../ayarlar/zamanlama.md#catalog-sync-card)**). There is no separate job and no separate schedule. If there is no new version, only a small pointer file is read. The version and app count of the Store catalog appear on the **Catalog sync** card.
* **Old job:** The separate **Store apps catalog** job of earlier versions has been removed. Its old runs still appear on the **Logs › [Jobs](../kayitlar/gorevler.md)** tab.
* **Address:** The Store catalog comes from the server that the catalog packages are downloaded from. There is no separate connection setting. The download uses the [Proxy](../ayarlar/genel-ayarlar/proxy.md) setting of Easy2Patch.
* **Checks:** The catalog first passes size, SHA-256, signature and content checks.
  * The signer must be the same as the one that signed the classic catalog.
  * If the signing certificate of the classic catalog does not chain to a root that Windows trusts, Easy2Patch saves that certificate itself (SHA-256 fingerprint). The Store catalog is accepted only if it was signed with the same certificate; another certificate with the same name is not enough.
  * If the certificate of the classic catalog chains to a trusted root, the certificate of the Store catalog must chain to a trusted root too.
  * A catalog that does not pass the checks is not used; the previous catalog stays.
  * A catalog older than the accepted one is not accepted.
* **First sync:** For the Store catalog to be accepted, the classic catalog must have been imported first. The classic catalog determines both the address and the signer of the Store catalog.

The status card at the top of the page shows the version of the Store catalog and the time of the last successful check. If there is no catalog yet or the last attempt failed, the warning under the card states the reason:

| Warning | What to do |
|---|---|
| The catalog service has not published a Store catalog yet. | Wait; when the catalog is published, it arrives with the next catalog sync. |
| The Store catalog address is unknown because the classic catalog has not been imported yet. | Complete the classic catalog sync ([Catalog sync](../sorun-giderme/katalog-esitleme.md)). |
| The signer of the classic catalog is not known yet… | It corrects itself after the next catalog sync. If it continues, the **Details of the last attempt** line in the warning states the reason. |
| The downloaded Store catalog failed the checks… | The previous catalog is in use. The reason is on the **Details of the last attempt** line in the warning. If it continues, contact support. |
| Proxy / DNS / TLS / timeout messages | Check the [Proxy](../ayarlar/genel-ayarlar/proxy.md) setting and the [Addresses to allow](../kurulum/erisilmesi-gereken-adresler.md) table. |

## Operating system line

The current version of many apps, such as Paint, Notepad and Snipping Tool, runs only on Windows 11. For this reason, every app is a separate row per **operating system line** in the catalog: **Win11**, **Win10** or line independent.

* Version numbers are compared **only within the same line**. A Win11 package cannot be installed on a Win10 device even if its number looks higher.
* Every row has a **Minimum OS** value. At publishing, this value is written into the requirement rule, and devices with an older Windows stay out of the publish.

## List

The page is made of the same components as the SCCM and Intune application lists. From top to bottom: status card, summary boxes, search and filter row, table.

### Status card

| Item | Description |
|---|---|
| **Catalog** tag | Version of the Store catalog and time of the last successful check. If there is no catalog or the last attempt failed, a warning appears under the card (see the table above). |
| **SCCM** / **Intune** connection tags | Connection state of the publish targets; the same as the tag on the SCCM and Intune pages. If the target is not configured, it reads **Target not configured**. |
| **Sync** | Reads the Store list and publication statuses again. It does not download the Store catalog; the catalog comes with the **Catalog sync** job. |
| **Test connection** | Tests the connection of the visible targets (SCCM, Intune). |
| **Related settings** | Goes to the deployment settings (SCCM application, Intune), Schedule and SCCM / Intune connection pages. |

Because Store apps have no separate maintenance operation, the card has no **Maintenance** button.

### Store plan banner

The banner directly under the status card shows the Store plan's own schedule. The banner is the same as the scheduled publishing banner on the SCCM and Intune pages: number of apps in the plan, repeat, next run and result of the last run. The Store plan is independent of the channel schedules. Even if the **Auto publishing** switch of a channel is off, the Store methods in the plan go to that channel on this schedule (see [Which run publishes](#which-run-publishes)).

* **Auto publishing:** Turns the scheduled run of the Store plan on or off.
* **Edit plan:** Changes the repeat and time. The time is the server's time. The Store plan has no "after the catalog sync" mode and no minute-based repetition.
* **Run the plan now:** Sends the methods in the plan without waiting for their time. It asks for confirmation first. In this run, methods are not bound by the scheduled process time limit. The whole run still lasts at most 15 minutes longer than this limit.
* **Next run:** The next run of a planned app also appears in the **Plan** column of the table. While the schedule is off, the column does not show the next run.
* **Permissions:** The banner is shown with the permission to view the schedule. The switch and **Edit plan** require the permission to change the schedule. **Run the plan now** also requires the Store publish permission.

The same schedule is on the **Scheduled publish — Store apps** row in the job list of the **Settings › [Schedule](../ayarlar/zamanlama.md#store-plan)** page.

### Channel publish banner

While a publish is running in one of the channels that publish Store methods (**Applications (SCCM)**, **Intune Applications**, **Intune Updates**), the lock banner of that channel appears directly under the status card. The banner is the same as the one on the channel pages: channel name, publish mode, product count, start time and who started it; progress, **Open progress** and **Stop**. If publishing runs in several channels at once, one banner is shown for each channel. The banner appears when publishing starts and disappears when it ends; you do not need to refresh the page. The short channel lock of a ring cycle shows no banner. See [Publish window and lock](yayin-penceresi-ve-kilit.md).


### Summary boxes

| Box | What is counted |
|---|---|
| **Apps** | App rows in the list: every operating system line and the **Older version** rows of the same line are counted separately (excluding frameworks). |
| **In the plan** | Apps that are in the scheduled plan of at least one target. |
| **Manual** | Apps that are not in the plan and whose last publication was started by a user by hand. A publication by the scheduled run or by CVE automatic publishing is not counted. |
| **Published** | Apps whose last publication succeeded. A publication removed from the target is not counted. |
| **Failed** | Apps whose last publication failed. |
| **Apps fixing CVEs** | Apps that fix a known CVE. |
| **Fixing exploited CVEs** | Apps that fix an actively exploited (KEV) CVE. |

Plan and publication state belong to the product line and appear on the row of the line's current version; they do not appear on rows tagged **Older version**. The number in each box is the number of rows shown in the list when you click that box; **Older version** rows, which have no plan and publication state, are therefore counted only in the **Apps** and CVE boxes. Because no device deployment record is kept for Store publications, there is no **Deployed** box. Clicking a number in a box filters the list to the records of that box only and marks the box; clicking the same number again removes the filter.

### Search and filters

| Field | Description |
|---|---|
| Search | Searches by name, package identity or Store ID. |
| **Publisher**, **Severity** | The same as the filters in the SCCM list. |
| **Status** | State of the last publication: Published, Failed, Waiting for approval, Queued (publishing in progress), Not published. |
| **In the plan / Manual / Not in plan** | Filters by publish mode. |
| **Line** | Filters the list to an operating system line (All, Windows 11, Windows 10). An app whose line is written in the catalog appears only in that line. The line of an app without one is found from its **Minimum OS** value: an app that requires 10.0.22000 (Windows 11) or later appears only on Windows 11, an app that also runs on older Windows appears in both lines. |
| **CVE** | Lists only apps that fix a CVE or an exploited (KEV) CVE. |
| **Show frameworks** | Also lists the shared frameworks (VCLibs, UI.Xaml, Windows App Runtime). Frameworks are not published on their own; they go with the app that uses them. |

The **Clear** button removes all filters. The search, filters, selected box and page are written into the address bar: the same list opens when you refresh the page or share the address. The `?only=frameworks` address lists only the frameworks.

### Table

| Column | Description |
|---|---|
| **App** | Store logo, name, publisher; below it the Store ID, architectures (x64, arm64, x86, neutral), package type (MSIX or MSIXBUNDLE) and, if any, the **Framework** / **Older version** tags. An app without a logo shows the first letter of its name. |
| **App version** | The same app version as in the `Get-AppxPackage` output on the device. The package (bundle) version also appears in the details panel. |
| **Size** | Size of the package. |
| **Risk (CVSS)** | Severity by the highest CVSS score of the fixed CVEs. |
| **CVE** | Number of known CVEs fixed by this version. If there is a CVE whose fix is in a newer version, "n open" is written next to it. |
| **Minimum OS** | Lowest Windows version the package requires; written into the requirement rule at publishing. |
| **Line** | The line the app runs on: **Windows 11**, **Windows 10**, or **Windows 10 and 11** for an app that runs on both. The line is found with the same rule as the **Line** filter. In the column filter, the **Windows 10 and 11** row lists only apps that run on both lines. |
| **Current / Old / Missing / Unknown** | Device counts of the product line; in each cell, **SCCM** and **Intune** are on separate rows (SCCM on the top row, Intune on the bottom; the source name is written only in the **Current** column, and the rows of the other three columns are aligned with it). Clicking a number lists the computers; hovering over or clicking the **i** icon next to the number shows the source and data time of the number. See [Device counts](#device-counts). The column sorts by the SCCM number, or by the Intune number if the SCCM numbers are equal; a source with no number stays at the end in both directions. The column filter shows a row if the number of one of the sources meets the condition; the numbers of the two sources are not added. |
| **Plan** | Plan state of the app (In the plan, Manual or Not in plan) and the next run if planned. |
| **Target** | One row per target and method: target (SCCM or Intune), method (**Application** = Install and keep current, **Update** = Update installed devices only), status tag, version and time of the last publication of that method; a calendar icon if the method is in the plan. A target with neither a publication nor a plan record shows as one dimmed row (for example **SCCM · Not published**). A method removed from the target counts as not published. A publication cut off while the application was restarting shows as **Failed**. Publication records are read every 30 seconds, and every 5 seconds while publishing runs or one of the Store channels is locked. While an app is being published by another route (the plan's scheduled run, the CVE rule or another user's publication), the row shows the **Publishing** badge. An app whose turn has not come in a plan run or bulk publish shows the **Queued** badge; when its turn comes, the badge becomes **Publishing**. Both badges open the progress window of that channel's publish ticket. If the method's application is no longer on the target, the row shows the **Not on target** tag (see [Not on target](#not-on-target)). The column sorts by the target and status of the app's newest publication; its filter selects target and status (for example **Intune · Failed**) and lists an app that has a row matching the selection. |

The left edge color of a row shows the plan state, as in the SCCM list: an app in the scheduled plan and an app published by hand have different colors. Clicking a column header sorts the list by that column; the filter icon in the header adds a filter to the column too. The list is split into pages; you choose the number of records per page below the table.

### Row menu and bulk actions

The menu at the end of a row (it also opens on right-click) and the bulk action bar that opens for selected rows are the same as in the SCCM list. For each target for which you have write permission and a license, these actions exist:

* **Add to scheduled plan** (**Change the plan entry** for an app in the plan) and **Remove from plan**.
* **Publish now**: publishes the app immediately. This action is disabled while the app is being published.
* **Object on target › Remove app from SCCM / Remove app from Intune** (in the bulk action bar **Delete from SCCM** / **Delete from Intune**): deletes the app from the target; see [Remove from target](#remove-from-target). The action is disabled, with the reason written, if the app has no application on that target or its publication is running.
* **Details**: opens the details panel.

Plan and publish actions are disabled on a row tagged **Older version**; the line is published and planned with its current version.

The action window asks for the same choices as the **Publish** section in the details panel: **Publish mode** (**Update installed devices only** or **Install and keep current**), collections in SCCM, groups and assignment intent in Intune. **Publish now** starts the selected apps as a single publish job; the server publishes the apps one after another and the window shows the progress view of the publish window of the SCCM list (see [Publish progress](#publish-progress)). Apps that the server does not start (for example ones whose publication started in the meantime) are listed once in the window with their reason and do not enter the progress view. If none can be started, no publish job opens. In plan actions, apps are sent one after another; the window does not close until sending finishes.

The **Change the plan entry** window opens by reading the entry in the plan: mode, assignment intent and collections or groups are as in the entry; the mode list contains only the modes that are in the plan for that target. Saving writes the same entry again.

In a bulk action, these apps are listed separately in the window with their reason and are not processed: frameworks, older versions, apps whose publication is running (publishing), apps already in the plan for that target (when adding to the plan; change the entry one by one) and apps not in the plan (when removing from the plan). There is no expire action for Store apps.

### Remove from target

**Remove from target** is the same as removal in the SCCM and Intune lists: the same **Confirm removal** window and the same removal job run.

* **What is deleted:** The applications of the product line that Easy2Patch published are deleted on the selected target: in SCCM, the SCCM application of both methods (**Application**, **Update**); in Intune, the Intune application of both methods. The other target does not change.
* **Task sequences:** An SCCM application used by a task sequence is not deleted; in the progress window its row reads **Kept: a task sequence uses the application; it was not deleted from the target.** and it does not count as failed. Task sequences are not touched.
* **Listed separately in the window:** Products with no application on that target, products whose publication is running, and products whose removal started from this screen has not finished yet are listed with their reason and are not removed; if all selected ones are like this, the **Remove** button is disabled. While the removal runs, the publication of that line does not start.
* **Repeated removal:** If the removal of all selected products from that target is already running (for example requested again from another window or after refreshing the page), a second removal does not start; the notification **Removal of these products is already running; no second removal was started.** appears and you can open the progress of the running job. If none of the selected products has an application left on that target (for example requested again from a stale list after the first removal finished), no removal is needed; the information **Nothing to remove: the selected products have no application on this target.** appears. Neither counts as an error; if **Also remove from the plan** is selected, the plan entries of that target are deleted in both cases.
* **Also remove from the plan:** If the product is in the plan for that target, the option is asked (selected by default). If selected, the plan entries of that target are deleted too; if not, the next scheduled run creates the application again. While the option is selected, the window names the methods that will be deleted (for example **Plan methods to be removed: Intune Install + Intune Update**): all methods of that target are deleted together. If the plan thus becomes empty, the next scheduled run ends with no products and the last run appears as **The plan has no products**.
* **Which channel it runs in:** Removal from Intune runs in the job of the **Intune Applications** channel, whether the method is **Install** or **Update**; removal from SCCM runs in the **Applications (SCCM)** channel. The progress window and the event record (1108, *product removed from target*) appear with the name of this channel.
* **Result:** The deleted method counts as not published in the **Target** column and summary boxes; its row in the **Publication history** becomes **Removed from target**. The next publication creates a new application on the target.
* **Logs:** The audit record lists the products whose removal started and the skipped products (no application on that target, publication or removal running) separately, with counts and names; if none of the removals started, the record says **could not be started** and counts as failed. If removal is already running, the record says **already running, attached to the running job**, and if the products have no application on the target, **not needed, product not on target**; both count as successful. In the SCCM and Intune delete events (SIEM), the application is written with its visible name (for example **Paint (win11)**).
* **Permission:** The same permissions as publishing to that target are required: for SCCM `sw.store.write` and `sw.app.write`, for Intune `sw.store.write` and `sw.iapp.write`. The permission to see the list of the channel that the removal job goes to is also required (`sw.app.view` for SCCM, `sw.iapp.view` for Intune); without it, removal does not start.

## Device counts

The **Current**, **Old**, **Missing** and **Unknown** columns show how many computers have the product line in which state. SCCM and Intune are counted separately; the numbers of the two sources are not added and appear as two rows in each cell. The numbers come with the list; when you open the page, the last known result appears immediately. The list and details panel do not connect to SCCM.

### What the counts mean

Only active computers on the Windows version the line runs on are counted (Windows 11 line: build 22000 and later; Windows 10 line: 10240–21999; both for a line-independent app). Each computer is counted once, in the first state that applies, in this order:

| State | Meaning |
|---|---|
| **Current** | The catalog version or a newer one is installed. In SCCM, if one of the users still has an old version, the computer still counts as **Current**: that user gets the new version at the next sign-in. The computer list shows this as a note. Detection works by the same rule (see Publishing to Intune › What happens on the device?). |
| **Old** | An older version of the app is installed. |
| **Missing** | The app list of the computer is known and this app is not in it. A computer whose app was removed by the user or by a deployment also counts as **Missing**. |
| **Unknown** | The app list of the computer is not known: in SCCM no Store inventory has arrived from the computer; in Intune the device is not corporate or its app list could not be read. On the Windows 10 and Windows 11 lines, a computer with an unknown Windows build also counts as **Unknown**. |

In the comparison, SCCM reports the version of the architecture-specific package (the **App version** in the catalog) and Intune reports the package (bundle) version; each source is compared with the type of version it reports.

### Requirements

* **SCCM:** In the hardware inventory of the client settings, the **Windows 8 Application** class (`SMS_Windows8Application`) must be on (**Administration › Client Settings › Hardware Inventory › Set Classes**). The class is on by default in SCCM. If it is not, the SCCM numbers show "—" and the cell explanation says **SCCM hardware inventory does not collect Store apps (Windows 8 Application class).** The SCCM connection of Easy2Patch and the SCCM license capability are required.
* **Intune:** Intune sync must be on and must read device details (**Settings › Connection › [Intune](../ayarlar/baglanti-ayarlari/intune.md)**, **Device details**). Intune gives the full app list only for **corporate** devices; personal devices or devices with unknown ownership count as **Unknown**.

### When the data is updated

* The **Store app inventory** job calculates the numbers. The job runs hourly; its runs appear on the **Logs › [Jobs](../kayitlar/gorevler.md)** tab.
* SCCM is read at most every 3 hours. If no new hardware inventory has arrived in SCCM and the catalog has not changed, the read is skipped; the data is still read again once a day.
* The sources have their own delay: SCCM clients send hardware inventory every 7 days by default; Intune refreshes detected apps about every 7 days per device. It can take this long for an installation or removal to be reflected in the numbers.
* Computers not seen in the last 60 days are not counted (an active computer with a client in SCCM, a device synced in the last 60 days in Intune).
* A clock icon in a cell shows that the data may be out of date: the source could not be read at the last read and the last successful data is shown, or the numbers were calculated for the line's previous catalog version. Hovering over it shows the time of the last successful data.

### What "—" means

If there is no number, the cell shows "—"; hovering over or clicking it shows the reason:

| Explanation | What to do |
|---|---|
| You may not view the channel of this source. | See [Permissions](#permissions). |
| SCCM hardware inventory does not collect Store apps (Windows 8 Application class). | Turn the class on in SCCM; the numbers arrive after clients send their next hardware inventory. |
| Intune sync is off. / Intune sync does not read device details. | Turn on sync and device details in the Intune connection settings. |
| The license does not cover this source. | Your license does not cover this source. |
| The inventory has not been read yet. / This line has not been counted yet. | Wait for the next run of the job. |
| Could not be read: … | The source could not be read; check the connection. If there was a successful read before, the numbers appear with the last successful data and a clock icon. |
| The catalog does not name the publisher of this product; it is not counted in Intune. | Intune reports the app with its publisher; a product whose publisher the catalog does not give is not counted in Intune. SCCM numbers arrive. |
| Framework and older version rows are not counted. | There are no numbers for rows tagged as frameworks and **Older version**; the line is counted on the current version row. |

### Computer list

Clicking a number opens the device window of the SCCM lists and lists the computers in that state in that source: computer name, last seen time, installed version and, if any, a note (**a user gets the new version at the next sign-in**, **not a corporate device**). Search is by computer name. The list comes from the same last read as the numbers; it opens only on a current version row that has a number (framework and **Older version** rows have no list).

### Permissions

The `sw.store.view` permission is enough to see the numbers; for the numbers and computer list of each source, the permission to see that source's channel is also required: `sw.app.view` for SCCM, `sw.iapp.view` or `sw.iupd.view` for Intune. Without the permission, that source's cell shows "—".

## Details window

Clicking the app name, double-clicking the row or pressing **Enter** on the row opens the details panel on the right. The panel has the same width and layout as the details panel of SCCM and Intune products. The top of the panel has the app name, publisher and line, Store ID and CVE tags; below them are this information:

* **Devices.** One row per source (SCCM, Intune) with the **Current**, **Old**, **Missing** and **Unknown** numbers, and below them the data time of each source or the reason there is no number; clicking a number opens the computer list. See [Device counts](#device-counts).
* Store ID, publisher, bundle version, file, SHA-256, catalog version and package family name.
* **Required frameworks.** A framework that is not in the catalog is marked "Not in the catalog"; in this case publishing cannot be done.
* **CVEs.** The vulnerabilities that Microsoft Security Response Center (MSRC) reports for this app are listed. The first line of each row has the CVE number, status tag and, if any, the **Exploited** tag; below it are the severity and **Fixed in version**. The status tag has three values: **Fixed** (the fix is in this version), **Open** (the fix is in a newer version), **Unclear** (the fixed version is not reported).
* The **Publish** section, **Plan** list and **Publication history**.
* **Action row.** The **Add to plan** (or **Update plan** and **Remove from plan**) and **Publish** buttons are on the fixed row at the bottom of the panel, as in SCCM and Intune products; they stay visible while the details scroll. Publication-started, error and mode conflict notices also appear above this row. Without write permission, this row is not shown.

## Target

The **Target** field in the **Publish** section determines where the app goes: **Intune (Win32 app)** or **SCCM (application)**. Only targets for which you have write permission and a license are listed. The same product can be published to both targets; each row in the **Publication history** shows where the publication went, as target and mode.

Only one publication or removal from target runs at a time for the same product line. Even if the target differs, the second request is not queued; it gets the message "A publication or a removal from the target is running for this product line."

### Publish progress

A publication started from the screen (**Publish** in the details panel and **Publish now** in the list) is followed like a publication in the SCCM and Intune lists. The publication runs as a publish job in the channel of the method: an SCCM publication in the **SCCM applications** channel, an Intune publication in the **Intune applications** or **Intune updates** channel depending on the mode.

* **List window:** The **Publish now** window shows the progress of the publication: overall bar, the app being published and its step (preparation, download, creation, assignment or deployment) and the result of each app. Several apps are published one after another in a single job. When the publication finishes, the window reports the result and closes; if an app that could not be started was listed, the window stays open.
* **Continue in background:** Closes the window; the publication is still followed in the banner at the top of the page. **Open progress** in the notification opens the progress window again.
* **Details panel:** When the **Publish** button starts a publication, it is followed in the top banner; **Open progress** in the notification opens the progress window.
* **App whose turn has come:** The lines of apps are reserved when their turn comes. If another publication (for example the plan's scheduled run) or a removal from target is running on its line at that moment, the app is skipped, its row states the reason and the next app is processed.
* **Channel lock:** **Publish now** in the list and **Publish** in the details panel hold the publish lock of the channel the publication goes to: the **Applications** channel for SCCM methods, **Intune Applications** for **Intune · Install**, **Intune Updates** for **Intune · Update**. If another publication or the plan's run is in progress in that channel, the publication does not start; the warning **Channel is locked: a publish is in progress on this channel** appears and the window stays open. Try again when the operation finishes. While a Store publication runs, a manual publish in the SCCM / Intune list of that channel gets the same warning; the lock banner shows the Store publication too.
* **Stopping:** The **Stop** button in the progress window or lock banner stops the publication of that channel; **Unlock publish jobs** on the **Settings › General › Maintenance** page stops all channels. Both stop the Store publication: the app being published at that moment finishes its publication, apps whose turn has not come become **stopped**, the publish job closes as failed and the lock is removed when the publication stops. **Stop** is shown only to users with the maintenance operation permission (`settings.maintenance.run`). See [Maintenance](../ayarlar/genel-ayarlar/bakim.md) and [Publish window and lock](yayin-penceresi-ve-kilit.md).
* **Permission:** The permission to see the list of the channel the publication goes to is also required (`sw.app.view`, `sw.iapp.view` or `sw.iupd.view`), because progress is followed from that channel's publish ticket. Without it, the publication does not start. If the window cannot read the progress, waiting stops and it shows an error; the result appears in the list and in the **Publication history**.

The result of each app is also written to the **Publication history**. Store publications and their removals from target count among the publish tickets of the channel they go to: [Publish logs](../kayitlar/yayin-kayitlari.md), [Sign-in notice](../arayuz/giris-bilgi-ekrani.md) and the publish success in the [Environment score](../panel/ortam-skoru.md) show them as the work of that channel.

Publications go through the same send protections as the other channels. If a protection triggers at the start of a publication, **nothing** is uploaded to the target and the existing application does not change:

* If an [emergency stop](devre-kesici.md#emergency-stop) is active, the publication appears **Failed** and states the reason. Publications without a selected group or collection are stopped too. After the stop is lifted, publish the product again. If the stop is turned on after the application was uploaded to the target, no assignment or deployment is made to the selected groups or collections; the uploaded version stays on the target. For what happens to the application's existing assignments and deployments, see [Existing assignments and deployments](#existing-assignments-and-deployments).
* If an [impact approval](../ayarlar/yonetim/onay-akisi.md) is needed, the row shows **Waiting for approval**. After approval, publish the product again with the same choices **within 24 hours**; the publication does not start by itself. If the approval is rejected, choose another target or publish a newer version.

Impact approval takes into account only the targets that will get the new version (see [Existing assignments and deployments](#existing-assignments-and-deployments)). While **Keep existing deployments** (SCCM) or **Keep existing assignments** (Intune) is off, these are the groups or collections you select (existing assignments and deployments are removed). While the option is on and the app was published successfully to this target before, the app's existing assignments and deployments count, not the targets you select; approval can be asked even if you select no target. At the first publication of the app, the targets you select count; if the first publication was left unfinished, the assignments and deployments the app gained meanwhile also get the new version at the next publication and count too. If Intune has an **All devices** or **All users** assignment, the device count is unknown; if the assignment is required and the impact approval setting is on, approval is asked. If one of the counted targets is required, the whole publication counts as required. If the existing assignments or deployments cannot be read, the publication is not made.

### Existing assignments and deployments

The new version is always written over the same application; Store publishing does not retire. What happens to the app's existing assignments and deployments is determined, as with classic products, by the deployment setting of the target: **Keep existing deployments** on the **Settings › Deployment Settings › Application** page for SCCM, **Keep existing assignments** on the **Settings › Deployment Settings › Intune** page for Intune. It does not matter whether the publication started from the screen, the plan or CVE automatic publishing.

| Option | What happens |
|---|---|
| Off (default) | All existing assignments and deployments of the app are removed. The app is assigned or deployed only to the groups or collections you select; if you select none, it stays without assignment and deployment. |
| On | Existing assignments and deployments stay and get the new version. The groups or collections you select are **not added**; the publication row states this. |

* **Before publishing:** If the app is already on the target, the **Publish** section in the product details and the **Publish now**, **Add to scheduled plan** and **Change the plan entry** windows of the list state, below the group or collection selection, what will happen: the current value of the option and what will happen to the existing assignments and deployments. If you select no group or collection while the option is off, a yellow warning appears: all existing assignments and deployments are removed and none remain. If you select a group or collection while the option is on, a yellow warning appears too: your selections are not added. If you selected several products, the window states the number of products already on the target and states separately that the others will go to your selections or will not be deployed, by the first-publication rule. If the app is not on the target yet, the publication is the first one and no warning appears. While the option is off, if the product is in the plan for that target and mode without a group or collection, or if you selected no group or collection in the **Add to scheduled plan** / **Change the plan entry** window, a yellow warning appears as well, because every publication after the first in the plan removes the app's assignments and deployments. A publication in the plan follows the option as it is when it runs. The warning is based on Easy2Patch's publication records: if the app was deleted by hand in the SCCM console, the publication creates it again, behaves like a first publication and deploys it to your selected collections.

* **First publication:** If the app is not on the target yet, there is nothing to keep. The app goes to the groups or collections you select, whatever the option is. If this mode of the product on this target has never published the app successfully (the first publication was left unfinished), the next publication also counts as the first: the app's assignments and deployments are not touched, they get the new version too and count in impact approval; your selections are added.
* **When removal happens:** In SCCM, deployments are removed as soon as SCCM reports that it saved the new version, before the content is sent to the distribution points. In Intune, assignments are removed as soon as Intune saves the details of the new version, before the content is uploaded. In **Logs**, removal appears as 1203 (with the number removed), failure to remove as 5220 in SCCM and 5203 in Intune, keeping as 1205.
* **If removal fails:** No assignment or deployment is made to the groups or collections you select and the row appears **Failed**. The assignments and deployments that could not be removed can distribute the new version. Fix the cause and publish the product again.
* **Application found after approval:** If impact approval was asked while the app was not on the target and the app is found at publish time (for example reactivated in the console in the meantime), the app's existing deployments also get the new version; the targets you selected are added.
* **Retire mode in SCCM:** Even if **Retire the old one and create a new SCCM application** is selected for **When the catalog brings a new version**, the Store app is written over, and the saved value of the **Keep existing deployments** option applies. In this mode the option appears disabled on screen.
* The detail of the rule for classic products: [Application deployment › Deployments on overwrite and retire](../ayarlar/dagitim-ayarlari/uygulama.md#deployments-on-overwrite-and-retire).

### If an update stops halfway

If a publication stops or fails after an existing application has been changed, the row appears **Failed** and the detail below the row says that the application changed. If the target did not answer, Easy2Patch asks the target for the application's version again; if that cannot be read either, the application counts as changed and the row says it may have changed. On a sudden shutdown, the row only says "the publication did not finish"; the application may have changed in that case too. While **Keep existing deployments** (SCCM) or **Keep existing assignments** (Intune) is off, deployments and assignments are removed as soon as the target saves the new version; if the publication is left unfinished after that, the application stays without deployment or assignment, and the note at the end of the row says so. If the target did not answer and it could not be verified that the new version was saved, the deployments and assignments stay in place. Fix the cause and publish the product again with the same choices; the publication completes the same application.

| Target | Detail | What remains on the target |
|---|---|---|
| Intune | the application in Intune was changed (or: may have been changed), but the new version was not completed; publish it again: … | The app carries the new version number and detection rule; its content is the old version (if it says "may have been", this is not certain). Where assignments remain (**Keep existing assignments** on, first publication, removal failed or answer unclear), devices install the old content and cannot detect the new version; the installation may appear failed until it is published again. |
| SCCM | published to SCCM, but … | The app is on the new version; its content has not been sent to the distribution points. Devices can download the content after it is published again. |
| SCCM | it is not known whether SCCM took the new version; publish it again: … | The SCCM helper did not answer; the application version could not be read or appears unchanged. The app may be on the new version or become so shortly. |
| Intune | published to Intune, but it is not known whether the groups were assigned; publish it again: … | The app is on the new version. No clear answer was received for the assignment request (the connection was lost, Intune returned a server error or the publication was stopped then); the groups you selected may have been assigned. |

### Not on target

If a Store app that Easy2Patch published is deleted by hand from the SCCM or Intune console, the method is marked **Not on target** at the next check and event **3191** is written.

* **When:** In SCCM, the **SCCM state reconciliation** job (every 30 minutes, see [Row states](satir-durumlari.md)); in Intune, the **Out-of-ring deployment detection** job (every 30 minutes; the Win32 app list in Intune is read once). The Intune check runs even if there is no product with a ring.
* **What is looked at:** Only the app itself. Easy2Patch's own removals (**Remove from target**, maintenance window) count as expected; no event is written. If the read was made before a publication that finished at that moment, that publication is not counted.
* **Safety lock:** If the read comes back empty, nothing changes. If an unusual share of the tracked applications suddenly cannot be found, the safety lock of classic products keeps Store methods in the last known state until the next cycle; this is written to the log.
* **What happens next:** A method in the plan is published again at the next scheduled run; the CVE rule also retries the method. The publication creates a new application on the target. The row of a planned method stays **Not on target** and becomes **Current** when the publication finishes. Republish a method that is not in the plan with **Publish now**.
* **If the app comes back:** If the app is found on the target again, the tag is removed; no event is written.

## When the app is open

At the top of the **Publish** section in the product details, independently of the target, there is the **When the app is open** field. It determines what happens to an app the user has open while the new version is installed.

| Option | What happens |
|---|---|
| **Catalog default (…)** | The value in the catalog applies; it is written in parentheses. The default is set for the product by the Easy2Patch administrator and comes with the Store catalog. |
| **Don’t touch** | The open app is not touched. Signed-in users get the new version at their next sign-in. |
| **Update when the app closes** | After installation, signed-in users who have the old version switch to the new version when they close the app. Nobody's work is interrupted. If the app is not closed within 12 hours, the user gets the new version at the next sign-in. |
| **Close the app and update** | When the installation finishes successfully, the app is closed for signed-in users who have the old version and the new version is registered immediately. |
| **Ask the user** | Easy2Patch asks the user with its own window (E2PUI) or permits postponing; when the user confirms or the time runs out, the app is closed and updated. |

* **Per line:** The choice applies to the product's line (package family and operating system line). The **Publish** button, the **Plan** and CVE / KEV-based automatic publishing use the same value; the behavior is the same whichever route publishes it.
* **Saved immediately:** When you change the field, the choice is saved. The **Catalog default** option undoes the change. The change applies at **the next publication**; previously published applications do not change. Saving does not start a publication.
* **Permission:** Changing the field requires the `sw.store.write` permission. Without it, the field is read-only.
* **Publication history:** The **When the app is open: …** tag on the row of a publication with a specified behavior is the **When the app is open** option used in that publication (for example **When the app is open: Don’t touch**). If **Update when the app closes** was applied instead of **Ask the user** because the process name could not be read, the tag states what was applied. A long tag is shortened in a narrow window; the whole text appears on hover.
* **Target:** All four options are supported in Intune (Win32 app) and SCCM (application).
* **Old catalog script:** If the product's catalog script does not yet carry this option, the field appears disabled and states the reason; the open app is not touched until the script is updated. The field becomes available when a new Store catalog version with an updated script is synced.
* **KEV:** Closing is not forced even for a version that fixes an actively exploited (KEV) vulnerability; as with classic products, the selected behavior applies as is.

### Ask the user

While **Ask the user** is selected, a link to the **Settings › Deployment Settings › Process conflict** page appears below the field. The confirmation time, postpone right, number and duration of postpones, the action after the last postpone and what to do in a locked session come from that page ([Process conflict settings](../ayarlar/dagitim-ayarlari/process-cakismasi.md)); there are no separate values for Store apps. The behavior itself (asking the user) comes from the field on this page; the **Disabled / Kill / Confirm** choice on that page is not used for Store apps.

> [!NOTE]
> Which process an app runs is not in the Store catalog; Easy2Patch reads it from the app manifest inside the package it downloaded. If no process name can be read (for example a hosted or web app), **Ask the user** cannot be applied: that publication works like **Update when the app closes** and the publication row says so with a note. An open app is not touched without asking.

## Plan

A Store product is put in the plan with the same **In the plan** and **Manual** distinction as classic products. The **Publish** button is one-time and does not change the plan. **Add to plan** saves the choice; as new versions arrive in the catalog, the scheduled run of the Store plan publishes the product.

* **Method:** The combination of target and mode. There are four methods: **SCCM · Install**, **SCCM · Update**, **Intune · Install** and **Intune · Update**. Each is put in the plan separately.
* **Add to plan:** The target, mode, intent and recipients (collections or groups) in the **Publish** section are saved to the plan. The product is not published at that moment.
* **Update plan / Remove from plan:** If the selected method is already in the plan, the button becomes **Update plan** and **Remove from plan** appears next to it. The buttons are in the action row at the bottom of the panel.
* **Permission and license:** Adding to the plan requires the same permissions and license capability as publishing to that target.

### Plan list

The list is above the **Publication history** and always shows the four methods in the same order. Its layout is the same as the **Versions on the target** list in the SCCM and Intune product panel. The explanation of the parts of the list is in the "?" tooltip of the **Plan** heading.

| Place in the row | Description |
|---|---|
| First line: **Method** | Target and mode; next to it the channel that publishes the method (for example **Intune · Update → Intune Updates**). The publication's lock banner, progress and indicator in the top bar appear with the name of this channel. |
| First line: **In plan** tag | **In plan** or **Not in plan**. |
| First line: status tag | **Current**: the latest catalog version has been published. **New version waiting**: there is a newer version in the catalog. **Not published**: no publication with this method. **Failed**: the last publication failed; hover for the reason. **Waiting for approval**: a second approval was asked. **Not on target**: the app published with this method was not found on the target (see [Not on target](#not-on-target)); the plan run publishes the method again. |
| Second line: targets | Number of saved collections or groups. Hover for the names. For the warning icon, see [Mode conflict](#mode-conflict). |
| Second line: **Published version** | The last version published with this method. Hover for the publication time. |

The pencil icon on the right of the row loads the saved intent and recipients of the row into the **Publish** section. Edit the choice and use the **Update plan** or **Remove from plan** button. Rows you do not have permission to change appear read-only; they have no pencil icon.

### Which run publishes

All Store methods in the plan go with the scheduled run of the Store plan (**Scheduled publish — Store apps**). Each method is sent to its own channel:

| Method | Channel |
|---|---|
| **SCCM · Install**, **SCCM · Update** | **Applications (SCCM)** |
| **Intune · Install** | **Intune Applications** |
| **Intune · Update** | **Intune Updates** |

The schedule is on the [Store plan banner](#store-plan-banner) on the Store page and on the **Settings › [Schedule](../ayarlar/zamanlama.md#store-plan)** page. The run publishes if the catalog has a newer version than the published one or if the method's application is not on the target. The "?" tooltip of the **Plan** heading on screen says this too.

The channel schedules and the **Auto publishing** switch do not affect Store methods. **Run the plan now** on a channel page sends only the classic products of the channel. **Publish now** on the Store screen and **Publish** in the details panel are independent of the schedule.

The Store plan's run goes through the channels in turn: first Applications (SCCM), then Intune Applications, then Intune Updates. The methods of a channel are sent one after another in a separate publish ticket of that channel, under the channel lock. The ticket contains only Store items (for example **Paint (Win11) · Intune Update**). The progress window, lock banner and **Logs › Publish** show the Store steps; a Store item opens to the **Store apps** screen. The scheduled publishing banner on the channel page does not count these tickets as the channel's last run.

If you are on the Intune Applications or Intune Updates page while a Store app is being published in the other Intune channel, a one-line note appears on the page (for example **A Store app is being published on the Intune Updates channel.**); **Open progress** opens the window of that publication. The line disappears when the Store methods finish.

* **If the channel is busy:** If another publication is running in the channel, the run waits at most 2 minutes. If the lock does not free up, that channel's methods are not sent in this run; when the channel is free, the Store plan runs once more for that channel only. Meanwhile, the last run on the Store plan banner appears as **Waiting — runs when the channel is free**. The methods of the other channels are sent without waiting.
* **Stopping:** **Stop** or **Unlock publish jobs** in a channel stops the Store plan's run completely. The method being sent finishes; those in that channel whose turn has not come become **stopped**. The following channels are not processed; their methods are sent in the next run. The job closes as **Cancelled** on the **Logs › Jobs** page. Canceling the job from that page stops the run in the same way.
* **Time limit:** If the scheduled run reaches the scheduled process time limit in **Settings › General**, methods whose turn has not come are not sent; they are sent in the next run. In a run started with **Run the plan now**, this limit does not apply to the methods; the whole run still lasts at most 15 minutes longer than the limit.
* **Interruption:** If the publishing process stops during a run, the running method closes as interrupted and is sent again in the next run.
* **Job summary:** The job result states the number of methods and the result of each channel. The result appears in **Logs › Jobs**.
* **New installation and upgrade:** In a new installation, the Store plan's schedule is off. On upgrade, if there is an enabled channel with a Store method, the schedule is enabled with that channel's schedule. If there are several such channels, the one that runs earliest is taken. For a channel that runs after the catalog sync, the catalog sync's schedule is used, moved 30 minutes later. If this time passes midnight, it moves to the next day: the next weekday in weekly repetition, the next day in monthly. For monthly sync on the 28th of the month or later, the catalog sync time is taken as is. The schedule of hourly catalog sync is used unchanged. If catalog sync is minute-based, the Store plan runs at the top of each hour; the Store plan has no minute-based repetition. After this, the Store plan's schedule changes only by hand.
* **CVE / KEV rule:** The Store publication of the CVE rule also opens a publish ticket in the method's channel and holds the channel lock. If the channel is busy, it waits at most 2 minutes; if the lock does not free up, the method is not sent in that run and, as with classic products, it is retried when the channel is free.

### Mode conflict

The same collection or group may be selected in both the **Install** and **Update** methods of the same target. In that case, a warning icon appears next to the targets in the second line of the row. Since the **Install** method already installs the app on the devices of that recipient and keeps it current, the **Update** method adds nothing there. The warning does not block saving.

## Publishing to Intune

### Requirements for publishing

* **License:**
  * The **Update installed devices only** mode requires the Intune Updates capability.
  * The **Install and keep current** mode requires the Intune Applications capability.
  * Both are in **Enterprise** and **Demo** licenses ([Features shown by license](../lisans/lisansa-gore-ozellikler.md)).
* **Permission:** Your role must have both the `sw.store.write` and `sw.iapp.write` permissions. If one is missing, the Intune target is not listed. Of the built-in roles, **Administrator** and **Intune Manager** carry both. `sw.store.view` is enough to see the list ([Roles and visibility](../arayuz/roller-ve-gorunurluk.md)).
* **Intune connection:** **Settings › Connection Settings › Intune** must be defined ([Intune connection](../ayarlar/baglanti-ayarlari/intune.md)).
* **Disk:** The content is downloaded to the `StoreContent\<package id>` folder under the temporary folder in **General Settings**. If the temporary folder is not defined, the Windows temporary folder is used.
  * Each architecture package of large apps can be hundreds of MB (Paint, Snipping Tool).
  * Before downloading, free space of the package size plus 512 MB is checked on the disk.
* **Access:** Packages come down through the proxy from the server of the catalog packages. Upload to Intune goes through `*.blob.core.windows.net` ([Addresses to allow](../kurulum/erisilmesi-gereken-adresler.md)).

### Publish mode

| Mode | What it does |
|---|---|
| **Update installed devices only** | The app goes only to devices that have an old version installed. If the app is not installed at all, or there is no old version device-wide and all users have the target version or newer (for example the user installed it from the Store), the device is out of scope. |
| **Install and keep current** | The app is installed on every device that does not have the target version and is kept current. |

The two modes are **two separate applications** in Intune. When the same product line is published again with the same mode (for example when a new version arrives), **the same Intune application** is updated in place and a new content version is uploaded. **Keep existing assignments** determines what happens to existing assignments: [Existing assignments and deployments](#existing-assignments-and-deployments).

### Groups and assignment intent

* If no **Entra ID groups** are selected, the app is uploaded to Intune but not assigned.
* If a group is selected, the **Assignment intent** is asked: **Required** or **Available (Company Portal)**.
* If the app is already in Intune: while **Keep existing assignments** is off, all existing assignments are removed (including uninstall and exclusion assignments) and the app is assigned only to the groups you select; if you select no group, the app stays unassigned. While it is on, existing assignments stay and the groups you select are not added. If the existing assignments cannot be read at assignment time, the assignment is not changed at all and the publication row states the reason.
* The [unexpected spread](devre-kesici.md#unexpected-spread) protection monitors each publication separately and counts only the members of the groups that get the new version: the groups you select while **Keep existing assignments** is off, the app's existing assignment groups while it is on. Previous monitoring does not change.

### What happens during publishing?

1. The packages of the app and of the required frameworks are downloaded through the proxy. Each file is verified against the SHA-256 value in the catalog. Only the required architecture packages are taken.
2. The Intune package (.intunewin) is prepared. The app is created or updated in Intune with the name **"App name (Line)"**. The name is short: the version and package format suffixes in the catalog title ("Paint 11.2410.24.0 (Windows 11) (MSIXBUNDLE)") are not written, and the app becomes **Paint (Win11)**; an app previously published with the long name takes this name at the next publication.
   * The category is the application or update category on the **Settings › Deployment Settings › Intune** page.
   * If the content cannot be uploaded, the application created in this publication is deleted from Intune again.
   * If the application already exists and **Keep existing assignments** is off, its existing assignments are removed as soon as the application is updated, before the content is uploaded.
3. If a group was selected, the assignment is made; if the option is on and the app was published successfully before, the selected groups are not added.
4. The result is written to the **Publication history** list: **Running**, **Done**, **Waiting for approval** or **Failed**. If it failed, the reason is written under the row. While publishing runs, the list refreshes itself.

If Easy2Patch is stopped during publishing, the row appears failed:

| How it stopped | Detail | What remains in Intune |
|---|---|---|
| Graceful stop (stopping or recycling the IIS pool) | … the publication was cancelled | The application created in this publication is deleted. If it cannot be deleted, the next publication continues with it. If an existing application was changed, see [If an update stops halfway](#if-an-update-stops-halfway). |
| Sudden shutdown (server shutdown, process termination) | the publication did not finish | An application with incomplete content may remain. The next publication with the same mode updates this application and assigns its category. If the shutdown coincides with the moment the application was created in Intune, Easy2Patch does not recognize the application and the next publication creates a new one; delete the incomplete one from Intune by hand. |

### What happens on the device?

* **Installation:** Intune runs the script with the SYSTEM account. The app is installed device-wide (provision). New and existing users get the new version.
* **Environments with the Store turned off:** The device never connects to Microsoft Store; the content comes from Intune. It therefore also works on devices where the Store is turned off by GPO and that are behind a proxy.
* **64-bit:** On 64-bit Windows, Intune starts the install and uninstall commands with 32-bit PowerShell. The Easy2Patch scripts restart themselves in 64-bit PowerShell. The detection and requirement scripts run directly in 64-bit.
* **Detection:** If the target version is installed on the device (provisioned), the app counts as installed. Users with the old version registered get the new version at their next sign-in. Because a Store app does not run without a user session, detection does not wait for them. Therefore a user profile that is signed out or no longer used does not show a successful installation as "not detected after installation" (SCCM 0x87D00324, Intune 0x87D1041C). Users left behind appear as a note in the `%ProgramData%\Easy2PatchLog\StoreApps.log` log on the device (`old-for-users`) and in the [computer list](#computer-list).
* **Requirement rule:** The requirement script checks the publish mode and the lowest OS version of the app.
* **If the app is open:** The selected [When the app is open](#when-the-app-is-open) behavior applies. With **Ask the user**, if the user postpones the update, the installation ends with code 1602; if the package is in use or another installation is running, with **Close the app and update** if signed-in users do not switch to the new version within 3 minutes, or with **Ask the user** if the open app cannot be closed, it ends with code 1618. In both cases, Intune retries the installation later. With **Don’t touch** and **Update when the app closes**, detection does not wait for users: the app counts as installed when installation finishes. Signed-in users switch to the new version when they close the app (**Update when the app closes**, waited at most 12 hours) or at their next sign-in. In a retry after 1618 with **Close the app and update**, since the app is already installed on the device, detection counts it as installed; the retry may end without running the installation again. Those users get the new version at the latest at their next sign-in.
* **Frameworks:** They are put in the app's content. The script installs the framework packages that match the device architecture. If the device has a newer framework, the older one is skipped.
* **Architecture whose framework is not in the catalog:** The Store catalog carries frameworks only for x64 and arm64. Even if the app has an x86 package (for example Notepad, Snipping Tool), if a framework that x86 devices require is not in the catalog, the publication is made for x64 and arm64 devices and x86 is left out. The publication is **Done**, and the **Publication history** row states which architecture was left out because of which framework (`left out — x86 devices: the framework … has no x86 or neutral package in the catalog`). If no architecture remains, the publication fails as before and the reason is written on the same row. In SCCM, an **Install and keep current** application is not offered at all to a device of the left-out architecture. In an **Update installed devices only** application and in Intune, if such a device gets the app, the installation stops with a clear error ("The content has no frameworks for x86 devices"); the app is not installed with a missing framework.

> [!WARNING]
> The error **0x80073CFD** ("this package requires a newer Windows version") should not be seen on the device: the requirement rule leaves devices with an older Windows out of the publication. If it is seen, the line-to-OS mapping in the catalog is wrong. Report the name and line of the publication to the support team.

## Publishing to SCCM

### Requirements for SCCM

* **License:** Both modes require the SCCM application capability: **Advanced**, **Enterprise** and **Demo** ([Features shown by license](../lisans/lisansa-gore-ozellikler.md)).
* **Permission:** Your role must have both the `sw.store.write` and `sw.app.write` permissions. Of the built-in roles, **Administrator** and **Application Manager** carry both.
* **Connections:** The [SCCM](../ayarlar/baglanti-ayarlari/sccm.md) and SCCM [database](../ayarlar/baglanti-ayarlari/veritabani.md) connections must be defined.
* **Deployment settings:** On the **Settings › Deployment Settings › [Application](../ayarlar/dagitim-ayarlari/uygulama.md)** page, **Content source share (UNC)** and at least one distribution point or distribution point group must be selected. If none of the selected ones can be found in SCCM, publishing does not start.
* **Share permission:** The identity Easy2Patch runs as must be able to write to and delete from the share, and the SCCM site server must be able to read it ([Requirements and permissions](../kurulum/gereksinimler-ve-izinler.md)).
* **Disk:** The content stays in the `StoreApps\<installation>\<package id>` folder on the share; this folder is the content source of the SCCM application, do not delete it. When a new version is published successfully, the old version folder that no application uses any more is deleted automatically. The folder of a retired application is kept. The folder of an app removed from the target is deleted when removal finishes; the folder of an app not removed because a task sequence uses it is kept. **Clear temporary directory** deletes the remaining old folders ([Maintenance › Store content folders](../ayarlar/genel-ayarlar/bakim.md#store-content-folders)).

If a setting is missing, no package is downloaded; the publication row states what is missing.

### Application, collections and deployment purpose

* The application is created in SCCM with the name **"App name (Line)"** (for example **Paint (Win11)**; the version and package format suffixes in the catalog title are not written); the application of the **Update installed devices only** mode gets the **"(Update)"** suffix. The two modes are two separate applications.
* When the same product line is published again with the same mode, **the same SCCM application** is updated in place. **Keep existing deployments** determines what happens to existing deployments: while it is off, all are removed and the application is deployed only to your selected collections; while it is on, the deployments stay and your selected collections are not added ([Existing assignments and deployments](#existing-assignments-and-deployments)). If the application was deleted or retired in the console, a new one is created and deployed to your selected collections.
* If no **Device collections** are selected, the application is published and sent to the distribution points but not deployed.
* If a collection is selected, the **Deployment purpose** is asked: **Required** or **Available (Software Center)**.
* The deployments removed while **Keep existing deployments** is off include the application's **uninstall** deployments and the deployments **disabled** in the SCCM console. While it is on, Easy2Patch touches no deployment; it does not enable a disabled deployment either.
* If console folders are on, the application is placed under `Applications\Easy2Patch\Microsoft Store`.
* Permission to install from task sequences comes from the setting on the **Application** page and applies only to the **Install and keep current** application. Easy2Patch does not change task sequences.

### What happens on the device?

* **Requirement:** The **Update installed devices only** application is applicable only to devices that have an old version (device-wide or for at least one user) and on which the target version has not yet been installed (provisioned). If the app is installed only for users and all of them have the target version or newer, no installation is made; SCCM shows the application as not applicable on this device. When the same product line is republished with a new version, the requirement script moves to the new version too; if SCCM does not save the new script, publishing fails. The **Install and keep current** application looks at the device's Windows version (with revision number) and architecture.
* **Installation, detection and frameworks** are the same as in Intune publishing: scripts run with the SYSTEM account, the app is installed device-wide, the device does not connect to Microsoft Store.
* **Return codes:** The Easy2Patch default applies in SCCM and Intune: 0, 1707, 3010 and 1641 count as success and the device is not restarted; 1618 and 1602 are retried (see [Custom settings › Return codes](ozel-ayarlar.md#return-codes)).
* **If the app is open:** The selected [When the app is open](#when-the-app-is-open) behavior applies. With **Ask the user**, if the user postpones the update, the installation ends with code 1602; if the package is in use or another installation is running, with **Close the app and update** if signed-in users do not switch to the new version within 3 minutes, or with **Ask the user** if the open app cannot be closed, it ends with code 1618. In both cases, SCCM retries the installation later. With **Don’t touch** and **Update when the app closes**, detection does not wait for users: the app counts as installed when installation finishes. Signed-in users switch to the new version when they close the app (**Update when the app closes**, waited at most 12 hours) or at their next sign-in. In a retry after 1618 with **Close the app and update**, since the app is already installed on the device, detection counts it as installed; the retry may end without running the installation again. Those users get the new version at the latest at their next sign-in. With **Ask the user**, the deployment's maximum run time is extended to cover the user's response and postpone time; it cannot exceed SCCM's upper limit of 720 minutes (60–1440 minutes in Intune). If the postpone settings require a duration above this limit, SCCM cuts the installation at the limit; reduce the number or duration of postpones.
* **Signature:** The scripts are signed with the code signing certificate selected on the **Certificate** page. Without a certificate, the publication continues unsigned and event 3131 is written; if the client policy runs only signed scripts, the application cannot be detected on the device.

## Events

Events are written with the channel of the method: SCCM methods **Applications**, **Intune · Install** **Intune Applications**, **Intune · Update** **Intune Updates**. The events of a publication started from a plan run, the CVE rule or the screen carry the ID of that run's publish ticket. The product ID has the form `store:<package family name>`.

| Event | Meaning |
|---|---|
| **1102** | The app was published. |
| **1260** | The targets of the assignment were determined. |
| **1201** | The assignment / deployment was made. |
| **1202** | The content was sent to the distribution points (SCCM). |
| **1203** | The app's existing assignments or deployments were removed (**Keep existing …** off). |
| **1205** | The app's existing assignments or deployments were kept (**Keep existing …** on). |
| **1206** | The collection already had a deployment with the same settings (SCCM). |
| **3130 / 3131** | Scripts were published unsigned (SCCM). |
| **5101 / 5121** | SCCM publishing failed / the app's content package was not found. |
| **5201** | The assignment / deployment could not be made. |
| **5202** | The content could not be sent to the distribution points (SCCM). |
| **5203 / 5220** | Existing assignments (Intune) / deployments (SCCM) could not be removed. |
| **5162 / 5163 / 5164** | A step of Intune publishing failed. |
| **1190 / 1191** | The Store phase of a channel run started / finished: number of methods to send, result counts when finished. It is also written as a line in the channel log. |
| **1192 / 1193** | A Store package is being prepared / was prepared: size, download source, downloaded file and duration. |
| **3190** | Preparation of the Store package exceeded the threshold time; publishing continues. If seen often, check the proxy server and network speed. |
| **3191** | The Store app was not found on the target: it may have been deleted outside Easy2Patch (see [Not on target](#not-on-target)). |

If a source cannot be read in the **Store app inventory** job, **4467** (Store app inventory could not be read) is written once; the source appears as **SCCM Store app inventory** or **Intune Store app inventory**. If the source had a successful read before, the list shows the numbers of that read; if not, the event says so separately. While the read error continues, the event is not written again; if after the source recovers it cannot be read again, a new **4467** is written. If the job itself fails, the scheduler writes **5302** (job failed).

Details: [Event catalog](../kayitlar/olay-katalogu.md).
