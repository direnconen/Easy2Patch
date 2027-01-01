# List and filters

[Türkçe](../../docs/yazilim-yonetimi/liste-ve-filtreler.md)

The product list on each channel page shows the catalog products (and your custom applications, if any) according to the channel's target. By default the list is sorted by product name and shows 25 rows per page.

![Action menu of a product row](../../docs/.gitbook/assets/yazilim-satir-menusu.png)

## Filter bar

| Filter | Options |
|---|---|
| **Search…** | Searches in product name, vendor or version. The list is filtered when you stop typing. |
| **Category** | Catalog categories (for example browsers, utilities). |
| **Vendor** | Vendor list; you can search within the list. |
| **Risk** | **Critical**, **High**, **Medium**, **Low**, **None** — by the product's highest CVSS score. |
| **Status** | **Deployed**, **Published**, **Failed**, **Expired**, **Not published**. |
| **Plan** | **All**, **In plan**, **Manual**, **Not in plan**. |
| **Source** | **All**, **Catalog**, **Custom** (with the number of custom applications next to it) and **Customized** (products with product-level custom settings). The **Catalog** and **Custom** options are shown only in channels that support custom applications (Applications (SCCM), Intune Applications). |

The bar also has three **quick filter** buttons (the **?** next to them explains what they do); press the button again to remove the filter:

| Button | Products it shows |
|---|---|
| **With devices** | Products seen on at least one computer in any state (latest version installed, required or older version). |
| **With affected devices** | Products with at least one computer that needs the latest version or has an older version installed. |
| **With older version** | Products whose older version is seen on at least one computer. |

A product whose device coverage has not been calculated yet is not listed in these filters.

If any filter is active, a **Clear** button appears in the bar and resets all filters.

Column titles also let you sort and apply column filters (for example an MB range for **Size**, a 0–10 range for **Risk (CVSS)**). Filters apply to all products, not only to the visible page ([Tables and filters](../arayuz/tablolar-ve-filtreler.md)).

## Device coverage columns

The list of all four channels has the same three columns. The numbers belong to the product and are the same in every channel: **SCCM, WSUS and Intune are read together**, and the same computer is counted **once**, however many sources it appears in.

| Column | Meaning |
|---|---|
| **Installed (latest)** | Computers on which the latest version in the catalog is installed. |
| **Required** | Computers that a deployment or update (SCCM, WSUS, Intune) says need the latest version and on which the latest version is not installed yet. It comes only from **required** assignments and deployments: installations offered as "available" or left to the user are not counted. In SCCM, computers that have not reported deployment status yet (**Unknown**) are not counted either; they are written on a separate line in the cell details and move to the count when the client reports its status. |
| **Older version installed** | Computers on which the inventory saw an older version of the product and the latest version is not installed. |

How they are counted:

* **The same computer once:** records from the sources are counted as the same computer first by **Entra device ID**, then by **serial number** if not found, and otherwise by **name**. Matching by name is the weakest.
* Computers **not seen in the last 60 days** are not counted; the cell details say how many computers were left out for this reason. "Seen" is the last status report in WSUS, the last sync in Intune and the last activity time of client health in SCCM: in SCCM, a client that has not requested policy or sent inventory for 60 days is not counted even if it is still marked "active".
* **Required** and **Older version installed** can overlap: a computer that needs the latest version can also carry an old version and appears in both counts. The number of overlapping computers is written in the cell details.
* Installations whose **version cannot be read** are not included in any of the three columns; they are stated separately in the details.
* **0** is a real zero; if there is no data, the cell shows **—**.

Meanings of the **—** sign (the reason appears when you hover over it or press the **i** button):

* For **Required**: the product has not been published or deployed yet; it fills in after publishing.
* For **Older version installed**: **always —** for **custom applications**; versions cannot be compared.
* For every column: device coverage has not been calculated yet or is not known for this product.

The data is refreshed by the **Device coverage** task in **Logs › Jobs**: if the task is on, your license covers it and at least one of SCCM, WSUS or Intune can be read, the first calculation is made within a few minutes after setup or upgrade (until then the columns show **—**; if no source can be read, **—** stays), then **every 3 hours** and after the Intune snapshot; to refresh without waiting, start the task with **Run now** ([Jobs](../kayitlar/gorevler.md)). When a source cannot be read, a **clock icon** appears next to the number: the last successful data is shown and the details say which date it belongs to.

The **i** button (or hovering over the cell) opens the source breakdown: each source's own number and state or reason (for example Intune sync is off), overlap, excluded computers and the time of the data. The **Open report** link is present only where the report shows exactly that set of computers (installed and needed computers in WSUS); elsewhere the number is text only.

## Computer list window

Clicking a **number** in a column lists the computers of that number in a window. The window title names the product and the column.

* **Source tabs:** **Combined** (the number in the cell; the same computer once), **SCCM**, **WSUS** and **Intune**. Only sources that report data for this product are shown; the number on the tab is that source's number.
* **Search:** searches in the computer name or serial number (at most 100 characters); the list is refreshed when you stop typing.
* **Columns:** **Computer**, **Serial number**, **Match** (how the records were counted as the same computer: **Entra**, **Serial no.** or **Name**) and **Sources** (the computer's name in each source, when the source last saw it and its state for this product).
* The **Total** in the Combined tab equals the number in the cell; the list is paged in groups of 50.
* If device coverage is being calculated for the first time, the window says "being calculated for the first time", retries on its own and offers a **Try again** button. If the number is not known for this product, the reason is written; if your permission or license does not cover the source, it says so.
* The time of the data is written at the bottom of the window; if the data is not current, it is marked with a clock icon.

## Selecting products

* The check box at the start of a row selects the product; the check box in the title works as **Select all on this page**.
* Selections are kept across pages: you can select a few products on the first page, go to the second page and continue selecting from there.
* When one or more products are selected, the **bulk action bar** opens at the bottom of the page. The bar says "N selected" and shows only the actions that fit the state of the selection. **Clear selection** removes all selections.

## Row menu

You can open a product's action menu by right-clicking a row or by clicking the **⋯** button at the end of the row. With a row selected, **Shift+F10** or the menu key also opens the menu; **Enter** or double-clicking opens the product details. The actions in the menu are listed in groups on the [Software Management](README.md) page.

## Keeping filters

The search, filters, sorting, page and selections on a channel page are saved per channel. When you go to the settings pages and come back, or switch to another channel and return, the list opens as you left it.

## Links from other pages

Links on the Dashboard, CVE and Scheduling pages open the channel page with a ready filter: for example, the **Products in the plan** link on the **Settings › Schedule** page filters the list to **Scheduled** products; **Add to publishing** on the dashboard brings the product selected with its details open.

## Empty list

* "No products match the filter": loosen your filters or click **Clear**.
* "No rows match the filters": one of the column filters matches no row; click **Clear filters**.
* "Data could not be loaded": click **Try again**; if the problem continues, see [Troubleshooting](../sorun-giderme/README.md).
