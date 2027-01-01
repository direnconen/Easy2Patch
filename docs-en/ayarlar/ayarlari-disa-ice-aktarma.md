# Exporting and importing settings

[Türkçe](../../docs/ayarlar/ayarlari-disa-ice-aktarma.md)

You can export Easy2Patch settings to a file, load that file back into another Easy2Patch 4 server (or the same server), or import an **Easy2Patch 3** settings file. The buttons are at the bottom of the **Settings › General Settings › General** page and are visible only to the **Administrator** role (`settings.config.transfer`); Root does not see these buttons.

## What is exported and what is not?

Sections that can be exported:

| Section | Content |
|---|---|
| **General** | Download, timeout and sign-in lockout settings |
| **Proxy** | Proxy server |
| **Sign-in and verification** | 2FA, captcha, local account |
| **Identity (domain, Entra ID)** | Directory connections |
| **Deployment** | Process conflict, application, update and Intune deployment settings, and the CVE-based automatic publishing setting (the Defender section in a file taken from an older version is ignored on import; the Defender setting no longer exists) |
| **Connections** | Database, SCCM, WSUS, Intune and catalog source connections (the "CVE assessment" setting in a file taken from an older version is skipped without an error) |
| **Schedule and publishing plans** | Channel plans, products in a plan, Microsoft Store methods in a plan and job times |
| **Notifications (e-mail, Teams, recipients)** | E-mail servers, Teams webhooks, recipient lists |
| **Alert rules** | All alert rules |
| **Scheduled reports** | Report schedules |
| **Logging and integrations** | Log, Windows Event Log, SIEM settings and event forwarding |
| **Certificate and timestamp** | Signing certificate selection and timestamp servers |
| **Role memberships** | Members of the roles |
| **Product custom settings** | Product-level installation, deployment and Process conflict settings; the **When the app is open** setting of Microsoft Store product lines |

**Microsoft Store apps:** The methods in a plan (target, mode, assignment purpose, collection or groups) and product line settings are matched by product line (package family and operating system line); collection and group IDs are moved as they are, as in product deployment settings. A line that is not in the Store catalog of this server counts as **Skip** and the reason reads **This server's Store catalog does not contain this product line**; in **Replace** mode too, the record of that line on this server is not deleted. After the catalog receives the line, import the file again. Store publishing history and the last run information of methods are not exported.

**Not exported:** logs, publish tickets, inventory, catalog data and the two-factor authentication records of users. A settings file does not replace a database backup ([Backup recommendations](../kurulum/yedekleme.md)).

## Exporting

1. Click **Export settings**.
2. In the **Sections** list, select the sections to export (default: all).
3. If you want to export secrets too, turn on **Include secrets (passwords and keys)**:
   * When it is on, passwords, client secrets, access keys and webhook addresses are written to the file too, and the file content is encrypted with the password you set. The **File password** must be at least 12 characters; you confirm it in **File password (again)** and the password strength is shown. The password is not stored on the server; **if it is lost, the file cannot be opened**, so keep the password apart from the file.
   * When it is off, these values are not written to the file; the existing values on the importing server are kept.
4. Click **Download**. The file is downloaded with the name `easy2patch-config-<server>-<date-time>.json`.

## Importing

1. Click **Import settings**.
2. Select the file in the **Settings file** field (`.json`, 16 MB at most). If the file is password protected, it reads "This file is password protected."; enter the **File password**.
3. Click **Preview**. The preview shows the **Source server**, **Exported at**, **Version** and **Content** (secrets included / excluded) information of the file, and one row for each section:

| Column | Meaning |
|---|---|
| **Section** | Select it to include the section in the apply. |
| **Add** / **Change** / **Same** / **Skip** / **Remove** | How many records will be added, changed, kept the same, skipped and removed when this section is applied. |
| **Apply as** | **Merge**: records in the file are added or updated; other records on this server are kept. **Replace**: the section is made to match the file; records that are not in the file are removed. It can be selected only in sections that support it. |
| **Details** | Fields that will change (including "secret will change") and the reasons for skipping. |

Examples of skip reasons: "A record it refers to does not exist on this server; that reference is skipped", "A domain is already defined on this server", "Used for signing; it is not removed", "The local user does not exist on this server", "Not available in this version".

4. Click **Apply** and confirm: "N sections will be applied: … additions, … changes, … removals. Everything is applied at once; if an error occurs, no setting changes."
5. Result: "Settings imported: … added, … changed, … removed".

The import is done as a single operation: if an error occurs, **no setting changes** ("The settings could not be imported; nothing was changed").

## Easy2Patch 3 settings file

When you select a settings file taken from Easy2Patch 3, the preview reads "Easy2Patch 3 settings file": "The whole file is applied and overwrites the settings below; sections cannot be chosen." The confirmation shows the warning "The settings in the Easy2Patch 3 file will overwrite the settings on this server." When the operation finishes, the message "Easy2Patch 3 settings imported" appears.

## Error messages

| Message | Cause |
|---|---|
| Wrong password, or the file has been changed | The file password is wrong, or the file is corrupted or modified. |
| The file is password protected; enter the password | No password was entered for an encrypted file. |
| The file is not a valid settings file | The selected file is not an Easy2Patch settings file. |
| The file is in a format this version cannot read | The file was taken from a newer Easy2Patch version; update this server. |
| The file exceeds the 16 MB limit | The file is too large. |
| The preview has expired; choose the file again | Too much time passed between the preview and the apply. |
| Choose at least one section | No section was selected to apply. |

Every export and import operation is written to the **Logs › Activity** tab.
