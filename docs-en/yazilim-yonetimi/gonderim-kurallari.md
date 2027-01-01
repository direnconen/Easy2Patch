# Which rules was it sent with? · Deployment records · Resend (overwrite)

[Türkçe](../../docs/yazilim-yonetimi/gonderim-kurallari.md)

At every send (publish, deployment, resend), Easy2Patch records the **effective rules** of the product that go to the target. This way you can see later with which install command, which detection rule, to which collection and with which purpose an application went to SCCM, WSUS or Intune.

## What is recorded?

At every send, the **effective value at that moment** and the **source** of the rules you see in the product customization window are stored:

| Source badge | Meaning |
|---|---|
| Catalog | The value came from the Easy2Patch catalog. |
| General setting | The value came from the general setting under Settings › Deployment settings. |
| Customized | The value came from the customization of this product. |
| Chosen for this send | The value was chosen for this send in the "Publish now" window (for example deployment action Install / Uninstall / Repair, purpose, deadline, targets; [Settings for this send](simdi-yayinla.md#settings-for-this-send-one-off)). |
| Send information | Who started it, manual / scheduled, revision and object on the target (not included in comparison). |

Recorded rules: install / uninstall / repair commands, content folder, durations, return codes, detection script or WSUS detection and applicability rules (including supersedence), prerequisites, pre / post scripts, Process conflict, process conflict handler (Easy2Patch / SCCM / Easy2Patch + SCCM / Off; SCCM and Intune), deployment settings (automatic deployment, purpose, target collections / groups, distribution points, user notification, deployment action, supersedence, keep existing deployments), signing certificate (in SCCM also the certificate that signs the scripts), who started it and the revision on the target.

- Only products for which **something actually went to the target** (published / deployed) or that **failed** are recorded. Scheduled runs skipped because nothing changed do not write a record.
- Long values (for example very long scripts, icon) are stored as a summary because of the size limit; different content still appears as "changed".
- Records are kept as long as the old publish logs (Settings › General › Maintenance › publish history retention, default 180 days). The latest record of each product stays regardless of the period.
- Sends **before** this feature have no rule record: the list shows "No rule record (before this feature)"; only the time, result, target object, channel, who started it (manual / scheduled) and ticket are known. When such a row is opened, the known data is shown; "What would change if sent now?" still works with the current settings.
- The **Install command** is two lines: **Install command** is the value in the setting (for most products only the parameters passed to the installer, for example `/qn REBOOT=ReallySuppress`); **Install command run on the target** is the command the deployment type on the target actually runs (`E2PDTTool.exe /i`; if the setting starts with `~`, the command as it is).
- The **target object** is shown by the application name; the raw identifier (SCCM ScopeId/Application, Intune application, WSUS update ID) is collapsed under **Detail** and can be copied.
- The **User message** (Process conflict) is shown as saved; it is not translated according to the interface language; placeholders such as `{processes}` are marked — E2PUI fills them with the names of the running applications.

## Application-specific screen

In the menu of the product row (⋯ or right-click) **Which rules was it sent with?**, or the **Send rules** button in the product details. The view permission of the channel is enough.

- **Send:** the latest send opens; earlier sends can be selected from the list.
- **Compare:** differences between any two sends of the product (added / removed / changed; a rule whose source only changed is also shown). The rules of a send without a rule record (before this feature) are **not known**: the rules of the recorded send are shown against "Unknown". The tab is open if the product has at least two sends.
- **What would change if sent now?:** the difference between the current effective rules and the last recorded send ("No changes" if there is none; values specific to that run, such as the deployment action chosen in the send window, are not included in the difference). This calculation is done from Easy2Patch's own data; no request goes to SCCM / WSUS / Intune.

## Deployment records (active software on the target)

**Software Management › Deployment records** lists, in the channels you have view permission for, the software that is **currently on** the target system: products published and / or deployed that are still in SCCM / WSUS / Intune. Each row is the state of one product on one channel. Products removed from the target, products never sent and runs skipped without sending anything are **not** in the list. An **Expired** product (retired in SCCM, assignments removed in Intune) stays on the target, so its row is shown; this way **Remove from target** and **Delete deployment** can also be applied to it. A **failed** product whose application stays on the target is also in the list.

The row has: product and channel, **version on the target / catalog version** (a **New version** mark if there is a new version in the catalog), status (**Deployed**, **Uninstall deployed**, **Published**, **Expired**, **Failed**), **Send mode** (how the last send was done: **Scheduled** / **Manual** / **Unknown**; if the product is currently in the scheduled plan, a small **In plan** mark next to it), last send (time, type, who started it, mode), revision, number of customized rules and CVEs.

In old records from before the send mode was stored, it is inferred from the sender for display only (no data is written): **Manual** if the sender is a user, **Scheduled** if the name starts with `worker:`, **Unknown** if the sender is not known. In a row coming from an "already published / deployed" run that sends nothing new to the target, the version on the target is taken from the product name of that run, and the **Last send** column shows the date with **Was already published** (or **Was already deployed**); these runs are not separate rows in the record list. A deployment **updated in place** with the one-time purpose / deadline chosen in the window opens an ordinary send row (result **Deployed**; type **Deployment** if no publish was done in that run, **Publish** if it was; there is no separate "update" type). Only the SIEM line of event 1201 in **Logs** tells in-place updates apart: `act=deploy-update` (new deployment `act=deploy`, explicit resend `act=republish-overwrite`). If the chosen settings are the same as the existing deployment, the run ends with the "already deployed" (1206) result and the ticket item says that nothing changed ([Publish now › Duplicate deployment](simdi-yayinla.md#duplicate-deployment)).

At the top are the channel tabs (including **All**), counter buttons (**Active**, **Deployed**, **New version available**, **Failed**; each works as a filter), product search, **Send mode** and **Plan** (**In plan** / **Not in plan**) filters. **Export** saves the filtered list as CSV.

**On an older version** column: the number of computers / devices on which a version **older** than the latest catalog version of the product is installed. It is the same data as the **Older version installed** column in the software lists (the same computer is counted once across SCCM / WSUS / Intune, those not seen in the last 60 days are not counted); there is no separate calculation or source, so the same product shows the same number in SCCM, WSUS and Intune rows. Clicking the number opens the list of those computers, and the **i** button next to it shows the breakdown of the number by source. A plain **0** is shown if there is no device on an old version, **—** if there is no inventory data or the number cannot be calculated (the reason is in the hover text / tooltip: the same "Being calculated or no data yet." text appears both while the first calculation runs and when there is no data yet). Clicking the column header switches between highest-first, lowest-first and default order; rows with "—" always stay at the end. The column is added to the CSV export (empty if there is no number).

**Opening a row** shows two tabs:

- **Rules:** information of the last send and the **View rules**, **Compare (with the previous send)**, **What would change if sent now?** buttons (the window above).
- **History:** all sends, removal and expiry work of the product on that channel; opening a row shows the rules of that send.

### Actions

Check the boxes of rows (one row, several rows or **Select all N filtered software**); an action bar appears at the top. The same actions are in the **⋮** menu of the row. The actions use **the same windows and the same rules** as the product page and the Maintenance window (write permission, license, channel lock, connection, disabled custom application, busy product, not on target):

| Action | Channel | What it does |
|---|---|---|
| **Publish new version** | SCCM, WSUS, Intune | If the version in the catalog differs from the version on the target, publishes the new version; publish and deploy if the product was deployed, otherwise publish only. |
| **Resend** | SCCM / Intune: overwrite; WSUS: plain resend | See the section below. |
| **Send uninstall deployment** / **Revert to install deployment** | SCCM, Intune | Sends an uninstall or install deployment without republishing the application; the target collections / groups can be chosen for this send. On rows that have an application on the target (**Published**, **Deployed**, **Awaiting approval**); those whose deployment is already uninstall are left out for uninstall, those whose deployment is already install are left out for install ([Publish now](simdi-yayinla.md#removing-an-installed-application-send-uninstall-deployment)). |
| **Delete deployment** | SCCM, Intune | The application stays; the collection / group deployments you select are deleted ([Objects on target](hedefteki-nesneler.md)). |
| **Expire** | SCCM (retire), Intune (remove assignments) | In SCCM the deployments of the application are not deleted; they are closed. This action does not exist in WSUS. |
| **Remove from target** | All | If the product is in the plan, the **Also remove from the plan** option (selected by default) is asked. |
| **Add to plan / Remove from plan** | All | Membership of the scheduled plan. |
| **Customize** | All | The custom settings window of the product (when a single product is selected). |

If you selected products from more than one channel, the action runs separately and in turn for each channel: the window of each channel for which the action applies is opened, channels where it does not apply are skipped ("Not applicable on N channel(s); they are skipped"). If only some of the software selected on a channel is suitable for the action, the window still opens: the suitable ones are sent and the unsuitable ones are listed with the reason in the window under **Selected products that will not be sent** (no application on the target, publish not complete, expired, deployment already uninstall / install, another operation running, no deployment to delete, already expired, custom application disabled); next to the button in the action bar, **N software will be left out (reason in the window)** is shown. No row is dropped silently. If it is not suitable for any channel, the button is disabled and the reason is written next to it: no write permission, not on this channel (for example expiry and deployment actions in WSUS), publish running on the channel, no connection, disabled custom application, not suitable for the state of the selected ones (if none is suitable). Plan actions do not go to the target system, so they work even without a connection.

The server also checks the bulk request per product and **splits** it: suitable products run, unsuitable ones appear in the ticket as **Skipped** items with their reason; the request is rejected only if no product can be run. In **Remove from target** and **Expire**, a product that is in another operation (publish or maintenance) at that moment waits with the item **Skipped: another job holds the product**, the rest run; an SCCM application used by a task sequence is not deleted and its item becomes **Kept: a task sequence uses the application** — it does not count as failed; the ticket summary gives the removed, kept (task sequence) and busy counts separately. Task sequences are not touched. The progress window shows skipped rows with their reason and counts them separately as **Skipped N** in the summary; if you are watching the work in the background, the completion notification says the number of skipped products.

### Microsoft Store apps

Microsoft Store apps published to the target are also listed. Each method (**SCCM · Install**, **SCCM · Update**, **Intune · Install**, **Intune · Update**) is a separate row on the tab of its own channel and carries the **Microsoft Store** badge. Only publications that exist on the target are shown: those removed from the target, those not found on the target (**Not on target**), old rows replaced by a new version and frameworks are not listed. Store rows are visible with the permission to view Store apps.

* **Columns:** The method is written under the Channel column. Version, status, send mode, **In plan**, last send and **On an older version** are as in classic rows; **On an older version** comes from the Store app inventory ([Store apps › Device counts](store-uygulamalari.md#device-counts)). Rules, customization and comparison do not exist for Store apps; these columns stay empty.
* **Row menu:** **Open the Store drawer** opens the Store details window of the app. **Deployment status** shows the device counts in the same window. **Resend (overwrite)** opens the Store publish window; target, mode and recipients are chosen there, the channel lock applies and the command is disabled while a publish is running. **Remove from target** opens the Store removal flow ([Remove from target](store-uygulamalari.md#remove-from-target)). The last two are shown if you have permission to publish to that target.
* **Bulk actions:** Store rows are not included in bulk actions and their boxes are disabled; use the row menu.
* **Export:** In CSV, the channel column of a Store row has the form "channel · method · Microsoft Store"; the customization column is empty.

## Resend (overwrite) — SCCM and Intune

**Resend** in the product menu and the Maintenance window explicitly **overwrites** in the SCCM and Intune channels; there is no second button. This window has no target collection / group picker; to send the product to other targets, use the picker in **Publish & deploy now** or in the **Send uninstall deployment** / **Revert to install deployment** window ([Publish now › Resend](simdi-yayinla.md#resend)). The confirmation window shows the rules that would change if sent now, **what happens to the existing deployments / assignments** for each product and that clients will re-evaluate the application. This is determined by the **Keep existing deployments** / **Keep existing assignments** setting of the product (product customization, otherwise the general setting): when on, existing deployments are not touched and no deployment is added; when off, all existing deployments are removed, and if automatic deployment / assignment is on and there is a target, the application is redeployed only to the targets, otherwise it stays without deployment. The sentence in the window is written per product according to this state; if more than the first five products are selected, the general (conditional) sentence is shown.

**SCCM**
- A **new revision** of the same application is created with the current effective rules (a second application is not created even if the general setting is "retire + new").
- When **Keep existing deployments** is off (default), all existing deployments are removed (1203, with the removed count); if automatic deployment is on and there is a target collection, the application is redeployed only to the target collections, otherwise it stays without deployment. If the deployments cannot be removed, no deployment to the targets is made (5220).
- When on, existing deployments are not touched and no deployment is added to the target collections.
- Task sequences are not touched.

**Intune**
- The application is not deleted and recreated; **the content and application information are updated in place**.
- When **Keep existing assignments** is off (default), all existing assignments are removed (including groups added manually by the administrator, all users / all devices, exclusion groups); if automatic assignment is on and there is a target group, the application is reassigned only to the target groups, otherwise it stays without assignment. If the assignments cannot be removed, no assignment to the target groups is made.
- When on, existing assignments are not touched and no assignment is added to the target groups.

In the **WSUS** channel, resend works as before (the selected revision is republished).

**Correctness rules**
- A manual resend is not caught by the "no change, skip" rules of scheduled runs.
- If a publish is running on the channel, the resend is not queued; the "channel locked" message is shown; try again when the publish ends.
- Permission: the publish (write) permission of the channel. The audit record shows "Resend (overwrite)=True"; in the SIEM / syslog line `act=republish-overwrite`. The product history has the label "Resent (overwritten)".

## Requirements

- SCCM: the Easy2Patch service account must have permission to edit applications (revision) and to remove and create existing deployments (SMS Provider; Application Administrator role or equivalent).
- Intune: the existing Graph permissions granted for application publishing are enough (DeviceManagementApps.ReadWrite.All).
- Database: the upgrade adds the new `t_PublishRuleSnapshots` table (existing tables do not change).
