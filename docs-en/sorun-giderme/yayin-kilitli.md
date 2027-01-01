# Publishing stays locked

[Türkçe](../../docs/sorun-giderme/yayin-kilitli.md)

## Symptom

* On a channel page, the status card shows **Publishing in progress** for a long time and the lock strip does not disappear.
* The progress percentage and the step in the lock strip do not change.
* New publish attempts are rejected with the message "Channel is locked: a publish is in progress. Try again once it finishes."; scheduled plans are skipped with the event "Publish skipped: channel locked".

## First: is the publish really stuck?

Downloading large installation files, sending SCCM content to distribution points and WSUS cleanup can take long. Before you decide that it is stuck:

1. Watch the **elapsed time** and the **step** in the lock strip for a few minutes; if the MB value increases in the **Downloading** step, the publish is running.
2. On the **Logs › Live stream** tab, check whether new events arrive from this channel.
3. On the **Logs › Publish** tab, check whether the products of the ticket are progressing.
4. On the **Settings › Schedule** page, confirm that the Easy2Patch service is **Running** (the service runs scheduled publishes).

## Is the lock released by itself?

Yes. While publishing runs, Easy2Patch writes a signal to the lock regularly. If the signal does not arrive for **longer than 30 minutes** (for example because the server was restarted or the run ended unexpectedly), the lock is considered stale and the next publish takes it over. This is written to the records; you can receive a notification with the ready-made alert rule "Stale lock dropped".

In addition, if a publish run exceeds the **Schedule process timeout (hours)** (default 6 hours), it is stopped ([General](../ayarlar/genel-ayarlar/genel.md)).

### If the strip says the target operation is being finished

When a product exceeds the **Per process timeout (seconds)**, Easy2Patch stops waiting for that product, but the operation already started on the target (for example the SCCM helper service creating the application) can continue. The publish ends and its result is written; the channel lock, however, is kept until this operation ends and the lock strip shows **Finishing the target operation of a timed-out or stopped product**. This way the next publish does not send the same product to the target a second time (two copies of the same application do not appear in SCCM).

When the operation ends, the lock is released automatically and the waiting publish starts. If the operation on the target does not end, the lock is still released after **25 minutes** at the latest (the 20-minute time limit of the request to the SCCM helper service + 5 minutes margin).

If this happens often, increase the product timeout according to large packages (at least 1200 s is recommended) and check the response time of the SCCM server and the content share.

## Removing the lock manually

If you do not want to wait and you are sure that the publish is really stuck:

1. Open the **Settings › General Settings › Maintenance** page.
2. Click **Unlock publish jobs** and confirm.

This operation **stops** the running publish and releases the lock after the publish has really stopped; the waiting publish does not start before that. The publish may be running in the Easy2Patch application or in the separate Worker service; it is stopped in both (the publish in the Worker sees the request within a few seconds).

* **If the publish stopped**, the lock is released immediately and you can start a new publish in the channel.
* **If the publish is stopping**, the lock is kept and released automatically when the work ends; the situation is written to the records with the warning event **3674**. So that two publishes do not send the same product to the target at the same time, the lock cannot be removed manually during this time either. There are two cases:
  * The target operation of the unfinished product (for example creating an application in SCCM) is still running: the strip shows that **the target operation is being finished**; the lock is released when the operation ends, after **25 minutes** at the latest.
  * The publish is finishing a step that is not safe to interrupt (a deployment step, deploy only or resend, ring turn, closing an old version): the strip shows **Stopping the publish**; as soon as the step ends, the publish stops and the lock is released. The duration of this step is not known in advance; the step is not left half-done so that nothing is cut between what is sent to the target and the Easy2Patch record.
* **If the publish does not respond** and the "I am still working" signal of the lock is older than 90 seconds (the process it runs in has closed), the lock is removed after waiting about 20 seconds. If the signal is fresh, the publish is considered alive and the lock is kept; try again after a few minutes.

The operation is written to the records as "Lock forcibly removed", with the user and address that performed it. Administrator and channel manager roles can run maintenance operations.

## After the lock is removed

* Unfinished products of the stopped publish may remain **Failed** ("publish stopped") or **Not published**; a stopped publish does not move on to the deployment step. Send the products again with **Publish now** or wait for the next run of the plan.
* A half-finished SCCM application or Intune application may have been created incompletely on the target; check it from the **Maintenance** window (objects on the target), and if needed use **Resend** or remove and publish it again ([Objects on the target](../yazilim-yonetimi/hedefteki-nesneler.md)).
* Investigate the cause of the hang on the **Logs › Errors** and **Logs › Publish** tabs: for example a lost connection to the target system, a very large package or a distribution point that does not respond.
