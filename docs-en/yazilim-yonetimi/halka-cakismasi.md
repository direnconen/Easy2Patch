# Overlap between rings and automatic exclusion

[Türkçe](../../docs/yazilim-yonetimi/halka-cakismasi.md)

The same device can be in the target of more than one ring. A typical example: a small collection for Canary and a broad collection such as "All Desktop and Server Clients" for Prod. The devices in Canary are also in the Prod collection.

In this case Easy2Patch does two things:

* **Measurement:** in a run, a device is counted only in **its earliest ring**. A device that is also in Canary is not included in the targeted, successful and failed numbers and percentages of Pilot or Prod; the promotion condition and circuit breaker decide with these clean numbers. This rule always applies, regardless of the setting. In runs opened before this feature, the double-counted rows of a ring are deleted the next time the ring is measured (the recorded numbers of past rings do not change).
* **Targeting:** if the **Automatically exclude devices of earlier rings from later rings** setting is on (the default), a device is targeted only in its earliest ring. The details per channel are below.

## Setting

**Ring rollout → Thresholds → Ring targeting → Automatically exclude devices of earlier rings from later rings**

* **On** by default. The setting is global (all ring sets and products); it is changed with the `rollout.manage` permission and written to the audit record.
* **If you turn it off:** the rings are deployed to their own targets again (raw collection / group); devices that are also in earlier rings receive the deployment of the later ring too. Measurement still counts in the earliest ring.
* The change is applied from the next ring openings and publish runs; the existing deployments of open runs are not changed.

The overlap row in the **Checks** panel of the ring set shows how many devices are also in earlier rings and what will happen according to the state of the setting.

## SCCM: helper collection

For every ring that has an earlier ring (Pilot, Prod, …), Easy2Patch uses its own **device collection** in SCCM. The first ring (Canary) continues to be deployed to its own collection.

| Property | Value |
|---|---|
| Name | `E2P Ring · {Ring set} · {Ring}` (if the name is used by another collection, a short suffix is added) |
| Description (Comment) | `Managed by Easy2Patch (ring targeting) … E2P-RING:{ring ID}` |
| Limiting collection | All Systems (`SMS00001`) |
| Membership rules | **Include Collections** for every collection of the ring, **Exclude Collections** for every collection of earlier rings |
| Evaluation | Periodic (once a day); when a rule changes, Easy2Patch also requests **Update Membership** (RequestRefresh) |
| Console folder | **Assets and Compliance › Device Collections › Easy2Patch Rings** |

* Easy2Patch finds the collection **by the mark in its description**, not by name. If you change the name manually, it is renamed back at the next opening; if the ring set or ring name changes, the collection is renamed too.
* **Folder:** The helper collections are kept in the **Easy2Patch Rings** folder; if the folder does not exist, it is created at the first move. A newly created collection is put in this folder right away. A helper collection that earlier versions left at the root is moved the next time its ring is targeted with a helper collection (ring opening or a publish run targeting the open ring); old collections that no ring uses any more stay at the root. If you moved a helper collection to your own folder, Easy2Patch does not move it back. If the folder cannot be created or the collection cannot be moved (permission), the collection stays at the root; the ring is not affected. The result appears as `ExclusionFolder` (and `ExclusionFolderError` if there is an error) in the targeting decision record at the ring's opening; if the sync was done in a publish run, it is not written to the decision record.
* **Takeover when a ring is added again:** If a ring is deleted and added again with the same name, the new ring takes over the old ring's collection only if that collection is not used anywhere any more; this way a second collection is not opened. All of the conditions are required:
  * the collection belongs to a ring of **this Easy2Patch installation** (the mark in the description) and its name is exactly the same; a collection of the administrator or of another Easy2Patch installation connected to the same SCCM site is not touched;
  * the old ring is in no ring set; it is not used in an open (running or stopped) run, in a completed run whose deployment remains in the channel, or in any run with a remaining deployment record;
  * no deployment the Easy2Patch account can see (application, task sequence, update …) targets this collection, and no other collection uses it as an include / exclude or limiting collection;
  * the collection is not selected as the target of a ring; its limiting collection is All Systems.

  If one of these conditions is not met, the old collection is considered in use and a separate collection with a short suffix in its name is opened for the new ring. This is correct behavior: as long as the old ring's deployments of products stay on that collection, the collection really is being used. The description of the taken-over collection gets the mark of the new ring, the membership rules are synced to the new ring and `ExclusionAdoptedFrom` is written to the targeting decision record. If the takeover cannot be written in SCCM (permission), a new collection is opened and `ExclusionAdoptError` appears in the decision record.
* Every time a ring opens and a publish run targets open rings, the rules are **synced** to the ring set: a missing rule is added, an extra one deleted. Direct or query rules added to the helper collection manually are deleted too; do not edit this collection manually.
* The helper collections of a ring set are reused across all products and runs (one collection per ring).
* The deployment (SMS_ApplicationAssignment) is made to this collection; measurement, retry notification, suspension and old version removal use the same deployment.
* Easy2Patch does not change or delete **any collection that does not carry its own mark**; it does not touch the membership rules of the administrator's collections. Task sequences and their deployments are not touched. There is no new connection: the existing SMS Provider connection (SCCM helper service) is used.
* Helper collections are **not deleted automatically**.

### If the collection cannot be prepared

If the helper collection cannot be created or synced (no permission, collection not found, SCCM helper unreachable), the ring is **not blocked**:

* if the ring has a previously used helper collection, it is deployed to it (its rules may remain old), otherwise it is deployed to the ring's own collections at this opening;
* event **4528 — Ring exclusion collection could not be prepared** is written (event record, Syslog, Windows event log); `Exclusion = fallback` and the error appear in the targeting decision record; the note `ring_exclusion_fallback` is added to the run ticket;
* measurement still counts the device in its earliest ring.

If a ring was deployed to its own collections in a run, it stays so for that run (a second deployment is not opened to the same ring). For this reason, runs opened before the feature are also completed with their own collections.

### Rights the SCCM account needs

The security role of the account Easy2Patch uses for the SCCM connection (SCCM helper service) must have:

| Object | Permission |
|---|---|
| **Collection** | **Read**, **Create**, **Modify** (Modify: adding / deleting membership rules, renaming and Update Membership) |
| **Collection** (for deployment, existing) | **Deploy Applications** |
| **Collection** (console folder) | **Modify Folder** (to create the Easy2Patch Rings folder), **Move Object** (to move the collection to the folder). Without them the collection stays at the root, the ring is not blocked. |

* The **Collections** scope of the administrative user must include **All Systems** (or "All instances of the objects that are related to the assigned security roles"); the account must be able to see the ring collections and the limiting collection.
* The **Delete** permission is not needed: Easy2Patch does not delete collections.
* If a permission is missing, event 4528 is written and the ring is deployed to its own collections.

### Manual cleanup

If you deleted a ring or turned the feature off permanently, you can delete the helper collections that are no longer used from the SCCM console:

1. In the **Assets and Compliance → Device Collections › Easy2Patch Rings** folder (on old installations they may also be at the root), find the collections whose name starts with `E2P Ring · ` (or search for `E2P-RING:` in the description).
2. Check that no deployment is left on the collection (**Deployments** tab). Do not delete it if an open run has a deployment.
3. Delete the collection. If the same ring is opened again while the feature is on, Easy2Patch creates the collection again.

## Intune: exclude groups

In Intune, all assignments of an application are evaluated together: excluding a group also cancels that group's include assignment (with the same purpose) in the same application. That is why Easy2Patch excludes the earlier ring's group **only in this case**:

* if the earlier ring's group no longer has an include assignment in the Intune application of this version (for example the earlier ring moved to a newer version and this version is only in later rings);
* if the group types match: if the ring's include groups are device groups, only device groups are excluded; if user groups, only user groups (Microsoft guidance: user and device groups are not mixed between include and exclude). The group type is derived from the members Easy2Patch sees when reading ring membership; if unknown, the group is excluded. A group whose type does not match is not excluded and the note `ring_exclusion_type_mismatch` is added to the run ticket.

If the earlier ring's assignment stays in the same application version, no exclusion is written; the device already receives the application once with the assignment in its earliest ring and is counted there in measurement.

* The **All devices / All users** virtual targets cannot be excluded (they can be used only in the last ring anyway).
* Exclude groups the administrator added to the ring stay as they are; automatic exclude groups are added to them. The only exception: if the administrator's exclude group has an include assignment in this application (for example the Canary group is chosen to be excluded in the Pilot ring while the Canary assignment stays), that exclusion is not written and the existing assignment is kept. Event **4529 Ring exclusion group not applied** is written. In a ring set save, the include group of an earlier ring cannot be chosen as an exclude group in a later ring (save error). The devices of the earlier ring are already counted in their earliest rings.
* No new Graph permission is needed (the existing assignment write permission).

## WSUS

In WSUS rings (second wave) targeting does not change; measurement still counts the device in its earliest ring.

For support, write to support@easy2patch.com; you can find the documentation at docs.easy2patch.com.
