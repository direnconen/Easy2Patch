# General Settings

[Türkçe](../../../docs/ayarlar/genel-ayarlar/README.md)

The **Settings › General Settings** group contains the basic operating settings of Easy2Patch.

| Page | What you set |
|---|---|
| [General](genel.md) | Download drive, download and publish timeouts, trusted SSL; disk usage panel; exporting and importing settings |
| [Identity (LDAP / Entra ID)](kimlik.md) | Active Directory domain and Entra ID registration |
| [Proxy](proxy.md) | Proxy server for access to external addresses |
| [Maintenance](bakim.md) | Removing publish locks, clearing cache and temporary directory, database schema check |
| [Login (Captcha / 2FA)](giris-ve-2fa.md) | Two-factor authentication, captcha, account lockout, session durations and the built-in local account |

The Administrator can change General Settings pages; Application Manager, Update Manager, Intune Manager and Read-Only can view them. **Root** sees and changes only the **Identity**, **Proxy** and **Login** pages; **General** and **Maintenance** are closed to Root ([Root account](../../arayuz/roller-ve-gorunurluk.md#root-account)). Besides the administrator roles, channel manager roles can also run **Maintenance** operations.
