# Connection settings

[Türkçe](../../../docs/ayarlar/baglanti-ayarlari/README.md)

The **Settings › Connection Settings** group defines how Easy2Patch connects to the publish targets (SCCM, WSUS, Intune) and to the databases it uses for reports and inventory. There is no separate connection for the CVE assessment of installed versions; the catalog source connection is used.

| Page | What is connected | License |
|---|---|---|
| [Database](veritabani.md) | SCCM site database and WSUS database (SUSDB) | SCCM card: Advanced and higher; WSUS card: all valid licenses |
| [SCCM](sccm.md) | SMS Provider and SCCM helper | Advanced, Enterprise, Demo |
| [WSUS](wsus.md) | WSUS server and WSUS helper | All valid licenses |
| [Intune](intune.md) | Intune tenant through an Entra ID app registration | Enterprise, Demo |

The **Discover** button on the SCCM, WSUS and database pages tries to find the details from your environment automatically ([Automatic discovery](otomatik-kesif.md)).

## Where is the connection status shown?

* On the status card of the channel pages: **Connection healthy** / **Connection problem** and the **Test connection** button.
* On the connection strip at the top of the deployment settings pages.
* In the **Components** list on the **About** page (**Configured** / **Not configured**).

You do not need to configure the connection of a channel you do not use. If a publish or target operation is tried on a channel that is not configured, it is rejected with the message "… connection is not configured." ([Connection not configured](../../sorun-giderme/baglanti-yapilandirilmamis.md)).
