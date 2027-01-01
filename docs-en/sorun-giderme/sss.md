# Frequently asked questions

[Türkçe](../../docs/sorun-giderme/sss.md)

## Publishing and plans

**Does adding a product to the plan publish it immediately?**
No. **Add to scheduled plan** only puts the product into the plan of the channel; the product is published at the next scheduled run. To send it immediately, use **Publish now** ([Scheduled plan](../yazilim-yonetimi/zamanlanmis-plan.md), [Publish now](../yazilim-yonetimi/simdi-yayinla.md)).

**Does a manual publish change the plan?**
No. **Publish now** is a one-time action; the plan stays as it is and the result is marked "manual" on the row.

**Does removing a product from the plan delete the object on the target?**
No. The product is only left out of later scheduled runs. To remove the object on the target, use the removal actions in the **Object on target** group.

**Can I publish the same product on more than one channel?**
Yes. Each channel is independent: a product can be in both the **Applications (SCCM)** and the **Updates (WSUS)** plan. The **Process conflict** custom setting of the product applies on all channels; the **General** section of the installation custom settings is shared by SCCM and Intune.

**Can I publish on another channel while a publish is running on one channel?**
Yes. The lock is per channel; other channels are not affected ([Publish window and lock](../yazilim-yonetimi/yayin-penceresi-ve-kilit.md)).

**Do I also need to approve the updates published to WSUS?**
Yes. The **Updates (WSUS)** channel publishes the update to WSUS; approval and deployment are done in WSUS or SCCM (software update groups, automatic deployment rules) with the patch process of your organization.

**Does Easy2Patch install separate software on clients?**
No. Easy2Patch uses your existing SCCM, WSUS and Intune infrastructure; updates reach clients through the clients of these systems. The process conflict check comes inside the published package.

## Numbers and data

**Why do installed device counts not change immediately?**
Inventory and product statistics are refreshed by the Easy2Patch service, by default every three hours. After a deployment it also takes time for clients to send their inventory ([Tasks](../kayitlar/gorevler.md)).

**What does "—" in the list mean?**
There is no inventory data for that number: the related database connection is not defined, the inventory has not been collected yet or the product is not found on any device.

**Why are some catalog products not in the list?**
With a Free license only the free catalog products are listed. Also, if a catalog product has no package for that channel, the product is not listed on that channel.

**What do "Not in catalog" installations on the dashboard mean?**
They are software found in the inventory that has no counterpart in the catalog; they are not included in the patch compliance rate. To manage them, you can add them as custom applications ([Custom applications](../yazilim-yonetimi/ozel-uygulamalar.md)).

## License

**What can I do with a Free license?**
You can use only the **Updates (WSUS)** channel, with the free products in the catalog ([License types](../baslarken/lisans-turleri.md)).

**What happens if my license ends?**
Easy2Patch does not run any channel and the catalog is not synced; it does not fall back to the Free license features either. Only the pages needed to renew the license stay open. Objects published to the target systems earlier stay in place.

**Why is the license tied to this server?**
The license is bound to the machine ID of the Easy2Patch server. If you are going to replace the server, contact the support team with the machine ID.

## Setup and migration

**How do I move my settings to a new server?**
Use **Export settings** on the old server (including secrets, with a password) and **Import settings** on the new server. If you move the database, there is no need to transfer settings ([Exporting / importing settings](../ayarlar/ayarlari-disa-ice-aktarma.md)).

**Can I use my Easy2Patch 3 settings?**
Yes; you can apply an Easy2Patch 3 settings file with **Import settings**.

**Is my data deleted in an upgrade?**
No. Upgrades only add, and take a backup of the database before the change ([Creating and upgrading the database](../kurulum/veritabani.md)).

## Security and privacy

**What information does Easy2Patch share with external services?**

* **Catalog sync:** the catalog is downloaded.
* **Installed version evaluation** (if on): only the product ID and installed version are sent; device names are not sent.
* **License operations:** your license account, machine ID and registration information are sent to the license service.
* **Send feedback:** only the message you write and the product information are sent.
* Installation files are downloaded from the vendors' addresses.

**Is an external service used for captcha?**
No. The captcha code is generated and verified on the Easy2Patch server.

**Can records be deleted?**
No. Audit records are only appended; they are chained and sealed ([Integrity verification](../kayitlar/butunluk-dogrulama.md)).

## Interface

**How do I change the interface language?**
With the **TR · EN · DE** selector in the top bar. The choice is remembered in your browser ([Theme, language and notifications](../arayuz/tema-dil-bildirimler.md)).

**According to which time zone are plan times?**
Channel plans follow the time zone of the server; the last and next run times are shown in your time. In scheduled reports, the time is entered in the time zone of the person who creates the plan.

**After an upgrade, a page does not open or the "The page could not be loaded" screen appears. What should I do?**
A browser tab opened before the upgrade can request page files that no longer exist in the new version. In this case Easy2Patch reloads the page once by itself and opens it with the new version; most of the time you do not notice. If the page still cannot be opened within a minute, the **The page could not be loaded** screen appears: try again with the **Reload** button or open the start page with **Back to start page**. If the problem persists, clear the browser cache. In an unexpected interface error the **Something went wrong** screen appears; reload the page and, if the problem persists, report it to the support team (support@easy2patch.com). If a window opened over an open page (for example **Send**) or the selected interface language cannot be loaded, the page does not reload by itself (so that the information you filled in is not lost); use the **Reload** button in the **Part of the page could not be loaded** warning. These situations are written to the server event log (event 4424 / 4425; at most once an hour for the same user and page; only the page address, error type, version and the first line of the error message; address queries, e-mail addresses and IDs are masked, page data is not sent), see the [Event catalog](../kayitlar/olay-katalogu.md).
