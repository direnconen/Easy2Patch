# Connection not configured

[Türkçe](../../docs/sorun-giderme/baglanti-yapilandirilmamis.md)

## Symptom

* On a channel page, a yellow **Connection not defined** box appears above the product list: "This information cannot be shown because no SCCM connection is defined. Once you define the SCCM connection, the list appears here." (the same message with the name of the target for WSUS and Intune). The status card shows a red **Connection problem** label for the target system.
* In the **Maintenance** window (objects on the target), the same **Connection not defined** box appears instead of the object list.
* On the **Reports** page, below the report catalog, the message "SCCM reports are listed once the SCCM database connection is defined." (in the same form for WSUS) appears; when you open a report, a box such as "This information cannot be shown because no WSUS database connection is defined." appears below the filters.
* At the top of the **Deployment Settings** pages, a **Connection not defined · SCCM** (or WSUS, Intune) strip appears; collection, distribution point or Entra ID group pickers show the same warning instead of a list.
* On the **About** page, the **SCCM connection**, **WSUS connection** or **Intune** component is in the **Not configured** state.
* When you try to publish, resend, expire or remove, the operation is rejected with the message "The connection to the target system is not defined; the operation was not started. Define the connection settings first."
* An **Applications (SCCM)** publish (manual or scheduled, including a **Deploy** that runs the publish step) does not start when the **SCCM database** connection is not defined, even if the SCCM connection is defined: the product rows show the message "The SCCM database connection is not configured. Define it under Settings → Connection Settings → Database.", and event **3109** appears in **Logs**. Without this connection, the content package of the created application cannot be found and the duplicate application protections do not work. The Updates (WSUS) and Intune channels are not affected; a **Deploy only** operation does start.

![Maintenance window of the Applications (SCCM) page when the SCCM connection is not defined](../../docs/.gitbook/assets/yazilim-bakim.png)

## Cause

The connection information for the target system of the channel (SCCM, WSUS or Intune) or for the report database has not been entered or is incomplete. Easy2Patch never sends a request to a target that is not defined; screens open without errors and report the missing connection with the boxes above, and only actions you start are rejected.

The **Open connection settings** link in the boxes takes you to the correct connection page. This link is visible only to roles that have permission to see the related connection page.

## Solution

1. If you use the channel, fill in the related connection page:
   * **Applications (SCCM)** → **Settings › Connection Settings › SCCM** ([SCCM](../ayarlar/baglanti-ayarlari/sccm.md))
   * **Updates (WSUS)** → **Settings › Connection Settings › WSUS** ([WSUS](../ayarlar/baglanti-ayarlari/wsus.md)). The message "The WSUS connection is incomplete: enter the server and the API address." means that the server name or the API address is empty.
   * **Intune Applications / Updates** → **Settings › Connection Settings › Intune** ([Intune](../ayarlar/baglanti-ayarlari/intune.md))
   * **Reports** → **Settings › Connection Settings › Database** ([Database](../ayarlar/baglanti-ayarlari/veritabani.md))
   * **Applications (SCCM) publishing** → in addition to the SCCM connection, the **SCCM database** card on the **Settings › Connection Settings › Database** page ([Database](../ayarlar/baglanti-ayarlari/veritabani.md))
2. Try the connection with **Test** and click **Save**.
3. Go back to the channel page and click **Test connection**; **Connection healthy** should appear.

The **Related settings** menu on the channel page and the **Connection settings** link in the strip at the top of the deployment settings pages take you directly to the correct page.

## If you do not use the channel

You do not need to configure the connection of a channel you do not use; the **Connection not defined** and "Not configured" states are not errors. For example, if you use only WSUS, you can turn on the **Standalone WSUS** option on the **Settings › Connection Settings › WSUS** page to remove the SCCM pages from the menu. Channels that your license does not cover are not shown anyway ([License types](../baslarken/lisans-turleri.md)).

## Connection configured but not working

If the information is entered but the test fails:

| Target | Check |
|---|---|
| SCCM | SMS Provider name, the account's SMS Admins membership and WMI / DCOM permissions, ports 135/TCP and RPC; the helper service ([SCCM/WSUS helper](sccm-wsus-yardimcisi.md)). |
| WSUS | Server name, port and SSL choice (8530 / 8531), the account's WSUS Administrators membership, installation of the WSUS management API; the helper service. |
| Intune | Tenant ID, Client ID, the **value** and expiry of the client secret, the permissions of the app registration and administrator consent, proxy. |
| Database | Server / instance name, database name, read permission of the account, SQL certificate. |

With the ready-made alert rules "Target system unreachable", "SCCM/WSUS connection failed", "Database connection failed" and "Intune sign-in failed" you are notified of these problems automatically ([Alert rules](../ayarlar/uyarilar/uyari-kurallari.md)).
