# Windows Event Log

[Türkçe](../../../docs/ayarlar/gunluk-ve-entegrasyonlar/windows-event-log.md)

The **Settings › Logging & Integrations › Windows Event Log** page configures writing Easy2Patch events to the Windows event log of the Easy2Patch server. SIEM collectors and monitoring tools can collect events from there.

![Windows Event Log settings and event list](../../../docs/.gitbook/assets/ayarlar-event-log.png)

## Settings

| Field | Default | Description |
|---|---|---|
| **Write to Windows Event Log** | On | When on, events routed to the Event Log in the event catalog are written to this server's Windows event log. |
| **Source** | Easy2Patch | The source name of the records; by default it is the **Easy2Patch** source in its own **Easy2Patch** log. Required. |
| **Minimum level** | Warning | Events at this level and above are written (Information < Warning < Error < Critical). |
| **Entry language** | English | The language of the records written to the Windows event log. Field names stay the same in every language. |

## Where do events appear?

Open Event Viewer (`eventvwr.msc`) and look at the **Applications and Services Logs › Easy2Patch** log. The source column shows **Easy2Patch**; the web application and the Easy2Patch service use the same source, and which component the event came from is written inside the event. The event ID is the id in the Easy2Patch event catalog ([Event catalog](../../kayitlar/olay-katalogu.md)); the event type (Information, Warning, Error) is given according to the level. The task category is not used (it shows "None").

The text of a record is written in this order: the event name, the event summary (not repeated if it is the same as the name; one sentence with the object name), the full sentence of the suggestion if the user needs to do something, the category · level · event number line (values in the **Entry language**) and the event's fields with their local labels (for example "Product (Title): …"). Field keys do not depend on the language. Fields whose name ends with **Utc** (for example **Last seal (UTC)**) are always written in UTC with `Z` at the end.

> [!NOTE]
> The **E2P** log left from earlier versions is not deleted; the events of those versions can still be read there. New events are written to the **Easy2Patch** log.

## Write a test event

The **Write test event** button writes a test record with number 2002 to the Windows event log. The test is independent of the **Write to Windows Event Log** switch, the **Minimum level** setting and the routing in the event catalog: it always tries to write and uses the current registration of the source.

The result stays in the **Last test result** box below the button:

| Box | Meaning |
|---|---|
| Green | The test record was written; the box shows its path in Event Viewer (for example Applications and Services Logs › Easy2Patch), the source and the event number. |
| Yellow | The test record was written, but not where expected: the source is registered to another log on this server (for example the old **E2P**) or is not registered at all, and the record was written to the **Windows Logs › Application** log. The box says why (for example "administrator rights are required to register") and where the record was written. |
| Red | The test record could not be written; the box says why. |

In the details of an event in the event catalog, **Send test event · Event Log** writes a test record with that event's number.

## Registration of the source

Registering a new event log source requires administrator rights:

* The setup program registers the **Easy2Patch** log and the **Easy2Patch** source.
* The Easy2Patch service checks the source at every start: if it is not registered, it registers it; if it is registered to another log (for example **E2P** or **Application**), it moves it to the **Easy2Patch** log. The old log and the events in it stay in place. After the source is moved, Windows may require the server to be restarted before records are written to the new log.
* The web application cannot register a source; if the source is not registered, it writes events to the **Windows Logs › Application** log and writes a warning once (4486). If the service cannot register the source, it writes warning 4490 with the name of the account the service runs as.

> [!NOTE]
> To register manually, in an administrator PowerShell: `New-EventLog -LogName Easy2Patch -Source Easy2Patch`. If the source is registered to another log, first run `Remove-EventLog -Source Easy2Patch` (removes only the source registration; the log and events stay). Do not run `Remove-EventLog -LogName E2P`: the old events are deleted.

## Which events are written?

At the bottom of the page, the **Event catalog** list is shown for this channel: each event has a **Write to Event Log** switch. **Enable all** / **Disable all** change all shown events; changes are saved with **Save routing (N)**. The arrow on an event's row opens the details showing its fields and a sample Event Log record ([Event catalog settings](olay-katalogu-ayarlari.md)).

For an event to be written to the Windows event log, its **Write to Event Log** routing must be on and its level must be the **Minimum level** or higher.

## Audit seal warning (4101)

The **Audit seal overdue** (4101) warning is written when audit records waiting to be sealed have not been sealed for more than twice the seal interval. No warning is written if there are no new records to seal. The warning is written once when the state starts and at most once an hour while it lasts; when sealing recovers, information event 2110 is written (Information events go to the Event Log only while **Minimum level** is Information). The warning contains the number of waiting records, the time of the oldest waiting record, the last seal time and the last error, if any. If the seal cannot be made, error event 6102 states the reason, the component and the account that tried to make the seal ([Integrity verification](../../kayitlar/butunluk-dogrulama.md)).
