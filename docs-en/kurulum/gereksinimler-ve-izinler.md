# Requirements and permissions

[Türkçe](../../docs/kurulum/gereksinimler-ve-izinler.md)

This page collects in one place the permissions, accounts, folders, registry keys, certificates, database rights and network access that Easy2Patch needs **while running**. Each row tells you: what the requirement is, which feature breaks if it is not met, which symptom (event number) you see, and how to check or grant it.

The setup program grants most of these permissions. Use this page if you installed manually, changed the account later, or saw a "grant permission" suggestion in an event log. To check them all at once, run the [check script](on-kosullar-powershell.md#7-check-script-read-only) on the [Installation prerequisites — PowerShell scripts](on-kosullar-powershell.md) page; the script changes nothing.

> [!NOTE]
> You see event numbers in the **Event Viewer › Applications and Services Logs › Easy2Patch** log and on the **Logs** page. The "Suggestion" sentence at the end of an event usually corresponds to a row on this page. See [Event catalog](../kayitlar/olay-katalogu.md).

## Accounts: application pool identity

The web application (and the scheduler inside it) runs with the identity of the `Easy2Patch` application pool, and the SCCM/WSUS helper with the identity of the `ConfigMgr` pool. "Pool identity" in the tables below means this account:

| Identity type | ACL / SQL name | Note |
|---|---|---|
| ApplicationPoolIdentity (default) | `IIS AppPool\Easy2Patch` | On systems over the network (SQL, SCCM, WSUS, shares) it appears as the computer account of the server: `DOMAIN\SERVER$`. On remote systems, grant permissions to this account. |
| Domain service account | `DOMAIN\svc-e2p` | Recommended option: network permissions are granted to a single account. |
| gMSA | `DOMAIN\gmsa-e2p$` | The trailing `$` is also written in the ACL and SQL login name. |
| LocalSystem | `NT AUTHORITY\SYSTEM` | It already has full rights on local resources; no registry or folder permission is needed. On remote systems it appears as the computer account. |

## 1. License: offline copy and license server

| Requirement | Why | Symptom | Check / grant |
|---|---|---|---|
| Outbound **443/TCP** access to the license server (`license.arksoft.com.tr`); if there is a proxy, it is defined in Settings › General Settings › [Proxy](../ayarlar/genel-ayarlar/proxy.md) | A license is needed for license validation and catalog synchronization | Event **3722** (server temporarily unreachable), **3721** (offline copy older than allowed; free feature set), **5720** (license could not be read) | `Test-NetConnection license.arksoft.com.tr -Port 443`; [check script](on-kosullar-powershell.md#7-check-script-read-only) |
| A valid license account (email and password) | The license server validates the account | Event 5720, suggestion "check the license account" | Test the account on the Settings › License page |
| A place to write the offline copy (section below) | Keeps the license while the license server cannot be reached | Event **3720** | See below |

### Offline license copy and pool identity

When the license is validated, an offline copy is stored; if the license server cannot be reached for a short time, licensed features keep working thanks to this copy. Where the copy is written depends on the version.

**4.1.13 and earlier: registry (`HKLM\SOFTWARE\Easy2Patch`)**

The copy is written to the `HKLM\SOFTWARE\Easy2Patch` key (`StableGuid` value). By default only **LocalSystem** (and Administrators) can write to this key. If the application pool is ApplicationPoolIdentity, a domain service account or a gMSA, writing is denied:

* The license is still validated and the application works, but because the copy could not be written, event **3720** ("The offline license copy could not be saved") occurs.
* Result: during an outage in which the license server cannot be reached, the application cannot bridge the license; licensed features turn off.

Give the pool identity **Set Value** and **Create Subkey** permission on the key. Run the script as administrator; for a gMSA, write the identity as `DOMAIN\name$`. Granting the permission again changes nothing.

```powershell
# --- Change ---
$Identity = 'IIS AppPool\Easy2Patch'     # examples: 'CORP\svc-e2p'   'CORP\gmsa-e2p$'   (not needed for LocalSystem)
# ------------------
$key = 'HKLM:\SOFTWARE\Easy2Patch'
if (-not (Test-Path $key)) { New-Item -Path $key -Force | Out-Null }
$acl  = Get-Acl $key
$rule = New-Object System.Security.AccessControl.RegistryAccessRule(
          $Identity, 'SetValue,CreateSubKey,ReadKey', 'ContainerInherit', 'None', 'Allow')
$acl.AddAccessRule($rule)
Set-Acl -Path $key -AclObject $acl
Write-Host "Yazma izni verildi: $Identity -> $key"
```

Because the key is under the top-level `HKLM\SOFTWARE`, if you do not have permission to create the key, run the first lines above as administrator. After the permission is granted you do not need to restart the application pool; the copy is written at the next successful license validation.

**4.1.14 and later: database (no registry permission needed)**

The copy is stored in the Easy2Patch **database**, encrypted with Windows DPAPI (machine scope).

* It works with every pool identity (including gMSA); no registry permission or user profile is needed. The database write right is already there with `db_owner`.
* Each server keeps its own copy; a web farm or separate servers cause no problem.
* The copy is valid until the license's own expiry date; it is refreshed as soon as the license server can be reached again.
* If you move the database to a new server, **one successful online validation** must be done on that server (decryption is bound to the machine); after that the copy is used on the new server.
* If the copy cannot be accessed, event **3723** is written: check the database connection and the `db_owner` right.

## 2. Folders and files

| Requirement | Why | Symptom | Check / grant |
|---|---|---|---|
| Site folder: **Read & execute** for the pool identity | Loading the application files | HTTP 500.30 | `icacls "C:\Program Files\Easy2Patch\WebPortal\Web"` |
| **Modify** for the pool identity on the `Logs`, `App_Data` and `Download` folders | Log files, report/Edge profile, download cache | No logs are written; report and download errors | `icacls <folder> /grant "IIS AppPool\Easy2Patch:(OI)(CI)M"` |
| If another **download drive** is selected in Settings, **Modify** for the pool identity on that folder; enough free space | Downloading catalog and custom application files | Catalog/custom application download error (access denied; suggestion "grant write permission on the download folder"); if the disk is full, suggestion "free up space" | `icacls <download folder>`; `Get-PSDrive` for free space |
| **Read and write** for the pool identity on `appsettings.json`; **read** on `appsettings.Production.json` | Reading the connection string and settings; at first start, the connection strings (Easy2Patch database and, if given as plain text in the settings file, the catalog source `CatalogSource:ConnectionString`) are encrypted with the product key and written back to the same file. The encrypted value is not tied to the service account; it is decrypted even if the application pool or service account changes | Event **7520** (settings file cannot be read), **5524** (could not be written); the application does not start | `icacls ...\appsettings.json`; setup turns off inheritance on these files and gives access only to SYSTEM, Administrators and the service identity |
| SCCM **content share**: write and delete (Modify) for the pool identity, read for the SCCM site server | Copying SCCM application content; deleting old version folders that are no longer a content source in Microsoft Store apps ([Maintenance › Store content folders](../ayarlar/genel-ayarlar/bakim.md#store-content-folders)) | Publish error (suggestion "grant write permission on the content share") | Check share and NTFS permissions; the content folder must be a UNC path |
| `App_Data\Reporting\Backups`: **Modify** for the pool identity (create folder, write, delete old copy) | Taking a schedule backup so that scheduled reports keep their old scope in updates; if the backup cannot be made, schedules are not touched | Event **3367** (scheduled report could not be preserved; suggestion "check the write permission on the backup folder") | `icacls <site folder>\App_Data\Reporting\Backups`; details: [Scheduled reports](../raporlar/zamanlanmis-raporlar.md#schedule-backups). Backups contain recipient email addresses in plain text; keep the folder accessible to administrators only |
| Report delivery folder (if scheduled report folder delivery is selected): write for the delivery account | Dropping scheduled reports into the folder | Scheduled report delivery error (suggestion "check the write permission on the delivery folder") | Check the folder path and permission |

## 3. Certificates

| Requirement | Why | Symptom | Check / grant |
|---|---|---|---|
| Site certificate in `LocalMachine\My`, with a private key, for "Server Authentication" (EKU 1.3.6.1.5.5.7.3.1), containing the name used (SAN) and not expired | HTTPS binding | Browser certificate warning; the site does not start | `Get-ChildItem Cert:\LocalMachine\My \| Where HasPrivateKey` |
| The pool identity **must be able to read the local machine certificate store** (LocalMachine\My, LocalMachine\WSUS) | Listing the certificate screen and signing certificates | Event **5920** (certificate store could not be read); "private key not readable (permission)" in the list and event **3921** | Check that the pool identity can read the machine store |
| The certificate that signs SCCM scripts must contain **Code Signing** (1.3.6.1.5.5.7.3.3) in **Enhanced Key Usage**; only these certificates appear in the list. The key must be **RSA or ECDSA** (CNG or legacy CSP) | Signing the scripts | Certificate is not in the list; "no code signing usage" or "key type not supported" in the check | `Get-ChildItem Cert:\LocalMachine\My -CodeSigningCert` |
| A separate signing tool is **not needed**: signing is done inside Easy2Patch (.NET), `signtool.exe` is not used. `signtool.exe` left over from an old installation is deleted at startup | — | Event **4422** if it cannot be deleted (does not affect publishing) | Run the setup script again or delete the file manually |
| If **no separate certificate** is selected for SCCM script signing, the **WSUS signing certificate** is used: the same certificate must be in the **LocalMachine\My or LocalMachine\WSUS** store on the Easy2Patch server **with its private key**, and the private key must be readable by the pool identity (usually met if Easy2Patch is on the WSUS server) | Signing SCCM scripts with the WSUS certificate | Event **3131** cause: "the WSUS signing certificate is not in the certificate stores of this server" / "has no private key" / "cannot read its private key" | **Check** on the Certificate page; if WSUS is on another server, turn on **Use a separate certificate for SCCM scripts** |
| **Read** for the pool identity on the **private key of the code signing certificate** selected to sign SCCM scripts | Signing the scripts (a non-administrator account signs) | SCCM publishing fails at the signing step (suggestion "grant read permission on the private key") | [Section 5: private key permission](on-kosullar-powershell.md#5-private-key-permission-for-the-code-signing-certificate) |
| A time stamp server (RFC 3161) reachable through Easy2Patch's **proxy server setting**. SCCM script signing tries the selected server first, then `timestamp.digicert.com`, `timestamp.sectigo.com`, `timestamp.globalsign.com` (80/TCP) | Time stamps of signed scripts and WSUS packages | The script is sent unsigned, event **3130/3131**: cause "could not connect to the time stamp server", "proxy authentication (HTTP 407)" if the proxy rejects the identity | `Test-NetConnection timestamp.digicert.com -Port 80`; check the proxy setting and the server in Certificate settings |
| Clients trust the WSUS signing certificate | Packages published to WSUS and signed SCCM scripts run on clients | Installation rejected on clients (suggestion "check the WSUS signing certificate and the trust setting on clients") | The certificate must in all cases be in the **Trusted Publishers** store on clients; the **Trusted Root** store is needed only for a **self-signed** certificate (for a CA-issued certificate, it is enough that the root CA is trusted; an enterprise CA root is usually distributed automatically in the domain) |

## 4. Windows and IIS

| Requirement | Why | Symptom | Check / grant |
|---|---|---|---|
| IIS features (Web-Server … WebSockets, **Web-AppInit**, Asp-Net45) and **.NET 10 Hosting Bundle** (after IIS) | Running the application in IIS, live stream, automatic warm-up of the pool | HTTP 500.19; live stream "Connection unavailable" | [Section 1](on-kosullar-powershell.md#1-iis-features) |
| `Easy2Patch` pool: **AlwaysRunning**, idle timeout **0**, interval-based recycling **off** (may be at a specific time once a day at night, **01:30**; it must not coincide with the catalog synchronization window — default 03:00, at most 3 h); **preload** on in the application; **`applicationInitialization`** in `web.config` (if `Web-AppInit` is installed) | The scheduler runs inside the web application; if the pool shuts down, scheduled jobs stop | Scheduler "Not responding"; event **3305** | [Section 2](on-kosullar-powershell.md#2-application-pools-and-preload) |
| In the `ConfigMgr` pool, **Enable 32-Bit Applications = False**, .NET CLR v4.0 | Operation of the SCCM/WSUS helper | SCCM/WSUS operations HTTP 500; "The WSUS helper API could not be reached" | [Section 2](on-kosullar-powershell.md#2-application-pools-and-preload) |
| **.NET Framework 4.7.2** or later | SCCM/WSUS helper | The helper does not start | Built into the server (2019 and later) |
| Helper address `Easy2Patch address/ConfigMgr` and `/WSUS`; the server can resolve and connect to its own name | The main application talking to the helper | Event **3826** (the Easy2Patch application cannot be reached) | [SCCM/WSUS helper and API address](../sorun-giderme/sccm-wsus-yardimcisi.md) |
| Event Log source **`Easy2Patch`** (in its own `Easy2Patch` log); an administrator registers it, the pool identity cannot | Writing events to the Windows log | Events go to the `Application` log (source ".NET Runtime"); warning event **4486** | In an administrator PowerShell, `[Diagnostics.EventLog]::SourceExists('Easy2Patch')`; setup registers it |
| The old `Easy2PatchWorker` service must be off | The same jobs must not run in two places | Event 1311/1312; double run | [Section 6](on-kosullar-powershell.md#6-turning-off-the-old-easy2patchworker-service) |
| `web.config` removes the `X-Powered-By` header from responses (in every IIS version, `remove name="X-Powered-By"` in `customHeaders`) and, on **Windows Server 1709 / 2019 and later**, the `Server` header (`requestFiltering removeServerHeader="true"`) | Server software and version do not appear in response headers (the information disclosure finding in security scans) | The IIS of Windows Server 2016 does not recognize the `removeServerHeader` attribute; if it is in the file, every request returns HTTP 500.19. Therefore on Windows Server 2016 the `Server` header remains in responses and event **3410** does not warn for this header | Setup adds these settings and writes `removeServerHeader` only if IIS recognizes the attribute; an explicit choice you made in `web.config` (your own `X-Powered-By` header; `removeServerHeader="false"` if IIS recognizes the attribute) is kept. If IIS does not recognize the attribute, setup removes it from the `Web.config` of the portal and the `/ConfigMgr` helper application whatever its value (earlier packages always wrote it in the helper); if the helper's file cannot be read or written, setup gives a warning |

## 5. Report PDF / PNG export (Microsoft Edge)

Detailed script: [Section 4](on-kosullar-powershell.md#4-report-pdf--png-export-prerequisites).

| Requirement | Why | Symptom | Check / grant |
|---|---|---|---|
| **Microsoft Edge** (`msedge.exe`) on the server | PDF/PNG and document charts with a headless browser | PDF/PNG is not produced (suggestion "install Edge") | `Test-Path "${env:ProgramFiles(x86)}\Microsoft\Edge\Application\msedge.exe"` |
| `.playwright\node\win32_x64\node.exe` in the application folder | The driver that drives Edge | Export error (suggestion "reinstall the package") | Copy the package again |
| **Load User Profile = True** in the pool | Opening an Edge profile under the pool identity | Export error (suggestion "set Load User Profile to True") | [Section 4](on-kosullar-powershell.md#4-report-pdf--png-export-prerequisites) |
| **Modify** for the pool identity on the `App_Data\edge-profile` folder | Edge profile files | Export error (suggestion "grant Modify permission on the edge-profile folder") | Same section |
| `HeadlessModeEnabled` and `RemoteDebuggingAllowed` under `HKLM\SOFTWARE\Policies\Microsoft\Edge` **must not be 0** | If Group Policy is 0, Edge refuses to run headless | Export error (suggestion "set the policies to 1 or remove them") | Check script; fix the policy in Group Policy |
| The server can open its own report pages (processing address) | The report is captured by opening it on the server at its own address | Export error (suggestion "check the processing address") | Open the site address from the server in a browser |

If Edge closes as soon as it opens (event **4481**, for example exit code 1002), the event contains the last lines of Edge's own log for that start and whether the pool's user profile is loaded; the cause is mostly in these lines. **Settings › Scheduled reports › Test browser** shows the same information.

## 6. SQL Server

| Requirement | Why | Symptom | Check / grant |
|---|---|---|---|
| **`db_owner`** for the pool identity on the Easy2Patch database | Schema upgrade (migration), settings, license copy | `/api/v2/health/db` HTTP 503; event **6402**, **6422**; upgrade error at startup | SQL below |
| If there is no database: temporary **`dbcreator`**, or `db_owner` on an empty database created in advance by the DBA | Creating the database at first start | First start error | SQL below |
| On remote SQL with Windows authentication, a login for the **computer account** (`DOMAIN\SERVER$`) | ApplicationPoolIdentity is the computer account on the network | `/api/v2/health/db` 503 | SQL below |
| Database compatibility level **≥ 130**, SQL Server 2016 or later recommended | EF Core queries | Slowness, query errors | `SELECT compatibility_level FROM sys.databases WHERE name='Easy2Patch'` |
| **`db_datareader`** on the SCCM site database (`CM_<code>`) and **SUSDB** | Reports, inventory, the [Deployment status](../yazilim-yonetimi/dagitim-durumu.md) page (SCCM database only), WSUS publish verification; the change check of report results at the source also uses only this read permission (plain `SELECT`, no object is created at the source) | Event **5820** (data query failed), suggestion "could not connect to SUSDB" on the WSUS side; if the check is denied or exceeds the time limit, event **4475** (warning; with report, source object, database and time limit, at most once per hour per check) and the related reports are shown with "Data time" for the cache duration | SQL below |
| If WSUS is on the same server as Easy2Patch, **`UPDATE` on `dbo.tbUpdate (IsLocallyPublished)`** in SUSDB for the Windows account of the pool | Writing the local publish state of the update after publishing | Event **5141** | [SCCM and WSUS database permissions](sccm-wsus-veritabani-yetkileri.md) |
| **SHOWPLAN** for the reporting account (only if execution plan capture is on) | Writing the execution plan to the performance log | Event warning (suggestion "grant SHOWPLAN permission or turn off capture") | `GRANT SHOWPLAN TO [account]` |
| Server-level **VIEW SERVER PERFORMANCE STATE** (SQL Server 2022 and later) or **VIEW SERVER STATE** (earlier versions) for the reporting (SCCM read) account | A dataset of the SCCM inventory report reads the `sys.dm_os_sys_info` view | Event **3348** (report cache warm-up partly failed) repeats every hour | SQL below |
| Outbound access to SQL Server on **1433/TCP** (or the instance port) | All database connections | Connection errors | `Test-NetConnection SQL01 -Port 1433` |

```sql
-- Easy2Patch database (server: the SQL that Easy2Patch connects to)
USE [master];
CREATE LOGIN [IIS APPPOOL\Easy2Patch] FROM WINDOWS;   -- for local SQL. On remote SQL: [DOMAIN\SERVER$]; service account: [DOMAIN\svc-e2p]; gMSA: [DOMAIN\gmsa-e2p$]
USE [Easy2Patch];
CREATE USER [IIS APPPOOL\Easy2Patch] FOR LOGIN [IIS APPPOOL\Easy2Patch];
ALTER ROLE db_owner ADD MEMBER [IIS APPPOOL\Easy2Patch];
```

There is a ready script for the SCCM and WSUS databases: [SCCM and WSUS database permissions](sccm-wsus-veritabani-yetkileri.md). If WSUS is on the same server, do not change the SUSDB permissions of LocalSystem or the computer account manually.

```sql
-- account that reads the SCCM reports (SQL Server 2022 and later)
USE [master];
GRANT VIEW SERVER PERFORMANCE STATE TO [DOMAIN\account];

-- SQL Server 2019 and earlier
USE [master];
GRANT VIEW SERVER STATE TO [DOMAIN\account];
```

The account is the one Easy2Patch uses to connect to the SCCM database (with Windows authentication, the server's computer account on remote SQL; with SQL authentication, the account on the **Settings › Connection Settings** page). Without this permission, only the related report dataset is missing; event 3348 says that the related reports are run live when first opened.

> [!NOTE]
> Connections for the SCCM and WSUS databases are entered on the **Settings › Connection Settings** pages; if you use SQL authentication, grant read rights to the account there. Easy2Patch does not write to the SCCM database; in SUSDB it updates only the `tbUpdate.IsLocallyPublished` field, and it does this with the Windows account of the pool.

## 7. SCCM

| Requirement | Why | Symptom | Check / grant |
|---|---|---|---|
| A suitable **security role** in ConfigMgr for the pool identity (for example, Full Administrator, or the application and update management scope) | Creating applications, deployment, inventory | SCCM operations are rejected; event **5801** (connection test failed) | Configuration Manager console › Administration › Security › Administrative Users |
| Membership in the **SMS Admins** group on the SMS Provider server; WMI `root\SMS` remote enable; DCOM remote launch/activation | Access to SCCM over WMI | Event 5801 / 3824 (target connection could not be established) | `Get-LocalGroupMember "SMS Admins"` on the SMS Provider server; `wmimgmt.msc` security |
| **135/TCP** and dynamic RPC ports (49152–65535) to the SMS Provider | WMI / DCOM | Connection timeout | `Test-NetConnection SMSSERVER -Port 135` |
| **Configuration Manager console** installed on this server (if SCCM is used) | SCCM management assemblies; not included in the package, read from the installed console | Event **3823** (SCCM console not installed), **5823** (console assembly not found) | Install or repair the console. If the console was installed after Easy2Patch, run the `sccm-console.ps1` script ([SCCM console](../sorun-giderme/sccm-wsus-yardimcisi.md#sccm-console)) |
| If "exclude previous rings" is on in ring deployment (default), **Collection: Read, Create, Modify** in the SCCM security role; also **Modify Folder** and **Move Object** for the console folder; **All Systems** in the collection scope | Creating, synchronizing and keeping the ring helper collections (`E2P Ring · …`) in the **Device Collections › Easy2Patch Rings** folder | Without Create / Modify, event **4528** and the ring is deployed to its own collections; without folder permission the collection stays in the root | [Overlap between rings](../yazilim-yonetimi/halka-cakismasi.md#rights-the-sccm-account-needs) |
| In SCCM application deployment settings: an accessible **UNC content folder**, at least one **distribution point**, target **collections** | Publishing and deployment | Event **3204**, **5101/5102**; suggestion "specify a UNC path / select a distribution point / specify a target collection" | Settings › Deployment Settings › Application |
| Write permission on the content share | See [Folders](#2-folders-and-files) | Publish error | — |
| **Add/Remove Programs** hardware inventory class on in SCCM client settings | Per-device installed software inventory (third-party patch compliance, KEV device count, score G1/G3) | "0 devices in inventory" on the dashboard, patch compliance **Insufficient data**; inventory "missing" on the Data readiness card | SCCM console › Administration › Client Settings › Hardware Inventory › Set Classes |
| **Client health / client activity** data and **software update point scan** in SCCM | Score Performance and Security headings for SCCM (`v_CH_ClientSummary`, `v_UpdateScanStatus`) | Performance / Security **Insufficient data**; measure reason "no clients" / "report returned no rows" | SCCM console › Monitoring › Client Status; software update scan on clients. Details: [Environment score](../panel/ortam-skoru.md) |
| Code signing certificate and private key permission | See [Certificates](#3-certificates) | Signing step error | — |

## 8. WSUS

| Requirement | Why | Symptom | Check / grant |
|---|---|---|---|
| The pool identity is a member of the **WSUS Administrators** group on the WSUS server. If WSUS is remote, the computer account (`DOMAIN\SERVER$`) is added; **if WSUS is on the same server as Easy2Patch**, the helper pool identity itself is added (`IIS AppPool\ConfigMgr` or the account assigned to the pool) | Publishing content and managing updates with the WSUS API; on the same server, so that the WSUS API can read the setup key at startup | Event **5801** (WSUS connection test), WSUS publish error; on the same server, "The WSUS administration API could not be initialized on this Easy2Patch server" | On the WSUS server, `Get-LocalGroupMember "WSUS Administrators"`; on the same server, `net localgroup "WSUS Administrators" "IIS AppPool\ConfigMgr" /add`, then recycle the ConfigMgr pool. If WSUS is on the same server, the setup wizard adds the account assigned to the pool to this group itself ("WSUS Administrators membership" step; not needed for LocalSystem) |
| **WSUS administration API** on the Easy2Patch server (the `UpdateServices-API` feature if it is not the WSUS server) | Connecting to WSUS | Helper WSUS operations fail | `Install-WindowsFeature UpdateServices-API` |
| Outbound access to the WSUS port **8530/TCP** (HTTP) or **8531/TCP** (HTTPS) | WSUS administration connection | Connection error | `Test-NetConnection WSUS01 -Port 8530` |
| SUSDB read; if WSUS is on the same server as Easy2Patch, also update of `tbUpdate.IsLocallyPublished` | See [SCCM and WSUS database permissions](sccm-wsus-veritabani-yetkileri.md) | Publish verification error; event **5141** | The script on that page |
| **Software update point** synchronization (triggered manually if needed) | Published packages appear in SCCM | The package does not appear after publishing (suggestion "start synchronization manually") | SCCM console |
| A selected **time stamp server** and a signing certificate | Signing WSUS packages | Publish error | See [Certificates](#3-certificates) |

## 9. Intune, Microsoft Graph and Defender

| Requirement | Why | Symptom | Check / grant |
|---|---|---|---|
| **Entra ID app registration** (tenant ID, application ID, client secret) and Graph permissions with **admin consent** | Intune app/update publishing, device and environment score data | Event **5804** (Intune token could not be obtained), **5822** (connection settings missing), **5821** (Graph data could not be read), **3822** | Permission list: [Intune connection](../ayarlar/baglanti-ayarlari/intune.md#required-permissions); for missing ones, "Grant missing permissions" on the Connection › Intune page |
| **Global Administrator** or **Privileged Role Administrator** (activated in PIM) for the administrator who creates the app registration with the wizard | App registration and permission consent | The wizard errors (suggestion "try again with the role"); conditional access may block the device code flow | Entra administrator |
| **Application.ReadWrite.OwnedBy** for client secret renewal | Automatic renewal of the secret | Client secret expires (suggestion "grant rotation permission") | [Intune connection](../ayarlar/baglanti-ayarlari/intune.md) |
| Machine.Read.All and Score.Read.All for **Defender for Endpoint** (optional) | [Environment score](../panel/ortam-skoru.md): I-C13 Defender onboarding and health, I-C14 high-risk devices and Defender reference scores. | If missing, the related score measures are left out of the calculation; publishing is not affected | [Intune connection](../ayarlar/baglanti-ayarlari/intune.md#required-permissions) |
| Outbound **443/TCP**: `login.microsoftonline.com`, `graph.microsoft.com`, and `api.securitycenter.microsoft.com` if the Defender measures of the environment score are used | Token retrieval and Graph calls; Defender calls only for the environment score (GET only) | Events above | `Test-NetConnection graph.microsoft.com -Port 443` |
| **Enterprise** or **Demo** license | Intune features | Intune screens are not shown; suggestion "Check that the license includes Intune." | [Features shown by license](../lisans/lisansa-gore-ozellikler.md) |
| For [CVE-based automatic publishing](../ayarlar/dagitim-ayarlari/cve-tabanli-otomatik-yayin.md): **Advanced**, **Enterprise** or **Demo** license (license capability `cve.autopublish`), permissions `settings.deployment.cveautopublish.view` / `.write` (Administrator, Application Manager, Update Manager, Intune Manager; each role changes only its own channel box, the SCCM box only Administrator; Read-Only can only view) and usable inventory covered by the license (SCCM on Advanced; the rule stays inactive in standalone WSUS mode). **Defender for Endpoint license and Defender permissions are not needed** | The rule does not detect vulnerabilities itself; it evaluates the installed version in the inventory against the CVE information in the catalog | The page and task are not shown / "This feature is not included in your license"; without inventory, a reason-specific note on the page (standalone WSUS mode, SCCM connection not defined, inventory not collected yet) and the run is "Skipped" (no event 4226 and no warning); if the channel's scheduled publish plan is off, nothing is published to that channel, event **4226** (channel skipped) and a bell notification to users with the `.write` permission; the ready-made alert rules (**Advanced**, **Enterprise** / **Demo**) are not preinstalled, you add them by selecting the recipient | [Features shown by license](../lisans/lisansa-gore-ozellikler.md), [CVE-based automatic publishing](../ayarlar/dagitim-ayarlari/cve-tabanli-otomatik-yayin.md#permissions-and-license) |

## 10. Network, proxy and external addresses

All external addresses (purpose, port, whether optional, what happens if blocked) are in one table: [Addresses to allow](erisilmesi-gereken-adresler.md).

| Direction / address | Why | Symptom | Check |
|---|---|---|---|
| Outbound **443/TCP** `license.arksoft.com.tr` | License | Event 3722, 3721 | `Test-NetConnection license.arksoft.com.tr -Port 443` |
| Outbound catalog source (server and port defined in the catalog source connection settings) | Catalog synchronization | Event **5001** (catalog could not be downloaded), suggestion "check the proxy settings" | Test the catalog connection |
| Outbound **443/TCP** vendor download addresses | Downloading product installation files | Event **5103** (content could not be downloaded), custom application address cannot be verified (6301) | Open the custom application address from the server |
| Outbound **80/TCP** time stamp servers (selected server; fallbacks DigiCert, Sectigo, GlobalSign), through the proxy setting | See [Certificates](#3-certificates) | The script is sent unsigned (event 3130/3131) | `Test-NetConnection timestamp.digicert.com -Port 80` |
| Outbound **443/TCP** `login.microsoftonline.com`, `graph.microsoft.com` | Intune, Entra ID sign-in | See [Intune](#9-intune-microsoft-graph-and-defender) | — |
| **Proxy** | All outbound internet connections without exception (license, catalog, downloads, Intune/Entra token and Graph, Azure Blob upload, Defender for the environment score, time stamp, email including SMTP, Teams/Telegram) use Easy2Patch's proxy setting; authentication: application pool identity, user name and password (automatic / Basic / NTLM / Kerberos) | Suggestion "Check the internet access of the server and the proxy settings."; if the proxy rejects the identity, the cause is "proxy authentication (HTTP 407)" | Settings › General Settings › [Proxy](../ayarlar/genel-ayarlar/proxy.md) › **Test proxy**; [address list](../ayarlar/genel-ayarlar/proxy.md#address-list-to-give-your-proxy-administrator) to give the proxy administrator |
| Outbound **443/TCP** `*.blob.core.windows.net` (through the proxy) | Intune content upload and export download | "Intune file upload failed" in publishing (event **3822**), "Blocked by the proxy" in the test table | Allow `*.blob.core.windows.net` on the proxy |
| **SQL catalog source** (only if the catalog source is set to a SQL database) | Catalog synchronization | A SQL connection cannot go through the proxy; it must be on the local network or allowed separately in the firewall | The default package (zip) mode uses the proxy |
| **WinHTTP proxy** on the server of the SCCM/WSUS helper (in networks where a proxy is mandatory) | In WSUS local publishing, the Microsoft WSUS component gets the package time stamp and uses the server's WinHTTP setting, not the Easy2Patch proxy setting | WSUS publishing fails at the time stamp step | `netsh winhttp show proxy`; details: [Proxy › Connections that cannot use the proxy](../ayarlar/genel-ayarlar/proxy.md#connections-that-cannot-use-the-proxy) |
| Outbound **SMTP** (default 587; 465/25 selectable); if a proxy is on, `CONNECT` through the proxy (the proxy must allow the SMTP port; otherwise, sending with Graph for Microsoft 365) | Email notifications and scheduled report emails | Notification test "Test failed"; if the proxy refuses, "The proxy server did not allow the SMTP connection" | [Notifications cannot be sent](../sorun-giderme/bildirim-gonderilemiyor.md) |
| Outbound **Syslog** (UDP/TCP 514, TLS 6514) | Sending events to SIEM | Error in the "Last test result" box | [SIEM / Syslog](../ayarlar/gunluk-ve-entegrasyonlar/siem-syslog.md) |
| Outbound **Teams webhook**, Telegram (`api.telegram.org`) | Notification channels | **Failed** in the delivery history | [Notification channels](../ayarlar/uyarilar/bildirim-kanallari.md) |
| Outbound **443/TCP** `www.cisa.gov` (optional, through the proxy) | CISA known exploited vulnerabilities list (KEV), once a day | Event **4250** (once per error series), **4251** after 7 days; KEV information is not shown on screens | **Test proxy** › CISA KEV list; `Test-NetConnection www.cisa.gov -Port 443` |
| Inbound **443/TCP** (including WebSocket), optionally **80/TCP** | Interface and live stream | The live stream does not connect | Firewall rules |
| LDAP/LDAPS to the domain controller (if AD sign-in is used) | Directory users | Event **5401** (directory query failed) | Settings › General Settings › [Identity](../ayarlar/genel-ayarlar/kimlik.md) |

## 11. Common events → requirement

| Event | Meaning | Where to look on this page |
|---|---|---|
| **3720** | The offline license copy could not be written | [License › offline copy](#offline-license-copy-and-pool-identity) |
| **3721**, **3722**, **5720** | The license server cannot be reached / the license could not be read | [License](#1-license-offline-copy-and-license-server), [Network and proxy](#10-network-proxy-and-external-addresses) |
| **3723** | The persistent license copy could not be accessed (database) | [License](#offline-license-copy-and-pool-identity), [SQL Server](#6-sql-server) |
| **5920** | The certificate store could not be read | [Certificates](#3-certificates) |
| **3921** | The certificate's private key cannot be read with the service account | [Certificates](#3-certificates) |
| **3131**, **3130** | SCCM scripts will be sent unsigned / were published unsigned | [Certificates](#3-certificates) |
| **3367** | The scheduled report backup could not be written | [Folders and files](#2-folders-and-files) |
| **7520**, **5524** | `appsettings.json` cannot be read / written | [Folders and files](#2-folders-and-files) |
| **3348** | Report cache warm-up partly failed (the server-level view permission may be missing on the SCCM account) | [SQL Server](#6-sql-server) |
| **6488**, **2490** | The Easy2Patch database is unavailable / available again | [The database does not respond](../sorun-giderme/veritabani-yanit-vermiyor.md) |
| **4486** | The Event Log source is not registered | [Windows and IIS](#4-windows-and-iis) |
| **3305**, **3359** | Pool settings / version mismatch | [Windows and IIS](#4-windows-and-iis) |
| **6402**, **6422**, **5820** | Database connection / query error | [SQL Server](#6-sql-server) |
| **3823**, **5823**, **5801** | SCCM console / connection | [SCCM](#7-sccm) |
| **5804**, **5821**, **5822** | Intune/Graph permissions | [Intune and Graph](#9-intune-microsoft-graph-and-defender) |
| **5001** | The catalog could not be downloaded | [Network and proxy](#10-network-proxy-and-external-addresses) |
| Report PDF/PNG errors | Edge, profile, policy | [Edge](#5-report-pdf--png-export-microsoft-edge) |

> [!WARNING]
> If you still get an error after granting a permission, check whether you granted it to the **identity that is actually running**: IIS Manager › Application Pools › Advanced Settings › Identity. On remote systems (SQL, SCCM, WSUS, share), ApplicationPoolIdentity appears as the computer account.

## 12. WSUS SSL

Requirements of the [Settings › Management › WSUS SSL](../ayarlar/yonetim/wsus-ssl.md) page. Viewing the page read-only needs `settings.wsusssl.view` (Read-Only, Update Manager, Administrator); changing it and running on the WSUS / SCCM servers needs `settings.wsusssl.manage` (Administrator only).

| Requirement | Why | Symptom | Check / grant |
|---|---|---|---|
| The account performing the operation is a **local administrator** (Administrators) on the WSUS server: the Easy2Patch application pool identity if WSUS is on this server; Easy2Patch's own account or the remote connection account entered on the page if remote | IIS binding, SSL settings, registry, `wsusutil`, service restart, PFX import, private key permission | "Administrator rights" red in the pre-check; cause `not-admin` or `access-denied` | `Get-LocalGroupMember Administrators` on the WSUS server |
| **WinRM** (if WSUS is remote): WinRM service and listener on the WSUS server | Managing the remote WSUS with PowerShell remoting | Cause `winrm-unreachable` | `Enable-PSRemoting -Force` on the WSUS server; `Test-WSMan WSUS01.contoso.local` from the Easy2Patch server |
| **5985/TCP** (WinRM HTTP) or **5986/TCP** (WinRM HTTPS), from the Easy2Patch server to the WSUS server | Remote connection | Cause `winrm-unreachable` | `Test-NetConnection WSUS01.contoso.local -Port 5985` |
| Remote connection authentication: **Kerberos** in a domain (server with its **full name**, not IP) or an **HTTPS listener** | Authentication and encrypted connection | Cause `access-denied` | `winrm enumerate winrm/config/listener` on the WSUS server |
| **TrustedHosts** only for a workgroup (outside a domain) | Remote connection without Kerberos | Cause `access-denied` | `winrm get winrm/config/client` on the Easy2Patch server (TrustedHosts line) |
| **8531/TCP** (SSL port) open in the firewall: to the WSUS server from clients, downstream WSUS servers and the Easy2Patch server | HTTPS access to WSUS | HTTPS test fails (`tls-failed`); `0x80072EFD` / `0x80072EE2` in client scans | `Test-NetConnection WSUS01.contoso.local -Port 8531` |
| **Certificate** — server authentication (`1.3.6.1.5.5.7.3.1`) purpose | Appearing in the certificate list | The certificate is not in the list | `Cert:\LocalMachine\My` on the WSUS server |
| Certificate — WSUS server name in the SAN field (the full name the clients use) | Name verification by clients | "Name matches" red; `0x800B010F` on clients | The certificate's Details tab |
| Certificate — private key in the `LocalMachine\My` store of the WSUS server and readable | IIS binding | "Private key" warning / red | `Get-ChildItem Cert:\LocalMachine\My \| Where HasPrivateKey` |
| Certificate chain **trusted on the WSUS server, the Easy2Patch server and clients** | HTTPS handshake | "Chain" red; cause `tls-failed`; `0x800B0109` on clients | **Fix** on the page for the Easy2Patch server; distribute the root CA to clients with Group Policy |
| Certificate — RSA ≥ 2048 bits (ECDSA ≥ 256 bits), signature SHA-256 and higher | Secure algorithm | "Key length" red; SHA-1 warning, MD5 red | Certificate details |
| **Fix › root certificate**: the Easy2Patch application pool identity is a local administrator on the Easy2Patch server | Adding the root to the `LocalMachine\Root` store of this server | Fix fails; event 5593 | `Get-LocalGroupMember Administrators` on the Easy2Patch server; or add the root manually with `certlm.msc` |
| **PFX import**: file at most 20 KB (`.pfx` / `.p12`), password | Bringing the certificate into the WSUS server as non-exportable | `pfx-invalid`, `pfx-no-key`, `pfx-not-server-auth`; event 5594 | Check the file and password |
| **SCCM**: **ConfigMgr console** on the Easy2Patch server (ConfigurationManager PowerShell module, `SMS_ADMIN_UI_PATH` environment variable) | Update point, client settings, client signing trust, synchronization status | Cause `console-missing` | `$env:SMS_ADMIN_UI_PATH`; install or repair the console |
| **SCCM**: account rights in the SMS Provider — **Full Administrator** or a role: **Modify** on Site, **Software Update Point** site system, changing **Client Settings**, creating and deploying **Configuration Items** / **Baselines** on the target collection; reading the synchronization status | SCCM steps | The SCCM step is rejected; cause `access-denied` | Console › Administration › Security › Administrative Users |
| SCCM credentials defined on the **Settings › Connection › SCCM** page | Connecting to the SMS Provider | Cause `sccm-not-configured` | [SCCM connection](../ayarlar/baglanti-ayarlari/sccm.md) |
| **SCCM database** read (existing SCCM database connection): `SELECT` on the `v_UpdateScanStatus`, `v_R_System` views | Client scan errors in the Verify step | "Client scans: SCCM database could not be read" (`sccm-db-unavailable`) | [SCCM connection](../ayarlar/baglanti-ayarlari/sccm.md) › database; account `db_datareader` or reporting role |
| Downstream WSUS servers (if any) and WSUS consoles must connect with 8531 + SSL after switching to SSL | Synchronization and management | Synchronization error on the downstream server | On the downstream server, `Set-WsusServerSynchronization -UssServerName WSUS01.contoso.local -PortNumber 8531 -UseSsl` |
| License: WSUS steps in every license; SCCM steps **Advanced**, **Enterprise** or **Demo** | SCCM sections | SCCM sections and SCCM rows in the pre-check (update point, custom client settings) hidden — also the ones in the last check if the license was downgraded; the server returns 403 `license_capability` | [Features shown by license](../lisans/lisansa-gore-ozellikler.md) |
| The Easy2Patch database account can run `sp_getapplock` / `APPLOCK_TEST` (present in the `public` role by default) | Only one WSUS SSL operation at a time (also during application pool recycling and with several Easy2Patch servers) | 409 `operation_running` when starting the operation | No extra permission needed; if `EXECUTE` was removed from the `public` role, restore it |
