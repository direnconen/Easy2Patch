# Settings

[Türkçe](../../docs/ayarlar/README.md)

The **Settings** menu collects the whole Easy2Patch configuration in groups. On the main page that opens when you click the **Settings** heading, each group is listed as cards under a heading; each card shows a short description of the page and, if needed, the license it requires. Only pages that your role can access and that your license covers are visible.

![Settings main page](../../docs/.gitbook/assets/ayarlar.png)

| Group | Pages |
|---|---|
| [General Settings](genel-ayarlar/README.md) | [General](genel-ayarlar/genel.md) · [Identity (LDAP / Entra ID)](genel-ayarlar/kimlik.md) · [Proxy](genel-ayarlar/proxy.md) · [Maintenance](genel-ayarlar/bakim.md) · [Login (Captcha / 2FA)](genel-ayarlar/giris-ve-2fa.md) |
| [Deployment Settings](dagitim-ayarlari/README.md) | [Process Conflict](dagitim-ayarlari/process-cakismasi.md) · [Update](dagitim-ayarlari/guncelleme.md) · [Application](dagitim-ayarlari/uygulama.md) · [Intune](dagitim-ayarlari/intune.md) · [CVE-based automatic publishing](dagitim-ayarlari/cve-tabanli-otomatik-yayin.md) |
| [Connection Settings](baglanti-ayarlari/README.md) | [Database](baglanti-ayarlari/veritabani.md) · [SCCM](baglanti-ayarlari/sccm.md) · [WSUS](baglanti-ayarlari/wsus.md) · [Intune](baglanti-ayarlari/intune.md) · [Automatic discovery](baglanti-ayarlari/otomatik-kesif.md) |
| [Management](yonetim/README.md) | [Roles](yonetim/roller.md) · [Users and 2FA](yonetim/kullanicilar-ve-2fa.md) · [Certificate](yonetim/sertifika.md) · [WSUS SSL](yonetim/wsus-ssl.md) |
| [Alerts](uyarilar/README.md) | [Notification Channels](uyarilar/bildirim-kanallari.md) · [Microsoft 365 and Teams settings](uyarilar/microsoft-365-ve-teams.md) · [Alert Rules](uyarilar/uyari-kurallari.md) |
| [Scheduling](zamanlama.md) | Plans of the four channels, scheduled jobs and the Easy2Patch service |
| [Logging and Integrations](gunluk-ve-entegrasyonlar/README.md) | [Log settings](gunluk-ve-entegrasyonlar/gunluk-ayarlari.md) · [Windows Event Log](gunluk-ve-entegrasyonlar/windows-event-log.md) · [SIEM / Syslog](gunluk-ve-entegrasyonlar/siem-syslog.md) · [Event catalog](gunluk-ve-entegrasyonlar/olay-katalogu-ayarlari.md) |

To export all settings to a file, move them to another server, or import Easy2Patch 3 settings, see [Exporting and importing settings](ayarlari-disa-ice-aktarma.md).

## Common behavior on settings pages

* The **?** icon next to each field explains the effect, limits and default of the field.
* **Save** is enabled only after you make a change. Invalid fields are marked in red and cannot be saved until you correct them.
* The **Test** button on connection and integration pages tries the values without saving them.
* Passwords, secret keys and webhook addresses are stored encrypted on the server and shown masked on screen; they are kept as long as you do not change them.
* Every settings change is written with its previous and new values to the **Logs › Activity** tab (sensitive values are masked).
* The banner at the top of the deployment settings pages shows the state of the connection to the related target system (for example "Connection succeeded · SCCM · PS1 · CM01") and contains a **Connection settings** link.
