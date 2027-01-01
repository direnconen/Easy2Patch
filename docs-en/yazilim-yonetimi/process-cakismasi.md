# Process conflict

[Türkçe](../../docs/yazilim-yonetimi/process-cakismasi.md)

If the process of an application is running on the user's computer while that application is being updated, the installation can fail or require a restart. Easy2Patch adds to the packages it publishes a step that checks this right before installation. You decide what is done.

> [!NOTE]
> In this guide and on the product screens, the term **process** is used for operating system processes (for example `chrome`, `notepad++`).

## Behaviors

| Behavior | What happens on the client? |
|---|---|
| **Disabled** | No process check is done; the installation starts even if the application is open. |
| **Kill** | Nothing is shown to or asked of the user. A request to close is sent to the conflicting process first; if it does not close within **Process kill timeout**, it is forcibly terminated and the update continues. E2PDTTool does the closing on every channel; postponing and postponing in a locked session do not apply. |
| **Confirm** | A window opens in the user's session. The user can close the application and update immediately (**Close applications** in SCCM / Intune, **Close and update now** in WSUS) or, if allowed, postpone the update (**Postpone**). If the user does not answer in time, the action in the **When the time runs out** option is applied. If the conflicting process is not running in a user session (for example nobody is signed in during a night deployment or the process is a service), there is nobody to ask, so the process is closed without asking and the installation is done. |

## What does the end user see?

| Behavior · choice | Channel | What does the end user see? |
|---|---|---|
| **Disabled** | All | Nothing. The installation starts even if the application is open. |
| **Kill** | SCCM, Intune, WSUS | **No window is shown, nothing is asked.** The application is closed, the installation is done. There is no postponing, no postponing in a locked session and no message; because nothing is written to SCCM Install Behavior, the Software Center window does not appear either. The only exception: if the user tries to open the application again while the installation is running, the **Update in progress** window appears and the application does not open. |
| **Confirm · Easy2Patch** | SCCM, Intune | The Easy2Patch confirmation window (message, running processes, countdown, **Close applications**, **Postpone (N)** if postponing is on). If the conflicting process is not running in a user session, it is closed without asking; if the session is locked, it depends on the **Defer installation if the session is locked** setting. The **Update in progress** window on an attempt to reopen while the installation runs. |
| **Confirm · SCCM only** | SCCM | Software Center's own window (SCCM's fixed text). No Easy2Patch window, no reopen blocking. |
| **Confirm · both** | SCCM | First the Software Center window; if the application is still or again running, the Easy2Patch confirmation window. The **Update in progress** window on an attempt to reopen while the installation runs. |
| **Confirm** | WSUS | An Easy2Patch window with a countdown, a single **Close and update now** button, no postponing. If the conflicting process is not running in a user session, it is installed without asking. The **Update in progress** window on an attempt to reopen while the installation runs. |

> [!WARNING]
> **Packages published before this version:** In earlier versions the user could still see a window in these cases: when **Kill** was selected and **Allow postpone** was on (in the general setting or in the product's own setting), the Easy2Patch confirmation window opened; when **Kill** or **Disabled** was selected and **SCCM (Install Behavior)** was checked on the SCCM channel (in installations whose general behavior was Disabled at upgrade, this box had been checked automatically), the Software Center window could appear. These packages work with the old behavior until they are published again. For the new rule to apply on the client, publish the product again: a new version, overwrite or **Resend (overwrite)** rewrites the settings file of the package and the Install Behavior. Deployment-only operations (**Deploy**, ring stages) do not change the package; they only set the automatic closing option of the deployment according to the new rule.

The confirmation window contains the product name and version, the message to show the user, the running processes, the countdown for automatic action and the remaining postpone allowance. You can see how the window looks in the **End-user dialog preview** section of the **Settings › Deployment Settings › Process Conflict** page.

### The window the user sees

The window opens in the user's session, above other windows. At the top are the Easy2Patch logo, the heading "**<Product> will be updated**" and the version. Below are the message written by the administrator (scrollable if long), the running processes (at most 8; the rest as "+N") and a ring-shaped countdown.

| Channel | Buttons | Note |
|---|---|---|
| **SCCM / Intune** | **Close applications**, **Postpone (N)** | **Postpone** is shown only when there is permission to postpone and allowance left; the number in parentheses is the remaining postpone allowance. In this case the deadline is also shown if defined. |
| **WSUS** | **Close and update now** | A single button, no postponing. When the time runs out, the applications are closed automatically and the update starts. |

If the open applications were found by themselves for a product with an empty process list (the **If the list is empty** section below), programs that use the product's files but do not run from the product's folder are listed in a separate, faded section at the bottom of the window with the heading "**These programs also use the product and will not be closed**". These programs are not closed in any behavior.

The window opens in Turkish, English or German according to the Windows interface language of the client (English for other languages). The message written by the administrator is not translated. The window follows the light / dark application theme of Windows.

If the user tries to open the application again while the update is running, the "**Update in progress**" window is shown in the same design and the application does not open. When the update finishes, the application can be opened again. This blocking applies in both **Kill** and **Confirm** when E2PDTTool handles the process; it does not apply in **Disabled**, when only SCCM handles the conflict, or to processes found by themselves.

## Who handles process conflicts? (Easy2Patch / SCCM)

The choice is meaningful only with the **Confirm** behavior. With **Kill** the boxes are hidden and E2PDTTool always does the closing (nothing is written to SCCM Install Behavior); with **Disabled** neither side checks.

With **Confirm**, users can be asked in two ways for applications deployed with SCCM. You choose which one (or both) is used with the **Who handles process conflicts?** check boxes: **Easy2Patch (E2PDTTool)** (default) and **SCCM (Install Behavior)**. At least one must be selected.

### Comparison of the two methods

| | Easy2Patch (E2PDTTool) | SCCM (Install Behavior) |
|---|---|---|
| **Where does it run?** | In the installation script, right before installation (E2PDTTool). | In the SCCM client, before installation starts (the list on the **Install Behavior** tab of the deployment type). |
| **What does the user see?** | The Easy2Patch window: message, running processes, countdown, **Postpone** and **Close applications**. | The Software Center window: "Save your work… The following applications will be closed if they are running: …" (when automatic closing is on) or a request to close the applications. |
| **Behavior** | Kill / Confirm / Disabled; timeouts from the Process conflict setting. | SCCM's own behavior; the **Automatically close running executables** option in the deployment. |
| **Postponing** | Available (count and duration are set). | Not available. |
| **Message** | Customizable, with placeholders. | SCCM's fixed text. |
| **Locked session** | Can be postponed with **Defer installation if the session is locked**. | The behavior of the SCCM client. |
| **Channels** | SCCM, Intune and WSUS (a separate setting for WSUS and without postponing; below). | SCCM only. |

### What happens by behavior and choice? (SCCM channel)

| Behavior · choice | Install Behavior of the deployment type | Deployment: automatically close running executables | Installation script (E2PDTTool) |
|---|---|---|---|
| **Kill** (choice ignored) | Written empty. | Off. | Closes and installs without asking. |
| **Disabled** (choice ignored) | Written empty. | Off. | No conflict check. |
| **Confirm · Easy2Patch only** (default) | Written empty. | — | Asks with the E2PUI window (can be postponed if postponing is on). |
| **Confirm · SCCM only** | The process list is written. | According to the setting (on by default). | Does not touch the process; SCCM does the closing. |
| **Confirm · both** | The process list is written. | According to the setting (on by default). | Backup: SCCM closes the applications first; if the process is still or again running, E2PDTTool asks. If the process is not running, no second window appears. |

In earlier versions both boxes could be left empty; in this version such records are carried over with **Easy2Patch** selected. If the behavior is customized at product level (the product's Process conflict setting), the table applies with the product's behavior.

The process list written to SCCM: the deployment type process in the catalog and the process list of the product (the product's **Custom setting** list, otherwise the catalog list); names are written with the `.exe` extension. In deployments recreated with **Resend**, the automatic closing option is set according to the behavior and choice of the product (off with **Kill** and **Disabled**); deployments preserved while **Keep existing deployments** is on and deployments copied from the previous version keep their own setting.

There is no local counterpart in **Intune** channels: only **Easy2Patch (E2PDTTool)** exists and it is always selected with **Confirm**. On the **WSUS** channel, E2PDTTool always handles the conflict (the row only informs, it has no box); the tool goes into every WSUS package, and what turns the behavior off or on is the separate WSUS setting.

### Where is the choice made?

1. **General setting:** At the top of the **Settings › Deployment Settings › Process Conflict** page, per channel (SCCM: two boxes + automatic closing; Intune: the Easy2Patch box).
2. **Product setting:** In the **Product customization › Process conflict** section, per channel tab. Each box shows its effective value with a source badge (**General setting** / **Customized**); **Back to inherited** returns to the general setting. If Easy2Patch does not handle it on that channel, the E2PDTTool fields are not shown on that tab. On the SCCM channel, if only SCCM handles the conflict, the **SCCM Install Behavior process names** field stays visible: with the general setting it shows the catalog names read-only (with a **Catalog** badge); in the product's own setting the names can be edited. The change is saved with the single **Save** button of the window.

The choice is applied at publishing and written to the rule record of the send as **Process conflict handler** (Easy2Patch / SCCM / Easy2Patch + SCCM / Off) with its source ([Which rules was it sent with?](gonderim-kurallari.md)).

> [!WARNING]
> **Upgrade note:** In earlier versions the process name in the catalog was written to the Install Behavior of the deployment type at every SCCM publish, and the E2PDTTool check ran at the same time (the user could see both Software Center's "Save your work…" window and the Easy2Patch window). With this version the default is **Easy2Patch only**: at the next publish of a product (new version, overwrite or **Resend**) the Install Behavior list is written empty. If you want the old combined behavior, check the **SCCM (Install Behavior)** box too (both). Applications published earlier do not change until the next publish; task sequences are not touched.

## Locked session

Applies only with **Confirm** (**Kill** closes without asking in a locked session too). If the session in which the conflicting process runs is locked, the user cannot see the warning. While **Defer installation if the session is locked** is on, in this case the process is not touched, the installation is not done and is left to the next attempt; if there is no conflict, the installation is done normally. When off, the selected behavior applies in a locked session too.

## Levels of the setting

Process conflict is set at two levels:

1. **General setting:** the **Settings › Deployment Settings › Process Conflict** page. It applies to all products without a custom setting ([Process conflict settings](../ayarlar/dagitim-ayarlari/process-cakismasi.md)).
2. **Product setting:** the **Custom settings › Process conflict** tab of the product. You can choose **Use general setting**, **Custom setting** or **Off**. When a custom setting is selected, changes in the general setting do not apply to that product ([Custom settings](ozel-ayarlar.md)).

The product setting applies to publishes of the product **on the SCCM and Intune channels**. The Updates (WSUS) channel has a separate setting at product level: the **WSUS channel** section below.

## WSUS channel

The **Product customization › WSUS tab › Process conflict (WSUS)** section has three options: **Use general setting** (the WSUS setting on the Process Conflict page applies), **Custom setting** (**Disabled**, **Kill** or **Confirm**; countdown and wait after closing 10–300 s, the general value if left empty) and **Off** (no check for this product). The SCCM / Intune process conflict section is not shown on this tab.

WSUS has **no postponing and no "defer if the session is locked"**: in WSUS the Windows Update Agent installs the update in one go and a postponed installation appears on the client as a half-done operation; therefore the only solution is close-and-install (details: [Process conflict settings](../ayarlar/dagitim-ayarlari/process-cakismasi.md)). The default is **Disabled**. The "apply to later versions too" rule applies to this section as well.

Emergency off on the client: if the `HKLM\SOFTWARE\Policies\Easy2Patch\DtTool\Bypass` key is set, E2PDTTool runs the vendor installation without checking (comes with the new version of E2PDTTool).

## Store apps

For Store (MSIX) apps, the behavior is determined not by the **Disabled / Kill / Confirm** choice but by the product's **When the app is open** field ([Store apps](store-uygulamalari.md#when-the-app-is-open)). Only the **Ask the user** option uses the settings on this page: the confirmation time, postpone permission, postpone count and duration, action after the last postpone and the **Defer installation if the session is locked** setting are taken from the general values on the **Settings › Deployment Settings › Process conflict** page. The end user sees the same confirmation window as **Confirm · Easy2Patch** on the SCCM and Intune channels.

* The name of the process to close is not in the Store catalog; it is read from the application manifest of the package. If the name cannot be read, **Update when the app closes** is applied instead of **Ask the user**.
* If the user postpones the update after being asked, the installation ends with code 1602; if the open application cannot be closed or the package is in use, it ends with code 1618. Both are tried again later.
* Closing is not forced for actively exploited (KEV) vulnerabilities; this is the same as the behavior in classic products.

## Which processes are checked?

For each catalog product, the process names to check are defined in the catalog. In the product setting you can change the list by selecting **Custom setting**: type the names without extension and separated by commas (for example `chrome, notepad++`); even if you type the `.exe` extension, it is removed when saved.

### If the list is empty: open applications are found by themselves

If there is no process name in the catalog or in the product's custom setting and the behavior is **Kill** or **Confirm**, the deployment tool finds the open programs of the product itself before installation, repair or removal. If the list is filled, only the names in the list are checked; with **Disabled**, **None**, the "only SCCM handles process conflicts" choice and the emergency off key (GPO), no automatic finding is done.

1. The product folder is taken from the uninstall record on the client: the installation folder, otherwise the folder of its icon, otherwise the folder of the uninstaller. If the product is not installed yet (first installation), no finding is done.
2. If the folder is a shared folder, no finding is done and it is only written to the log: drive root, the Windows folder and below, Program Files roots, Common Files, ProgramData root, user folders, network paths, or a folder that is the same as or contains the installation folder of another product.
3. With Windows's "files in use" method (Restart Manager), programs that use files in the product folder are found and split into two lists:

| List | Who is in it | What happens |
|---|---|---|
| **To be closed** | Processes whose program is in the product's own folder and that run in a user session | The behavior in the setting is applied (confirmation window, postponing, termination, WSUS countdown). Closing is done not by process name but with that process itself: a program with the same name in another folder is not closed. The "do not let it open" blocking during installation does not apply to these programs. |
| **Information only** | Programs that run from another folder and use the product's files (for example Explorer or Outlook that loaded the product's add-in), Windows services and system processes | Shown as information in the window, **not closed in any behavior**. If there is no program to close, no window opens; it is only written to the log. |

After postponing or the countdown, the folder is scanned again; a program that was closed and reopened during this time is also found. The list of found ones and the reason for each decision are written to the deployment tool log on the client ([Location of the log files](../sorun-giderme/gunluk-dosyalari.md)).

## When does the setting take effect?

The process conflict setting is added to the package at publishing. When you change a setting, the behavior of packages published earlier does not change; for the change to reach the SCCM/Intune applications on the target, use **Resend** on the product row. When you save the general setting, this information is shown as a notification.

## Why did the window not appear?

* **If the conflicting application is not open, no window appears.** The window opens only while the conflicting process is running; if it is closed, the installation is silent (for example when 7-Zip is closed).
* **If an old Install Behavior list remains in SCCM**, Software Center closes the application itself first and the Easy2Patch window does not appear. Solution: **Resend (overwrite)** on the product row; the list is emptied and the settings file of the package is rewritten with the current settings. Versions before the 2026-12-24 fix wrote the catalog process name to this list even when only Easy2Patch handled process conflicts; therefore the list can be filled in applications published with those versions too.
