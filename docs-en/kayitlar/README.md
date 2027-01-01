# Logs and audit

[Türkçe](../../docs/kayitlar/README.md)

The **Logs** page keeps a record of every action, publish, sign-in and error in Easy2Patch. Records are append-only; they cannot be deleted or changed. Audit records are chained to each other and sealed regularly with a trusted time stamp, so any later change is caught by verification.

The page has an **integrity strip** at the top and six tabs below it. Each tab shows the number of records next to it. The tab and filters you select are written to the page address; you can share the address to send the same view to a colleague.

| Tab | Content | Page |
|---|---|---|
| **Activity** | All actions by users and the system (view, change, publish, login, error, job) | [Activity and record details](etkinlik.md) |
| **Publish** | Publish tickets, the products in a ticket and deployments | [Publish records](yayin-kayitlari.md) |
| **Logins** | Successful and failed sign-in attempts | [Logins and errors](girisler-ve-hatalar.md) |
| **Errors** | Application errors and stack traces | [Logins and errors](girisler-ve-hatalar.md) |
| **Jobs** | Scheduled jobs of the Easy2Patch service and their run history | [Jobs](gorevler.md) |
| **Live stream** | Real-time stream of events | [Live stream](canli-akis.md) |

Integrity verification and signed export are described on the [Integrity verification and signed export](butunluk-dogrulama.md) page; event IDs and categories are described on the [Event catalog](olay-katalogu.md) page.

## Who can see it?

The **Logs** page is open to the **Administrator** and **Read-Only** roles; Root does not see the logs. Signed export is available only to the **Administrator** role. On installations whose license has expired or is not active, the page is closed.

## Where else are records written?

In addition to the records in the interface, events can also be written to these channels:

* **Log files** (CMTrace, plain text or JSON) — the log folder on the server ([Log settings](../ayarlar/gunluk-ve-entegrasyonlar/gunluk-ayarlari.md)),
* **Windows event log** — the "Easy2Patch" log ([Windows Event Log](../ayarlar/gunluk-ve-entegrasyonlar/windows-event-log.md)),
* **SIEM / Syslog** — CEF, LEEF, JSON or RFC 5424 ([SIEM / Syslog](../ayarlar/gunluk-ve-entegrasyonlar/siem-syslog.md)),
* **Alert rules** — e-mail and Teams notifications ([Alert rules](../ayarlar/uyarilar/uyari-kurallari.md)).

Records in the interface are always shown in your interface language; the language of the text written to files and channels is set separately for each channel.
