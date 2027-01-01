# CVE

[Türkçe](../../docs/cve/README.md)

The **CVE** page shows the security vulnerabilities (CVE) that match the products in the catalog and the vulnerability state of your installed versions. The page has three tabs:

| Tab | Content | Page |
|---|---|---|
| **CVE list** | All CVE records matching catalog products; severity, KEV, affected devices and publishing state | [CVE list](cve-listesi.md) |
| **Installed versions** | Open CVE and KEV evaluation of the installed versions in the inventory; the vulnerabilities an update will close. The tab is shown only when installed version evaluation is on. | [Installed versions](kurulu-surumler.md) |
| **No CVE info** | Products whose installed versions cannot be evaluated: not "no vulnerability" but "unknown". It is shown with a counter; available with licenses that have SCCM or Intune inventory. | [Products with no CVE info](cve-bilgisi-olmayanlar.md) |

## Basic concepts

| Concept | Meaning |
|---|---|
| **CVE** | The id of a publicly disclosed security vulnerability (for example `CVE-2026-12345`). |
| **CVSS** | The severity score of the vulnerability from 0 to 10. Bands: **Critical** ≥ 9.0 · **High** 7.0–8.9 · **Medium** 4.0–6.9 · **Low** 0.1–3.9. |
| **KEV** | CISA's list of "actively exploited vulnerabilities" (Known Exploited Vulnerabilities). A vulnerability on KEV is being used by attackers in the field; CISA sets a remediation due date for each. |
| **CWE** | The weakness class of the vulnerability (for example CWE-787 out-of-bounds write). |
| **Source of KEV information** | The KEV list is downloaded once a day from the list published by CISA (`www.cisa.gov`) (task **Known exploited vulnerabilities list (KEV)**). KEV information is shown only if the list was downloaded successfully and the last successful download is **not older than 7 days**; otherwise the KEV boxes, columns and filters do not appear on any screen (not 0 or "—"). Details: [Addresses to allow](../kurulum/erisilmesi-gereken-adresler.md#cisa-kev-list-wwwcisagov). |
| **Product line and installed version** | A CVE affects specific versions of a product. The **CVE list** is at product line level; the **Installed versions** tab shows whether the vulnerability is really present in your installed version. |

The overall security and patch compliance evaluation of your environment is now shown with a single score, in the **Environment score** on the **Dashboard** and on the score detail page; there is no separate benchmark tab on this page.

To view this page, your role only needs the CVE view permission (all roles except Report Operator and Service).
