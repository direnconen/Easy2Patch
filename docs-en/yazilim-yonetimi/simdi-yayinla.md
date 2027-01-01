# Publish now

[Türkçe](../../docs/yazilim-yonetimi/simdi-yayinla.md)

**Publish now** sends the selected products to the target system **one-off** and **immediately**, without adding them to the plan. It does not change the scheduled plan; the result is marked "manual" in the row status.

![Bulk action bar for selected products](../../docs/.gitbook/assets/yazilim-toplu-islem.png)

## To publish a product right away

1. Find the product on the channel page.
2. Open the row's **⋯** menu (or right-click the row) and click **Publish now** in the **One-off · sent immediately** group. For several products, select them and use the **Publish now** button on the bulk action bar.
3. The **Publish now · one-off** window lists the products to be sent: "N products will be sent to … IMMEDIATELY." On the **Applications (SCCM)** and **Intune Applications** channels the window also has the **What to do** choice (see below).
4. Click the **Send now → target** button.
5. The window shows the progress. If you want, you can close the window with **Continue in background** and keep working ([Publish window and lock](yayin-penceresi-ve-kilit.md)).

**Publish now** appears only on products that are not published yet, whose last publish failed or that have expired. To send a product that is already on the target again, use **Resend**.

## Publish & deploy now

The **Applications (SCCM)** and **Intune Applications** channels also have **Publish & deploy now**:

* The product is published first, then a **deployment in SCCM** or an **assignment in Intune** is created for every product whose publish succeeded in this run. Even if the publish of one product fails, the other products are deployed.
* The targets (collections / groups) of the deployment, its purpose (available / required) and notifications are taken from the **Settings › Deployment Settings** pages or the product's custom settings unless you change them in the window. Values you change in the window apply only to that send ([Settings for this send (one-off)](#settings-for-this-send-one-off)).
* This action appears on products that are not deployed yet (and on products that have a new version in the catalog). It does not appear for a product awaiting second approval (if there is no new version in the catalog): that product is published on the target, and its deployment is sent without publishing again with **Revert to install deployment**.

## Settings for this send (one-off)

**Publish now** and **Publish & deploy now** open the same window (**Applications (SCCM)**, **Intune Applications** and **Intune Updates**; for **Updates (WSUS)** see [below](#updates-wsus-groups-to-approve-and-deadline)). The **What to do** choice at the top of the window starts according to the button you clicked and can be changed in the window:

* **Publish only**: the product is published to the target, no deployment settings are shown.
* **Publish and deploy**: a deployment is made after publishing; the fields below appear. The window title and the send button change according to the choice (for example **Send uninstall deployment → SCCM**).

Fields and their rules:

| Field | Options | Rule |
|---|---|---|
| **Deployment action** | Install · Uninstall (required only) · Repair (available only) | The reason for an option that cannot be selected is written below the choice: **uninstall command is an empty direct command (~)**, **no repair command**, **this channel does not support it**. **Repair** exists only in SCCM (ConfigMgr 2010 and later; the end user can repair the application from Software Center) and requires the product's repair command; it does not appear in Intune. **Intune Updates** has only **Install** (an update application only updates an installed application; uninstall and repair are not listed). |
| **Purpose** | Available · Required | When **Uninstall** is selected, the purpose is locked to **Required**; when **Repair** is selected, to **Available**. |
| **Deadline (local time)** | Date + time | Visible only when the purpose is **Required**. In SCCM it is the required installation time of the deployment (it can also be selected in an uninstall deployment); in Intune (application and update) it is the install deadline of the assignment (Graph `installTimeSettings.deadlineDateTime`, UTC) and is selected only with **Install** — an Intune uninstall assignment has no deadline. If left empty, the required deployment starts right away. The selected time is sent converted to UTC; a date in the past (older than 5 minutes) cannot be sent. |
| **Target collections (SCCM)** / **Target groups (Entra ID)** | Searchable multi-select (**Choose…**) | At the start, the default targets are selected by name. You cannot send if you empty the list or exceed the maximum of 50. |

Below each field, **Default: … · source: product customization / general setting** is written: the value comes first from the product's custom settings, otherwise from the **Settings › Deployment Settings** page. A **this send only** label appears next to a field you changed; the **Reset to defaults** link undoes all selections.

Important points:

* If you select nothing, the send is made with the default values. Only the fields you changed are sent to the server.
* The selections are **not saved to the product or the plan**; the scheduled plan keeps running with its own setting. The product's deployment action is saved permanently only with the separate **save** option in the **Send uninstall deployment** / **Revert to install deployment** windows.
* When you change the targets, the preview is read again **for the targets you selected**: if one of the selected targets has an opposite-action deployment, the window writes, as with the default targets, that the deployment will be removed and the new one sent, with target names ([If there is an opposite-action deployment on the target](#if-there-is-an-opposite-action-deployment-on-the-target)). If the existing deployments on a target could not be read, the window warns about these products by name; if there is an opposite-action deployment, it is still replaced. If the preview for only the selected targets cannot be obtained (old server), the window states this below the picker.
* In Intune, an assignment is added to the groups you selected; existing assignments in groups you did not select are kept. If a deadline was selected, the assignment of the selected groups (even if assigned with the same purpose) is rewritten with the new deadline. If a group selected in the window cannot be found in Entra ID, the deployment step of the product fails with a clear message and 3260 is written in **Logs**; the group is not silently dropped.
* **Repair** does not open a new deployment if the collection already has an install deployment of the same product. If only repair was selected, repair permission is added to the existing deployment (purpose, deadline and notifications do not change). If you also selected a purpose or deadline for this send along with repair, the existing deployment is **updated in place** and repair permission is written too; your selection is not silently lost ([Duplicate deployment](#duplicate-deployment)).
* The audit record and SIEM line write **one-off setting**, the deployment action, purpose, deadline (UTC) and target **names** (no IDs are written); targets selected in the **Send uninstall deployment** / **Revert to install deployment** window go into the same fields too. The summary "One-off deployment settings (this send only)" is added to the end of the deployment row in the product history.

### Updates (WSUS): groups to approve and deadline

On the **Updates (WSUS)** channel the **Publish now** window has no deployment action or purpose; only the WSUS approval for this send is selected:

| Field | Options | Rule |
|---|---|---|
| **Computer groups to approve for (WSUS)** | Searchable multi-select (**Choose…**); the list is the computer groups on the WSUS server | Default: **no approval (publish only)** — WSUS has no approval group setting. If groups are selected, after the product is published an **install approval** is given to these groups and the button becomes **Publish & approve**. At most 50 groups. |
| **Approval deadline (local time)** | Date + time | Visible only when a group is selected. If left empty, an install approval without a deadline is given. The selected time is sent converted to UTC; a date in the past (older than 5 minutes) cannot be sent. |

* Approval is given only to the package Easy2Patch published; a declined or expired package is not approved, the row says **Skipped**.
* If the selected group already has the same install approval (if no deadline was selected, any install approval; if selected, an approval with the same deadline), it is not approved again; the row becomes **Deployed** and the group is written as "already approved".
* The approvals of groups not selected are not touched; the selection is not saved to the product or the plan.
* A product whose publish failed in this send is not approved. If approval cannot be given (WSUS not reachable, group not found), the row becomes **failed** and writes the reason.
* The summary "One-off deployment settings (this send only): …" and the group **names** ("WSUS approval: approved for …") are written to the row message; 1201 is written to the event log and SIEM for approved groups, 1206 for already approved groups, 5201 for errors.
* Requirement: **Settings › Connection › WSUS** must be configured (computer groups and approval go through the WSUS helper service); the picker requires the permission to view WSUS deployment settings (`settings.deployment.update.view`) or to write WSUS updates (`sw.upd.write`), and sending requires the `sw.upd.write` permission. There is no new connection setting.

### When several products are selected

The same settings are applied to all selected products. The window **always opens** and splits the selection in two: the products to be sent and the **Selected products that will not be sent:** list. Next to every product that will not be sent, the reason is written (no application on the target, publish not completed, expired, deployment already uninstall / install, another operation in progress, custom application disabled, no uninstall or repair command); no product is silently dropped. The number of products to send, the progress and the number in the notification count only the set that is sent. If none of the selected products is suitable for the action by its state, the action button is not offered; if all suitable products are in another operation at that moment, the window opens, lists the reasons and the send button stays disabled; the selection is kept. The server checks each product separately too: a product that does not enter the run appears as **Skipped** with the reason in the ticket item (for example "the product is not published on the target"), and the rest are sent; the request is rejected only if no product can be sent. If the products' own actions differ (**Product setting (differs per product)**), to change the purpose and deadline first select a single action; targets can still be selected.

## Deployment action: Install / Uninstall

The **Deployment action** is selected in the **Publish & deploy now** window (**Applications (SCCM)**, **Intune Applications**):

* The starting value is the product's setting: **Deployment action** in the product customization, otherwise the value on the **Settings › Deployment Settings** page (default **Install**). If the settings of the selected products differ, **Product setting (differs per product)** is selected; each product is deployed with its own action.
* When **Uninstall (required only)** is selected, the window lists with a red warning from which collections / groups the products will be uninstalled, and the button becomes **Send uninstall deployment**. An uninstall deployment is always sent with required purpose (DesiredConfigType = 2 in SCCM, uninstall assignment in Intune).
* Uninstall always goes out as "E2PDTTool.exe /u"; if the uninstall command is empty, DT Tool finds the command in the registry, so an empty value does not block **Uninstall**. If none of the selected products' uninstall commands is an empty direct command (`~`), **Uninstall** can be selected; if all are `~`, it cannot be selected and the window says why; if some are `~`, those products are listed with the reason and not sent, the others are sent. You can change the command in the **Installation** section of the product customization.

### If there is an opposite-action deployment on the target

SCCM does not allow an install and an uninstall deployment for the same application in the same collection; in Intune, a group has a single assignment. The action you selected is your decision: if there is a deployment (assignment) on the target that is the opposite of the selected action, **that deployment is removed and the new one is sent**; no question is asked. Example: if you sent the product as install and send the same product as uninstall without removing it from SCCM, the install deployment in the collection is removed, an uninstall deployment is opened instead and the product row becomes **Uninstall deployed**.

* The window lists the targets whose deployment will be changed by name before sending ("The install deployment on these targets will be removed and an uninstall deployment sent instead:"; in Intune "The install assignment on these groups will be removed, …"). If you did not select an action, each product is listed under the title of its own action.
* Only the opposite deployment in the **target** collections / groups of the send changes; deployments in other collections / groups are not touched.
* The ticket item names the replaced targets (SCCM: "uninstall deployment replaced the install deployment on …"; Intune: "uninstall assignment replaced the install assignment for …"). **Deployment removed** (1203) is written in **Logs**: in SCCM one record for every collection changed, in Intune one record per send naming the changed groups. An assignment changed while a ring opens or in a ring turn writes 1203 too.
* If the opposite deployment cannot be removed (for example the SCCM account has no delete permission), no new deployment is sent to that target and the item **fails** (5201 in **Logs**); it is not silently skipped.
* If the opposite deployment was removed but the new one could not be opened, the item **fails** and the message says that the collection currently has no deployment of this application; the removal is still recorded as 1203. Fix the problem and repeat the send.

### In the scheduled plan

The scheduled plan deploys every product with its own **Deployment action**; if there is an opposite-action deployment on the target, it is replaced as in a manual send (1203). So, if you did not save the action of the product you sent as uninstall, the plan can change this deployment again in its next deployment with the product's saved action (for example install); the **save** option in the **Send uninstall deployment** window is selected by default for this. For a product whose uninstall command is an empty direct command (`~`), **Uninstall skipped: empty direct command (~)** (3207) is written. The **Deployment skipped: opposite deployment on the target** (3206) events written by old versions stay in the records; they are no longer written from this version.

Changing the product's **target collection / group list** on the version on the target changes the product's customization: the next run (scheduled or manual) publishes the application again and four rules apply. With **Keep existing deployments** off on overwrite, all existing deployments are removed and, if automatic deployment is on, the application is deployed only to the new list; when on, existing deployments stay and new targets are not added. To add a deployment to new targets without publishing again, use **Revert to install deployment** ([Application deployment › Deployments on overwrite and retire](../ayarlar/dagitim-ayarlari/uygulama.md#deployments-on-overwrite-and-retire)).

If a product that is not published on the target remains in a bulk selection, it does not enter the run: the ticket item says **Skipped: the product is not published on the target; no deployment was sent. Publish it first.** and the **Deployment skipped: product not published** (3205) event is written in **Logs** with the ticket ID; other products are sent.

### Duplicate deployment

The action is included in the "already deployed" check: an install deployment in a collection does not satisfy an uninstall request (and vice versa). A new one is not opened in a collection that has a deployment with the same action; if you selected a different purpose or deadline for this send in the window, the existing deployment is **updated in place** (it is not called "already deployed"). Since the purpose of an uninstall deployment is already required, only the deadline counts as a change; the purpose / deadline selected with repair is also updated in place.

- A deployment updated in place appears in **Logs** with the **Deployment created** (1201) event, but carries `act=deploy-update` in the SIEM line: it is not confused with a new deployment (`act=deploy`) or an explicit resend (`act=republish-overwrite`). In **Deployment records** an ordinary send row is opened (result **Deployed**; type **Deploy** if no publish was made in that run, **Publish** if it was; there is no separate "update" type); only a run with identical settings (1206 below) opens no row ([Send rules](gonderim-kurallari.md#deployment-records-active-software-on-the-target)).
- If the settings you selected are the same as the existing deployment, the deployment counts as "already deployed" (1206 in **Logs**) and the ticket item says there is no change: "One-off settings are identical to the existing install deployment on …; nothing changed." If the send is made with an approved plan, the plan result is not **failed** but "unchanged: the requested settings were already in place on N collection(s); nothing was written".
- **Two sends at the same time** (for example the scheduled plan and a manual **Deploy**, or two users) that send the same product to the same collection open a single deployment in the collection. The SCCM helper service reads and writes the deployments in a collection in order per application + collection; the Easy2Patch server also queues the deployment steps of the same product on the same channel. The later send sees the deployment the earlier one opened and ends with "already deployed" (1206 in **Logs**) for that collection; **Deployment created** (1201) is not written. This applies to the plain install send of products without rings too (only not to resend, repair and uninstall). If a deployment was opened in some collections and already found in others, the ticket item names these collections separately ("already exists on …; no second deployment was created"). If the send is made with an approved plan and nothing was written to any collection, the plan completes not with **failed** but with "already: the deployment already exists on N collection(s)".
- If the wait in the helper's queue exceeds 3 minutes, nothing is written to that collection: the collection is written as **failed** with the cause `DEPLOY_BUSY` (5201 in **Logs**; the reason "another ongoing send of the same application to this collection did not finish", suggestion: if the next run succeeds, no action is needed) and the next scheduled run or a new **Deploy** completes the missing collection. No risk of a duplicate deployment is taken.
- If the queue wait on the Easy2Patch server exceeds 15 minutes, the send continues without queuing and **Deployment queue wait exceeded** (3224, warning) is written in **Logs**; the helper's queue still prevents a second deployment in the same collection. If you see it often, check the long-running send in **Logs**. If a run waiting in the queue is cancelled, the wait ends immediately; nothing is sent to that product and the item closes as cancelled.

### History, audit and SIEM

* Deployment rows in the product history appear as **Install deployment** or **Uninstall deployment**.
* The message of **Deployment created** (1201) and related events writes the action ("install deployment, required" / "uninstall deployment, required"); an uninstall deployment carries `act=deploy-uninstall` in the SIEM line (`act=deploy` for an install deployment, `act=deploy-update` for a deployment updated in place with a one-off purpose / deadline).
* The publish line in the audit record contains the selected action; replaced opposite deployments appear as **Deployment removed** (1203) in **Logs**.

> [!NOTE]
> **Publish now** can also create a deployment: if **Create a deployment automatically after publishing** / **Assign to groups automatically after publishing** is on in the deployment settings (or the product's custom settings), a deployment or assignment is made automatically for the published product.

## Removing an installed application: Send uninstall deployment

If the application has already been published and installed on devices (state **Deployed**) and now needs to be removed from devices, you do not need to publish the application again:

1. Select **Send uninstall deployment** from the product row's **⋯** menu (or right-click, the bulk action bar, product details, the **Maintenance** window, **Deployment records**). The option appears on products that **have an application on the target** (SCCM and Intune application channels): products whose last status is **Published**, **Deployed** or **Awaiting approval** (only for a ring-managed product in update mode does the update application on the target count too); a product whose deployment is already uninstall is excluded. It does not appear on an unpublished, removed-from-target, expired or incompletely published product. The rule of having an application on the target is shared with the server (the server checks with the same rule); leaving out a product whose deployment is already uninstall is the window's own filter.
2. The window opens with **Deployment action: Uninstall** (it cannot be changed) and lists with a red warning from which collections / groups the product will be uninstalled. **Target collections** / **Target groups** can be changed for this send in this window too ([Settings for this send (one-off)](#settings-for-this-send-one-off)); when the targets change, the preview is read again for the selected targets. If there is an install deployment on the target, the window writes that it will be removed and an uninstall deployment sent instead, with target names (no question is asked); if the target cannot be read, a warning appears. In a ring-managed product, the targets are the collections / groups of the **open rings** and the picker is closed (the window says why); if a one-off target outside the ring is given, the product item becomes **Skipped**, and the other products are sent.
3. **Save the product's deployment action as Uninstall** (selected by default): the **Deployment action** in the product's custom settings is set to Uninstall; so the next scheduled run does not conflict with the uninstall deployment. If you clear it, only this send is affected; the plan runs with the product's saved action and also replaces this uninstall deployment on the target it sends with that action.
4. This send does not create a new version (revision) and does not publish the application again; only the deployment is sent. For a product whose uninstall command is an empty direct command (`~`) (SCCM and Intune), the send is blocked and the reason is written; **Uninstall** cannot be saved on such a product in the product customization either (an empty value does not block: DT Tool finds the command in the registry) ([Custom settings](ozel-ayarlar.md#deployment-action-and-uninstall-command)).

**Revert to install deployment** appears on products whose current deployment is uninstall **and** on products that are published on the target but have no deployment (**Published**, **Awaiting approval**); the same window opens with the Install action (purpose and deadline can be selected for this send), replaces the opposite (uninstall) deployment on the target with an install deployment (the window writes the targets by name) and does not publish the application again. A product whose deployment is already install does not enter this action. In history and Logs these sends appear as **Uninstall deployment** / **Install deployment** (`act=deploy-uninstall` / `act=deploy` in SIEM).

If you selected several products (even if deployed and undeployed products are together), the window always opens: suitable products are sent, unsuitable ones are listed with the reason under **Selected products that will not be sent:** (no application on the target, publish not completed, expired, deployment already uninstall / install, another operation in progress, custom application disabled). If there is no product suitable by its state, the action is not offered; if all suitable products are in another operation, the window shows the reasons and the send button stays disabled. The server writes a product that does not enter the run as **Skipped** with the reason in the ticket item; the request is rejected only if no product can be sent.

## Resend

To renew the content and metadata of a product that is already on the target (in the **Published**, **Deployed** or **Expired** state), use **Resend** in the **Object on target** group. For example, if the files on the content share were deleted or you changed the product's custom settings. The scheduled plan does not change.

In SCCM and Intune, the **Resend** (overwrite) window also shows the **Deployment action** choice: if the product's action is Uninstall and there is an install deployment on the target, the same explicit question is asked: remove the existing deployment and send the new one, or skip that target. What happens to the existing deployments / assignments is decided by the product's **Keep existing deployments** / **Keep existing assignments** setting: when on, they are not touched and no deployment is added to the targets; when off, all are removed and, if automatic deployment / assignment is on and there is a target, the application is redeployed only to the targets, otherwise it stays without a deployment. If an old version object is selected, you are warned that the current catalog version will be sent.

The **Resend** window **has no target collection / group picker**: the deployment step is not certain in this window (it depends on the channel and the automatic deployment setting), so a target selected here could have no effect. To target the product to other collections / groups, use the target picker in the **Publish & deploy now** window (or in the **Send uninstall deployment** / **Revert to install deployment** window without publishing again). If a target list is given to a resend with the API, the request is rejected if **Deploy** is not set.

## While the channel is locked

While a publish is running on a channel, a new publish cannot be started on that channel: the menu shows "A publish is running on this channel" instead of the publish actions. If you try an action during this time, the message "Channel is locked: a publish is in progress. Try again once it finishes." appears. You can keep publishing on other channels.

## If a publish fails

* The row state becomes **Failed**; when you move the pointer over the state, the last message appears.
* **Publication history** in the product details and the **Logs › Publish** tab show at which step and why it failed.
* Common causes: no connection to the target system, the installation file could not be downloaded (proxy, SSL, vendor address), the download time limit was exceeded, could not write to the content share, no WSUS signing certificate, CAB size limit exceeded. Details: [Troubleshooting](../sorun-giderme/README.md).

After you fix the problem, you can send the product again with **Publish now**.

## Disabled custom applications

A disabled custom application cannot be published: "The custom application is disabled; enable it before adding it to the plan or publishing it." First click **Enable** in the row menu.
