# Inventory

[Türkçe](../../docs/panel/envanter-durumu.md)

This card shows, by operating system, the devices that reported and did not report in the last 7 days. The patch compliance information of non-reporting devices may be out of date; these devices also affect the ratios on other cards.

| Indicator | Meaning |
|---|---|
| **Devices** | Number of devices in the inventory (clients and servers); equals the sum of the bars in the chart. |
| **Reporting** | Devices that reported in the last 7 days and their share of all devices (meaning by source in the table below). |
| **Not reporting 7+ days** | Devices that have not reported for more than 7 days. **Reporting** + **Not reporting 7+ days** = **Devices**. |
| **Clients** / **Servers** | Number of devices with a client and a server operating system; each device is counted in only one (their sum equals **Devices**). |
| **By operating system** | Distribution of devices by operating system; each operating system is a single bar (even if it comes from several sources). Bars show reporting and non-reporting devices separately; hovering over a bar shows the source breakdown (for example, "SCCM 16 · Intune 2", with the reporting / non-reporting count of each source). |

## Definitions by source

| Source | Device | Reporting (last 7 days) | Client / server split |
|---|---|---|---|
| **SCCM** | Windows computers in the "All Systems" collection | Last update scan within 7 days (and the record is not stale) | From the operating system name (Workstation / Server) |
| **WSUS** | Computers registered in WSUS (if SCCM is connected, WSUS rows are not shown, so the same devices are not counted twice) | Last status report within 7 days | From the operating system description |
| **Intune** | Windows devices in Intune | Last synchronization with Intune within 7 days (compliance state does not determine this number) | Server if the Intune operating system name is a server, otherwise client |

Windows versions are named with the same build number thresholds in all sources: **Windows 11** build 22000 and above, **Windows 10** 10240–21999; **Windows Server 2016** below 17763, **2019** 17763–20347, **2022** 20348–26099, **2025** 26100 and above.

Sources are counted independently of each other: if the same device is managed in both SCCM and Intune, it is counted in both sources. The **License usage** number on the license screen can differ from this card; the license counts only active devices, counting the same device once across sources ([License activation](../lisans/etkinlestirme.md)).

The card data is refreshed by the **Inventory snapshot** job (every 3 hours by default); Intune rows are also refreshed after the Intune report synchronization. To refresh without waiting, start the **Inventory snapshot** job with **Run now** in **Logs › Jobs** ([Jobs](../kayitlar/gorevler.md)).

Do not confuse the numbers on this card with the **Installed (latest)**, **Required** and **Older version installed** columns in the **Software Management** lists: the card counts devices by operating system and reporting state; the product columns calculate on how many computers a product is in which state by reading SCCM, WSUS and Intune together and counting the same computer once. These product numbers are refreshed every 3 hours by the **Device coverage** job ([List and filters](../yazilim-yonetimi/liste-ve-filtreler.md#device-coverage-columns)).

The **Open inventory reports** link opens the report catalog (if you have permission to view reports). To examine non-reporting devices in detail, you can use the "Software Update Scan Status" (SCCM) or "Non-Reporting / Stale Computers" (WSUS) reports ([Report catalog](../raporlar/rapor-katalogu.md)).

> [!NOTE]
> If there are no devices in the inventory, the card shows "No devices found in the inventory". Check that the SCCM or WSUS database connection is defined correctly and that the Easy2Patch service is running ([Database connection](../ayarlar/baglanti-ayarlari/veritabani.md)).
