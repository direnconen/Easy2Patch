# Glossary

[Türkçe](../../docs/sozluk/README.md)

Short definitions of the terms used on Easy2Patch screens and in this guide.

> [!NOTE]
> **Term rule:** for operating system processes (running programs, for example `chrome`, `notepad++`), Easy2Patch uses the term **process** everywhere. "Süreç" or "işlem" are not used in this sense in the Turkish interface; "işlem" is used for actions the user performs (for example, "Maintenance action").

| Term | Definition |
|---|---|
| **Assignment** | Targeting an app to Entra ID groups as **Available** or **Required** in Intune; the Intune counterpart of a deployment in SCCM. |
| **Maintenance (objects on target)** | The window on the channel page where the Easy2Patch objects on the target system are listed and bulk actions are performed. |
| **Ticket** | The record of a publish, expire or uninstall run; followed on the **Logs › Publish** tab. |
| **CAB** | The package file created in WSUS local publishing; its maximum size is in the WSUS connection setting. |
| **Live stream** | The **Logs** tab where events are shown in real time. |
| **Captcha** | The visual verification code asked for on the sign-in screen; produced on the Easy2Patch server. |
| **CVE** | The identifier of a publicly disclosed security vulnerability (for example, CVE-2026-12345). |
| **CVE rule scope** | Whether a product is kept out of the CVE-based automatic publishing rule in a channel (the **CVE rule** column on the Software screen). |
| **CVSS** | The severity score of a vulnerability from 0–10: Critical ≥ 9, High 7–8.9, Medium 4–6.9, Low 0.1–3.9. |
| **CWE** | The weakness class of a vulnerability. |
| **Deployment** | In SCCM, targeting an application to collections with an **Available** or **Required** purpose; in general, delivering the published product to devices. |
| **Distribution point (DP)** | The server from which clients download SCCM content. |
| **Audit record** | The immutable record of every action performed in Easy2Patch. |
| **Easy2Patch service** | The scheduler that runs scheduled publishes and background tasks. Since 4.1.12 it runs inside the web application; no separate Windows service is needed (if the old `Easy2PatchWorker` service exists, it is disabled). |
| **Manual (publish)** | A one-off, immediate publish outside the plan; shown with a purple edge in the row. |
| **Retirement** | Taking an application out of use in SCCM (without deleting it); it is not used in new deployments. When Easy2Patch retires, it also closes (does not delete) the application's deployments. |
| **Inventory** | Device and installed software information read from SCCM, WSUS and Intune. |
| **Target** | The system a channel publishes to: SCCM, WSUS or Intune. |
| **Object on target** | The application, update or Win32 app that Easy2Patch creates on the target system. |
| **Channel** | Publish type and target: **Applications (SCCM)**, **Updates (WSUS)**, **Intune Applications**, **Intune Updates**. |
| **Channel lock** | A lock that prevents a second publish in the same channel while a publish is running there. |
| **Catalog** | The list of third-party products that Easy2Patch supports, their versions and package information; synchronized regularly. |
| **Not in catalog** | An install found in the inventory with no match in the catalog. |
| **Catalog sync** | Updating the local catalog with the online catalog (delta: only changes; full: from scratch). |
| **KEV** | CISA's list of known exploited vulnerabilities (Known Exploited Vulnerabilities). |
| **Installed version evaluation** | Calculation of which CVEs actually affect the installed versions in the inventory, based on the CVE version ranges in the catalog source (no extra setting needed). |
| **License type** | Free, Standard, Advanced, Enterprise or Demo; determines which channels are open. |
| **Machine ID** | The identity of the Easy2Patch server that the license is bound to. |
| **Seal** | Signing the audit record chain with a trusted time stamp. |
| **Event** | A noteworthy situation with a fixed identifier (for example, 5102 "Publish failed"); written with the same identifier in records, logs, Event Log and SIEM. |
| **Event catalog** | The list of all events, their levels and delivery channels. |
| **Custom setting** | A value that replaces the general deployment settings for a single product. |
| **Custom application** | An application that is not in the catalog and that you add. |
| **Plan (scheduled plan)** | A channel's list of products to be published automatically at certain intervals, and its repeat setting. |
| **Process** | An instance of a program running in the operating system (for example, `chrome`). |
| **Process conflict** | How installation is handled while the process of the application to be updated is running: disabled, kill or confirm. |
| **Role** | The fixed group that determines a user's permissions (Administrator, Application Manager, Update Manager, Intune Manager, Report Operator, Read-Only, Service). |
| **Expire** | Marking an object on the target so that clients no longer receive it, without deleting it (retiring in SCCM, removing assignments in Intune). |
| **Publish** | Preparing a product's installation package and sending it to the target system. |
| **Publish and deploy** | Creating a deployment (SCCM) or assignment (Intune) right after publishing. |
| **Local publishing** | Publishing third-party updates to WSUS, signed. |
| **Supersede** | Recording that a new version replaces old versions; superseded versions are not offered to clients. |
| **Resend** | Sending the content and metadata of an object on the target again. |
| **Scheduled (publish)** | A publish done automatically by the channel plan; shown with a turquoise edge in the row. |
| **Time stamp server** | A server that adds a trusted time to signatures and seals (RFC 3161). |
| **2FA (two-factor authentication)** | Asking for the one-time code from the authenticator app after the password. |
