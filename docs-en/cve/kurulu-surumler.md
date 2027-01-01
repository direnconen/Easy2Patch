# Installed versions

[Türkçe](../../docs/cve/kurulu-surumler.md)

The **CVE › Installed versions** tab shows whether a vulnerability really affects the **versions installed in your environment**, not just the product line. For each product, the CVEs that remain open in the installed versions, actively exploited vulnerabilities (KEV) and the vulnerabilities that updating to the published version will close are listed.

## Prerequisite: license and installed version evaluation

Installed version evaluation is read from the SCCM or Intune inventory; so the tab, the page and the "In installed versions" summary in the product CVE window are available with **Advanced** and higher licenses. With Free and Standard licenses the tab is not shown and the related endpoints answer `license_capability` (403); the CVE list and record details are open with every valid license.

The **Installed versions** tab appears in the tab strip when the catalog source can provide the CVE version ranges needed for installed version evaluation. There is **no** separate setting, address or access key: the evaluation is done in the background (every 6 hours and with **Evaluate now**) with the catalog source connection that catalog sync uses. If the catalog is used in package (zip) mode or no catalog source connection is set, there is no version range data:

* If the CISA KEV list is current (downloaded within the last 7 days), the evaluation is done **at product line level** and the tab is shown. The state of the products is **Product line (approximate)**: **Open CVEs** is the number of CVEs of the product line in the catalog, **Open KEV** those of them on the CISA KEV list. **What is certain:** which installed product has a KEV vulnerability in its product line, the KEV ids, CISA due dates and installation counts. **What is approximate:** whether the vulnerability is still present in your installed version — the installed version may already have closed some vulnerabilities; so in this case no "closed by update" information and no update suggestion is given, and the "Open in installed version" line on the dashboard is not shown either.
* If there is no KEV list either, the page says "Installed version evaluation is not possible" and shows why; the CVE screens keep showing the product line level information.

![Installed versions tab when installed version evaluation is off](../../docs/.gitbook/assets/cve-kurulu-surumler.png)

While evaluation is on, the installed versions of the products in the inventory are sent to the catalog service **every 6 hours**. Only the product id and installed version are sent; device names are not sent.

## Top information

| Field | Meaning |
|---|---|
| **Last evaluation** | The last time the installed versions were evaluated with the catalog service. |
| **Product versions: N · evaluated: M** | Number of distinct product versions in the inventory and how many of them were evaluated. |
| **Evaluate now** | Queues the evaluation without waiting 6 hours; the results are updated within a few minutes. |

If the last evaluation could not be completed, the reason is shown (for example "The access key is invalid", "The catalog service could not be reached"); for details use the connection test on the settings page.

## Summary boxes

| Box | Meaning |
|---|---|
| **Evaluated products** | Number of products whose installed versions were evaluated. |
| **Products with open KEV on an installed version** | Number of products whose installed version still has an open actively exploited (KEV) vulnerability. |
| **Products whose update closes vulnerabilities** | Number of products for which updating to the published version closes at least one vulnerability. |

If no evaluation has been made yet, the boxes show **"—" not 0** and the reason is written below ("Waiting for the first evaluation" or "The catalog source does not provide version range data"). The KEV box and the **Open KEV** column are shown only if the CISA KEV list is current (the last successful download is not older than 7 days) and the last evaluation was made with this list; otherwise they are not shown at all. If the list has just been downloaded, the evaluation runs once more on its own and the KEV columns appear within a few minutes.

If the evaluation data cannot be read (for example the database does not answer), the tab is not hidden and the table does not look empty: the connection that could not be read, the reason and **Try again** are shown; the same warning appears in the product CVE window.

## Columns

| Column | Meaning |
|---|---|
| **Product** | Catalog product. Clicking the product name opens the **Send menu** ([Send menu](../yazilim-yonetimi/gonder-menusu.md)). |
| **Installed versions** | The versions seen in the inventory; below them the version published in the catalog ("Published version: …"). |
| **Installs** | Number of installations of these versions (device × product). |
| **Open CVEs** | Number of CVEs that definitely affect the installed versions. |
| **Open KEV** | Number of actively exploited CVEs open in the installed versions; the strongest signal for prioritizing. |
| **Closable CVEs** | Number of CVEs that updating to the published version closes ("Closes N CVEs") and the KEVs among them. CVEs that stay open after the update are not included in this number; so it can be smaller than the **Open CVEs** column. This is the number the CVE rule (CVE-based auto-publish) can close. |
| **Status** | Evaluation state (see below). |

### Evaluation states

| State | Meaning |
|---|---|
| **Evaluated** | The installed versions were evaluated. |
| **Partly evaluated** | Some of the installed versions were evaluated; there is no information for the others. |
| **No CVE source** | No CVE source is assigned to this product; it does not mean there is no vulnerability. |
| **Not scanned** | The product's CVE scan has not been done yet; it does not mean there is no vulnerability. |
| **Not found at the source** | The CVE source does not recognize this product; it does not mean there is no vulnerability. |
| **Source error** | The product's last CVE scan failed. |
| **Version unreadable** | The installed version could not be read, so it could not be evaluated. |
| **Not in the catalog** | The product was not found in the catalog service. |

> [!WARNING]
> In states other than **Evaluated**, an empty list does not mean "no vulnerability". Assess the risk of these products with the product line information in the CVE list.

## How to use it

1. Sort the list by the **Open KEV** column in descending order; the products at the top have priority.
2. The **Update** column shows whether moving to the published version really closes the vulnerabilities.
3. Open and publish the product in **Software Management**; the "Open in installed version" line on the dashboard's **Security posture** card and the **Remediation** card show the progress.

If no evaluation has been made yet, "Waiting for the first evaluation" is written; if the address and key are missing, "An address and access key are required for the evaluation" is written.
