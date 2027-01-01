# Custom settings

[Türkçe](../../docs/yazilim-yonetimi/ozel-ayarlar.md)

**Custom settings** let you define values for a single product that replace the general deployment settings. For example, you can add an extra parameter to a product's install command, deploy only that product to a different collection, or turn off the process conflict check for that product.

![The Custom settings window of a product](../../docs/.gitbook/assets/yazilim-ozel-ayarlar.png)

To open the window, choose **Custom settings** from the row's **⋯** menu or from the button at the bottom of the product details. A slider icon appears next to the names of products with custom settings; you can filter the list to these products with the **Source › Customized** filter.

## Structure of the window

| Channel | Tabs and sections |
|---|---|
| **Applications (SCCM)** | **Installation** tab (**General** and **SCCM** sections) and **Process conflict** tab |
| **Intune Applications**, **Intune Updates** | **Installation** tab (**General** and **Intune** sections) and **Process conflict** tab |
| **Updates (WSUS)** | **Installation**, **Return codes**, **Detection rules**, **Prerequisites** and **Process conflict**. There is no **Name** section: the title of a WSUS update is not changed; the title from the catalog is shown read-only as **Display name** at the top of the tab. The **Installation** section has only **Install command**; here you write the silent install arguments of the installer in the update package (uninstall and repair commands are not used in WSUS). |

The **Connections** card at the top of each channel tab shows the catalog addresses and the package digests (**Expected SHA-1**, **Expected SHA-1 (Base64)**, **Expected SHA-256**, **Expected size**) read-only with copy buttons; **Check live at the download address** reads the file from the vendor's address and compares it with the catalog ([Checking the package digest live](urun-detayi.md#checking-the-package-digest-live)). These values are not saved and do not go into publishing.

The values in the **General** section apply to both SCCM and Intune publishes of the product. The **SCCM** section is edited only from the **Applications (SCCM)** channel, and the **Intune** section only from the Intune channels; saving from one channel does not change the values of the other channel. The **Process conflict** setting applies to publishes in all channels of the product; the **Who handles process conflicts?** choice at the top of the same section (Easy2Patch / SCCM) is per channel tab ([Process conflict](process-cakismasi.md)).

## How values look

Each field shows the value **in effect** for the product as real text; it is not a gray placeholder, and you can type over it directly. The badge next to the field says where the value comes from:

| Badge | Meaning |
|---|---|
| **Catalog** | The value comes from the catalog. |
| **Custom application value** | (In a custom application) The value you entered when creating the application with **Add custom application**, which is sent to SCCM / Intune at publishing. |
| **General setting** | The value comes from the general setting in Settings › Deployment Settings. |
| **Customized** | You wrote your own value for this product. |
| **Customized · empty** | You left the field empty on purpose for this product; an empty value is used for this product at publishing (neither the catalog nor the general setting value is used). |
| **No value** | The field is not defined anywhere. |

**Custom applications.** For an application added with **Add custom application**, the base of the window is not the catalog but the application's own values: name, icon, install / uninstall command, execution context, maximum and estimated run time, user interaction, keeping content on the client, detection, architecture, automatic deployment and slow network behavior. These values are shown with the **Custom application value** badge; a change you make here is written over them. Change the application itself from **⋯ › Custom application › Edit**. The window shows only the tabs of the channels the application was created for (if it was created only for SCCM there are no Intune tabs); if a customization was saved earlier on a channel, that tab stays visible. Nothing can be saved to a channel the application does not use (`channel_not_used_by_custom_app`).
- While content generation (install script) is on, the **Install command** field shows the script command that goes to SCCM (`powershell … Install.ps1`); the command you enter runs inside the script.
- Some values entered in the wizard do not go to publishing today and do not appear in the window either: the maximum run time is only the script's time-out (120 min goes to SCCM), success / restart codes are not sent as return codes; there is no section for description, publisher, category, language, minimum operating system / disk, source or process conflict mode.

The catalog values on the **WSUS update** tab are read from the SDP file of the update package in the catalog cache (install arguments, return codes, prerequisites) and from the catalog detection rules; therefore the catalog update must have completed at least once. In MSI and MSP installers the return codes are Windows Installer's fixed codes and are not listed as catalog values.

**Display name** (WSUS update tab): the name of the update as it appears in WSUS, shown read-only with the **Catalog** badge. The value is read from the title in the SDP file of the update package; the name that goes to WSUS at publishing is exactly this. Because update names are not changed, this field cannot be edited, is not saved and is not changed at publishing. If the catalog value cannot be read, the field stays empty and the **No value** badge appears.

**Detection rules** (Is installed / Is installable / superseded versions) are shown from the rule tree in the catalog. If the catalog is updated in package (zip) mode, this tree is not in the cache; the rules are then read from the applicability rules in the SDP file of the update package — these are the rules that go to WSUS anyway. A rule that has a counterpart in the editor (file, registry, MSI product code, Windows version, WQL, registry loop, groups, Not) appears as a normal row and can be edited. A rule item with no counterpart (for example a registry comparison the editor does not support, or a root other than HKEY_LOCAL_MACHINE) is shown as it is with its XML as a **Catalog rule (XML)** row: it is locked, can be moved and deleted but not edited; no rule is skipped. If you save without touching the rules, the same rules go to WSUS. An empty superseded versions scope is also empty in the catalog.

If the catalog values of a channel cannot be read (for example the SDP file of the update package is not in the cache or cannot be opened, or the detection rules could not be found either in the cache or in the SDP file), the **Catalog value could not be read** warning appears at the top of the tab with its reason; the fields are shown with this warning instead of an empty value. At the same time event **4367** is recorded (product, channel, reason and suggestion). Run the catalog update again and reopen the window.

Drop-down lists also show the selected value by name (for example **Off**); there is no "Inherit" option. While a field is in the **customized** state, the **Back to inherited** button appears; clicking it returns the field to the catalog or general setting value.

Optional text fields for which an empty value is meaningful (**Uninstall command**, **Repair command** and the optional parameters of the detection script template) also have a **Leave empty** button. Deleting the content of the box does not empty the value: when you leave the field with an empty box, the inherited value reappears. To really empty the inherited value, use **Leave empty**; the field becomes **Customized · empty**, is saved with the window's single **Save** button, and publishing is done with an empty value for this product. **Back to inherited** links the field to the catalog or general setting value again. Required fields (for example **Install command**) have no **Leave empty**.

**Detection script template parameters.** The three fields with a fixed set of values are drop-down lists; the list stores the English value the script expects:

| Field | Options |
|---|---|
| **Architecture** | `Both` (x86 and x64), `x86`, `x64` |
| **Registry root** | `HKLM` (all users), `HKCU` (current user) |
| **Installer type** | `MSI`, `EXE`, `ANY` (all) |

If a value that is not in the list comes from the catalog, the field is marked **invalid value** and **Save** is blocked until a valid option is chosen (a difference in upper/lower case is not an error). **MSI product code** must be a GUID in the form `{XXXXXXXX-XXXX-XXXX-XXXX-XXXXXXXXXXXX}`; otherwise saving is blocked. **Version to exclude** is the version that, if found by the detection script, does not count the application as installed (formerly "Version comparison"). The **Registry root** choice is passed to both the SCCM and Intune detection scripts at publishing.

Only the fields you actually changed are saved for this product. A field you did not touch, or where the value you typed is the same as the inherited one, does not count as customization; while **Apply to future versions too** is on, it keeps receiving catalog changes in later versions. If you empty a box and move elsewhere, the field returns to the inherited value. Password and key fields are outside this scheme: the saved value is not shown, and the masked **saved** state is kept.

## Saving and leaving

Edits are **drafts until saved**. In the bottom bar of the window:

* On the left, **Restore all defaults**.
* On the right, **N unsaved changes**, **Undo changes**, **Save** and **Close**. **Save** is disabled when there are no changes; **Ctrl+S** also saves.

**Save** saves the changes of all sections in the four channel tabs (and the **Apply to future versions too** switch) **in one go**; either all are written or none. If there is an error in a section (for example a duplicate return code, an empty custom list, a detection rule check that does not pass), nothing is written, the first faulty tab and section opens and the related field is marked. The detection rule check runs by itself during **Save**.

You can move between tabs and sections without saving; changes are not lost. A dot appears next to a tab and section that has changes. While there are unsaved changes, **Close**, **Esc** or clicking outside the window asks "There are unsaved changes. Are you sure you want to leave?": **Yes** leaves without saving, **No** keeps you in the window.

The **Configuration files** section is outside this: adding and removing files and changing channel marks concern the file on the server, so they are applied right away; they are not saved with the **Save** button.

Other rules of the single-**Save** window:

* When leaving the page (side menu, the browser's Back button) with unsaved changes, "Are you sure you want to leave?" (**Yes** / **No**) is asked. When you refresh or close the browser tab, the browser's own question appears.
* While saving is in progress, **Close** and **Esc** are disabled.
* **Ctrl+S** saves only while you are inside the customization window.
* After **Restore default** in a section, the section is reloaded with its saved values; the deleted values are not written back with **Save**.
* If someone else changed the product's customization while you had the window open, **Save** is rejected ("changed by someone else"); the **Reload** button discards your unsaved changes and loads the current values.

### Requirements

To save a section, the write permission and license of the related channel are needed (WSUS with every license, SCCM with Advanced and higher, Intune with Enterprise or Demo). On **Save**, your permission is checked for each channel you changed; if one is missing, nothing is written. **Apply to future versions too** and **Restore all defaults** require write permission on every channel where the product appears.

## Installation tab

### General

| Field | Description |
|---|---|
| **Display name** | The application name shown to the user on the client (Software Center / Company Portal). Cannot be left empty. |
| **Icon** | The icon shown on the client; PNG format, at most 256 KB. Changed with **Choose icon**, undone with **Undo selection**. |
| **Install command** | The command line run when the product is installed. The value comes from the catalog; if you change it, your command is used in later publishes of this product. Cannot be left empty. |
| **Uninstall command** | The value given to DT Tool when the product is uninstalled. It can be written as a template (for example `{UninstallString} /S`): the value is read from the uninstall entry on the device, and how it will be read on the device is shown under the field; see [Uninstall command template](#uninstall-command-template). If emptied with **Leave empty** (or if it is not in the catalog), uninstall still goes with "E2PDTTool.exe /u" and DT Tool finds the command in the registry; only an empty direct command (`~`) prevents **Deployment action** from being **Uninstall** for this product; see [Deployment action and uninstall command](#deployment-action-and-uninstall-command). If you change it, the application is rewritten with the new value at the product's next publish run. |
| **Silent uninstall switch from the catalog** | SCCM and Intune only. While on (default), if DT Tool cannot recognize the uninstaller from its file, it adds to the separate uninstaller file the single silent uninstall switch of the installer type derived from the silent install switch in the catalog (for example `/VERYSILENT` for Inno Setup). If **Off** is chosen, nothing is added and the uninstall command runs as it is. See [Uninstall command template](#uninstall-command-template). |
| **Desktop shortcut** | What to do with the application's desktop shortcut: **Leave as is**, **Remove** or **Create**; if you do not change it, the channel's general deployment setting applies. See [Desktop shortcut](#desktop-shortcut). |
| **Application for the shortcut** | Shown only while **Desktop shortcut** is **Create**. The .exe files to place a shortcut for, as a path relative to the installation folder (for example `app.exe`, `bin\app.exe`); at most 10. If empty, the application is chosen automatically. |
| **Installation behavior** | **Install for system** (installation runs with the system account); if you do not change it, the catalog value applies. |

### SCCM

| Field | Description |
|---|---|
| **Deploy automatically after publishing** | While on, a deployment to the target collections is created when this product is published. While off, the general deployment setting applies. |
| **Deployment purpose** | **Available (offered in Software Center)** or **Required**; if you do not change it, the general setting applies. While **Deployment action** is **Uninstall**, the purpose is locked as **Required**. |
| **Deployment action** | **Install** (default) or **Uninstall (required only)**; if you do not change it, the SCCM deployment setting applies. See [Deployment action and uninstall command](#deployment-action-and-uninstall-command). |
| **Target collections** | The collections in the general setting are listed; if you change the list, it becomes a separate list for this product (at least one collection). Changing the list in a version that is at the target changes the product's customization; the next run supersedes the application (or creates a new application in retire + new mode) and four rules apply: while **Keep existing deployments** is off, all existing deployments are removed, and if automatic deployment is on (or with **Publish & deploy now**) the application is deployed only to the new list; while on, no deployment is added, and in an explicit request the item says "The requested target collections were not applied because keep existing deployments is on. Use Deploy (deploy only) to add the deployment." To add deployments only to new collections without republishing, use **Revert to install deployment**: a deployment is **added** to the new collections, the deployment on a collection you removed from the list is **not deleted** — the ticket item names the kept collections ("Deployments on collections no longer in the target list were kept (…); remove them with Remove deployment."); to remove, use **Delete deployment**. Details: [Application deployment › Deployments on overwrite and retire](../ayarlar/dagitim-ayarlari/uygulama.md#deployments-on-overwrite-and-retire). |
| **Keep existing deployments** | On every publish that supersedes the application: while on, existing deployments are not touched and no deployment is added to target collections (including one-time targets chosen in the window); while off, all existing deployments are removed, and if automatic deployment is on and there are target collections the application is deployed again only to them, otherwise it stays without deployments. If you do not change it, the SCCM deployment setting applies. The option applies only in supersede mode; it is disabled in **Retire + new** mode (the value is kept). In that mode the deployments of the old version are carried by the **Copy the old version's deployments to the new version** option. |
| **Copy the old version's deployments to the new version** | Shown only while the product's effective mode is **Retire + new**. While on, before the previous version is retired, all its deployments are created on the new version with the same settings and target collections are not added (a deadline in the past becomes "now"; if there is a collection that cannot be copied, the previous version stays active). While off, the previous version is retired and its deployments are closed; the new version is deployed only to target collections if automatic deployment is on, and stays without deployments if off. If you do not change it, the SCCM deployment setting applies (on by default). Details: [Application deployment](../ayarlar/dagitim-ayarlari/uygulama.md#copying-deployments-when-retiring). |
| **Content folder** | The share path where the installation files are. |
| **Uninstall content** | **Same as install content**, **No content required** or **Different folder** (in this case **Uninstall content folder** is required). |
| **Allow users to view and interact with the installation** | The installation window is shown to the signed-in user. |
| **Persist content in the client cache** | Installation files are not deleted from the client cache; they stay ready for reinstall and repair. |
| **Maximum run time (min)** | The longest duration of the installation (15–720 min, default 120). An installation that exceeds this time counts as failed. |
| **Estimated installation time (min)** | The estimated time shown to the user in Software Center (0–720 min). |

### Intune

| Field | Description |
|---|---|
| **Feature in Company Portal** | The application is shown among the featured apps in Company Portal. |
| **Assign automatically after publishing** | While on, an assignment to the target groups is created when this product is published. |
| **Assignment purpose** | **Available (Company Portal)** or **Required**; if you do not change it, the general setting applies. While **Deployment action** is **Uninstall**, the purpose is locked as **Required**. |
| **Deployment action** | **Install** (default) or **Uninstall (required only)**; if you do not change it, the Intune deployment setting applies. See [Deployment action and uninstall command](#deployment-action-and-uninstall-command). |
| **End-user notifications** | **Show all toast notifications**, **Show restart notifications** or **Hide all toast notifications**; if you do not change it, the general setting applies. |
| **Target groups** | The groups in the general setting are listed; if you change the list, it becomes a separate Entra ID group list for this product (at least one group). Changing the list in a version that is at the target changes the product's customization; when the application is published again, **Keep existing assignments** decides: while off, all existing assignments are removed, and if automatic assignment is on (or with **Publish & deploy now**) the application is assigned only to the new list; while on, no assignment is added and the item message says what to do ("Use Deploy (deploy only)": **Revert to install deployment**, assignment only, no republish: an assignment is **added** to the new groups, the assignment on a group you removed from the list is **not deleted** — the ticket item names the kept groups, "Assignments on groups no longer in the target list were kept (…); remove them with Remove deployment."; to remove, use **Delete deployment**). If a group in this list cannot be found in Entra ID, that group is skipped and the remaining groups are assigned; if none of the groups in the list can be found, no assignment is made. The rule for a one-time group chosen in the send window is different: if it cannot be found, the product's deployment step fails with a clear message and 3260 is written in **Logs** ([Publish now](simdi-yayinla.md#settings-for-this-send-one-off)). |
| **Keep existing assignments** | On every publish that updates the application in place: while on, existing assignments are not touched and no assignment is added to target groups (including one-time groups chosen in the window); while off, all existing assignments are removed, and if automatic assignment is on and there are target groups the application is assigned again only to them, otherwise it stays without assignments. |

### Return codes

The table in the **Return codes** section shows the list that publishing will send to the target; a custom list starts from this list.

* **SCCM**: if the product is not customized, the Easy2Patch default (0, 1707, 3010 and 1641 success, no restart) goes together with the return codes in the catalog; for the same code the catalog applies. If there is no catalog code, the table carries the **Default (Easy2Patch)** label.
* **Intune**: if the product is not customized, the Easy2Patch default is sent.
* **WSUS**: the update package's own codes (SDP) are sent.
* A custom list is sent as it is; a code you delete stays deleted. Only 1618 and 1602 ([Process conflict](#process-conflict-tab)) are added as retry if they are not in the list.
* The new default reaches already published applications with their next versions.

### Deployment action and uninstall command

For a product with **Deployment action** **Uninstall** (SCCM and Intune), these rules apply:

* Uninstall is always sent with "E2PDTTool.exe /u". The command is the value in the **Installation** section: the product value overrides the catalog and general values. If the value is empty (including **Leave empty**), DT Tool finds the product's uninstall command (UninstallString) in the registry and runs it. If the value is a template, the template is resolved first and then run ([Uninstall command template](#uninstall-command-template)). A plain value that is not a template (for example `/S`) is given to the installer file as an argument only if the product's uninstall entry cannot be found; if the entry is found, DT Tool runs the command in the entry by its own rules and does not use the plain value. Only if a raw command starting with `~` (without DT Tool) is empty (just `~`) is there nothing to run: a warning with the reason appears under the **Deployment action** field and **Save** is blocked; to save, write a command after `~`, remove the `~` sign or set the action to **Install**. A change you make in the Installation section with the same **Save** is taken into account too.
* Intune: if the uninstall command is an empty direct command (`~`), the **Uninstall** assignment is not sent (skipped as in SCCM, event 3207). The uninstall command of an Intune Win32 app is "E2PDTTool.exe /u" for an empty value too; only for an empty `~` command is a placeholder that does nothing and fails (`cmd.exe /c exit 1`) written.
* **Deployment purpose** (SCCM) and **Assignment purpose** (Intune) are locked as **Required**; an uninstall deployment is sent only as required. The **?** explanation of the field describes the same rule. If **Available** was selected earlier in the product value, choosing **Uninstall** clears this selection. If uninstall and **Available** are sent together through the API, the server explicitly saves the purpose as **Required** and the check result returns the warning "the purpose was saved as Required".
* If the action in the general setting is **Uninstall** and the product's uninstall command is an empty direct command (`~`), publishing or the scheduled run **skips** this product without sending an uninstall deployment (in both channels, event 3207 in **Logs**, "skipped" in the history); in Intune no uninstall assignment is sent either, and existing assignments are not touched.

### Uninstall command template

In the **Uninstall command** field you can write a template with values read from the uninstall entry on the device (DT Tool 4.1.5.0 and later). The template is resolved on each device with the value on that device; so the command works even if the installation folder or uninstaller name changes from version to version. Under the field is written how the command will be read on the device (for example "On the device: ‹the uninstall command in the entry› /S").

| Placeholder | Value on the device |
|---|---|
| `{UninstallString}`, `{QuietUninstallString}` | The uninstall / silent uninstall command in the uninstall entry |
| `{InstallLocation}` | Installation folder (the trailing `\` is removed; `"{InstallLocation}\uninst.exe"` joins correctly) |
| `{DisplayVersion}`, `{DisplayName}` | Version and name in the entry |
| `{ProductCode}`, `{KeyName}` | Name of the registry key (`{ProductCode}` only if it is in GUID form) |
| `{Entry:ValueName}` | Any value in the same uninstall entry |
| `{Reg:HKLM\path\*\...\|ValueName}` | A value at a free HKLM path; `*` is a single-level wildcard, the default value if empty after `\|`. `{DisplayVersion}` can be used in the path. |

Examples: `{UninstallString} /S`, `"{InstallLocation}\uninst.exe" /quiet`, `{Entry:UninstallerPath} --silent`, `{Reg:HKLM\SOFTWARE\Vendor\Application\*\Setup|UninstallCmd} /S`.

Rules:

* A value containing at least one known placeholder is a template. A brace in GUID form (for example `msiexec /x {23170F69-...}`) does not count as a placeholder.
* A brace in a value with no known placeholder (for example `/S /D={app}`) does not count as a template; the value is used on the device as a plain parameter and saving only gives a warning. If the name inside the braces is very similar to a known placeholder (for example `{UninstalString}`), it is treated as a typo and is not saved. In a value that is a template, every brace must be a known name: the device cannot resolve a value like `{UninstallString} /D={app}` (the template is skipped because of the unknown placeholder), so it is not saved.
* When you click **Save**, the server checks the template's syntax: an unknown placeholder, an unclosed `{`, a path outside HKLM or empty, a `{Reg:}` without the `|` separator or with a placeholder after `|`, and a template written together with `~` are not saved; the reason is listed in the section's findings. A value starting with `~` is the complete command; DT Tool does not run.
* If someone other than SYSTEM, Administrators and TrustedInstaller can write to the key read with `{Reg:}` and `{Entry:}`, the value is not used (so that an ordinary user cannot put a command there). If a wildcard matches several keys, no guess is made; add `{DisplayVersion}` to the path.
* If the template cannot be resolved on a device (no value, key not protected, no uninstaller file), it is not run; if there is an uninstall entry on the device, DT Tool moves to its own uninstall order, and if that fails too, the exit code is 19304. If there is no uninstall entry, nothing else is tried and the exit code is 19304 directly.
* If an uninstaller run with a template shows a window and does no work for 60 seconds (5 minutes if there is no window) (if it is waiting for a user response), it is closed and DT Tool moves to its own uninstall order. This check is done when there is an uninstall entry on the device and the command is not msiexec.

**Silent uninstall switch from the catalog.** If the uninstaller cannot be recognized from its file (no known marks such as Inno Setup, NSIS, WiX Burn), DT Tool adds the single silent uninstall switch of the installer type derived from the silent install switch in the catalog: Inno Setup `/VERYSILENT /SUPPRESSMSGBOXES /NORESTART`, NSIS and Mozilla `/S`, WiX Burn `/uninstall /quiet /norestart`, install4j `-q`, BitRock `--mode unattended`. The switch is given only to a separate uninstall file (for example `unins000.exe`, `uninst.exe`, `uninstall\helper.exe`, the uninstaller inside Package Cache); it is not given to an installation file such as `setup.exe`. If the type recognized from the file conflicts with the catalog, the uninstall follows the type recognized from the file; the conflict is written to the DT Tool log on the device ("type conflict" line; for the log's location: [Log files](../sorun-giderme/gunluk-dosyalari.md)). If **Silent uninstall switch from the catalog** is **Off** in the custom setting, this step is skipped.

**Where you see the result.** If uninstall did not run silently, DT Tool returns a separate exit code: 19301 (the uninstaller waited for a response and was closed), 19302 (success returned but the entry remains), 19303 (time ran out), 19304 (the template could not be resolved); Intune shows the same codes as 0x80074B65–0x80074B68. **Deployment status** in the product details writes the reason next to these codes, and the device count opens the device list filtered by that reason; see [Publishing fails](../sorun-giderme/yayin-basarisiz.md).

### Desktop shortcut

The option exists in all channels. The general value is in the channel's deployment setting ([SCCM](../ayarlar/dagitim-ayarlari/uygulama.md), [Intune](../ayarlar/dagitim-ayarlari/intune.md), [WSUS](../ayarlar/dagitim-ayarlari/guncelleme.md)); the value in the product's custom setting overrides the general value. The work is done on the device by DT Tool (4.1.6.0 and later).

| Value | At installation, update and repair | At uninstall |
|---|---|---|
| **Leave as is** (default) | Whatever the installer does happens. | Whatever the uninstaller does happens. A shortcut that DT Tool added earlier with **Create** is deleted if present. |
| **Remove** | The shortcuts the installer put on the desktop are deleted. A shortcut left on the public desktop from the previous version is deleted too. | The application's leftover shortcuts that no longer work are deleted, including those the user copied or renamed. |
| **Create** | If the installer did not add a shortcut, one is placed on the public desktop (seen by all users). If a shortcut already exists, a second one is not added. | The shortcut DT Tool added is deleted. |

Rules:

* The places checked are the public desktop and the desktops of the users on the device (including a desktop redirected to OneDrive). The Start menu, the taskbar and web shortcuts (.url) are not touched.
* Only a shortcut that opens this application's file is deleted; another product's shortcut stays. A shortcut whose ownership by the application is not certain also stays, and the reason is written to the log.
* A working shortcut that was already on the user's own desktop is not touched during installation.
* A shortcut that was already on the public desktop and opens the application with its own parameter (for example a corporate shortcut that opens the browser with an address) is not deleted; if the same shortcut also exists in the Start menu, it counts as the installer's and is deleted.
* A shortcut file that is online-only in OneDrive is not downloaded or deleted.
* If installation fails, no shortcut is touched. A failed shortcut operation does not change the installation result.
* If the application adds its shortcut itself later (for example at first launch or with its own updater), the shortcut stays until the next installation or repair.
* The change applies to new publishes and new versions. To apply it to a published product, republish the product with **Resend**.

**How the application is chosen in Create mode.** If **Application for the shortcut** is filled in, only those are used. If empty, the product's applications in the Start menu are looked at: if there is a single application, it is chosen; if there are several, the application whose icon appears in the installed programs list is chosen. If a choice cannot be made, no shortcut is created, the installation counts as successful and the candidates are written to the log; you can type the file name there into this field. If the typed file is not found on the device, that row is skipped.

**The installer's own parameter.** Some installers do not add a shortcut at all with a parameter; this parameter can be added to the **Install command** field. Examples (verify from the installer's documentation): Inno Setup `/MERGETASKS="!desktopicon"`, MSI `DESKTOPSHORTCUT=0` or `DESKTOP_SHORTCUT=0`. The parameter name varies by vendor; the **Remove** option needs no parameter.

**Cases where it is not applied.**

* Because uninstall is not done with WSUS, in WSUS the option is applied only at installation.
* It is not applied in installations where DT Tool does not run: a raw command starting with `~` and custom applications that install with a script.
* If your detection rule or hand-written detection script looks at the desktop shortcut, the application does not appear installed with **Remove**; write the rule by file, registry or MSI code.

**Where you see the result.** In the DT Tool log on the device, lines starting with "Desktop shortcut :" say which shortcut was deleted, created or why it was left. For the log's location: [Log files](../sorun-giderme/gunluk-dosyalari.md).

### Returning to default

The **Back to inherited** button of each field deletes a single field's custom value, and the **Restore default** button at the bottom of each section (in customized sections) deletes all custom values of that section; both are applied right away after confirmation. **Restore all defaults** on the left of the window deletes the product's customizations in all channels, the Process conflict setting and the deployment targets; configuration files and the **Apply to future versions too** option are kept. The product is then published with the catalog values and general deployment settings.

## Process conflict tab

| Field | Description |
|---|---|
| **Process conflict setting** | **Use general setting** (the values on the Process Conflict page apply), **Custom setting** (the values below are used) or **Off** (no check is done for this product). |
| **Conflicting processes** | Process names to check for before installation; written without extension (for example `chrome`, `notepad++`). The processes defined in the catalog are listed under the field. |
| **If a process is running** | **Terminate** or **Ask the user to confirm**. |
| **Timeout (s)** | The time given to the process to close; if it does not close, it is terminated forcibly. |
| **Confirmation wait (s)** and **When the time runs out** | The countdown time when confirmation is asked and the action when the time runs out (**Kill and update** / **Skip this time**). |
| **Defer installation if the session is locked** | Because the user cannot see the warning while the session is locked, installation is left to the next attempt. |
| **Message shown to the user** | The text shown in the confirmation window; placeholders can be used. |
| **Allow postponing** | While on, the user can postpone the update a certain number of times (**Max postpone count**, **Postpone wait (min)**, **After the last postponement**). **Postpone wait** must be between 5 and 60 minutes; values larger than 60 saved by earlier versions are used as 60 minutes at publishing and are listed as a warning on the page. |

The product Process conflict API does not silently fix out-of-range values; it returns `validation_failed`: time-out 60–300 s, confirmation wait 30–3600 s, postpone count 1–10, postpone time 5–60 min. An out-of-range value cannot be saved through the API, just as from the interface.

The detailed meanings and defaults of the fields are on the [Process conflict settings](../ayarlar/dagitim-ayarlari/process-cakismasi.md) page; for a general description of the behavior, see the [Process conflict](process-cakismasi.md) page.
