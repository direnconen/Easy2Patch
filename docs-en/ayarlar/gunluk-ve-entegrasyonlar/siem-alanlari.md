# SIEM fields (v1 / v2)

[Türkçe](../../../docs/ayarlar/gunluk-ve-entegrasyonlar/siem-alanlari.md)

This page describes the field dictionary of the messages Easy2Patch sends to a SIEM and the **fields that change in SIEM parsers in the move from v1 to v2**. The setting is the **Field layout** selection on the **Settings › Logging & Integrations › SIEM / Syslog** page ([SIEM / Syslog](siem-syslog.md)).

* **v2 (default):** The same information always goes in the same field in every event; readable text is written instead of internal codes; the message text is understandable on its own: **event — object — result — (if needed) what to do**. Upgraded installations move to v2 too.
* **v1 (compatibility):** The previous layout is kept as it is. For a SIEM whose parsers have not been moved yet, you can set **Field layout** to **v1**; message texts are written with the new templates in v1 too.

> [!WARNING]
> Tie your SIEM rules not to the message text (`msg`) but to the **event id** (`DeviceEventClassID` / `EventID`) and the **`e2p` codes** below (for example `e2pCause`, `e2pSuggestion`). Texts are improved by language and version; event ids and `e2p` codes do not change.

## Example (v2, CEF)

```
CEF:0|Easy2Patch|Easy2Patch|4.1.21.1322|4475|Report result cache unavailable|5|cat=system act=report-data-check outcome=degraded rt=1791917257631 dvchost=SERVER01 reason=The operation timed out cs3=SCCM inventory report cs3Label=Target cs4=Source data version check cs4Label=Step cs5=If it persists, check the report account's database read access. cs5Label=Suggestion cs6=A task was canceled. cs6Label=ErrorDetail e2pCause=timeout e2pSuggestion=report-probe-uses-data-time e2pOperation=report-data-version-probe e2pReportId=sccm-inventory e2pObject=v_UpdateCIs e2pDatabase=CM_P01 e2pTimeoutSeconds=30 msg=The report result cache could not be used (source data version check): the operation timed out. Report 'SCCM inventory report', source object v_UpdateCIs. Time limit: 30 s.
```

## CEF fields (v2)

| Key | Meaning | Note |
|---|---|---|
| `cat` | Event category | catalog, publish, deploy, schedule, auth, settings … |
| `act` | Semantic action | publish, deploy, job-run, sign-in, settings-change, siem-send … (list below) |
| `outcome` | Result | success, failure, partial, skipped, degraded, retrying, denied |
| `rt`, `dvchost` | Event time (ms, UTC), the Easy2Patch server that produced the event | |
| `dhost` | The target system the event relates to | SCCM site server, WSUS, `graph.microsoft.com`, SIEM server … |
| `suser`, `src` | The user who performed the action, client IP address | |
| `duser` | Target user | for example a locked account |
| `fname`, `filePath` | File name, file path | Formerly the path went to the `request` field |
| `request` | URL or request path | In audit copies, a path without placeholders (`PUT api/v2/settings/Syslog`) |
| `reason` | The **text** of the reason (in the message language) | The raw exception is no longer here (`cs6`) |
| `externalId` | Correlation id | Publish ticket, task run id, request trace id; in the audit copy, the audit record number |
| `cs1` / `cs1Label=Product` | Product and version | |
| `cs2` / `cs2Label=Channel` | Display name of the channel | |
| `cs3` / `cs3Label=Target` | Name of the target object | job, report, application, recipient, key … |
| `cs4` / `cs4Label=Step` | Step or operation (text) | |
| `cs5` / `cs5Label=Suggestion` | Short text of the suggestion | |
| `cs6` / `cs6Label=ErrorDetail` | Raw exception text (at most 256 characters) | Secret values are masked |
| `cn1` / `cn2` / `cn3` | Duration (ms) / count / attempt | `cn2` also carries the number of events suppressed by repeat suppression |
| `e2p<Field>` | Permanent codes and all other raw fields | `e2pCause`, `e2pSuggestion`, `e2pStep`, `e2pOperation`, `e2pSoftwareId`, `e2pTicket`, `e2pJobId`, `e2pHash` … |
| `msg` | One-sentence summary | Event — object — result — what to do, if needed |

The slots are fixed: `cs1…cs6` and `cn1…cn3` have the same meaning in every event; a slot with no value is not written. The event name in the header (`Name`) contains no variables and is at most 60 characters. A CEF line is at most 1024 bytes; the lowest priority `e2p` fields that do not fit are not written (codes are written first).

## Equivalents in other formats

| Meaning | LEEF 2.0 | JSON | RFC 5424 (SD `e2p@58000`) |
|---|---|---|---|
| Summary | `msg` | `summary` (+ `message`) | message body (MSG) |
| Action / result | `action`, `outcome` | `action`, `outcome` | `action`, `outcome` |
| Reason | `reason` | `reason` | `reason` |
| Product / channel / target | `product`, `channel`, `target` | `product`, `channel`, `target` | `product`, `channel`, `target` |
| Target server | `dstHost` | `targetHost` | `targetHost` |
| Step / suggestion / error | `step`, `suggestion`, `errorDetail` | `step`, `suggestion`, `errorDetail` | `step`, `suggestion`, `errorDetail` |
| Correlation id | `correlationId` | `correlationId` | `correlationId` |
| User / IP / target user | `usrName`, `src`, `dstUser` | `actor`, `actorIp`, `targetUser` | `actor`, `actorIp`, `targetUser` |
| File / path / URL | `fileName`, `filePath`, `url` | `fileName`, `filePath`, `request` | `fileName`, `filePath`, `request` |
| Duration / count / attempt | `duration`, `count`, `attempt` | `durationMs`, `count`, `attempt` | `durationMs`, `count`, `attempt` |
| Codes and raw fields | `e2p<Field>` | `props` (raw fields as they are) | `e2p<Field>` |

JSON also has `schema` (`v2`), `vendor` (`Easy2Patch`) and `version`. In RFC 5424, the MSGID comes as `E<event id>` (for example `E5101`). The four formats are produced from the same record; all have the same facts.

## Action (`act`) values

Category default: `catalog-sync`, `publish`, `deploy`, `job-run`, `sign-in`, `settings-change`, `maintenance`, `license-check`, `connect`, `certificate`, `notify`, `audit`, `defender-scan`, `custom-app`, `system`. Some events carry a special value: `siem-send` (6004), `eventlog-write` (6005), `report-data-check` (4475), `api-request` (6401), `schema-upgrade`, `disk-check`, `timestamp-check` …

In audit copies: `sign-in`, `sign-out`, `password-change`, `mfa`, `job-run`, `publish`, `export`, `test`, `view`, `settings-change` and `<object>-create` / `<object>-update` / `<object>-delete` (for example `domain-delete`).

## v1 → v2: what changes in the parser

| Topic | v1 (old) | v2 (new) |
|---|---|---|
| Meaning of `cs1…cs6` | Changed from event to event (by the order of the fields) | Fixed: Product, Channel, Target, Step, Suggestion, ErrorDetail. Old `cs` fields go as `e2p<Field>` |
| `reason` | Raw exception text (or code); two `reason` values in some events | Reason text, a single field. The raw exception is `cs6` (ErrorDetail) |
| Codes (Cause, Suggestion, Step, Operation, Reason) | Raw code in `cs` slots or as `reason` / suggestion | `e2pCause`, `e2pSuggestion`, `e2pStep`, `e2pOperation`, `e2pReason`; `cs5` is the short text of the suggestion |
| `request` | URL and file path | URL / request path only; the file path is `filePath`, the file name `fname` |
| `act`, `outcome` | Only in some events (raw route in audit) | A semantic value in every event |
| `dhost`, `duser`, `externalId`, `fname`, `filePath` | Did not exist | New |
| `cn` slots | Only `cn1` = duration | `cn1` duration, `cn2` count, `cn3` attempt |
| Correlation | Ticket GUID inside `cs` only in some events | `externalId` |
| `msg` | Only the title in some events; could contain a GUID, raw code or raw exception; up to 400 characters | One sentence with the object name (at most about 200 characters); no GUID or raw code; the suggestion sentence only if the user needs to do something, and short |
| Title (`Name`) | Event name | Same name, at most 60 characters |
| Audit copy | `cs1` AuditId, `cs2` Hash, `cs3` PrevHash, `cs4` Target (type:id), `act` raw route | `externalId` = AuditId, `e2pHash`, `e2pPrevHash`, `cs3` target name + `e2pTargetId` (type:id), `act` semantic, route `request` |
| JSON `product` | Always `Easy2Patch` | Affected product; the fixed value is in the `vendor` field |
| LEEF | `usrName`, `src` and raw fields | + `action`, `outcome`, `reason`, `dstHost`, `correlationId`, `product`, `channel`, `target`, `step`, `suggestion`, `errorDetail` … |
| Failed audit summary | "Setting updated: Syslog — FAILED (no permission)" | "Failed attempt (no permission, HTTP 403): Setting updated: Syslog" |

Event ids, levels, categories and `e2p` code values are the same in both schemes.

## Repeat suppression

The same event (event id + operation + reason + object) is sent to the SIEM once within the **Repeat suppression (min)** time (default 15 minutes); the repeats in between are counted, and the count goes with the next message in `cn2` (Count), `e2pSuppressed` and the "(N more since the previous message)" phrase at the end of the message. **0** turns suppression off. **Critical** events and **audit copies** are never suppressed; the file log, Windows Event Log and in-app alerts are not affected.

## Parsing examples

The following are examples; field names can differ according to your SIEM product's CEF / LEEF mapping.

**Microsoft Sentinel (KQL, CEF):**

```kusto
CommonSecurityLog
| where DeviceVendor == "Easy2Patch" and DeviceEventClassID == "5101"
| extend Cause = extract("e2pCause=([^ ]+)", 1, AdditionalExtensions)
| project TimeGenerated, Activity, DeviceAction, EventOutcome, Reason, DestinationHostName, Message, Cause
```

**Splunk (SPL, CEF / Syslog):**

```
index=siem "CEF:0|Easy2Patch|" | rex "\|(?<event_id>\d{4})\|(?<name>[^|]*)\|(?<severity>\d+)\|" | rex "e2pCause=(?<cause>\S+)" | rex "externalId=(?<correlation_id>\S+)" | stats count by event_id, cause
```

**QRadar (LEEF):** define the `action`, `outcome`, `reason`, `correlationId` and `e2p<Field>` keys as custom event properties; map the event with `EventID`.

**ArcSight (CEF):** because `cs1Label…cs6Label` are fixed, you can name the `deviceCustomString1…6` fields Product, Channel, Target, Step, Suggestion, ErrorDetail in the parser; `act`, `outcome`, `dhost`, `duser`, `fname`, `externalId` are standard fields.

## Windows Event Log

The Event Log record uses the same summary: the first line is the event name, the second the summary, and if needed the third the full sentence of the suggestion; then category · level · event number (in the channel language) and the fields with their local labels ("Product (Title): …"). Field keys do not depend on the language ([Windows Event Log](windows-event-log.md)).

For the full list of event ids, see [Event catalog](../../kayitlar/olay-katalogu.md).
