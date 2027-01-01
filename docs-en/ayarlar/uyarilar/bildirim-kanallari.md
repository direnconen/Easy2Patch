# Notification channels

[Türkçe](../../../docs/ayarlar/uyarilar/bildirim-kanallari.md)

The **Settings › Alerts › Notification Channels** page defines the e-mail servers, Teams webhooks and recipient lists used by alert rules and scheduled reports; it also shows what happened to the sent messages in the **Delivery history** section. The page has four sections.

![Notification channels page](../../../docs/.gitbook/assets/ayarlar-bildirim-kanallari.png)

## E-mail servers

Define a new outgoing e-mail server with **Add email server**. First select the **Delivery method**; the fields on the form change according to the selected method.

| Delivery method | When to use |
|---|---|
| **SMTP server (user name and password)** | On-premises SMTP / Exchange servers and providers that accept a user name and password. Internal relay servers without sign-in are also defined with this method, leaving **User name** empty. |
| **Microsoft 365 – SMTP with app registration** | Sends through `smtp.office365.com` with an app registration instead of a password. The app registration must have the `SMTP.SendAsApp` permission. |
| **Microsoft 365 – Microsoft Graph (recommended)** | Sends through Microsoft Graph with an app registration; no SMTP connection is needed. The app registration must have the `Mail.Send` application permission. It also works in tenants where SMTP authentication is turned off. |

> [!NOTE]
> If you use Microsoft 365, select the **Microsoft 365 – Microsoft Graph (recommended)** method. Microsoft is retiring sign-in with a user name and password (basic authentication) in SMTP; in new installations use Microsoft Graph or SMTP with an app registration. For the settings to make on the Microsoft 365 side, see [Microsoft 365 and Teams settings](microsoft-365-ve-teams.md).

### Fields

| Field | Method | Description |
|---|---|---|
| **Name** | All | The name shown in the list, in alert rules and in the delivery history (for example "Default SMTP"). Required. |
| **Server name** | SMTP, Microsoft 365 SMTP | The name or IP address of the outgoing e-mail server (for example `smtp.corp.local`). For Microsoft 365, `smtp.office365.com`. Required. |
| **Port** | SMTP, Microsoft 365 SMTP | Default 587. When **Connection security** changes, the port changes accordingly (587, 465 or 25); change it manually if needed. |
| **Connection security** | SMTP, Microsoft 365 SMTP | **STARTTLS (port 587)**, **SSL/TLS (port 465)** or **Unencrypted** (see below). |
| **User name** / **Password** | SMTP | Account details if the server requires sign-in; otherwise leave them empty. The password is stored encrypted; if you leave it empty while editing, the stored password is kept. |
| **Mailbox** | Microsoft 365 SMTP | The mailbox on whose behalf the app registration signs in (for example `easy2patch@contoso.com`). Required. |
| **Tenant ID** / **Client ID** | Microsoft 365 SMTP, Microsoft Graph | The directory (tenant) ID of your Microsoft 365 organization and the ID of the app registration; shown on the **Overview** page of the app registration. Required. |
| **Client secret** | Microsoft 365 SMTP, Microsoft Graph | The value (not the ID) of the client secret you created in the app registration. Stored encrypted; if you leave it empty while editing, the stored value is kept. Renew it before it expires. |
| **Sender address** | SMTP, Microsoft 365 SMTP | The sender address (From) of the e-mails. The server must allow sending from this address; in Microsoft 365 it must be the address of the signed-in mailbox or an address for which that account has **Send As** permission. Required. |
| **Sender mailbox** | Microsoft Graph | The Microsoft 365 mailbox from which messages are sent (From). The app registration must be allowed to send from this mailbox. Required. |
| **Sender name** | All | The sender name the recipient sees (for example "Easy2Patch"). |
| **Default** | All | Alert rules and scheduled reports send e-mails with this server when no other server is selected. |

### Connection security

| Option | Description |
|---|---|
| **STARTTLS (port 587)** | After the connection is opened, encryption starts before sign-in. It is the right choice for Microsoft 365 and most providers. |
| **SSL/TLS (port 465)** | The connection is encrypted from the start. |
| **Unencrypted** | Only for on-premises relay servers without sign-in (usually port 25). If a user name is entered, the form warns: "Most providers refuse sign-in over an unencrypted connection. Choose STARTTLS or SSL/TLS." |

The port and connection security must match: if **SSL/TLS** is selected with 587, or **STARTTLS** with 465, an encrypted connection cannot be established.

### List

The list has the columns **Name**, **Method** (**SMTP**, **Microsoft 365 SMTP**, **Microsoft Graph**), **Server name**, **Security**, **Sender address** and **Default**. Row actions: **Send test e-mail**, **Edit**, **Delete**; **Make default** on servers that are not the default.

## Test and diagnostics

You can test an e-mail server from two places:

* **In the form:** Type the **Recipient address** and click **Send test e-mail**. The test uses the values in the form even before saving; you can try a setting without saving it.
* **In the list:** the **Send test e-mail** icon on the row tests with the saved settings.

Teams webhooks are tested in the same way, with **Send test message** in the form and on the row.

The test result has these parts:

* **Result:** **Test succeeded** or **Test failed**, the server response (for example `535 5.7.139 Authentication unsuccessful, SmtpClientAuthentication is disabled for the Tenant.`) and the duration of the test.
* **What to do:** for known errors, the name of the problem and what to do (for example **SMTP AUTH is turned off** — turn on Authenticated SMTP for the mailbox or set the delivery method to "Microsoft 365 – Microsoft Graph"). For the list of headings and their solutions, see [Notifications cannot be sent](../../sorun-giderme/bildirim-gonderilemiyor.md).
* **Steps:** the status of each step (**Succeeded**, **Warning**, **Failed**, **Information**) and its duration. It shows in which step the error occurred.
* **Conversation with the server:** an expandable section; the commands and responses between Easy2Patch and the server line by line (`C:` what Easy2Patch sent, `S:` the server response).

| Step | What is checked |
|---|---|
| **Check settings** | Required fields and the selected method. |
| **Microsoft 365 sign-in** | In Microsoft 365 methods, getting an access token with the app registration. |
| **Connect to the server** | Network connection to the server (name resolution and port). |
| **Encrypted connection** | Encryption and server certificate. Not done if **Unencrypted** is selected. |
| **Server capabilities** | The sign-in methods offered by the server (for example `AUTH LOGIN PLAIN XOAUTH2`). |
| **Sign in** | Sign-in with user name and password or with a token. Not done if the user name is empty. |
| **Send the message** | Delivery of the message to the server. |
| **Close the connection** | Closing the session properly. |
| **Send the request** / **Server response** | In a Teams test, sending the card and the response from Teams (for example `HTTP 202 Accepted`). |

In the conversation with the server, passwords, user names, secret keys and access tokens are hidden as `********`; the message content is shown only by its size. You can copy this section when you open a support request. Example:

```
C: AUTH LOGIN
S: 334 Username:
C: ********
S: 334 Password:
C: ********
S: 535 5.7.139 Authentication unsuccessful, SmtpClientAuthentication is disabled for the Tenant.
```

## Teams webhooks

Microsoft has retired the Office 365 connectors (incoming webhooks) in Teams. Create a URL with Teams **Workflows** for the channel where you want to receive notifications: open the channel in Teams, choose **•••** → **Workflows** → **Post to a channel when a webhook request is received**, finish the steps and copy the URL shown at the end. Details: [Microsoft 365 and Teams settings](microsoft-365-ve-teams.md).

Then click **Add Teams**:

| Field | Description |
|---|---|
| **Name** | The name shown in the list, in recipients, alert rules and delivery history (for example "IT Operations channel"). Required. |
| **Webhook address** | The URL created in Teams (starts with `https://`). The URL is kept secret; once saved it appears masked, and if you leave it empty while editing, the saved URL is kept. |
| **Default** | If there is no channel linked to the recipient list, notifications are sent to this channel. |

When you paste the URL, its type is shown immediately:

* **Teams Workflows address** — the URL is correct; notifications are sent as an Adaptive Card.
* "Old connector address. Microsoft is retiring these and messages may stop arriving; create a Workflows address instead." — the URL belongs to an Office 365 connector. Easy2Patch keeps sending to it in the connector card format, but notifications stop when the connector is shut down. Create a Workflows URL for the channel and replace it.
* "This is not a Microsoft Teams or Power Automate address." — the URL cannot be saved.

The list has the columns **Name**, **Type** (**Workflows**, **Old connector** or **Other address**), masked **Webhook address** and **Default**. Row actions: **Send test message**, **Edit**, **Delete**. To change the default channel, edit the channel and turn on the **Default** switch.

## Recipients

Recipient lists are groups of people and channels that you select by a single name in alert rules and report schedules. Add them with **New recipient**:

| Field | Description |
|---|---|
| **Name** | The name of the recipient list (for example "IT Operations"). Required. |
| **E-mail addresses** | The addresses to send to for this list. Type and press Enter; you can also separate them with commas, semicolons or spaces. |
| **Teams channels** | The Teams channels to send notifications to for this list (from those defined above). |

A recipient list must have **at least one** of an e-mail address or a Teams channel.

## Delivery history

Every e-mail and Teams message of alerts, reports and tests is first queued and then sent. The **Delivery history** section shows these messages with their delivery states. A message that cannot be sent is not dropped immediately: Easy2Patch retries it automatically with increasing waiting intervals.

| Status | Meaning |
|---|---|
| **Waiting** | The message is waiting to be sent or retried; its time is in the **Next attempt** column. |
| **Sending** | The message is being sent now. |
| **Sent** | The e-mail server or Teams accepted the message. |
| **Failed** | All attempts failed; the message is no longer retried automatically. |
| **Cancelled** | The message was cancelled before it was sent. |

You can filter the list by a status by clicking the **Waiting**, **Sending**, **Sent** and **Failed** counts at the top of the section; the **Status** selection (**All states** or one status) does the same. **Refresh** updates the list.

| Column | Description |
|---|---|
| **Created** | The time the message was queued. |
| **Channel** | **E-mail** or **Teams**. |
| **Source** | **Alert** (immediate notification of an alert rule), **Alert summary** (hourly or daily summary), **Escalation** (sending an unacknowledged notification to the second recipient group), **System notification** (notification of alerts defined by event and event detail), **Report** (scheduled report) or **Test**. |
| **Server / channel** | The e-mail server or Teams channel that sends the message. |
| **Recipient** | E-mail address or recipient list. |
| **Subject** | The e-mail subject or the title of the Teams card. |
| **Status** | One of the statuses above. **Failed** messages have a **Try again** button. |
| **Attempts** | Which attempt it is and how many attempts are made at most (for example 2/6). |
| **Next attempt** | The next attempt time of a waiting message. |
| **Last error** | The response from the server or Teams in the last attempt; below it the **What to do** heading (for example **SMTP AUTH is turned off**). |

After you fix the problem (for example after correcting the server setting or renewing the Teams URL), click **Try again** on **Failed** messages; the message "The message will be sent again" appears and the message changes to the **Waiting** state.

## Which address notification links use

The **open** links in the sent messages use the same site address: the weekly summary, alert rule notifications and the **Open in Easy2Patch** button in Teams, the report and attachment download links in scheduled reports, the report export e-mail and the Teams test card. This address is the IIS name of the site on which Easy2Patch runs; when the recipient clicks the link, the browser goes to this address.

When the application starts, it reads the IIS bindings of the site and selects the address in this order:

1. **The site address written by setup, if it is a deliberately given name.** If the site address that setup wrote to the application configuration is not the server's own name (for example a reverse proxy or alias: `https://patch.contoso.com`), this address is used; Entra sign-in also returns to this address.
2. **A named binding in IIS.** If one of the site bindings has a host name, this name is used (for example `https://e2p.contoso.local`). If there are several named bindings, **https** ones and those with a dotted full name are preferred. A binding with the short name of the server (for example `e2psrv01`) is not counted as a name.
3. **The address written by setup, if it is the server's own name.** If there is no named binding, this address is used; if the short name of the server was written, its full name is used.
4. **The full name of the server.** If none of these exist, the full name of the server is used (for example `https://e2psrv01.contoso.local`). The short name of the server is never used.

There is no separate screen setting in Easy2Patch for this address; the IIS binding and the value written by setup determine it. If the value written by setup changes, the application uses the new value without a restart.

### If links do not open

When the last step (the full name of the server) is reached, links do not open with a "connection was reset" or certificate name mismatch error if the certificate does not cover this name. The best solution is to give a host name covered by the certificate to the **https** binding of the site. This name must meet these conditions:

* **Certificate:** The certificate must cover this name (for example a certificate for `e2p.contoso.local` or one that includes this name).
* **Name resolution:** Users' computers must be able to resolve this name to the server (internal DNS record).

Steps in IIS Manager:

1. Select the site and click **Bindings**.
2. Select the **https** binding and click **Edit**.
3. Type the name in the **Host name** field (for example `e2p.contoso.local`) and click **OK**.
4. Restart the application pool. A restart is required because the address is read only when the application starts.

### Record written at startup

At every startup the application writes the address it selected and its source (IIS binding, setup address or server name) to the application log with event **2086**. If it falls back to the full name of the server, warning **4082** is written instead: it says that there is no name in the IIS bindings of the site and that links go with the server name. If you see this warning, follow the steps above.

### What this change does not affect

* Links in e-mails sent earlier do not change; the new address is used only in messages sent from now on.
* The return address of sign-in with Microsoft Entra is not affected by this selection.

If the problem continues, tell the support team (support@easy2patch.com) which link address appears and the text of the warning in the log.

## Tips

* So that rules and reports do not depend on one person, use team mailboxes and distribution lists instead of personal addresses.
* If your e-mail server allows relaying only from certain servers, have the IP address of the Easy2Patch server added to the allow list on the SMTP server.
* After a change, first try with the test in the form, then save; the **Conversation with the server** section in the test result shows where the problem is.
* Passwords, client secret values and webhook URLs are written to the settings export file only when **Include secrets (passwords and keys)** is selected.
