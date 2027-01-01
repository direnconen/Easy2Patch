# Roles

[Türkçe](../../../docs/ayarlar/yonetim/roller.md)

The **Settings › Management › Roles** page determines which permissions users work with in Easy2Patch. Role members are domain users and groups or Entra ID objects. Roles are fixed; no new role is defined. What each role can see and change is listed in detail on the [Roles and visibility](../../arayuz/roller-ve-gorunurluk.md) page.

![Roles page](../../../docs/.gitbook/assets/ayarlar-roller.png)

## Page layout

* **List on the left:** Roles, with short descriptions and member counts. Click a role to see its members.
* **List on the right:** Members of the selected role.

| Column | Meaning |
|---|---|
| **Member type** | **User** or **Group**. |
| **SamAccountName** | Name of the account or group. |
| **Domain** | The member's domain; the **Entra ID** label for Entra ID objects, **Local** for local accounts. |
| **Added** / **Added by** | When and by whom the member was added to the role. |

The **Search members…** box searches the member list.

## Adding a member to a role

1. Select the role on the left and click **Add to role**.
2. In the window that opens, select the domain (**All**, a defined domain or **Entra ID**).
3. Type the name of the user or group you are looking for in the **Search the directory…** box (at least 2 characters).
4. Check the ones you want to add among the results. The results show **Type**, **UPN** and **Source** (**Active Directory**, **Entra ID**, **Local**).
5. Click **Give role**. The message "Role members updated" appears.

> [!NOTE]
> We recommend that you add domain **groups** to roles instead of individual users. Then, for an employee who joins or leaves, you only need to change the group membership in the directory. To give roles by Entra ID groups, the Entra ID app registration needs permission to read group memberships ([Identity](../genel-ayarlar/kimlik.md)).

### Nested domain groups

An Active Directory **security group** added to a role also covers nested memberships: if a user is in group A and group A is a member of group B, which is added to the role (two or more levels are also possible), the user gets the role of group B. The primary group (for example Domain Users) also counts. At sign-in, Easy2Patch takes the security group list calculated by the user's domain controller (`tokenGroups`) in a single read; circular group structures cause no problem. The read is done with the service account if one is defined for the domain, otherwise with the signing-in user's own identity. Session refresh uses the same group set found at sign-in.

Limits:

- Only **security groups** are resolved as nested. **Distribution groups** count only if the user is a direct member of them (the previous behavior); use a security group to give a role.
- Nested resolution is done only for groups in the user's **own domain**; built-in groups (for example Administrators, Users) are also taken only from the **Builtin** container of this domain. Groups in parent / child domains (including universal groups in the forest) and groups in a trusted forest (membership through a foreign security principal, FSP) are not added by the nested path; if the user is a **direct** member of such a group, it counts as before.
- Adding a group to a role gives the role to **all** direct and nested members of that group. For example, because the built-in **Users** group contains Domain Users, it covers everyone in the domain; do not add broad groups to a role.
- A membership change in the directory takes effect at the next sign-in; the group set of an open session is determined at sign-in (removal from the role itself or from the group record in Easy2Patch takes effect at the next session refresh).
- If nested memberships cannot be read or resolved (for example the domain controller does not answer within 15 seconds, or the account doing the read has no permission to read the `tokenGroups` attribute or to search groups), sign-in is not blocked: only direct group memberships are used (if only the search for built-in groups fails, the domain groups are kept and built-in groups are not added) and the warning **3423 Nested group membership could not be read** is written ([Event catalog](../../kayitlar/olay-katalogu.md)).

## Removing a member from a role

1. Check the members you want to remove in the member list (clicking the row also checks it).
2. Click **Remove from role (N)** and confirm: "N members will be removed from the '…' role."

Adding or removing a member cancels the open sessions of the affected users on the server; when the user signs in again, they work with their new permissions. When a session is refreshed, roles are read again from the database. To end a user's sessions manually, use the **End sessions** action on the **Users & 2FA** page ([Users & 2FA](kullanicilar-ve-2fa.md)).

## Root

The built-in `root` account does not appear in this list as a role: it is a single fixed account, no user or group can be added to it and its user name cannot be changed; only its password is changed from the **Login › Local account** card. Root sees this page and can change role memberships; it is used to tie the correct groups to the **Administrator** or the related manager role again when you cannot sign in with the authorized accounts. Every membership change made by Root is written as the Critical event **7404 Change made with the Root account**, with the changed role and member name. Details: [Root account](../../arayuz/roller-ve-gorunurluk.md#root-account).

## More than one role

A user can be a member of more than one role, directly or through their groups; in that case the permissions of the roles are combined. For example, a user with both the **Update Manager** and **Report Operator** roles manages WSUS updates and uses reports.

Role memberships can be written to the settings export file with the **Role memberships** section ([Exporting / importing settings](../ayarlari-disa-ice-aktarma.md)). Every role change is written to the **Logs › Activity** tab.
