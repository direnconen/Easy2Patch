# Notifications cannot be sent

[Türkçe](../../docs/sorun-giderme/bildirim-gonderilemiyor.md)

If e-mail or Teams notifications do not arrive, look at the details of the error first. The details are visible in three places:

1. **Test result** — **Send test e-mail** / **Send test message** in the form or on the row on the **Settings › Alerts › Notification Channels** page. The **What to do** box in the result shows the name of the problem and its solution, **Steps** shows at which stage (connection, encrypted connection, sign-in, sending) the error occurred, **Conversation with the server** shows the full response of the server. Passwords, secret keys and access tokens are hidden as `********`, so you can add this section to a support request ([Notification channels](../ayarlar/uyarilar/bildirim-kanallari.md)).
2. **Delivery history** — at the bottom of the same page. The **Last error** column shows the response of the last attempt and the **What to do** heading, the **Attempts** and **Next attempt** columns show the status of the retries.
3. **Windows Event Log** — notification events under **Applications and Services Logs › Easy2Patch** in Event Viewer ([Windows Event Log](../ayarlar/gunluk-ve-entegrasyonlar/windows-event-log.md)).

| Event | Level | Meaning |
|---|---|---|
| 2001 | Information | Notification sent. |
| 2002 | Information | Test message sent. |
| 4001 | Warning | Notification could not be sent; it will be retried. |
| 6001 | Error | Notification could not be sent; all attempts failed. |
| 6002 | Error | E-mail server test failed. |
| 6003 | Error | Teams test failed. |

The default minimum level of the Windows Event Log is **Warning**, so information events (2001, 2002) are written only if you lower the level. For all notification events, see the [Event catalog](../kayitlar/olay-katalogu.md).

In the tables below, the first column is the **What to do** heading shown in the test result and delivery history, with the typical response of the server.

## E-mail (SMTP)

| What to do / server response | Cause | Solution |
|---|---|---|
| **The server expects a sign-in** — `530 5.7.57 Client not authenticated to send mail` | The server does not allow sending without sign-in: **User name** is empty or there was no sign-in. | Enter the user name and password, select **STARTTLS (port 587)** as **Connection security**. In Microsoft 365 use the **Microsoft 365 – Microsoft Graph (recommended)** method. |
| **SMTP AUTH is turned off** — `535 5.7.139 Authentication unsuccessful, SmtpClientAuthentication is disabled for the Tenant` (or `… basic authentication is disabled`) | SMTP authentication is turned off in the tenant or on the mailbox, basic authentication is disabled or **Security defaults** is on in the tenant. | Turn on **Authenticated SMTP** on the mailbox (`Set-CASMailbox -Identity <mailbox> -SmtpClientAuthenticationDisabled $false`) or set the delivery method to **Microsoft 365 – Microsoft Graph (recommended)**. SMTP with user name and password does not work while Security defaults is on ([Microsoft 365 and Teams settings](../ayarlar/uyarilar/microsoft-365-ve-teams.md)). |
| **Sender address not allowed** — `550 5.7.60 SMTP; Client does not have permissions to send as this sender` | **Sender address** differs from the signed-in account and the account does not have **Send As** permission for this address. | Make the sender address the same as the signed-in mailbox or grant the account Send As permission for this address in Exchange. |
| **User name or password rejected** — `535 5.7.3 Authentication unsuccessful` / `535 5.7.8 Error: authentication failed` | The user name or password is wrong; a normal password was used on an account with multifactor authentication. | Type the user name as the full address of the mailbox and enter the password again. For MFA accounts use an app password or a Microsoft 365 app registration. |
| **Encryption required before sign-in** — `530 5.7.0 Must issue a STARTTLS command first` | The server accepts sign-in only over an encrypted connection; **Unencrypted** is selected as **Connection security**. | Select **STARTTLS (port 587)** as **Connection security**. |
| **Sign-in without encryption** / **The server did not offer sign-in** | The user name and password would have been sent unencrypted, or the server did not offer sign-in on an unencrypted connection. | Select **STARTTLS (port 587)** or **SSL/TLS (port 465)**. If the server relays without sign-in, leave **User name** empty. |
| **Encrypted connection failed** / **Server certificate not trusted** — TLS handshake or certificate error | The port and connection security do not match (587 = **STARTTLS**, 465 = **SSL/TLS**) or the server certificate is not trusted (internal certificate authority, expired certificate, **Server name** differs from the name in the certificate). | Match the port and connection security. With an internal certificate, add the root certificate of the certificate authority to the trusted root certificate store of the Easy2Patch server; type **Server name** the same as the name in the certificate. |
| **Server name not found** / **Server not reachable** / **No answer in time** | The server name or port is wrong; a firewall or the network provider blocks the connection (in some networks port 25 is closed). | Verify the name and port. Try with PowerShell on the Easy2Patch server: `Test-NetConnection smtp.office365.com -Port 587`. Allow outbound traffic on the firewall. |
| **Relaying not allowed** — `550 5.7.54 SMTP; Unable to relay recipient in non-accepted domain` / `550 5.7.64 TenantAttribution; Relay Access Denied` | The server does not allow relaying to external recipients: the message was sent without sign-in or the IP address of the Easy2Patch server is not defined in the relay connector. | Switch to authenticated sending or ask your e-mail administrator to define a relay connector that allows the IP address of the Easy2Patch server. |
| **Recipient refused** / **Sender address refused** / **Message too large** | The server did not accept the recipient or sender address, or the message exceeded the size limit. | Check the addresses; as sender, usually use the address of the signed-in mailbox. For the size limit, reduce the attachments or ask your e-mail administrator. |
| **Settings incomplete** | One of the required fields is empty. | Fill in the fields named in the message in the result and test again. |

## Microsoft 365 sign-in and Microsoft Graph

| What to do / server response | Cause | Solution |
|---|---|---|
| **Microsoft 365 sign-in failed** — `AADSTS7000215` (or `AADSTS7000222`) | The client secret is invalid or expired; the **Secret ID** was entered instead of the **Value** of the client secret. | Create a new client secret in the app registration, copy the **Value** and enter it in the **Client secret** field. |
| **Microsoft 365 sign-in failed** — `AADSTS700016` | The application (client) ID was not found in this tenant. | Copy **Tenant ID** and **Client ID** again from the **Overview** page of the app registration. |
| **Microsoft 365 sign-in failed** — `AADSTS90002` | The tenant was not found. | Check **Tenant ID**. |
| **Microsoft 365 sign-in failed** — `AADSTS65001` | Admin consent was not granted for the application. | In the app registration, click **API permissions › Grant admin consent**. |
| **Microsoft 365 refused the app sign-in** — `535 5.7.3` although an access token was obtained (**Microsoft 365 – SMTP with app registration**) | The service principal registration (`New-ServicePrincipal`) or mailbox permission (`Add-MailboxPermission`) is missing in Exchange Online, SMTP authentication is off on the mailbox or the **Mailbox** field is wrong. | Complete the SMTP with app registration steps on the [Microsoft 365 and Teams settings](../ayarlar/uyarilar/microsoft-365-ve-teams.md) page. |
| **Microsoft Graph refused the sign-in** — HTTP `401 Unauthorized` | The token was not accepted: the permission was not granted under **Application permissions** or there is no admin consent; Tenant ID, Client ID or Client secret is wrong. | Under **API permissions**, add `Mail.Send` under Microsoft Graph **Application permissions**, click **Grant admin consent**; check the IDs and the Client secret. |
| **Microsoft Graph refused sending** — HTTP `403 Forbidden` | The application is not allowed to send from this mailbox: the `Mail.Send` consent is missing or the application access policy / RBAC for Applications scope does not include this mailbox. | Grant the consent; add the mailbox to the group of the policy and verify with `Test-ApplicationAccessPolicy`. Policy changes can take more than an hour to take effect. |
| **Sender mailbox not found** — HTTP `404 Not Found` | **Sender mailbox** does not exist or is not an Exchange Online mailbox. | Verify the address; check that the mailbox is in Exchange Online. |
| **Service temporarily unavailable** — HTTP `503` | Microsoft 365 is temporarily not responding. | You do not need to do anything; waiting messages are sent again automatically. |

## Teams

| What to do / server response | Cause | Solution |
|---|---|---|
| **Teams rejected the message** — HTTP `400 Bad Request` | The card was rejected: the workflow does not post the incoming card to a channel or was created with a different template. | Recreate the workflow with **Post to a channel when a webhook request is received** and update the URL. |
| **Workflow address no longer valid** — HTTP `401` / `403` | The workflow URL is not accepted: it was copied incompletely or broken, or the access of the workflow changed. | Copy the URL again from the workflow in Teams and paste it into the **Webhook address** field. |
| **Workflow not found** — HTTP `404 Not Found` | The workflow was deleted or turned off; the old connector URL no longer exists. | Open or recreate the workflow in Teams or Power Automate and enter the new URL. |
| **Old connector address** — HTTP `410 Gone` | The URL belongs to an Office 365 connector that Microsoft has retired. | Create a new URL with Teams **Workflows** in the channel and replace it ([Microsoft 365 and Teams settings](../ayarlar/uyarilar/microsoft-365-ve-teams.md)). |
| **Sending slowed down** — HTTP `429 Too Many Requests` | Teams received too many requests in a short time. | You do not need to do anything; the message is sent again automatically at increasing intervals. If it happens often, use digest delivery or a cooldown in alert rules ([Alert rules](../ayarlar/uyarilar/uyari-kurallari.md)). |
| **Not a Teams address** — "This is not a Microsoft Teams or Power Automate address." | The URL does not start with `https://` or does not belong to one of the supported Microsoft domains. | Copy and paste exactly the URL shown by the workflow in Teams. |
| **Private network address** | The address resolves to an internal network address; Easy2Patch does not send to these addresses. | Use the URL shown by the workflow in Teams. |
| **Server not reachable** / **No answer in time** | The Easy2Patch server cannot reach the Teams address. | Check the **Settings › General Settings › Proxy** setting and the firewall ([Proxy](../ayarlar/genel-ayarlar/proxy.md)). |

## After you fix the problem

* First test on the **Notification Channels** page; save the setting when **Test succeeded** is shown.
* Messages in the **Failed** state in **Delivery history** are not retried automatically; click **Try again** on each. Messages in the **Waiting** state are sent again at the **Next attempt** time.
* If the error persists, add the **Conversation with the server** section of the test result and the related record in the Easy2Patch event log to your support request ([Information to collect for support](destek-icin-bilgi.md)).
