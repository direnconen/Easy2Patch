# Custom applications

[Türkçe](../../docs/yazilim-yonetimi/ozel-uygulamalar.md)

You can add an application that is not in the catalog (an in-house tool, software specific to your industry, a script package) to Easy2Patch as a **custom application**. Custom applications are listed like catalog products, added to the plan, published and deployed.

![Source step of the new custom application wizard](../../docs/.gitbook/assets/yazilim-ozel-uygulama.png)

Adding a custom application is available in the **Applications (SCCM)** and **Intune Applications** channels and requires permission to manage custom applications (Administrator, Application Manager, Intune Manager).

## To add a new custom application

Click **Add custom application** in the status card of the channel page. The **New custom application** wizard has six steps; you move between steps with **Next** and **Back**. You cannot go to the next step until the required fields are filled in: "Fill in the missing fields to continue".

### 1. Source

Choose where the installation file comes from:

| Source | Usage |
|---|---|
| **Upload file** | Drag and drop the installation file onto the area or choose it with **Choose file**. The installation file must be **MSI** or **EXE**; at most **2 GB**. **ZIP** is accepted only as a container: it must contain a single MSI or EXE, Easy2Patch extracts this file from the ZIP and uses it as the application's installation file (other files in the ZIP are not taken). If the ZIP contains no MSI / EXE or more than one, the upload fails. A progress percentage is shown during the upload. |
| **Download from URL** | Enter the **Download address** and click **Verify**. The address must point to an **MSI** or **EXE** file (ZIP cannot be used with this source); at most **2 GB** — if the server reports the size, at verification; if not, the download is stopped at 2 GB. The file is downloaded by the Easy2Patch server; the defined proxy is used. If the optional **SHA-256** field is filled in, the downloaded file is compared with this hash. To also read the file's details, use **Download and read details** (below). |
| **Network path (UNC)** | Enter the **Share path** and click **Test access** (for example `\\server\share\folder\setup.msi`). The rules are the same as **Upload file**: MSI, EXE or a ZIP containing a single MSI / EXE; at most 2 GB. The Easy2Patch service account must have permission to read this share. |

When the source is verified, the file size, content type, last change time and SHA-256 value are shown. An uploaded installation file, or one on a network path, is read **without being run** and the **Read from the file** details are listed; these details are **transferred automatically** to the following steps:

| File | Details read | Where they are transferred |
|---|---|---|
| **MSI** | ProductName, ProductVersion, Manufacturer, ProductCode, UpgradeCode; icon (the icon indicated by the `ARPPRODUCTICON` property, otherwise the first icon in the MSI) | **Application name**, **Version**, **Vendor**, **Icon**; the product code to the **Detection › MSI product code** field and to the `{code}` placeholder in the uninstall command |
| **EXE** | Version information (product name, product / file version, company name); the largest icon of the file (preferably 256×256) | **Application name**, **Version**, **Vendor**, **Icon** |

Only empty fields or fields filled from the previous file are changed; a value you typed manually is kept. **Apply to product details** writes the read values over filled fields too. Information that cannot be read stays empty (no error is given). **Verify** does not download the file for the URL source, it only checks the address; so the details are not read and the fields are filled in manually. To have the details read for the URL source, use **Download and read details**.

#### **Download and read details** for the URL source

In the **Download from URL** source, after you enter the **Download address** (and optionally the **SHA-256**), click **Download and read details**. The **?** icon next to the button shows a summary.

- The Easy2Patch server downloads the installation file **with the application's proxy setting** (**General settings › Proxy**); the internet is not accessed any other way. The file is saved to the server's download folder.
- While the download runs, the downloaded and total size and a progress bar are shown; if the server does not report the total size, the bar progresses indeterminately. **Cancel** stops the download and deletes the partial file.
- The finished file is read **without being run**; **Read from the file** and the file card (name, size, SHA-256) are shown as for file upload and network path, and the fields are filled according to the rules above. If you entered a **SHA-256** and the value matches, **SHA-256 matches** appears on the card.
- Only **MSI** or **EXE** and at most **2 GB**. The address cannot point to a ZIP (ZIP is used only with the **Upload file** and **Network path** sources).
- On **Save**, the same file is not downloaded again; the source stays **URL** (the address and SHA-256 are stored in the definition). The file stays temporarily on the server until it is attached to a record.
- If you change the **Download address** or **SHA-256** after downloading, change the source or close the wizard without saving, the downloaded file is deleted; **Download and read details** is needed again.
- Only a few downloads run at the same time; if the server is busy, try again when one finishes.

If the download fails, the reason is written in plain words (the source field stays unverified in this case and you cannot go to the next step):

| Message shown | Meaning and what to do |
|---|---|
| Enter a download address / Enter a valid http/https address | The address is empty or not http(s). |
| The address cannot contain a user name or password | Remove the `user:password@` part at the start of the address. |
| Downloads from this address are not possible (local machine or link-local address) | The address points to this computer (`127.x.x.x`, `::1`) or to a link-local / cloud metadata address (`169.254.x.x`, `fe80::`); downloads from local network (private) addresses are possible. The same rule applies at source verification and when downloading again on save. |
| Supported installer files: MSI or EXE | The address or the received file is not MSI / EXE. If the address redirects to a path without an extension and the server does not report the file name, the file type cannot be determined; use the direct MSI / EXE address. |
| The download address must point to an MSI or EXE file | The address points to a ZIP; upload the ZIP with **Upload file**. |
| The installer file cannot exceed 2 GB | The file exceeds the limit; the download is stopped. |
| The download address answered *code* | The source server returned an error (for example 404 not found, 403 forbidden); check the address. |
| The address redirects to a target that is not allowed | The redirect goes outside http/https or from https to http. |
| The address redirected more than 10 times | There may be a redirect loop; use the direct file address. |
| The download timed out | The source did not respond in time or the total download time ran out (120 minutes if the **Download file max time (min)** setting is not defined); try again later. |
| The source could not be reached | The address cannot be reached from the server; check the address and the **Proxy** setting. |
| The SHA-256 of the downloaded file does not match the value entered | The entered hash is wrong or the file has changed; the file is not used and is deleted. |
| The download was cancelled | **Cancel** was clicked. |
| Downloading a URL source is not available on this server / The server is already running several source downloads / The download folder setting could not be read | Server side: the feature is off, the server is busy or the download folder in **General settings** cannot be read. |

The start, end, cancellation and failure of the download are written to **Logs › Activity** and the event logs as 2323 (started), 2324 (downloaded), 2325 (cancelled) and 4322 (could not be downloaded); for details see [Event catalog](../kayitlar/olay-katalogu.md).

### 2. Product information

**Application name**, **Version** and **Vendor** are required. In addition, **Architecture**, **Category**, **Language**, **Description** and **Icon** (PNG / ICO, 256×256 recommended) can be entered. If the icon could be extracted from the installation file, it is filled in beforehand; you can replace it with another icon with **Choose icon**.

### 3. Installation

| Field | Description |
|---|---|
| **Installer type** | **MSI** or **EXE (silent switch)**; it must match the installation file type (if a ZIP was uploaded, the type of the extracted file). When you select the type, the install and uninstall commands are filled with a ready-made template; **Reset to template** restores the template. Applications saved in earlier versions with the MSIX / APPX, PowerShell script or ZIP + script type can still be edited and published with that type; these types cannot be selected for a new application. |
| **Install command** | Required. Placeholders: `{file}` (installation file), `{code}` (MSI product code), `{vendor}` (vendor), `{name}` (application name). |
| **Uninstall command** | The command for uninstalling the application. If an EXE installer's command has no silent switch (`/S`, `/VERYSILENT`, `/quiet`, `/qn` and the like), a warning appears below the field: an uninstaller without a silent switch can wait for a response in a confirmation window that nobody can see on the client. The switch depends on the uninstaller type: NSIS `/S`, Inno Setup `/VERYSILENT /SUPPRESSMSGBOXES /NORESTART`, WiX `/quiet /norestart`. |
| **Execution context** | **System**. (The "User" context saved in earlier versions is changed to "System" on the next save.) |
| **Restart** | **Not required**, **May be required (3010)** or **Suppress**. |
| **Success exit codes** | Comma-separated numbers (for example `0,3010,1641` for MSI). |
| **Maximum run time (min)** | The longest duration of the installation (5–720 min). |
| **Generate install content automatically** | When on, Easy2Patch generates the `Install.ps1`, `Uninstall.ps1` and `Detect.ps1` scripts; the SCCM deployment type and the Intune package are created from this content. The scripts come from a ready-made template and are **editable** (see below). |

#### Editing the scripts

Each of the **Install.ps1**, **Uninstall.ps1** and **Detect.ps1** tabs is a script editor:

* **Edit** / **Preview** — plain text editing or a highlighted PowerShell preview.
* **Import .ps1** — loads your own script from a file (only `.ps1`, at most 512 KB).
* **Download** — downloads the script as a `.ps1` file; **Full screen** enlarges the editor.
* **Reset to template** — returns that script to the ready-made template.

A script that differs from the template is marked **customized**; this mark is shown in the **Summary** step too. A customized script is saved with the application and used in publishing instead of the template: when written to the content folder in SCCM, if script signing is configured, it is **signed** like the other scripts (the old signature block in an imported script is removed and it is signed again); in Intune it goes into the package content. A customized script is not updated by itself even if the command, exit code or detection fields change later; use **Reset to template** to reflect the changes in the script. If pre / post scripts are defined for the product, the `Install.ps1` and `Uninstall.ps1` you edit must keep the pre / post script section of the template; otherwise those scripts do not run.

Automatically generated scripts write a log to the `%ProgramData%\Easy2Patch\Logs\<application name>.log` file on the client; look at this file for installation problems.

### 4. Detection

Whether the application is installed on the target device is determined by this rule:

| Method | Fields |
|---|---|
| **MSI product code** | **MSI product code** (`{XXXXXXXX-XXXX-…}`). |
| **Registry** | **Key** (for example `HKLM:\SOFTWARE\Vendor\Application`), **Value name**, **Comparison** and **Minimum version**. |
| **File version** | **File path** (for example `%ProgramFiles%\Vendor\Application\app.exe`), **Comparison** and **Minimum version**. |
| **PowerShell script** | A script that writes output and exits with 0 when installed. |

### 5. Requirements and channels

| Field | Description |
|---|---|
| **Minimum operating system** | Options from Windows 10 21H2 to Windows Server 2022. |
| **Required disk space (MB)** | Free space needed for the installation (default 200 MB). |
| **Process conflict** | **Use general setting**, **Custom setting** (type process names separated by commas, for example `chrome, notepad++`) or **Off**. |
| **Channels** | In which channels the application is used: **Applications (SCCM)**, **Intune Applications** and / or **Intune Updates** (those your license covers). At least one channel must be selected. Removal from the target in the delete window is done only on the targets of the selected channels. |
| **SCCM: create a deployment automatically after publishing** | Visible if the SCCM channel is selected. |
| **Intune: assign to groups automatically after publishing** | Visible if the Intune channel is selected. |
| **Enabled** | A disabled application appears in the list but cannot be added to the plan or published. |

#### SCCM deployment type

Visible if the SCCM channel is selected. The values are written to the deployment type of the application created in SCCM; a new custom application starts with the same defaults as catalog applications.

| Field | Description | Default |
|---|---|---|
| **Content on a slow network** | When the client is in a slow or unreliable boundary group, the content is **downloaded from the distribution point and run locally** or **not downloaded at all** (no installation on that network). | Download and run locally |
| **Use the distribution point of the default boundary group** | If there is no content on the distribution points in the client's boundary group, it is downloaded from the distribution point of the default site boundary group. When off, the application stays in the "waiting for content" state on a client that cannot find the content. | On |
| **Installation program visibility** | How the installation program appears on the device: Hidden, Normal, Minimized, Maximized. The signed-in user does not see the window of an installation running in the system context. | Hidden |
| **Deployment type language** | The language code written to the SCCM deployment type; at most 5 characters (for example `en`, `en-US`, `tr-TR`). | `en` |

- The slow network choice belongs only to this application; the general slow network setting under **Settings › SCCM** does not change the custom application's choice. If you gave an explicit value for slow network in the product's **Custom settings** window, that value applies.
- Custom applications saved in earlier versions show these settings with the defaults in the wizard. The deployment type in SCCM is written with these defaults when the application is recreated in SCCM or overwritten with **Resend** (changing the version number in the wizard and saving only updates the application details); you do not need to save the application again.
- The deployment type is always sent to SCCM **enabled**. In earlier versions, the deployment type of custom applications was written to SCCM as disabled. This field does not appear in the SCCM console; publishing appeared successful but clients did not see the application. To fix such an application that already exists in SCCM, overwrite it with **Object on target › Resend** in the row menu (see [Resend (overwrite)](gonderim-kurallari.md)); the deployment type is rewritten as enabled and clients evaluate the application again. A publish that updates only information such as the description does not change the deployment type.
- The **Publication date** of the application in SCCM is written with the local time of the save, in 24-hour format.

### 6. Summary

The information you entered, the install command with placeholders filled in and the scripts that will go into the content (edited ones marked **customized**) are shown. When you save, the application is listed in the selected channels: "Custom application saved: …". **Adding to the plan and publishing are separate steps**; saving the application sends nothing to the target.

## Managing a custom application

Custom applications appear in the list with the **CUSTOM** badge; you can list only these with the **Source › Custom** filter. For custom applications the **Older version installed** column always shows "—": there is no latest version in the catalog to compare with ([List and filters](liste-ve-filtreler.md#device-coverage-columns)). In the **Custom application** group of the row menu:

| Action | Effect |
|---|---|
| **Edit** | Opens the wizard with the current values (**Edit custom application**). The user who added it and the time it was added are shown. |
| **Enable** / **Disable** | A disabled application cannot be added to the plan or published; its row appears faded. |
| **Delete** | Removes the application from the list. Cannot be undone. |

The **Delete** window has two options:

* **Also remove the target object (SCCM / Intune)** — if the application was published before, its object in the target system is deleted too.
* **Delete the uploaded installer** — the installation file uploaded to the server is deleted too.

If the application is in the plan, the warning "The application is in the plan; it will be removed from it as well" appears.

**Open ring run.** If the custom application to be deleted is in a ring run (**Ring rollout**), a warning appears in the window: "Contoso Agent 2.1 is in an open run in ring 'Pilot'. If you delete it, the run is cancelled and the product's ring assignment is closed; the application is removed from Easy2Patch completely. Are you sure?" (if several applications are selected, one line per application). The **Delete** button waits while the runs are being read; **Cancel** deletes nothing.

* **If you confirm**, the application is deleted; then the product's **ring assignment is closed** in every channel (the ring set no longer includes this product) and its open runs close with **Cancelled — removed from ring**, the related pending approvals are withdrawn, and event 2535 *Ring run cancelled* is written to the decision history and event log. Because the application is removed from Easy2Patch completely, the assignment is not kept separately (unlike removal from the target).
* **The server protects too:** the delete request carries confirmation tied to the list in the window. If there is an unconfirmed open run on the server (the list changed in the meantime), the application is not deleted: error 409 `open_rollout_runs` and the current list are returned and the window reads the list again. If the open runs cannot be read, error 503 `open_runs_unverified` is returned and the application is not deleted (the object on the target is not touched either).
* **If it cannot be cancelled afterwards** (the run was changed by another operation at that moment, database error), the delete result does not change; because the assignment is closed, the scheduled ring advancement turn (rollout-advance) cancels the remaining open run by itself. **2532 *Product ring assignment changed*** (with the application name) is written for every closed assignment; if an assignment cannot be closed or cancelled in a channel, event **4532 *Ring run could not be cancelled*** is written (with channel and application name). Recommendation: check the state of the application's run on the **Ring rollout › Runs** tab; if the assignment is closed, the scheduled turn closes the running run; if it does not close, contact support with the error in the event log (a deleted application does not appear in the **Ring rollout** list, so you cannot "Remove from rings" from there).
* The rule is the same even if **Also remove from the target** is not selected: because the record is deleted, the run cannot continue. With this option **off**, the application and its deployments **stay** on the target (SCCM / Intune); only the record in Easy2Patch is deleted, the open run is cancelled and the ring assignment is closed. The remaining deployments are no longer managed by a ring; remove them manually in the target system or select **Also remove from the target** before deleting.
* **Service accounts (automation):** `DELETE custom-applications/{id}` receives 409 for an application with an open run if it does not carry `confirmedRunIds`; first read the list with `GET custom-applications/{id}/open-runs` and send again with `?confirmedRunIds=<id>` (repeatable).

To permanently clean up the records and files of deleted custom applications, use **Settings › General Settings › Maintenance › Clean deleted custom product files**.

> [!NOTE]
> Uploaded installation files (at most 2 GB) are sent in 4 MB chunks. If there is a reverse proxy or web application firewall in front of Easy2Patch, the request size limit must be at least 5 MB; otherwise the upload stops with the error "The file could not be uploaded".
