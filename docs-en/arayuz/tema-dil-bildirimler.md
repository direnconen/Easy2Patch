# Theme, language and notifications

[Türkçe](../../docs/arayuz/tema-dil-bildirimler.md)

On the right side of the top bar are the selectors that change the appearance and language of the interface, and the notification bell. These preferences are specific to the user and the browser; they do not affect other users.

## Language

With the **TR · EN · DE** selector you can set the interface language to Turkish, English or German. Your choice is remembered in this browser; at the first opening the language of your browser is used.

The language choice also affects the following:

* Texts coming from the server (event names, log summaries, report catalog, notifications) are shown in the language you selected.
* Reports you export are produced in the language of the user who requests the export.

The language of texts written to log files, Windows Event Log and SIEM is independent of the interface language; it is set separately for each channel ([Logging and integrations](../ayarlar/gunluk-ve-entegrasyonlar/README.md)).

## Theme

The **Theme** selector has three options:

| Option | Effect |
|---|---|
| **Light** | Light-colored interface. |
| **Dark** | Dark-colored interface. |
| **System** | Follows the light / dark preference of your operating system. |

## Notifications

The bell icon shows the in-app notifications of Easy2Patch. If there are unread notifications, a red number appears on the bell, and the same number appears next to the **Logs** item in the left menu.

Notifications are created in these cases:

* When a channel publish is completed or fails (with a result summary and a link to the publish log),
* When an operation on the server ends with an unexpected error,
* When an audit record cannot be sealed,
* When an event of level Warning, Error or Critical occurs whose "Alert rule" delivery is on in the **Event catalog**.

When you click the bell, the latest notifications are listed. Clicking a notification marks it as read and opens the related page, if any (for example the publish log). **Mark all as read** marks all notifications as read; **Open logs** takes you to the **Logs** page.

Notifications of channels that your license does not cover (for example SCCM or Intune publishing with a WSUS license) do not appear in the bell and are not counted as unread; while the license is invalid, only license notifications appear. The link of a notification opens only pages that you have permission to view; **Open logs** requires permission to view **Logs**.

Notifications arrive live; you do not need to reload the page.

> [!NOTE]
> To also receive notifications by e-mail or Teams, use the [Notification channels](../ayarlar/uyarilar/bildirim-kanallari.md) and [Alert rules](../ayarlar/uyarilar/uyari-kurallari.md) pages under **Settings › Alerts**.

## Short messages on screen

When an operation starts, completes or fails, short messages appear at the bottom right (for example "Settings saved", "Publish started"). Error messages also show the reason; if the same message repeats, see the [Troubleshooting](../sorun-giderme/README.md) section.
