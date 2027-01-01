# Alert rules

[Türkçe](../../../docs/ayarlar/uyarilar/uyari-kurallari.md)

On the **Settings › Alerts › Alert rules** page you define who is notified, through which channel and when, based on the events in the event catalog. Every event in the event catalog can be a rule trigger; condition, recipient, channel, delivery and message template are set per rule.

![Alert rules page](../../../docs/.gitbook/assets/ayarlar-uyari-kurallari.png)

Before you create a rule, define an e-mail server or Teams webhook and a recipient list on the **Notification Channels** page ([Notification channels](bildirim-kanallari.md)).

## Rule list

| Column | Meaning |
|---|---|
| **Status** | Whether the rule is enabled; you can turn it on and off immediately with the switch. Disabled rules are kept but do not fire. |
| **Rule** | Name and description of the rule. |
| **Trigger** | A specific event, "Level ≥ …" or a category. |
| **Condition** | Threshold and time window (for example "≥ 5 / 15 min") and the CVSS, channel, product and target filters. |
| **Recipients** / **Channels** | The recipient lists and channels (e-mail, Teams) the notification is sent to. |
| **Delivery** | Immediate or digest; cooldown, quiet hours and escalation. |
| **Severity** | **Info**, **Warning** or **Critical**. |
| **Last fired** | The last time the rule fired ("Never"). |
| **in 30 days** | How many times it fired in the last 30 days and the sending results ("N sent · M failed"). |

Row actions: **Edit**, **Send test**, **Enable** / **Disable**, **Delete** (the fire history is kept).

## Rule library

The **Rule library** button lists the rules that are needed often. Check the ones you want, select the recipients and channels, and click **Add N rules**; the rules are added with the same recipients and channels, and you can edit each of them afterwards. Rules added earlier are marked **Added**.

![Rule library window](../../../docs/.gitbook/assets/ayarlar-hazir-kurallar.png)

| Group | Library rules |
|---|---|
| **Publish / deploy** | Publish failed · Product could not be published · Publish skipped: channel locked |
| **Deployment** | Deployment failed |
| **Schedule** | Scheduled run missed · Plan is empty |
| **Jobs** | Job failed · Stale lock dropped · Scheduler unresponsive |
| **CVE** | Known exploited vulnerability installed (KEV) · CVE rule skipped a channel (product with KEV) · CVE rule skipped a channel · CVE rule could not publish a product · Dry run awaiting approval — N products would be published · CVE rule run finished · KEV vulnerability in a ring-managed product · Critical vulnerability in a ring-managed product (the last seven are listed only with an **Advanced**, **Enterprise** / **Demo** license) |
| **License** | License expiring soon · License expired |
| **Certificate** | Certificate expiring soon · Signing certificate expired |
| **Connection** | Database connection failed · SCCM/WSUS connection failed · Target system unreachable · Intune sign-in failed · Intune client secret about to expire · Intune client secret rotation failed · Intune client secret expired · Required Intune permission missing · Old Intune client secret could not be removed |
| **Disk / maintenance** | Disk space low · Disk full · Temporary folder too large · Temporary folder could not be cleaned · Automatic cleanup done (information) |
| **System** | Service stopped · Unhandled error · All Error and Critical events (daily digest) · All Critical events (immediate) |
| **Catalog** | Catalog is stale · Catalog download failed · Catalog synced |
| **Identity** | Sign-in failed (5+ / 10 min) · Account locked · Unauthorized access attempt · Suspicious sign-in activity · Administrator account locked |
| **Audit** | Audit chain broken · Audit seal overdue |
| **Notification** | SIEM delivery failed |

> [!NOTE]
> In a new installation we recommend that you add at least the rules "Publish failed", "License expiring soon", "Certificate expiring soon", "Service stopped", "Disk space low" and "Audit chain broken".

### CVE rule alerts

There are five library rules for the [CVE-based automatic publishing](../dagitim-ayarlari/cve-tabanli-otomatik-yayin.md) rule. None of them is installed by itself: you check them in the **Rule library** window, select the recipient and channel, and add them. All five depend on the `cve.autopublish` license feature (**Advanced**, **Enterprise**, **Demo**); without this feature they are not listed in the window and cannot be added.

| Library rule | Event | Severity · delivery | When |
|---|---|---|---|
| **CVE rule skipped a channel (product with KEV)** | 4226 | Critical · immediate | A channel was skipped and one of the skipped products has an actively exploited (KEV) vulnerability. Once in 24 hours for the same channel. |
| **CVE rule skipped a channel** | 4226 | Warning · daily digest | A channel was skipped and there is no KEV in the skipped products. Once in 24 hours for the same channel, in the daily digest. |
| **CVE rule could not publish a product** | 6226 | Warning · hourly digest | A product could not be sent to a channel. |
| **Dry run awaiting approval — N products would be published** | 2227 | Info · immediate, once a day | The rule is in dry run and the last run has products to publish; reminds once a day until **Approve and start publishing** is clicked. |
| **CVE rule run finished** | 2227 | Info · daily digest | Every time a run finishes (dry run or real publish); daily digest. |
| **KEV vulnerability in a ring-managed product** | 4228 | Critical · immediate | A ring-managed product has an actively exploited (KEV) vulnerability; the product stayed in the ring flow. From the run report you can open an urgent deployment request for this version. Once in 24 hours for the same product. |
| **Critical vulnerability in a ring-managed product** | 4228 | Warning · immediate | A ring-managed product has a critical (CVSS ≥ 9.0) vulnerability, no KEV; the product stayed in the ring flow. Once in 24 hours for the same product. |

The first two split the same event (4226) by KEV status: when a channel is skipped, only the Critical rule fires if there is a product with KEV, otherwise only the Warning rule; if you add both, you do not get double notifications. In the list, the delivery column shows **Cooldown 1 day (per channel)**: the interval is per channel, not for the whole rule; if a notification has come for WSUS, the Intune channel is still reported immediately.

Messages come in the **Message language** you select (Turkish, English, German). The channel-skipped message contains the channel, the number of skipped products, the number of products with KEV, the reason, the first five products (with CVSS) and two links: **Open the plan in Schedule** (Settings › Schedule) and **CVE rule settings**.

## Creating a new rule

The **New rule** wizard has six steps.

![Trigger step of the new rule wizard](../../../docs/.gitbook/assets/ayarlar-uyari-sihirbazi.png)

### 1. Trigger

| Field | Description |
|---|---|
| **Rule name** | The name shown in the list and in notifications. Required. |
| **Description** | Optional note that explains the purpose of the rule. |
| **Severity** | **Info**, **Warning**, **Critical**; shown in the notification subject and the fire history. |
| Trigger type | **Event** (a specific event; searched by number, name or category — "Search events (ID, name, category)…"), **By level (any event)** (all events of the selected level and above) or **Category** (all events in a category). |

Level and category triggers match only events whose **Alert rule** delivery is on in the event catalog ([Event catalog settings](../gunluk-ve-entegrasyonlar/olay-katalogu-ayarlari.md)).

### 2. Conditions

| Field | Description |
|---|---|
| **Threshold (count)** | How many events at least are needed within the time window for a notification. If greater than 1, a time window must be selected. |
| **Time window** | The period over which the threshold is counted: **No window (every event)**, 5 min, 15 min, 30 min, 1 hour, 2 hours, 6 hours, 1 day. |
| **Channel** | If selected, the rule fires only on events coming from these publish channels. |
| **Product / family** | Type product names and press Enter (for example "Firefox, 7-Zip"); the rule fires if the event relates to one of these products. |
| **Min CVSS** | If filled in, events with a CVSS score of this value or higher fire it (0–10). |
| **Target** | **SCCM**, **WSUS**, **Intune**; fires if the event belongs to one of these targets. |

If a filter is set, the related field of the event must exist and match; empty filters are ignored.

### 3. Recipients and channels

**Recipients** (recipient lists; at least one), channels (**Email**, **Teams (webhook)**; at least one) and **Email server** (**Default server** if empty). In the Teams channel, if there is no webhook linked to the recipient list, the default webhook is used.

### 4. Delivery

| Field | Description |
|---|---|
| **Delivery** | **Immediate** (right away at every fire), **Hourly digest** or **Daily digest**. |
| **Digest time** | The time the daily digest is sent (HH:mm). |
| **Cooldown** | The shortest time to wait for a new notification when the rule fires again: **Every time**, 15 min, 1 hour, 6 hours, 1 day. |
| **Quiet hours** | When on, notifications in these hours are postponed to the end of the window. **From**, **To** (rolls over to the next day if it is earlier than the start) and **Days** (**Every day**, **Weekdays**, **Weekend**). |
| **Escalation** | When on, if the notification is not acknowledged within the given **After** time, it is also sent to the **Second recipient group** (15 min – 1 day). |

### 5. Message

**Subject** (e-mail subject and Teams card title), **Body** and **Message language**. Placeholders are added by clicking: `{event}`, `{eventId}`, `{severity}`, `{time}`, `{actor}`, `{target}`, `{channel}`, `{product}`, `{cvss}`, `{installs}`, `{ticket}`, `{count}`, `{link}`. Every field of the event payload can also be used in the form `{Field}`. The library rules of the CVE rule also use the `{channelName}` (WSUS / Intune / SCCM), `{reasonText}`, `{suggestionText}`, `{scheduleLink}` and `{cveRuleLink}` placeholders and fixed labels in the message language. **Preview** shows how the message will look; **Send test** sends a test event to the selected recipients through the real channels.

### 6. Review

A summary of the rule is shown. A rule saved with **Enable rule** on starts working immediately. Keep the rule with **Save**.

## Fire history

The **Fire history** button (or from the rule row) shows when rules fired and what happened to the notifications: **Time**, **Rule**, **Event**, **Events**, **Recipients**, **Email** and **Teams** statuses (**Sent**, **Partial**, **Failed**, **Suppressed**, **Skipped**). Type: **Immediate**, **Digest**, **Deferred**, **Escalation**, **Test**. The details of a record show the subject, body and event fields.

In rules with escalation, a notification can be acknowledged with **Acknowledge** ("Acknowledged · user"); if it is not acknowledged, it is sent to the second group when the escalation time arrives ("Escalated").

## In-app notifications

Events of level Warning and above whose alert rule delivery is on also appear in the notification bell of the interface in addition to e-mail / Teams ([Theme, language and notifications](../../arayuz/tema-dil-bildirimler.md)).

When the CVE rule skips a channel, users with the **CVE rule write permission** (`settings.deployment.cveautopublish.write`) also get a bell notification; you do not need to set up an alert rule. If a product with KEV was skipped, the notification is at **Critical** level, otherwise **Warning**; if the channel plan is off, its link goes to Schedule, for other reasons to the CVE rule page. Users with view permission but no write permission do not see this notification. When a KEV or critical vulnerability is found in a ring-managed product, the same users also get a bell notification (**Critical** if there is a KEV); it is not written if there is an open out-of-rule request for the same product version ([Ring-managed products](../dagitim-ayarlari/cve-tabanli-otomatik-yayin.md#ring-managed-products)).
