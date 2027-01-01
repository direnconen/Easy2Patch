# Send menu

[Türkçe](../../docs/yazilim-yonetimi/gonder-menusu.md)

The **Send menu** opens when you click a product name on screens outside Software Management. You choose which channel to send the product to; clicking the product name does not take you straight to the SCCM channel.

The menu opens when you click a product name on these screens:

* **CVE › CVE list** — the Product column and **Affected products** in the CVE record
* **CVE › Installed versions** — the Product column
* **Dashboard** — product names on the third-party patch compliance card
* General search (**Ctrl+K**) — product results

## What the menu shows

The menu has one block for each channel that **your license covers**, that **you have view permission for** and whose **catalog contains** the product. Unlicensed channels and channels with no catalog counterpart of the product are not shown at all.

| Channel | Label |
|---|---|
| **SCCM application** | Can also install new |
| **WSUS update** | Updates installed devices only |
| **Intune application** | Can also install new |
| **Intune update** | Updates installed devices only |

Each block shows the product's **status** in that channel (**Not published**, **Published**, **Deployed**, **Failed**, **Expired**; the **Planned** label if it is in a plan) and the **installed device count** from the channel's own source. The channel's actions follow:

* **Add to scheduled plan** — adds the product to the channel's plan ([Scheduled plan](zamanlanmis-plan.md)).
* **Publish now** — one-off publish ([Publish now](simdi-yayinla.md)).
* **Publish & deploy now** — SCCM and Intune applications only; publishes and deploys.
* **Open in channel page** — opens the product selected in the channel's list page.

The actions follow **the same rules** as the row menu on the channel page: if you have no write permission, only the status and **Open in channel page** are shown; if the channel is locked (there is a running publish), the note "A publish is running on this channel" is shown instead; if the connection to the target is broken, publish actions are shown disabled with the reason written; if the custom application is turned off, adding to a plan and publishing are not offered; **Publish now** is not shown for a product that is already published up to date. **Publish now** and **Publish & deploy now** open the same publish window as on the channel page; the action, purpose, end time and targets for this delivery can be changed there.

The results appear in the usual places: **Deployment records** and the channel's **Active software** list.

## Sending affected products in bulk (CVE list)

1. In **CVE › CVE list**, check the boxes at the start of the CVE rows (the box in the column title selects all rows on the page). The selection is kept across pages. Rows that are not catalog products cannot be selected.
2. Click the **Send affected products (N)** button in the toolbar. N is the **number of products** of the selected CVEs: even if you selected several CVEs affecting the same product, the product is counted once.
3. In the window that opens, select **Send to**, then for **What to do** select **Publish now**, **Publish & deploy now** (application channels only) or **Add to scheduled plan**.
4. The window lists the number of products that will go to the channel and the products that **will not be sent**, with reasons:
   * **Not in this channel's catalog** — the product has no counterpart in the selected channel.
   * **Custom application is turned off** — the custom application is disabled.
   * **Nothing new to send** — the product is already published up to date (or in the plan).
5. The **Continue (N)** button opens the publish window (or the add to plan window) of the channel page for the remaining products.

Obstacles that concern the whole channel (no write permission, a running publish, broken connection) are stated once in the window, not per product, and leave **Continue** disabled.

> [!NOTE]
> While a channel's product list is being prepared after the server restarts, the menu shows "The channel list is being prepared"; when the list is ready, the menu completes on its own.
