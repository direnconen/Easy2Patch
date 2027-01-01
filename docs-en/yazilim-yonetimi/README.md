# Software Management

[Türkçe](../../docs/yazilim-yonetimi/README.md)

The **Software Management** menu has a channel page for each publishing target. All four channels use the same page layout; their differences are described on the channel pages.

| Channel | Target | License | Page |
|---|---|---|---|
| **Applications (SCCM)** | SCCM application and deployment | Advanced, Enterprise, Demo | [Applications (SCCM)](uygulamalar-sccm.md) |
| **Updates (WSUS)** | WSUS local publishing | All valid licenses | [Updates (WSUS)](guncellemeler-wsus.md) |
| **Intune Applications** | Intune Win32 application and assignment | Enterprise, Demo | [Intune Applications](intune-uygulamalari.md) |
| **Intune Updates** | Intune Win32 application for updating and assignment | Enterprise, Demo | [Intune Updates](intune-guncellemeleri.md) |
| **Store Apps** | Microsoft Store (MSIX/AppX) apps; published to Intune as a Win32 app or to SCCM as an application | List and publishing to SCCM: Advanced, Enterprise, Demo · Publishing to Intune: Enterprise, Demo | [Store Apps](store-uygulamalari.md) |

## Page layout

A channel page consists of these parts from top to bottom:

1. **Status card** — Whether the channel is ready to publish (**Publishing ready** / **Publishing in progress**), the state of the connection to the target system (**Connection healthy** / **Connection problem** / **Testing connection**) and the **Test connection** button. After Easy2Patch restarts, connections are established on their own within a few minutes; meanwhile the state is shown as **Testing connection** with the last known state next to it (for example "last known: healthy (11 Oct 12:03)"). While there is a last known state, the chip shows it faded with its time (for example **Connection healthy · last check 21:04**) and an **updating…** icon spins next to it; for details see [How to read the channel status](kanal-durumu.md). A test with a delayed response is not counted as a **Connection problem**; the test continues in the background. The state becomes **Connection problem** only when the connection really cannot be made, or on a permission or address error. On the right are the **Maintenance** (objects in the target) button, the **Related settings** menu and, depending on the channel, the **Sync** and **Add custom application** buttons.
2. **Scheduled publishing plan strip** — Number of products in the plan, repeat, next run; the **Auto publishing** switch and the **Edit plan** and **Run plan now** buttons ([Scheduled plan](zamanlanmis-plan.md)).
3. **Lock strip** — Shown while a publish is running in the channel; the step, progress and elapsed time are shown ([Publishing window and lock](yayin-penceresi-ve-kilit.md)).
4. **Summary boxes** — The **Product**, **Scheduled**, **Manual**, **Deployed**, **Published**, **Failed** counts ([Row statuses and colors](satir-durumlari.md)).
5. **Filter bar and product list** ([List and filters](liste-ve-filtreler.md)).
6. **Bulk action bar** — Opens at the bottom when you select one or more rows.

A product's details open by double-clicking the row, clicking the product name in the row or with **Details** in the **⋯** menu ([Product details](urun-detayi.md)).

## Where are the actions?

The same action can be started from three places: the row's **⋯** menu (or right-clicking the row), the **bulk action bar** that opens when several rows are selected and the buttons at the bottom of the product details panel. The actions are in five groups:

| Group | Actions |
|---|---|
| **This product** | **Details**, **CVE list**, **Custom settings**, **Send feedback** |
| **Custom application** | **Edit**, **Enable** / **Disable**, **Delete** (custom applications only) |
| **Scheduled publishing** | **Add to scheduled plan**, **Remove from plan**, **Include in CVE rule** / **Exclude from CVE rule** |
| **One-off · sent immediately** | **Publish now**, **Publish & deploy now** |
| **Object on target** | **Resend**, **Expire**, depending on the channel **Remove application …**, **Remove deployment …** or **Remove product from WSUS** |

An action is shown only if it makes sense for the state of the selected products. For example, **Resend** is not shown for a product that has not been published yet; for a product already in the plan, **Remove from plan** is shown instead of **Add to scheduled plan**. While a publish is running in the channel, "A publish is running on this channel" is written instead of new publish buttons.

The **Object on target** group is an exception: if you have write permission, it is shown in the row menu even if the product has no object belonging to Easy2Patch in the target. When there is no object, the group's actions are disabled and one line below the group title says why: "No object belonging to Easy2Patch on the target"; if the last publish failed, "The last publish failed; no object was created on the target". So the actions do not look removed. If a failed publish left a half object in the target, Easy2Patch does not recognize it; look in the target system's own console for that. If you have no write permission, the group is not shown at all. The bulk action bar does not change: it offers actions only for suitable products.

## Other pages in this section

* [Scheduled plan](zamanlanmis-plan.md) — adding / removing products, editing the plan and running it right away
* [Publish now](simdi-yayinla.md) — one-off publish, publish and deploy, resend
* [Send menu](gonder-menusu.md) — choosing the channel when you click a product name in CVE, installed versions, the dashboard and search; bulk sending from CVEs
* [Publishing window and lock](yayin-penceresi-ve-kilit.md) — steps, progress, continuing in the background, channel lock
* [Objects in the target (Maintenance)](hedefteki-nesneler.md) — actions on Easy2Patch objects in the target system
* [Product details](urun-detayi.md) — version information, versions in the target, CVE, deployment status, publish history
* [Custom settings](ozel-ayarlar.md) — installation and deployment settings per product
* [Process conflict](process-cakismasi.md) — conflict with the user's open applications
* [CVE rule scope](cve-kurali-kapsami.md) — including a product in or excluding it from the CVE-based auto-publish rule
* [Closing old versions in WSUS](wsus-eski-surumler.md) — superseding and expiring
* [Custom applications](ozel-uygulamalar.md) — wizard for adding applications outside the catalog
* [Ring rollout](halkalar.md) — deploying a new version ring by ring: ring sets, product assignments, runs, advance conditions
* [Circuit breaker and stopping](devre-kesici.md) — breaker thresholds, unexpected spread, emergency stop and one-click exit, resume with approval
* [Maintenance window and installation time](bakim-penceresi-ve-kurulum-zamani.md) — the SCCM maintenance window and Easy2Patch's ring opening and installation windows: why there are both, who is affected when
