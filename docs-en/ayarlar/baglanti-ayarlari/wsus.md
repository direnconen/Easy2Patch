# WSUS

[Türkçe](../../../docs/ayarlar/baglanti-ayarlari/wsus.md)

The **Settings › Connection Settings › WSUS** page defines the WSUS server to which Easy2Patch publishes updates. In an SCCM environment this server is the WSUS server that holds the software update point (SUP) role.

![WSUS connection settings](../../../docs/.gitbook/assets/ayarlar-wsus.png)

## Fields

| Field | Default | Limits | Description |
|---|---|---|---|
| **Server** | — | At most 253 characters | The name or IP address of the WSUS server (for example `wsus01.company.local`, `10.0.0.5`, `WSUS01`). Updates are published to this server. You cannot type an address prefix such as `http://`, a port such as `:8531`, a space or an underscore (`_`); an invalid IP address such as `999.999.1.1` is not accepted, the invalid value is reported under the field, **Save** stays disabled and the **Test** request is rejected. Use the **Server Port** field for the port. **Discover** on the right of the field tries to find the WSUS details. Required. |
| **API address** | Automatic | — | The address of the helper web service that Easy2Patch calls for WSUS operations. The default address is made of the address you use to open Easy2Patch and the `/ConfigMgr` path (for example `https://e2p.company.local/ConfigMgr`); SCCM and WSUS use the same helper. The **auto** / **edited** label and the **Reset to automatic** and **Test address** icons are the same as on the SCCM page. |
| **Server Port** | 8531 | 1–65535 | The WSUS administration port: usually 8531 with SSL and 8530 without SSL. When the **Use SSL** box changes, the port is updated to match. |
| **Local publishing max CAB size (MB)** | 384 MB | 128–2047 | The largest size of the package (CAB) file created in local publishing. Larger installation files cannot be published; the upper limit comes from the 2 GB limit of the CAB format. When you save, the value is also applied to the WSUS server. |
| **Use SSL** | On | — | When on, the connection to the WSUS server is encrypted (HTTPS). SSL must be configured on the WSUS server. |
| **Standalone WSUS** | Off | — | Turn it on if you use WSUS on its own, without SCCM; the SCCM pages are removed from the menu. While it is on, installation inventory is not used: [CVE-based automatic publishing](../dagitim-ayarlari/cve-tabanli-otomatik-yayin.md#no-inventory) stays inactive and the SCCM application channel box is not shown (the saved setting is not deleted). The session details are refreshed when you save. |

The **Test** button tries the WSUS connection, and **Save** stores the values.

> [!NOTE]
> If a product with a large installation file cannot be published because of the "CAB size", increase the **Local publishing max CAB size (MB)** value. If the value cannot be applied to the WSUS server, the warning "Settings were saved, but the maximum local publishing CAB size could not be applied to the WSUS server" is shown.

## Required permissions and prerequisites

* The account that performs the WSUS operations must be a member of the **WSUS Administrators** group on the WSUS server.
* If the Easy2Patch server is not the WSUS server, the **WSUS management API** (UpdateServices-API) feature must be installed on the Easy2Patch server.
* For local publishing, the WSUS server must have a signing certificate and the certificate must be distributed to the clients ([Certificate](../yonetim/sertifika.md)).
* The WSUS port (8530 / 8531) must be reachable on the network.
* WSUS must have been synchronized at least once with Microsoft Update (a downstream server with its upstream WSUS). The x64 and x86 packages carry Microsoft's **CPU Architecture: X64 Based** / **X86 Based** detectoids as prerequisites; these detectoids arrive in WSUS only through synchronization. If they are missing, WSUS rejects the package ([Publishing fails](../../sorun-giderme/yayin-basarisiz.md)).
* Before publishing, whether the prerequisites exist in WSUS is checked by reading the WSUS database (SUSDB) in read-only mode; the WSUS database connection must be defined for this. If the database cannot be read, the check is skipped and publishing is tried as usual.

## Related pages

* Synchronization and cleanup after publishing: [Update](../dagitim-ayarlari/guncelleme.md)
* WSUS database (required / installed / failed counts and reports): [Database](veritabani.md)
* Helper service errors: [SCCM/WSUS helper and API address](../../sorun-giderme/sccm-wsus-yardimcisi.md)
