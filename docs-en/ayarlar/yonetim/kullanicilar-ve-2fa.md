# Users & 2FA

[Türkçe](../../../docs/ayarlar/yonetim/kullanicilar-ve-2fa.md)

The **Settings › Management › Users & 2FA** page lists the users who have signed in to Easy2Patch at least once: 2FA enrollment, lock state, last sign-in and open sessions. From here you reset 2FA, unlock accounts and end sessions. The actions appear only for the **Administrator** and **Root** roles; other authorized roles can only view the list.

> [!NOTE]
> **Root** uses this page to restore access for authorized accounts: it unlocks a locked administrator, resets the 2FA enrollment of a lost authenticator app or ends suspicious sessions. Every action of Root is written as the Critical event **7404 Change made with the Root account**, with the name of the user acted on. A Root session can be idle for at most 15 minutes and lasts at most 1 hour. Details: [Root account](../../arayuz/roller-ve-gorunurluk.md#root-account).

![Users & 2FA page](../../../docs/.gitbook/assets/ayarlar-kullanicilar.png)

## Summary boxes

| Box | Meaning |
|---|---|
| **User** | Number of users who have signed in to the portal at least once. |
| **Enrolled** | Users who have enrolled their authenticator app (2FA). |
| **Set up at next sign-in** | Users who will be asked to set up 2FA at the next sign-in. |
| **Locked** | Users locked because they used up their failed sign-in attempts; the lock lasts for the time in the **Login** settings or is opened from here. |

## List

You can search with **Search users…** and narrow down with the **All** / **No 2FA** / **Locked** filter.

| Column | Meaning |
|---|---|
| **User** | Display name and user name. |
| **Source** | **Active Directory**, **Local account** or **Entra ID**. |
| **Roles** | The roles the user is a member of. |
| **2FA** | **Enrolled**, **Set up at next sign-in**, **2FA exempt** or **Not enrolled**; below it, the number of remaining recovery codes (yellow if 2 or fewer). |
| **Last sign-in** | Time of the last successful sign-in. |
| **Failed attempts** | Number of consecutive failed sign-ins. |
| **Status** | **Active** or "locked until …". |
| **Sessions** | Number of the user's open sessions. |

## Actions

| Action | What it does |
|---|---|
| **Reset 2FA** | Deletes the user's authenticator enrollment; 2FA is set up again at the next sign-in. Use it when the user has lost their phone or run out of recovery codes. |
| **Unlock** | Unlocks a locked account before the time ends. |
| **End sessions** | Ends all of the user's sessions; they must sign in again. Use it for a role change, suspicious activity or an employee who has left. |
| **Exempt from 2FA** / **Require 2FA** | Exempts the user from two-step verification or removes the exemption. Use it for exceptions such as service accounts; keep exemptions limited. |
| **Reset 2FA for selected** | Deletes the enrollments of the checked users in bulk. |

A change of role membership, **Reset 2FA** and locking an account also cancel the user's open sessions; the user must sign in again.

**Reset 2FA** and **End sessions** also cancel the browsers that the user marked as trusted with **Trust this device for 30 days**; the user is asked for a code again on every device at the next sign-in ([Trust this device for 30 days](../../baslarken/ilk-giris.md#trust-this-device-for-30-days)).

Every action asks for confirmation and is written to the **Logs › Activity** tab.

> [!NOTE]
> 2FA itself is turned on and off on the **Settings › General Settings › Login (Captcha / 2FA)** page ([Sign-in and 2FA](../genel-ayarlar/giris-ve-2fa.md)).
