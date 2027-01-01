# Microsoft 365 and Teams settings

[Türkçe](../../../docs/ayarlar/uyarilar/microsoft-365-ve-teams.md)

This page describes the settings to make on the Microsoft 365 and Entra ID side so that Easy2Patch can send e-mail from a Microsoft 365 mailbox and deliver notifications to Teams channels. For the description of the fields in Easy2Patch, see [Notification channels](bildirim-kanallari.md).

## Which method should you choose?

| Delivery method | Needed on the Microsoft 365 side | Note |
|---|---|---|
| **Microsoft 365 – Microsoft Graph (recommended)** | App registration, `Mail.Send` application permission and admin consent | SMTP authentication is not needed; it also works in tenants where SMTP is turned off. |
| **Microsoft 365 – SMTP with app registration** | App registration, `SMTP.SendAsApp` permission, service principal and mailbox permission in Exchange Online, SMTP authentication on the mailbox | Choose it if you must use SMTP. |
| **SMTP server (user name and password)** | **Authenticated SMTP** on the mailbox | Microsoft is retiring basic authentication; not recommended for new installations. |

The Easy2Patch server needs outbound access to these addresses:

| Address | Port | Where it is used |
|---|---|---|
| `login.microsoftonline.com` | 443 | Access token in Microsoft 365 methods |
| `graph.microsoft.com` | 443 | Sending with Microsoft Graph |
| `smtp.office365.com` | 587 | Microsoft 365 SMTP methods |
| Teams workflow addresses | 443 | Teams notifications |

## Microsoft Graph (recommended)

### 1. Create an app registration

1. In the Microsoft Entra admin center, go to **Entra ID › App registrations › New registration**.
2. Give it a name (for example "Easy2Patch Notification") and select **Accounts in this organizational directory only** as the account type. No redirect URI is needed. Click **Register**.
3. Note the **Application (client) ID** (Client ID) and **Directory (tenant) ID** (Tenant ID) values on the **Overview** page of the registration.

### 2. Grant the Mail.Send permission

1. In the app registration, select **API permissions › Add a permission › Microsoft Graph › Application permissions**.
2. Check the `Mail.Send` permission and click **Add permissions**.
3. Click **Grant admin consent** and verify that the status of the permission is **Granted**.

> [!WARNING]
> Select **Application permissions**, not **Delegated permissions**. Easy2Patch sends as an application, not on behalf of a user.

### 3. Create a client secret

1. Click **Certificates & secrets › Client secrets › New client secret**.
2. Select a description and an expiry period, then click **Add**.
3. Copy the **Value** column of the new secret immediately; it is not shown again after you leave the page. Use the **Value**, not the **Secret ID**.
4. Note the expiry date. Before it expires, create a new secret and enter it in the **Client secret** field in Easy2Patch; sending stops with an expired secret.

### 4. Enter it in Easy2Patch

**Settings › Alerts › Notification Channels › Add email server**:

| Field | Value |
|---|---|
| **Delivery method** | **Microsoft 365 – Microsoft Graph (recommended)** |
| **Tenant ID** | Directory (tenant) ID |
| **Client ID** | Application (client) ID |
| **Client secret** | The value you copied in step 3 |
| **Sender mailbox** | The mailbox from which notifications are sent (for example `easy2patch@contoso.com`) |

Try it with **Send test e-mail**; when **Test succeeded** is shown, click **Save**.

### 5. Limit sending to certain mailboxes (recommended)

The `Mail.Send` application permission allows the application to send from **every** mailbox in the tenant. We recommend that you limit the application to the mailbox that Easy2Patch uses:

1. In the Exchange admin center, create a mail-enabled security group (for example `easy2patch-senders@contoso.com`) and add the sender mailbox to this group.
2. In Exchange Online PowerShell, create an application access policy and test it:

```powershell
Connect-ExchangeOnline
New-ApplicationAccessPolicy -AppId <ClientId> -PolicyScopeGroupId easy2patch-senders@contoso.com -AccessRight RestrictAccess -Description "Easy2Patch sends only from these mailboxes"
Test-ApplicationAccessPolicy -AppId <ClientId> -Identity easy2patch@contoso.com
```

`Test-ApplicationAccessPolicy` must return **Granted** for the sender mailbox and **Denied** for a mailbox that is not a member of the group. Policy changes can take more than an hour to take effect; during this time the test can temporarily fail with `403`.

> [!NOTE]
> Microsoft recommends using **RBAC for Applications** in Exchange Online instead of application access policies. In this method the permission is granted in Exchange Online with a management scope (`New-ManagementScope`, `New-ManagementRoleAssignment -Role "Application Mail.Send"`). The `Mail.Send` consent granted in Entra ID and the role assignment in Exchange Online add up; for the scope limit to work, remove the tenant-wide `Mail.Send` consent in Entra ID.

## Microsoft 365 – SMTP with app registration

In this method Easy2Patch signs in to `smtp.office365.com` with a token (OAuth) obtained from the app registration instead of a password.

### 1. App registration and secret

Follow steps 1 and 3 of the **Microsoft Graph (recommended)** section above: create the app registration, note the Tenant ID and Client ID, create a client secret.

### 2. Grant the SMTP.SendAsApp permission

1. In the app registration, select **API permissions › Add a permission › APIs my organization uses** and find `Office 365 Exchange Online`.
2. Under **Application permissions**, check the `SMTP.SendAsApp` permission and click **Add permissions**.
3. Click **Grant admin consent**.

### 3. Register the service principal in Exchange Online and grant mailbox permission

For the application to be known in Exchange Online, a service principal record is needed. The **enterprise application object ID** is the **Object ID** on the **Overview** page of the application with the same name under **Entra ID › Enterprise applications** (it is not the object ID of the app registration).

```powershell
Connect-ExchangeOnline
New-ServicePrincipal -AppId <ClientId> -ObjectId <Enterprise application object ID> -DisplayName "Easy2Patch"
Get-ServicePrincipal | Format-Table DisplayName, AppId, ObjectId, Identity
Add-MailboxPermission -Identity easy2patch@contoso.com -User <service principal ID> -AccessRights FullAccess
```

For `<service principal ID>`, use the **Identity** value in the output of `Get-ServicePrincipal`.

### 4. Turn on SMTP authentication on the mailbox

```powershell
Set-CASMailbox -Identity easy2patch@contoso.com -SmtpClientAuthenticationDisabled $false
Get-CASMailbox -Identity easy2patch@contoso.com | Format-List SmtpClientAuthenticationDisabled
```

The mailbox setting overrides the tenant-wide setting; even if SMTP authentication is turned off in the tenant, it is turned on for this mailbox.

### 5. Enter it in Easy2Patch

| Field | Value |
|---|---|
| **Delivery method** | **Microsoft 365 – SMTP with app registration** |
| **Server name** | `smtp.office365.com` |
| **Port** | 587 |
| **Connection security** | **STARTTLS (port 587)** |
| **Mailbox** | The mailbox you granted permission to in step 3 (for example `easy2patch@contoso.com`) |
| **Tenant ID** / **Client ID** | IDs of the app registration |
| **Client secret** | The value you created in the app registration |
| **Sender address** | The same mailbox |

Try it with **Send test e-mail**. The **Sign in** step in the test result should show `235 2.7.0 Authentication successful`.

## SMTP user name and password (Microsoft 365)

> [!WARNING]
> Microsoft is retiring sign-in with a user name and password (basic authentication) in SMTP. This method can keep working for a while, but in new installations use **Microsoft Graph** or SMTP with an app registration (the sections above); move existing installations to one of these methods too.

| Field | Value |
|---|---|
| **Delivery method** | **SMTP server (user name and password)** |
| **Server name** | `smtp.office365.com` |
| **Port** | 587 |
| **Connection security** | **STARTTLS (port 587)** |
| **User name** | The full address of the mailbox (for example `alerts@contoso.com`) |
| **Password** | The password of the mailbox or an app password |
| **Sender address** | The same mailbox or an address for which this account has **Send As** permission |

For this method to work:

* **Authenticated SMTP** must be on for the mailbox: in the Exchange admin center, **Recipients › Mailboxes** → the mailbox → **Manage email apps settings** → **Authenticated SMTP**. With PowerShell: `Set-CASMailbox -Identity alerts@contoso.com -SmtpClientAuthenticationDisabled $false`.
* If SMTP authentication is turned off in the tenant and not turned on separately for the mailbox, or if **Security defaults** is on in the tenant, sign-in is not possible; the test gives error `535 5.7.139`.
* If multifactor authentication (MFA) is on for the account, an **app password** is needed instead of the password; your organization must allow app passwords. If Conditional Access policies block basic authentication, this method does not work.

## Teams workflows

Microsoft has retired the Office 365 connectors (including **Incoming Webhook**) in Teams. For Easy2Patch notifications, create a URL with Teams **Workflows** in each channel:

1. In Teams, open the channel to receive notifications and choose **Workflows** from the **•••** (More options) menu.
2. Select **Post to a channel when a webhook request is received**.
3. Give the workflow a name, confirm the connection if asked, verify the team and channel and complete the steps.
4. Copy the URL shown at the end.
5. In Easy2Patch, click **Settings › Alerts › Notification Channels › Add Teams**, paste the URL into the **Webhook address** field and try it with **Send test message**. The **Server response** step in the test result should show `HTTP 202 Accepted`.

Easy2Patch recognizes the type of the URL by itself and sends the card accordingly:

| Address | Type | Card sent |
|---|---|---|
| `*.logic.azure.com`, `*.powerplatform.com`, `*.powerautomate.com` | **Workflows** | Adaptive Card |
| `*.webhook.office.com` | **Old connector** | Connector card format; does not work once the connector is shut down |

* Only URLs that start with `https://` and belong to one of the domains above are accepted. Nothing is sent to private network addresses (internal IP addresses, server names).
* Sending to Teams uses the proxy setting on the **Settings › General Settings › Proxy** page ([Proxy](../genel-ayarlar/proxy.md)); the proxy must allow the addresses above.
* A workflow runs with the connection of the user who created it. If the user's account is closed, the workflow stops; create the workflow with a service account or add a second owner to the workflow.
* If you delete or turn off a workflow, its URL becomes invalid; the Teams test gives `404`. Create a new workflow and update the URL in Easy2Patch.

The **Open in Easy2Patch** button on the Teams card uses the IIS address of the site; for which address is selected and what to do when the link does not open, see [Which address notification links use](bildirim-kanallari.md#which-address-notification-links-use).

If you have problems, see [Notifications cannot be sent](../../sorun-giderme/bildirim-gonderilemiyor.md).
