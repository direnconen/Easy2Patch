# Logins and errors

[Türkçe](../../docs/kayitlar/girisler-ve-hatalar.md)

## Logins

The **Logs › Logins** tab lists all sign-in attempts.

| Column | Meaning |
|---|---|
| **When** | Time of the attempt. |
| **User** | The user name entered. |
| **Type** | **Local account**, **Domain**, **Entra ID**, **Two-step verification** or **Static user**. |
| **Client** | Browser / client information. |
| **Result** | **Success**, **Failed** or **Denied**. |
| **Message** | For example "Signed in", "Sign-in failed", "Access denied", "User or role membership not found." |

You can filter with **Search…**, the result filter and the date range.

### When should you look?

* When a user says they cannot sign in: the **Message** column shows the reason. The message "User or role membership not found." means the user has not been added to any role ([Roles](../ayarlar/yonetim/roller.md)).
* To watch for suspicious attempts: many failed attempts in a short time. You can use the ready-made alert rules "Sign-in failed (5+ / 10 min)", "Suspicious sign-in activity" and "Account locked" for this ([Alert rules](../ayarlar/uyarilar/uyari-kurallari.md)).

To unlock a locked account or reset a user's two-step verification, use the **Settings › Management › Users & 2FA** page ([Users and 2FA](../ayarlar/yonetim/kullanicilar-ve-2fa.md)).

## Errors

The **Logs › Errors** tab lists the errors that occurred in the application.

| Column | Meaning |
|---|---|
| **When** | Time of the error. |
| **Component** | The component in which the error occurred (portal, service, catalog, publishing…). |
| **Event ID** | The ID in the event catalog ([Event catalog](olay-katalogu.md)). |
| **Exception type** | The technical type of the error. |
| **Message** | The error message. |

When you click a row, **Error details** opens: local and UTC time, the message and the **Stack trace**. Sharing these details in a support request helps solve the problem faster.

If there is no recorded error, it shows "No errors recorded". The same errors are also written to the `Easy2Patch.Exceptions.log` file on the server ([Log files](../sorun-giderme/gunluk-dosyalari.md)).
