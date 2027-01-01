# Addresses to allow

[Türkçe](../../docs/kurulum/erisilmesi-gereken-adresler.md)

This page collects in one table **all** the addresses that the Easy2Patch server must reach on the internet: address, port, what it is used for, when it is needed and what happens if it is blocked. Give this table to your proxy or firewall administrator.

The same list is also inside the application: **Settings › General Settings › [Proxy](../ayarlar/genel-ayarlar/proxy.md) › Addresses to allow**. The list on screen depends on your license and the notification channels you configured (for example Intune rows are not shown without an Intune license), and **Test proxy** tries every address in the same list.

> [!NOTE]
> All connections to the internet use the proxy setting of Easy2Patch. If a proxy is used, permit **CONNECT** (443 for HTTPS) on the proxy for the addresses below. Connections on the local network (SQL Server, SCCM, WSUS, Syslog, LDAP) are not in this table; see [Requirements and permissions](gereksinimler-ve-izinler.md).

## Address table

| Address | Port / protocol | What for | When needed | Required? | If blocked |
|---|---|---|---|---|---|
| `license.arksoft.com.tr` | 443 / HTTPS | License verification, activation, version check | In every installation | **Required** | The license cannot be verified; when the offline copy expires, the free feature set applies (event 3722 / 3721). |
| `license.arksoft.com.tr` (catalog) | 443 / HTTPS | Catalog package and updates | In every installation | **Required** | The catalog is not updated (event 5001). |
| Vendor download servers (for example `dl.google.com`, `download.mozilla.org`; vary with the products in the plan) | 443 / HTTPS, 80 / HTTP for some vendors | Downloading installation files of the products in the plan | In every installation that publishes | **Required** (for the products in the plan) | Publishing of that product stops at the content download step (event 5103). The list on screen shows up to 10 of the most frequently used servers of the products in the plan. |
| Timestamp server (selected in the Certificate settings; default `timestamp.digicert.com`). Other addresses in the default list: `timestamp.sectigo.com`, `timestamp.globalsign.com`, `timestamp.acs.microsoft.com`, `timestamp.identrust.com`, `rfc3161timestamp.globalsign.com`, `timestamp.entrust.net` | 80 / HTTP (RFC 3161) | Timestamp for script and package signatures, audit record seal | Signed publishing and audit seal | **Required** (at least the selected server) | The script is signed without a timestamp (event 3130 / 3131); unreachable servers are reported every 6 hours with event 3960. |
| `login.microsoftonline.com` | 443 / HTTPS | Microsoft Entra sign-in (Intune, Graph, sign-in with Entra ID) | If an Intune license, e-mail through Microsoft Graph or sign-in with Entra ID is used | **Required** (for that feature) | Intune operations and sign-in with Entra ID do not work. |
| `graph.microsoft.com` | 443 / HTTPS | Intune and Microsoft 365 operations, e-mail through Graph, environment score | Same condition | **Required** (for that feature) | Intune publishing, Graph e-mail and the related score metrics do not work. |
| Server of the catalog packages (same as the package addresses in the classic catalog) | 443 / HTTPS | Store apps catalog (`StoreCatalog/latest.json`, `StoreApps.cab`) and Store app packages | Advanced, Enterprise and Demo license | **Required** (for Store apps) | The Store catalog is not updated and the page states the reason; Store publishing stops at the content download step ([Store apps](../yazilim-yonetimi/store-uygulamalari.md)). |
| `*.blob.core.windows.net` | 443 / HTTPS | Uploading Intune application content | Intune license | **Required** (for Intune) | Intune publishing stops at the content upload step (event 3822). |
| `api.securitycenter.microsoft.com` | 443 / HTTPS | Environment score: Microsoft Defender for Endpoint metrics (not for publishing) | Enterprise / Demo license, Intune connection and, for the score, Defender permissions granted | Optional (for the environment score only) | Defender metrics of the environment score drop out of the calculation; publishing is not affected. |
| SMTP server (for example `smtp.office365.com:587`) | Defined port (587 / 465 / 25), CONNECT through the proxy | E-mail notifications | If an e-mail server is defined | **Required** (for e-mail) | E-mail notifications cannot be sent. |
| Teams webhook servers (for example `*.webhook.office.com`, `*.logic.azure.com`) | 443 / HTTPS | Teams notifications | If a Teams channel is defined | **Required** (for Teams) | Teams notifications cannot be sent. Permit the server name only; the secret part of the address is not shown in the list. |
| `api.telegram.org` | 443 / HTTPS | Telegram notifications | If a Telegram channel is defined | **Required** (for Telegram) | Telegram notifications cannot be sent. |
| `www.cisa.gov` | 443 / HTTPS | CISA list of actively exploited vulnerabilities (KEV) | In every installation | **Optional** | KEV information is not shown on any screen (dashboard, CVE list, product CVE window, installed versions, environment score); no other function is affected. |

## CISA KEV list (www.cisa.gov)

Easy2Patch downloads CISA's list of known exploited vulnerabilities (Known Exploited Vulnerabilities, KEV) from this address:

`https://www.cisa.gov/sites/default/files/feeds/known_exploited_vulnerabilities.json`

* **When:** the job **Known exploited vulnerabilities list (KEV)** (`kev.sync`) runs once a day, by default at 05:30; if the list has never been downloaded after an installation or upgrade, the first download is requested within a few minutes. The job can also be run by hand with **Run now** on the **Logs › [Jobs](../kayitlar/gorevler.md)** tab.
* **How much data:** if the list has not changed, the server answers "not modified" (HTTP 304) and nothing is downloaded; if it has changed, about 2 MB is downloaded. The download is limited to 2 minutes and 32 MB at most.
* **Proxy:** the download uses the [Proxy](../ayarlar/genel-ayarlar/proxy.md) setting of Easy2Patch; the proxy needs CONNECT permission for `www.cisa.gov:443`. The **CISA KEV list** row in the **Test proxy** table tries this.
* **Display rule:** KEV information is shown only if the list **has been downloaded successfully at least once and the last successful download is not older than 7 days**. If the list has never been downloaded or cannot be downloaded for more than 7 days, KEV boxes, columns, filters and the G3 metric of the environment score disappear completely from the screens (no 0 or "—" is shown), and the score neither rises nor falls because of KEV. When access is restored, KEV information appears again at the latest on the next daily run (or when the job is run by hand).
* **Events:** if it cannot be reached, warning **4250** "KEV list could not be downloaded" is written **once** per series of errors (reason: proxy setting unreadable, proxy rejected the credentials, proxy unreachable, name not resolved, TLS, timeout, HTTP status); when 7 days pass, **4251** "KEV information hidden" is written once; when access is restored, **2251** "KEV list can be downloaded again". When the list changes, **2250** "KEV list updated". The job does not count as "failed" when the list is unreachable (so no extra job failure alert every day). See [Event catalog](../kayitlar/olay-katalogu.md).

> [!NOTE]
> If you do not want access to this address, you do not need to do anything: KEV information is not shown, and all other functions work the same. The **4250** warning is written once.

## Check

* From the application: **Settings › General Settings › Proxy › Test proxy** — for each address, whether the proxy allows it, whether authentication passes, and the duration.
* From the server (if there is no proxy): `Test-NetConnection www.cisa.gov -Port 443`, `Test-NetConnection license.arksoft.com.tr -Port 443`.
