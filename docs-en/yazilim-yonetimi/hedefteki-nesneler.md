# Objects on the target (Maintenance)

[Türkçe](../../docs/yazilim-yonetimi/hedefteki-nesneler.md)

The **Maintenance** button in the status card of a channel page opens the window that lists the **Easy2Patch objects** found on the target system (SCCM, WSUS or Intune). This window lets you see what is really on the target, independent of the catalog list, and do bulk maintenance: clean up old versions, resend expired ones, remove from the plan.

This window is not a time window and applies the actions to the target immediately. For the SCCM maintenance window that decides during which hours installation takes place, see [Maintenance window and installation time](bakim-penceresi-ve-kurulum-zamani.md).

## List

The window header shows the target name and the number of objects (for example "SCCM · Maintenance — Easy2Patch objects on SCCM. 124 objects").

| Column | Meaning |
|---|---|
| **Product** | Product name and version of the object. |
| **ID** | ID of the object in the target system. |
| **Sent** | When the object was sent to the target and the publish type (scheduled / manual). |
| **State on target** | **Published**, **Deployed**, **Expired**; in WSUS also declined or superseded objects. |
| **Deployment** | Number of deployments / assignments attached to the object. |
| **In the plan** | The **Scheduled** label if the object's product is in the channel plan. |

Microsoft Store applications published by Easy2Patch also appear in the SCCM and Intune lists and carry the **Microsoft Store** badge. A Store application removed from here is reflected in the Store record too: in the **Store apps** list that method counts as not published, and **Removed from target** appears in **Publication history**. If the method is in the plan, the next scheduled run creates the application again ([Store apps](store-uygulamalari.md#remove-from-target)).

The **Search objects…** box at the top searches product name, ID and product ID. Sorting and filtering can be applied from the column headers; filters apply to all objects on the target.

### Freshness of the list

The list of objects on the target is kept in the cache for a short time; the window opens fast and is checked again in the background. When a publish, expiry or removal operation finishes, the list refreshes by itself. To read again from the target system right away, click **Refresh**.

If the target system cannot be reached, the warning "The object list could not be read from …. Check the connection settings." and the **Try again** button appear.

## Actions

From a row's **⋯** menu or by selecting rows and using the buttons at the bottom of the window, you can do these actions:

| Action | What it does | When it appears |
|---|---|---|
| **Resend** | Sends the object to the target again; content and metadata are renewed. The scheduled plan does not change. | If the object is on the target (published, deployed or expired) and is linked to a product in the catalog. |
| **Expire** | **SCCM:** first all deployments of the application (including manually added ones) are turned off (not deleted, they stay in the console with their settings), then the application is marked expired. If a deployment cannot be turned off, the application is not retired and those turned off are turned on again. **Intune:** the application's assignments are removed. In both, the application is not deleted, clients no longer receive this version and software installed on devices is not removed. | In SCCM and Intune channels, on published or deployed objects. |
| **Remove from plan** | Removes the object's product from the channel plan. The object stays on the target. | If the product is in the plan. |
| **Delete deployment** | The application stays on the target; the deployments (SCCM) or assignments (Intune) you select are deleted. Details: [Delete deployment](#delete-deployment). | In SCCM and Intune channels, on objects that have a deployment (**Deployment** column greater than 0). Not in the WSUS channel. |
| **Send uninstall deployment** / **Revert to install deployment** | Sends an uninstall or install deployment without publishing the application again; the target collections / groups can be chosen for this send ([Publish now](simdi-yayinla.md#removing-an-installed-application-send-uninstall-deployment)). | In SCCM and Intune channels, on objects linked to a product in the catalog and present on the target (**Published**, **Deployed**); objects whose deployment is already uninstall are left out for uninstall, and objects whose deployment is already install are left out for install. The button is enabled if at least one of the selected objects is suitable and not busy; if all suitable objects are busy, it is disabled and the reason is written next to it. |
| **Delete from …** | Removes the object from the target. Cannot be undone. If the product is in the scheduled plan, the confirmation window shows the **Also remove from the plan** option (selected at first): if not selected, the next scheduled run creates the application on the target again. If the object is in an open ring run, the confirmation window warns about this; if you confirm, the run closes as **Cancelled** after the object has really been removed ([Rings](halkalar.md#removing-from-target-and-open-runs)). | On objects in every state: including disabled, declined or superseded objects and objects with no counterpart in the catalog. |

**Resend** in SCCM and Intune sends the **current** version in the catalog (overwrites); if you selected an object of an old version, the confirmation window warns you. In WSUS, the revision you selected is sent.

Actions other than **Delete deployment** open a confirmation window: "“…” will run on … for N objects." The delete action is confirmed with a red button.

When several objects are selected, the window splits the selection in two: the objects suitable for the action are run, the unsuitable ones are listed with the reason under **Selected products that will not be sent:** (no application on the target, publish not completed, expired, deployment already uninstall / install, another operation in progress); the numbers count only the set that is run and no object is silently dropped. The server also checks the object's product separately: a product that is no longer suitable after this list (for example the product's last publish failed) appears as **Skipped** with the reason in the ticket item, and the rest run. In **Expire** and **Delete from …** operations, a product that is in another operation at that moment waits as the item **Skipped: another job holds the product**; an application used by a task sequence is not deleted, its item becomes **Kept: a task sequence uses the application** and the summary gives the removed and kept (task sequence) numbers separately. The result appears in the progress window and on the **Logs › Publish** tab.

### Delete deployment

Used to keep an application on the target and clean up only its deployments (for example when a pilot deployment ends). The application is not deleted, does not expire and task sequences are not touched in any way; the same removal job as the channel's **Remove from target › deployment only** runs.

1. Select the object (at most 25 objects) and click the **Delete deployment** button or the **Delete deployment** action in the row's **⋯** menu. The row menu in the product list, the bulk selection bar and the **Remove … deployment** button in the product details open the same window (the product's objects on the target are found and the collections / groups to delete are selected in this window).
2. The window that opens lists the deployments of each object: **Collection** (**Group** in Intune; "All users" / "All devices" assignments and excluded groups appear too), **Purpose** (**Required** / **Available**) and **Action** (**Install** / **Uninstall**). All are selected at first; clear the ones you do not want to delete. If none is selected, the button is disabled.
3. If the product is in the channel's scheduled plan, the **Also turn off the automatic deployment in the plan** option appears (selected at first). If selected, **Custom settings › Deployment › Automatic deployment** (**Automatic assignment** in Intune) is turned off in the product's own setting: the product **is not taken out of the plan**, new versions continue to be published on schedule (the patch flow continues); only the deployment stops and the deleted deployments do not come back in the next run. If you are not authorized to change the product's setting, the deployments are still deleted and a warning appears. If not selected, the product's setting does not change; the deployments can be created again by the next drift check at the latest (default 6 hours) ([Scheduled plan](zamanlanmis-plan.md)). To start deploying again later, turn on automatic deployment in the product's custom settings or use **Publish & deploy now**.
4. Confirm with **Delete deployment**.

Result:

* The state of the object on the target becomes **Published** (it is no longer **Deployed** because no deployment is left); the last status in the product list also shows **Published**. If deployments you did not select remain, the product stays **Deployed**.
* In Intune, only the selected assignments are deleted, the other assignments stay as they are.
* A **Deployment removed** row is written to the product history; the operation appears with the user name in the audit record and system log (event 1203, "Deployment removed").
* If the deployments of an object cannot be read from the target, a warning appears for that object and you cannot select it. If a selected deployment was deleted by someone else in the meantime, the object counts as **not found**, no error is given.

**Requirements:** write permission on the channel (the same as the other actions in the Maintenance window), a defined target system connection and the product not being in a running publish or another maintenance job. Otherwise the operation is not started and the reason is reported with a message.

> [!NOTE]
> The **Versions on the target** section in the product details shows the same information for a single product and lets you remove old versions one by one ([Product details](urun-detayi.md)).

## WSUS server maintenance

In the Maintenance window of the **Updates (WSUS)** channel, there are two extra buttons next to the search box. These buttons appear to roles with write permission on the channel and when the WSUS connection is defined:

| Button | What it does |
|---|---|
| **WSUS cleanup** | Runs the WSUS server cleanup: expired and superseded updates are declined, unused updates and computers are deleted, disk space is freed. The operation can take a few minutes. When it ends, the message "WSUS cleanup completed (N s)" appears. |
| **Remove superseded updates** | Removes from WSUS the updates Easy2Patch published that have a newer version. The result is reported as "M of N updates removed from WSUS"; if some cannot be removed, their number is written separately; if there is no update to remove, "There are no updates to remove" appears. |

Both buttons first open a confirmation window titled **WSUS server maintenance**; the operation starts with **Run**. These operations cannot be started while a publish is running on the channel.

> [!NOTE]
> Automatic WSUS cleanup after publishing and deletion of obsolete updates are set separately on the **Settings › Deployment Settings › Update** page ([Update](../ayarlar/dagitim-ayarlari/guncelleme.md)). The buttons here run these operations whenever you want, without waiting.

## When do you use it?

* Checking old SCCM applications that accumulate in **retire** mode and removing those outside the "Keep the last N versions" rule.
* Detecting objects manually deleted or changed in the target system and bringing them back with **Resend** if needed.
* When retiring a product, first **Remove from plan**, then **Delete from …** to clean it from the target.
* Tidying up old Easy2Patch updates that accumulate in WSUS with **Remove superseded updates**, and the server with **WSUS cleanup**.

If the channel's connection is not defined, the **Connection not defined** box and the **Open connection settings** link appear in the window instead of the list. An operation started in this state is rejected with the message "The connection to the target system is not defined; the operation was not started." ([Connection not configured](../sorun-giderme/baglanti-yapilandirilmamis.md)).
