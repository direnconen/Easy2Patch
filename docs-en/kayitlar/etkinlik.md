# Activity and record details

[Türkçe](../../docs/kayitlar/etkinlik.md)

The **Logs › Activity** tab lists all audit records in Easy2Patch: who did what, when and from where, and what the result was.

![Activity tab of the Logs page, filtered by Change](../../docs/.gitbook/assets/kayitlar-etkinlik.png)

## Filters

| Filter | Usage |
|---|---|
| **Search…** | Searches the event summary, target and parameters. |
| Type | **View**, **Change**, **Publish**, **Login**, **Error**, **Job**. |
| **User** | The user or system that performed the action. |
| **From** / **To** | Date range. This range is also used for **Signed export**. |

**Clear filters** removes all filters, **Refresh** reloads the list.

## Columns

| Column | Meaning |
|---|---|
| **When** | Time of the record (local time). |
| **Type** | Type of the action. |
| **Event** | Readable summary of the action (for example "Publish started", "Settings changed"). |
| **User** | The user who performed the action; the system for scheduled tasks. |
| **Target** | The object the action was applied to (channel, product, settings page…). |
| **Result** | **Success**, **Failed**, **Denied**, **Warning**, **Running**, **Cancelled**… |
| **Ticket** | If the action belongs to a publish ticket, the shortened ID of the ticket. |
| **Hash** | Shortened chain value of the record; the shield icon shows that the record is included in a seal. |

## Record details

When you click a row, the **Record details** panel opens:

| Field | Meaning |
|---|---|
| **Time (local)** / **Time (UTC)** | Time of the record in two forms. |
| **User**, **Source IP**, **Browser** | Who performed the action, the address they connected from and the browser they used (for example Chrome 158 · Windows). If a background task of Easy2Patch performed the action (such as a scheduled publish), the **System component** row shows the name of that task instead of the browser. |
| **What happened?** | Plain-sentence description of the record: who did what, when, the result and the duration. Publish, deployment and removal records also state the product name and version, the selected target and the result of the products; for example "… started a publish for Microsoft Windows Desktop Runtime 10 (x64) 10.0.1 in the Updates (WSUS) channel (target: All Computers). … Product results: 1 published." |
| **Products** | For records that belong to a publish ticket, the products in the ticket: name and the sent version, result (**Published**, **Already published**, **Failed**…) and error reason. Failed products are at the top; the product name opens the product details, **Open publish ticket** opens the whole ticket. |
| **Target**, **Duration**, **Ticket** | The target of the action, how long it took and the related publish ticket. In publish records the target is the product itself (name + version, linked to the product); for more than one product it shows "N products" and links to the ticket. |
| **Parameters** | Details of the action. Sensitive values such as passwords and keys are masked. |
| **Change** | For settings changes, the **Field**, **Before** and **After** values. |
| **Integrity** | **Previous hash**, **This record's hash** and **Seal**. "Record verified in the chain; content unchanged since sealing." or "Record not sealed yet; the next seal will bind it into the chain." |
| **Related records** | Other records related to the same action (for example those of the same publish ticket). |

The **Copy** button copies the record to the clipboard so you can add it to a support request.

## What is recorded?

* Settings changes (with previous and new values),
* publish, deployment, removal, expiry and plan changes,
* adding, editing and deleting custom applications,
* sign-in and sign-out, two-step verification actions, unlocking and ending sessions,
* role membership changes, license actions, maintenance actions,
* scheduled job runs,
* server errors.

The summary of publish, deployment and removal records names the product; for example **Publish started · Microsoft Windows Desktop Runtime 10 (x64) 10.0.1 · Updates (WSUS) · target: All Computers** and at the end **Publish finished · Microsoft Windows Desktop Runtime 10 (x64) 10.0.1 · Updates (WSUS) · 1 published · manual**. The first three products are named, the rest are counted as "+N more". The closing summary counts the results separately (published, already published, deployed, skipped, failed) and gives the names of failed products. Only options that differ from the default are written (publish only, resend, removal action, deadline…). The line sent to Syslog / SIEM and Windows Event Log carries the same summary in its own language. Records written before this format keep their old text.

You can find which event ID each action is written with on the [Event catalog](olay-katalogu.md) page.
