# Publish records

[Türkçe](../../docs/kayitlar/yayin-kayitlari.md)

The **Logs › Publish** tab shows each publish run as a **publish ticket**. A ticket represents a manually started publish, a plan run, a resend, an expiry or a removal.

## Publish tickets

In the **Publish tickets** list on the left, each ticket shows:

* the start time,
* the **Channel** (Applications (SCCM), Updates (WSUS), Intune Applications, Intune Updates),
* the **Publish type** (**Scheduled** / **Manual**),
* the number of products and, if any, "N failed",
* the state (**Running**, **Completed**, **Failed**) and **Progress**,
* the **Started by** user and the **Catalog** version used in the publish.

If there is no publish yet, it shows "No publish records yet".

## Ticket details

When you select a ticket, its details open on the right (if nothing is selected, "Select a ticket to see its products"):

| Section | Content |
|---|---|
| **Products in ticket** | The time, result (**Published**, **Deployed**, **Failed**, **Skipped**…) and message of each product. **Open product** opens the product on the channel page. |
| **Deployments** | The deployments / assignments created with this ticket and their results. |
| **What happened?** | Describes the ticket in one sentence: who, when, how many products were published in which channel, and the result. If a product failed, the name and reason of the first failed product are also written (for example `First failure: Contoso Agent 2.0 — Access denied.`); the error text of the target system if there is one, otherwise the message in the product row. |
| **Related audit records** | The **Activity** records related to the ticket; **See all** opens the **Activity** tab filtered to this ticket. |
| **Run notes** | Appears only when they occurred: that the run was stopped with **Unlock publish jobs**, the number of Easy2Patch applications without a tracking record in the last SCCM tracking sync (the same count as event 3126) and the number of operations that timed out (the same as event 5109; the work on the target may still be running). On Applications (SCCM) tickets, the **Support checklist** link explains what to do ([Applications (SCCM)](../yazilim-yonetimi/uygulamalar-sccm.md#support-checklist)). |
| **Publish errors (event 5101)** | Appears if there is a failed product. Opens the **Errors** tab filtered to event 5101 (product publishing failed) and the days of the ticket; if there is a single failed product, it also filters by its name. The full error text from SCCM is in this record. |
| **Tracking record errors (event 5121)** | Appears only if there is a product that has an application in SCCM but whose tracking record could not be completed; opens the **Errors** tab filtered to event 5121 and the days of the ticket. |

You can use the **Copy** button to add the message to a support request.

## Investigating a failed publish

1. On the **Publish** tab, select the failed ticket.
2. In the **Products in ticket** list, read the message of the **Failed** row; the message says at which step and why it failed (for example a download error, the connection to the target, content share permission).
3. If needed, go to the detailed events from **Related audit records**, or open the details on the **Errors** tab with the **Publish errors (event 5101)** link.
4. Fix the problem and publish the product again from the channel page.

The arrow of the **Last publish** row on the dashboard and the publish notifications in the notification bell also lead to this tab.

> [!NOTE]
> Old publish tickets are pruned by the **Retention cleanup** job according to the retention period (daily at 02:00 by default). The detailed publish history (ticket logs, product and deployment rows) is pruned according to the **Publish history retention (days)** setting on the **Settings › Logging & Integrations › Log settings** page (default 180 days; 30–3650). The newest record of each product (per channel) is not deleted; the last status in the product rows is not affected. Audit records (**Activity**) are not pruned.

## Ring turn records

In ring deployment, the **Ring advancement** job measures the open rings every 5 minutes. A turn that does nothing (no ring passed, opened or was put on hold, no version was replaced or removed, no send was retried, there was no start-of-turn work and no error) does not appear in the **Publish tickets** list and is not counted, and it does **not write** a "Publish finished" row on the **Activity** tab either; such a turn only measured and does not mean that the plan ran. When a ring passes, opens or is put on hold, when a send is retried or when there is an error, the ticket stays in the list and a row with the product and the event, such as **Ring turn · Google Chrome 157 · ring passed**, is written on the **Activity** tab (**Type** filter: **Publish**). If there is an error, the row is written as a warning with the title "partly completed" and tells you to review the turn on the **Ring rollout › Runs** tab. Rows written by earlier versions are not changed.

If the only work of the turn on a channel is the **spread watch** of products deployed in the last 14 days (there is no ring to measure, open or pass in ring deployment), the job **does not open a ticket**. The watch still runs every 5 minutes and the last measurement of each product is recorded. If one of the products exceeds the limit or its measurement fails, the job opens the ticket as usual and does what is needed (for example suspends the deployment on unexpected spread); all watched products of the channel appear in that ticket. That is why you see no ring turn ticket in the list on days with watching only. If the device data of some products has not arrived yet, or the product has no deployment in the channel, this does not open a ticket; the measurement is made when data arrives. If there is a pending emergency stop, a resume that is approved but not yet applied, or a suspend / restore to be retried, the job opens the ticket even for watching only; this work is done within the ticket.

### How to read a ring turn ticket

A ring turn is not a publish. It does not publish any product again; it checks the products and, if needed, passes, opens or holds a ring. The ticket appears in the list as **{channel} · Ring turn · N ringed · M watched**. The **Started by** field shows **Automatic ring turn (every 5 minutes)** and the **Publish type** field shows **Automatic (every 5 minutes)**.

The **What happened?** sentence says how many products the turn checked and why they are in the turn. Example:

> The automatic ring turn checked 3 products on the Applications (SCCM) channel on Nov 18 18:10: 2 products are in a ring deployment, 1 product is under spread watch because it was deployed in the last 14 days. No ring was advanced in this turn; the state of each product is below.

A product enters the turn for three reasons. The label at the start of the row message shows the reason:

| Label | Why it is in the turn | What the row says |
|---|---|---|
| **Ringed** | The product is assigned to a ring set. | The name and order of the ring (for example Pilot (2/3)) and its state: when the minimum wait ends, the current success rate and the required rate, which condition is not met, whether the ring passed / opened / is on hold. |
| **Watched** | The product is assigned to a ring set and was sent in the last 14 days (a send made outside a run or sent to several rings; its run may have ended meanwhile). Easy2Patch watches the sends of products in rings for **unexpected spread** for 14 days: if a deployment reaches far more devices than expected, it suspends the deployment. Sends of products that are not in a ring are not watched. | The target device count and the limit, whether there is a problem and the date the watch ends. |
| **Stop/cleanup** | The product only had stop, suspend, delete or copy work. | Why the product entered the turn; no ring is advanced. |

If the spread limit is exceeded, the row shows the exceeded criterion (number of target devices or new installations) with its limit, and the product's deployment is suspended. To resume, open a resume request from the stop bar on the **Ring rollout** screen. When the circuit breaker stops a ring run, the row also says so with its criterion.

In product rows the **Result** column says **Checked**; this means the turn ran without problems for that product. A row with an error says **Failed**. Ring notes (for example outside the ring opening window, awaiting approval, emergency stop active) are written in your language in the same message. A note code that is not recognized is shown as is, so no information is lost.

> [!NOTE]
> The ring turn does not check the sends of products that are not in a ring. Earlier versions also watched the sends of products without rings for 14 days; so in old tickets, products without rings may appear with a **Watched** row. The first ring turn after the update closes these watches; when a product is removed from a ring, its open watch also closes. If there is a deployment without a ring that was suspended earlier because of unexpected spread, it stays as it is; it is resumed from the stop bar on the **Ring rollout** screen. When the resume is approved, the product enters the turn once with a **Stop/cleanup** row.

> [!NOTE]
> Ring turn tickets written by versions before this section do not record why the product was in the turn. In these tickets the sentence gives only the total number of products ("ringed products, and products deployed in the last 14 days that are under spread watch"), and the rows have no explanation either.

## Progress on screen and skipped runs

* Progress in the publish window and in the channel strip is updated with a delay of at most **30 seconds** while the publish runs on the server; the real state may be slightly ahead of what is on screen. The publish result (ticket state and product results) is not affected by the delay.
* If nothing has changed, a scheduled run does not start at all: no ticket is opened, the channel is not locked and no record appears on this tab. The run appears on the **Logs › Jobs** tab as **skipped: no change**. For details and the **Full publish check interval (hours)** setting, see [General settings](../ayarlar/genel-ayarlar/genel.md#skipping-unchanged-runs).
