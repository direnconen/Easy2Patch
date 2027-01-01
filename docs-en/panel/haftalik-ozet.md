# Weekly Summary

[Türkçe](../../docs/panel/haftalik-ozet.md)

The **Weekly Summary** page lists the updates published in the catalog in the selected period (week, month or year), the vulnerabilities they address and their effects on your environment. The indicators at the top (new updates, CVEs addressed, critical, KEV, affected products and devices, planned or published, installed but not planned) and the list below come from the same record; the number and the list match.

## Filtering the list with cards

Each of the cards at the top is also a filter: clicking a card filters both the **High-score updates** section and the update list below by that card, and the card appears selected. Clicking the same card again removes the filter. The **New updates** card means "all": it appears selected when no filter is selected, and clicking it removes all other selections.

| Card | Remaining in the list |
|---|---|
| New updates | All updates of the period (default) |
| CVEs addressed | Updates that address at least one CVE |
| Critical (CVSS ≥ 9) | Those with a highest CVSS score of 9 and above |
| Actively exploited (KEV) | Those that address a vulnerability on the CISA KEV list |
| Affecting your environment | Those that update a product installed in your inventory |
| Affected devices | Updates with devices that have the old version installed (same rows as Affecting your environment) |
| Planned or published | Those planned, published, deployed or failed to publish in at least one channel |
| Installed, not planned | Those installed in your inventory but not planned or published in any channel |

* Several cards can be selected together; the updates that match **all of the selected cards** remain in the list (for example, KEV + Affecting your environment = updates that are installed in your environment and address an actively exploited vulnerability).
* While a filter is selected, the number of updates shown and a **Clear filter** button appear above the list. If there is no update matching the selected cards, a message saying so is shown instead of the list.
* The selection is carried in the address bar (`?f=kev,env`): it is kept when the page is reloaded, and a shared link opens with the same filter. It works in all week, month and year views.
* If an inventory source is not licensed and connected, a dash (—) is shown on the **Affecting your environment**, **Affected devices** and **Installed, not planned** cards; in that case these cards cannot be used as filters.
* The number on the **CVEs addressed** card is the number of distinct CVEs, while the filter shows update rows; so the number on the card and the number of remaining rows differ. On the other cards (except **Affected devices**, which shows a device count), the number on the card equals the number of remaining rows.

## The finished week's record and late items

The finished week (Monday–Sunday) is recorded on **Monday at 06:00** by the **Weekly digest snapshot** job and read from this record in later openings. Because the catalog synchronizes hourly, an update can enter the catalog **after** the record even though its release date falls in that week (for example, a product published on Sunday that arrives in the catalog on Tuesday).

For this reason the job runs **every day at 06:00** and recalculates the finished week's record for **7 days** after the week ends:

* Recalculation **does not change** the record, it **merges**: the items in the record are always kept (even if a new version of the product comes out and the old version item no longer appears in the catalog, last week's item does not disappear from the list); items that arrive later in the catalog with a release date in that week are added. A different version of the same product is a separate item.
* Numbers are recalculated from the merged list. If no item was added and the state of the items did not change, the record is not written (the calculation time does not change).
* After 7 days the week is **finalized**; on later days the old week's record is not touched again (items arriving later are not added).
* The **calculation time** on the page shows the time of the last update.
* The weekly summary notification (**Settings › Notifications › Weekly digest delivery**; email / Teams) is sent only **once, at the first writing**. It is not sent again in the daily merge. The first writing is normally on Monday at 06:00; if the job did not run that day (for example, the service was off), the first writing — and the notification — happens on the first day the job runs.
* If a product was calculated on a day when one of the channel lists could not be read, the state of the existing items is not updated that day; only new items are added. The saved state of the unread channel is kept, and the distinct CVE count stays at its previous value if the catalog cannot be read.

> [!NOTE]
> You can run the **Weekly digest snapshot** job manually with **Run now** on the **Logs › Jobs** tab: it does the same merge at once. The notification is sent again only if **the record actually changed** (a new item was added or the state of an item was updated) and the setting is on; if nothing changed, it is not sent. The message on the job row says how many items were newly added, like "N items, late arrivals: K" (or "unchanged" if nothing changed). The job does not run with a Free license.

The month and year views are calculated from the current catalog, not from the record.
