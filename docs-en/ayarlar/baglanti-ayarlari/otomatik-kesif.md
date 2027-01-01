# Automatic discovery

[Türkçe](../../../docs/ayarlar/baglanti-ayarlari/otomatik-kesif.md)

**Automatic discovery** tries to find the server and database details required for the SCCM and WSUS connections from your environment; it verifies every candidate it finds and lets you apply it to the form with one click. Discovery opens with the **Discover** button in these places:

* **Settings › Connection Settings › SCCM** — next to the **SMS Provider server** field,
* **Settings › Connection Settings › WSUS** — next to the **Server** field,
* **Settings › Connection Settings › Database** — at the top of the **SCCM database** and **WSUS database** cards.

## Running the discovery

1. Click **Discover**. The **Automatic discovery · SCCM** (or **WSUS**) window opens: "Database and server details are read from the Site Server and WSUS roles; every candidate is verified and applied to the form with one click."
2. Click **Run discovery**.
3. The **Discovery steps** are listed on the left: "found" or "not found" and the details for each source.
4. The **Candidates** are listed on the right. Each candidate shows the server and database name, the source, the instance name, the **Confidence** (**High**, **Medium**, **Low**) and "verified" / "not verified". A green dot shows that the candidate is verified.
5. Click **Apply to form** next to the candidate you want to use. The values are written to the form ("Discovery result applied to the form"); nothing is saved until you click **Save**.

The SMS Provider and site code, or the WSUS server, port and SSL details that were found are also shown at the bottom of the window. In WSUS discovery the port and the SSL choice are applied to the form too.

## Required permissions

For discovery to work, the Easy2Patch service account needs remote registry / WMI read permission and a SQL connection ("Required rights: remote registry/WMI read and SQL connect"). Without the permission, candidates are listed as "not verified" or no candidate is found at all ("No candidates found"); in that case enter the details manually.

If discovery cannot be used on this server, "This function is not available on this server" is shown.
