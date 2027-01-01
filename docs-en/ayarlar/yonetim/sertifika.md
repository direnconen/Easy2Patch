# Certificate

[Türkçe](../../../docs/ayarlar/yonetim/sertifika.md)

The **Settings › Management › Certificate** page manages three things on a single screen: the **code signing certificate** that signs WSUS publishes and SCCM scripts, the **time stamp servers** added to signatures and, if needed, a **separate certificate for SCCM scripts**. By default, one certificate is enough for both: the signing certificate on the WSUS server also signs the SCCM scripts. Every step done on the server side is written to the **Operation log** section at the bottom right of the page.

![Certificate management page](../../../docs/.gitbook/assets/ayarlar-sertifika.png)

## Certificate list

Every list where a certificate is selected shows only certificates that **fit the code signing template**: certificates in the **LocalMachine\My** (Personal) and **LocalMachine\WSUS** stores of the Easy2Patch server that have **Code Signing** (1.3.6.1.5.5.7.3.3) in the **Enhanced Key Usage** field. Certificates without an EKU field, or only for other purposes (for example, Server Authentication), are not listed. Certificates in the Trusted Publishers (TrustedPublisher) store are listed only if they have a private key.

Each row shows the subject, issuer, expiration, store, private key state (**accessible** / **not readable (permission)** / **none**), the AD CS **template** name if any, and the thumbprint. A certificate that cannot be used is not hidden; it is shown as not selectable with the reason: **no private key**, **private key not readable (permission)**, **expired**, **not yet valid**. For a certificate whose private key cannot be opened with the service account, event **3921** is written once per certificate.

## State on the WSUS server (shared certificate for WSUS and SCCM)

This section shows the local publishing signing certificate on the WSUS server (the WSUS server name is written next to it; read again with **Refresh**):

* **Current signing certificate:** **Subject**, **Issuer**, **Thumbprint**, **Valid from**, **Valid to**, **Private key** (YES / NO).
* **Certificate stores (WSUS server):** YES / NO for **WSUS store**, **TrustedPublisher** and **SUSDB reference**. The root row depends on the certificate type:
  * For a **self-signed** certificate, **Root (Trusted Root CA)**: whether the certificate itself is in the Trusted Root store.
  * For a certificate **issued by a CA**, **Root CA**: the certificate itself is not looked for in Root; the chain is built on the WSUS server (machine context, no revocation check) and the root CA name and **trusted** / **not trusted** are written.
* **Export public certificate (.cer):** downloads only the public part of the WSUS signing certificate; used to distribute it to clients with Group Policy.
* **Delete current certificate (all stores + SUSDB):** removes the WSUS signing certificate completely: the SUSDB reference is cleared, it is deleted from the WSUS / Root / TrustedPublisher stores, and the WSUS service and application pool are restarted. **Publishes signed with this certificate become untrusted on the clients.**

### Applying a new certificate to WSUS

In the **New certificate** section, select the source:

| Option | Description |
|---|---|
| **Apply an existing certificate to WSUS** | A code signing certificate is selected from the **Certificate to apply to WSUS** list. WSUS takes the certificate with its private key from the Personal (LocalMachine\My) store; the private key must be exportable. A certificate that is not in the Personal store or is already used in WSUS cannot be selected. |
| **Generate self-signed (WSUS Publishers Self-signed)** | A new self-signed certificate is generated on the WSUS server; the required registry key is set automatically. |
| **Install from PFX file** | A certificate is loaded with **PFX file** and **Password**. |

The trust store option depends on the certificate type (default on):

* Self-signed certificate: **Also copy the certificate to the Root and TrustedPublisher stores (on the WSUS server)**.
* Certificate issued by a CA: **Also copy the certificate to the TrustedPublisher store (on the WSUS server)** — a leaf certificate is never put in Root; trust comes from the root CA.
* PFX whose type is not yet known: **Also copy the certificate to TrustedPublisher, and to Root if it is self-signed (on the WSUS server)**.

When you click **Apply** and confirm, the WSUS service and application pool are restarted. No change is made in WSUS other than the actions in this section; opening the page or running a check only reads WSUS.

> [!NOTE]
> **Client side:** the certificate must in all cases be distributed with Group Policy to the **Trusted Publishers** store of the clients. Distribution to the **Trusted Root Certification Authorities** store is needed only for a **self-signed** certificate; the root certificate of an enterprise CA (for example, Active Directory Certificate Services) is usually distributed to domain clients automatically. Clients must also accept third-party signed updates: in a WSUS environment, the "Allow signed updates from an intranet Microsoft update service location" policy in the Windows Update Group Policy; in an SCCM environment, the "Enable third party software updates" option in the client settings. Otherwise installation fails with error `0x800B0109` ("The signing certificate is not trusted on the client").

If WSUS certificate operations cannot be used (the WSUS connection is not defined or the WSUS administration component is missing), "WSUS certificate operations are not available on this server" is shown.

## Certificate for SCCM scripts

The PowerShell scripts sent to SCCM (detection script, Install / Uninstall / Detect scripts of custom applications, pre / post scripts) are signed.

| Field / button | Description |
|---|---|
| **Use a separate certificate for SCCM scripts** | Default **off**: SCCM scripts are signed with the **WSUS signing certificate** and the page shows that the WSUS signing certificate is used. For this, the WSUS signing certificate must be in the **LocalMachine\My** or **LocalMachine\WSUS** store on the Easy2Patch server with the same thumbprint, with a **private key readable by the service account** and **Code Signing** usage (this is usually so if Easy2Patch runs on the WSUS server). When on, the SCCM-specific field below is shown. If a certificate different from the WSUS certificate was selected in earlier versions, this switch is on after the upgrade. |
| **Signing certificate** | Only when the switch is on: the separate certificate that signs SCCM scripts ([Certificate list](#certificate-list)). The first option is **Use the WSUS signing certificate**; if nothing is selected, the WSUS certificate is used. Save the selection with **Save**. |
| **Only my servers** | Which servers a time stamp can be requested from ([Time stamp order](#time-stamp-order)). Default **off**: after the selected server and the reachable servers in the list, the DigiCert, Sectigo and GlobalSign public servers are also tried. **On**: only the selected server and the reachable servers in the list are used; no request goes to public servers (a network without internet access / closed network). Save the selection with **Save**. |
| **Create self-signed certificate** | Creates a certificate for **Code Signing** (RSA 3072), valid for one year, with the server name in the Personal store of the Easy2Patch server; the Easy2Patch service account is given read permission on the private key and the certificate is selected for SCCM. WSUS does not change. |
| **Import certificate (.pfx)** | Imports a certificate file (.pfx or .p12) with a private key and **Code Signing** usage, with its password, into the Personal store of the Easy2Patch server, gives the service account read permission on the private key and selects the certificate for SCCM. The PFX password is used only to open the file and is not stored. WSUS does not change. |
| **Export certificate (.pfx)** | Downloads the selected certificate as a PFX file protected with a password you set; for backup or moving to another server. |

Details are shown for the selected separate certificate: **Certificate name**, **Expiration date** (days remaining; yellow if under 30 days, **Expired** if expired), **Valid from**, **Issuer**, **Private key**, **Template** (if any), **Thumbprint** and **Stores** (My, WSUS and TrustedPublisher).

### SCCM script signature check

The **Check** button checks on the server whether SCCM scripts can be signed with the current selection (if there is no separate certificate, the WSUS signing certificate is checked): the private key, whether the service account can read the private key, the time stamp server, a real test signature (with post-signature verification) and the root of the certificate (for self-signed, whether the certificate itself is in Root; for CA-issued, the root CA and whether it is trusted). A client note is written under the result: TrustedPublisher + Root for a self-signed certificate, TrustedPublisher for a CA certificate.

If the WSUS certificate cannot be used, the reason is stated clearly: the WSUS signing certificate could not be read (WSUS connection), it is not in the stores of this server (WSUS is on another server), it has no private key, the private key cannot be read (permission) or it has no code signing usage. In that case, turn on **Use a separate certificate for SCCM scripts** and select, import or create a certificate.

Publishing does not stop if there is no signature: the scripts are sent unsigned and a warning (event **3131**) is written at the start of publishing. For an application that cannot be signed during publishing, event **3130** is written and the application is tried again in later publishes: for environmental causes (certificate, private key permission, key type, time stamp, proxy authentication) as soon as the signer is usable again, for other causes at most once a day. When the signing certificate changes (for example, when you switch to the WSUS certificate), unsigned applications or applications signed with another certificate are signed again in the next publish.

**Re-signing does not create a new application.** If the scripts of an already published application are to be signed again only for the signature, Easy2Patch first tries the signing separately; content is not downloaded and SCCM is not contacted.

* If the signature cannot be made (for example, the time stamp server was unreachable), the application is not touched: no new revision or new application is created, the application stays in Easy2Patch tracking and the product shows as **Already published** in the publish record.
* Event **3185** (SCCM scripts could not be re-signed) is written; the reason and what to do (access to the time stamp address through the Easy2Patch proxy server) are in the event.
* The signature is retried automatically in later runs. When the signature is made, the same application is updated once (script update; deployments are kept). No new application is created for ring-deployed products either.

### How signing works

SCCM scripts (detection scripts, custom application scripts, pre / post scripts) are signed inside Easy2Patch; a separate signing tool (signtool.exe) is not needed and not used. The signature has the same format as the Authenticode signature produced by Windows PowerShell and signtool (SHA-256, `# SIG # Begin signature block`). Script files are written with UTF-8 BOM; the signature is calculated according to this format.

- **Certificate:** a certificate with Code Signing usage, a private key and an **RSA or ECDSA** key. CNG and legacy CSP keys are supported. The private key is not exported.
- **Time stamp:** obtained with RFC 3161 through Easy2Patch's **proxy server setting**; the order of attempts is in the [Time stamp order](#time-stamp-order) section. If no time stamp can be obtained, the script is sent unsigned (no signature without a time stamp is made).
- **Verification:** every signature passes Windows verification (WinVerifyTrust) and the hash check before it is sent to publishing. A signature that does not verify is not counted as signed; the script is sent unsigned and an event is written. A root that is not trusted on this server does not invalidate the signature: clients evaluate the certificate with their own trust stores.

### Event → cause

Signing events (**3130** product, **3131** publish start) write the cause with these codes:

| Cause | Meaning | What to do |
|---|---|---|
| `sccm-sign-no-certificate` / `certificate-not-found` | No certificate is selected, or it is not in LocalMachine\My / WSUS / TrustedPublisher | Select or import a certificate |
| `sccm-sign-no-private-key` / `private-key-not-readable` | There is no private key or the service account cannot read it | Grant read permission on the private key |
| `sccm-sign-unsupported-key` | The key is not RSA / ECDSA or its provider cannot sign with SHA-256 | Select a certificate with an RSA or ECDSA key |
| `sccm-sign-not-code-signing` / `certificate-expired` | No Code Signing usage, or expired | Select a suitable certificate |
| `sccm-sign-timestamp-failed` | The time stamp servers could not be reached | Check the server's internet access and proxy setting |
| `sccm-sign-timestamp-proxy-auth` | The proxy server asked for authentication (HTTP 407) | Check the credentials in the proxy settings |
| `sccm-sign-timestamp-http` / `timestamp-rejected` / `timestamp-timeout` | The server returned an error, did not give a stamp or did not respond in time | Select another time stamp server; check the proxy setting |
| `sccm-sign-verification-failed` | The signature was produced but could not be verified | Contact support |
| `sccm-sign-internal` | Unexpected internal error | Details are in the Exceptions log |

`signtool.exe` left over from old installations is deleted when the application starts; if it cannot be deleted, event **4422** is written (the setup script also deletes it).

> [!WARNING]
> If the signing certificate expires, new publishes cannot be made. Turn on the ready-made alert rules "Certificate expiring soon" and "Signing certificate expired" ([Alert rules](../uyarilar/uyari-kurallari.md)).

## Time stamp servers

A trusted time stamp is added to the signature; this keeps signatures made earlier valid even after the certificate expires. The same servers are also used to seal audit records ([Integrity verification](../../kayitlar/butunluk-dogrulama.md)).

| Item | Description |
|---|---|
| **Server in use** | The time stamp server used in signing. The dot next to it shows the result of the last check: **green**, the server gave a valid RFC 3161 time stamp and the certificate of the stamp is trusted on this server; **orange**, a stamp arrived but its certificate is not trusted (root certificate not trusted, chain could not be completed, certificate not authorized for time stamping or expired); **red**, the server cannot be reached (timeout, HTTP error, proxy authentication, connection) or the address is not an RFC 3161 time stamp endpoint (for example, it returns a web page); **gray**, not tested yet. The reason is written under the selection (for example, "HTTP 404 returned", "The root certificate is not trusted on this server: …"); the list shows the latency (ms). If the selected server cannot be reached, signing moves to the reachable servers in the list, then (if **Only my servers** is off) to public servers ([Time stamp order](#time-stamp-order)); requests go through the proxy setting. |
| **Check reachability** / **Edit** / **Delete** | Actions for the selected server. |
| **Test all** | Checks the reachability of all servers ("N / M reachable"). |
| **Add server** | A new time stamp server address (starts with `http://` or `https://`). |

The reachability of the servers is checked automatically every 6 hours by the **Time-stamp server check** task. The Easy2Patch server must be able to reach these addresses through the Easy2Patch proxy server setting (directly if there is no proxy).

The check asks each server for a real time stamp: the response must be in RFC 3161 format, belong to this request (it carries the hash of the request; if the response has a one-time number (nonce), it is the same as the request's) and the certificate chain of the stamp must reach a root trusted on this server and time stamping authority. Only a server that passes all three is counted as **reachable** and used in signing. Your own organization's time stamp server is used if its root is trusted on this server. At most four servers are checked at the same time; the 15-second timeout of one server does not lengthen the check. If there are unusable servers, warning event **3960** is written: the event contains how many servers cannot be used and the reason for each (unreachable, timeout, not RFC 3161, untrusted certificate).

**Default list:** on a new installation and with **Reset to defaults**, the list consists of these seven servers: `timestamp.digicert.com`, `timestamp.sectigo.com`, `timestamp.globalsign.com/tsa/r6advanced1`, `timestamp.acs.microsoft.com`, `timestamp.identrust.com`, `rfc3161timestamp.globalsign.com/advanced`, `timestamp.entrust.net/TSS/RFC3161sha2TS`. In the upgrade to this version, four addresses that do not give RFC 3161 time stamps or have shut down (`freetsa.org`, `timestamp.globalsign.com/scripts/timstamp.dll`, `timestamp.globalsign.com/?signature=sha2`, `tsp.iaik.tugraz.at`) are removed from the list no matter who added them; if the selected server is one of these, the selection moves to DigiCert. A row is removed if the address is exactly the same as written in the installation: a row written only with different letter case (for example, `HTTPS://FREETSA.ORG`) stays in the list and appears red in the check, and if it is selected, the selection still moves to DigiCert. The old default addresses whose certificate is not trusted by Windows (`ca.signfiles.com`, `tsa.mesign.com`, `zeitstempel.dfn.de`, `timestamp.apple.com/ts01`, `time.certum.pl`) are removed only if the row that came with the installation is unchanged and not selected: the selected row and your selection are kept, and if the same address was added as another row (manually or with an old **Reset to defaults**), that row stays too; in the check it appears orange if the server responds, red if not. Other than these, addresses you added yourself are not touched.

### Time stamp order

A time stamp for a script signature is requested in this order; the first server that gives a stamp is used:

1. **Server in use** (the selected server).
2. Among the other servers in the list, those that appear **reachable** in the last reachability check, in list order. A server that was never tested or is unreachable is not tried; use **Test all** to keep the list up to date.
3. If **Only my servers** is off (default), the built-in public servers: DigiCert, Sectigo, GlobalSign. If it is on, this step is skipped and no request goes to these servers.

For one signature, at most 4 addresses are tried; each address is retried once on a connection error, timeout or 5xx response (at most 15 seconds per request). An address that failed is moved to the end for 60 seconds; if all addresses in the list failed in that time, later scripts go unsigned immediately without sending a request (in a closed network you do not wait minutes per script). Old addresses that have shut down (WoSign, StartSSL, Starfield, nCipher DSE200, GlobalTrustFinder) are never tried; in the upgrade to this version, these rows left over from old installations are removed from the list (if the selected server is one of these, the selection moves to DigiCert).

Sealing audit records uses only the **Server in use**; if no time stamp can be obtained for a seal, detail event **2109** and warning **4102** are written, and the seal is retried later. Time stamp attempts for script signing do not write 2109.
