# What is Easy2Patch?

[Türkçe](../docs/README.md)

Easy2Patch is an update management product that keeps the **third-party software** installed on the Windows computers in your organization (browsers, PDF readers, compression tools, developer tools, business applications…) up to date. Easy2Patch takes the new versions released by vendors from a ready-made **catalog**, downloads the installation packages, verifies and signs them, and **publishes** them to your existing deployment infrastructure:

| Channel | Target system | What is created |
|---|---|---|
| **Applications (SCCM)** | Microsoft Configuration Manager | SCCM application, deployment type, optional deployment |
| **Updates (WSUS)** | Windows Server Update Services | Signed local publication (third-party update) |
| **Intune Applications** | Microsoft Intune | Win32 app, optional group assignment |
| **Intune Updates** | Microsoft Intune | Win32 app for updating, optional group assignment |

Each channel is independent of the others: it has its own scheduled plan, its own publish lock and its own settings.

## What can you do with Easy2Patch?

* **Publish:** Publish the products in the catalog right away with one click, or add them to the channel's **scheduled plan**; every time the plan runs, the newest versions of the products are published automatically.
* **Deployment:** Create deployments to collections in SCCM and assignments to Entra ID groups in Intune; set the deployment purpose (available / required) and the end-user notifications.
* **Process conflict:** Choose what happens when the application to be updated is open on the user's computer: close the process, ask the user for approval, or do not check.
* **Custom applications:** Add your own installation files that are not in the catalog (MSI or EXE; a single MSI / EXE inside a ZIP). Easy2Patch reads the name, version, vendor, product code and icon from the file and creates the install, uninstall and detection scripts. You can edit the scripts as you like.
* **Visibility:** Follow the patch compliance rate of third-party software, vulnerabilities (CVE), actively exploited vulnerabilities (KEV) and the inventory status on the dashboard.
* **Reports:** Use the ready-made report catalog built from SCCM and WSUS data, search for reports with a sentence, export them as PDF / Excel / CSV, or schedule them by e-mail and Teams.
* **Audit:** Every operation is kept in immutable, chained and sealed records; events can be sent to the Windows Event Log and to your SIEM system.

## How does it work?

1. **Catalog sync:** The Easy2Patch service synchronizes the catalog regularly (default: every hour). New versions appear in the product lists.
2. **Selection:** You decide which products are published: you add them to the scheduled plan or publish them right away.
3. **Preparation:** The installation file is downloaded, verified against the SHA-256 value in the catalog, and the package suitable for the channel is prepared.
4. **Publishing and deployment:** The package is sent to the target system (SCCM, WSUS or Intune); a deployment or assignment is created according to your settings.
5. **Monitoring:** The publish result appears in the product row, in the product details and on the **Logs** page; the installed device counts in the inventory and the deployment statuses are updated regularly.

## How should you use this guide?

* If you are installing Easy2Patch for the first time, start with the **[Getting started](baslarken/README.md)** and **[Installation and upgrade](kurulum/README.md)** sections.
* For daily use, the **[Software Management](yazilim-yonetimi/README.md)** section describes publish, plan and deployment operations step by step.
* Every settings page is explained field by field in the **[Settings](ayarlar/README.md)** section; default values and safe recommendations are there too.
* When you run into a problem, see the **[Troubleshooting and FAQ](sorun-giderme/README.md)** section.
* Short definitions of the terms used on the screens are in the **[Glossary](sozluk/README.md)** section.

> [!NOTE]
> Most fields in the interface have a **?** icon next to them. Hover over the icon to see what the field does, its minimum / maximum value and its default. The explanations in this guide use the same wording as those texts.
