# Setup wizard

[Türkçe](../../docs/kurulum/kurulum-sihirbazi.md)

After the installer puts the Easy2Patch files on the server, the **setup wizard** makes Easy2Patch operational: IIS site, database, Active Directory connection, `root` password and administrators. The wizard is the `Easy2Patch.Setup.exe` file in the site folder.

> [!NOTE]
> You do not need the wizard to upgrade the database: when the new version starts for the first time, it upgrades the database itself ([Database creation and upgrade](veritabani.md)). After an upgrade, the **Upgrade** option of the wizard only updates the setup information.

## Starting the wizard

* The installer opens the wizard automatically when installation finishes.
* To start it by hand, right-click the `Easy2Patch.Setup.exe` file in the site folder and select **Run as administrator**.
* The wizard opens in a browser window. This page can be reached only from the same server (`127.0.0.1`) and is protected by a one-time key that changes on every start. If you close the window, start the wizard again.
* The installer can also run the wizard without a screen after an upgrade: `Easy2Patch.Setup.exe --upgrade` only updates the setup information and exits.
* You can change the interface language at the top right (Türkçe, English, Deutsch). The **?** mark next to each field shows what the field does, the values it accepts and its default.

## Scenarios

In the first step you select the scenario:

| Scenario | When | Difference |
|---|---|---|
| **Upgrade** | Easy2Patch is already installed on this server and the files of the new version have been copied. When an installed system is detected, this option is preselected. | Nothing is asked. The wizard reads the existing IIS, database and Active Directory details, updates the setup information and upgrade date in the registry and closes. It writes nothing to the database, IIS or settings files. Information that cannot be read is shown as a warning and the old value is kept. |
| **New installation** | Easy2Patch is being installed on this server for the first time. | The database is created if it does not exist. Active Directory, `root` password and administrators are entered from scratch. |
| **Recovery** | Easy2Patch has been reinstalled and an existing Easy2Patch database (for example restored from a backup) will be used. | No database is created. Active Directory settings and administrators are read from the database; you can change them if you like. You must set a new `root` password. |

## Steps

### 1. IIS

| Field | Description | Default |
|---|---|---|
| **Site name** | Name of the IIS site. | `Easy2Patch` |
| **Host name** | DNS name that users type into the browser (for example `e2p.company.local`). | Empty |
| **HTTP port** | 1–65535. | 80 |
| **Use SSL (HTTPS)** | Adds an HTTPS binding; the HTTP binding stays too (the two ports must be different). | Off |
| **HTTPS port** | 1–65535 (if SSL is on). | 443 |
| **Certificate** | Server certificate with a private key in the Personal store of the local computer. A warning is given if the host name is not in the certificate. | — |
| **Require Server Name Indication (SNI)** | Needed if there are several HTTPS sites on the same port. | On if a host name was entered |
| **Pool identity** | **LocalSystem** or **Custom account**. A custom account is written in the form `DOMAIN\user` or `user@contoso.com` and its password is tested. | LocalSystem |

The **HSTS** section appears only when SSL is on and comes with the recommended values; you can change them if you like:

| Field | Description | Recommended |
|---|---|---|
| **Enable** | Tells the browser to open the site only with HTTPS for a while. | On |
| **Max-Age** | How long the browser remembers this rule, in seconds (0–63072000). It must be the same as the value Easy2Patch itself sends; a warning is shown if it differs. 0 tells the browser to forget the rule. | 31536000 (1 year) |
| **Include subdomains** | The rule also applies to all subdomains of the host name. Do not turn it on unless all other sites in your domain use HTTPS. | Off |
| **Preload** | Permits entry into the browsers' built-in HSTS list; hard to undo. Subdomains must be on and Max-Age at least 1 year. | Off |
| **Redirect HTTP to HTTPS** | Redirects requests that arrive over HTTP to the HTTPS address. | On |

If your IIS version does not support the HSTS setting, a warning is shown and setup continues without this setting.

The wizard creates the site, the application pools (`Easy2Patch` and `ConfigMgr` for the SCCM/WSUS helper), the `/ConfigMgr` and `/WSUS` applications and the bindings if they do not exist, and updates them if they do. All the settings are the values on the [Site folder, IIS and the Easy2Patch service](site-klasoru-ve-iis.md) page. If another site uses the port you selected, an error is shown in this step.

### 2. Database

| Field | Description | Default |
|---|---|---|
| **Server** | SQL Server instance (for example `SQL01` or `SQL01\INSTANCE`). | — |
| **Port** | 1–65535. | 1433 |
| **Database name** | The Easy2Patch database. | `Easy2Patch` |
| **Authentication** | **Windows** (the account running the wizard) or **SQL** (user name and password). | Windows |
| **Data file folder** / **Log file folder** | New installation only; location of the database files on the SQL Server machine. | SQL Server default folders |

The **Test connection** button checks the server version, whether the database exists and your permission, and states the required permission on screen:

| Situation | Required permission |
|---|---|
| New installation, no database | `sysadmin` (the database is created) |
| Database exists (new installation or recovery) | `db_owner` on the database |

If in a new installation the database already exists and contains Easy2Patch tables, a warning is shown; in that case use the **Recovery** scenario. In recovery, you cannot continue if there is no database.

If there is no login on SQL Server for the application pool identity, the wizard creates it and makes it `db_owner` of the database. The LocalSystem identity is added as `NT AUTHORITY\SYSTEM` if SQL Server is on the same server, or as the computer account (`DOMAIN\SERVER$`) if it is on another server. If your permission is not enough for this operation, the wizard gives a warning and shows the command your database administrator should run.

The connection string is written to `appsettings.json` encrypted; it is not stored anywhere as plain text.

### 3. Active Directory

| Field | Description | Default |
|---|---|---|
| **Domain name (FQDN)** | for example `company.local`. | — |
| **Secure / Not secure** | The secure option uses LDAPS. | Secure |
| **Port** | 1–65535. 636 for secure, 389 for not secure. | 636 |
| **Use authentication** | To read the domain with a specific account. The user name must be in the form `DOMAIN\user` or `user@contoso.com`. | Off |

**Check connection** connects to the domain and reads the NetBIOS name. In recovery, the values come from the database. The stored password is not shown; if you leave the password field empty, the stored password is kept.

### 4. Administrators

* **Root password** and **Password (again)**: at least 8 characters; the two fields must match. `root` is the emergency account used to correct identity and sign-in settings ([First sign-in](../baslarken/ilk-giris.md)). A new password is required in recovery; the old password cannot be recovered.
* **AD search**: type at least one character in the search box and click **Search**. Add users or groups from the results to the selected list with **Add**. At least one administrator must be selected.
* Selected users and groups are added to the **Administrator** role. In recovery, the list comes from the database; a record you remove from the list is removed from the role. The other roles are managed later on the **Settings › Management › Roles** page ([Roles](../ayarlar/yonetim/roller.md)).

### 5. Prerequisites

The wizard checks the server and the values you entered. The result of each row is one of three levels:

| Level | Meaning |
|---|---|
| **Info** | Information only; you can continue. |
| **Warning** (yellow) | A recommended setting is missing; you can continue. |
| **Error** (red) | Setup does not work in this state; fix it and click **Run again**. You cannot continue while there is an error. |

Checked items: administrator permission, operating system version, runtime and IIS module, IIS version and required IIS features, the IIS service running, ports, certificate, SQL Server version and permissions, database folders, Active Directory connection, application pool account, package integrity (the wizard and application versions must match) and settings files. A missing Windows or IIS feature is not installed by the wizard; it is listed by name. To install it, see the [Installation prerequisites](on-kosullar-powershell.md) page.

### 6. Summary and apply

The **Summary** step shows all your choices (passwords are not shown). With **Apply**, the wizard works in this order and shows the status of each step live:

1. The application pools are stopped and the site is put on the maintenance page.
2. In a new installation, the database is created in the folders you gave.
3. The settings files are written; the database schema is created or upgraded (no database backup is taken; take your own backup before upgrading); the Active Directory setting, `root` password and administrators are saved.
4. The database permission of the application pool identity is granted.
5. The IIS site, pools, bindings and file permissions are set; the Windows event log source is registered.
6. The site is started and waited for until the health addresses answer.
7. The setup information is written to the registry.

If a step fails, its details and a suggestion are shown; the database is never deleted. Fix the problem, go back to the related step with **Back** and apply again. When it succeeds, the site address is shown; **Finish** closes the wizard.

## What is written to the registry

The wizard writes the setup information to the `HKEY_LOCAL_MACHINE\SOFTWARE\Easy2Patch` key. User names and passwords are not written; other values in the key are not touched.

| Value | Content |
|---|---|
| `InstallPath`, `Version`, `SetupMode`, `SchemaVersion` | Site folder, installed version, last scenario (New / Recover / Upgrade), database schema version |
| `InstallDate`, `UpgradeDate`, `RecoverDate` | First installation, last upgrade and last recovery time (UTC) |
| `SiteName`, `HostName`, `HttpPort`, `SslEnabled`, `HttpsPort`, `RequireSni`, `CertificateThumbprint`, `AppPoolName`, `AppPoolIdentityType` | IIS settings |
| `HstsEnabled`, `HstsMaxAge`, `HstsIncludeSubDomains`, `HstsPreload`, `HttpsRedirect` | HSTS and HTTP→HTTPS redirect settings |
| `SqlServer`, `SqlPort`, `DatabaseName`, `SqlAuthentication`, `DataFilePath`, `LogFilePath` | Database settings |
| `DomainFqdn`, `DomainPort`, `DomainSecure` | Active Directory settings |

## The wizard's own files

| File | Content |
|---|---|
| `Easy2Patch.Setup.json` (site folder) | Settings of the wizard: prerequisite thresholds, default values, port of the wizard page (0 = a free port is chosen), idle shutdown time, default language. It contains no customer-specific information; it is updated with each new version. |
| `Logs\Easy2Patch.Setup.log` | Wizard log. Passwords and connection strings are not written. |
| `%ProgramData%\Easy2Patch\Setup\history.json` | Short record of each run (time, scenario, version, result). |

## Troubleshooting

| Symptom | Solution |
|---|---|
| The wizard does not open or gives a permission error | Start the file with **Run as administrator**. |
| The browser did not open | Paste the address written in the wizard window into a browser on the same server. |
| "Versions differ" error | The whole package was not copied to the site folder. Copy the package again. |
| Permission error in the database step | Ask your database administrator for the permission stated on screen (`sysadmin` or `db_owner`), or use an authorized account with SQL authentication. |
| The site does not open | Open the [Verifying the installation](site-klasoru-ve-iis.md#verifying-the-installation) addresses and look at the logs in the `Logs\` folder. |
