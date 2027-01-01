# Security posture

[Türkçe](../../docs/panel/guvenlik-durumu.md)

This card summarizes the CVE records linked to catalog products (CVE matching). For a detailed list you can go to the **CVE** page ([CVE](../cve/README.md)).

## Indicators

| Indicator | Meaning |
|---|---|
| **Critical-risk products** | Number of catalog products that have a vulnerability with a highest CVSS score of 9.0 or more. |
| **New CVEs, last 90 days** | Number of new CVEs published in the last 90 days that match catalog products. |
| **Outdated installs with known CVEs** | Number of old-version installs of products with known CVEs (device × product). |
| **Actively exploited (KEV) products** | Installed products that have a vulnerability in their product line known to be actively exploited (on the CISA KEV list); below it, the number of devices they are installed on. |

The KEV indicator is shown only while the CISA KEV list is current (the list is downloaded from `www.cisa.gov` once a day; if the last successful download is older than 7 days or the server cannot reach this address, the indicator is not drawn at all). See [Addresses to allow](../kurulum/erisilmesi-gereken-adresler.md#cisa-kev-list-wwwcisagov).

Two additional rows may appear below the KEV indicator:

* **Past CISA due date: N** — Those of these products' KEV vulnerabilities whose CISA remediation due date has passed.
* **Open in installed version — products: N · installs: M** — If there is an [Installed version evaluation](../cve/kurulu-surumler.md) result, the products and installs whose actively exploited vulnerability is **still open in the installed version**. This row confirms that the vulnerability is really in your installed version, not just in the product line; it is the strongest signal for prioritization.

## Severity distribution

Distribution of CVEs by CVSS band:

| Band | CVSS |
|---|---|
| **Critical** | 9.0 and above |
| **High** | 7.0 – 8.9 |
| **Medium** | 4.0 – 6.9 |
| **Low** | 0.1 – 3.9 |

When you click a band, the CVE list opens filtered to that band.

## New CVEs per month

A trend chart showing the number of new CVEs published each month that match catalog products.

## Links

* Clicking the **Critical-risk products** box opens the CVE list filtered to the **Critical** band.
* Clicking the **Outdated installs with known CVEs** box opens the **Applications (SCCM)** channel filtered to critical-risk products and sorted by installed device count.
* **Open CVE list** — opens the CVE list.
* **See critical products** — opens the CVE list filtered to the **Critical** band.
