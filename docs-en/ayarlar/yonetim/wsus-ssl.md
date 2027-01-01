# WSUS SSL

[Türkçe](../../../docs/ayarlar/yonetim/wsus-ssl.md)

The **Settings › Management › WSUS SSL** page sets up Easy2Patch's work with WSUS (and, if you use SCCM, the software update point) over HTTPS in a few clicks, and reverts to HTTP if needed. The page **changes** the WSUS server and the SCCM configuration; no change is made on its own, every change starts with your approval.

To **view** the page you need the `settings.wsusssl.view` permission: the **Read-Only**, **Update Manager** and **Administrator** roles have it. With this permission, the status summary, the last check and the steps of the running or last operation are shown read-only; buttons are disabled. To refresh the status, save settings, run the flow, use **Fix**, PFX import, the script package and **Go back to HTTP**, you also need the `settings.wsusssl.manage` permission; only the **Administrator** role has it. Any license with the WSUS capability is enough; for the sections that belong to SCCM (update point, third-party settings, client signing trust, synchronization and scan status) you need an **Advanced**, **Enterprise** or **Demo** license; without an SCCM license these sections are not shown. Details: [Features shown by license](../../lisans/lisansa-gore-ozellikler.md).

> [!NOTE]
> Account, WinRM, port, certificate, SCCM console and database requirements are in the [Requirements and permissions › WSUS SSL](../../kurulum/gereksinimler-ve-izinler.md#12-wsus-ssl) section. To check the prerequisites in advance, you can use the [Installation prerequisites › WSUS SSL check](../../kurulum/on-kosullar-powershell.md#8-wsus-ssl-prerequisite-check-read-only) script.

## How does the page work?

When the page opens, the **last known status is shown at once** (the last check is stored in the Easy2Patch database). If the last check is older than five minutes, the status is refreshed in the background; meanwhile the old values and their time stay on the screen and "Refreshing…" is shown.

The summary has five rows:

| Row | Meaning |
|---|---|
| **WSUS** | State of WSUS: **HTTPS (8531)**, **HTTP (8530)**, **Partly** (some settings on SSL, some not) or **Unknown** (the server could not be read). |
| **SCCM software update point** | HTTPS / HTTP state of the software update point on this WSUS server (only with an SCCM license and if WSUS is not standalone). |
| **Easy2Patch connection** | The address and protocol Easy2Patch uses to connect to WSUS ([Connection › WSUS](../baglanti-ayarlari/wsus.md)). |
| **SCCM third-party updates** | State of third-party updates in the update point component and the default client settings (**On**, **Off**, **Partly**). |
| **Client signing trust** | Whether the WSUS signing certificate is deployed to clients with SCCM; if the certificate changed, **Not up to date** and an **Update** button. |

The main button changes with the state:

* **Switch to SSL** if WSUS is on HTTP, **Complete** if partly on SSL: opens the four-step flow.
* If WSUS is on HTTPS, **Verify again** (step 4 directly) and **Change certificate** (starts from step 2).
* The **⋯** menu has **Go back to HTTP** and **Manual steps (script package)**.

The **Last operation** row shows the name, result and time of the last operation; **Detail** opens the steps. The **Technical details** section has rows for the IIS HTTPS binding, the SSL requirement (on how many of the 5 web services it is on), the directories left on HTTP and the WSUS SSL setting (registry).

The flow has four steps: **Pre-check → Certificate → Apply → Verify**. You can close the flow at any time with **Close**; settings are saved field by field, so nothing is lost. The step where the flow stopped is stored in the Easy2Patch database: if the page was closed while the flow was open, it opens directly on that step when reopened; if you closed it with **Close**, **Switch to SSL** / **Complete** continues the flow from where it stopped. **Finish** in the **Verify** step deletes the record.

While an operation is running, WSUS SSL settings are not saved (the server returns "Another WSUS SSL operation is running." and the fields are locked); they can be edited again when the operation ends.

## Pre-check

You do not type anything. The name of the WSUS server is found from the **Connection › WSUS** setting (if it is a short name, the full name in DNS is used). Easy2Patch runs the operations here if WSUS is on this server; otherwise it uses a remote connection (WinRM) and its own account (Kerberos). **Change** opens only the server name; suggestions come from Easy2Patch's WSUS connection, DNS, the WSUS server's own name and the names in the certificates.

Each check is one row: green (OK), yellow (warning; does not block progress) or red (problem; **Next** stays disabled). Next to red and yellow rows, **How?** opens the related section on this page.

If the remote server rejects the connection (access denied, remote connection not established, account is not an administrator), **Enter an account** opens on the same row: type the account (`DOMAIN\user`) and its password and click **Save and try again**. The password is stored encrypted and is not written to the screen or logs.

### Administrator rights

The account that performs the operation must be in the local **Administrators** group on the WSUS server: the Easy2Patch application pool identity if WSUS is on this server; Easy2Patch's own account or the remote connection account you enter if it is remote. Check on the WSUS server: `Get-LocalGroupMember Administrators`.

### WinRM access

A remote WSUS server is managed with PowerShell remoting (WinRM). Run once as administrator on the WSUS server:

```powershell
Enable-PSRemoting -Force
```

Test from the Easy2Patch server: `Test-WSMan wsus01.contoso.local` and `Test-NetConnection wsus01.contoso.local -Port 5985` (5986 if you use an HTTPS listener). In a domain, write the server with its **full name** (Kerberos does not work with an IP). For servers outside the domain, the WSUS server must be added to the `TrustedHosts` list of the Easy2Patch server. If the remote connection is to use HTTPS, turn on **Advanced › HTTPS for the remote connection**.

### WSUS and IIS

The WSUS role must be installed and the **WSUS Administration** IIS site must exist. If IIS or the site cannot be found, repair the WSUS installation (`Server Manager › Add Roles and Features`).

### SSL port

The SSL port (default **8531**) must be free or already bound to the WSUS site. If another IIS site uses this port, change that site's binding or select another port with **Advanced › SSL port**. If another certificate is bound on the port, a yellow warning is shown; **Apply** binds the selected certificate.

To open 8531 in the firewall (on the WSUS server):

```powershell
New-NetFirewallRule -DisplayName 'WSUS SSL 8531' -Direction Inbound -Protocol TCP -LocalPort 8531 -Action Allow
```

### Name resolution

The WSUS server name must resolve in DNS on both the WSUS server and the Easy2Patch server. Check with `Resolve-DnsName wsus01.contoso.local`; if needed, add an A record to DNS. If the name is not the server's own name (alias, load balancer), a yellow warning is shown; it is not a problem as long as the certificate contains this name.

### SCCM software update point

With an SCCM license, if there is a software update point (SUP) on this WSUS server, **Apply** switches it to HTTPS too. If it cannot be found, a yellow warning is shown and the SUP step is skipped. If the update point is registered under another name, type that name in the **Advanced › SCCM software update point server** field; if the site code is empty, it is taken from the SCCM connection.

### ConfigMgr console

The SCCM steps (update point, third-party settings, client signing trust, synchronization status) are done with the PowerShell module of the **ConfigMgr console** on the Easy2Patch server. If there is no console, install or repair it; the `$env:SMS_ADMIN_UI_PATH` variable must be filled. If you cannot install the console, run the SCCM scripts in the script package on a computer that has the console.

### Downstream WSUS servers

If there are downstream WSUS servers that synchronize from this WSUS server, their names are written in a yellow warning. After switching to SSL, synchronization on each downstream server must be changed to HTTPS. As administrator on the downstream server:

```powershell
Set-WsusServerSynchronization -UssServerName wsus01.contoso.local -PortNumber 8531 -UseSsl
```

WSUS administration consoles must also connect to the server with **Connect to Server › Use SSL › Port 8531**.

### Custom client settings

If there are **custom client settings** in SCCM that configure software updates, they take precedence over the default client setting in the collections they are assigned to. **Show** lists their names, priorities and collections. Easy2Patch **does not change** these custom settings; for third-party updates to work in these collections, set **Software Updates › Enable third party software updates = Yes** in the related custom setting yourself from the SCCM console.

## Certificate

The list is read from the computer store of the WSUS server (`LocalMachine\My`); only certificates for **server authentication** (Enhanced Key Usage: `1.3.6.1.5.5.7.3.1`) are shown.

* **Suitable certificates** are listed as cards. If there is only one suitable certificate, it is **selected automatically**; if there are several, the one whose name matches the WSUS server name exactly, is issued by a CA and is valid the longest is selected. When you select another card, the selection is saved at once; there is no separate "Save".
* The card shows the issuer, expiry date and days remaining, and short checks: **Name matches**, **Private key**, **Chain**, **Key length**, **Signature**, **Validity**. **Detail** opens the names in the certificate, the thumbprint and the template.
* **Not suitable** certificates are in a collapsed section; each is written on one line with its reason (no private key, expired, name not in certificate, the Easy2Patch server does not trust the root certificate, short key, MD5 signature, CA certificate).

Requirements for the certificate: the private key is on the WSUS server; it is within its validity dates; the WSUS server name is among the names in the certificate (SAN) (a single-level wildcard is accepted: `*.contoso.local` covers `wsus01.contoso.local`); the chain is trusted on both the WSUS server and the Easy2Patch server; RSA at least 2048 bits (ECDSA at least 256 bits); signature SHA-256 or higher (SHA-1 warning, MD5 not accepted); not a CA certificate.

### Getting a certificate

If you use an enterprise CA (AD CS), request a certificate on the WSUS server with **certlm.msc › Personal › All Tasks › Request New Certificate** from the **Web Server** (or your organization's SSL) template. Add **DNS = wsus01.contoso.local** (the name the clients use) in the **Subject Alternative Name** section. Optional command line method:

```ini
; wsus-ssl.inf
[NewRequest]
Subject = "CN=wsus01.contoso.local"
KeyLength = 2048
MachineKeySet = TRUE
Exportable = FALSE
[RequestAttributes]
CertificateTemplate = WebServer
SAN = "dns=wsus01.contoso.local"
```

```powershell
certreq -new wsus-ssl.inf wsus-ssl.req
certreq -submit wsus-ssl.req wsus-ssl.cer
certreq -accept wsus-ssl.cer
```

If the certificate was produced elsewhere, you can bring it in from the page with **Import PFX**. Easy2Patch does not request a certificate from AD CS on its own.

### Private key

The private key of the certificate must be on the WSUS server and must be readable. If the private key of the selected certificate **cannot be read**, **Fix** is shown on the card: with your approval, **read** permission is added on the key file on the WSUS server for the WSUS IIS pool (`IIS AppPool\WsusPool`). Before the previous permissions are changed, they are written to the `%ProgramData%\Easy2Patch\WsusSsl\key-acl-<date>.txt` file (file path and SDDL) and kept in the Easy2Patch record. To undo, on the WSUS server:

```powershell
$file = 'C:\ProgramData\Microsoft\Crypto\Keys\<file>'      # first line of the key-acl-<date>.txt file
$sddl = '<second line>'
$acl = Get-Acl -LiteralPath $file; $acl.SetSecurityDescriptorSddlForm($sddl); Set-Acl -LiteralPath $file -AclObject $acl
```

If the key file cannot be opened with this account either, **Fix** says "The private key file cannot be opened with this account." and changes nothing. In this case, grant read permission for **Administrators** and **IIS AppPool\WsusPool** on the WSUS server with **certlm.msc › certificate › All Tasks › Manage Private Keys**.

### Chain of trust

After switching to SSL, Easy2Patch connects to WSUS over HTTPS; therefore the Easy2Patch server must trust the root certificate of the certificate. If it does not, the certificate appears among the not suitable ones with the reason "The Easy2Patch server does not trust the root certificate" and the row has **Fix**: with your approval, the root certificate of the chain built on the WSUS server (**public key only**) is added to the **Trusted Root Certification Authorities** store of the Easy2Patch server. Only a self-signed root is added; the added root is in the Easy2Patch record and the event log (3592). To undo, delete that certificate under **certlm.msc › Trusted Root Certification Authorities** on the Easy2Patch server.

If the WSUS server does not trust the chain (a root or intermediate CA is missing), install the root and intermediate certificates on the WSUS server. **Clients** must also trust the root certificate; the enterprise CA root is normally already distributed with domain Group Policy. If you use a self-signed WSUS SSL certificate, distribute the root to clients with Group Policy (**Computer Configuration › Policies › Windows Settings › Security Settings › Public Key Policies › Trusted Root Certification Authorities**).

### PFX import

**Import PFX** asks for a `.pfx` or `.p12` file (at most 20 KB) and its password:

* The file is first opened only in memory on the Easy2Patch server; if the password is wrong, the file has no private key or the certificate is not for server authentication, nothing is sent to the WSUS server.
* The certificate is brought into the computer store (`LocalMachine\My`) of the WSUS server as **non-exportable**. Intermediate CA certificates in the file are added to the **Intermediate Certification Authorities** store; root certificates are not added to any store.
* The password and file content are not stored anywhere and not written to logs or audit records (masked in the audit record); they are sent to the WSUS server only at the moment of the operation, over an encrypted channel on a remote connection.
* The imported certificate is selected and the status is refreshed.

## Apply

The **What will be done** list comes from the server's plan:

* **WSUS:** HTTPS binding on port 8531 and the selected certificate, SSL requirement, WSUS SSL setting and restart (**about 1 minute of WSUS downtime**).
* **SCCM software update point:** HTTPS 8531 (if found).
* **Easy2Patch connection:** `wsus01.contoso.local:8531` HTTPS.
* **Turn on SCCM third-party updates** (with an SCCM license, selected by default).
* **Deploy the signing trust to clients** (with an SCCM license, selected by default) and **Collection** (default **All Desktop and Server Clients**).

The **Affected** section shows the number of SCCM clients that will use this server with HTTPS (the number opens the collection members report), **Copy values** for clients connected by Group Policy, and downstream WSUS servers.

**Apply** shows the same list in the confirmation window. After confirmation, the operation runs **in the background on the server**; the steps are shown live in the same area (in progress, done, failed, rolled back) and the duration of the running step is counted. The step state is also written to the database every few seconds while the operation runs. **The operation continues even if you close the page**; when you open the page again, the flow appears at the "Apply" step where it left off.

Only one WSUS SSL operation runs at a time; this rule also applies when the Easy2Patch application pool is recycled (while the old and new processes run together for a while) and with several Easy2Patch servers. The process that runs the operation (`MACHINE:PID`) is written to the operation record, and an application lock is held in SQL Server (`E2P.WsusSsl.Run`, `sp_getapplock`) during the operation. If another administrator starts an operation at that moment, saves a setting or runs **Go back to HTTP**, they get "Another WSUS SSL operation is running.". No extra database permission is needed for the lock (the `public` role is enough).

The SSL switch is a single unit and its order is:

1. **Backup.** The IIS configuration (`appcmd add backup E2P-WSUS-SSL-<date>`), the SSL settings of the nine virtual directories, the HTTPS binding and the `http.sys` certificate, WSUS registry values (`UsingSSL`, `ServerCertificateName`), the setting of the update point and Easy2Patch's WSUS connection are saved (`%ProgramData%\Easy2Patch\WsusSsl\backup-<date>.json` and `latest.json`). A snapshot of the first switch from HTTP is also saved separately and used when going back to HTTP.
2. **IIS HTTPS binding** and **certificate binding** (the HTTP 8530 binding is kept).
3. **SSL requirement** only on five web services: `ApiRemoting30`, `ClientWebService`, `DSSAuthWebService`, `ServerSyncWebService`, `SimpleAuthWebService`. `Content`, `Inventory`, `ReportingWebService` and `SelfUpdate` **stay on HTTP** as Microsoft recommends.
4. **WSUS SSL setting** (`wsusutil configuressl <name>`), then **WSUS restart** (WsusPool recycle, WsusService).
5. The **SCCM software update point** is switched to HTTPS.
6. The **Easy2Patch connection** becomes `name:8531` HTTPS.
7. The **HTTPS test** and the **WSUS connection test** are run from the Easy2Patch server.

If one of these steps fails, **the SSL switch is rolled back automatically** (in reverse order: Easy2Patch connection, update point, WSUS server); the steps become "Rolled back" and the red row shows the cause and **How?**. The raw error text is under **Detail**.

**SCCM third-party updates** and **client signing trust** are **separate units** that run after the SSL switch: if they fail, the SSL switch is not rolled back and the row shows **Try again**. If the SSL switch fails, these units are not run at all.

* **Third-party updates:** first the current values are backed up; third-party updates are turned on in the update point component and certificate management is set to the **Easy2Patch manages the certificate** mode ("Manually manage the certificate" in the SCCM console); **Default client settings › Software Updates › Enable third party software updates = Yes** is set. The "Configuration Manager manages the certificate" mode is not selected, because in that mode ConfigMgr replaces the WSUS signing certificate with its own certificate and Easy2Patch's publishing signature breaks ([Certificate](sertifika.md)). Custom client settings are not touched. If one fails, both settings return to the backed-up values.
* **Client signing trust:** the public key of the WSUS signing certificate is taken; a configuration item and compliance baseline named **Easy2Patch - WSUS signing certificate trust** are created or updated and deployed to the selected collection with remediation on. The certificate is added to the **Trusted Publishers** store on the client and, if self-signed, also to the **Trusted Root** store. Easy2Patch updates or deletes only objects whose description says "Created by Easy2Patch"; if there is another object with the same name, the operation stops.

### Clients connected by Group Policy

For clients that are not managed by SCCM and connect to WSUS through Group Policy, the address must be changed to SSL; Easy2Patch **does not change** Group Policy. **Copy values** copies these two lines to the clipboard:

```
WUServer=https://wsus01.contoso.local:8531
WUStatusServer=https://wsus01.contoso.local:8531
```

In Group Policy Management: open the policy **Computer Configuration › Policies › Administrative Templates › Windows Components › Windows Update › Specify intranet Microsoft update service location**; type `https://wsus01.contoso.local:8531` in the **Set the intranet update service for detecting updates** and **Set the intranet statistics server** fields. Check on the client after `gpupdate /force` with `Get-ItemProperty 'HKLM:\SOFTWARE\Policies\Microsoft\Windows\WindowsUpdate'`. If you go back to HTTP, type `http://...:8530` in the same fields. For SCCM-managed clients, the update point setting is enough.

## Verify

It runs once when the step opens and only reads (the last verification is stored):

| Row | What it shows |
|---|---|
| **HTTPS connection** | HTTPS handshake from the Easy2Patch server to WSUS (name and chain of trust). |
| **WSUS connection test** | That Easy2Patch's WSUS connection works with the new settings. |
| **SCCM software update point** | HTTPS / HTTP. |
| **SCCM synchronisation** | Last synchronization status of the update point and time of the last successful synchronization (read-only). |
| **Client scans** | Number of clients that scanned from this WSUS server in the last 24 hours and got an error; **Show** lists the clients, error codes and their meanings (at most 50). |
| **Clients connected by Group Policy** | **Copy values** and the instructions on this page. |

**Finish** returns to the summary. Easy2Patch does not start a synchronization; synchronization happens on SCCM's own schedule or from the console.

### SCCM synchronization

The status is read from SCCM's `SMS_SUPSyncStatus` information. If it failed, the error code is shown; check **Monitoring › Software Update Point Synchronization Status** in the SCCM console, `wsyncmgr.log` on the site server and the `WCM.log` / `WSUSCtrl.log` files on the update point. Common causes in the first synchronization after switching to SSL: the update point server does not trust the root of the certificate, and the name in the certificate does not match the update point name.

### Scan errors

The number is read from the existing SCCM database connection (`v_UpdateScanStatus`, read-only). Common codes:

| Code | Meaning | What to do |
|---|---|---|
| `0x800B0109` | The root certificate is not trusted | Distribute the root certificate to clients with Group Policy. |
| `0x800B010F` | The name in the certificate does not match the server name | Add the name the clients use to the SAN field of the certificate. |
| `0x800B0101` | The certificate has expired | Renew the certificate and apply it again with **Change certificate**. |
| `0x80072F8F` | A secure connection could not be made | Check the client's clock and the certificate chain. |
| `0x80072F0D` | The CA that issued the certificate is invalid or not trusted | Distribute the root and intermediate CAs to clients. |
| `0x80072EFD`, `0x80072EE2`, `0x8024401C` | Could not connect / timeout | Open port 8531 in the firewall and on the network. |

## Go back to HTTP

**⋯ › Go back to HTTP** in the summary is a single, protected operation. The window shows what will be done (the SSL requirement is removed, HTTP 8530, restart; update point HTTP 8530; Easy2Patch connection back to its previous name and 8530) and what is affected (number of SCCM clients, Group Policy values). Two optional choices are **off by default**:

* **Also restore the previous SCCM third-party settings** (shown only if Easy2Patch configured them earlier).
* **Also remove the client signing trust deployment** (shown only if Easy2Patch deployed it). Certificates already received by clients stay on the clients.

These options are left off because the third-party settings and signing trust are required for Easy2Patch publishes regardless of SSL.

The **Go back** button is enabled only when you type the **server name** (for example, `wsus01.contoso.local`). The operation runs in the background and the summary shows the live steps. Order: backup; the SSL requirement is removed on the five web services; the WSUS SSL setting is turned off (`UsingSSL=0`); restart; the update point returns to HTTP; the Easy2Patch connection returns to **its name from before the first SSL switch** and to the HTTP port; WSUS connection test. If a step fails, the same automatic rollback runs.

**The HTTPS binding on port 8531 and the certificate stay in place**; only the SSL requirement is removed. So switching to SSL again is fast and WSUS works normally on HTTP. If you also want to remove the binding, `geri-al.ps1` in the script package restores the last backup exactly.

## Advanced

The **Advanced** section in the pre-check step is closed by default; values are saved as soon as you leave a field:

| Field | Description |
|---|---|
| **SSL port** / **HTTP port** | Default 8531 / 8530; cannot be the same. |
| **Where operations run** | **Automatic** (default: here if WSUS is on this server, otherwise remote connection), **This server**, **Remote server (WinRM)**, **Scripts only (manual)** (nothing is run on the server). |
| **Remote connection account** / **Account password** | If empty, Easy2Patch's own account (Kerberos) is used. The password is stored encrypted and shown masked. |
| **HTTPS for the remote connection** | 5986 instead of 5985. |
| **SCCM site code**, **SCCM software update point server** | If empty, found automatically. |
| **Also change the SCCM software update point** | If off, the SSL switch and return do not touch the update point. |
| **I will do it manually: download the script package** | The script package below. |

## Manual steps (script package)

The `easy2patch-wsus-ssl-<name>.zip` package, filled with the saved values, is used when Easy2Patch cannot reach the WSUS server or when you want to make the change yourself. The scripts contain no password; run them in Windows PowerShell 5.1 opened as administrator.

| File | What it does | Where |
|---|---|---|
| `OKUBENI.txt` | Filled-in step list | — |
| `1-yedek.ps1` | IIS backup and snapshot | WSUS server |
| `2-iis-ssl.ps1` | HTTPS binding, certificate, SSL requirement | WSUS server |
| `3-wsusutil.ps1` | `wsusutil configuressl`, restart | WSUS server |
| `4-sccm-sup.ps1` | Update point HTTPS | Computer with the ConfigMgr console |
| `5-sccm-3rdparty.ps1` | Third-party updates and default client setting | Computer with the ConfigMgr console |
| `6-istemci-sertifika.ps1` | Client signing trust | Computer with the ConfigMgr console |
| `7-non-ssl.ps1` | Return to HTTP (the 8531 binding stays) | WSUS server |
| `geri-al.ps1` | Restores the `latest.json` backup exactly | WSUS server |
| `denetim.ps1` | Read-only status and HTTPS test | WSUS server |

After doing it manually, update Easy2Patch's WSUS connection on the [Connection › WSUS](../baglanti-ayarlari/wsus.md) page and click **Refresh** on this page.

## Events and audit

The operations of the page are WSUS SSL events in the **settings** category: 1590–1598 (switch to SSL, return to HTTP, third-party settings, client trust, step detail, PFX import, private key permission), 3590–3592 (rolled back, custom client settings, root certificate trust added), 5590–5595 (operation / check / SCCM status / fix / PFX failed, operation interrupted) and 7545 (rollback failed). Events contain no password, PFX content or private key. Every changing operation also goes to the audit record with the name of the person who did it. List: [Event catalog](../../kayitlar/olay-katalogu.md).

## Troubleshooting

| Symptom | Cause and solution |
|---|---|
| **Could not connect remotely (WinRM)** | See [WinRM access](#winrm-access). |
| **Access denied** / **The account is not an administrator** | In the pre-check, enter an account that is an administrator on the WSUS server with **Enter an account**; see [Administrator rights](#administrator-rights). |
| **The ConfigMgr console was not found** | See [ConfigMgr console](#configmgr-console). |
| **The HTTPS connection could not be established** | The name in the certificate or the root trust of the Easy2Patch server; see [Chain of trust](#chain-of-trust). The SSL switch was rolled back automatically. |
| **The WSUS connection failed with the new settings.** | The SSL switch was rolled back. Check **Detail** of the failed row in the steps, check port 8531 and the certificate, and apply again. |
| **The rollback could not be completed** | WSUS may be in a half state. Run `geri-al.ps1` from the script package as administrator on the WSUS server (`%ProgramData%\Easy2Patch\WsusSsl\latest.json`), then verify with `denetim.ps1`. If needed, `appcmd restore backup E2P-WSUS-SSL-<date>`. |
| **The operation was interrupted** | The Easy2Patch process running the operation stopped (the application pool shut down or the server restarted); the automatic rollback did not run. The operation counts as "interrupted" only if the running process no longer exists (the database lock is released; if the lock cannot be read, the process is not alive on this machine or the operation record has not been updated for two minutes); if the old process is still running, the operation shows as "in progress" and you wait for it to end. In the warning, select **Complete** (runs the same operation again: when switching to SSL, the flow opens at the step where it stopped) or **Go back** (**Go back to HTTP** when switching to SSL, switching to SSL again when returning to HTTP). The steps are shown in their state at the moment of interruption; the backup name is in the operation details. |
| **Another WSUS SSL operation is running.** | Wait for it to finish; the running operation is shown live in the summary. |
| **An SCCM object with the same name exists** | Rename or remove the configuration item or compliance baseline with the same name that Easy2Patch did not create, then **Try again**. |
| **The WSUS signing certificate could not be read.** | First apply the WSUS signing certificate on the [Certificate](sertifika.md) page, then **Try again**. |
| **The PFX file could not be opened** | Check the password and the file; the file must have a private key and server authentication usage. |
| **The private key file cannot be opened with this account.** | See [Private key](#private-key). |
| **The SCCM database could not be read.** (scan errors) | Check the database setting and the read permission of the account on the [SCCM connection](../baglanti-ayarlari/sccm.md) page. |

For general error codes, see the [Event catalog](../../kayitlar/olay-katalogu.md) and [SCCM/WSUS helper and API address](../../sorun-giderme/sccm-wsus-yardimcisi.md) pages.
