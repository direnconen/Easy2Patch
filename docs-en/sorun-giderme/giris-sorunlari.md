# Sign-in problems

[Türkçe](../../docs/sorun-giderme/giris-sorunlari.md)

First look at the **Message** column of the related attempt on the **Logs › Logins** tab; the reason is usually written there ([Logins and errors](../kayitlar/girisler-ve-hatalar.md)).

| Symptom | Cause | Solution |
|---|---|---|
| "Incorrect username or password" | Wrong password, the domain name typed (`DOMAIN\`) is not the name of the defined domain, or a domain account was tried instead of the local account. | Type the user name in one of the accepted forms: `root` (the only local account), `DOMAIN\user`, `user@contoso.com` or just `user` ([First sign-in](../baslarken/ilk-giris.md)). `DOMAIN\root` is a domain account, not the local account. |
| "Too many failed attempts. The account is locked for N minute." | The failed sign-in limit was exceeded. | Wait until the time ends, or an administrator clicks **Unlock** on the **Settings › Management › Users & 2FA** page. The limit and duration are on the **Settings › General Settings › General** page. |
| "Your account was verified, but it has no role in Easy2Patch" | The user (or their group) is not a member of any role. | An administrator adds the user or their group to a role on the **Roles** page ([Roles](../ayarlar/yonetim/roller.md)). |
| "Until a domain is defined, only the root account can sign in" | The directory connection is not defined. | Sign in with the local `root` account and add the domain on the **Identity** page ([Identity](../ayarlar/genel-ayarlar/kimlik.md)). |
| The **Continue with Microsoft Entra ID** button is not visible | The Entra ID registration is not configured. | The button is visible only when an Entra ID registration is defined on the **Identity** page ([Identity](../ayarlar/genel-ayarlar/kimlik.md)). |
| Domain sign-in does not work at all | The directory server cannot be reached, the TLS certificate is not trusted or the password of the service account has changed. | Try the connection with **Test** on the **Identity** page; use the local `root` account for emergency access. |
| "Entra ID sign-in could not be completed" / "The Entra ID session could not be verified" | The redirect address is missing or wrong in the app registration, or the client secret has expired. | Check the **Single-page application** redirect address (`https://<address>/login/entra`) in the app registration; renew the client secret. |
| "The verification code is incorrect" (2FA) | The code expired or the phone's clock is wrong. | Enter the current code from the app; set the phone's clock to automatic. |
| The code is requested again although **Trust this device for 30 days** was selected | The browser blocks or deletes cookies, another browser / private window is used, the 30 days ended, or an administrator did **Reset 2FA** / **End sessions**. | Allow cookies for the Easy2Patch address, sign in from the same browser and select the box again when you enter the code ([Trust this device for 30 days](../baslarken/ilk-giris.md#trust-this-device-for-30-days)). That trust was granted is visible on the **Logs › Activity** tab. |
| No access to the authenticator app | The phone was changed or lost. | Enter one of your recovery codes with **Use a recovery code**. If you have no code, an administrator clicks **Reset 2FA** on the **Users & 2FA** page. |
| "The image code did not match; a new image was generated" | The captcha was entered wrong. | Enter the code in the new image (upper/lower case does not matter). |
| "The image expired; a new image was generated" | The captcha expired. | Enter the code in the new image. The duration is set on the **Login (Captcha / 2FA)** page. |
| "The server cannot be reached; sign-in options could not be loaded" | The web application does not respond. | See the installation and startup errors on the [Troubleshooting](README.md) page. |
| The **Change password** page opens right after sign-in | A password change at first sign-in is required for the account. | Set the new password (at least 8 characters, different from the current one). |

## Forgot the root password

Another administrator can change the password of the local `root` account from the **Settings › General Settings › Login (Captcha / 2FA) › Local account** card. If there is no other administrator account either, contact the support team.

## Suspicious sign-ins

With the ready-made alert rules "Sign-in failed (5+ / 10 min)", "Suspicious sign-in activity", "Account locked" and "Administrator account locked" you learn about attack attempts ([Alert rules](../ayarlar/uyarilar/uyari-kurallari.md)). Setting the captcha to **After failed attempts** mode also slows down automated attempts ([Login and 2FA](../ayarlar/genel-ayarlar/giris-ve-2fa.md)).
