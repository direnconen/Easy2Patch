# SIEM / Syslog

[Türkçe](../../../docs/ayarlar/gunluk-ve-entegrasyonlar/siem-syslog.md)

The **Settings › Logging & Integrations › SIEM / Syslog** page sends Easy2Patch events over Syslog to your SIEM system (for example a security monitoring platform or a Syslog collector).

![SIEM / Syslog settings](../../../docs/.gitbook/assets/ayarlar-syslog.png)

## Settings

| Field | Default | Description |
|---|---|---|
| **Send to SIEM** | Off | When on, events routed to Syslog in the event catalog are sent to the server below. |
| **Server** | — | The name or IP address of the SIEM or Syslog collector (for example `siem01.company.local`, `10.0.0.9`); required when sending is on, at most 253 characters. An address prefix such as `http://`, a port such as `:514`, spaces and underscores (`_`) cannot be written; an invalid IP address such as `999.999.1.1` is not accepted. An invalid value is reported below the field, **Save** stays disabled and the **Send test message** request is rejected; use the **Port** field for the port. |
| **Port** | 514 | The port the collector listens on; usually 514 for Syslog, 6514 with TLS. |
| **Protocol** | UDP | **UDP** is fast but does not guarantee delivery; **TCP** guarantees delivery; **TLS** encrypts the connection (the collector's certificate must be trusted on the Easy2Patch server). |
| **Format** | CEF | **CEF** and **LEEF** are common SIEM formats; **JSON** is structured data; **RFC 5424** is the standard Syslog format. Choose the format your collector expects. |
| **Minimum level** | Warning | Events at this level and above are sent (Information < Warning < Error < Critical). |
| **Facility** | user (1) | The facility value added to messages (0–23); used to separate events on the collector side. Keep the default unless you have a specific requirement. |
| **Message language** | English | The language of the messages sent to the SIEM (event names and texts). Field names are the same in every language; collector rules do not break. |
| **Field layout** | v2: fixed fields | **v2** writes the same information to the same field in every event (action, result, reason, target server, correlation id) and writes text instead of internal codes. **v1** keeps the previous layout; it is the compatibility option for collectors whose parsers have not been moved yet. Details: [SIEM fields (v1 / v2)](siem-alanlari.md). |
| **Repeat suppression (min)** | 15 | The same event for the same object and reason is sent once within this many minutes; the repeat count goes with the next message. **0** turns suppression off; critical events and audit copies are never suppressed. |

The **Send test message** button sends the collector a test message in the same format and language as real events; it is independent of the **Send to SIEM** switch and the **Minimum level** setting. The result stays in the **Last test result** box below the button: target (server:port), protocol, format and duration. There is no delivery acknowledgment with **UDP**; "sent" says that the message has left, so look for it in the collector. If the connection cannot be made with **TCP** or **TLS**, the box says why.

## Message content

Each message carries a sentence that is understandable on its own: **event — object — result — (if needed) what to do**. The message contains no technical identifier (GUID); objects such as product, job, report and server are named. The "what to do" sentence is written only when the user needs to do something. Besides the sentence, these go in fixed fields:

* event id (the id in the Easy2Patch event catalog; for example 5102),
* event name, level and category,
* time, action (`act`) and result (`outcome`),
* reason, target server, correlation id, product, channel, target object, step, suggestion and error detail,
* permanent codes (`e2pCause`, `e2pSuggestion`, `e2pStep` …) and the event's remaining fields.

The full field dictionary and the v1 → v2 change list: [SIEM fields (v1 / v2)](siem-alanlari.md).

When you open an event's details on the **Event catalog** page, you can see a sample message of that event in CEF format and the fields it carries ([Event catalog settings](olay-katalogu-ayarlari.md)). Sensitive values are always masked in SIEM messages.

## Which events are sent?

In the **Event catalog** list at the bottom of the page, each event has a **Send to SIEM** switch. **Enable all** / **Disable all** change the shown events in bulk; save the changes with **Save routing (N)**. For an event to be sent, its routing must be on and its level must be the **Minimum level** or higher.

> [!NOTE]
> If messages cannot be sent, an event is written to the records. You can learn about this with the "SIEM delivery failed" ready alert rule ([Alert rules](../uyarilar/uyari-kurallari.md)).

## Recommendations

* Use **TCP** or **TLS** in production; UDP can lose messages under network load.
* When writing a parser / rule for Easy2Patch in your SIEM, base it on event ids; ids do not change between versions.
* If you want to send Information level events too (for example sign-ins, setting changes), set **Minimum level** to Information and turn off the events you do not need in the event catalog. Events below the level filter are not sent even if their routing is on.
