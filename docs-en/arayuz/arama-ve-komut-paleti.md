# Search and command palette

[Türkçe](../../docs/arayuz/arama-ve-komut-paleti.md)

The command palette lets you reach everything you look for in Easy2Patch from a single box: products, CVE records, devices, logs, reports, pages and common actions.

![Product and report search in the command palette](../../docs/.gitbook/assets/komut-paleti.png)

## Opening the palette

* Click the **Product, CVE, device, report…** search box in the top bar, **or**
* Press **Ctrl+K** (⌘K on macOS) on any page, **or**
* Press **/** while you are not inside a text box.

The palette opens with the heading **What do you want to see?**.

## Result groups

When you start typing, results are listed in three groups:

| Group | Content |
|---|---|
| **Go to** | Records that match your text: products, CVE IDs (for example `CVE-2026-…`), devices and logs. The record you select opens on its page. |
| **Reports** | The reports that best match your sentence. You can write the sentence in everyday language (for example "servers waiting for a restart"); the report opens with the filters understood from the sentence already applied. Details: [Natural language search](../raporlar/dogal-dil-arama.md). |
| **Pages and actions** | Menu pages (for example "proxy", "certificate", "2fa") and actions: **New scheduled report**, **Sync catalog**, **Scheduled reports**. |

When the box is empty, **Recently used** is listed.

## Using the keyboard

| Key | Effect |
|---|---|
| **↑ / ↓** | Moves between results. |
| **Enter** | Opens the highlighted result. If results are still arriving, it waits a short time and opens the best match. |
| **Esc** | Closes the palette. |

## Actions ask for confirmation

Results that start an action, such as **Sync catalog**, do not run directly: the **Start action** window asks "… will be started. Do you want to continue?". When you click **Continue**, the related page opens and the action starts.

## Search tips

* Turkish characters are not distinguished: "sube" and "şube" give the same result; upper and lower case do not matter.
* Common alternative names of pages are also recognized: "loglar" finds **Logs**, "domain" finds the **Identity** page, "configmgr" finds the **SCCM** connection page.
* Only the pages and reports that your role and license can access are listed.
