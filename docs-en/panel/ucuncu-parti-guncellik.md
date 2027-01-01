# Third-party patch compliance

[Türkçe](../../docs/panel/ucuncu-parti-guncellik.md)

This card shows how much of the third-party installs in your inventory is on the **latest version** in the catalog.

## Inventory source

All numbers on the card come from **a single inventory source**: **SCCM** or **Intune**.

* If your license covers both sources, an **Inventory source** selector appears in the card header (**SCCM** / **Intune**). Each source is calculated separately; your choice is remembered in this browser.
* If there is a single source, its name is written as a label in the header.
* If there is no inventory source within the license, the card shows "No inventory source is covered by the license".

The **N devices in inventory** label in the header is the number of devices that have software information in the inventory of the selected source.

## Patch compliance ratio

The large number on the card is the patch compliance ratio:

**Patch compliance ratio = Current ÷ (Current + Outdated)**

| Value | Meaning |
|---|---|
| **Current** | Installs on the latest version in the catalog. |
| **Outdated** | Installs with a newer version in the catalog. |
| **Not in catalog** | Installs with no match in the catalog. These installs are not included in the ratio. |

The **Not in catalog** number counts installs: the combination of device × application name, not the number of products. It is not included in the ratio and covers three cases: applications that have no product at all in the Easy2Patch catalog, installs whose product is in the catalog but whose **version line is not in the catalog** (for example, the 9.x line on a device while the catalog has the 8, 10 and 11 version lines of a product), and installs that are linked to a catalog package but whose **installed version could not be read**, so they cannot be compared. For the SCCM source, clicking the number opens the **Applications Not in Catalog** report ([Report catalog](../raporlar/rapor-katalogu.md#applications-not-in-the-catalog-sccm)); the number requires the permission to view the report and the SCCM application permission, otherwise it stays plain text.

Each install on each device is counted separately: a product installed on 100 devices is 100 installs. The ratio is shown in green at 80% and above, yellow between 60–80%, and red below 60%. The bar chart shows the proportion of the three values and the caption below shows the numbers.

## Software that needs updating

The products with the old version on the most devices (at most six) are listed. Each row has:

* product name and vendor,
* installed versions seen in the inventory and the **latest version** in the catalog,
* the number of **devices** that need updating,
* the **Add to publishing** button.

**Add to publishing** opens the product in the channel of the selected source: **Applications (SCCM)** for the SCCM source, **Intune Applications** for the Intune source. The button does not publish the product immediately; the product comes up selected in the list with its details open, and from there you can add it to the plan or publish it right away. The button is shown only if you have change permission in that channel.

If there is no product with an old version, "All matched installs are up to date." is shown. The **Open software management** link opens the related channel page.

## Numbers and the opened list

For the SCCM source, the **devices** number on product rows comes from the **same calculation** as the **Product – Machines (virtual state)** report that opens when you click the number: the number is the number of machines in the opened list that need the update. The calculation is refreshed hourly; products are also selected with the same calculation (the products that need updates on the most machines).

* Below the card, **Data is refreshed hourly · Last calculated: hh:mm** is shown. The opened report header shows the same moment as **Calculated**.
* If you click **Refresh** in the report, the list is recalculated at once; the card shows this result at its next opening.
* If a number does not yet come from this calculation (the first hour after the first installation, report result cache off, or no SCCM connection), the number is not clickable; below the card, **Data is refreshed at regular intervals** is shown.
* If the opened list reaches the row limit in very large environments, the report says so; the **Machines needing update** box of the report shows the same number as the card.
* The patch compliance ratio at the top and the Current / Outdated / Not in catalog numbers come from the inventory snapshot and are refreshed every few hours; they are not calculated at the same moment as the product rows.
* For the Intune source, the Current / Outdated / Not in catalog numbers open the Intune product – device list with that state.
