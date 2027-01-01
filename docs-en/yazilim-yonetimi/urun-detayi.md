# Product details

[Türkçe](../../docs/yazilim-yonetimi/urun-detayi.md)

To open the details of a product, double-click the row, click the product name or choose **Details** from the **⋯** menu of the row. The details are shown in a panel that opens from the right.

## Heading and badges

At the top of the panel are the vendor, category and product name. The badges below:

* risk (the highest CVSS score and its band),
* product ID,
* plan (**In plan**, **Manual**, **Not in plan**),
* **CUSTOM** / **Disabled** on custom applications, **Customized** if there is a product-specific setting.

Custom applications also have a **Custom application** box: **Edit**, **Enable** / **Disable**, **Delete**.

## Package information

| Field | Meaning |
|---|---|
| **Version** | Version of the package in the catalog. |
| **Release date** | The date the vendor released this version. |
| **Size** | Size of the installation file. |
| **Architecture / Package** | x86 / x64 / both and the package type (MSI, EXE …). |
| **Language** | Language of the package (if any). |
| **SHA-256** | Fingerprint of the installation file; the downloaded file is verified against this value. |
| **Expected SHA-1** / **Expected SHA-1 (Base64)** | SHA-1 hash of the installation file in the catalog, in hexadecimal and Base64 form (WSUS and SCCM use Base64, vendors mostly publish hexadecimal). Copy it with the button next to it. |
| **Expected SHA-256** | SHA-256 hash in the catalog (WSUS: additional SHA-256 hash of the package; SCCM / Intune: catalog application). **—** if the catalog does not give one. |
| **Expected size** | File size in the catalog (bytes). |
| **Live check** | Reads the file from the download address and compares it with the catalog; see below. |

### Checking the package digest live

When a hash error is reported on a device or in publishing, you can see here whether the file on the vendor's server is the same as the file in the catalog. The check is started only manually; it is not a scheduled task and does not change any publish, deployment or setting.

1. Click **Check live at the download address**. The Easy2Patch server reads the file from the download address in the catalog **with the application's proxy server setting** and computes the SHA-1 and SHA-256 hashes without writing to disk.
2. The amount read is shown on a bar; **Cancel** cuts the download; if you close the window while a check you started is running, the download is also cancelled. Only one check runs at a time for the same product: if you start a second one, the running check is shown.
3. Result:
   * **Matches**: all hashes in the catalog are the same as the file. The problem is not in the vendor's file; look at the content on the client or distribution point.
   * **Does not match**: at least one hash differs (which one is written). The vendor may have changed the file at the same address; publishing gives the same error until the catalog is updated. Send the result to the support team with **Copy for support**.
   * **Could not download**: HTTP status, proxy, DNS or certificate error; the cause is written. Check the proxy settings and the server's access to this address.
   * **No digest in the catalog**: the catalog gives no hash for this package; the hashes of the file are shown for information.
4. The result shows the expected and downloaded values side by side (**same** / **different**), the downloaded size, the final address after redirects, the date on the server (Last-Modified) and the check duration. **Copy for support** copies all of these to the clipboard as plain text.

**Requirements:** The user must have permission to save custom settings on that channel (write permission of the channel; without permission the button is shown disabled). The Easy2Patch server must be able to reach the vendor's download address through the application's proxy setting. The file can be at most 4 GB; if the check does not finish in 30 minutes, it becomes **Could not download**. At most 4 live checks run on the server at the same time; if the limit is full, try again when one finishes. At most 10 redirect steps are followed; a step that goes to the Easy2Patch server itself (loopback address, 127.0.0.1) or to link-local addresses (169.254.x.x) is not followed and the check becomes **Could not download**. File servers on the internal network are supported. Starting a check is written to the **audit record**; it produces no event or Syslog message.

## Device coverage

When the details window opens, this section shows the three numbers of the product in the list: **Installed (latest)**, **Required** and **Older version installed**. The number is changed with the selection at the top; below, the detail card of the cell in the list is shown (source breakdown, reason, overlap, excluded ones, data time). The **Show computers** button opens the computer list of that number. The **Open report** link on the source line exists only where the report shows exactly that set of computers (installed and required in WSUS). For definitions and counting rules, see [List and filters](liste-ve-filtreler.md#device-coverage-columns).

On SCCM products there is also the **Computers with any version of the product installed (SCCM inventory report)** link; this report is not limited to the latest version, it lists every version of the product.
## Deployment status

This section summarizes the installation status of the product on the target system of the channel. The numbers are updated when the inventory is refreshed (every three hours by default); below the section is the date the data belongs to.

| Field | Meaning |
|---|---|
| **Installed** | Devices on which the product is installed. |
| **Required** | Devices that are targeted but whose installation is not complete. |
| **Failed** | Devices whose installation failed. |
| **In progress** | Devices whose installation is in progress. |
| **Not applicable** | Devices on which the product does not apply because its requirements are not met. |
| **Unknown** | Devices whose status is unknown (shown only if there are any). |
| **Most frequent error codes** | The most frequent codes reported by failed devices and the number of affected devices. A short description is written next to known codes. |

### What the numbers mean by channel

The deployment status comes from the channel's own target system; the **Device coverage** above reads three sources together. For this reason **Installed** and **Required** can differ between here and the **Device coverage** section.

| Channel | **Deployment status** |
|---|---|
| **Applications (SCCM)** | Devices in the deployments of the SCCM application that Easy2Patch published. **Required**: targeted but not installed (including failed, in progress and unknown). **Not applicable**: requirement not met. Error codes are the last codes reported by failed devices. |
| **Updates (WSUS)** | The state of the update on computers according to WSUS. **Required**: not installed, downloaded, failed or waiting for a restart. **In progress**: downloaded or waiting for a restart. Error codes are the last installation error of failed computers. |
| **Intune Applications / Updates** | The installation status of the application according to Intune. **Required**: failed, pending or not installed. **In progress**: waiting for installation. Error codes are the codes reported by failed devices. |

If there is no deployment record for the product, "No deployment record for this product." is shown.

### Common error codes

| Code | Description |
|---|---|
| `0x80070643` / `0x00000643` | Fatal error during installation (MSI 1603) |
| `0x80070652` / `0x00000652` | Another installation is in progress (MSI 1618) |
| `0x80070661` / `0x00000661` | The package does not support this processor architecture (MSI 1633) |
| `0x00000666` | Another version of the product is already installed (MSI 1638) |
| `0x80070BC2` / `0x00000BC2` | Installed, restart required (3010) |
| `0x80070BC9` | Not installed because of a pending restart (3017) |
| `0x80240017` | The update is not applicable to this computer |
| `0x80240022` | The operation failed for all updates |
| `0x8024200D` | The update needs to be downloaded again |
| `0x80070005` | Access denied |
| `0x80070070` | Not enough free disk space |
| `0x80070002` | File not found |
| `0x80072EFD` | Could not connect to the server |
| `0x80072EE2` | The server connection timed out |
| `0x800B0109` | The signing certificate is not trusted on the client |
| `0x800B0004` | The signature is not trusted on the client |
| `0x87D00324` | Installation finished but the application was not detected (detection rule not met) |
| `0x87D00325` | Removal finished but the application is still detected |
| `0x87D00607` | Content not found (no content on the distribution point) |
| `0x87D00665` | No maintenance window for the installation |
| `0x87D00668` | The update still appears as required after installation |
| `0x00004B65` / `0x80074B65` | The uninstaller did not run silently: it waited for an answer and was closed (Easy2Patch deployment tool, 19301) |
| `0x00004B66` / `0x80074B66` | The uninstaller returned success but the application is still registered (19302) |
| `0x00004B67` / `0x80074B67` | Removal time ran out (19303) |
| `0x00004B68` / `0x80074B68` | The uninstall template in the custom setting could not be resolved on the device (19304) |

In SCCM, only devices that got an error in the removal deployments of the product count as failed and their codes go into this list; a successful removal does not change the installed number. For removal codes (`0x…4B65`–`0x…4B68`) the reason is written next to the code and the device count opens the **Deployment status** page of the product filtered by that reason; for fixing with a template, see [Uninstall command template](ozel-ayarlar.md#uninstall-command-template) and [Removal does not complete](../sorun-giderme/yayin-basarisiz.md#removal-does-not-complete).

Signature errors (`0x800B0109`, `0x800B0004`) usually show that the WSUS signing certificate has not been distributed to the **Trusted Root** and **Trusted Publishers** stores of the clients ([Certificate](../ayarlar/yonetim/sertifika.md)).

## Description

Description of the product in the catalog. If there are change notes from the vendor, the first meaningful paragraph is shown; **Show the full change log** opens all of it.

## CVE summary

Distribution of the CVE records that match the product by severity (**Critical**, **High**, **Medium**, **Low**). **See all** opens the CVE list of the product; the list has the CVE ID, CVSS, publish date, KEV status and description. **CVE list** in the **⋯** menu of the row opens the same window.

## Versions on the target

The versions of the product that stay on the target of the channel (SCCM, WSUS or Intune) are listed:

* The **Current version** label shows the latest version in the catalog, the **Older version still on the target** label shows previous versions still on the target. If there is an old version, the warning "N old versions are still on …." appears.
* Each row shows the send time, publish type and deployment count.
* The list first comes from Easy2Patch's records ("From records · date"). The **Read from the target** icon queries the target system at that moment ("Read from the target · date"). If the target cannot be read, the recorded information continues to be shown.
* If you have change permission, a **Remove** button is next to old versions; after confirmation only that version is removed from the target. It cannot be undone.

## Superseded versions

The old versions that this package supersedes in the catalog are listed from new to old (first 10; all with **Show all**). On the **Updates (WSUS)** channel the state of each version in WSUS is also shown, and closing old versions that are still live in WSUS is started from this section ([Closing old versions in WSUS](wsus-eski-surumler.md)).

## Publish history

The timeline of publish, deployment, removal, expiry and old version closing events of the product on this channel. Each event has status, time, version and message; long messages open with **Detail**. If there is no record yet, "No publish record yet" is shown.

* **Published / Deployed:** it was really sent to the target (new application or update, overwrite, new deployment).
* **Skipped:** the product already existed on the target with this version (and had a deployment); nothing was sent to the target. Consecutive skipped runs are collected in one row; the number on the row shows in how many runs it was skipped, and the hover text shows the time of the first run.

## Buttons at the bottom of the panel

If you have change permission, these buttons appear at the bottom of the panel according to the state of the product: **Add to scheduled plan** / **Remove from plan**, **Publish now**, **Publish & deploy now** and **Custom settings**.
