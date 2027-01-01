# SCCM

[Türkçe](../../../docs/ayarlar/baglanti-ayarlari/sccm.md)

The **Settings › Connection Settings › SCCM** page defines how Easy2Patch connects to Configuration Manager. This page is shown with **Advanced**, **Enterprise** and **Demo** licenses.

![SCCM connection settings](../../../docs/.gitbook/assets/ayarlar-sccm.png)

## Fields

| Field | Default | Description |
|---|---|---|
| **SMS Provider server** | — | The server where the SMS Provider role is installed (usually the primary site server). **Discover** on the right of the field finds the site details from this server. Required. |
| **API address** | Automatic | The address of the helper web service that Easy2Patch calls for SCCM operations. The default address is made of the address you use to open Easy2Patch and the `/ConfigMgr` path (for example `https://e2p.company.local/ConfigMgr`). The **auto** or **edited** label is shown next to the field. Change it if the helper service is installed on another server; the **Reset to automatic** icon returns to the default, and the **Test address** icon checks whether the address can be reached ("API address reachable" / "API address not reachable"). |
| **Authentication type** | Integrated | **Integrated**: the Windows account that runs the Easy2Patch service is used. **Service account**: the account below is used. |
| **User** / **Password** | — | When **Service account** is selected, an account with the required permissions in SCCM (for example `CORP\svc-sccm`) and its password. The password is stored encrypted. |

When you type a value in the SMS Provider field and **API address** is empty, it is filled with the automatic address.

The **Test** button tries the SCCM connection, and **Save** stores the values.

## Required permissions

The account that performs the SCCM operations (the Easy2Patch service account with integrated authentication, otherwise the service account you entered) needs:

* A suitable security role in Configuration Manager (for example Full Administrator or an application management scope),
* Membership of the **SMS Admins** group on the SMS Provider server,
* Remote enable permission on the WMI `root\SMS` namespace and DCOM remote launch / activation permissions.

Ports 135/TCP and the dynamic RPC ports to the SMS Provider must be open on the network.

The **Configuration Manager console** must be installed on the Easy2Patch server: [SCCM console](../../sorun-giderme/sccm-wsus-yardimcisi.md#sccm-console).

## Why is there an API address?

SCCM and WSUS operations are performed through a helper application (`/ConfigMgr` and `/WSUS`) that runs under the Easy2Patch site. In a standard installation this application is on the same site as Easy2Patch; for this reason the address is created automatically and you do not need to change it. If the helper service returns an HTTP 500 error, see the [SCCM/WSUS helper and API address](../../sorun-giderme/sccm-wsus-yardimcisi.md) page.

## Related pages

* Application deployment defaults: [Application](../dagitim-ayarlari/uygulama.md)
* SCCM database (reports and inventory): [Database](veritabani.md)
