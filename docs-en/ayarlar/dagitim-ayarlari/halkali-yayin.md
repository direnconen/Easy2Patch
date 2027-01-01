# Ring publishing

[Türkçe](../../../docs/ayarlar/dagitim-ayarlari/halkali-yayin.md)

The settings of ring publishing come from three places: the channel's **general deployment settings** (the Application and Intune pages), the **ring set** and its rings (**Software Management › Ring rollout › Ring sets**) and product-specific settings (**Product assignments**). This page explains the order in which values are resolved, how windows work and the deployment settings per ring. For the concepts, see [Ring rollout](../../yazilim-yonetimi/halkalar.md).

## Order in which settings are resolved

The effective value of a ring is determined in this order; the one above overrides the one below:

1. **This product** — product-specific setting (only tightens).
2. **Ring** — the value of the ring in the ring set.
3. **Channel general setting** — the default on the [Application](uygulama.md) or [Intune](intune.md) page.
4. **Fixed default.**

On screen, the source of each effective value is written next to it as **General** (2, 3 and 4) or **This product** (1).

For threshold and waiting values, a product-specific setting only **tightens**: the wait can get longer, the success and coverage thresholds can go up, the data age and circuit breaker thresholds can go down. A value that loosens or is invalid is not applied. The target does not change per product; a different target requires a different ring set.

## Deployment settings per ring

The **Deployment settings** section of each ring uses the channel's general setting when left empty.

### Applications (SCCM)

| Setting | Description |
|---|---|
| **Purpose** | Available or Required. |
| **Available after the ring opens** | When the deployment becomes available: how many minutes after the ring opens. |
| **Deadline (after the ring opens)** | The deadline offset in a required deployment; it is placed into the installation window. |
| **Time basis** | UTC or the local time of the device. |
| **User notification** | Software Center and restart notification level. |
| **Install outside maintenance windows** | Allows installation outside the SCCM maintenance window. |
| **Restart outside maintenance windows** | Allows restarting outside the maintenance window. |

These fields apply to **every** delivery of the ring: the first ring delivery that comes with publishing, the first ring sent by the advance round after an approval or policy change, and the opening of later rings all go with the same setting. In the **Update only** delivery mode, the ring advances with the Update application. The expected impact of a ring delivery is recorded in unexpected spread monitoring ([Circuit breaker and stopping](../../yazilim-yonetimi/devre-kesici.md)): both the first ring and the **later rings** opened by the advance round are included in this monitoring — in SCCM and in Intune. A ring delivery that goes far above the expected impact can trigger the unexpected spread stop. If the advance round sent the first ring, a publish running at the same time does not send it a second time; in the publish history the product is shown as **already deployed**. If the product's ring run was closed while the delivery was waiting (the product was removed from its ring or a new version superseded it), the publish sends nothing; in the publish history the product is shown as **skipped** (run closed, not sent) — in SCCM and in Intune.

Content distribution does not change: the content is sent to all distribution points before the rings open.

#### Uninstall and repair for a ring-managed product

For a ring-managed product, **Uninstall** and **Repair** deployments also go only to the collections of the **open rings**; the product's own target list or the collections in the general deployment setting (for example All Workstations) are not used. This rule does not depend on the delivery mode:

* **Application and update** (InstallOrUpdate): uninstall / repair goes to the open rings of the version's run.
* **Update only** (UpdateOnly): installation goes in the ring with the "(Update)" application. Uninstall / repair is done with the product's main application, because the "update needed" requirement of the "(Update)" application prevents uninstall / repair on an up-to-date device. The target is the open rings of the Update run. Uninstall / repair does not open a new run. If there is no run, nothing is sent to any collection, the event **4526 Ring-managed product not deployed** (reason: no run) is written and the product row is shown as **failed** in the deployment window: "Not sent — no open ring". First start the ring (**Start ring now** or an install **Deploy**) or request an out-of-policy delivery for a target outside the ring.
* Uninstall / repair does not open a run in any delivery mode; this is also true for a version that was cancelled when the product was removed from its ring and added again. In this case too, the product row is shown as failed with "Not sent — no open ring". A scheduled self-repair (install) run stays skipped for a version with no run.
* "Failed · no open ring" appears only for an explicit user request: Uninstall / Repair selected in the deployment window or **Deploy** / **Publish now** started manually. If the action comes from "Uninstall" in the product customization or the general deployment setting, the product row stays **skipped** in scheduled publishing while there is no open ring (no failed row in every scheduled publish and no "publish failed" notification on the home screen).
* The same rule applies in Intune: for a ring-managed product, an uninstall assignment does not open a run; it is assigned only to the groups of the open rings of an open ring run; if there is no open ring, it is not assigned to any group (4526) and the row looks as above. A version that was never published in Intune is not published for uninstall.
* The emergency stop, run stop and ring stop flags are also checked for uninstall and repair. If a flag is active, nothing is sent (4526, reason: stop).
* For a ring-managed product, the target picker is closed in the **Publish & deploy now**, **Send uninstall deployment** and **Revert to install deployment** windows; the targets are the collections / groups of the **open rings** of the current run (the first ring if there is no run) and the window says so. If a target outside the ring or a target of a ring that has not opened yet is given through the API, that product is not sent: the ticket item becomes **Skipped** (reason: one-time target outside the ring / target in a ring that is not open), the remaining products are sent and 4526 *Ring-managed product not deployed* is written in **Logs** with the reason. The request is rejected only if no product is left or the ring data cannot be read.
* Even if the ring does not track this product (for example the main application going to the general targets with the verified version after the ring set is completed), nothing is sent to a ring-managed product while an emergency stop is active.
* For uninstall / repair on a collection outside the ring, an out-of-policy delivery is used (justification + two approvals) ([Approval flow](../yonetim/onay-akisi.md#version-and-duration-of-an-out-of-policy-delivery)).

### Intune

| Setting | Description |
|---|---|
| **Purpose** | Available or Required. |
| **Available after the ring opens** and **Deadline** | Installation time setting (start and deadline). |
| **Time basis** | UTC or the local time of the device. |
| **User notification** | End user notifications. |
| **Restart grace period**, **countdown**, **snooze duration** | Restart behavior (minutes). |
| **Delivery optimization priority** | Download in the background or in the foreground. |

In Intune rings, the targets are Entra ID groups (included and excluded) and assignment filters (include / exclude). When more than one ring is open, the assignments are written merged; other assignments are not touched.

If a ring's excluded group is a group with an include assignment in the same application (usually the group of an earlier ring), that group's exclusion is not written and the earlier assignment is kept. When Intune excludes a group, it also cancels that group's include assignment in the same application. In this case the event **4529 Ring exclusion group not applied** is written. When saving a ring set, the included group of an earlier ring cannot be selected as an excluded group in a later ring. Details: [Conflicts between rings](../../yazilim-yonetimi/halka-cakismasi.md#intune-exclude-groups).

## Windows

Windows are named, reusable time ranges. How they differ from SCCM maintenance windows and why they are separate: [Maintenance window and installation time](../../yazilim-yonetimi/bakim-penceresi-ve-kurulum-zamani.md). The **Windows** button (Ring sets tab) lists, edits and deletes windows; the same list is selected in three places:

| Use | Meaning |
|---|---|
| **Ring opening window** (ring set) | The hours in which Easy2Patch can open the next ring (create the deployment). |
| **Installation window** (ring) | The hours in which the ring's deadline is placed. |
| **Product-specific installation window** | Replaces the ring's installation window for a product. |

* You can define more than one time range for each day, with 15-minute resolution, ranges that cross midnight and all day.
* **Excluded dates** (holiday, shutdown) close that day.
* **Time basis:** server time, UTC or device local time. Even if device local time is selected, the window is evaluated with server time; the window editor says so.
* **Preview:** weekly grid, total open hours per week, the current state and the next opening.
* Changing a window affects every ring set, ring and product that uses it; the editor shows the number affected.
* **Always** is a system window; it cannot be changed or deleted. A window in use cannot be deleted.
* The day order in the interface starts on Monday.

### Deadline and installation window

When a ring opens, the deadline is calculated as "opening + offset" and postponed to the first opening of the installation window; the deadline is never moved earlier. If the window never opens, the deadline stays as "opening + offset" without being postponed.

### SCCM maintenance window

Easy2Patch does **not write** to SCCM maintenance windows; it only reads them and adds a note in the ring preview:

* the collection has no maintenance window (installation is not restricted),
* there are only software update or task sequence maintenance windows,
* the **minimum wait** time does not cover any maintenance window,
* the installation window does not overlap the maintenance windows at all, or some of its openings fall outside the maintenance window,
* because **Install outside maintenance windows** is on, the maintenance window does not block the installation.

The notes look only at the windows defined on the ring's target collection. Windows that the device gets from other collections and whether the application's maximum run time fits into the window are not taken into account in the notes; details and troubleshooting: [Maintenance window and installation time](../../yazilim-yonetimi/bakim-penceresi-ve-kurulum-zamani.md).

Intune has no application maintenance window; the installation window places the deadline.

## Impact preview and second approval threshold

Before a delivery with a Required purpose, Easy2Patch calculates the impact on the target: the number of devices in the target, those that already have the product installed, devices with **new installs**, the number of servers and domain controllers, the operating system distribution and the time the data was read. If the **Approval policy › Require approval when an impact threshold is exceeded** setting is on, the delivery requires a **second approval** in any of these cases:

| Criterion | Default threshold |
|---|---|
| New install rate | More than 20% of the target |
| New install count | More than 50 devices |
| Server in the target | Always, if there is one |

* **SCCM user collection:** if the target is a user collection, devices are counted from the users' active primary devices in SCCM. A user whose primary device is unknown is counted as a device with an unknown operating system that will get a new install. In a collection that has a user group as a member or whose user information cannot be read, the impact is **could not be calculated**. In this case, the delivery goes to approval if impact approval is on. A delivery that goes only to device collections is not affected by user information.
* The threshold applies only to the **Required** purpose. With the **Available** purpose the preview is shown but it does not go to approval, because the user requests and installs it from Software Center.
* Thresholds can only be tightened (rate at most 20%, count at most 50); the general threshold cannot be looser than the default, and a product-specific threshold cannot be looser than the general one. Server approval cannot be turned off.
* An approved plan is valid for at most 24 hours and is carried out once.
* When the setting is on and the data cannot be read, the delivery is not made (a second approval is requested).
* **Require approval when an impact threshold is exceeded** is **off** by default: exceeding a threshold and an impact that cannot be calculated do not require approval, and delivery and ring advance continue automatically; the excess is written to the event log as information (2534), and the threshold fields show the effective value **Warning only**. Details and what happens to pending requests when the setting is turned off: [Approval flow](../yonetim/onay-akisi.md#approval-when-an-impact-threshold-is-exceeded). The **Approval** advance mode on the ring card is not affected by this setting.
* By default, the person who makes the delivery cannot give the second approval. In a single-administrator environment, you can turn on the **Requester may approve their own request** setting on the **Pending approvals › Approval policy** (or **Thresholds › Approval policy**) card (Administrator only; a note is required on your own decision): [Approval flow](../yonetim/onay-akisi.md#self-approval-by-the-requester).

## Excluded devices

Devices that are off or will never be turned on pull down the success and reporting rates of a ring, so the ring may not pass. A ring can **exclude** these devices in two ways. Installation on an excluded device continues and the device stays in the collection or group; it just is not counted in this ring's advance and circuit breaker calculation. If the device reports a result later, it is counted again automatically.

### Automatic rule

When the **Do not count unseen devices** setting (in the ring set, per ring) on the ring card is on, a device not seen for **more than X days** at the moment the ring opens is not counted in that ring.

| Setting | Value |
|---|---|
| **Days not seen** | 1 – 90 days |
| Default | On for new sets, 7 days. Off for existing sets; the administrator turns it on. |
| Off | No device is excluded automatically. |

* **The reference moment is when the ring opens.** If the device was last seen more than X days before the ring opened (or was never seen), the device is excluded; a device seen exactly X days before stays counted. A device that disappears **after** the ring opens is not excluded by this rule: it keeps being counted and stays in the **No return** criterion. So devices that shut down after the patch are not hidden on their own.
* The last seen time comes from the client's last active time in SCCM and from the device's last sync time in Intune.
* It is re-evaluated at every measurement; if the device's last seen falls within the reference, the device is counted again.
* The setting applies only to runs opened after the setting. An open run continues with the copy of the ring set from the moment it was opened ([Ring rollout](../../yazilim-yonetimi/halkalar.md)); devices stuck in an open run are excluded manually.

### Manual exclusion and undo

In the **Software Management › Ring rollout › Runs** tab, select one or more devices in the ring's **Devices** panel (at most 500 at once). **Exclude from gate** requires a justification (3 – 500 characters); the justification is written to the record and the audit log. **Include again** counts the selected excluded devices again.

| Device state | Can it be excluded? |
|---|---|
| Offline, Unverified, No return, In progress | Yes |
| Successful, Not applicable | No; the result is already known |
| **Failed** | **No.** A failed installation is a real problem signal for the patch; the solution is to try again, not to exclude the device. |

* A **No return** device can be excluded; however, a stop opened by the circuit breaker still requires a **Resume request** approval.
* Manual exclusion applies only to **this run and this ring**; it is not carried to later runs of the ring. For a device that will never be turned on, the permanent solution is to remove the device from the collection or group.
* The action is done while the ring is **Targeted**, **Measuring**, **On hold** or **Stopped** and the run is active or stopped. It cannot be done in a past or closed run.
* If a manually excluded device reports a **definite result** (successful, failed, not applicable), it is counted again automatically; the **In progress** state does not bring it back.
* A manual action overwrites the automatic mark. If you **Include again** an automatically excluded device manually, the automatic rule is not applied to that device again in this run.
* Every manual action is written to the audit record (who, how many devices, justification).
* The skipped devices are reported with the reason in the action result: state not suitable, not in the ring, already in that state.

In the device list, the **Gate** column shows that the device is excluded automatically or manually; when you hover over it, the person, time, justification and last seen appear. The **Last seen** column shows the time the device was last seen, and the **Excluded** chip filters the excluded devices. The CSV export includes the **Gate**, **Excluded by**, **Justification** and **Last seen** columns.

### Effect on the ring screen

* The state counts (**Targeted**, **Successful**, **Offline** and so on) show all devices with their real states.
* The **Excluded** tile shows the number of excluded devices (automatic and manual separately); when you click the number, the list is filtered.
* Success, reporting coverage, error rate and no return rate, and the circuit breaker, are calculated only from the **counted** devices. An excluded device is removed from all of the targeted, applicable target, reporting, successful and breaker denominators.
* The **minimum reporting devices** threshold stays limited to the number of counted applicable devices; excluding a single device in a small ring does not lock the ring. If no counted applicable device is left while there are excluded devices in the ring, the ring does not pass as **no applicable devices**; the **minimum reporting devices** criterion is not met.
* In circuit breaker rows, the rates and results are the values calculated by the server; they are not recalculated on the screen from all device counts.

### 30% ceiling and approval

If the rate of excluded devices exceeds **30%** of the ring's whole target, the ring does not pass on its own even if the other conditions are met; it goes to the existing **Pending approvals** flow and an approver decides. Rate = excluded devices / (counted devices + excluded devices). In the advance conditions table, the **Excluded devices** row shows **Approval needed** for a ring whose advance mode is **Automatic** when the ceiling is exceeded; in the **Approval** and **Manual** modes the row shows **Exceeded** for information only. The summary of the approval request includes the rate and the number of excluded devices. An approval covers the number of excluded devices at the moment it is given.

If the request is **rejected**, **expires** or is **withdrawn**, the ring stays on hold and the **Request approval again** button appears instead of **Advance to next ring** (even if the advance mode is Automatic; `rollout.advance` and the channel write permission are required). The button opens a new approval request for the same rate. A ring whose advance mode is **Automatic** also stays **On hold** if it reaches its **maximum wait** before approval arrives, and the same button appears when the request is closed by rejection / expiry / withdrawal. If the rate has dropped below the ceiling after a rejection, the button becomes **Advance to next ring** and the ring passes immediately. An approval covers the number of excluded devices at the moment it is given: if the number increases after approval, the approval is considered invalid and a new one is requested; if the rate drops below the ceiling, the pending request is withdrawn automatically.

### Effect on reports and compliance

Exclusion changes only the ring's advance and breaker calculation. Compliance, CVE and other reports keep counting all devices; the device's deployment target does not change.

### Success threshold

| | Value |
|---|---|
| Recommended and default success rate | **90%** in all rings |
| Hard floor | **80%**; a value below it is not saved |
| Between 80% and 90% | Saved; a warning appears on the ring card and in the **Checks** panel |

Values in existing sets do not change on their own; the administrator edits them. The reporting coverage floor stays at 80%. Details: [Ring rollout › Advance conditions and defaults](../../yazilim-yonetimi/halkalar.md#advance-conditions-and-defaults).

### Required permission

Excluding and including again affect the advance decision like a manual advance, so they require **`rollout.advance`** and the channel write permission; the license must cover the channel. A user without the permission does not see the selection boxes, and the server also checks it.

## Permissions

| Action | Permission |
|---|---|
| Viewing ring sets, windows and assignments | `rollout.view` |
| Changing ring sets, windows and product assignments | `rollout.manage` + the channel write permission |
| Manual advance, emergency stop and leaving the emergency stop, resume request | `rollout.advance` + the channel write permission |
| Excluding a device from the ring's calculation / including it again | `rollout.advance` + the channel write permission |
| Deciding on approval requests | `approvals.decide` |

The license is per channel: Advanced, Enterprise or Demo for Applications (SCCM); Enterprise or Demo for Intune. Windows are independent of the channel and are used with the license of any ring channel.

## Requirements

* **Intune:** the `GroupMember.Read.All` application permission and administrator consent in the Entra app registration ([Intune connection](../baglanti-ayarlari/intune.md)).
* **SCCM:** the SCCM connection must be set; the maintenance window information is read from the SCCM database.
* **Update only delivery mode:** catalog template 4.1.0 or later ([Ring rollout › Delivery form](../../yazilim-yonetimi/halkalar.md#delivery-form-sccm)).

For support, write to support@easy2patch.com; the documentation is at docs.easy2patch.com.
