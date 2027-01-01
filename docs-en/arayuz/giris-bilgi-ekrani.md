# Sign-in notice

[Türkçe](../../docs/arayuz/giris-bilgi-ekrani.md)

When you sign in to the portal and something needs your attention, a short **Needs attention** window opens in the middle of the screen. Each item is a single line; the **Open** link at the end of the line opens the related screen **in a new browser tab**, so you can look at the details of the error without closing the window.

## Who sees it

The window is shown to roles that have the catalog sync permission (`catalog.sync`): **Administrator**, **Application Manager**, **Update Manager** and **Intune Manager**. The **Root**, **Report Operator** and **Read-Only** roles do not see it. It is evaluated separately for each administrator; when one administrator mutes it, the others are not affected.

Publish lines appear only for channels that you can see and that your license covers (for example, the Application Manager role sees only the **Applications (SCCM)** channel).

## When it opens

The window opens if **at least one** of the conditions below is true. If none of them is true, the window does not appear.

| Condition | When | Open link |
|---|---|---|
| **The catalog update did not run at its scheduled time** | Automatic catalog sync is on, 1 hour has passed since the planned run time, the sync did not start and it is not running now. The line shows the planned time and the last successful sync. | **Settings › Schedule** (catalog schedule) |
| **The last catalog update failed** | The last scheduled sync ended with an error and there was no successful sync afterwards (including one started manually). The line shows a short error text and the last successful sync. | **Settings › Schedule** |
| **Automatic catalog update is off** | Automatic sync or the catalog task is off and the last successful sync is older than 7 days (or the catalog has never been synced). | **Settings › Schedule** |
| **Channel: N software could not be published** | For each of the SCCM applications, WSUS updates, Intune applications and Intune updates channels, at least one software failed in the **last finished** publish / deployment operation (or the operation itself ended in failure). | Only the failed products of that operation on the **Logs › Publish** tab. If you do not have permission to view logs, the product list of the channel with the failed filter. |
| **N versions with a critical CVE (CVSS ≥ 9) in the last catalog update** | Among the catalog versions added or changed by the last catalog update, those whose highest CVSS score tied to **that version itself** is 9 or higher. The line shows the first three product names. | The **CVE** page with the critical filter. If you do not have CVE permission, the product list with the critical risk filter. |

> [!NOTE]
> The catalog condition does not look at the "online version is newer" information of products; it looks at the status of the catalog sync task on the **Settings › Schedule** page (last run, result, next planned run).

The CVE condition counts only the CVEs that catalog sync matched to the **catalog version** of the product (CPE + version). CVEs of older versions of the product and product line matches that do not distinguish versions (Microsoft Defender product name, keyword) are not counted. If the catalog source gives no version-based CVE information for a product, that product does not appear on this line. "Last update" is the last catalog sync that changed the catalog matches.

## Closing the window

* The window cannot be closed until the **I have read this** box is checked; the **Close** button is disabled until then. There is no close button in the corner; the Esc key and clicking outside the window do not close it.
* The window is shown once in the same session: after you close it with **I have read this** + **Close**, reloading the page does not open it again; it also does not appear in other tabs opened with the **Open** links of the window (or in the same session). If you reload the same tab without closing it, the window comes back. At the next sign-in it appears again if the condition still exists.

## Don't show for 30 days

If you check the **Don't show for 30 days** box and click **Close**, the window is not shown **to you** for 30 days from that moment. The period is fixed; it is not a setting. The preference is stored on the server, so it also applies when you sign in from another browser or computer.

## Showing it again

The **Sign-in notice** card on the right side of the **Settings › General Settings › General** page shows the status:

* If it is muted, the end date and the **Show again** button are shown. The button removes the mute immediately; the window opens again at your next sign-in (if there is a condition).
* If it is not muted, the card shows **On**.

The card is visible only to roles that receive the window.

## Audit records

Every step related to the window is written to the **Logs › Audit** tab with your user name (the Event Log / Syslog copies come from the same line):

| Event | Type | Summary |
|---|---|---|
| Window shown | View | Sign-in notice shown · counts of catalog warnings · failed publish channels · products with critical CVEs |
| Read and closed | Change | Sign-in notice read and closed |
| Muted for 30 days | Change | Sign-in notice muted for 30 days · end date |
| Mute removed | Change | Sign-in notice mute removed · it is shown again at the next sign-in |

If a condition cannot be read (for example, the database cannot be reached at that moment), no line appears for that condition and a warning is written to the server log; a wrong alert is not shown.
