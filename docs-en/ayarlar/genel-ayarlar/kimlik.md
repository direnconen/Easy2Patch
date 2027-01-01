# Identity (LDAP / Entra ID)

[Türkçe](../../../docs/ayarlar/genel-ayarlar/kimlik.md)

The **Settings › General Settings › Identity (LDAP / Entra ID)** page defines the directory connections so that users can sign in with their domain or Entra ID accounts and users / groups can be added to roles.

![Identity page, directory connections](../../../docs/.gitbook/assets/ayarlar-kimlik.png)

## Directory connections list

The **Directory connections** list on the page shows each connection in a row:

| Column | Meaning |
|---|---|
| **Type** | **Active Directory** or **Entra ID**. |
| **Name** | Domain name or display name of the Entra ID registration. |
| **Details** | NetBIOS name and port, or Tenant ID. |
| **Account** | Service account used in directory searches, or Client ID. |
| **Status** | For Active Directory **Secure** (TLS) / **Unsecure**; for Entra ID **Configured** / **Secret key missing**. |

Icons in the row: **Info** (details), **Test** (tries the connection), **Edit**, **Delete**.

**Only one** directory connection of each type can be defined: one domain and one Entra ID registration. While a connection exists, the add button for that type is not shown. In installations upgraded from earlier versions with more than one domain, all are listed and remain in use for sign-in; the warning "Only one directory connection of each type can be defined…" appears, and you can delete the extra ones.

## Adding an Active Directory domain

1. Click **Add domain**.
2. Fill in the **LDAP domain** window:

| Field | Default | Description |
|---|---|---|
| **Server name / Domain FQDN** | — | Name of the domain controller or full name of the domain (for example `corp.local`). User and group searches and domain sign-ins are sent to this server. Required. |
| **Port** | 636 | Usually 636 for a secure connection, 389 for an unsecured one. When the TLS switch changes, the port is updated accordingly. |
| **NetBIOS** | — | Short name of the domain (for example `CORP`, at most 15 characters). It is used to recognize the domain when users sign in in the form `SHORTNAME\user`. |
| **TLS · Secure** | On | When on, an encrypted connection to the directory server is used; passwords do not travel over the network in plain text. The certificate of the directory server must be trusted on the Easy2Patch server. |
| **Authentication** | On | When on, directory searches use the service account below. When off, the credentials of the signing-in user are used. |
| **User name** / **Password** | — | Service account with read permission in the directory (for example `CORP\svc-e2p` or `svc-e2p@corp.local`). The password is stored encrypted; if you leave it empty while editing, the saved password is kept. |

3. Try the connection with **Test**, then click **Save**.

> [!WARNING]
> Use an unsecured connection (389, TLS off) only in test environments. In production, keep TLS on and make the certificate of the directory server trusted on the Easy2Patch server.

## Adding an Entra ID registration

Signing in with Entra ID requires an **app registration** in the Entra admin center:

* In the app registration, under the **Single-page application** platform, add `https://<your Easy2Patch address>/login/entra` as a redirect address. The **Info** window of a saved Entra ID connection shows the exact address to add ("Redirect address to add to the app registration").
* The delegated `User.Read` permission is enough for user sign-in. If you assign roles by group membership, add the `GroupMember.Read.All` permission with admin consent.
* Create a client secret.

Then in Easy2Patch:

1. Click **Add Entra ID**.
2. Fill in the **Entra ID registration** window:

| Field | Description |
|---|---|
| **Display name** | Name shown in the list and on the sign-in button (for example your company name). The button on the sign-in screen reads "Continue with Microsoft Entra ID (display name)". |
| **Tenant ID** | ID of your Entra ID tenant (Directory (tenant) ID); it is on the **Overview** page of the app registration. |
| **Client ID** | ID of the app registration (Application (client) ID). |
| **Secret key** | The **value** (not the ID) of the client secret you created in the app registration. It is stored encrypted; if you leave it empty while editing, the saved key is kept. Renew it before it expires. |
| **Also apply these details to the Intune connection** | When on, the Tenant ID, Client ID and secret key of the Intune connection are also replaced with these values; one app registration is used for both purposes. It is disabled if you do not have permission to change the Intune connection. |

3. Try it with **Test**, then click **Save**.

### Taking details from the Intune connection

If the Intune connection is already defined, you do not need to type the same app registration again for Entra ID; the **Use Intune connection details** button appears in the **Entra ID registration** window (adding and editing). The button does the opposite of the **Also apply these details to the Intune connection** box: it takes the details from Intune into the Entra ID form.

* **When it appears:** If you have permission to view the Intune connection settings (`settings.connection.intune.view`), your license includes the Intune feature, and the Tenant ID and Client ID of the Intune connection are filled in. Otherwise the button does not appear at all.
* **What it fills:** **Tenant ID** and **Client ID** are filled with the values of the Intune connection. If a secret key is defined in the Intune connection, the **Secret key** field stays empty and the note "The secret of the Intune connection will be used; it stays on the server and is not shown here" appears below it. **Display name** does not change; you type it.
* **The secret stays on the server:** The value of the key never reaches the browser and is not shown on screen. During **Test** and **Save**, the server itself uses the key saved in the Intune connection.
* **The IDs must match:** The key of Intune can be used only with the Tenant ID and Client ID of the Intune connection. If you change one of these IDs or type your own secret key, the Intune key is not used (the note disappears) and the key you typed applies. If a request with different IDs reaches the server, saving is rejected with the message "The secret of the Intune connection can only be used with the Tenant ID and Client ID of the Intune connection. If you changed the IDs, enter the secret."
* **Not used together with the apply box:** While the Intune key is in use, the **Also apply these details to the Intune connection** box is hidden; Intune already has the same values.
* **Required permissions:** To open and save the form, the **Identity** permission (`settings.identity.write`); for the button, additionally the permission to view the Intune connection (`settings.connection.intune.view`). Without permission, the server rejects the request with 403.

Deleting the Entra ID registration turns off sign-in with Entra ID: "The Entra ID registration … will be deleted and sign-in with Entra ID will be turned off. Are you sure?"

## Next step

After you define the directory connection, add users and groups to roles on the **Settings › Management › Roles** page ([Roles](../yonetim/roller.md)). A user who is not a member of a role cannot sign in, even if their identity is verified.
