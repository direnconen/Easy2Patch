# Publish window and channel lock

[Türkçe](../../docs/yazilim-yonetimi/yayin-penceresi-ve-kilit.md)

## Publish window

The **Publish now**, **Publish & deploy now**, **Resend** and **Run the plan now** actions open a publish window. After you start, the window shows:

* **Publishing… N%** — the overall progress percentage and progress bar,
* elapsed time (for example "2 min 14 s"),
* the step being done at that moment and the product being worked on,
* the **Results** list: the status of each product (**Queued**, **Published**, **Deployed**, **Failed**, **Skipped**) and its message. The row of the product being worked on shows the current step. A product whose version is already published on the target is not sent again; its row says "Skipped: this version is already published on the target" and it counts toward the **Skipped** number in the summary (in the publish logs the result of the product is still **Published**).

> [!NOTE]
> The product list and counters in the window are updated within a few seconds while publishing runs. The progress percentage can lag by up to **30 seconds**; the publish on the server can be somewhat ahead of this. The result of the publish is not affected by this delay.

### Steps

The stage of the publish is shown with these names. Which steps you see depends on the channel.

| Step | Meaning |
|---|---|
| **Preparing** | The product and settings are being read. |
| **Downloading** | The installation file is being downloaded; next to it the downloaded and total MB are shown (for example "120/356 MB"). |
| **Copying to the package share** | The content is being copied to the package folder or content share. |
| **Uploading** | The package is being uploaded to the target system (for example Intune). |
| **Creating the application** | The application / update object is being created on the target. |
| **Sending to distribution points** | The SCCM content is being sent to distribution points. |
| **Synchronizing** | Synchronization with the target system is being done. |
| **Assigning** | Intune group assignments are being made. |
| **Creating the deployment** | The SCCM deployment is being created. |

### Sub-steps of creating the application

While the application is created in SCCM, this step can take long (minutes with large content or many old versions). Right next to the step, the sub-step being done at that moment and how long it has taken are shown (for example "SCCM is saving the application · 2 min 5 s"):

| Sub-step | Meaning |
|---|---|
| **Connecting to SCCM** | A connection is being made to the SMS Provider on the SCCM server. |
| **Preparing content** | The deployment type, content location and rules of the application are being prepared. |
| **Reading the previous version** | The previous version of the same product is being read; if the new version will supersede the old one, the details of the old version are also read. |
| **SCCM is saving the application** | The prepared application is being written to SCCM. This is usually the longest sub-step. |
| **Waiting for the content package** | Waiting for SCCM to create the content package of the application; retried at short intervals until the package appears. |
| **Placing in the console folder** | The application is being moved to the publish folder in the SCCM console. |

The **remaining time** in this step is calculated not with fixed weights but with the **median** of the application creation times of the latest publishes on the same channel: the time bar shows the ratio of elapsed time to the expected time (at most 90%; it completes when the step really ends). On the **first publish** after Easy2Patch restarts there is no measured time, so the remaining time and bar ratio are not shown; the bar stays animated. The measurement is taken from publishes that finished successfully; runs that ended with an error or processed more than one product at once are not included.

If the time exceeds the expected time, **taking longer than usual · usually ~3 min** is shown instead of the remaining time. This is not an error; the publish continues. Even if your browser clock differs from the server, the elapsed time appears correct; it is calculated by the server clock.

After the publish ends, the product list shows the sub-step durations in one line under each product published to SCCM (for example "saving in SCCM 3 min 41 s · previous version 12 s · content package 2 s · console folder 4 s"). Only measurable durations are shown, from longest to shortest. When more than one product is processed at once or a duration cannot be reliably linked to a product, the line is not shown.

#### Where to look in a long-running save

* **Easy2Patch.Performance.log**: the `create.helper` line gives the total time of saving to SCCM (`ms`) and its details. Besides the `mode` (new, update, overwrite, resume), `supersede` (whether superseding the old version was requested), `endpoint`, `status` (ok or fail) fields on the line, there are sub-step durations (ms): `connect` (connection), `scope`, `build` and `content` (content preparation), `read.*` and `supersede.*` (previous version), `serialize` and `put` (saving), `folder.*` (folder queries). Which value is large shows where the time is spent. The `create.tracking` line shows the content package wait (`pkgRetries` attempt count), the `create.folder` line shows placing in the console folder.
* **`SMSProv.log` on the SCCM server**: if the SMS Provider save is slow (especially if `put` is large), the operation and error lines on the SCCM side are in this log, in the time range in which the publish ran.

### Store apps

In a plan run (scheduled or **Run the plan now**), the Microsoft Store apps in the plan are also sent in the same window, one by one after the classic products. The row heading is the app name, the operating system line and the method (for example **Paint (Win11) · Intune Update**); the current step shows the steps of the Store publish (preparing, downloading, creating, assigning or deploying). The product count at the top of the window is the total of classic and Store products. Details: [Store apps](store-uygulamalari.md#which-run-publishes).

### Closing the window

The publish runs on the server; you do not need to keep the window open. When you click **Continue in background**, the window closes and the message "The publish continues in the background; you can follow the progress on the strip at the top of the page." appears. Even if you close the browser, the publish continues.

When the publish completes, the message "N products published to …" appears and the window closes by itself. If it fails, the "Publish failed" message appears; you can find details on the **Logs › Publish** tab. A publish result notification is also created in the notification bell.

## Channel lock

When a publish starts on a channel, that channel is **locked**. The lock prevents two publishes on the same channel from overlapping; other channels are not affected.

While locked:

* The status card shows **Publishing in progress**; hovering over it shows who started it, when and with how many products.
* A **lock strip** appears on the page:
  * line 1: "A publish is running on this channel · Scheduled / Manual · N products · started … · started by: …"
  * line 2: the current step, product, percentage and elapsed time
  * line 3: "No new publish can be started on this channel until the publish ends; maintenance actions can be run on products other than those in the publish."
* In row menus and the bulk action bar, "A publish is running on this channel" is shown instead of publish actions; **Run the plan now** is disabled.

A Store app publish also locks the channel of its method: a publish started from the **Store apps** screen, the Store stage of the plan and the Store publish of the CVE rule. The lock strip shows these too; while the channel is locked, a publish on the Store screen does not start either (see [Store apps](store-uygulamalari.md#publish-progress)).

### Stop

The **Stop** button in the publish window and on the lock strip stops the running publish of that channel: including scheduled runs, **Run the plan now**, manual publishing, CVE rule publishing and Store apps. After confirmation, the product being sent at that moment finishes, products not yet started become **Stopped** and are not sent; the channel lock is released when the run stops. The result notification says **Publication stopped**, **Publication is stopping** (the lock is released when the product being sent finishes) or **No publication was running on this channel**. You can publish the stopped products again later.

* **Permission:** The button is shown only to a user with the permission to run maintenance actions (`settings.maintenance.run`) and the permission to view that channel. In the publish window, the button is shown only while the publish holds the channel lock.
* **Record:** Stopping is written to the logs with event **3104**; the event states that the lock was released with the **Stop** button.
* **All channels:** To stop all channels together, use **Unlock publish jobs** on the **Settings › General Settings › Maintenance** page (see [Stuck lock](#stuck-lock)).

### Maintenance actions while publishing

The maintenance actions in the **Object on target** group — **Expire**, **Remove app from …**, **Remove deployment from …**, **Remove product from WSUS** — do not wait for the channel lock; while publishing runs, they can be used on products **other than** those in the publish. This rule is the same on the SCCM, WSUS and Intune channels.

* **Products in the publish**: all products of the running publish — including products whose turn has not come and products prepared in advance; in a **Run the plan now** / scheduled run, all products in the plan. Maintenance actions are disabled in the row menu of these products and "in running publish" is written next to it. They can be used again when the publish ends.
* Only one maintenance action runs at a time for the same product. While another maintenance action runs, the maintenance actions of that product are disabled ("maintenance running").
* If a new publish is started on this channel while a maintenance action or the **Adopt** action of an Intune matching candidate is running, the publish does **not take** that product: the product appears as **Skipped** in the results and event 3116 is written to the logs. The product can be published again when the action ends.
* In a bulk selection, products in the publish or in another maintenance job are not sent; the window lists them under **Selected products that will not be sent** with the reason "another operation is running" and the action runs only on the other products. The server also checks per product: a product that became busy while the request was in flight appears in the ticket with the item **Skipped: another job holds the product (publish or maintenance); try again when it finishes.**, the rest run; the action does not start only if no product is free.
* Maintenance actions do not appear on the channel lock strip; their results are in the notification bell and on the **Logs › Publish** tab.
* If the "I am still working" signal of a maintenance action does not arrive for longer than 30 minutes, the product becomes usable again. **Unlock publish jobs** also releases the product locks of maintenance actions.

The lock strip is updated live for all users. When the publish ends, the strip disappears and the list refreshes by itself.

## Stuck lock

While publishing runs, Easy2Patch regularly writes an "I am still working" signal to the lock. If the signal does not arrive for **longer than 30 minutes** (for example the server was restarted), the lock is considered stale and the next publish takes it over. This is written to the logs; you can be notified with the "Stale lock dropped" library alert rule.

If you need to release the lock without waiting:

1. Open the **Settings › General Settings › Maintenance** page.
2. Click **Unlock publish jobs** and confirm.

This action stops the running publish (including the Store stage); the lock is released when the publish really stops. If there is a half-finished operation on the target (for example creating an application in SCCM), the lock is kept until it ends (25 minutes at the latest); if the publish is finishing a step that is not safe to interrupt (deployment step, ring run), the lock is released when that step ends. The strip shows both states. The lock of a publish that does not respond (its process is closed) is released after a short wait. The action is written to the logs as "Lock forcibly removed". Details: [Publishing stayed locked](../sorun-giderme/yayin-kilitli.md).

> [!WARNING]
> Do not release the lock of a publish that is really running. If the progress and elapsed time change on the lock strip, the publish is running; downloading large installation files and SCCM content distribution can take long.

## Time limits

| Setting | Default | Effect |
|---|---|---|
| **Schedule process timeout (hours)** | 6 hours | The longest time given to a whole publish run (scheduled or manual). If exceeded, the run is stopped. |
| **Per process timeout (seconds)** | 900 s | The longest time given to download, package and publish a single product. If exceeded, that product is recorded as an error; if an operation already started on the target is still running, the channel lock is kept until it ends (25 minutes at the latest). |
| **Download file max time (min)** | 15 min | The longest time given to download a single file. |

These settings are on the **Settings › General Settings › General** page ([General](../ayarlar/genel-ayarlar/genel.md)). When the publish time passes 80% of the defined timeout, a warning event is written to the logs.
