# Alerts

[Türkçe](../../../docs/ayarlar/uyarilar/README.md)

The **Settings › Alerts** group makes sure that the right people are informed by e-mail or Teams when something important happens in Easy2Patch.

| Page | What you do there |
|---|---|
| [Notification Channels](bildirim-kanallari.md) | E-mail servers and sending methods, Teams webhooks, recipient lists, test and delivery history |
| [Microsoft 365 and Teams settings](microsoft-365-ve-teams.md) | App registration for Microsoft Graph and SMTP, mailbox settings, Teams workflow URL |
| [Alert rules](uyari-kurallari.md) | Which event is reported to whom, through which channel and when |

First define at least one e-mail server or Teams webhook and one recipient list on the **Notification Channels** page; then create a rule on the **Alert rules** page. If you use Microsoft 365, use the **Microsoft 365 – Microsoft Graph (recommended)** delivery method for e-mail and workflow URLs for Teams ([Microsoft 365 and Teams settings](microsoft-365-ve-teams.md)). If notifications do not arrive, see [Notifications cannot be sent](../../sorun-giderme/bildirim-gonderilemiyor.md). The same channels and recipient lists are also used by scheduled reports ([Scheduled reports](../../raporlar/zamanlanmis-raporlar.md)).

Administrator can change these pages, Read-Only can view them. Root does not see these pages.
