# Features shown by license

[Türkçe](../../docs/lisans/lisansa-gore-ozellikler.md)

Your license type determines which menus, pages, cards, reports and scheduled jobs work in Easy2Patch. Features that your license does not cover are **hidden**; the server applies the same rule and rejects operations outside the license.

| Feature | Free | Standard | Advanced | Enterprise / Demo |
|---|---|---|---|---|
| Updates (WSUS) channel | Yes (free catalog products only) | Yes | Yes | Yes |
| Applications (SCCM) channel | — | — | Yes | Yes |
| Intune Applications and Intune Updates | — | — | — | Yes |
| Store apps page and Store catalog sync (capability `store.apps`); publishing also requires the capability of the target (SCCM or Intune) | — | — | Yes (publishing to SCCM) | Yes |
| CVE-based automatic publishing, **CVE rule** column (capability `cve.autopublish`) | — | — | Yes (SCCM inventory; WSUS and SCCM channels) | Yes |
| Adding custom applications | — | — | In the SCCM channel | In the SCCM and Intune channels |
| Editing and deleting a custom application: those of the saved targets that the license does not cover (for example an Intune target left from an Enterprise → Advanced change) are not listed in the wizard, the summary or the delete result and are not sent when saving; a save request with a target outside the license ticked is rejected with 403 `license_capability` (the record is not deleted or changed); delete does not touch the target outside the license | — | — | SCCM target | SCCM and Intune targets |
| Settings › Connection › SCCM, Settings › Deployment › Application | — | — | Yes | Yes |
| Settings › Connection › Intune, Settings › Deployment › Intune | — | — | — | Yes |
| SCCM database card on the Database page | — | — | Yes | Yes |
| Channel plan card on the Settings › Schedule page | WSUS only | WSUS only | WSUS and SCCM | Four channels |
| **Trigger synchronization** row on the Settings › Deployment › Update page, **Standalone WSUS** option on the Settings › Connection › WSUS page | — | — | Yes | Yes |
| Defender for Endpoint metrics of the environment score and Defender reference scores (capability `defender`; not related to publishing) | — | — | — | Yes |
| CVE-based automatic publishing: the Settings › Deployment › CVE-based automatic publishing page (its own permission keys `settings.deployment.cveautopublish.view` / `.write`, its own license capability `cve.autopublish`), its card in Settings › Schedule, the `cve.autopublish` job and its events | — | — | Yes | Yes |
| Maintenance operations: **Clean legacy Defender tracking data** / **Clean deleted custom product files** | — / — | — / — | — / Yes | Yes / Yes |
| Settings › Logging and integrations › **Event catalog** and event / category selection in Settings › Alert rules: SCCM publishing events | — | — | Yes | Yes |
| Intune publishing / app registration events and CVE events in the same lists | — | — | — | Yes |
| Settings › Alert rules list: rules tied to an event, channel or ready-made rule that the license does not cover are not listed (not deleted; they appear again when they come within the license) | WSUS and common events only | WSUS and common events only | + SCCM | All |
| Logs › Errors and Logs › Deployment: rows of a component or channel the license does not cover (rows are not deleted) and the types in the **Exception type** filter | WSUS | WSUS | WSUS and SCCM | All |
| Settings › Log settings › level per component: **Publishing (SCCM)**, **Intune**, **Defender** rows (saved levels are kept) | — | — | SCCM | All |
| Dashboard › Third-party patch compliance inventory source | — | — | SCCM | SCCM and Intune |
| Dashboard › **Remediation** card and the installation counts in the Security card (**Outdated installs with known CVEs**, KEV installed devices / exposure in installed versions): come from the installation inventory; old inventory rows of a source the license does not cover (for example left from an Enterprise → Standard change) do not count, and when out of scope the card or box is not shown at all | — | — | SCCM | SCCM and Intune |
| Dashboard › **Pending work**: counts of failed publishes and of undistributed products in scope, and the last publish, are counted only from licensed channels | WSUS | WSUS | WSUS and SCCM | All |
| Dashboard › Security card: device counts of products (critical-risk product coverage, KEV device count) come only from the inventory of the sources the license covers | WSUS | WSUS | WSUS and SCCM | All |
| CVE list and record details: the **Device** count comes only from the inventory of the sources the license covers | WSUS | WSUS | WSUS and SCCM | All |
| CVE › **Installed versions** tab and page (installed version evaluation is read from the SCCM or Intune inventory; including the "In installed versions" summary in the product CVE window) | — | — | Yes | Yes |
| Notification bell: notifications of a channel and event that the license does not cover are not shown, their links open only pages you have view permission for; while the license is not valid, only license notifications appear; **Open logs** requires permission to view Logs | WSUS and common events | WSUS and common events | + SCCM | All |
| Search: source options, the "no results" text, Settings › Search lexicon (phrases, review queue, testing) and the report technical catalog cover only licensed sources; **Recently used** is rechecked against license and permission at every opening | WSUS | WSUS | WSUS and SCCM | All |
| Catalog sync | Free products | Full catalog | Full catalog | Full catalog |

Dashboard, CVE, Reports, Logs and other settings exist in all valid licenses; the data they contain is limited to the sources the license covers. For example, with an Advanced license, no Intune data is shown in reports and on the dashboard.

## When the license is not active

If the license has expired, has been disabled or was never activated:

* Software Management channels, catalog sync, scheduled jobs and publishes do not run.
* The Logs, Users, Roles and Maintenance pages close.
* Under Settings › General Settings, the **Identity** (AD / Entra ID), **Maintenance** and **Login settings** pages are removed from the menu; if opened by address, the message "No valid license" appears. Without a valid license, the license mask drops the permissions of these pages: Identity `settings.identity.*`, Login `settings.login.*`, Maintenance `settings.general.licensed.view`. **License** and **Proxy** stay open, so authorized users including Root can activate the license (through a proxy if needed).
* Pages that stay open: **License**, **About** and the general settings needed to reach the license service (for example **Proxy**).

When you activate the license again, the screens and jobs come back automatically.

## License or role?

If you cannot see a page, the reason may be the license or your role:

* "**This feature is not included in your license**" — your role is authorized, but your license does not cover this section.
* "**You do not have access to this area**" — your role cannot view this page; contact your administrator ([Roles and visibility](../arayuz/roller-ve-gorunurluk.md)).
