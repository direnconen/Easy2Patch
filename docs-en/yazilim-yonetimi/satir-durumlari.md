# Row statuses and colors

[Türkçe](../../docs/yazilim-yonetimi/satir-durumlari.md)

Each row in the product list shows two things: the product's relationship to the **plan** and the **result** of the last publish (status). The **Plan** column in the channel lists shows the relationship to the plan; whether the delivery was made manually or on schedule is written in the **Status** cell ("· Manual" / "· Scheduled") and in the **Send mode** column of the **Deployment records** screen.

## Plan and the color of the row's left edge

| Plan | Left edge of the row | Meaning |
|---|---|---|
| **In plan** | Sea blue (turquoise) stripe | The product is in the channel's scheduled plan; each time the plan runs, the product's new version is published. The plan's **next run** time is written under the cell. If the product was also published manually, the "last manual" date is added. |
| **Manual** | Purple stripe | The product is not in the plan; its last publish was made manually (one-off) and the object is still on the target. The last publish time is written under the cell. |
| **Not in plan** | No stripe | The product is not in the plan and has no manually published object (never published, removed from the target or the sender is unknown). |

At the bottom right of the plan strip is an explanation of these colors: "Scheduled: within the plan, automatic" and "Manual: once, right away".

Custom applications also have a thin dark stripe on the left edge. The row of **Disabled** custom applications is shown faded.

## Status

| Status | Color | Meaning |
|---|---|---|
| **Deployed** | Green | Publishing and deployment (SCCM) or assignment (Intune) were done. |
| **Uninstall deployed** | Yellow | The product's current deployment is an **uninstall** deployment (the product is being removed from devices). To return to the install deployment, use **Revert to install deployment**. |
| **Published** | Sea blue | The product was uploaded to the target system; no deployment or assignment. To send a deployment, use **Publish & deploy now** or (without publishing again) **Revert to install deployment**. In a version published without a deployment, changing the target collection / group list does not open a deployment in a scheduled run; **Publish & deploy now**, however, creates the deployment for the current list while **Keep existing deployments** (in Intune **Keep existing assignments**) is off, does not create it while it is on, and the ticket item tells you to create it with **Revert to install deployment** (deploy only; "Deploy (deploy only)" in the server message) ([Custom settings](ozel-ayarlar.md#sccm)). |
| **Failed** | Red | The last publish attempt failed. Details are in the **Logs › Publish** tab and the publish history in the product details. |
| **Expired** | Yellow | The object was expired; clients no longer receive this version. |
| **Not published** | Gray outline | The product is not on the target in this channel: it was never published or its publish/deployment was removed from the target. A removed product also appears with this status (there is no separate "Removed from target" status), is listed under **Not published** in the status filter and can be published again; the removal record stays in the product history and in **Logs**. |

The status is per product. If the application is on the target (even if the last result is **Failed**), **Resend**, **Expire**, **Remove application** and **Remove deployment** are shown in the row menu. If the catalog has a **newer version** than the one on the target, **Publish now** and **Publish & deploy now** are enabled whatever the status; the deployments of an expired application can be deleted with **Remove deployment**. While there is no connection to the target system, **Expire**, **Remove application** and **Remove deployment** are shown disabled with the reason written.

The time and type of the last operation ("scheduled" or "manual") are written under the status (the type is not written in the **Expired** state; the type of the expire operation is unknown). When you hover over this line, the message of the last publish is shown.

## SCCM status is synchronized from the target

In the **Applications (SCCM)** channel, the row status comes not from Easy2Patch's own publish records but from what is in SCCM now:

| In SCCM | Row status |
|---|---|
| No application (deleted outside Easy2Patch) | **Not published** |
| Application exists and has a deployment (even if the deployment was made outside Easy2Patch) | **Deployed** |
| Application exists, no deployment | **Published** |
| Application exists, no deployment, and the last publish or deployment of the same version failed (the publish was left half done) | **Failed · left unfinished** (listed in the **Failed** filter) |
| Application is retired | **Expired** (if the product has no other active application; a product published again after an expired old application shows the status of the new application) |

The target version is also read from the application in SCCM. A run with an "already published" result does not pull an existing deployment back to **Published**.

- **When:** every 30 minutes (the **SCCM state reconciliation** task, which runs with the web application), when the **Sync** button is pressed and at the end of each SCCM publish / removal run. Opening the page and **Refresh** do not go to SCCM; the last known state is shown immediately.
- **Required:** the SCCM database connection in Settings › Connections and the account's permission to read the SCCM views (`v_ConfigurationItems`, `v_Applications`, `v_CIAssignment`, `v_CIAssignmentToCI`). Only reading is done; there is no new connection or setting. Without a connection, synchronization is skipped and the state in the records stays.
- **Events:** application not found in SCCM (3133), deployment made outside Easy2Patch (3221), SCCM could not be read (3136). That the application was deleted stays in the product history and in **Logs**.
- **If the version in the deployment is not in SCCM:** if the application of a version that Easy2Patch deployed (or uses in ring deployment) is not found in SCCM, the tracking record is removed, event **3139** (Deployed SCCM application not found) is written and the warning "**Version X was not found in SCCM**" appears under the status. The warning goes away when the product is deployed again. The record of a version without a deployment is removed without an event, as before.
- **Safety lock:** if an unusual share of the tracked products suddenly cannot be found (at least 5 products and more than 30%, or more than 50), these products are kept in their last known state until the next round, the state of the other products is updated and warning 3135 is written. If they still cannot be found after at least 25 minutes and at least half of the tracked products are found in SCCM (the connection points to the right site), they are marked **Not published**; if you did a bulk deletion in SCCM, you do not need to do anything. If fewer than half of the tracked products are found, the lock does not open: the SCCM database connection may point to a different site from the one you publish to, or the read may be incomplete. If SCCM returned an empty list, no state is changed.
- **Log:** each round is written to the `Logs\Easy2Patch.SccmReconcile.log` file (CMTrace format): start / end, trigger, duration, number of applications and deployments read, old → new state per product and its reason, lock decision, errors.

In the publishing window, these intermediate states can also be seen per product: **Queued** (not processed yet) and **Skipped** (the product is already current or was not found in the catalog).

## Marks next to the product name

| Mark | Meaning |
|---|---|
| **CUSTOM** | A custom application outside the catalog that you added. |
| **Disabled** | The custom application is disabled; it is shown in the list but cannot be planned or published. |
| Settings icon (sliders) | The product has a **custom setting** that overrides the general settings. When you hover over it, it says which setting (Process conflict, installation settings) is customized. |

## Risk column

The **Risk (CVSS)** column shows the highest CVSS score and band of the product's known vulnerabilities: **Critical** (≥ 9), **High** (≥ 7), **Medium** (≥ 4), **Low** (> 0), **None**. Below it are the CVE count and those added in the last 90 days (for example "+3 / 90 days"). The "Catalog score" phrase says that there is no CVE record matching the product and the score comes from the catalog.

## Summary boxes

The boxes above the list count the products in the channel:

| Box | Meaning |
|---|---|
| **Product** | Total number of products in the channel. |
| **Scheduled** | Products in the channel plan. |
| **Manual** | Products whose last publish was manual. |
| **Deployed** | Products whose last publish finished with a deployment or assignment. |
| **Published** | Products whose last publish succeeded and were uploaded to the target system. |
| **Failed** | Products whose last publish attempt failed. |
