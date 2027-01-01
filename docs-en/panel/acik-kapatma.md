# Remediation

[Türkçe](../../docs/panel/acik-kapatma.md)

This card shows the number of installs of old versions that have a known vulnerability, and how many of them were closed in the selected period. With the **Period** selector at the top right of the card you can select **30 days**, **90 days** (default), **180 days** or **1 year**.

## Indicators

| Indicator | Meaning |
|---|---|
| **Open installs** | Old-version installs (device × product) of products with known CVEs. It goes down as updates are made. |
| **critical (CVSS ≥ 9)** | Open installs whose product's highest CVSS score is 9 or more. |
| **Devices** | Number of devices with at least one open install. |
| **Closed** | Installs closed in the selected period: installs that were open in the previous measurement and are no longer open (updated or removed). |

The chart below shows how the number of open installs changes over time. Measurements are taken every time the inventory is refreshed; history accumulates from the first installation. Below the chart, "The trend builds up from today" or "Trend since <date>" is shown.

## Pending work

The bottom part of the card lists the work that needs attention:

| Row | Meaning | Arrow button |
|---|---|---|
| **failed publishes** | Products whose last publish attempt failed. | Opens the **Applications (SCCM)** list filtered to **Failed** status. |
| **in scope but not deployed** | Products that are in the publish plan but not yet deployed. | Opens the **Applications (SCCM)** list filtered to **Scheduled** products. |
| **Last publish** | The time and product of the latest publish and the catalog version used at that time; "Nothing published yet" if there is none. | Opens the **Logs › Publish** tab. |

If there are no old-version installs with known CVEs, the card shows "No outdated installs with known CVEs".
