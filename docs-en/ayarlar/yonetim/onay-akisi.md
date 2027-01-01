# Approval flow

[Türkçe](../../../docs/ayarlar/yonetim/onay-akisi.md)

Some actions are not applied on the decision of one person: promotion to an **Approval** ring in ring deployment, resuming a stop, a send that exceeds a threshold and an out-of-ring send open an **approval request**. Requests are collected on the **Software Management › Pending approvals** page. The badge in the menu shows the number of pending requests that you can decide on.

## Approval types

| Type | When it is opened | Approval requirement |
|---|---|---|
| **Ring promotion** | When the advance conditions of an Approval ring are met (**Advance to next ring** or automatic evaluation) | One approval |
| **Circuit breaker resume** | To lift a circuit breaker or unexpected spread stop | One approval |
| **Emergency stop resume** | Only for requests opened earlier: you now exit an emergency stop without approval, with one click, and an open request is withdrawn on exit | One approval (the requester can ask for two) |
| **Threshold exceeded** | In a send with Required intent, when the new-installation or server threshold is exceeded or the impact cannot be calculated ([Impact preview](../dagitim-ayarlari/halkali-yayin.md#impact-preview-and-second-approval-threshold)) — **only** when the **Require approval when an impact threshold is exceeded** setting below is on | Approved plan; valid for at most 24 hours, run once |
| **Out-of-policy delivery** | For a send outside the ring policy | A justification (at least 10 characters), a plan and at least two different approvers; the plan is valid only for the approved version, at most 24 hours after approval, and is run once |
| **Removal of a deployment outside the rings** | When you ask to remove a deployment in the channel that Easy2Patch did not create | One approval |

There is only one pending request for the same subject at a time: if **Advance to next ring** is tried a second time for the same ring, no new request is opened and a link to the existing request is given.

**The owner of a ring promotion request is the System.** The ring engine that evaluates the advance conditions opens the request; the **Advance to next ring** button only makes it happen without waiting for the evaluation. The person who clicks the button is not the requester (the person is recorded in the details as the one who triggered it): the rule is the same whether the advance run opened the request first or the user clicked first. Therefore the person who clicked the button can also approve the ring promotion request (the approver role restriction applies), and this request is not withdrawn by a user.

* **Rejected promotion:** if the last promotion request of a ring was rejected, the advance run does not open a new request. In that case **Advance to next ring** takes the rejection to a new approval, and the owner of the opened request is **the person who clicked the button**: when **Requester may approve their own request** is off, the same person cannot approve this request; another approver is needed.
* **Approved promotion:** if the request is approved but the advance run has not used it yet, **Advance to next ring** does not open a second request; the approved request is used at once and the ring advances (rule `approved-gate` in the decision record, applied by the person who approved).

### Version and duration of an out-of-policy delivery

The plan of an out-of-policy delivery request carries the **product version** (catalog package) at the time the request was opened; the approver sees this version, and approval is given only to this version.

* A request opened with a different version for the same product and targets is not linked to the pending request of the previous version; a separate request is opened for the new version.
* If a newer version of the product arrives after approval, **Send now** does not send and shows the message "The approved version is no longer the current version of the product" (code `approval_plan_mismatch`). The unapproved version does not go to a target outside the rings. The request stays approved, but to send the new version you must open a new out-of-policy delivery request.
* If a new version arrives between the run and the send to the channel, the pre-send guard does not send a different package either. The history row of the product says "not deployed … approval_plan_mismatch".
* An approved plan can be run for **24 hours** from the moment the request was approved (the same duration as the approved plan of an impact approval). If the time has expired, **Send now** does not send (code `rollout_out_of_policy_expired`). The **Approved out-of-policy requests** list in the deployment window does not show an expired request either. To send, open a new request.
* A plan is run once. A version mismatch or expiry does not use up the plan. In that case no decision record (4523) is written.

## The page

At the top of the page is the **Approval policy** card: the **Requester may approve their own request** and **Require approval when an impact threshold is exceeded** switches. The same card is also on the **Software Management › Ring rollout › Thresholds** tab; both show the same setting. Administrator changes the switches; other roles see them read-only.

The filters under the card filter the requests by status (**Pending**, **Approved**, **Rejected**, **Expired**, **Withdrawn**) and by type. When you select a request from the list on the left, the details appear on the right:

* the person (or system) who opened the request, the time it was opened, the expiry time and the number of approvals received / required,
* product, version, ring and channel,
* if present, the **justification** and the **plan**: targets, device count and impact preview (number of devices in the target, installed, to be newly installed, servers and domain controllers, and warnings),
* the decisions so far (who, when, note).

If you have permission, the **Approve** (with an optional note) and **Reject** buttons are shown. To reject, **a justification is required**. If you cannot decide, the reason is written in the details (closed, expired, your own request, only the approver role can decide, you already decided, no permission). The list, details, menu badge and decision apply the same rule: if the button is shown, the server accepts the decision; the badge counts only the requests you can decide on.

A link from another page (run details, deployment ledger, notification) opens a specific request. If that request is not in the selected filter (for example, approved or expired), the request is still shown and the note "This request is not in the selected filter; status: …" appears at the top; if the request does not exist at all, "Approval request not found." is shown. In no case is another request from the list selected automatically. After you decide, the details stay on the decided request and show its current status; select from the list to move to the next request.

### Withdrawing a request

The person who opened the request can close it with the **Withdraw request** button in the details while the request is **pending**. An optional note is written in the confirmation window. The request changes to **Withdrawn**; no one can decide on it any more, the linked send plan also closes and is not run. To get approval again, a new request is opened.

* Only the **requester** can withdraw; if another user tries, the action is rejected. Requests opened by the system (ring engine, breaker) are not withdrawn by a user.
* A request that is approved, rejected, expired or already withdrawn cannot be withdrawn.
* Withdrawal is independent of the **self-approval** setting below; you can use it while the setting is off as well.
* The decisions list shows a **Withdrawn** row with the requester's name and the note. In **Logs** it is written as "Approval request withdrawn by the requester — note: …" (target type **Approval request**).
* Even if you approved your own request while self-approval was on (the first approval of a double approval request came from you), you can withdraw it while the request is pending.
* Withdrawal is also written to the event log: event **2536** *Approval request withdrawn* (Information; if Syslog / SIEM forwarding is on, it goes there too) — type, product / ring, who withdrew it and why.

### Requests withdrawn by the system

A pending request is withdrawn by the system when the action to be approved is no longer valid: when the run is superseded by a new version, the product is removed from its ring, impact approval is turned off in the approval policy, the decision record cannot be written, the number of excluded devices increases after approval (**excluded-share-changed**; a new approval is requested for the new number) or the excluded share drops below the cap and the ring advances (**excluded-share-resolved**). The decisions list shows a **Withdrawn** row with the name **system** and the reason. Event **2536** is written with the reason text (for example, "the run was superseded by a new version; the new run asks for its own approval"), and an "Approval request withdrawn by the system" row is added to **Logs** as a system job.

## Self-approval by the requester

By default the **four-eyes rule** applies: the person who opened the request (and the person who created the send plan) cannot approve or reject their own request. In environments with a single administrator there is no other approver, so this rule can be relaxed (the equivalent of the *Script authors require additional script approver* option in SCCM).

Setting: **Software Management › Pending approvals › Approval policy › Requester may approve their own request** (the same switch is also on the **Ring rollout › Thresholds › Approval policy** card; default **off**).

* **When off:** the Approve / Reject buttons are not shown on your own request; the details show the note "You cannot decide on your own request." and where the setting is ("Setting: Approvals page › Approval policy › …"). If the server rejects your own decision (403 `approval_self`), the message also says where the setting is. Another authorized person decides.
* **When on:** the requester and the plan owner can approve or reject their own request. **A note is required** for your own decision (for approval too). If no note is written, the decision is not saved. The rule is the same for **all approval types** (ring promotion, threshold exceeded, removal of a deployment outside the rings, circuit breaker / emergency stop resume); the setting is read again at every decision, and as soon as it is turned off, your own decision is rejected again.
* Your own decision is marked **(self-approval)** / **(own decision)** in the decisions list. In **Logs**, an approval is written as "Approval request approved · self-approval=yes — note: …" and a rejection as "Approval request rejected · own decision=yes — reason: …"; for someone else's decision the value is `no`. The server sets the mark by comparing the person deciding with the requester / plan owner.
* In a request that needs **double approval**, self-approval counts as one approval; **someone else still gives the second approval** (the same person cannot decide twice).
* The **Approver role** restriction does not change: if the request is restricted to a role, you need that role (or Administrator) for self-approval too.
* Behavior does not change for requests opened by the system; the system cannot decide. If a user created the plan linked to a system request (for example, a send that exceeds the threshold), that user is subject to this setting as the plan owner.
* When the setting is on, the menu badge also counts your own pending requests.
* A change of the setting is written to **Logs** as "Approval policy changed: requester may approve their own request=True/False, require approval when an impact threshold is exceeded=True/False", with the previous and new values.
* If the setting cannot be read, the four-eyes rule applies.

## Approval when an impact threshold is exceeded

Setting: **Approval policy › Require approval when an impact threshold is exceeded** (default **off**). The pre-send impact thresholds (new installation share / count, servers in the target) are set on the [Thresholds](../dagitim-ayarlari/halkali-yayin.md#impact-preview-and-second-approval-threshold) tab and in the product assignment; this switch decides what happens when a threshold is exceeded.

* **When off (default):** no approval request is opened, even if a threshold is exceeded or the impact cannot be calculated. Sending and ring promotion continue automatically; the first ring does not fall into "On hold · Waiting for approval". A threshold exceedance is written to the event log as information with event **2534 Compliance threshold exceeded (no approval requested)** (product, version, criterion, numbers); the event is forwarded according to the Syslog / Windows event log forwarding. The impact preview in the publishing window shows the note "The threshold is exceeded; impact approval is off, the send continues without approval."; the effective value in the threshold fields becomes **Warning only**.
* **When on:** today's behavior: a send with Required intent that exceeds a threshold (or whose impact cannot be calculated) falls into a **Threshold exceeded** approval request and nothing is sent; the first ring stays **On hold** until approval is given, and the next ring is not opened until approval is given. Event **4525 Compliance threshold exceeded** is written.
* **Pending requests when the setting is turned off:** as soon as the setting is saved, all pending **Threshold exceeded** requests are set to **Withdrawn** by the system; the note "impact approval was turned off in the approval policy" appears in the decisions list and they drop off the menu badge. A ring-deployed product whose first ring was waiting for this request is sent without approval in the next ring advance run (within a few minutes at the latest); the ring becomes **Targeted** and the rule `first-ring-impact-approval-off` appears in the decision record. Products without rings and later rings are sent without approval at the next send (scheduled publish, **Deploy**, ring opening). If an **approved** and not yet used plan (within 24 hours) already exists for that content, the send is done with that plan.
* **The Approval advance mode on a ring card** is not affected by this setting: if the advance mode of a ring is **Approval**, a **Ring promotion** request is still opened for the promotion. The default advance mode is **Automatic**.
* Approvals for out-of-policy delivery (justification + double approval), removal of a deployment outside the rings and resuming a stop are not affected by this setting.
* If the setting cannot be read, the safe side is applied: exceeding a threshold requires approval. This applies both when the database cannot be read and when the setting row is corrupt (content that cannot be parsed).
* When the setting cannot be read, the **Approval policy** card shows the warning "The approval policy could not be read; until it is read, self-approval is off and impact approval is on." and locks both switches (so that a wrong value is not saved); it is read again with **Refresh**. If the row is corrupt, an event saying that the setting row could not be read is written to the event log; contact support to fix the row.

Only **Administrator** changes the setting (`settings.general.write` permission); other roles see the switch read-only. The license needs at least one channel capability.

## Rules

* **The requester cannot approve their own request** (unless the setting above is on). In requests that need double approval, two different people must decide. Two sessions with the same user name cannot decide on each other's request.
* A decision needs the `approvals.decide` permission and the write permission of the request's channel. If the request is restricted to the **Approver role** selected in the ring set, only users in that role can decide; if none is selected, channel managers can.
* **Emergency stop:** no resume request is opened; you exit an emergency stop without approval, with one click ([Circuit breaker and stop › Exiting an emergency stop](../../yazilim-yonetimi/devre-kesici.md#exiting-the-emergency-stop)). To exit, you need write permission on every channel the stop affects: the licensed ring deployment channels (Applications (SCCM), Intune Applications, Intune Updates) for a **Ring deployments only** stop, all licensed channels for an **All deployments** stop, and the selected channels of the stopped product for a single product stop. A resume request opened earlier is withdrawn by the system on exit (cancel reason *the emergency stop was exited*); it is also withdrawn if a ring-only stop is widened to **All deployments** (cancel reason *the stop was widened to all deployments*).
* An approval is **single-use**: after it is used, a second action is not done with the same approval.
* Approval does not apply the action itself. The last part of the event **2524** *Approval granted* message says what happens by type: ring promotion advances in the next advance run; a resume is applied in the next run or with **Apply resume**; a threshold-exceeding send is done in the next publish or with **Deploy**; out-of-policy delivery and removal of a deployment outside the rings are started by the requester.
* The approval for **removal of a deployment outside the rings** is consumed when the removal succeeds. If the channel (SCCM / Intune) returns an error or cannot be reached, the approval is not burned: the message states the channel error and you retry with the same approval. After a successful removal, the same approval cannot be used a second time ("already applied").
* A pending request is valid for **at most 72 hours**; an expired request becomes **Expired**. A ring promotion request that timed out is opened again at the next evaluation. A rejected request is not reopened automatically; try **Advance to next ring** for a new request.
* **A rejected impact approval (Threshold exceeded) is not reopened automatically:** for the same content (product, version, targets, intent), a scheduled publish, **Deploy** or ring advance run does not open a new request and does not send; in the publish history the row is marked as a send **whose approval was rejected** (code `approval_rejected`; it is not counted as a failure). The ring waits with the **Approval rejected** badge. A new request is opened in two ways: the **Request approval again** button in the run details (permission: **Manage ring rollout** + write permission of the product channel, the license must cover the channel; shown for a rejected, expired or withdrawn impact approval) or a new version (a new version opens a new run). **Request approval again** opens a new request for the same content: targets, settings and impact are the same as in the previous plan, and the requester and plan owner is the person who clicked the button (cannot decide on their own request); the decision record has the rule `uk1.request-again`, and **Logs** records "Impact approval requested again for the ring". If the product is removed from the ring and the same version is added again, the new run does not carry the old rejection.
* **Use of an approved impact approval:** the first ring waiting for impact approval is sent with the approved plan in the first ring advance run after approval (a few minutes); it does not wait for the publish schedule. The approved plan is valid for 24 hours. If the send cannot be done because of a channel error, the ring goes back to **On hold** and the approval is not counted as used; the next run retries. A plan that stays "running" for more than 6 hours because of half-finished work is handled by the **approvals.expire** job: if the send ledger has a successful send for the plan's product and targets made after the plan was taken, the plan closes as **executed** (the same content is not sent a second time); otherwise the job was cut off before the send and the plan is released (it is used again if the approval is within 24 hours, otherwise the plan closes).
* **Approved impact approval of a product without rings:** when an impact approval requested in the channel's scheduled publish plan run is approved, the **approvals.expire** job (every 15 minutes) starts a single-product scheduled publish for the product; the weekly publish schedule is not awaited. This publish follows the rules of a scheduled publish:
  * If the channel's publish plan is off or the product is no longer in the publish plan, it is not started; the approval stays valid for 24 hours and is checked again in later runs.
  * Deployment is not forced: if the product is auto-deployed, the publish step deploys to the targets of the plan with the approved plan; if auto-deployment is off, it only publishes (the approval is not used, the requester can use it with **Deploy** within 24 hours).
  * License, target configuration and channel lock are checked as in a scheduled publish; if the channel is busy with another publish, it is retried in the next run.
  * It is started once for each plan. If the started publish ends before reaching the send (publish error, skipped because of a maintenance job, the helper service did not respond), it is started once more.
  * In the send ledger and publish history the sender is **System** (approvals.expire) and the form is **Scheduled**.
  * An approval requested with **Deploy** or **Publish now** and an approval requested in CVE auto-publish are not started this way (the selected one-off targets or CVE assignment groups cannot be set up in a scheduled publish): the requester uses them with **Deploy** within 24 hours. Plans approved before this version are not started this way either.
* **Linked requests when a run closes:** when a run becomes **Superseded** by a new version or the product is removed from its ring (including a stopped run), the **pending** requests linked to that run — impact approval, ring promotion, circuit breaker resume — are withdrawn by the system; on the Approvals page the reason shows as "Replaced by a newer version" or "the product was removed from its ring" (event 2536). When the product is removed from its ring, the **approved but not applied** resume request of a stopped run is also withdrawn.
* Decisions, approval and expiry are written to **Logs** and can be filtered by the target type **Approval request**.
* If the decision cannot be written, the action is not applied.
* If Approve / Reject / Withdraw request fails, the details and the notification show the message, the **code** and the **ID** of the request (for example, "An unexpected server error occurred; the list was refreshed. (code: unhandled_error · ID: 3f2a…)"). The ID finds the line of the same request in the server log (event **6401**, "CorrelationId" field); write the code and the ID in your support request. The message "Someone else decided on the request in the meantime" appears only for a real concurrent decision; if the database write is rejected, **unhandled_error** (**db_unavailable** if the database cannot be reached) is shown and the request stays pending.

Notifications are sent according to the **Notification** settings in the ring set (email, Teams, in-app): if the **Awaiting approval** event is selected, approvers are informed.

## Permissions

| Action | Permission |
|---|---|
| View approval requests | `rollout.view` or `approvals.decide` |
| Approve / reject a request | `approvals.decide` + write permission of the channel |
| Exit an emergency stop (without approval) and open the ones left closed | `rollout.advance` + write permission of every channel the stop affects |
| Approve / reject an emergency stop resume request opened earlier | `approvals.decide` + write permission of every channel the stop affects |
| Withdraw your own request | `rollout.view` or `approvals.decide` + being the requester |
| View the approval policy (self-approval, impact approval) | `rollout.view`, `approvals.decide` or `settings.general.view` |
| Change the approval policy | `settings.general.write` (Administrator only) |
| Open a resume request (circuit breaker / unexpected spread) | `rollout.advance` + write permission of the channel |

Administrator and the channel managers (Application Manager, Update Manager, Intune Manager) have the `approvals.decide` permission; Read-Only cannot decide. The license is the license of the request's channel.

Related pages: [Ring deployment](../../yazilim-yonetimi/halkalar.md), [Circuit breaker and stop](../../yazilim-yonetimi/devre-kesici.md), [Roles](roller.md). For support, write to support@easy2patch.com; the documentation is at docs.easy2patch.com.
