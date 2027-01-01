# Process conflict

[Türkçe](../../../docs/ayarlar/dagitim-ayarlari/process-cakismasi.md)

The **Settings › Deployment Settings › Process Conflict** page sets the **default** for what happens if the product's process is running on the user's computer during an update. The values here apply to all products that have no custom setting at product level, and to the SCCM and Intune channels (WSUS has a separate setting, see below). For products with a custom setting, that setting applies; the values on this page do not apply to those products. General explanation of the concept: [Process conflict](../../yazilim-yonetimi/process-cakismasi.md).

![Process Conflict settings](../../../docs/.gitbook/assets/ayarlar-process-cakismasi.png)

## Settings

| Field | Default | Limits | Description |
|---|---|---|---|
| **Who handles process conflicts? · SCCM applications: Easy2Patch (E2PDTTool)** | On | — | Visible only with **Confirm**. When on, E2PDTTool in the installation script asks the user with the E2PUI window. |
| **SCCM applications: SCCM (Install behavior)** | Off | — | Visible only with **Confirm**. When on, the process list is written to the Install Behavior of the SCCM deployment type and SCCM does the closing. If selected together with Easy2Patch, SCCM closes first, and E2PDTTool steps in if the process is still running or runs again. At least one of the two boxes must be selected. |
| **Automatically close running executables** | On | — | Visible only with **Confirm** and when **SCCM** is selected. The "Automatically close any running executables you specified on the install behavior tab" option of the deployment; when off, Software Center waits for the user to close them. |
| **Intune applications and updates: Easy2Patch (E2PDTTool)** | On | — | Intune has no native equivalent; with **Confirm** it is always selected and cannot be turned off. |
| **Default behavior** | Disabled | — | **Disabled — no process check** (the user sees nothing), **Kill — the process is closed, the update continues** (no window is shown to the user and nothing is asked), **Confirm — the user is asked**. What the user sees in each combination: [What does the end user see?](../../yazilim-yonetimi/process-cakismasi.md#what-does-the-end-user-see) |
| **Confirm wait time (seconds)** | 60 s | 30–3600 | Only with **Confirm**. The countdown time of the confirmation window. If the user does not respond within this time, the action in the **When the time runs out** field is applied. |
| **When the time runs out** | Kill and update | — | Only with **Confirm**. **Kill and update** (the process is closed and updated) or **Skip this time** (the update is left to the next attempt). |
| **Process kill timeout (seconds)** | 60 s | 60–300 | The process first receives a polite request to close; if it does not close within this time, it is forcibly terminated. Do not set it too short, to reduce the loss of unsaved data. |
| **Defer installation if the session is locked** | Off | — | Only with **Confirm**. If the session of the conflicting process is locked, the user cannot see the warning. When on, the process is not touched in this case, nothing is installed and it is left to the next attempt; if there is no conflict, installation proceeds normally. When off, the selected behavior is applied in a locked session too. |
| **Message shown to the user** | Ready-made text | At most 500 characters | Only with **Confirm**: the text shown in the confirmation window (Kill shows nothing to the user). The default text that you do not change is saved in the language of this screen. |
| **Allow postpone** | Off | — | Only with **Confirm**. When on, the user can postpone the update a certain number of times. **Kill** has no postponing: the user is not asked anything. |
| **Max postpone count** | 3 times | 1–10 | The maximum number of times the user can postpone the update. |
| **Postpone wait (minutes)** | 30 min | 5–60 | The time after each postponement until the warning is shown again. |
| **After the last postpone** | Kill and update | — | When the postponements are used up: **Kill and update**, **Skip this time** or **Confirm (no postpone)**. |

What happens for each behavior (SCCM and Intune):

* **Disabled:** nothing is done on either side; the SCCM Install Behavior list is written empty. The other fields are dimmed and cannot be changed.
* **Kill:** E2PDTTool closes the running process without showing or asking anything, and installs. The user sees the **Update in progress** window only if they try to reopen the application while installation is running. The "Who handles process conflicts?" boxes, automatic closing, postponing and locked session options are hidden; nothing is written to the SCCM Install Behavior.
* **Confirm:** the "Who handles process conflicts?" boxes are visible. If **Easy2Patch** is selected, E2PDTTool asks with the E2PUI window; if **SCCM** is selected, the process list is written to the Install Behavior, SCCM does the closing and the user sees the Software Center window; if both are selected, both run. At least one must be selected. If the conflicting process is not running in a user session, it is closed and installed without asking.

**Postpone wait** is 5–60 minutes. Values larger than 60 saved by older versions are used as 60 minutes in publishing and are listed as a warning on the page.

License: the SCCM and Intune "who handles" fields are not returned and cannot be changed without the related license (the API returns 403 `license_capability`).

Combinations of the boxes, a comparison of the two methods and the upgrade note: [Who handles process conflicts?](../../yazilim-yonetimi/process-cakismasi.md). In the WSUS channel, E2PDTTool always handles the conflict; the WSUS setting is stored separately.

The confirmation time and postpone values on this page also apply to the **Ask the user** option for Store apps ([Store Apps](../../yazilim-yonetimi/store-uygulamalari.md#when-the-app-is-open)).

## After saving

The settings apply to **new publishes**. For the change to take effect in SCCM/Intune applications that are already published, use **Resend** on the product row. After **Save**, the same warning is shown as a notification. The WSUS card is outside this scope: a setting changed for WSUS is reflected only when the current version is resent with a new identity (see below).

## Why did the window not appear?

* **No window appears if the conflicting application is not open.** E2PDTTool asks only while the conflicting process is running; for example, if 7-Zip is closed, the installation is silent.
* **If an old Install Behavior list remains in SCCM**, Software Center closes the application itself first and the Easy2Patch window does not appear. Solution: **Resend (overwrite)** on the product row. When Easy2Patch is alone, the list is written empty and the window appears. Versions before the fix of 2026-12-24 wrote the process name from the catalog to this list even when only Easy2Patch handled the process conflict; therefore the list may also be filled in applications published with those versions.

## Who can change it?

* **Application Manager**, **Intune Manager** and **Administrator** change the SCCM and Intune values (the form at the top of the page); **Update Manager** can only view this form.
* **Update Manager** and **Administrator** change the **WSUS updates** card; **Application Manager** and **Intune Manager** can only view the card.
* **Read-Only** can only view both sections. In a section you cannot change, a read-only note is shown and the **Save** button is not shown; the server rejects a request to save that section with 403.

## WSUS updates

WSUS has a separate setting; it is stored **independently** of the SCCM and Intune values and is edited on the **WSUS updates** card on the page. The WSUS row in the "Who handles process conflicts?" section always shows **Easy2Patch (E2PDTTool)**; WSUS has no alternative like the SCCM Install Behavior. Setting it to **Disabled** means "no check"; E2PDTTool is still inside the package and runs the vendor's installation without a conflict check.

| Field | Default | Limits | Description |
|---|---|---|---|
| **WSUS behavior** | Disabled | — | **Disabled:** no check is done; E2PDTTool runs the vendor's installation directly. **Kill:** the running process is closed without asking, no window is shown to the user, the update continues. **Confirm:** a message with a countdown is shown to the user; when the time runs out (or the user clicks **Close now and update**), the process is closed and the update is installed. |
| **Countdown (seconds)** | 60 s | 10–300 | Only with **Confirm**. The countdown of the confirmation window. |
| **Wait after closing (seconds)** | 60 s | 10–300 | The time waited after the close request is sent to the process, before it is forcibly terminated if it does not close. |

**WSUS has no postponing.** Postponing, blocking in a locked session and the in-process postpone loop are deliberately not offered for WSUS; these fields are not shown on the WSUS card, and the server rejects them if they are in a request (`wsus_postpone_not_supported`). The reason: with WSUS, the update is installed by Windows Update Agent; installation is a single pass, and a postponed installation appears on the client as a half-finished operation (timeout, retry conflict). Version 3.x had no postponing for WSUS either. Therefore conflict resolution in WSUS is only of the close-and-install kind.

Because the default is **Disabled**, existing general and per-product settings do not suddenly take effect in WSUS after an upgrade. In every WSUS publish (the only exception: metadata-only publishing, where content does not go into the CAB), the update package (CAB) contains E2PDTTool, the settings file (appInfo) and the interface component (E2PUI) next to the vendor installer; the installation command is always E2PDTTool, and the vendor's silent installation parameter is carried in the settings file (same as 3.x). The behavior setting determines only the content of the settings file: with **Disabled** the process list is empty, with **Kill** / **Confirm** the process list and the times are included. Before publishing, the presence of the E2PDTTool and E2PUI files and (on a package installation) their SHA-256 hash are checked; with a missing or mismatched tool, the WSUS publish run does not start (event: tool could not be copied, suggestion: repair the installation). WSUS packages published without the tool before this version are not refreshed in bulk; a package sent with a new identity by the product's next version or a customization change contains the tools. Return codes 0 / 1707 are treated as success, 3010 / 1641 as success + restart, 1603 / 1618 as error. When the behavior or a time changes, only the current version is resent with a new identity; existing packages in WSUS do not change. Manually built software update groups do not receive the new identity; automatic deployment rules (ADR) do.

**Emergency shutoff:** if the `HKLM\SOFTWARE\Policies\Easy2Patch\DtTool\Bypass` key on the client (which can be deployed with Group Policy) is on, E2PDTTool runs the vendor's installation without a conflict check. (The key comes with the new version of E2PDTTool.)

WSUS setting at product level: **Product customization › WSUS tab › Process conflict (WSUS)**; see [Who handles process conflicts?](../../yazilim-yonetimi/process-cakismasi.md).

### Placeholders in the message

You can add the following placeholders to the message (by clicking the tags under the field). They are filled with real values at the time of sending:

| Placeholder | Value |
|---|---|
| `{product}` | Product name |
| `{version}` | Version |
| `{processes}` | Running processes |
| `{deadline}` | Deadline |
| `{postponesLeft}` | Postponements left |

Default Turkish text: "{product} güncellenecek. Güncellemeyi engelleyen açık uygulamalar var: {processes}. Çalışmanızı kaydedip uygulamaları kapatın."

## End-user dialog preview

The preview on the right side of the page shows, with a sample product, the window the user will see with the settings you selected: product name, message, running processes, the automatic action countdown and the same buttons as the real window in the SCCM / Intune channel: **Close applications** and (if postponing is on) **Postpone (N)** with the remaining count. In the WSUS window the only button is **Close now and update**; there is no Postpone. If the behavior is **Disabled**, the text "Disabled — no process check" is shown instead of the preview; if it is **Kill**, "Kill — the process is closed, the update continues": with Kill no window is shown to the user, so there is no window to preview.

## Recommendations

* Use **Confirm** and **Allow postpone** for products where users may have documents open (office software, browsers).
* **Kill** is enough for tools that run in the background and that the user does not interact with.
* To avoid postponing the update forever on computers that stay locked for a long time, consider the **Defer installation if the session is locked** option together with the frequency of your plans.
* A setting change is added to the package at publish time; to reflect it in SCCM/Intune applications published earlier, use **Resend** on the product row.
