# Proxy

[Türkçe](../../../docs/ayarlar/genel-ayarlar/proxy.md)

The **Settings › General Settings › Proxy** page determines through which proxy server **all** of Easy2Patch's connections to the internet go. If your organization has no direct access to the internet, fill in this page before you activate the license, and check it with **Test proxy**.

![Proxy settings](../../../docs/.gitbook/assets/ayarlar-proxy.png)

| Field | Default | Description |
|---|---|---|
| **Use proxy** | Off | When on, all connections to the internet go through this proxy. When off, the proxy setting of the operating system is used (servers usually have none, which means a direct connection). |
| **Server** | — | Name or IP address of the proxy server (for example `proxy.corp.local`). Required when the proxy is on; an empty name, a name with spaces or a name longer than 253 characters is not saved. If written in the form `http://proxy:3128`, only the name is taken. To use the operating system proxy, leave **Use proxy** off. |
| **Port** | 8080 | Port the proxy listens on. Required; a value outside 1–65535 is not saved. |
| **Authentication** | Application pool identity | See the table below. |
| **User name** | — | Required for the user name and password types (for example `svc_proxy` or `DOMAIN\svc_proxy`). |
| **Password** | — | Stored encrypted on the server and written to no log. A saved password is shown masked with **Saved** below it; it is kept as long as you do not change it. **If the server, port or user name is changed, the saved password is not used with the new values:** the field reads "enter the password again" below it, and saving and testing are not done until the password is entered again (the server applies the same rule; the saved password is not sent to another proxy). |
| **Domain** | — | Windows domain of the account for NTLM and Kerberos (for example `CORP`). Not needed if the user name is written as `DOMAIN\user`. |
| **Addresses reached without the proxy** | — | Local network addresses to reach directly (without the proxy); separated by `;` or line breaks. Forms: `server.corp.local`, `*.corp.local` (the domain and every name under it), `10.*`, `192.168.1.*`, `10.0.0.0/8`, `fd00::/8`, single address, `<local>` (dotless names). An unrecognized entry prevents saving. |
| **Reach dotless server names without the proxy** | On | Names without a dot, such as `sccm01`, count as local network. |

The server also checks when saving: port 1–65535, the server name when the proxy is on, recognition of every entry in the bypass list and field lengths (server 260, user name and domain 256, password 512, bypass list 4000 characters). A value that does not comply is not saved and the reason is reported with the related field.

## Required permissions

| Action | Permission |
|---|---|
| See the page and the **Addresses to allow** list | View general settings (`settings.general.view`) |
| Save and **Test proxy** | Change general settings (`settings.general.write`) |

Which permissions the roles carry: [Roles](../yonetim/roller.md).

The application's own address (`localhost`, `127.0.0.1`, `::1`) is always reached directly. SQL Server, SMS Provider, WSUS and Syslog connections do not use the proxy (local network).

## Authentication types

| Type | What is sent | When to select it |
|---|---|---|
| **Application pool identity (Windows integrated) or anonymous** | No user name is sent. If the proxy asks for Windows integrated authentication (NTLM / Kerberos), the account of the IIS application pool answers. | An anonymous proxy, or a proxy that permits the pool account (for example `CORP\svc_e2p` or the computer account). This is also the "anonymous" option in 4.0. |
| **User name and password (method offered by the proxy)** | The strongest method the proxy offers: Kerberos (Negotiate), NTLM, Digest, Basic. | The proxy offers more than one method, or you are not sure which one it offers. |
| **User name and password: Basic** | Basic only. | A proxy that offers no method other than Basic. The password goes to the proxy encoded (not encrypted); keep the proxy connection on the local network. |
| **User name and password: NTLM** | NTLM only (the password is never sent to the proxy). | A proxy that uses NTLM, when falling back to Basic is not wanted. |
| **User name and password: Kerberos (Negotiate)** | Negotiate only (Kerberos; otherwise NTLM within SSPI). | A proxy that uses Kerberos. The SPN `HTTP/<proxy name>` must be defined for the proxy server; if the proxy is written as an IP address, NTLM is used instead of Kerberos. |

If the proxy rejects the credentials (HTTP 407), the events and the test table show the reason separately as **proxy authentication**.

## Test the proxy

The **Test proxy** button tries the connection the application will make for each target class with the values in the form (which may not be saved yet) and shows a table: target, address, proxy used (or *direct*), result and duration.

The targets depend on your license and configuration and are the same as the **Addresses to allow** list: the Microsoft Defender row (for the environment score) appears only with a license that has the Defender capability, Intune content upload only with an Intune license, and Microsoft sign-in and Graph only with a license that has the Intune or Defender capability (or if e-mail through Microsoft Graph is defined); these rows are absent with an expired license.

| Target | What is tried |
|---|---|
| License, Catalog | `license.arksoft.com.tr:443` |
| Microsoft sign-in | `login.microsoftonline.com:443` |
| Microsoft Graph | `graph.microsoft.com:443` |
| Microsoft Defender (environment score) | `api.securitycenter.microsoft.com:443` |
| Intune content upload | A probe name for `*.blob.core.windows.net:443`. Because the real upload addresses are created only during an upload, the result can be **Allowed by the proxy (probe name does not exist)**; this is the expected result. If it is **Blocked by the proxy**, allow `*.blob.core.windows.net` on the proxy. |
| Timestamp server | A real RFC 3161 timestamp request to the server selected in the certificate settings. |
| E-mail server | `CONNECT server:port` through the proxy for each defined SMTP server (servers that send with Microsoft Graph are on the Graph row). |
| Teams notification | Only the server names of the defined webhook addresses (the secret part of the address is not used and no message is sent). |
| Telegram notification | `api.telegram.org:443` (if a Telegram channel is defined; no message is sent). |
| Vendor download server | Up to 10 of the most frequently used servers in the installation file addresses of the products in the plan (server name and port only). |
| CISA KEV list | `www.cisa.gov:443` — list of actively exploited vulnerabilities (optional; if it cannot be reached, KEV information is not shown). |

Results: **Reached**, **Proxy rejected the credentials** (HTTP 407), **Blocked by the proxy** (with the proxy's HTTP status code), **Unreachable**, **Timed out**, **Proxy setting unreadable**.

## Where the proxy is used

When the proxy is on, all of the following connections go through it without exception:

* License activation, recheck, registration, demo request, version check, feedback,
* Catalog sync (downloading the catalog package),
* Downloading installation files from vendor addresses, **Download from URL** for custom applications and address verification,
* Getting Intune and Entra ID tokens (`login.microsoftonline.com`), Microsoft Graph calls, Intune content upload and export downloads (Azure Blob),
* Sign-in verification with Entra ID (OpenID metadata, signing keys, user / group search),
* Microsoft Defender for Endpoint (environment score only),
* Timestamps: SCCM script signature and audit record seal,
* E-mail notifications: sending with Microsoft Graph and SMTP (`CONNECT` through the proxy), Microsoft 365 / Google sign-in,
* Teams and Telegram notifications, Teams messages of scheduled reports.

The proxy setting applies to the next connection as soon as it is saved (no need to restart the application). If the setting database is temporarily unreadable, the last known setting is used; if the setting has never been read, the connection is **not tried directly** and is reported as an error.

## Addresses to allow

The **Addresses to allow** table at the bottom of the page lists, read-only, all external addresses the server must reach: target and purpose, address, port and **Required** / **Optional**. The list depends on your license and defined notification channels; **Test proxy** tries the same list. Detailed table and what happens if they are blocked: [Addresses to allow](../../kurulum/erisilmesi-gereken-adresler.md).

## Address list to give your proxy administrator

The proxy must permit **HTTPS (CONNECT 443)** to the following targets:

| Address | What for |
|---|---|
| `license.arksoft.com.tr` | License and catalog |
| Vendor installation file addresses (vary with the products in the catalog; HTTP 80 and HTTPS 443) | Downloading installation files |
| `login.microsoftonline.com` | Intune, Entra ID, environment score, Microsoft 365 e-mail sign-in |
| `graph.microsoft.com` | Intune, Entra ID, environment score, Microsoft Graph e-mail |
| `*.blob.core.windows.net` | Intune content upload and export download |
| `api.securitycenter.microsoft.com` | Environment score: Microsoft Defender for Endpoint metrics (if used; not for publishing) |
| Timestamp servers (HTTP 80): selected server, `timestamp.digicert.com`, `timestamp.sectigo.com`, `timestamp.globalsign.com` | Script signature and audit seal |
| SMTP server and port (for example `smtp.office365.com:587`, `smtp.gmail.com:587`; CONNECT permission is needed) | E-mail notifications. If the proxy does not permit CONNECT to the SMTP port, select the **Microsoft Graph** sending method for Microsoft 365 (HTTPS 443). |
| `oauth2.googleapis.com` (if sending with Google is used) | Google e-mail sign-in |
| Teams webhook servers (`*.logic.azure.com`, `*.powerplatform.com`, `*.powerautomate.com`, `*.webhook.office.com`) and `api.telegram.org` | Notification channels |
| `www.cisa.gov` (optional) | CISA list of actively exploited vulnerabilities (KEV), once a day; if it cannot be reached, KEV information is not shown |

## Connections that cannot use the proxy

* **SQL catalog source:** if the catalog source is set to connect to a SQL Server database instead of a package (zip), this connection cannot go through the proxy (the SQL Server protocol does not support HTTP proxies). That SQL server must be on the local network or allowed separately on the firewall. The default package (zip) mode uses the proxy.
* **Timestamp of WSUS package publishing:** in local publishing to WSUS, the signature and timestamp of the package are obtained by the Microsoft WSUS management component on the server where the SCCM/WSUS helper runs; this component uses the **WinHTTP proxy setting** of that server, not the proxy setting of Easy2Patch. On networks where a proxy is mandatory, run `netsh winhttp set proxy proxy-server="proxy.corp.local:8080" bypass-list="<local>;*.corp.local"` as administrator on that server (for proxies that require authentication, WinHTTP uses Windows integrated authentication with the machine account).
* The **operating system and IIS** components' own connections (Windows Update, downloading certificate revocation lists) use the Windows proxy setting.

> [!NOTE]
> If your proxy server performs SSL inspection (interception), the root certificate of the proxy must be trusted on the Easy2Patch server. Otherwise, connections fail with a certificate error while **Trusted SSL websites only** is on.
