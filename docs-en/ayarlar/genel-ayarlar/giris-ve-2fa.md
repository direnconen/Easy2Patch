# Login (Captcha / 2FA)

[Türkçe](../../../docs/ayarlar/genel-ayarlar/giris-ve-2fa.md)

The **Settings › General Settings › Login (Captcha / 2FA)** page contains the settings that make signing in secure: two-factor authentication, captcha, account lockout, session durations and the built-in local account. The account lockout and session fields used to be on the **General** page; they are now only on this page, their values are kept and the format of the settings export / import file does not change.

The page is viewed with `settings.login.view` and changed with `settings.login.write`. Root sees and changes this page ([Root account](../../arayuz/roller-ve-gorunurluk.md#root-account)).

![Login settings: 2FA, Captcha and local account](../../../docs/.gitbook/assets/ayarlar-giris.png)

## 2FA settings

| Field | Default | Limits | Description |
|---|---|---|---|
| **Use 2FA at login** | Off | — | When on, users enter the one-time code from their authenticator app after the password. A user without an authenticator is asked to set one up at the next sign-in. |
| **Failed attempts** | 3 times | 3–10 | How many times in a row the verification code can be entered wrong. A user who reaches the limit cannot enter a code until the reset timeout expires. |
| **Reset timeout (minutes)** | 1 min | 1–10 | The period in which wrong code attempts are counted; a user who reaches the limit also waits this long. |

The **Manage users** button opens the **Users & 2FA** page, which shows the 2FA registration state of users ([Users and 2FA](../yonetim/kullanicilar-ve-2fa.md)). You exempt specific users from 2FA or make it mandatory for them on that page.

For user-side setup and recovery codes, see [First sign-in](../../baslarken/ilk-giris.md).

## Captcha settings

Captcha asks for a visual verification code on the sign-in screen against automated password guessing attacks. The code is generated and verified on the Easy2Patch server; no external service is used.

| Field | Default | Limits | Description |
|---|---|---|---|
| **Captcha display** | Off | — | **At every login**, **After failed attempts** or **Off**. |
| **Failed attempt threshold** | 2 times | 1–10 | When **After failed attempts** is selected: captcha is asked for after this many failed sign-ins from the same account and address. |
| **Captcha expire time (seconds)** | 60 s | 60–300 | How long the displayed code stays valid. When it expires, a new code is requested. |
| **Code length** | 4 characters | 4–8 | Number of characters in the image. A long code is safer but harder to read. |

## Account lockout

| Field | Default | Limits | Description |
|---|---|---|---|
| **Number of login attempts** | 4 times | 1–20 | Number of failed sign-ins in a row allowed before the account is locked. A successful sign-in resets the counter. |
| **Lock up time (minutes)** | 60 min | 0–1440 | How long an account that has used up its failed attempts stays locked. **0 = accounts are never locked.** An administrator can unlock it earlier on the **Users & 2FA** page. |

## Session

Determines how long a session stays open. No warning window is shown when the time expires: the session closes, the user is redirected to the sign-in page, and the sign-in page states in one line why the session closed. When the user signs in again, they return to the page they were on. All tabs in the same browser close together.

| Field | Default | Limits | Description |
|---|---|---|---|
| **Access validity (minutes)** | 15 min | 5–60 | How long the access grant that authorizes each request stays valid. When it expires, it is renewed silently in the background; the user does not notice. |
| **Idle timeout (minutes)** | 30 min | 5–480 | The session closes after this long without mouse, keyboard or touch input. Background refreshes that the page makes on its own (notifications, dashboards, log counters) do not count as activity. Activity in one tab of the same browser keeps the other tabs open too. |
| **Maximum session length (hours)** | 12 h | 1–24 | Longest duration of a session counted from sign-in. Even if the user works continuously, they are asked to sign in again when this time expires. |
| **Extend session with activity** | On | — | When on, each renewal moves the session end forward (never beyond the maximum session length); if the idle time passes while the browser is closed or the computer is asleep, you cannot return to the session. When off, the session end is fixed at sign-in to the maximum session length. The idle timeout applies in both cases. |

In a **Root** session, the idle time is at most 15 minutes and the maximum session length at most 1 hour; if the values here are shorter, they apply.

Changes take effect at the next renewal of each session: if you shorten the durations, open sessions that exceed the new limit close at the next renewal.

The **Remember me on this device** option does not extend the session; it only keeps the session when you close and reopen the browser. The idle timeout and the maximum session length also apply with this option.

The server checks at every renewal too: if the maximum session length has expired, or the idle time reported by the browser exceeds the setting, the renewal is rejected. Because the server-side check happens at renewal time, an idle session with the browser closed ends at the latest after the greater of the idle timeout and the access validity + 5 minutes.

When a session closes because a time limit is reached, it is written once to the audit record and (if on) to Syslog: **1410 Session ended after inactivity**, **1411 Session lifetime reached** (user, address and the duration in the setting). Setting changes are tracked with the setting change audit record ([Event catalog settings](../gunluk-ve-entegrasyonlar/olay-katalogu-ayarlari.md)).

Basis for the defaults:

* NIST SP 800-63B (AAL2): in rev. 3, reauthentication at least every 12 hours and after 30 minutes of inactivity; in rev. 4 (2025), at least every 24 hours and at most 1 hour of inactivity.
* OWASP Session Management Cheat Sheet: 15–30 minutes of idle time for low-risk applications; 4–8 hours of absolute time is common for office use.
* Easy2Patch is a privileged management console that distributes software to all endpoints; the defaults are therefore at the strict end of AAL2: access 15 min, idle timeout 30 min, maximum session 12 hours, session extension on.

## Local account

This card is visible only to users who have permission to see management settings. It manages the built-in local administrator account, which is independent of the directory connection.

| Field | Description |
|---|---|
| **User name** | The user name of the built-in account (`root`); it cannot be changed. You can also sign in with this account when the directory connection does not work. |
| **New password** | Type a new password to change it (at least 8 characters). If left empty, the current password is kept. The password is stored irreversibly on the server and is never shown on screen. |
| **Password must be changed at first login** | When on, the account first changes its password at the next sign-in. |

> [!WARNING]
> The local account is for emergency access. Set a strong password, keep it in a secure vault and do not use the account for daily work. Root sign-in and every change made by Root are written as Critical events (**7403**, **7404**).
