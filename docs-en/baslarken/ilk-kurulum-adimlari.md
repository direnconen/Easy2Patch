# First setup steps

[Türkçe](../../docs/baslarken/ilk-kurulum-adimlari.md)

To get Easy2Patch ready for the first publish after installation, follow the order below. The details of each step are on the related settings page.

The IIS site, database, Active Directory connection, `root` password and administrators must have been set up with the [setup wizard](../kurulum/kurulum-sihirbazi.md). The domain and administrators you entered in the wizard are already filled in at step 2 below.

> [!NOTE]
> The **Test** button on the settings pages tries the values you entered without saving them. Test a connection first, and click **Save** if it succeeds.

## 1. Activate the license

On the **License** page, click **Activate license** with the e-mail address and password of your Easy2Patch license account. If you have no account, register with the **Register now** link; for a trial you can request a demo license. The channels and catalog sync do not work until the license is activated.

* Details: [License activation](../lisans/etkinlestirme.md), [Registration, e-mail verification and demo](../lisans/kayit-ve-demo.md)
* If the server reaches the internet through a proxy, fill in the **Settings › General Settings › Proxy** page first ([Proxy](../ayarlar/genel-ayarlar/proxy.md)).

## 2. Set up identity and roles

1. Add your Active Directory domain and/or Entra ID registration on the **Settings › General Settings › Identity (LDAP / Entra ID)** page ([Identity](../ayarlar/genel-ayarlar/kimlik.md)).
2. Add administrators and operators to the appropriate roles on the **Settings › Management › Roles** page ([Roles](../ayarlar/yonetim/roller.md)).
3. If you want, turn on two-step verification and captcha on the **Settings › General Settings › Login (Captcha / 2FA)** page ([Sign-in and 2FA](../ayarlar/genel-ayarlar/giris-ve-2fa.md)).

## 3. Define the connections

Enter the connections for the channels you use. The **Discover** button on the SCCM and WSUS pages tries to find the server and database details for you ([Automatic discovery](../ayarlar/baglanti-ayarlari/otomatik-kesif.md)).

| Channel | Page |
|---|---|
| Applications (SCCM) | **Settings › Connection Settings › SCCM** and **Database** (SCCM database) |
| Updates (WSUS) | **Settings › Connection Settings › WSUS** and **Database** (WSUS database) |
| Intune Applications / Intune Updates | **Settings › Connection Settings › Intune** |

The **API address** field on the SCCM and WSUS pages is created automatically from the address you use to open Easy2Patch; you do not need to change it if the helper service is on the same server ([SCCM](../ayarlar/baglanti-ayarlari/sccm.md), [WSUS](../ayarlar/baglanti-ayarlari/wsus.md)).

## 4. Prepare the signing certificate

On the **Settings › Management › Certificate** page, choose or create the code signing certificate that will sign the publish packages. If you use WSUS, set the local publishing signing certificate of the WSUS server on the same page, and distribute the certificate by Group Policy to the **Trusted Root** and **Trusted Publishers** stores of the clients. If the clients do not trust the signature, they do not install the updates ([Certificate](../ayarlar/yonetim/sertifika.md)).

## 5. Set the deployment defaults

| Page | What is set |
|---|---|
| **Settings › Deployment Settings › Application** | SCCM content share, distribution points, automatic deployment and target collections ([Application](../ayarlar/dagitim-ayarlari/uygulama.md)) |
| **Settings › Deployment Settings › Update** | Synchronization and cleanup steps after a WSUS publish ([Update](../ayarlar/dagitim-ayarlari/guncelleme.md)) |
| **Settings › Deployment Settings › Intune** | Automatic assignment, Entra ID groups, assignment purpose ([Intune](../ayarlar/dagitim-ayarlari/intune.md)) |
| **Settings › Deployment Settings › Process Conflict** | What to do if the application to be updated is open ([Process conflict](../ayarlar/dagitim-ayarlari/process-cakismasi.md)) |

## 6. Confirm that the catalog is synchronized

The Easy2Patch service synchronizes the catalog every hour. You see the time of the last sync in the **Catalog status** section of the **About** page. If you do not want to wait, click **Sync now** or the **Sync catalog now** button on the **Settings › Schedule** page ([About](../arayuz/hakkinda.md)).

## 7. Try the first publish

1. Open a channel under **Software Management** (for example **Updates (WSUS)**).
2. On the status card, check that the connection is **Connection healthy**.
3. Choose a small test product, click **Publish now** from the **⋯** menu on its row, and confirm with **Send now**.
4. Follow the progress in the publish window; when it finishes, the status of the row is **Published**.
5. Check in the target system (SCCM console, WSUS console or Intune admin center) that the object was created.

Details: [Publish now](../yazilim-yonetimi/simdi-yayinla.md).

## 8. Turn on automation

* Set the scheduled plan of each channel on the **Settings › Schedule** page or from the plan strip on the channel page, and turn on the **Auto publishing** switch ([Scheduled plan](../yazilim-yonetimi/zamanlanmis-plan.md)).
* To be informed about publish errors, add an e-mail server or a Teams webhook on the **Settings › Alerts › Notification Channels** page, then add rules such as "Publish failed" from the **Rule library** on the **Alert rules** page ([Notification channels](../ayarlar/uyarilar/bildirim-kanallari.md), [Alert rules](../ayarlar/uyarilar/uyari-kurallari.md)).
* To send events to your SIEM system or the Windows Event Log, use the **Settings › Logging & Integrations** pages ([Logging and integrations](../ayarlar/gunluk-ve-entegrasyonlar/README.md)).
* To back up your settings, use the **Export settings** button on the **Settings › General Settings › General** page ([Exporting / importing settings](../ayarlar/ayarlari-disa-ice-aktarma.md)).
