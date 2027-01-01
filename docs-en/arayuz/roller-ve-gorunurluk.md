# Roles and visibility

[Türkçe](../../docs/arayuz/roller-ve-gorunurluk.md)

Two things determine what you can see and what you can change in Easy2Patch: your **role** and your **license**. Menu items and buttons you cannot access are hidden; they are not shown as disabled.

## Roles

Roles are fixed; you cannot define new roles. Users, domain groups or Entra ID objects are added to roles on the **Settings › Management › Roles** page ([Roles](../ayarlar/yonetim/roller.md)). A user can be a member of more than one role; in that case the permissions of the roles are combined.

| Role | In short |
|---|---|
| **Root** | The built-in `root` account; it is the break-glass (emergency access) account, not a super administrator. Only seven pages are open: Identity, Login, Proxy, Roles, Users and 2FA, Licensing (views and changes) and About (view only). Details: [Root account](#root-account). |
| **Administrator** | All settings and all channels. |
| **Application Manager** | SCCM applications, SCCM connection, SCCM database, application deployment settings and CVE-based automatic publishing (except the channel boxes). |
| **Update Manager** | WSUS updates, WSUS connection, WSUS database (SUSDB), update deployment settings and CVE-based automatic publishing (WSUS channel). |
| **Intune Manager** | Intune applications and updates, Intune connection, CVE-based automatic publishing (Intune channel). |
| **Report Operator** | Dashboard and reports. Does not see the CVE list. |
| **Read-Only** | Sees everything, cannot make changes. |
| **Service** | Only for service accounts; does not sign in to the interface. |

## Access by role

In the table **E** = views and changes, **V** = view only, **—** = no access.

| Area | Administrator | Root | Application Manager | Update Manager | Intune Manager | Report Operator | Read-Only |
|---|---|---|---|---|---|---|---|
| Dashboard | V | — | V | V | V | V | V |
| About | V | V | V | V | V | V | V |
| Sending feedback | E | — | E | E | E | E | — |
| CVE list and installed versions | V | — | V | V | V | — | V |
| Applications (SCCM) | E | — | E | — | — | — | V |
| Updates (WSUS) | E | — | — | E | — | — | V |
| Intune Applications and Updates | E | — | — | — | E | — | V |
| Store apps (publishing to SCCM also requires the write permission for Applications, publishing to Intune for Intune Applications; only permitted targets are listed) | E | — | E | — | E | — | V |
| Adding / editing custom applications | E | — | E | — | E | — | — |
| Starting catalog sync | E | — | E | E | E | — | — |
| Reports (viewing and running) | E | — | — | — | — | E | V |
| Scheduled reports | E | — | — | — | — | E | — |
| Logs | V | — | — | — | — | — | V |
| Signed export of logs | E | — | — | — | — | — | — |
| Settings › General Settings › General | E | — | V | V | V | — | V |
| Settings › General Settings › Identity, Proxy, Login | E | E | V | V | V | — | V |
| Settings › Maintenance tasks | E | — | E | E | E | — | V |
| Settings › Schedule | E | — | E | E | E | — | V |
| Settings › Deployment › Process Conflict | E | — | E | E | E | — | V |
| Settings › Deployment › Application | E | — | E | — | — | — | V |
| Settings › Deployment › Update | E | — | — | E | — | — | V |
| Settings › Deployment › Intune | E | — | — | — | E | — | V |
| Settings › Deployment › CVE-based automatic publishing (Advanced, Enterprise and Demo; each role changes only its own channel box, the SCCM box only Administrator) | E | — | E | E | E | — | V |
| Settings › Connection › Database › SCCM database (Enterprise, Advanced and Demo) | E | — | E | — | — | — | V |
| Settings › Connection › Database › WSUS database | E | — | — | E | — | — | V |
| Settings › Connection › SCCM | E | — | E | — | — | — | V |
| Settings › Connection › WSUS | E | — | — | E | — | — | V |
| Settings › Connection › Intune | E | — | — | — | E | — | V |
| Settings › Logging & Integrations › Log settings | E | — | — | — | — | — | V |
| Settings › Logging & Integrations › Windows Event Log, SIEM / Syslog, Event catalog | E | — | — | — | — | — | V |
| Settings › Management › Roles, Users and 2FA | E | E | — | — | — | — | V |
| Settings › Management › Certificate | E | — | — | — | — | — | V |
| Settings › Management › WSUS SSL | E | — | — | V | — | — | V |
| Settings › Alerts (Notification Channels, Alert rules) | E | — | — | — | — | — | V |
| Licensing | E | E | — | — | — | — | V |
| Exporting / importing settings | E | — | — | — | — | — | — |

Notes:

* Resetting users' two-step verification, unlocking and ending sessions are only in the **Administrator** and **Root** roles.
* **Root** is only for fixing sign-in, identity sources and the license; details are in the [Root account](#root-account) section below. For software publishing, reports and CVEs, add users to the **Administrator** role or the related manager role.
* On the **Settings › Connection › Database** page each card is tied to its own channel: the SCCM database card is visible to roles that can see the SCCM connection, the WSUS database card to roles that can see the WSUS connection. If there is no card covered by your role and license, the page is not in the menu.
* The buttons to export / import settings are visible only to the **Administrator** role (`settings.config.transfer`).
* **Send feedback** (`feedback.send`) is available in all roles except Root and Read-Only.
* The Identity, Login and Proxy pages have separate permissions: `settings.identity.view` / `.write`, `settings.login.view` / `.write`, `settings.proxy.view` / `.write`. Application Manager, Update Manager and Intune Manager view these three pages (`.view`), Read-Only gets all `.view` permissions, Administrator and Root change them.
* After sign-in, each user lands on the first permitted page in the menu: those with Dashboard permission on the Dashboard, Root on the **Identity** page.
* The **Report Operator** role has no CVE permission: the CVE menu, the CVE links on the dashboard and in the command palette, and CVE searches are hidden. If CVE information is needed, also add the **Read-Only**, **Application Manager**, **Update Manager** or **Intune Manager** role to the user.
* The **Third-party patch compliance** card of the Dashboard shows the source according to permission: the SCCM inventory requires permission to view applications (SCCM), the Intune inventory requires permission to view Intune applications; a source without permission is not offered on the card.
* **Adding / editing / deleting custom applications** requires both the custom application write permission of your role and the write permission of the related channel (SCCM applications or Intune applications); a user without channel permission cannot add a custom application to that channel. In the list, **Delete** is enabled only for applications added with "Add custom application".
* **Session freshness:** When role membership changes, a user's 2FA registration is reset or an account is locked, that user's open sessions are revoked on the server; the user signs in again and works with the new permissions. When a session is renewed, roles are read from the database again; a locked or deleted account cannot renew.
* The **Service** role is not for signing in to the interface; it is for service accounts that call Easy2Patch from another system.

## Root account

`root` is the only built-in local account of Easy2Patch. It exists to fix identity sources and sign-in when you cannot sign in with authorized accounts, and to give the real administrators their access back; it is not used for daily work.

| Page | Root |
|---|---|
| Settings › General Settings › Identity | Views and changes |
| Settings › General Settings › Login (including session and lockout fields) | Views and changes |
| Settings › General Settings › Proxy | Views and changes |
| Settings › Management › Roles | Views and changes |
| Settings › Management › Users and 2FA | Views and changes |
| Licensing | Views and changes |
| About | View only |

* **What it does not see:** Dashboard and environment score, software channels and publish logs, Reports, CVE, Logs, General, Maintenance, Log settings (including diagnostic mode), Deployment settings, Connection settings, Certificate, WSUS SSL, Notification channels, Alert rules, Schedule, Integrations, exporting / importing settings, the notification bell and **Send feedback**. Global search suggests only these seven pages.
* **The limit is on the server:** In addition to hiding items from the menu, the server denies everything to Root by default; every request outside the pages above returns "You do not have access to this area". Root does not join live data streams (publish progress, task status, notifications); the session information contains only identity, permissions and license status.
* **Landing page:** After sign-in, Root lands on the **Identity** page.
* **Short session:** In a Root session the idle time is at most 15 minutes and the maximum session duration at most 1 hour. If the general durations on the **Login** page are shorter, they apply.
* **Alarm:** A Root sign-in and every change made by Root are written as Critical events to the Windows Event Log (**Easy2Patch** log) and, if enabled, to SIEM / Syslog: **7403 Root account signed in**, **7404 Change made with the Root account**. The message contains the changed setting, role or user, the source IP and the result. If you see a Root sign-in that you did not expect, change the Root password and check the sign-ins of authorized accounts ([Event catalog](../kayitlar/olay-katalogu.md)).
* **A fixed account, not a role:** Root is not a row in the Roles list; members (users or groups) cannot be added to it, and its user name cannot be changed. Only its password is changed from the **Login › Local account** card. A Root session is not combined with another role.
* **When the license is invalid:** If the license has expired or is not activated, Root can open the **Licensing** and **Proxy** pages, so that the license can be activated (through a proxy if needed). Identity, Login, Roles and Users and 2FA require a valid license.
* Root can make a group **Administrator** on the Roles page; this is in line with the purpose of the account and is visible through event 7404.

## Read-only view

If you have permission to view a page but not to change it, the warning "Read-only view: you cannot make changes" appears at the top of the page; the save, test and action buttons are hidden.

## Access and license messages

| Message | Meaning |
|---|---|
| **You do not have access to this area** | Your role cannot view this page. Contact your administrator for access. |
| **This feature is not included in your license** | Your role is permitted but your license does not cover this section. You can see your license type on the **Licensing** page and move to a license with wider coverage. |
| **No valid license** | The license is not activated, has expired or is disabled. Activate it on the **Licensing** page. |

For which channels each license type opens, see [License types and what they cover](../baslarken/lisans-turleri.md).
