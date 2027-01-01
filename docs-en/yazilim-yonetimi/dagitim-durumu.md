# Deployment status

[Türkçe](../../docs/yazilim-yonetimi/dagitim-durumu.md)

The page that shows the result on devices of a product's deployment in a channel: which device has it installed, on which it is in progress, on which it failed and what the probable cause of the failure is. The page is for monitoring only; it writes nothing to SCCM or Intune.

## Opening the page

In the **Software Management › Deployment records** list:

- click the product name, or
- select **Deployment status** from the row menu.

Clicking the row itself opens the **Rules / History** area as before. The page opens in these channels: **Applications (SCCM)**, **Intune Applications**, **Intune Updates**. **Updates (WSUS)** rows have no link (it will be added in a later version).

To see the page you need the view permission of the channel and the license of the channel; no extra permission is needed.

## Parts of the page

| Part | What it shows |
|---|---|
| Top strip | Product, vendor, channel, target version. With **All versions** on, deployments of earlier versions of the product are counted too (default: only the current target version). In SCCM, a collection picker: shows the devices of a single collection. **Refresh**, **Download CSV**, and **Ring run** if the product is in a ring deployment. |
| Data time | How long ago the shown data was read. Green pulse: current; yellow blinking: data is stale (the last read failed or Intune data is older than 24 hours); red: data cannot be shown — the source is not configured or cannot be read (with the reason); teal: the product has no deployment in this scope (see [When no deployment is found](#when-no-deployment-is-found)). |
| Summary | Ring chart and numbers of the states: Succeeded, In progress, Failed, Not applicable, Unverified, Offline, No return. **No return:** a device that was seen before the last send (deployment / update), has not reported a result since then and has been silent for 24 business hours, within 7 days after the send. A device with a known result (succeeded, failed, not applicable) is not counted as no return. |
| Collections / groups | Each collection (group in Intune) targeted by the deployment: purpose (Required / Available), install or uninstall, deadline, state bar (the result of the device in that collection's deployment). In SCCM, clicking the card filters the list to that collection. In Intune there is no information about which group a device is targeted through, so group numbers show "—" and the cards are not filters. |
| Most common probable causes | The probable causes seen most often on devices; clicking filters the list to that cause. |
| State tabs | **Success · In progress · Error · Requirements not met · Unknown** (Unknown: unverified, offline and no return; with a sub-filter inside). When the page first opens, it selects the first non-empty of the problem tabs (Error, In progress, Requirements not met, Unknown, Success). |
| Categories (left) | Groups of the devices in the selected tab: in **Error** per error code, in **In progress** per sub-state (content downloading, waiting for a maintenance window, waiting for restart …), in **Requirements not met** per cause, in **Unknown** per reason (offline, policy not received, never reported, no return). Each category has a device count and the most common probable cause. |
| Devices (right) | Devices of the selected category; the most problematic devices first. Search looks in the device name. |
| Device details | Opens when you click a device: error code and description, probable causes and the values they are based on (evidence), suggested action, collections, sub-state, operating system, architecture, free space on the system drive, inventory version, revision, last change. |

State lights: green glows slowly (succeeded), yellow blinks (in progress), red blinks fast (error), gray steady (unknown / not applicable). Small arrows flow on installations in progress. If the "reduce animations" setting is on in Windows, there is no motion.

## When no deployment is found

With **All versions** off, the page looks at the application of the product's current target version. If this application has no deployment to any collection, the page shows this as information (teal), not as an error:

| Message | Meaning | What to do |
|---|---|---|
| "Version X is published but not deployed to any collection. The deployment is on version Y." | The current version is published but has no deployment; the deployment is on an earlier version of the product. | With **Show all versions**, the devices of the earlier version's deployment appear. To send the current version to devices, deploy the product. |
| "Version X is published but not deployed to any collection." | No version has a deployment. | Deploy the product (**Publish & deploy now** or **Deploy**). |

The page does not switch to the earlier version by itself; you switch with the **All versions** switch or the **Show all versions** button. In the product list, the same situation appears as **Failed · incomplete** if the publish of the new version failed after creating the application (see [Row states](satir-durumlari.md)).

## Probable causes: Likely and Possible

Probable causes are derived from the error code and the values read from the device; they are **not a definitive diagnosis**, they show where to look.

- **Likely:** the error code and a supporting value agree. Example: the error is "the application was not detected after installation" and the target version appears installed in the device inventory → the detection rule may be giving a wrong result.
- **Possible:** there is only the error code or a weak signal.

A cause is shown only with values that were really read; a value that could not be read (for example the version of a device without inventory) is not written into the cause or the evidence. Main causes:

| Cause | When |
|---|---|
| Detection returns wrong | "Not detected after installation" error, the target version is in the inventory |
| The package is 32-bit, the system 64-bit (detection looks for the 64-bit path) | Same error, package x86, device x64 |
| Installation returned success but the application may not be installed | Same error, no record in the inventory |
| Detection counts the old version as "installed" too | On a device that appears successful, the inventory version is older than the target |
| The package does not fit this system (architecture) | Requirements not met, package and device architecture differ |
| The operating system is below the package's minimum version | Requirements not met, old operating system |
| Another installation was running | MSI 1618 and similar (retried at the next evaluation) |
| Disk / client cache full, not enough disk space | Disk errors or little free space on the system drive |
| Content not found on a distribution point | Content errors or "waiting for content" for a long time |
| Timeout / cancel; invalid command line | ConfigMgr timeout and command line errors |
| Waiting for a maintenance window, restart or logon | These sub-states |
| A dependency could not be installed; conflict with another deployment; the old version could not be removed | These sub-states |
| The device evaluated an old revision | The revision the device evaluated is older than the current revision |
| The device has not communicated for a long time / policy not received yet | Devices without a result |
| The signing certificate is not trusted; the package hash does not match | Trust and integrity errors |
| The uninstaller did not run silently (waited for input); the entry stays after removal; the removal time ran out; the removal template could not be resolved | Removal exit codes of the Easy2Patch deployment tool `19301`–`19304` (Intune `0x80074B65`–`0x80074B68`); details: [Removal does not complete](../sorun-giderme/yayin-basarisiz.md#removal-does-not-complete) |

If no rule matches, the dictionary meaning of the error code is shown.

## Data and freshness

- **SCCM:** read from the SCCM site database (deployment results, collection members, hardware and software inventory). Architecture, operating system, free space and inventory version are read only for problem or suspicious devices.
- **SCCM uninstall deployments:** of the product's uninstall (Uninstall) deployments, only devices with an error are listed and counted as **Error**; successful, in-progress or result-less uninstall targets are not included in the numbers (so that an uninstalled device does not appear "installed"). In the collection picker, the action of these collections is uninstall. If a device is successful in an install deployment of the product, the best state wins: the device counts as **Installed** and the uninstall error is not shown for that device.
- **Intune:** read from the Intune snapshot in the Easy2Patch database; the page does not connect to Intune separately. The data time is the time of the snapshot.
- While the page is open, it asks the server every 30 seconds (it stops while the tab is in the background). The server reads the source again at most once a minute for the same product and shares the result with all users; the last read data is shown while it is being read again. So the shown data can be a few minutes old; when it was read is written in **Data time**. Extra information (architecture, operating system, free space, inventory version) is kept for 5 minutes. When nobody is looking, the server does not read the source.
- When the page opens, the last known state is shown immediately (marked "Last known state"); no zero or default value is shown until new data arrives.
- **Download CSV:** the devices of the view selected on screen — with the selected tab / category, collection, cause and search filters (at most 50,000 rows). For all devices, clear the filters first.

## Requirements

- SCCM: the account Easy2Patch uses to connect to the SCCM database needs the **`db_datareader`** permission on `CM_<code>` (the same permission as for reports; see [Requirements and permissions](../kurulum/gereksinimler-ve-izinler.md)). Views used: `v_ApplicationAssignment`, `v_CIAssignment` (whether deployment times are UTC or local time), `vAppDeploymentResultsPerClient`, `vAppDeploymentErrorAssetDetails`, `vAppDeploymentAssetDetails`, `v_FullCollectionMembership`, `v_R_System`, `v_CH_ClientSummary`, `v_CombinedDeviceResources`, `v_GS_COMPUTER_SYSTEM`, `v_GS_OPERATING_SYSTEM`, `v_GS_LOGICAL_DISK`, `v_GS_INSTALLED_SOFTWARE`. For deployments defined in local time, the deadline is converted according to the time zone of the Easy2Patch server. Without permission, the page shows a red "source cannot be read" warning and event **3086** (Deployment status could not be read) is written; the technical error detail is in the event, not on the screen.
- Intune: the Intune snapshot must be collected (the Intune connection is configured). If the snapshot is older than 24 hours, the data time appears yellow.
- For client architecture, operating system and disk information, SCCM hardware inventory must be on, and for the inventory version, software inventory; if they are off, causes based on these values are not shown.
