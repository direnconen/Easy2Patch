# Ring deployment

[Türkçe](../../docs/yazilim-yonetimi/halkalar.md)

The **Software Management › Ring rollout** page deploys a product's new versions first to a small group of devices and then, depending on the measured result, to the next groups, instead of sending them to all devices at once. Each group is called a **ring**. A ring opens only when the result of the previous ring meets the advance conditions; if the failure rate exceeds the threshold, the **circuit breaker** stops the deployment ([Circuit breaker and stopping](devre-kesici.md)).

Ring deployment is turned on per product. Publishing of products that are not in rings does not change.

By default an emergency stop stops only ring runs. To stop products without rings too, choose **All deployments** in the emergency stop window or stop a single product; for the details and the one-click exit, see [Circuit breaker and stopping › Emergency stop](devre-kesici.md#emergency-stop).

## Channel support

| Channel | Ring target | Measurement source | Status |
|---|---|---|---|
| **Applications (SCCM)** | Device collection | SCCM deployment status | Available (Advanced, Enterprise, Demo license) |
| **Intune** (Applications and Updates) | Entra ID group (include and exclude) and assignment filter | Intune device and application installation report | Available (Enterprise, Demo license) |
| **Updates (WSUS)** | WSUS computer group | WSUS update status | In a later version |
| **SCCM software update** | Device collection | SCCM update compliance | In a later version |

A ring set can be defined on the WSUS channel; products cannot be put into WSUS rings.

## Page

The channel selector at the top of the page shows only the channels your license includes and you have permission to view. Below it are the **stop bar** and three tabs:

| Tab | What you do |
|---|---|
| **Ring sets** | Create and edit ring sets: rings, targets, advance conditions, installation windows, preview and checks. The **Windows** button manages named windows. |
| **Product assignments** | Put a product into a ring set and take it out, delivery form, product-specific settings. |
| **Runs** | Progress of each version through the rings, gate and breaker tables, manual advance. |

Advances that need approval and resume requests are collected on the **Pending approvals** page ([Approval workflow](../ayarlar/yonetim/onay-akisi.md)).

## Ring set

A ring set defines the rings of a channel and the advance rules. A set belongs to one channel; a set can be assigned to more than one product.

* **Number of rings:** at least 3, at most 8. The default template has three rings, **Canary / Pilot / Prod**; **Create from template** saves this template, and you choose the targets later. **Add ring** adds a new ring before the last ring (Prod).
* **Target:** every ring must have at least one included target (collection, Entra group, computer group); a set with a ring without a target cannot be assigned to a product. The first ring cannot cover all devices; if it has fewer than 5 devices, the preview warns but saving is not blocked. Targets close to all devices can be used only in the last ring: a target whose name or built-in ID means "all devices" (for example SCCM "All Systems", Intune "All devices") cannot be saved outside the last ring and appears as an **error** in the preview; a target that counts as broad only by its size (in SCCM, half of the fleet or more) does not block saving and appears as a **warning** in the preview.
* **Circuit breaker:** in each ring, the failure rate, failed device count and non-returning device criteria can be turned on and off separately with check boxes (all three are on by default); for the failure rate, choose the **Fixed rate** or **Automatic tolerance by device count** mode. The card shows the summary "In this ring the breaker opens at the Nth failed device" with the device count in the preview. Details: [Circuit breaker and stopping](devre-kesici.md#circuit-breaker).
* **Advance mode:** **Automatic** (the next ring opens by itself when the conditions are met), **Approved** (when the conditions are met, an approval request is opened and the next ring opens when it is approved) or **Manual** (when the conditions are met, the administrator clicks **Advance to next ring**). In the template, Canary and Pilot are automatic and Prod is approved.
* **Ring opening window:** the hours in which the set can open a new ring. The default is **Always**. Its relation to the SCCM maintenance window: [Maintenance window and installation time](bakim-penceresi-ve-kurulum-zamani.md).
* **Approver role** and **notifications** (gate passed, awaiting approval, circuit breaker opened, maximum wait elapsed; e-mail, Teams, in-app).

The **Checks** panel under the set shows the device count per ring, overlap between rings, direct deployment targets that are in no ring, broad targets, the small-fleet warning (below 100 devices, Canary and Pilot are weak), how well the pilot rings represent the fleet and SCCM maintenance window notes. If you have report permission, the device counts are links that open the related report. A device that is in more than one ring is counted only in its earliest ring; for targeting, see [Overlap between rings and automatic exclusion](halka-cakismasi.md).

The following warnings also appear in the Checks panel (none of them blocks saving): **The circuit breaker is off in this ring.** (all three breaker criteria are off); the success threshold is of the device count type and less than 5% of the devices counted in the ring (for example "at least 1 successful device" in a 500-device Pilot — at least 25 is recommended; the advance condition does not change, and it is also shown on the ring card); while the fleet has 100 devices or more, **Reporting applicable devices** or a success threshold of the device count type is below the recommended 5. The device count of an Intune ring is calculated with the run-time rule: members of the included groups, minus members of the excluded groups; then devices that do not match the **include** assignment filter and devices that match the **exclude** filter are removed. The group's own member count is shown on the target row; "the first ring has fewer than 5 devices", small fleet, overlap and representativeness are evaluated with the filtered ring count. If the membership of a filter cannot be read, that filter is not applied to the count.

Source of the counts: in SCCM the current members of the collection (`v_FullCollectionMembership`, device ID ResourceID; the same data as the member count in the collection picker), in WSUS the members of the computer group (SUSDB, computer ID), in Intune the managed devices of the Entra group members (matched by Entra device ID or primary user; an empty or zero ID is not counted as a match key). If the same device is in two targets, it is counted once in the "unique" count. If membership rows are read but the device ID cannot be resolved, **Could not be read** is shown instead of a count. The member count in the picker is SCCM's collection member count; the preview does not count unknown computer records ("x64 Unknown Computer" and similar, which are not devices). If there is another difference, the collection evaluation may have just changed (the preview keeps membership cached for 2 minutes); refresh with **Preview**.

### Advance conditions and defaults

For the next ring to open, all of the following must be met in the ring. The values can be changed per ring; you cannot go below the lower limits.

| Condition | Default | Lower limit |
|---|---|---|
| **Success rate** (successful / applicable targets in the calculation) | At least 90% in all rings | 80% (below this is not saved; between 80% and 90% is saved with a warning) |
| **Reporting coverage** | At least 80% | 80% |
| **Reporting applicable devices** | At least 5 | 1 |
| **Data age** | SCCM at most 30 min, Intune at most 120 min, WSUS at most 24 h | Channel default |
| **Minimum wait** | SCCM 24 h, Intune and WSUS 48 h | 1 hour; at most 28 days |
| **Circuit breaker not opened** (ring not stopped) | — | — |

The success threshold can be given as a percentage or as a count of successful devices. If the percentage is below 90%, the ring card and the **Checks** panel show a warning; the values in existing sets do not change by themselves. Devices left out of the calculation (not seen, or removed by hand) are not counted in the success and reporting denominators; for details and the 30% approval ceiling: [Excluded devices](../ayarlar/dagitim-ayarlari/halkali-yayin.md#excluded-devices). If the conditions are not met, the ring waits until the **maximum wait** elapses (SCCM 7, Intune 14, WSUS 28 days); when it elapses, the ring stays **On hold** and a notification is sent.

Thresholds given as a device count (**successful device count** and **Reporting applicable devices**) cannot exceed the number of **applicable** target devices of the ring (targeted − not applicable): the effective threshold is the smaller of the configured threshold and the applicable device count (for example, in a 1-device ring, "at least 5" is evaluated as 1; in an **Update only** ring where the product is installed on only 3 of 20 devices, it is evaluated as 3). If the product cannot apply to any device in the ring (all are "not applicable", or the ring is empty), the success, reporting and device count conditions are not required: if the data is fresh and the circuit breaker has not opened, the ring passes when the **minimum wait** elapses with the note "no applicable device" (a note in the gate table; in the decision record the reason, and in event 2521: "no applicable device" if the ring has devices, "no device in the ring" if no device was targeted in the ring). In approved and manual rings, approval or a trigger is still needed.

Rates are compared without rounding: 94.99% success does not meet a 95% condition (even if the screen shows 95.0% with one decimal); 79.95% coverage does not meet 80%.

Without data the gate is not passed: a ring whose measurement cannot be taken is not considered to have "met the condition". Even if the channel data cannot be read, the maximum wait is checked: when it elapses, the ring goes **On hold**, a notification is sent and event 4520 writes the reason as "the ring result could not be read from the channel"; when the data can be read again and the conditions are met, the ring passes.

The ring measurement takes the **membership snapshot** at targeting time as the denominator (collection / group members). If membership cannot be read (the SCCM database or Entra could not be read), the ring does not start measuring, stays **Targeted** and the gate table shows **No data**; the snapshot is tried again on every turn, and measurement starts when it is read. This way the few devices that report at the first read do not freeze the denominator. If the maximum wait elapses during this time, the ring goes **On hold** (event 4520: "ring membership could not be read"). A device is counted only in its earliest ring: a device in the snapshot (row) of the previous ring stays in that ring; a device added to the previous ring's collection **after** the previous ring's snapshot is counted in this ring (in SCCM, its result is read from the previous ring's deployment).

If the send of the next ring fails (a channel error; in an SCCM ring with several collections, one of the collections could not be sent to), the ring does not start measuring and stays **Targeted**; the ring advance turn first reads the deployments that exist in the channel and sends again to the missing collection (in Intune, the assignment). The resend follows a schedule: once after 5 minutes, 15 minutes, 1 hour, 4 hours and 12 hours. The schedule is counted from the latest "restart" moment: the opening of the ring, the moment the emergency stop (or the run's stop) is resumed, the moment the same version is published again, or the moment a collection's "skipped" mark is removed (whichever is latest). If the resume time cannot be read in that turn (a temporary database error), the retry allowance is not considered used up; the next turn evaluates it again. The deadline of a send made after the ring has opened (scheduled retry, send when the mark is removed, send by the turn after a republish) does not stay in the past: it is the later of the ring's first deadline and "now + the ring's deadline offset" (aligned to the installation window); because the devices of the collection receive the deployment for the first time, the time given to the user starts again. The same rule applies to the publish's own send: a new deployment opened to a missing collection (in Intune, an unassigned group) in a republish of the same version, and a new deployment opened in place of the old suspended deployment. The deadline of a collection that already has a deployment (an assigned group) does not change: **Resend (overwrite)** does not touch the existing deployments of a ring-managed product; in Intune the turn's send to a missing group does not touch the deadline of the assigned group either. If there is no deadline to keep, the rule for a new deployment applies: in SCCM, if an available deployment is becoming required or a required deployment has no deadline; in Intune, if the purpose of the assignment changes. A required assignment without a deadline stays as it is in Intune (Intune installs this assignment as soon as possible). If a one-time deadline was chosen in the window, it is written. If the send is still not complete 24 hours after this moment, the retry allowance ends: the ring goes **On hold** immediately (badge "Send incomplete · no retries left"; in the decision record the rule "The ring send could not be completed within the retry allowance"), it is not retried and an event is written once (SCCM: 5201 "the ring send to this collection could not be completed up to the retry limit", Intune: 4526). The ring does not pass by itself; it is not measured until the send is complete. A ring that is on hold for another reason within 24 hours (for example the maximum wait elapsed) continues to be retried on schedule. A note per ring is shown on the job ticket, in the interface language: the send could not be completed in this turn, the next attempt is scheduled, the retry allowance is used up, or the Intune target cannot be written.

**What to do when the retry allowance is used up:** remove the reason that blocks the send (the collection, the permission of the SCCM account, the Intune group or assignment filter), then **republish the same version** (**Publish** or **Deploy**). The same version does not open a new run; the run continues; the publish sends to the open rings (including the one on hold) and the schedule starts again. When the send is complete, the ring returns to **Measuring** and passes when the conditions are met. Scheduled publishing, CVE automatic publishing and the ring advance turn's own send do not restart the schedule. A change made to the ring set does not affect the open run (the run continues with the copy from when it was opened); for this reason, in Intune, a ring with several assignment filters is not resent in this run, and the filter fix applies from new runs. In this case manual advance is rejected with the message "no retries left; fix it and republish the same version".

In SCCM, if a collection of the ring has an **uninstall** deployment of the same application, that deployment is removed when the ring opens and the install deployment is sent (1203 in **Logs**); the collection is measured like the others. In Intune, if an uninstall assignment of the same application exists on the ring's included group, it is replaced with the install assignment (1203). The "skipped" rule below is for collections that were skipped because of an uninstall deployment in runs opened before this version. Such a collection is counted as "sent · skipped": it is not sent again and the ring is measured with the remaining collections. Devices that are only in the skipped collection are counted as not targeted; they are not in the ring's denominator (the gate, the circuit breaker, the decision record and the counts on screen). A device that is also in a collection that was sent stays in the denominator. If all collections that are members of the ring are skipped (for example one of the collections is empty and the other was skipped), the ring is not measured and does not pass as "no device in the ring"; the job ticket shows the note "there is an uninstall deployment in the collections", manual advance is rejected for the same reason, and when the maximum wait elapses the ring goes **On hold** (event 4520: "there is an uninstall deployment in the collections, not sent; remove the uninstall deployment in the collection"). What to do: send the product as **Install** with **Publish now** (the uninstall deployment is replaced; the turn finds the install deployment and the mark is removed), remove the uninstall deployment in the collection, or change the ring target (a target change applies from new runs). If no collection has members, the ring is evaluated as an empty ring. If membership cannot be read, the ring is not measured in that turn.

The mark is not permanent; the ring advance turn reads it again from the SCCM database on every turn (read only):

* If you opened the install deployment (for example the send in the **Publish now** window replaced the uninstall deployment), the turn finds the install deployment and records its ID. The mark is removed, the devices of the collection return to the denominator and their results are measured. If there is another collection the ring's send is missing, its retry schedule starts over from this moment.
* If you deleted the uninstall deployment in SCCM and there is no install deployment either, the mark is removed. The collection returns to those to be sent. The moment the mark is removed is a restart moment: the retry schedule starts over (first attempt after 5 minutes) and the ring does not fall into "retry allowance used up" in the same turn; no republish is needed.
* If the uninstall deployment is still active, the mark stays; event 3206 is not written again.
* If the SCCM database cannot be read, nothing changes. When the ring membership cannot be read, the mark is not removed in that turn either; the next turn tries again.

## Runs and version flow

A **run** is the journey of one version of a product through the ring set. Ring states: **Waiting**, **Targeted**, **Measuring**, **Passed**, **Stopped**, **On hold**, **Superseded**.

* When a new version arrives, ring k takes the **newest** version that has met the advance conditions in ring k−1.
* An intermediate ring whose measurement is running makes the new version wait; when the current version passes or stops, it takes the newest of the waiting ones, and the versions in between are skipped.
* The last ring takes a verified new version right away; the last-ring run of the previous version closes as **Superseded**.
* The circuit breaker stops only the run of that version; the verified version ahead of it keeps advancing.
* When a product is put into rings, no new run is opened for the published version; the ring starts with the next version or with **Deploy** (see [When a run starts](#when-a-run-starts)).
* In a ring-managed product, a new version, a customization change, a detection or script change, re-signing and republishing all go through the rings the same way.
* **Second approval in the first ring** (only while **Approval policy › Require approval when an impact threshold is exceeded** is on; it is off by default, and while it is off exceeding the threshold only writes an information event, the first ring is not held, and sending and advancing continue automatically — [Approval workflow](../ayarlar/yonetim/onay-akisi.md#approval-when-an-impact-threshold-is-exceeded)): if the send of the first ring exceeds the impact threshold (or the impact cannot be calculated), nothing is sent; the ring stays **On hold**, the timeline shows the **Awaiting approval** badge and the ring detail shows **Delivery is awaiting approval.** and the **Pending approvals** link. During this time nothing is measured and the wait does not start. The badge shows the current state of the request: **Awaiting approval**, **Approved · sending**, **Approval rejected**, **Approval expired**, **Approval withdrawn**; the **Pending approvals** link opens the request selected. When the request is approved, the ring advance turn (within a few minutes) sends with the approved plan; the ring becomes **Targeted** and the wait is counted from the send time (no publish / **Deploy** is waited for). If impact approval is turned off in the approval policy, the pending request is withdrawn right away and the turn sends the ring without approval. If the request is rejected, the ring waits with **Approval rejected**; the request is not reopened by itself — **Request approval again** (run detail) or a new version is needed. **Request approval again** is also shown for a request that expired or was withdrawn. When a new version takes the first ring, the run becomes **Superseded** and its pending request is withdrawn. In later rings in the same situation the ring does not open (it stays **Waiting**), but the timeline, the ring detail and the product panel show the state of the request (**Awaiting approval** …) and the Approvals link even if the advance mode is **Automatic**; the request on the Approvals page carries the run and the ring (for example "Pilot"). The same text and link are also shown on the Software page: the ring cell of the product row and the **Rings** section of the detail drawer write the ring whose opening went to impact approval not as **Waiting** but with the state of the request (**Awaiting approval**, **Approval rejected** …); an emergency stop hold is shown as **Emergency stop** on every screen. In the decision record the rule appears as `impact-approval-pending`.
* **If the set changes while a run is in progress:** the run continues with the copy of the ring definition at the time it was opened — the rings, their order and names, targets (collection, included / excluded group, filter), advance mode, advance and breaker thresholds, the ring's deployment settings, which installation and opening window will be used, the approver role. The window itself is not copied: if the hours of a window are changed on the **Windows** screen, open runs also use the new hours from that moment. Editing the set (adding or deleting a ring, changing the order, changing a target or threshold) and moving the product to another set affect only the **run of the new version**. Examples: a broad ring moved up in order does not open before the previous ring in the run's own order has passed; a target added later to an open ring is not sent in this run; a deleted ring is measured and passes in the run with its copy; a ring added at the end does not join the open run, and the run becomes **Completed** when its own last ring passes. A **completed** run keeps using its copy too: scheduled self-repair and the publish of a verified version go to the targets in the copy of the completed run whose deployment remains in the channel; a target added to the set gets the product with the new version; self-repair keeps sending to a target removed from the set until the new version's run takes that ring (a deployment removed by hand in the channel may be recreated during this time). Saving is not blocked; the ring set editor says "This set is used by N runs (open + completed); changes apply from the next", and when another set is chosen on the product panel it says "N runs of this product continue with the old set (open + completed); the new set applies from the new version". N is the number of active, stopped and completed runs whose deployment remains in the channel (a completed run is not counted once the new version takes the ring and the old version's deployment is removed). The ring names, order, advance mode, gate and circuit breaker thresholds in the run detail come from the run's copy (not from the product's current setting); the "Ring x/y" number on the product panel is the ring count of the run. A run opened before this feature is copied from the current state of its own set in the first turn of the ring advance job (or at its first send) — only the rings of the run are taken; the rule `ring-set-copy-backfill` appears in the decision record. Since the definition of a ring deleted from the set until then no longer exists, this ring is not processed and the job ticket writes the note `ring_missing_from_copy:<ring>`; to close such a run, take the product out of rings or wait for the new version. For an old stopped run for which no copy can be made (the product was taken out of rings or the set the run was opened from was deleted), a decision record is written once with the rule `ring-set-copy-unavailable` and the job ticket shows `ring_set_copy_unavailable:<version>`; this run alone no longer makes a turn ticket be opened.
* A first ring that appears as **Measuring** although its send went to approval in the previous version becomes **On hold** in the next turn of the ring advance job if no deployment is found in the channel and the related approval request is pending (this hold is not done while impact approval is off). If a deployment is found in the channel, the ring becomes **Targeted** and measurement continues.

### Runs tab

The list on the left shows the product, version, state and opening time. **Status** filter:

* **Open runs** (default): runs in the **In progress** and **Stopped** states.
* **History**: closed runs — **Completed**, **Superseded**, **Cancelled** (including the run of a product taken out of rings). A closed run is not deleted; it stays here for audit and history.
* **All states** or a single state.

The number of runs is written next to each option. The selection is carried in the address bar (`?tab=runs&status=history`); `status` is not written for the default filter. The list is read again when the tab opens and when you return to it; in a filter that shows open runs it is refreshed every 30 seconds (not refreshed while the browser tab is in the background). When **Start ring now** or a publish (even if the window is closed and it continues in the background) finishes, the counts of Runs, Product assignments and Approvals are updated without refreshing the page. A run opened with a link (`?run=`) that is not in the list (for example outside the filter) is read directly and its detail is shown.

In the detail of a closed run, a closing line is written before the rings: reason · time · who closed it, for example "Run cancelled — product removed from ring · 05.11.2026 14:10 · CONTOSO\ayse". For a run closed by a scheduled turn, the closer is **System**. The "not opened yet" message is not shown for the unmeasured rings of a closed run.

When a run is selected:

* **Ring timeline:** the state and targeting time of each ring.
* **Counts of the selected ring:** targeted, reporting, successful, in progress, failed, not applicable, unverified, offline and non-returning device counts, and the success, reporting coverage, failure and non-returning rates. The counts are the result of the last measurement; the time and age of the measurement are written in the ring header.
* The **Condition to advance to the next ring** table: criterion, measured value, threshold and result (**Met**, **Waiting**, **No data**).
* The **Circuit breaker** table: failure rate, failed devices and non-returning rate; reaching the threshold opens the breaker. The denominator of the rates is the applicable devices of the ring. A criterion that is off in the ring shows **Off**; in automatic tolerance mode the failure row compares the failed devices with the allowance.
* If the server's gate result says "waiting for retry" (in SCCM, a reinstall notification was sent to devices that failed temporarily and the result is awaited), the gate table shows the row **Waiting for retry**; even if the criteria hold, the ring does not pass during this time, and **Advance to next ring** is rejected.
* In past (Passed) rings, device count thresholds are shown with the effective value: the smaller of the configured threshold and the applicable devices of the ring (for example in a 3-device ring, the "at least 5" threshold as 3).
* While the run or ring is **Stopped**, nothing is measured; the results of rows that do not hold in the gate table say **Stopped** instead of **Waiting** (the data age grows during this time).
* The decision number of the gate decision.

The device results of a ring (device list and CSV) are deleted 180 days after the last measurement by the **Retention cleanup** job; the results of an open run (in progress or stopped — a run waiting to be resumed is not measured) and of a monitored send are not deleted until the run closes. On a shared device, if Intune returns more than one row per user for the same device, the best state of the device is taken (installed > in progress > error > unknown > not applicable; the same as SCCM); in SCCM, if a device has more than one error record, the code of the newest deployment is shown.

The **Advance to next ring** button is shown only in a ring whose advance mode is **Manual** or **Approved** and whose conditions are met, if you have the `rollout.advance` permission and write permission on the channel. The button checks the conditions again with a fresh measurement and writes this measurement into the ring's counts (the counts on screen are the same as those of the decision); if the conditions do not hold, the criteria that do not hold are listed with their values and thresholds. If a fresh measurement cannot be taken (the channel or ring membership could not be read) or the ring's send has not been completed yet, it says not "the conditions do not hold" but "The current measurement of the ring could not be taken" (code `measurement_failed`); try again in a moment. In an approved ring, the button opens an approval request and shows the **Pending approvals** link. The owner of the request is always System (the person who clicked the button is recorded only as the trigger); details: [Approval workflow](../ayarlar/yonetim/onay-akisi.md). If the ring advance fails, the notification shows the message, code and request ID together (for example "(code: rollout_unavailable · ID: …)").

Each turn of the ring advance job can appear as a ring turn ticket on the **Logs › Publish** tab. The ticket contains the products assigned to ring sets: those with an open ring and those sent within the last 14 days that are monitored for unexpected spread. The send of a product that is not in rings is not monitored and so does not enter the turn (it enters only if there is stop work such as the resume of a suspended deployment); if you want a product to be checked, assign it to a ring set. To read the ticket, see [How to read a ring turn ticket](../kayitlar/yayin-kayitlari.md#how-to-read-a-ring-turn-ticket).

### Data delay

The status data of the channels is not instantaneous:

* The **Intune** installation report is read at most every 30 minutes.
* **SCCM** status depends on the state message and evaluation cycle of the clients; the effect of a deployment is not seen on devices right away.
* The measurement job runs every 5 minutes.

For this reason the data time of each ring is shown, and if the data age threshold is exceeded the gate is not passed. A stop is applied on the server right away; it may take time to reach the devices (in Intune at most 8 hours).

## Putting a product into rings

On the **Product assignments** tab, choose the product from the list on the left (in Intune, Applications and Updates are separate lists).

1. Choose a **Ring set**. Sets that have a ring without a target cannot be chosen.
2. Choose the **delivery form** (Applications (SCCM) only).
3. Click **Assign to rings**.

The **Assign to rings** window on the Software page first asks for the ring set (in SCCM, the delivery form). If the product has no **direct target** to move into rings (an SCCM deployment / Intune assignment made directly to the product, outside rings), the second step does not open: the product is put into rings, the notification "Put in rings: <product> — <set>" appears and the window closes. If there are direct targets, in the second step you choose **Move into ring** (the ring is chosen), **Close** or **Leave** for each target and apply them all at once with **Apply**.

If the publish mode of the product changes when it is put into rings, the **Change mode and assign to rings** button appears and a confirmation window lists what the changes are. The approving person and time are recorded.

| Channel | What changes in the mode |
|---|---|
| SCCM | **Retire + new** is used instead of superseding the application; the deployments of the old version are not copied to the new version; the new version is deployed only to ring targets. |
| Intune | Instead of superseding the application, each version is created as a separate application; versions live side by side. |
| All channels | If the number of versions kept is below **number of rings + 1**, it is raised to this value. A version used in a ring is not deleted until all rings have passed. |

### Removing from rings

In the right panel, click **Remove from rings** and confirm the short confirmation message. The product returns to publishing without rings, and:

* The product's **open** ring run (active or **stopped**) closes; on the Runs tab its state becomes **Cancelled — removed from ring**, its open rings appear as **Cancelled** (past rings stay as they are). The line "Run cancelled — removed from rings" (with the deployments to be deleted in the inputs) is written to the run's decision history, event 2535 *Ring run cancelled* (with the number of deployments to be deleted; it also goes to Syslog / SIEM if forwarding is on) to the event log, and the ring assignment change (with the number of cancelled runs and withdrawn requests) to the audit record.
* The **pending** approval requests linked to that run (impact approval of the first and later rings, ring advance approval, circuit breaker resume request) are withdrawn by the system; on the Approvals page the request becomes **Cancelled**, reason "product removed from ring". The **approved but not yet applied** resume request of a stopped run is withdrawn too. Other decided requests and requests not linked to the run (for example an out-of-rule send outside rings) do not change.
* The circuit breaker / unexpected spread stop of a stopped run closes with **Cancelled** (it does not stay in the stop bar). A resume request cannot be opened for this run; no resume or exit — circuit breaker resume, emergency stop exit, restore retry — reopens the run's deployments.
* **Deployments within the scope of a stop are not deleted; they stay closed.** The closed deployments of the run (disabled in SCCM, with a "matches no device" filter in Intune), and the deployments that an active stop at the time of removal — emergency stop, the run's circuit breaker or unexpected spread stop — needed to close but had not yet been able to, are left closed. Because the product is no longer in rings, these are not opened in any resume or emergency stop exit; if needed, they are opened or deleted by hand from the SCCM console or Intune. Applications and task sequences do not change. An Intune assignment removed the old way (without the filter permission) is not added back. On the suspension row of the stop bar these deployments appear as "N removed from ring (deployment stayed closed)". Records that were waiting to be deleted before this version are not deleted either; they stay closed.
* **Deployments outside the scope of a stop are not touched:** deployments of a non-stopped (active) run and of a resumed stop — in SCCM / Intune / WSUS — stay in place; if they need to be removed, manage them from the channel's own screen. If another open ring run has recorded the same deployment, or another active stop holds it, that deployment is not deleted either.
* **If deletion fails in SCCM** (SCCM or the helper could not be reached), the deployment stays "to be deleted" and the ring advance turn tries again — not on every turn but at increasing intervals: after 5 minutes, 15 minutes, 1 hour, 4 hours and 12 hours (at most 6 attempts; the last one about 17 hours after the first). If the deployment no longer exists in SCCM (for example deleted by hand), it is not counted as an error; it is counted as deleted. If the last attempt fails too, no more attempts are made and 6525 *Deployment of the removed product was not deleted* is written once to the event log (product, ring, collection, deployment ID; what to do: delete the deployment by hand in the SCCM console). A deployment without a recorded deployment ID or application record is reported with the same event without being tried. In **Intune**, removing the assignment is attempted only at the time of removal and is not retried later (so that an assignment made again to the same group in the meantime is not deleted); if it cannot be removed, 6525 says "check the assignment of the ring group in the Intune admin center and remove it if necessary". In the suspension summary of the stop bar these deployments are counted separately as "removed from ring (deleted or being deleted)", and those that could not be deleted as "could not be deleted".
* The run leaves the default (**Open runs**) list of the Runs tab and stays in the **History** filter.
* The product leaves the **Products in rings** list; the panel shows **No rings** and the Ring set field is empty. It can be put in again with **Assign to rings** (if a mode change confirmation is needed, it is asked again). The current version of a product put in again starts from the first ring in a new run with **Start ring now** or **Deploy**; if a new version arrives, it starts with that version. Because the old deployments within the scope of a stop are deleted, the new run opens new deployments to the rings in the usual way with its own ring settings (purpose, deadline, user notification, maintenance window, restart); the old deployment is not opened with its old settings. If the deletion is not finished yet, an install send to the same application — the ring send of the new run, the first ring arriving with a publish, or a **Deploy** without rings — first tries to delete this deployment (if it has never been tried, or the back-off time of the last failed attempt has passed; the send frequency does not use up the retry allowance); if it is deleted, a new deployment is opened to the collection. If it still cannot be deleted, the collection counts as "already deployed" by SCCM's rule and the new run may record this (disabled) deployment; once it has recorded it, Easy2Patch no longer deletes it (it belongs to another run): the pending deletion closes and 6525 is written once to the event log — check that the deployment is enabled in SCCM; if it is disabled, delete it and republish the same version. Deployments that stay active while removing from rings (outside the stop scope) are on the same application object, so they belong to the new run; old version cleanup does not remove them. When the new version takes a ring, these deployments in that ring are removed once.

The runs of products removed from rings in 4.2.0.1366 and earlier whose run stayed active are cancelled the same way by themselves in the scheduled ring advance turn (rollout-advance); if you do not want to wait, you can click the **Remove from rings** button on the panel again (it is shown for a product whose assignment is off but still has an active run).

### Removing from target and open runs

If **Remove from target** (Applications list, maintenance window, removing an old version on the product panel) would delete a product that is in an open ring run from the target, the confirmation window warns: "Google Chrome 157.0.8103.79 is in an open run in ring 'Prod'. If you remove it, the run is cancelled; the product's ring assignment is kept. When a new version is published, the product enters the rings again; if Remove from plan too is not selected, the next plan run republishes the same version and the product starts again from the first ring. Are you sure?" If there are several products, one line per product is listed (two runs of the same product are one line: "Product — rings: Pilot, Prod"). While the runs are being read, the **Remove** button waits.

* **If you confirm**, the removal starts. The run closes with **Cancelled — removed from target** after the product **has really been removed** from the target (when the product's item is "removed"); the related pending approvals are withdrawn (reason: "product removed from the target, ring assignment kept"), and the decision history and event log get event 2535 *Ring run cancelled*.
* **Whose runs are cancelled:** the run of a product removed from the target, or of one that is not in the target anyway (item "Not found at the target."), is cancelled — if the application is not in the target, its run is meaningless too; no ghost run remains.
* **Whose runs are not cancelled:** the run of a product that is protected because it is used in a task sequence, that cannot be removed (error) or that was skipped because it is busy continues; because the product stays in the target, its run stays open too. **Object based:** if several objects of the same product are selected from the maintenance window / version row (one is deleted, one is protected because of a task sequence), the cancellation applies only to the run of the **deleted object**; the run of the protected object stays open. The deletion is done in one call; the SCCM helper reports which applications it actually deleted, and the cancellation applies only to these objects (the same in a partial result of a product-level removal). If the helper does not report the deleted objects (old helper), all of the selected objects / product are considered removed. **Partial removal:** if some applications are deleted and some are not, the item stays "failed" but carries the "Partly removed" mark; the run of the deleted object is cancelled, that of the one that could not be deleted is not. A product that is not in the target anyway appears as "Skipped: the application is already not at the target" and its run is cancelled.
* **If the removal is interrupted:** if an unexpected error occurs after the removal was partly done (for example the SCCM connection was lost), the confirmed runs of the products actually removed from the target up to that moment are still cancelled; the run of the product that got the error continues.
* **If cancellation fails:** if the run was changed by another operation at the same time, it is tried once more; if it still fails (or there is an error during cancellation), the removal result does not change, event **4532 *Ring run could not be cancelled*** is written and the run stays open. Because the product's ring assignment is on, the automatic sweep does not see this run: take the product out of rings on the **Ring rollout** page and put it in again (the open run is cancelled).
* **If you back out**, nothing is deleted and the run continues.
* The product's **ring assignment is kept**. To take it out of rings completely, use the product's **Remove from rings** action.
* The **delete deployment** action alone leaves the application in the target, so it does not cancel the run. **Expire** does not touch the run either.
* **The server also protects:** the request carries a confirmation tied to the list in the window (the IDs of the runs seen). If there is an unconfirmed open run on the server (even if the list changed in between), the removal does not start; error 409 `open_rollout_runs` and the current list are returned, and the window reads the list again. If the open runs cannot be read, error 503 `open_runs_unverified` is returned and the removal does not start.
* **Deleting a custom application follows the same rule:** if you say **Delete** for a custom application in an open ring run, the delete window shows the same list ("... If you delete it, the run is cancelled and the product's ring assignment is closed; the application is deleted completely from Easy2Patch. Are you sure?"; [Custom applications](ozel-uygulamalar.md)). The difference from removing from target: because the application is removed completely from Easy2Patch, the product's ring assignment is **not kept**; it is closed, and the runs close as "Cancelled — removed from ring".
* **Service accounts (automation):** the Service role works with the `sw.*.write` permission. A request to remove a product that has an open run gets 409 if it does not carry the confirmation IDs; the automation must first read the list with `POST software/{channel}/remove/open-runs` (or `targets/open-runs`) and send again with `ConfirmedRunIds`. Cancelling the run does not additionally require `rollout.manage`.

### Delivery form (SCCM)

On the Applications (SCCM) channel, a ring can go in two forms:

| Form | Meaning |
|---|---|
| **Update only** (default) | Applies on devices where an old version of the product is installed; other devices show "not applicable". |
| **Application and update** | Also installs on devices where the product is not installed. In a ring-managed product, the Application option gets the new version when the ring set is completed. |

The **Update only** option cannot be selected in these cases; the reason is written under the selector:

* the catalog does not offer the product as an update,
* the catalog template is older than version **4.1.0**,
* the catalog script cannot be read or is not recognized,
* a custom application's template does not support it.

In a product used in a task sequence, the **Application** option cannot be turned off; Update can be added. Task sequences are never touched.

### Product-specific settings

For an assigned product, the settings of the selected ring are listed in a table: **Setting**, **General** (the ring's value), **This product** (the value you entered) and the **Effective** value with its source (**General** or **This product**). While a field is empty, the product uses the ring's value.

A product-specific value can only be **stricter** than the ring's: a longer wait, a higher success and coverage threshold, more reporting devices, a shorter data age, lower breaker thresholds. A looser value cannot be saved; if a saved value becomes looser after the ring changes, it is not applied and a warning appears above the table. A separate **installation window** can also be chosen for the product. The target does not change per product; use a different ring set for a different target.

The success threshold is stored with the type it was entered with (percentage or device count): if the ring's type changes later (for example the ring is changed to the "device count" type while 97% is entered), the product-specific value is not applied and is listed with the same warning; you must enter it again. This row shows "Not applied" in the **This product** column with the unit it was entered in; it does not count as loose and does not block saving the other product settings (remove it with **Use general setting**). A value saved before this feature, without a type, is read with the ring's current type; a decimal value is not applied in a ring of the device count type. The product-specific breaker failure rate must also be in the 1% – 10% range like the ring. A product-specific value of a breaker criterion that is off in the ring cannot be entered and is not applied (the product layer cannot turn on an off criterion).

## When a run starts

Assigning a product to a ring set does not open a run. A run opens when a publish or deployment runs for that product:

| What happens | Run |
|---|---|
| A **new version** of the product is published after catalog sync (scheduled plan or by hand) | Opens for the new version; the first ring becomes **Targeted**. |
| The user runs **Start ring now**, **Publish & deploy now** or **Deploy** | Opens if the current version has no run; only the first ring is targeted. |
| The scheduled plan sees again the same version that is already published at the target | No run opens. A version published before being put into rings is not sent to ring targets. |
| A new version is published while an **emergency stop** is in progress | The run opens but the first ring stays **On hold · emergency stop**: no send, the targeting time and minimum wait do not start, the previous version's run is not closed. When the emergency stop is exited (**Yes** or **No**), the first ring is targeted by itself in the next ring advance turn (within 5 minutes) with the normal rules — ring opening window, approval, impact protection; the wait is counted from that moment and the previous version's run (if it has not passed the first ring) becomes **Superseded** then. |

There is one run for one version of a product: if the start is run again for the same version, a second run is not opened. A stopped run counts as open (it continues with a resume request). For a version whose run is **Completed** or **Superseded**, no new run is opened; the ring starts with the next version. A version whose run is **Cancelled** because the product was removed from rings starts from the first ring in a new run with **Start ring now**, **Deploy** or a new version publish after the product is put into rings again; the scheduled plan does not open a run when it sees the same version again (the same as a product newly put into rings). In a version cancelled with **Remove from target**, on the other hand, because the application is not at the target, if the product stays in the plan the next plan run recreates the same version at the target and the new run opens from the first ring.

Even if there is a new version in the catalog, no run opens if it has not been published; on the Software page, the **Ring** cell of a ring-managed product says "New version X has not been published — publish it to enter the rings" (if the open run is older than that version or the product has no open run; not if the run is stopped — it is resumed first). When the version is published, a run opens for it.

### Where the waiting reason is shown

While a run is **On hold**, the reason is also shown on the Software page: the run chip on the **Ring rollout** strip writes the state (**In progress**, **On hold**, **Stopped**) and the first reason (for example "On hold · success rate 88.9% < 90%"); the full sentence appears in the chip's tooltip (mouse or keyboard focus) and is read by the screen reader; a long product name is shortened on the chip and written in full in the tooltip. The **Ring** cell of the product row and the **Rings** section of the detail drawer write the same reason (the thresholds that do not hold at the gate and the **maximum wait elapsed** mark; if no data can be obtained from the channel, only the data reason); the full sentence is shown in the tooltip there too. The texts are the same as the ring turn row in the job ticket; percentages are shown truncated (88.96 → 88.9). Decide about pending ring progress from **Ring rollout › Runs**.

### Run status on the Product assignments tab

**Run status** is shown on the card of a ring-managed product and in the right panel:

* **If there is an open run:** version, the order, name and state of the open ring, for example "153.0.1 · Ring 2/3 · Pilot · Measuring". The **Go to runs** link opens that run on the Runs tab. The number of stopped runs is shown with a badge.
* **If there is no run:** "No run · starts when a new version arrives · next catalog sync: <date time>". The time is written in the browser's local time. If automatic catalog sync is off (the catalog sync job is off or automatic sync is off in the catalog source), it says "Automatic catalog sync is off". The next sync time requires the `about.view` permission; without it the time is not shown.

### Start ring now

To put the product's **current catalog version** into the rings without waiting for a new version, use the **Start now** button on the card, or the **Start ring now** button in the panel header. The button is shown when:

* the channel is Applications (SCCM) or Intune (the Updates (WSUS) list has no ring run),
* the product is in rings and enabled,
* every ring of the ring set has a target,
* you have write permission on the channel (for example `sw.app.write`, `sw.iapp.write`, `sw.iupd.write`),
* there is no open run for the product's current version. If the current version's run is open, **Run open · Go to runs** is shown in place of the button; if the open run belongs to an old version and there is a new version in the catalog, the button is shown for the new version.

If the latest run of the current version is **Completed** or **Superseded**, the confirmation window says so and **Start** cannot be used; the ring starts with the next version. If the run is **Cancelled** because the product was removed from rings, the version does not count as closed: after the product is put into rings again, **Start** starts the current version from the first ring in a new run.

The confirmation window shows the product, the current catalog version, the ring set, the first ring and its targets (with the device count if known), the delivery form on the Applications (SCCM) channel and the operation to be done:

| State of the product in the channel | Operation |
|---|---|
| Never published, last publish failed, expired, removed from target or a newer version is in the catalog | **Publish and deploy** |
| The current version is published or deployed at the target | **Deploy only** |

When you click **Start**, the send runs as the channel's normal publish job (channel lock, logs and events are the same); progress is shown in the window. You can close the window with **Continue in background**; the job continues on the server and is followed from the top bar. The send goes only to the targets of the first ring; no one-time target is selected.

The item that goes to the ring depends on the delivery form and is written in the window:

| Delivery form | Item that goes to the ring |
|---|---|
| **Update only** | The product's **Update** application (with the "(Update)" suffix): applies only to devices where the product is already installed, performs no new installation. The product's Application item is not deployed in this send; it gets it when the ring set is completed (all rings have passed). The publish history shows an "ertelendi" (deferred) row for the Application; this is not an error. |
| **Application and update** | The product's **Application** item: also installs on devices where the product is not installed. So if the product is not in the first ring, the new installation rate is high and the impact threshold may require a second approval. |

Result:

* **Run opened:** the first ring is targeted; **Go to runs** opens the run.
* **The send finished; no run was opened:** the ring target could not be resolved, ring data could not be read or the version's run closed in the meantime; the details are in event 4526 and in the publish ticket. **Open logs** opens the publish ticket in a new tab (`logs.view`).
* **Waiting for second approval** (only while impact approval is on): the send exceeded the impact threshold (for example the new installation rate) or the impact could not be calculated; nothing was sent and a request was created on the **Pending approvals** screen. This is not a failure: the product and publish history show a yellow **Awaiting approval**. When another authorized person approves it, the send is made at the next run; if rejected, it is not made. The window shows the reason and the **Pending approvals** link.
* **The send failed:** the window shows the reason of the item; **Open logs** shows the failed items in a new tab.
* If another publish is in progress on the channel, the request is not accepted; try again when the publish finishes.

## Permissions and license

| Permission | What it allows |
|---|---|
| `rollout.view` | Seeing the page, ring sets, assignments, runs and stop state |
| `rollout.manage` | Creating, changing and deleting ring sets, windows and product assignments |
| `rollout.advance` | Advancing in a manual or approved ring, emergency stop and exit from it, resume request |
| `approvals.decide` | Approving and rejecting approval requests |

Each operation also requires the software permission and license of the related channel (for example `sw.app.write` for Applications (SCCM)). Administrator and the channel managers (Application Manager, Update Manager, Intune Manager) carry all four permissions; Read-Only only views. The license is per channel: there is no new license tier.

## Requirements

* **Intune rings:** to read Entra ID group membership, the `GroupMember.Read.All` application permission must be given to Easy2Patch's Entra app registration and admin consent completed ([Intune connection](../ayarlar/baglanti-ayarlari/intune.md)). Without the permission, device counts are not shown in the preview and a warning appears that membership could not be read.
* **SCCM rings:** the SCCM connection must be defined; maintenance window information is read from the SCCM database in read-only mode. While automatic exclusion of previous rings is on (default), the SCCM account must have **Collection: Read / Create / Modify** permission and access to **All Systems**: [Overlap between rings and automatic exclusion](halka-cakismasi.md).
* **Update option:** the catalog template must be 4.1.0 or later.

Detailed setting reference: [Ring publishing settings](../ayarlar/dagitim-ayarlari/halkali-yayin.md). For support you can write to support@easy2patch.com, and the documents are at docs.easy2patch.com.
