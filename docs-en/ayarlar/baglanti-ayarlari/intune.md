# Intune

[Türkçe](../../../docs/ayarlar/baglanti-ayarlari/intune.md)

The **Settings › Connection Settings › Intune** page connects Easy2Patch to your Microsoft Intune tenant with an Entra ID app registration. This page is shown with **Enterprise** and **Demo** licenses.

![Intune connection settings](../../../docs/.gitbook/assets/ayarlar-intune-baglanti.png)

## Creating the app registration automatically

The recommended way is to let Easy2Patch create the app registration; you do not need to do anything manually in the Entra admin center.

1. On the **Settings › Connection Settings › Intune** page, click **Create automatically with Microsoft**.
2. In the window that opens, choose the registration name and the lifetime of the client secret; turn on **Renew the secret automatically** if you want. The permissions to be added are listed; click **Create**.
3. Copy the sign-in code on the screen, open the Microsoft page with the **Open the Microsoft sign-in page** link, enter the code and sign in with your administrator account. The window detects the sign-in by itself.
4. Easy2Patch creates the app registration, adds the permissions, grants admin consent, generates the client secret, and fills in and stores the **Tenant ID**, **Client ID** and **Client secret** fields itself. You do not need to copy any value.

> [!NOTE]
> The sign-in code is used only for this operation; Easy2Patch does not store your Microsoft sign-in session. If the code expires, click **Get a new code**.

If there is a registration with the same name in the tenant, Easy2Patch warns you; you can still create a new registration if you want.

**Alternative: manual creation.** If you prefer, you can create the registration yourself in the Entra admin center: add the permissions below to the registration as **Application permissions** and grant **admin consent**, create a **client secret**, and enter its value in the fields below. The expiry date of a secret that you enter manually is read by Easy2Patch if the application can read its own registration ([Expiry date of the client secret](#expiry-date-of-the-client-secret)).

## Required Entra role (Global Administrator or Privileged Role Administrator)

The account that signs in to Microsoft must have the **Global Administrator** or **Privileged Role Administrator** role, because permissions and admin consent can be given with these roles. If the account has neither role, the window says "Required role missing" and asks you to get a new code with an account that has one of these roles. If the signed-in account belongs to a tenant other than the tenant in the Intune setting, you must confirm with the check box that you want to change the tenant.

## "Microsoft Azure CLI" on the Microsoft sign-in screen

While you sign in, Microsoft's screen shows **Microsoft Azure CLI** as the application name. This is expected: the sign-in is opened through a general Microsoft application, only for this setup operation. After the operation, Easy2Patch does not use or store this sign-in; in later operations it uses only its own app registration.

## Granting missing permissions

If the **Permission status** table on the page has missing permissions, click **Grant missing permissions**. The wizard adds only the missing permissions to the existing app registration and grants admin consent; existing permissions and the registration name do not change. The same role and sign-in steps apply. If the operation stops at a step, what was done is kept; when you try again, the missing items are completed. This wizard is also used to turn on automatic renewal: if the renewal permission has not been granted, automatic renewal cannot be turned on, and the wizard is run with that permission.

## Why extra permissions are not removed

If the app registration has permissions that Easy2Patch does not use, or permissions that are broader than needed, the wizard shows them under **Extra permissions**, but **does not delete any permission**. These permissions may have been added for another purpose, and removing them automatically could break your setup. If you want, you can remove the extra permissions yourself in the Entra admin center under **App registrations › this application › API permissions**.

## Required permissions

All are **Application permissions** and only read; the publishing, stop filter and secret renewal permissions are the exceptions. To see which measures depend on which permission, see [Environment score › Intune permissions](../../panel/ortam-skoru.md#intune-permissions).

**Microsoft Graph**

| Permission | What it is needed for |
|---|---|
| DeviceManagementManagedDevices.Read.All | Reads the status, compliance and operating system information of devices enrolled in Intune. |
| DeviceManagementConfiguration.Read.All | Reads device configuration, compliance and update profiles. |
| DeviceManagementServiceConfig.Read.All | Reads automatic enrollment and device enrollment settings. |
| DeviceManagementApps.Read.All | Reads Intune apps and their assignments. |
| DeviceManagementApps.ReadWrite.All | Needed to publish the prepared applications to Intune. |
| DeviceManagementRBAC.Read.All | Reads Intune role and permission assignments. |
| Policy.Read.All | Reads conditional access and authentication policies. |
| RoleManagement.Read.Directory | Reads who the administrator roles are assigned to. |
| AuditLog.Read.All | Reads the multifactor authentication registration status; it also gives permission to read sign-in logs (sensitive). |
| Device.Read.All | Reads the device records in Entra ID. |
| BitlockerKey.ReadBasic.All | Reads whether a BitLocker key exists; it does not read the key value. |
| LicenseAssignment.Read.All | Reads the tenant licenses; determines which measures apply. |
| SecurityEvents.Read.All | Reads the summary of security alerts and the Microsoft Secure Score (optional; used only by the Microsoft Secure Score report and the environment score). |
| GroupMember.Read.All | Reads the members of groups used in deployment assignments. In ring deployment, it reads the members of ring groups to determine the device count per ring and the denominator of the measurement; without the permission, device counts are not shown in the ring preview ([Ring deployment](../../yazilim-yonetimi/halkalar.md)). |
| DeviceManagementConfiguration.ReadWrite.All | Optional, selected by default in the wizard. The emergency stop and the circuit breaker do not delete the Intune assignment; they close it with a "matches no device" assignment filter created by Easy2Patch and write the old filter back on release. Without the permission, the assignment is removed, a copy is kept and it is added back on release; event 6527 is written ([Circuit breaker and stopping › Intune filter in an emergency stop](../../yazilim-yonetimi/devre-kesici.md#intune-filter-in-an-emergency-stop)). |
| Organization.Read.All | Reads the name and basic information of the tenant. |
| Application.ReadWrite.OwnedBy | Lets the application renew the client secret of its own registration only (automatic renewal). |
| User.Read.All | Reads users for user sign-in in an application shared with the Entra ID registration. |

**WindowsDefenderATP (Defender)** — optional; for the [environment score](../../panel/ortam-skoru.md)

| Permission | What it is needed for |
|---|---|
| Machine.Read.All | Reads the status of devices in Defender (environment score: Defender onboarding and health, high-risk device). |
| Score.Read.All | Reads the Defender security score (environment score: Defender reference scores). |

These permissions do not affect automatic publishing. If they are missing, only the related score measures are left out of the calculation; reading Defender requires the Defender capability in the license (Enterprise / Demo).

## Client secret lifetime and automatic renewal

Client secrets expire, and the Intune connection does not work with an expired secret. In the wizard you choose the lifetime of the secret (12 months at most); if your tenant's policy does not allow the lifetime you chose, you are asked to choose a shorter one.

While **Renew the secret automatically** is on, Easy2Patch renews the secret before it expires (you choose how many days before expiry) in two stages:

1. **A new secret is added**, tested and written to the Intune connection setting. The old secret stays valid meanwhile, so your connection is not interrupted.
2. **The old secret is deleted.** This is done **at least 25 hours after** the renewal, so that there is no interruption if some component has not yet moved to the new secret. Until the deletion happens, the page shows the note "The old secret will be deleted from Entra shortly."

This work is done by the **Automatic secret renewal (Intune)** job, which runs **every 6 hours** and can be followed on the **Logs › Jobs** page. The **Renew now** button starts the renewal right away. A new renewal does not start while the old secret of the previous renewal has not yet been deleted; try again after the waiting period. If a step fails, the old secret is kept and your connection is not affected; the reason is shown on the page and in the events. If automatic renewal is off, a warning event is raised 30 / 14 / 7 / 1 days before the secret expires.

## Expiry date of the client secret

The **Client secret** row shows the **expiry date** of the secret, not its value: "Defined · expiry date: 29 Nov 2026 (45 days left)". At 30 days or less the row is orange, and red if expired. The date of a secret created or renewed by the wizard is already known. For a secret that you entered manually, Easy2Patch reads the date from Entra itself:

1. The application reads the client secret list of its own registration from Microsoft Graph with its own identity (`GET /applications(appId='…')`, only `passwordCredentials`).
2. Every secret in the list has the **first 3 characters** (hint) that Microsoft keeps. Easy2Patch compares the first 3 characters of the stored secret with this list **only on the server** and takes the expiry date of the matching secret. The secret itself and these 3 characters are not written to the screen, events, audit or log; only the expiry date reaches the interface.
3. If the first 3 characters of several secrets are the same, the earliest expiry is shown and the date is marked as "approximate". If the registration has only one secret, that secret is used. If none matches, the date cannot be determined and the reason is shown under the row.

**When is it read?** When the date is unknown: when the page opens (at most once a day), when **Test** succeeds, after you save the secret, when you click the **Read again** button on the row (at most once every 30 seconds) and when the **Automatic secret renewal (Intune)** job runs (at most once a day). The page does not go to Microsoft every time it opens; the last known value is shown right away. The read uses the same internet egress as the application's Intune connection (the settings on the Proxy page).

**Required permission.** For the read, the app registration must be able to **read its own registration**; either of two ways is enough:

| Permission | Description |
|---|---|
| **Application.Read.All** (Microsoft Graph, application permission) | Read-only, least-privilege option. It is **not** in the wizard's permission list and is not added automatically; if needed, add it to the app registration in the Entra admin center yourself and grant admin consent. |
| **Application.ReadWrite.OwnedBy** (already in the permission list) | The application can read its own registration if it is the **owner** of the registration. This is the permission granted in the wizard with **Renew the secret automatically**; no extra action is needed. |

Without the permission the date is not shown; the row shows "The expiry date cannot be read: the app registration needs the permission Application.Read.All …" below it. This does not affect how the connection works. Other reasons: signing in to Microsoft with the stored secret fails (check the secret and run **Test**), the app registration cannot be found in Entra, Microsoft Graph did not respond (it is retried).

**Warnings.** When the date is known and automatic renewal is off, the existing warning events (3885 and 7835) are written 30 / 14 / 7 / 1 days before expiry and when the secret expires; no separate event has been added.

## Why the client secret cannot be displayed or exported

Microsoft gives the value of a client secret only once, at the moment it is created, and Easy2Patch stores it encrypted. For security reasons the value is **never shown** on the screen; the page shows only the "Defined" status and the expiry date. When settings are exported, secrets can be added only to a password-protected and encrypted file. If you have forgotten the value or want a new secret, enter a new one with **Replace** or create a new one with the wizard.

## What to do if conditional access blocks the device code

If your organization's conditional access policy blocks sign-in with a device code, the window says "Your organization blocks this kind of sign-in". You have two options:

* Ask your Entra administrator to define a **temporary exception** for device code sign-in for the **Microsoft Azure CLI** application; the exception can be removed after the setup. The wizard needs a sign-in only during setup and permission granting.
* Or create the registration in the Entra admin center with the **manual creation** method above and grant the permissions there.

## Fields

| Field | Description |
|---|---|
| **Tenant ID** | The ID of the Entra ID tenant that manages Intune (Directory (tenant) ID). Required. |
| **Client ID** | The ID of the app registration that has been granted Intune management permissions (Application (client) ID). Required. |
| **Client secret** | The value of the client secret created on the app registration. It is stored encrypted and never shown; only its status and expiry date are shown. If you created it automatically, it is filled in by itself. Required. |
| **Standalone Intune** | Turn it on if you use Intune on its own, without SCCM and WSUS; the menu is arranged accordingly. The session details are refreshed when you save. |

The **Test** button tries to sign in to the tenant, and **Save** stores the values.

> [!NOTE]
> When you add the Entra ID registration on the **Settings › General Settings › Identity** page, if you select the **Also apply these details to the Intune connection** box, the values on this page are filled in automatically ([Identity](../genel-ayarlar/kimlik.md)). The reverse is also possible: if the Intune connection is defined, the **Use Intune connection details** button in the Entra ID registration window takes the Tenant ID, Client ID and the client secret (which stays on the server) from here.

## Permission status

The **Permission status** table at the bottom of the page lists the read-only permissions that the app registration needs for the Intune, Entra ID and Defender measures of the environment score: whether each permission is **required** or **optional**, whether it is granted (**Granted** / **Missing** / **Unknown**), how many measures it enables (hover over the number to see the measure names) and whether it is sensitive. **AuditLog.Read.All** is marked as sensitive: it also gives permission to read sign-in logs.

* The **Tenant licences** line under the table shows whether the tenant has Entra ID P1/P2, Intune and Defender licenses.
* If the connection is not saved, the table is replaced by the note "Once the Intune connection is saved, the permissions are checked"; if sign-in fails, the reason is shown and the permissions are **Unknown**.
* The result is kept for 10 minutes; after you grant a permission, click **Check again**. Saving also refreshes the check.
* The list of permissions, which measures they enable and how to grant them: [Environment score › Intune permissions](../../panel/ortam-skoru.md#intune-permissions).

## Report data sync

Intune reports (Reports › Intune) are not read from Microsoft live. The **Intune report data sync** job reads Intune data (devices, policies, applications, security, update, enrollment, roles, audit log) at intervals and writes it to a separate schema (`intune`) in the Easy2Patch database; the reports run on this copy. Reading is done only with **read-only** permissions, and nothing changes in Intune. The feature requires an **Enterprise or Demo** license; if no Intune connection is saved or report sync is off, the job is skipped and the reason is shown in the **Settings › Schedule** list.

**When it runs**

| Situation | Behavior |
|---|---|
| Interval | Default **60 minutes**. If you enter **0**, the job does not run by itself and is started only manually. |
| Application startup | If the interval has passed since the last sync, it runs after the waiting period for heavy jobs after startup (about 2.5 minutes) ends. If this is turned off, the interval is counted from startup. |
| After an error | The whole interval is not waited for: it is retried after **at most 15 minutes**. While the error continues, the reports keep showing the previous snapshot. |
| At the same time | There is always only **one** run. A second one does not start while one is running; "Sync now" says it is **already running**. |
| While publishing | Because it is a heavy job, it is held while a publish is running; at most two heavy jobs run together. |
| Manual | You can run the job from the **Logs › Jobs** tab. A manual start (Sync now) is written to the audit record with the user name; if the required device permission is missing, it is reported by name right away and the sync does not start. |

**The report data section.** Sync is turned on and configured in the **Report data** section of this page; the settings are stored inside the Intune connection setting, saved with their own **Save** button (the same record as the connection fields), and saving the Intune connection (Tenant ID, Client ID, client secret) does **not reset** them. **Report data sync is ON by default** (the license and the Intune connection are still needed): installations with no stored value start syncing as soon as the connection is ready. If you turn off the **Report data sync** switch in the section and save, it stays off; the job does not run, Intune reports are not listed and **Sync now** answers that the sync is off. The old "Enabled" key that earlier versions wrote to the settings file by themselves is deliberately not read; only a value saved on purpose (on or off) counts. The link in the "Intune report data sync is off" note in the report catalog comes straight to this section.

**What is in the section**

* **Settings:** the fields in the table below; the **?** next to each one explains its limit, default and effect. A value outside the limit is not saved.
* **Last sync:** the time and status (**Success**, **Partial**, **Failed**) of the last snapshot, the number of devices read, the duration and the next sync time; the text of the last error, if any. The page shows the last known values right away and refreshes them in the background; while a sync is running it updates itself every few seconds.
* **Sync now:** starts the sync right away (needs write permission for Settings › Schedule). The button waits while there are unsaved changes, because the sync runs with the saved settings. If it is rejected, the reason is shown: already running, Intune connection missing, sync off or required device permission missing (with the permission name).
* **Sync history:** the recent runs (start, started by, status, duration, devices, requests); clicking a row shows the steps of that run in **Result by step**. A step skipped for a missing permission shows **Permission missing: <permission name>**, and the missing permissions are summarized above the list; a step turned off by a setting shows **Switched off by a setting**.
* **Permission status › Report data permissions:** the Microsoft Graph resources read by the Intune reports are probed by reading a single row: **Readable**, **Permission missing** (with the name of the missing permission), **Not in tenant** (for example no Autopilot license; this is not an error). Each row shows the reports that the resource feeds.

| Setting | Default | Meaning |
|---|---|---|
| Report data sync | **On** | While off, the job does not run (including manual start) and the reports show the last snapshot. |
| Sync interval (minutes) | 60 | 0 – 1440. 0 means manual sync only. |
| Sync at startup when overdue | On | Syncs when the application starts if the interval has passed. |
| Devices to read | Windows | Windows 10, 11 and Server; if All platforms is selected, the other platforms are read too. |
| Read device details | On | Hardware, Defender and detected software are read per device. While off, the tenant-wide software list is used. |
| Read app installation status | On | The per-device installation status of every assigned app is read. |
| Read administrator actions (audit log) | On | Intune administrator operations are read. |
| Audit log period (days) | 30 | 1 – 365. |
| Device history retention (days) | 180 | 30 – 730. Trend charts cover this period. |
| Request timeout (seconds) | 100 | 15 – 600. The time allowed for a single Graph request. |


**Required permissions (report data)**

For each permission, Easy2Patch sends a one-row probe request (`$top=1&$select=id`) and returns the result as the **report data probes** of the **Permission status** check. If a permission is missing, the related step is skipped, the snapshot completes **partially** and only the reports that depend on that permission show missing data; the other reports work.

| Probe | Permission | Reports affected if missing |
|---|---|---|
| Managed devices | DeviceManagementManagedDevices.Read.All | All (required; if missing, the sync does not start) |
| Compliance policies | DeviceManagementConfiguration.Read.All | Compliance, configuration, security, update |
| Applications | DeviceManagementApps.Read.All | Application, 3rd-party |
| Autopilot | DeviceManagementServiceConfig.Read.All | Enrollment, assets, stale devices |
| Roles | DeviceManagementRBAC.Read.All | Inventory › RBAC tab |
| Entra devices | Device.Read.All | Stale devices, enrollment coverage |
| Users | User.Read.All | Users and devices, weekly action (department) |
| Groups | GroupMember.Read.All or Group.Read.All | Assignments |
| Microsoft Secure Score | SecurityEvents.Read.All (optional) | Only the **Microsoft Secure Score** report; if missing, the **Data status** section of the report shows "Permission missing" and the permission name |

The **Endpoint Analytics** report (startup time, blue screen, application stability) needs no extra permission: it is read with the managed device permission (DeviceManagementManagedDevices.Read.All). If Endpoint Analytics is not enabled in the tenant or there is not enough data, the report shows empty scores.

Permissions are given as **Application permissions** and require admin consent; see [Granting missing permissions](#granting-missing-permissions) above for how to grant them. The probe result and the snapshot step results (step, duration, rows read, missing permission name) also appear as events under **Logs**.

**If user records come back with only the identity:** if the primary users of devices are read but the UPN, name and account status come back empty, the **Primary users** step is **Partial**. Easy2Patch determines the reason by looking at the application permissions in the access token:

* If the token has no permission to read users (User.Read.All, User.ReadWrite.All, Directory.Read.All or Directory.ReadWrite.All), the step and event 3380 report **User.Read.All** as the missing permission. Add this permission to the app registration as an **Application permission** and grant admin consent. Easy2Patch reuses the access token until it expires (Entra default: 60–90 minutes); the fields are filled in the sync after the token has been renewed.
* If the permission is in the token, the reason cannot be determined; the step message suggests checking the Graph response. In this case event 3380 says "some steps returned incomplete data".
* If Graph rejects a user or group read without giving a scope list (403 "Insufficient privileges"), the step is **Skipped** and reports the expected permission as the missing one: **User.Read.All** for users, **GroupMember.Read.All** for groups. If the token already has a permission that covers this read (for example **Directory.Read.All**), no permission name is written; the rejection comes from another reason (for example a conditional access policy), and the step message shows Graph's response. The tables of a skipped step are written empty (previous data is kept only for a **Failed** step); in this case event 3380 says "some steps were rejected by Graph or skipped".

Event 3380 writes the steps that could not be completed with their technical names (for example `users`). The same step appears with its translated name in the **Report data › Result by step** list (for example **Primary users**); the detailed message of the step is there too. `snapshot-info` is not in this list: it means that the sync data was written but the snapshot time and freshness information could not be written to the database. The reports show the new data, only the "last sync" time stays old; check the Easy2Patch database connection, and the next sync tries again.

**Sync events**

The messages are written in three languages and can be understood on their own in a SIEM: event, object, result, action to take.

| Event | ID | When |
|---|---|---|
| Intune report data synchronized | 1380 | All steps completed; the reports show the new snapshot |
| Intune report data partially synchronized | 3380 | A permission is missing or some steps could not be completed; the message gives the names of the incomplete steps, the name of the missing permission, the affected report and the action to take |
| Microsoft Graph throttled Intune requests | 3381 | Ten or more requests were delayed by Microsoft; consider lengthening the sync interval |
| Intune report data could not be synchronized | 5380 | Reading failed; the data did not change, the reports show the previous snapshot (its time is in the message) |
| Intune report data could not be synchronized for the first time | 5381 | The first read failed; since there is no snapshot yet, the Intune reports stay empty |
| Dashboard Intune inventory refreshed from the snapshot | 1382 | The home page's Intune inventory was rewritten from the snapshot (detail line) |
| Dashboard Intune inventory source changed | 1383 | The home page's Intune inventory switched to the snapshot or to the old direct read; the message gives the new source and the reason (once, only on change) |
| Dashboard Intune software inventory kept | 3382 | The "Software found on devices" step could not be completed (usually a missing permission); the home page's software inventory was not deleted, the previous content is shown |

The failure message states the reason (for example the client secret was rejected, the application identity was not found, a permission is missing, a timeout, the network or proxy, the database) and what to do.

### Intune numbers link to reports

The Intune numbers on the home page, in the software lists and in the detail drawer are links to the Intune report that lists the rows of that number:

| Number | Report that opens |
|---|---|
| Third-party patch compliance card (Intune source): up-to-date / old version / unknown installs | **Intune – 3rd-Party Product – Devices** (old version = Required + Failed + Pending Install) |
| Third-party patch compliance card device chip, Inventory card (Intune inventory only) | **Intune – Devices** |
| Software list and drawer, Intune deployment status (installed, required, failed, in progress, not applicable, error code) | **Intune – Application – Devices** (with installation status and error code) |

The link needs the report viewing permission and an Intune license. **If there is no report data (snapshot)** — the connection settings are missing, report data sync is turned off or the first sync has not been done — the number stays plain text instead of a link, and the small **i** icon next to it states the reason; the icon takes you to the **Report data** section (if you have permission to see the settings page). This way no empty or misleading list opens.

Intune numbers that are not linked: "N devices" in the product rows and the inventory total in the software list (the report cannot be filtered by software identity), the Remediation card and the KEV box (SCCM and Intune are counted together; the Remediation card is based on the CVE mapping of the product line, and the installed version row of the KEV box on the installs of both sources; the Intune-specific equivalent is the **Intune – 3rd-Party Vulnerabilities** report) and the Intune group member count.

### Where the Intune inventory on the home page comes from

The Intune numbers on the home page (dashboard) — Intune managed devices, Intune devices in license usage, the installed device counts of third-party products in Intune and the patch compliance cards — are filled from one of two sources:

| Situation | Source |
|---|---|
| Report data sync is **on** and the last snapshot is **fresh** | **Intune report data (snapshot).** After every successful sync the dashboard inventory is rewritten from the snapshot: one row per device and one row for every software on each device (with the real Intune device ID). The number on the home page and the row count in the Intune report come from the same source. In this case the inventory collection job does not read Intune from Microsoft Graph separately. |
| Report data sync is **off**, there is no snapshot yet or the snapshot is **old** | **Old direct read.** The inventory collection job reads Intune devices and software from Microsoft Graph as in earlier versions; the behavior does not change. |

The period for being considered **fresh**: 3 times the sync interval, at least 24 hours (24 hours if the interval is 60 minutes, 36 hours if it is 12 hours); 7 days with manual sync only. If sync stops, the dashboard returns to the old direct read by itself and the data does not freeze. Every time the source changes, the **Dashboard Intune inventory source changed** (1383) event is written once.

Differences and limits:

- With the snapshot source, the software inventory covers **all Intune devices** (the same as the reports); the old direct read read only the software of compliant devices. For this reason installed device counts may rise after the switch.
- Device and software rows are taken only from **Windows** devices (the same as the old read).
- If the **Device hardware details** setting is off, software comes as aggregate rows without a device from the tenant-wide list (the same format as the old read); in this case the per-product device list report stays empty.
- If the **Software found on devices** step cannot be completed because of a missing permission or an error, the software inventory is **not deleted**, the previous content is still shown, and the **Dashboard Intune software inventory kept** (3382) event writes the reason and the missing permission. The device rows are still refreshed.
- SCCM and WSUS rows are not touched; if the same device is in both SCCM and Intune, it is counted once by device name (without the domain part).

## App registration and client secret events

The app registration wizard and the client secret rotation write every step as an **event**; the events go to the Logs screen, the log file, the Windows Event Log and the SIEM ([Event catalog](../../kayitlar/olay-katalogu.md#connection)). No event contains the value of the client secret or a token; only the secret ID, dates, application / tenant ID, permission names and counts are written.

| Event | ID | When |
|---|---|---|
| Intune app registration created | 1885 | The wizard completed the new registration |
| Permissions added to the app registration | 1886 | "Update" granted the missing permissions |
| Client secret rotation completed | 1889 | The new secret was added, tested and written to the setting |
| Old client secret deleted | 1892 | After the rotation the old secret was removed from Entra |
| Intune client secret about to expire | 3885 | 30 / 14 / 7 / 1 days before, while automatic rotation is off |
| Old client secret could not be removed | 3886 | The new secret is in use; the old one stays valid until its own expiry and is retried on the next run |
| Required Intune permission missing | 3887 | Some of the permissions required on the app registration have not been granted |
| App registration could not be created / updated · Permission could not be granted | 5885 · 5886 | The wizard stopped at a step · admin consent could not be given |
| Client secret rotation failed (old secret kept) | 5887 | The old secret continues to be used; the reason is in the event |
| Intune client secret expired | 7835 | The Intune connection does not work; create a new secret |

There are ready-made alert rules for these events ([Alert rules](../uyarilar/uyari-kurallari.md)): **Intune client secret about to expire**, **Intune client secret rotation failed**, **Intune client secret expired**, **Required Intune permission missing** and **Old Intune client secret could not be removed**. The rules are shown only with licenses that include Intune; you choose the channel (e-mail, Teams, notification bell) and the recipient when you create the rule.

## Common problems

| Symptom | Possible cause |
|---|---|
| Renewal says "the old secret has not been deleted yet" | The waiting period of the previous renewal (at least 25 hours) has not passed; try again later. |
| Renewal says "Signing in to Microsoft failed" | The app registration or the client secret is invalid, or a permission is missing; run the **Grant missing permissions** wizard. |
| Renewal says "the new secret could not be verified" | The new secret could not be tested; the old secret was not deleted and your connection is not affected. Wait a while and try again. |
| "The expiry date cannot be read …" next to the client secret | The app registration cannot read its own registration (it needs **Application.Read.All**, or **Application.ReadWrite.OwnedBy** as the owner), or signing in with the stored secret fails; for details see [Expiry date of the client secret](#expiry-date-of-the-client-secret). |
| The test fails with the "Intune sign-in failed" event | The Tenant ID / Client ID is wrong, the ID of the client secret was entered instead of its value, or the secret has expired. |
| The group list is empty or "The list could not be read from the server" | The app registration was not granted the permission to read groups, or admin consent is missing. |
| Publishing fails while uploading to Intune | The application management permission is missing; the details are on the **Logs › Publish** tab. |
| Your organization reaches the internet through a proxy | Fill in the **Proxy** page for access to `graph.microsoft.com` and `login.microsoftonline.com` ([Proxy](../genel-ayarlar/proxy.md)). |

With the ready-made "Intune sign-in failed" alert rule you are informed about this situation automatically ([Alert rules](../uyarilar/uyari-kurallari.md)).
