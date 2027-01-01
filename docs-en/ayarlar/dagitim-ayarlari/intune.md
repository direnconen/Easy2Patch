# Intune deployment

[Türkçe](../../../docs/ayarlar/dagitim-ayarlari/intune.md)

The **Settings › Deployment Settings › Intune** page decides how the Win32 apps published to Intune are assigned. The settings apply to both the **Intune Applications** and **Intune Updates** channels. The values are defaults; you can change them per product with **Custom settings**. This page is visible with **Enterprise** and **Demo** licenses.

![Intune deployment settings](../../../docs/.gitbook/assets/ayarlar-intune-dagitim.png)

| Field | Default | Description |
|---|---|---|
| **Assign to groups automatically after publishing** | Off | When on, every published Win32 app is assigned to the selected Entra ID groups. When off, the app is uploaded to Intune and you assign it manually. |
| **Entra ID groups to assign to** | — | The groups that the Intune assignment targets; the list is read from Entra ID ("read from Entra ID"). At least one group is required when automatic assignment is on. |
| **Deployment action** | Install | **Install**: the app is installed on, or offered to, the devices in the group. **Uninstall (required only)**: an uninstall assignment is made in Intune; **Assignment intent** is locked. Uninstall always goes through "E2PDTTool.exe /u"; if the product's uninstall command is empty, DT Tool finds the product's uninstall command in the registry. Only if the uninstall command is set to an empty direct command (`~`) is there nothing to run: as with SCCM, no uninstall assignment is sent, the product is skipped (3207 in **Logs**) and existing assignments are not touched; **Uninstall** cannot be saved for such a product in product customization. An invalid action value (other than Install / Uninstall) is not saved. You can change it per product in the **Customize › Intune › Deployment** section, or for a single submission in the **Publish now** window. Details: [Publish now › Deployment action](../../yazilim-yonetimi/simdi-yayinla.md). |
| **Assignment intent** | Available (Company Portal) | **Available (Company Portal)**: the app is offered in Company Portal and the user installs it. **Required**: the app is installed automatically on the devices in the group. |
| **End-user notifications** | Show all toast notifications | **Show all toast notifications**, **Show restart notifications**, **Hide all toast notifications**. |
| **When a new version arrives** | Update the same Intune app | **Update the same Intune app**: the content of the same Win32 app is refreshed. **Remove the old one and create a new app**: the previous app is deleted and the new version is created as a separate app (Intune holds a single version of each product). |
| **Keep existing assignments** | Off | On every publish in which the app is updated in place (new version, **Resend**, customization change of the same version; manual, scheduled or plan): when on, existing assignments are not touched and no assignment is added to the target groups (including **Publish & deploy now**; the item message says "… is on. Use Deploy (deploy only) to add the assignment."); when off, all existing assignments are removed, and if automatic assignment is on (or **Publish & deploy now**) and there is a target group, the app is assigned again to those groups only; otherwise it stays unassigned. |
| **Application category** | Easy2Patch Application | The category added to applications published to Intune; Company Portal lists the apps under this category. |
| **Update category** | Easy2Patch Update | The category added to updates published to Intune. |
| **Desktop shortcut** | Leave as is | **Leave as is**: whatever the installer does happens. **Remove**: the shortcuts that the installer puts on the desktop are deleted after installation, update and repair, and leftovers are cleaned up at uninstall. **Create**: if the installer does not create one, a shortcut is put on the public desktop and deleted at uninstall. You can change it per product with **Custom settings**. The change applies to new publishes and new versions; already published products need **Resend**. Rules: [Desktop shortcut](../../yazilim-yonetimi/ozel-ayarlar.md#desktop-shortcut). |

### An assignment setting change applies only to new versions

Turning **Assign to groups automatically after publishing** on or off does not change the assignment of versions that are already published in Intune:

* A version published without an assignment while the setting was off is not assigned by a scheduled run or by **Run plan now**, even if you turn the setting on later (1207 in **Logs**).
* The assignment of a version that was assigned while the setting was on is not removed when you turn the setting off.
* When a new version arrives in the catalog, the new version is assigned or not according to the setting at that time.
* If the same version is republished because the product customization changed, only **Keep existing assignments** decides in an in-place update (the table row above). In **Remove the old one and create a new app** mode, the new app is assigned only if the previous app has an assignment. If the assignment of the previous app cannot be read, or if the previous app has an assignment but the new app cannot be assigned (no target group), the previous app is not deleted and the republish is postponed in that run (3208 in **Logs**).
* If you change the target groups in the product customization of the same version, the next run republishes the app because the customization changed: in an in-place update with **Keep existing assignments** off, all existing assignments are removed and, if automatic assignment is on, the app is assigned only to the new list; with it on, existing assignments stay and the new groups are not added. To add assignments to new groups without republishing, use **Revert to install deployment**: assignments are added to the new groups, and the assignment of a group removed from the list is not deleted (to remove it, use **Delete deployment**). **Resend** follows the same rule.
* If an assignment was requested at the first publish of a version and it failed, each following scheduled run retries the assignment once (even if the setting has been turned off since; 1208 in **Logs**). A version published without an assignment is not retried.

To assign an already published version, send the product with **Publish & deploy now**. This explicit action and **Resend** are not affected by this rule; if the app is republished, the **Keep existing assignments** rule applies.

## Recommendations

* Try the assignment with a small pilot group first; follow the deployment status in the **Deployment status** section of the product details.
* A **Required** assignment means that the app is installed without user approval; choose the Process conflict setting accordingly.
* If the Intune connection is not configured or the client secret has expired, the group list cannot be retrieved; check the connection strip at the top of the page ([Intune connection](../baglanti-ayarlari/intune.md)).
