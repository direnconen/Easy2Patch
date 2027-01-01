# Reports

[Türkçe](../../docs/raporlar/README.md)

The **Reports** menu offers ready-made reports built from your SCCM and WSUS databases and from the Easy2Patch catalog: executive summaries, compliance, operations, inventory and third-party update reports. The reports are interactive: you can drill down by clicking a number or a chart, change the filters and run the report again, export the result, or schedule it to be sent regularly by e-mail and Teams.

| Page | Content |
|---|---|
| [Report catalog and scenarios](rapor-katalogu.md) | Catalog page, task scenarios, report groups and report list |
| [Natural language search](dogal-dil-arama.md) | Finding reports with a sentence, refinement, feedback and search lexicon |
| [Viewing reports](rapor-goruntuleme.md) | Filters, saved filters, charts, tables, moving from report to report |
| [Exporting and printing](disa-aktarma.md) | PDF, Excel, CSV and other formats; printing |
| [Scheduled reports](zamanlanmis-raporlar.md) | Sending reports regularly by e-mail and Teams |
| [Common definitions](ortak-tanimlar.md) | Superseded, unknown state, restart, active computer and default date definitions |

## Prerequisites

* The reports are read from the SCCM and WSUS databases. The relevant database must be defined and reachable on the **Settings › Connection Settings › Database** page ([Database](../ayarlar/baglanti-ayarlari/veritabani.md)).
* Viewing and running reports requires the **Report Operator**, **Read-Only** or **Administrator** role; creating a scheduled report requires **Report Operator** or **Administrator** ([Roles and visibility](../arayuz/roller-ve-gorunurluk.md)).
* Reports of sources that your license does not include are not listed.
