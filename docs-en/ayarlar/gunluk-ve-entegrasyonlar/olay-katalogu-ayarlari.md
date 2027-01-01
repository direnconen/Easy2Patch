# Event catalog

[Türkçe](../../../docs/ayarlar/gunluk-ve-entegrasyonlar/olay-katalogu-ayarlari.md)

The **Settings › Logging & Integrations › Event catalog** page lists all events that can be sent to the Windows Event Log and to a SIEM, and lets you decide which channel each event is sent to. Id ranges: **Information 1001–3000 · Warning 3001–5000 · Error 5001–7000 · Critical 7001–9000**. For the full list of events and the category blocks, see [Event catalog](../../kayitlar/olay-katalogu.md).

![Event catalog page](../../../docs/.gitbook/assets/ayarlar-olay-katalogu.png)

## List

The tools at the top: **Search events…** (searches in id, name or field name), the level picker (**All**, **Information**, **Warning**, **Error**, **Critical**) and the **Category** filter. Next to them, the number of shown and total events is written.

| Column | Meaning |
|---|---|
| **Event ID** | The fixed id of the event. |
| **Level** | **Information**, **Warning**, **Error** or **Critical**. |
| **Category** | Catalog, Publish, Deployment, Schedule, Connection, Settings, Identity and session, License, CVE, Maintenance, Audit integrity … |
| **Event** | Name and description of the event. |
| **Fields** | The fields the event carries (for example `Channel`, `Ticket`, `SoftwareId`, `Error`). |
| **Send to SIEM** | Whether the event is sent to the Syslog / SIEM channel. |
| **Write to Event Log** | Whether the event is written to the Windows Event Log. |
| **Alert rule** | Whether the event takes part in level and category based alert rules and in-app notifications. |

After you change the switches, click the **Save routing (N)** button; N is the number of changed events. The message "Routing saved" appears.

## Event details

The arrow at the end of a row opens the **Event details** window:

* the event's name, level, category and description,
* channel switches,
* **Payload fields**,
* **Event Log format** — a sample XML of how the event appears in the Windows event log,
* **Syslog (CEF) format** — a sample message of how the event goes to a SIEM in CEF format,
* the **Send test event · Syslog** and **Send test event · Event Log** buttons.

## Routing rules

* For an event to go to a SIEM: sending must be on and a server set on the **SIEM / Syslog** page, the event's **Send to SIEM** switch must be on, and its level must be the **Minimum level** on that page or higher.
* For the Windows Event Log, the same rule applies with the settings on the **Windows Event Log** page.
* Warning and higher events with the **Alert rule** switch on also appear in the in-app notification bell; alert rules with level and category triggers evaluate only these events. Rules that target a specific event are independent of this switch.

The same list is also shown at the bottom of the **Windows Event Log** and **SIEM / Syslog** pages with only that channel's column.
