# System requirements

[Türkçe](../../docs/baslarken/sistem-gereksinimleri.md)

Easy2Patch is installed on a single Windows server. The web interface and the server application run on IIS, and the scheduler that runs the scheduled jobs runs inside the same application; no separate Windows service is installed. The database can be on a local or a remote SQL Server.

## Server

| Component | Requirement |
|---|---|
| Operating system | Windows Server 2016 (build 14393) or later, 64-bit. Windows Server 2019, 2022 or 2025 is recommended. |
| IIS | IIS 10; the Web Server role with the Default Document, Static Content, HTTP Errors, HTTP Logging, Static Content Compression, Request Filtering, ASP.NET 4.x and .NET Extensibility 4.x, ISAPI Extensions and ISAPI Filters, WebSocket Protocol, Application Initialization and IIS Management Console features. The HTTP Redirection feature if you want to redirect HTTP to HTTPS. |
| Scheduled jobs | The scheduler runs inside the web application. The application pool must be **AlwaysRunning**, idle time-out **0**, interval-based recycling **off** (recycling once a day at a set time at night is allowed); **preload** must be enabled on the application and the Windows feature **Application Initialization** must be installed. Details and copy-and-paste scripts: [Installation prerequisites — PowerShell scripts](../kurulum/on-kosullar-powershell.md). If there is an old `Easy2PatchWorker` service, it must be stopped and disabled. |
| Runtime | **ASP.NET Core 10.0 Runtime – Windows Hosting Bundle**. It must be installed **after** IIS is installed; if it was installed before, run it again with the Repair option. |
| For the SCCM/WSUS helper | **.NET Framework 4.7.2** or later (built in on Windows Server 2019 and later). |
| SCCM console | If SCCM is used, the **Configuration Manager console** must be installed on the Easy2Patch server. The console files are not in the Easy2Patch package; they are read from the installed console. Not needed if only WSUS or only Intune is used. |
| WSUS management component | If the Easy2Patch server is not the WSUS server, the **WSUS management API** feature (UpdateServices-API) must be installed. |
| Microsoft Edge | Must be installed on the server to export reports as PDF and PNG and for the chart images in exported documents. If it is not installed, these formats cannot be produced or the charts are not included in the document. |
| Server certificate | A certificate in the local computer **Personal** store, with a private key, with the "Server Authentication" purpose, containing the name (SAN) that users type in the browser. |
| Disk | At least 2 GB of free space on the system drive; in addition, on the drive where installation files are downloaded, enough space for the total size of the products you will publish. The download drive is selected on the **Settings › General Settings › General** page. |

> [!NOTE]
> Easy2Patch does not download runtimes from the internet. Download the Hosting Bundle installer from Microsoft's site on another machine and copy it to the server.

## Database

| Component | Requirement |
|---|---|
| SQL Server | SQL Server 2016 or later is recommended (2014 at least). Database compatibility level 130 or higher. |
| Easy2Patch database | The database is created by the application at first start and is upgraded automatically in later versions. Details: [Creating and upgrading the database](../kurulum/veritabani.md). |
| SCCM and WSUS databases | Read access to the SCCM site database (usually `CM_<site code>`) and the WSUS database (`SUSDB`) for reports and inventory; if WSUS is on the same server, permission to update one field in SUSDB. The connections are set in the interface. |

## Service accounts and permissions

It is recommended that you use a single domain service account or group managed service account (gMSA) for the two components (the web application pool and the SCCM/WSUS helper pool). If no account is given, the application pools run with their own pool identity; in this case the permissions on network systems must be given to the computer account of the server (`DOMAIN\SERVER$`).

| Resource | Required permission |
|---|---|
| Easy2Patch database | `db_owner` (the application manages the schema). |
| First installation | If the database does not exist, the application creates it: grant the account `dbcreator` temporarily, **or** have your database administrator create an empty `Easy2Patch` database and grant the account `db_owner`. |
| SCCM | A suitable security role in Configuration Manager (for example Full Administrator or an application and software update management scope), membership of the **SMS Admins** group on the SMS Provider server, remote enable permission on the WMI `root\SMS` namespace and DCOM remote launch / activation permissions. |
| WSUS | Membership of the **WSUS Administrators** group on the WSUS server. |
| SCCM and WSUS databases | Read (`db_datareader`) on `CM_<site code>` and `SUSDB`. If WSUS is on the same server as Easy2Patch, an extra permission is needed in SUSDB: [SCCM and WSUS database permissions](../kurulum/sccm-wsus-veritabani-yetkileri.md). |
| Content share (SCCM) | Write access to the share where the application content is copied; the SCCM site server must be able to read the same share. |
| Download folder | If you choose another download drive in the settings, **Modify** permission on that folder for the web application account. |
| Windows | If you use a domain service account, the local rights needed for the account to run the application pool. |
| Intune | An Entra ID app registration with permissions to manage Intune apps and read Entra ID groups, with admin consent (Tenant ID, Client ID and client secret). |

## Network ports

| Direction | Port | Description |
|---|---|---|
| Inbound | 443/TCP | Web interface, application, SCCM/WSUS helper and live notifications (WebSocket). |
| Inbound | 80/TCP (optional) | Only for the redirect to HTTPS. |
| Outbound | 1433/TCP or the port of the SQL instance | SQL Server (Easy2Patch, SCCM and WSUS databases). |
| Outbound | 135/TCP and dynamic RPC ports (49152–65535) | SMS Provider (WMI / DCOM). |
| Outbound | 8530/TCP or 8531/TCP | WSUS (HTTP / HTTPS). |
| Outbound | 443/TCP | Catalog and license services, vendor download addresses; `graph.microsoft.com` and `login.microsoftonline.com` if Intune is used. If your network has a proxy, define it on the **Settings › General Settings › Proxy** page. |
| Local | 443/TCP | The Easy2Patch service connects to the web application on the same server through this address. |

## Browser

The Easy2Patch interface must be used in an up-to-date browser: current versions of Microsoft Edge, Google Chrome or Mozilla Firefox. The interface is available in Turkish, English and German; it supports light, dark and system themes.

> [!NOTE]
> A list of all permissions needed during operation (the registry permission for the license copy, folder, certificate, SQL, SCCM, WSUS, Intune rights, network and proxy) by symptom and event number: [Requirements and permissions](../kurulum/gereksinimler-ve-izinler.md).
