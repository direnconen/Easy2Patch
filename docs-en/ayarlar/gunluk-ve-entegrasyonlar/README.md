# Logging and integrations

[Türkçe](../../../docs/ayarlar/gunluk-ve-entegrasyonlar/README.md)

The **Settings › Logging & Integrations** group determines where, in what detail and in which language Easy2Patch writes its events and logs.

| Page | What you configure |
|---|---|
| [Log settings](gunluk-ayarlari.md) | Level, format (CMTrace / plain text / JSON), folder, rotation and retention of log files, language, SQL and HTTP details |
| [Windows Event Log](windows-event-log.md) | Writing events to the Windows Event Log (the "Easy2Patch" log) |
| [SIEM / Syslog](siem-syslog.md) | Sending events to a SIEM over Syslog in CEF, LEEF, JSON or RFC 5424 format |
| [Event catalog](olay-katalogu-ayarlari.md) | Which channel (Event Log, SIEM, alert rule) each event is sent to |

## Language per channel

The language of the texts written to log files, the error log, the Windows Event Log and SIEM is selected **separately for each channel** (**Türkçe**, **English**, **Deutsch**; default English). For example, log files can be in Turkish and SIEM messages in English. Event ids and field names do not depend on the language; your SIEM and collector rules are not affected by a language change. Records in the interface are always shown in the user's interface language.

## Protection of sensitive data

Passwords, client secrets, access tokens and similar sensitive values are masked in all channels. For log files, masking can be turned off with the **Mask sensitive fields** setting (not recommended); the Windows Event Log, SIEM and notifications are always masked.

Administrator can change these pages, Read-Only can view them. Root does not see these pages.
