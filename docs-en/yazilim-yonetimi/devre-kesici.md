# Circuit breaker and stopping

[Türkçe](../../docs/yazilim-yonetimi/devre-kesici.md)

Three mechanisms stop a bad version from spreading in a ring deployment: the **circuit breaker**, the **unexpected spread protection** and a manual **emergency stop**. All three freeze progress and turn off the related deployments. A stop is not lifted by itself: a circuit breaker or unexpected spread stop is lifted with an approved resume request, an emergency stop with a one-click exit.

The state is always visible in the stop bar at the top of the **Ring rollout** page. While a general or product emergency stop is active, a status strip also appears at the top of every page.

## Circuit breaker

The breaker watches these thresholds in every ring being measured. **Reaching** a threshold opens the breaker (equality also opens it).

| Criterion | Default threshold | Allowed value |
|---|---|---|
| **Failure rate** (failed devices / applicable devices of the ring) | 5% and above | 1% – 10% |
| **Failed devices** | 10 and above | 1 – 10 |
| **No return device rate** (not returned / applicable devices of the ring) | 2% and above | 0.1% – 2% |

* **The denominator is the ring's own devices.** Rates are calculated against the applicable devices of the ring: the devices targeted in the ring (a device that is also in earlier rings is counted only in its earliest ring) minus the devices on which the product cannot be applied. A device that has not reported yet is also in the denominator; so a single error does not stop the ring while the first reports arrive. Example: in a Pilot of 33 devices, 8 devices reported and 1 failed → failure rate 1 / 33 = 3%, the breaker does not open; it opens at the 2nd failed device (6.1%). The rate is compared without rounding. The **Failure rate** in the run details is shown with the same denominator.
* **Criteria are turned on and off per ring.** In the ring set, each of the three criteria in every ring's **Circuit breaker** section is turned on or off with a checkbox (by default all three are on; the same in every ring including Canary). A criterion that is off does not open the breaker and does not affect another criterion either; its value is kept and used when it is turned on again. If all three are off, the ring card and preview show the warning **The circuit breaker is off in this ring.**; saving is not blocked, and the names of the rings with the breaker off (`BreakerOffRings`) are written to the audit line of the set save. The **package integrity** (broken package) and **detection health** checks in the first ring are not separate fields; they run even when the criteria are off.
* **Failure rate mode:**
  * **Fixed rate** (default): the breaker opens when failed / applicable devices of the ring reaches the threshold. The rate shown in the run details is rounded to one decimal; the passed / not met result comes from the unrounded rate, as in the breaker.
  * **Automatic tolerance by device count:** allowed failed devices in the ring = applicable devices of the ring × rate, rounded down; at least 1. If the **Failed devices** criterion is on, the allowance is at most one less than that limit (0 if the limit is 1); if the criterion is off, there is no upper limit. The breaker opens when the number of failed devices **exceeds** this allowance. Example (5%): 33 devices → allowance 1, opens at the 2nd failure; 60 devices → allowance 3, at the 4th failure; 1,000 devices → with the count criterion on and a limit of 10, allowance 9, at the 10th failure; with the count criterion off, allowance 50, at the 51st failure.
* **Calculated summary:** the ring card shows, with the device count from the preview (the devices counted in this ring), the lines "In this ring the breaker opens at failed device N." and "The not-coming-back criterion opens at device N.". The calculation is the same as the breaker on the server (the earliest of the criteria that are on). While the failure rate is on, the summary is not shown if there is no preview or the membership could not be read. In a run, the denominator is calculated after subtracting the devices on which the product cannot be applied; the number may be smaller than in the preview.
* Thresholds can be entered only within the allowed range; for a ring, any value in the range; for a product, only a lower (stricter) value than the ring value. The product layer cannot turn on a criterion that is off in the ring or change the threshold of a criterion that is off; such a product-specific value is not applied and is listed as "not applied" above the **Product-specific settings** table. The product-specific failure rate must also be in the range 1% – 10%; a value outside the range is not saved. An old stored value outside the range is pulled to the limit in the breaker (zero or above the ceiling to the default, a failure rate below 1% to 1%); the summary on the ring card and the run details are also calculated with this value used by the breaker, and the preview shows a ring value below 1% with a warning. If the product-specific failure rate is stored outside 1% – 10% (an old record), when the **Product-specific settings** table of the product panel opens, the row shows an error saying it must be between 1% and 10%, and it cannot be saved until the value is fixed. This check is also made when the failure rate criterion is off in the ring (the server rejects an out-of-range value in every case). The tab of a ring with a faulty row is marked in the table.
* A **No return** device is one that does not report status within 24 hours after the deployment. Weekends (Saturday, Sunday) and excluded dates in the ring's window are not counted in this time; devices turned off on the weekend do not open the breaker. A device that disappears after installation also counts as no return.
* If a measurement cannot be taken (no data), the breaker does not open on "No data"; but the gate is not passed either and there is no progress.
* In the **Circuit breaker** table of the run details, a criterion that is off appears as **Off**, and in automatic tolerance the failure row appears as "Failed devices (automatic tolerance) ≤ allowance". Runs opened before this change continue with their own copies; if the copy has no criterion field, all three criteria are considered on with a fixed rate.
* The breaker measurement is made every 5 minutes. The status data of the channels has its own delay ([Ring deployment › Data delay](halkalar.md#data-delay)).

### Detection health (first ring only)

In the first ring (Canary), detection problems after installation also feed the breaker:

| Signal | Threshold |
|---|---|
| Product not detected after installation (SCCM 0x87D00324, Intune 0x87D1041C) | At least 2 devices and at least 2% |
| Repeated installation on the same device | At least 3 devices |
| Conflict between detection and inventory version | At least 3 devices and at least 5% |

### What happens when the breaker opens

1. A **stop** decision is written to the decision record and the alert rule **Ring stopped** is triggered. The thresholds field of the decision has the criterion keys and mode, its inputs the automatic tolerance allowance (`failAllowed`); the "failed / devices" number in the event message is based on the applicable devices of the ring.
2. The ring's progress freezes; only the run of the related version stops, the verified version ahead of it can keep progressing.
3. The ring's deployment is **suspended**:
   * **SCCM:** the deployment (assignment) is disabled, not deleted; it is enabled again on resume.
   * **Intune:** a filter that "matches no device" is put on the ring group's assignment, the old filter is kept; it is written back on resume ([Intune filter in an emergency stop](#intune-filter-in-an-emergency-stop)).
4. If the channel call fails, the suspension stays **Failed** and is retried in measurement turns (at most 20 times).

The suspension is applied immediately on the server; it may take time to reach devices (at most 8 hours in Intune). During the delay, devices can still receive the deployment.

## Unexpected spread

The number of new installations expected in a send is recorded. If the real number of new installations exceeds the expected number by more than the **margin**, the deployment is suspended. The margin is the larger of 50% of the expected number and 10 devices. When it triggers, the **Unexpected spread** alert is sent.

The protection works only for **products taken into a ring**: the sends of a ring run and sends of a product in a ring made outside a run (for example a plan send outside the rules) are watched. The send of a product that is not in a ring is not watched; if you want a product to be checked, assign it to a ring set. If the product is removed from the ring or the ring assignment is turned off, its open watch closes in the next ring turn. Watches that earlier versions opened on products without rings also close in the first ring turn after the update; a deployment these watches suspended earlier stays as it is and is resumed from the stop bar.

* **Every send gets its own watch.** Even if the application has other assignments, the new send is watched separately; earlier watches do not change. Removal sends are not watched and do not affect other watches.
* **In Intune only the sent groups are counted.** The watch of an Intune send outside a run counts the current members of the groups it was sent to; members of excluded groups (including the exclude groups defined for the application in the portal) are subtracted. Devices of other assignments added to the application from the Intune portal are not counted. If a group grows later, the watch sees it; group membership is read every 30 minutes.
* **If group membership cannot be read**, the last successfully read member list is used; if it could never be read before, the turn writes "no data" and no measurement is made. Membership that cannot be read alone does not cause a suspension.
* **In SCCM**, the watch of a send outside a run also counts devices the deployment reaches later; deleted or obsolete devices are left out of the count.
* The number of **new installs** is calculated by whether the device had the product installed before it was targeted; the difference in the spelling of the device ID between Intune and the inventory (with / without hyphens) does not affect the result.
* **Late-starting ring watch:** if an Intune ring assignment appears in Graph with delay, the watch starts once in the next turn. If the inventory was refreshed in the meantime, the expected number of new installations is unknown, only the target device count is checked and this is written to the ticket as a note. If the impact preview cannot be read at that moment, the unexpected spread watch does not start for that ring; ring measurement and circuit breaker continue, and the situation is written to the ticket as a note.

## Emergency stop

An emergency stop is applied in one of two general scopes or on a single product:

| Scope | What stops |
|---|---|
| **Ring deployments only** (default) | All ring runs stop; no new targeting, no new runs and no self-repair. Products without rings keep working. WSUS approvals and SCCM update groups are not touched. |
| **All deployments** | Ring runs and products without rings stop together; existing deployments are turned off. For details, see [All deployments](#all-deployments). |
| **Single product** | Only the selected product stops, other products keep working. For details, see [Product emergency stop](#product-emergency-stop). |

An emergency stop is not lifted by itself; you exit with one click ([Exiting the emergency stop](#exiting-the-emergency-stop)). The entry window shows in short lines what will happen in the channels in the selected scope; only the lines that apply appear, and each line's **Details** link leads to this page.

### General emergency stop

1. Click **Emergency stop** in the stop bar. (The `rollout.advance` permission is required.)
2. Select the **Scope**. The default is **Ring deployments only**; it does not affect products without rings. To stop products without rings too, select **All deployments**.
3. Write the **Reason**; the reason cannot be left empty.
4. Confirm. The reason is recorded in the decision record and audit record.

While an emergency stop is active, the bar shows who stopped it, when and with what reason, and the **Exit emergency stop** button. If there are channel objects that could not be suspended, the window reports the number; the system retries them. If an emergency stop is already active, no new stop is opened and the existing one is shown. While an emergency stop in the **Ring deployments only** scope is active, you can also stop products without rings with **Widen to all deployments** in the bar (reason required; the `rollout.advance` permission is required). A resume request opened earlier is withdrawn on widening.

While a general or product emergency stop is active, a status strip appears at the top of every page.

### What happens in the channels

An emergency stop does not delete existing deployments, it turns them off; if you answer **Yes** on exit, it turns them on again with the same settings. In every channel in scope:

| Channel | On stop | On exit (Yes) |
|---|---|---|
| **SCCM application** | All deployments of the application are disabled: those created by Easy2Patch and manually, install and uninstall. A request to refresh the machine policy is sent to device collections; devices see the change earlier. | Only those this stop turned off are enabled again. A deployment that was already off before the stop stays off. |
| **Intune** | Easy2Patch's filter that "matches no device" is put on the application's assignments (including uninstall assignments). The assignment is not deleted; its old filter is kept ([Intune filter in an emergency stop](#intune-filter-in-an-emergency-stop)). | If the assignment still carries Easy2Patch's filter, the old filter (or no filter) is written back. If you changed the filter in the meantime, it is not touched. |
| **WSUS** (standalone WSUS) | The approvals of the product's updates are set to "Not approved": including manual ones, install and uninstall approvals. Declined and expired updates are not touched. | The approval is given back with the same group, action and deadline. If the deadline has passed, the new deadline is one minute later. If the group was deleted, the approval cannot be given back. If another approval was given in the group in the meantime (for example uninstall), that approval is kept and the old one is not given back. |
| **SCCM update group** (SUP mode) | The deployments of every software update group that contains the product's update are disabled; the other updates in the group stop too. A group deployment that was off before the stop is not touched. | The group deployment is enabled again. If another active stop also turned off the same deployment (for example two products in the same group) or it was left off by exiting with **No**, it stays off until that stop is also lifted (or **Turn kept deployments on now** is clicked). |

* WSUS approvals and update groups are not turned off together: if WSUS is connected to SCCM (SUP mode), update groups are turned off; if standalone, WSUS approvals. In SUP mode, the product stop window shows the names of the groups and the number of other updates in the group; if the groups cannot be read, the stop is still applied.
* If WSUS or the SCCM helper cannot be reached (or the helper address is not defined in standalone WSUS), the update rows stay **Waiting** and are retried in ring advancement turns; if the retry limit is reached, the row becomes **Could not be turned off**. New publishing and sending still stop.
* In SCCM, a deployment that was already off before the stop is not considered suspended; it is not turned on at exit.
* While an **All deployments** stop is active, a product emergency stop is not opened; the window shows the existing stop (all products are already stopped).
* **Deployments that cannot be turned off:** in SCCM, a deployment with the **Available** purpose to a user collection cannot be turned off; it stays on. The exit window lists these with product, collection and deployment ID; check them in the console if needed.
* In the **Ring deployments only** scope, only the deployments of ring runs are turned off; WSUS approvals and update groups are not touched.
* If the channel call fails, the row stays **Failed** and is retried in ring advancement turns.

### Intune filter in an emergency stop

An Intune assignment is not deleted during a stop. Easy2Patch creates an assignment filter that "matches no device" in the tenant and puts this filter on the assignment; the assignment stays visible in Intune but applies to no device. The previous filter of the assignment (if any) is kept and written back on exit. Circuit breaker and unexpected spread stops use the same way. If two stops hold the same assignment together, the second also keeps the previous filter; whichever is lifted last, the previous filter comes back.

* The filter requires the **DeviceManagementConfiguration.ReadWrite.All** permission in the app registration ([Intune connection settings](../ayarlar/baglanti-ayarlari/intune.md)).
* If there is no permission or the filter cannot be read, the assignment is removed the old way; its copy is kept and added back on exit. The stop is still applied; 6527 *Intune assignment could not be disabled with the filter* is written to the event log (once an hour per cause).
* The stop is applied immediately on the server; reaching devices can take up to 8 hours in Intune.

### All deployments

If **All deployments** is selected, in addition to ring runs the following happens to products without rings too:

* **New publishing and deployment stop.** The scheduled publish plan, CVE automatic publishing, **Deploy** and **Publish now** are not performed for stopped products; in operations started with several products and in scheduled jobs the product is skipped and 4531 is written to the event log. A **Publish now**, **Deploy**, resend to targets or approved out-of-policy send started manually for a single product does not start at all: the screen shows a message with the reason and that it can be retried after the emergency stop is exited (code `rollout-emergency-all`).
* **Existing deployments are turned off:** in every licensed channel, as in the [What happens in the channels](#what-happens-in-the-channels) table (SCCM, Intune, WSUS approvals or update groups).
* A send that is running at the time of the stop stops before moving to the next SCCM collection or Intune assignment. Deployments that may have been opened after the stop are found and turned off in every ring advancement turn (in the first 15 minutes, existing objects are scanned again too).
* If SCCM or Intune cannot be reached while turning off, new publishing and deployment still stop. Turning off is retried in the advancement turn; if this also fails, 6526 *Deployment without rings could not be suspended* is written to the event log. In this case check the SCCM or Intune connection.

### Product emergency stop

You can stop a single product with the product row menu or the **Emergency stop** button in the product details. (The `rollout.advance` permission and write permission of the selected channels are required.)

1. Click **Emergency stop** and select the product.
2. Select the **Channels**. The default is all channels of the product. If there is a problem in only one channel, select only that channel; for example, if the version in Intune is problematic, the SCCM deployment continues. If the product is already in an emergency stop in other channels, the window shows in which channels it is stopped and no new stop is opened; to add another channel, first exit that stop.
3. Write the **Reason**; the reason cannot be left empty.
4. Confirm.

For the stopped product, in the selected channels:

* New publishing and deployment stop. The scheduled publish plan, CVE automatic publishing, **Deploy** and **Publish now** skip that product; the skip is written to the event log as 4531 *Send skipped — product in emergency stop*. An operation started manually for only this product does not start at all; a message with the reason appears (code `rollout-emergency-product`; for an unexpected spread stop `rollout-spread-stopped`).
* If the product is in a ring, the first ring of the new version stays **On hold · emergency stop**.
* Existing deployments are turned off as in the [What happens in the channels](#what-happens-in-the-channels) table. If the Updates channel is selected, the WSUS approvals of the product's updates (in SUP mode, the update group deployments) are turned off too.
* Removal operations such as delete, expire and cleanup are allowed.
* The **In emergency stop** badge appears on the product row.

### Manual removal during an emergency stop

To remove a bad version from devices, you can start an **Uninstall** deployment manually while the stop lasts. Scheduled paths (plan, CVE automatic publishing, self-repair) stay off during this time.

For stopped products (all products in a general stop), deployment operations other than **Uninstall** are not performed. The emergency stop is not lifted by itself; see [Exiting the emergency stop](#exiting-the-emergency-stop).

Scope and application:

* In addition to active runs, runs **stopped** by the circuit breaker are also covered: the deployments of the passed rings of a stopped run are turned off too. A ring the breaker suspended is not suspended a second time; when you exit the emergency stop with **Yes**, only the deployments the emergency stop turned off come back, and the breaker's stop waits for its own resume request.
* If the ring advancement turn is updating the same runs at the time of the stop, the system reads the runs again and applies the stop again. If there are still runs that could not be stopped, new targeting still stops, the window warns that some runs could not be stopped yet, the line **Some runs could not be stopped yet** appears in the bar and 6524 *Emergency stop waiting to be applied* is written to the event log. The ring advancement turn (every 5 minutes) stops the remaining runs and turns off their deployments; clicking **Emergency stop** again does the same right away.
* Even if no open run is left (all runs are stopped), the ring advancement turn runs while there is work to do: channel objects that could not be turned off are retried, an approved resume request is applied by itself at the start of the turn, and runs not yet stopped are stopped. If there is no work to do, no turn ticket is opened.
* If a new version is published while the emergency stop is on, the version's run opens but the first ring stays **On hold · emergency stop**: nothing is sent to the channel, the targeting time and minimum wait do not start, and the old version's run is not closed. 4526 *Ring-managed product not deployed* (cause: emergency stop) is written to the event log. When the emergency stop is exited, this first ring is sent by itself ([Exiting the emergency stop](#exiting-the-emergency-stop)); the old version's run then becomes **Superseded**. Details: [Ring deployment › When a run starts](halkalar.md#when-a-run-starts).

## Exiting the emergency stop

You exit an emergency stop (general or product) with one click; a second person's approval is not needed. The permission is the same as for entering: `rollout.advance` and write permission of every channel the stop affects (licensed channels).

1. Click **Exit emergency stop**: in a general emergency stop, in the stop bar; in a product emergency stop, on the product line in the bar, in the product row menu or in the product details.
2. The window shows what this stop turned off with numbers per channel, the new versions on hold and the deployments that could not be turned off. You can exit even if the summary cannot be read.
3. Answer the question **Should I turn the deployments I turned off back on?**:
   * **Yes, turn them back on:** only what this stop turned off is turned on; what was off before the stop is not touched. Ring runs continue where they left off.
   * **No, keep them off:** the deployments stay off and their records are kept. Ring runs stay **Stopped** and are not measured; rings whose deployment could not be turned off stay stopped too. The resume of another stop does not open these rings and deployments.
4. Write the **Reason**; it cannot be left empty. Click **Exit**. The reason is recorded in the decision record and audit record; 8523 *Emergency stop exited* is written to the event log.

In both answers, new publishing and sending are allowed again. If there is an open resume request (waiting or approved), it is withdrawn. Circuit breaker / unexpected spread resumes approved and postponed while the general emergency stop lasted are applied on exit. If there are deployments that cannot be turned on, the notification says the number; the system retries in ring advancement turns. An **All deployments** stop is lifted with a single exit: ring runs and products without rings come back at the same time. If the part without rings cannot be completed at that moment, the notification gives a yellow warning; the system completes it in the next ring advancement turn. If there is a deployment still being turned off during exit, once off it is handled according to your answer: if **Yes**, it is turned on in the next turn; if **No**, it is added to those kept off.

**Turn kept deployments on now:** stops exited with **No** are listed in the stop bar under **Kept off** even though the stop is lifted (the stop, number of deployments off, number of stopped ring runs, who exited and when). When you click **Turn kept deployments on now** and write a reason, the deployments turn on and the ring runs continue where they left off. The permission is the same as for exit.

**New versions on hold:** the first ring of a version published while the emergency stop was on is sent in the ring advancement turn after exit (within 5 minutes) with normal rules: the ring opening window, approval and impact protection apply. This is the same for **Yes** and **No**. The note "The first ring was sent after the emergency stop was exited (new version that was on hold)." appears on the job ticket.

**Product removed from a ring:** the turned-off deployments of a product removed from the ring while the stop was on are not deleted, they stay off; they are not turned on at exit either, because the product is no longer in a ring. Turn them on manually from the console if needed.

Circuit breaker and unexpected spread stops are not lifted this way; the approved flow in the [Resuming](#resuming) section is required.

## Resuming

Lifting a circuit breaker or unexpected spread stop is an approved flow:

1. In the stop bar or on the stopped run on the **Runs** tab, click **Request resume** and write a note if you want. The request goes to the **Pending approvals** page. (The `rollout.advance` permission and write permission of the request's channel are required.)
2. An authorized user approves the request. The person who opened the request cannot approve their own request ([Approval flow](../ayarlar/yonetim/onay-akisi.md)).
3. Once the request is approved, **Apply resume** appears in the bar; clicking it brings the suspended deployments back. If you do not click it, the approved request is applied by itself in the next ring advancement turn (within 5 minutes). Approval is single-use.

No resume request is opened for an emergency stop; [Exiting the emergency stop](#exiting-the-emergency-stop) is used. If an emergency stop resume request opened earlier is awaiting approval, its link stays in the bar, and if approved, **Apply resume** stays visible. Such a request is withdrawn by the system if the scope is widened to **All deployments**; **Pending approvals** shows the cancel reason *the stop was widened to all deployments* and if the old request is attempted to be applied, it is rejected with the code `emergency_escalated`.

While there is a pending request, the **Resume awaiting approval** link appears in the bar. After an approved resume, the breaker does not reopen on the same data; it reopens only if the number of failed or no return devices increases.

**If there are several stops on the same run** (for example circuit breaker and emergency stop):

* While the emergency stop is on, no resume turns the channel deployment of a ring run back on. The approved resume of the circuit breaker (or of unexpected spread in a ring run) is not applied during this time; **Apply resume** shows the message "The emergency stop is active; this resume is applied automatically when the emergency stop is lifted.". When you exit the emergency stop, pending approved resumes are applied at the same time; if one cannot be applied at that moment, the exit still holds, a yellow warning appears on screen instead of the green success, and the remaining resume is retried in the next ring advancement turn. If only a ring-scoped emergency stop is on, the resume of an unexpected spread stop on a send outside a run (or on a product without rings left from earlier versions) is applied even during the emergency stop. If **All deployments** or that product's emergency stop is active, this resume waits until the stop is lifted.
* A deployment that cannot be brought back (the channel gave a temporary error) is retried in every turn; but it is not brought back while the emergency stop lasts, while another active stop holds the ring or while the same deployment is suspended for another stop — it waits and comes back when the stop is lifted.
* **Stop of a closing run:** when a new version supersedes a stopped run (publish or ring advancement turn), the run's circuit breaker / unexpected spread stop closes as **Superseded** (if it cannot be closed — for example the decision record could not be written — the note "the old run's stop could not be closed" is added to the job ticket and the stop stays in the bar; it closes when a resume request is approved, and the suspended deployment of the superseded ring is not brought back); when the product is removed from the ring, it closes as **Cancelled** and an approved but not applied resume request is withdrawn. A closed stop does not appear in the bar. The deployments of a run removed from a ring are not turned on again by any resume or exit (circuit breaker, emergency stop, restore retry); a resume request cannot be opened for the stop of this run (code `resume_run_closed`). The turned-off deployments of the run are not deleted, they stay off; turn them on manually from the console if needed. Deployments that an active stop could not yet turn off at the time of removal are turned off too. In the suspension line of the stop bar, these deployments are shown separately as "N removed from the ring (deployment kept off)". If the product is taken into a ring again, the new run opens a new deployment in the rings with their own settings; the old deployment is not turned on with its old settings ([Rings](halkalar.md)). The number of requests withdrawn on removal from a ring (decision record and event 2535) includes pending and approved but not applied resume requests together.
* When one stop is resumed, a ring held by another active stop stays **Stopped** and its deployment stays suspended; that ring returns to its previous state when the stop holding it is lifted, and its deployment comes back. The run becomes **Active** again when it has no active stop left. The order in which stops were opened and lifted does not change the result: when the last stop is lifted, the run continues to progress.

## Alerts and records

There are three ready-made alert rules, enabled from the **Settings › Alerts** library; all three notify immediately:

| Rule | When |
|---|---|
| **Ring stopped** | The circuit breaker opened |
| **Unexpected spread** | The real number of new installations exceeded the expected margin |
| **Emergency stop** | An emergency stop was applied |

The general emergency stop event 8521 and product emergency stop event 8522 are written as Critical; exiting the emergency stop and turning on those kept off are recorded with 8523, skipped sends with 4531, deployments without rings that could not be suspended with 6526, and Intune assignments that could not be disabled with the filter with 6527 ([Event catalog](../kayitlar/olay-katalogu.md)).

If an emergency stop cannot be applied to some runs immediately, 6524 *Emergency stop waiting to be applied* is written to the event log (if Syslog / SIEM forwarding is on, it goes there too); the line in the stop bar disappears when the advancement turn stops the remaining runs. If the runs could not be read from the database, the message says that the number of ring runs not yet stopped could not be read, instead of a number; check the database connection.

If one of the steps at the start of a ring advancement turn (applying the emergency stop, retrying suspend / restore, approved resumes) fails, the others still run; the error of each step is written separately to the job ticket message (`stop_service_failed:<step>: <error>`).

Every stop, resume and decision can be filtered on the **Logs** page with the **Ring rollout** category and the **Approval request** / **Ring rollout** target types.

## Permissions

| Action | Permission |
|---|---|
| See the stop state | `rollout.view` |
| Emergency stop (general or product), exiting an emergency stop, turning on those kept off | `rollout.advance` and write permission of every channel the stop affects (selected channels in a product stop) |
| Resume request for circuit breaker / unexpected spread, applying the resume | `rollout.advance` and write permission of the request's channel |
| Approving a resume request | `approvals.decide` and write permission of every channel the stop affects |
| Turning off an Intune assignment with the filter | `DeviceManagementConfiguration.ReadWrite.All` in the app registration ([Intune connection settings](../ayarlar/baglanti-ayarlari/intune.md)) |

For support, write to support@easy2patch.com; you can find the documentation at docs.easy2patch.com.
