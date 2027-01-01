# License types and what they include

[Türkçe](../../docs/baslarken/lisans-turleri.md)

Every screen, card, report and menu item you can see in Easy2Patch depends on your license. A feature that your license does not include is **hidden**; it does not sit there as a disabled button. The same rule applies on the server: an operation outside the license is rejected even if it is tried from outside the interface.

## License types

| License | WSUS updates | Catalog | SCCM applications | Intune apps / updates | CVE-based automatic publishing |
|---|---|---|---|---|---|
| **Free** | Yes | Free catalog products only | — | — | — |
| **Standard** | Yes | Full catalog | — | — | — |
| **Advanced** | Yes | Full catalog | Yes | — | Yes (SCCM inventory; WSUS and SCCM channels) |
| **Enterprise** | Yes | Full catalog | Yes | Yes | Yes |
| **Demo** | Yes | Full catalog | Yes | Yes | Yes |

* **Free:** Only the **Updates (WSUS)** channel is used, and only the products marked as free are synchronized in the catalog.
* **Standard:** The **Updates (WSUS)** channel is used with the full catalog.
* **Advanced:** In addition to Standard, opens the **Applications (SCCM)** channel, the SCCM connection and application deployment settings, and **CVE-based automatic publishing** based on SCCM inventory (WSUS and SCCM channels).
* **Enterprise:** In addition to Advanced, opens **Intune Applications**, **Intune Updates**, Intune inventory and the Intune channel of CVE-based automatic publishing.
* **Demo:** A time-limited trial; for its duration it offers the same features as Enterprise.

## Where the license makes a difference

| Place | Effect |
|---|---|
| **Software Management** menu | Only licensed channels are listed. |
| **Dashboard** | The inventory source choice (SCCM / Intune) on the third-party patch compliance card offers only licensed sources. |
| **Settings** | The SCCM connection and application deployment settings are shown with Advanced and higher; the CVE-based automatic publishing settings with Advanced and higher; the Intune connection and Intune deployment settings with Enterprise and Demo. The cards on the **Settings** home page show the required license with a label. |
| **Database** connection page | The SCCM database card is shown with Advanced and higher, the WSUS database card with all valid licenses. |
| **Reports** and command palette | Reports and pages of sources outside the license are not listed. |
| **Scheduled jobs** | Scheduled publishing of channels outside the license and the CVE-based automatic publishing job do not run. |
| **Catalog sync** | With a Free license only free products are synchronized, with Standard and higher the licensed catalog. When the license type changes, the catalog is synchronized again. |

## Expired, disabled or undefined license

If the license has expired, has been disabled or no license has been activated at all, Easy2Patch runs **no channel**; it does not fall back to the Free license features either:

* No publishing, deployment, scheduled plan or catalog sync is performed.
* The Logs, Users, Roles and Maintenance pages are closed.
* Only the pages needed to activate the license again stay open: **License**, **About** and the general settings needed to reach the license server (for example **Proxy**).

In this case, when you open a page that requires a license, you see the warning "No valid license — To start using the product, activate your license on the License page." To activate the license, see the **[License](../lisans/README.md)** section.

> [!WARNING]
> Follow the expiry date of the license on the **License** page. By enabling the ready-made "License expiring soon" rule on the **Settings › Alerts › Alert rules** page, you can get an e-mail or Teams notification before the period ends.

## Why does the license hide a feature?

If your role allows you to see a page but your license does not include it, the warning "This feature is not included in your license" and a **License page** link are shown instead of the page. If your role does not allow it, the warning "You do not have access to this area" is shown; in this case contact your administrator. For roles, see the **[Roles and visibility](../arayuz/roller-ve-gorunurluk.md)** page.
